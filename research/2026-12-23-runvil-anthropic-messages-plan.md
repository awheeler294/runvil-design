---
produced: 2026-12-23
title: "One Opaque TurnReplay Struct Gives Runvil Native Anthropic /v1/messages Support"
---

# One Opaque TurnReplay Struct Gives Runvil Native Anthropic /v1/messages Support

- **Report type:** Analytical / recommendation
- **Written for:** Runvil owner and maintainers (`runvil-core`, `runvil-agent`)
- **Decision served:** Minimum API change for native Anthropic `POST /v1/messages` support without provider leakage, cache loss, or model fallback
- **Sources and method:** `runvil-core` (`223ee143ff0c`) and `runvil-agent` (`122f4e551674`) [6] plus `2026-12-23` specs [1][2][3][4]; zero live calls

**Recommendation.** Runvil should add one opaque `TurnReplay` struct and optional `replay` fields on `Message` and `Completion` in `runvil-types`, paired with `POST /v1/messages` (`anthropic-version: 2026-10-21`) in `runvil-providers` and `DirectClient` [1][2][6]. Adding 1 struct, 2 fields, 7 methods, and 0 enums preserves `thinking`, `redacted_thinking`, text, and `tool_use` blocks in order [2][3]. That order keeps `0.025x`–`0.10x` KV-cache reads, passes HTTP 400 prefix checks, and blocks fallback onto cheaper models [1][3][4][5]. Lua prompts and Hosts see zero vendor fields [6].

**Terms.** **Engine**, **Harness**, **Host**, and **Static Set** follow `runvil-core` [6]. **Messages API** means `POST /v1/messages` (`2026-10-21`) [2], **KV cache** means prompt prefix cache, **prefix check** means signature verification [3], and **TurnReplay** names the opaque replay struct.

## 1. One opaque TurnReplay struct satisfies five criteria with the smallest surface

Four designs compete on KV-cache continuity, prefix-check safety, model pinning, neutrality, and API delta (Table 1).

*Table 1. Comparison of four Runvil API options across five criteria.*

| Option | KV-cache continuity | Prefix-check safety | Model pinning | Neutrality | API delta |
|---|---|---|---|---|---|
| A: Do nothing in `runvil-types` | Fails: drops sigs/prefixes [3][6] | Partial: drops thinking [3] | Weak: loses pin [5] | High | 0 items |
| B: Typed thinking fields | Partial: loses order [1][5] | Fails: reordered 400 [3][5] | Medium: 400 retries [4] | Fails | Vendor enums |
| C: Opaque `TurnReplay` (Recommended) | High: `content[]` (`0.025x`–`0.10x`) [1][3] | High: clears on edit [3] | High: no `fallbacks` [4][5] | High [6] | +1 struct, +7 fns |
| D: Full `Vec<TurnBlock>` rewrite | High: keeps order [1][2] | High: keeps order [3] | High: native [5] | Low | Breaks `CompletionResult` |

Option A fails because `AnthropicStream` (`crates-client/runvil-providers/src/anthropic.rs:584-648`) drops `signature_delta` and `redacted_thinking`, resetting assistant KV prefixes each round [3][6]. Option B splits reasoning, text, and `tool_use`; guessing their order raises HTTP 400 on Claude 5.x and Fable models [1][3][5]. Option D breaks `CompletionResult` callers, while `MessageRecord.meta` (`8,192`-byte cap at `crates-engine/runvil-lua/src/protocol/record.rs:13`) and `Completion.reasoning_content` (`Event::Thinking`) truncate or leak ciphertext [6]. With +1 struct and 0 broken call sites, Option C wins.

## 2. Three public types in runvil-types define the entire API change

Option C adds private-field `TurnReplay`, keeps every enum (`CompletionResult`, `Role`, `ThinkingMode`, `ErrorCode`) and `Usage` unchanged, and preserves `Message::from_parts` [6]. `Message` (5 fields, 10 methods) and `Completion` (8 fields, 16 methods) obey `crates/build-checks/src/type_size.rs` (12 and 25) and `crates/build-xtask/src/engine_deps.rs:38-45` [6]. Neither struct adds `#[non_exhaustive]`: zero external sites construct `Message { .. }`, and only `crates-engine/runvil-runtime/src/execute/scheduler/chat.rs:122` destructures `Completion { .. }`. Re-exports update `crates-engine/runvil-engine/public-api.txt`, `crates-harness/runvil/public-api.txt`, and `crates-client/runvil-client/public-api.txt`.

```rust
// crates/runvil-types/src/reply.rs
use serde::{Deserialize, Serialize};
use serde_json::Value;

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct TurnReplay {
    format: String,
    payload: Value,
}

impl TurnReplay {
    pub fn new(format: impl Into<String>, payload: Value) -> Result<TurnReplay, Error>;
    #[must_use]
    pub fn format(&self) -> &str;
    #[must_use]
    pub fn payload(&self) -> &Value;
}

#[derive(Debug, Clone, PartialEq)]
pub struct Completion {
    pub result: CompletionResult,
    pub model: String,
    pub finish_reason: Option<String>,
    pub reasoning_content: Option<String>,
    pub metrics: Option<CallMetrics>,
    pub metadata_diagnostics: Vec<String>,
    pub raw: Option<RawExchange>,
    pub replay: Option<TurnReplay>,
}

impl Completion {
    // Existing 14 inherent methods unchanged; add:
    #[must_use]
    pub fn with_replay(self, replay: TurnReplay) -> Completion;
    #[must_use]
    pub fn replay(&self) -> Option<&TurnReplay>;
}

// crates/runvil-types/src/request.rs (4-arg Message::from_parts unchanged)
#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
pub struct Message {
    pub role: Role,
    pub content: Value,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub tool_call_id: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub tool_calls: Option<Vec<Value>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub replay: Option<TurnReplay>,
}

impl Message {
    // Existing 8 inherent methods unchanged; add:
    #[must_use]
    pub fn with_replay(self, replay: TurnReplay) -> Message;
    #[must_use]
    pub fn replay(&self) -> Option<&TurnReplay>;
}

// crates-engine/runvil-engine/src/lib.rs & crates-client/runvil-client/src/lib.rs:
pub use runvil_types::TurnReplay;
// crates-harness/runvil/src/lib.rs (inside pub mod model):
pub use runvil_engine::model::TurnReplay;
```

## 3. Ordered block replay and edit-point clearing protect caches and prefix checks

`AnthropicStream` and `anthropic::reply` record `content` blocks in arrival order [2]. Active Claude models default `thinking.display` to `"omitted"`, emitting empty-text `{"type": "thinking", "thinking": "", "signature": "..."}` blocks [1][3]. The translator packs signed `thinking`, `redacted_thinking` (`data`), text, and `tool_use` blocks into `TurnReplay` (`"anthropic-messages-v1"`) at stream close (`None` on plain turns) [3][5]. Next round, `anthropic::assistant` replays `replay.payload` verbatim while `anthropic::request` stamps `cache_control` (`<= 4` breakpoints) on `tools` (`>= 4,096` bytes), `system`, and non-thinking blocks [1][3][6].

Prefix edits invalidate `thinking.signature` and raise HTTP 400 on Claude 5.x and Fable models [1][3]. Runvil freezes each section's Static Set and leading `system` block during `models.loop`, so prefixes mutate only on `replace`, `prune`, compaction, assistant coalescing, or collided ID renames [6]. Clearing `replay = None` from the first edited record onward prevents HTTP 400 errors without beta headers, since edited prefixes already miss the KV cache [3]. `RecordView` (`crates-engine/runvil-lua/src/messages.rs:407`) hides `replay` from Lua, and `DirectClient` strips `"replay"` on `Dialect::OpenAi` [6].

Two rules stop redirection onto cheaper models. First, `anthropic::request` omits beta `fallbacks` (`server-side-fallback-2026-07-01`) and maps `stop_reason: "refusal"` to `ErrorCode::Refused`, blocking reruns on backup models [1][4]. Second, account-bound signatures pin gateway sticky routing to the warm-cache endpoint [5].

## 4. Eleven files in runvil-core change while runvil-agent updates only Cargo.toml

Table 2 maps every edit across `runvil-core` (11 Rust files plus 3 snapshots) and `runvil-agent` (0 Rust files) [6].

*Table 2. Codebase change map across `runvil-core` (`223ee143ff0c`) and `runvil-agent` (`122f4e551674`).*

| Crate | Files and lines | Required change |
|---|---|---|
| `runvil-types` & facades | `crates/runvil-types/src/lib.rs:52-58`, `crates/runvil-types/src/reply.rs:240-432`, `crates/runvil-types/src/request.rs:94-184`, `crates/runvil-types/src/error.rs:50-62`; `crates-engine/runvil-engine/src/lib.rs:98-122`; `crates-harness/runvil/src/lib.rs:193-217` | Add `TurnReplay`, `replay` fns, and `429` markers (`"spend_limit"`, `"usage_limit"`, `"billing_not_active"`) [4]; update snapshots. |
| `runvil-lua` | `crates-engine/runvil-lua/src/protocol/record.rs:92-154,505`, `crates-engine/runvil-lua/src/protocol/answer.rs:90-103`, `crates-engine/runvil-lua/src/messages.rs:243-277,407`, `crates-engine/runvil-lua/src/models_loop.rs:880-906,1000-1045`, `crates-engine/runvil-lua/src/projection.rs:118-166,286-319`, `crates-engine/runvil-lua/src/compactors.rs:285-312,508-522`, `crates-engine/runvil-lua/src/compactors/prune.rs:173-354` | Add hidden `replay` on `MessageRecord`/`ChatResult`; save `round.replay` unless IDs collided; clear trailing `replay` on edits/compaction; keep `reasoning_tokens` in `UsageAnchor::new` when `reply.replay().is_some()`. |
| `runvil-runtime` & `runvil-journal` | `crates-engine/runvil-runtime/src/execute/scheduler/chat.rs:109-175,214-220,457-579`; `crates/runvil-journal/src/answer.rs:73-83,126-181,296-308` | Pass `completion.replay` to `ChatResult`/`reply_message`; store `replay` on `StoredCompletion` for `crates/runvil-journal/src/session.rs:826`. |
| `runvil-providers` | `crates-client/runvil-providers/src/anthropic.rs:47,54-101,138-271,325-432,437-654`, `crates-client/runvil-providers/src/translate.rs:193-220` | Set `DEFAULT_MAX_TOKENS = 16_384`; drop `temperature`/`top_p` [2]; omit `fallbacks` [4]; map `enable_thinking` (`adaptive`, `between_tools`, `disabled`) [3]; guard `tool_choice` [1]; stamp `tools` cache; emit `TurnReplay`, `{}`, `thinking_tokens`, `529`, and stop reasons. |
| `runvil-client` | `crates-client/runvil-client/src/lib.rs:46-55`, `crates-client/runvil-client/src/direct.rs:44,212-220,381-386,559-593,682-712,776-824`, `crates-client/runvil-client/src/wire/stream.rs:270-586`, `crates-client/runvil-client/src/wire/parse.rs:38-45,138-209` | Set `ANTHROPIC_VERSION = "2026-10-21"` and `Bearer` [2]; advertise Claude `ThinkingMode`, `adaptive_thinking`, `1_000_000` context, and `max_output`; strip `"replay"`/`"chat_template_kwargs"` on OpenAI; map `"refusal"` to `Refused` and `"context_overflow"` to `ContextOverflow`. |
| `runvil-agent` | `Cargo.toml:24,31,36-38`, `crates/runvil-agent/tests/it/providers_and_gateway.rs:93-171` | Zero source edits (`crates/agent-host/src/runner/broker.rs:309-337` passes types opaquely); bump `runvil-core` `rev` and add test. |

## 5. TurnReplay generalizes to OpenAI Responses while four owned steps ship the change

Forecasts use ODNI ICD 203 odds (*very unlikely* <10% to *almost certain* >90%), while separate sentences rate confidence (*low*, *medium*, *high*). `TurnReplay` is almost certain to carry OpenAI `POST /v1/responses` reasoning items without another `runvil-types` break. Confidence is high because `TurnReplay` wraps ordered JSON arrays [1][5]. Static Claude capability rules in `runvil-providers` are likely to need updates within six months. Confidence is high given monthly 5.5 and 5.6 launches [1][3]. Two limits apply: zero live calls ran, and cohort-gated prefix checks on `claude-opus-5-5` and `claude-sonnet-5-5` need live probes [1][3]. Table 3 assigns four steps.

*Table 3. Owned implementation steps and verification checks.*

| # | Owner | Action and deliverable | Verification check |
|---|---|---|---|
| 1 | `runvil-types` Maintainer | Ship `TurnReplay`, `replay` fns, `429` markers, and snapshots. | `cargo test -p build-xtask` and `xtask api --check` pass. |
| 2 | Engine & Journal Maintainer | Wire `TurnReplay` through `runvil-lua`, `runvil-runtime`, `UsageAnchor`, and `StoredCompletion`. | Loop, compaction, and replay tests show zero Lua leakage. |
| 3 | Client & Provider Maintainer | Upgrade `DirectClient` and `crates-client/runvil-providers/src/anthropic.rs` (`2026-10-21`, `Bearer`, `TurnReplay`). | Mock SSE suite checks empty-text `thinking`, `redacted_thinking`, `cached_tokens > 0`, `Refused`, and `ContextOverflow`. |
| 4 | `runvil-agent` Maintainer | Bump `Cargo.toml` `runvil-core` `rev`, add test, and run live probe. | `build-checks` and `cargo test` pass; `claude-opus-5-6` hits KV cache. |

## References

1. Workspace Research, *Anthropic `/v1/messages` vs OpenAI APIs*, `research/2026-12-23-anthropic-messages-vs-openai-api.md` (2026-12-23).
2. Anthropic, *Messages*, *Streaming*, *Auth*, and *`2026-10-21` Migration*, `platform.claude.com/docs/en/api` (2026-12-23).
3. Anthropic, *Thinking*, *Prefix Checks*, and *Prompt Caching*, `platform.claude.com/docs/en/build-with-claude` (2026-12-23).
4. Anthropic, *Stop Reasons*, *Refusals*, and *Errors*, `platform.claude.com/docs/en/build-with-claude` (2026-12-23).
5. Workspace Research, *Mapping Vendor Features onto Runvil's API*, `research/2026-11-22-openrouter-universal-api-deep-dive.md` (2026-11-22).
6. Source trees: `cppalliance/runvil-core` (`223ee143ff0c`) and `cppalliance/runvil-agent` (`122f4e551674`).
