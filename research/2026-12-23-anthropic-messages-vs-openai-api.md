---
produced: 2026-12-23
title: "Native Wire Adapters Beat Compatibility Shims: How Anthropic's /v1/messages API Differs from OpenAI's Inference APIs"
---

# Native Wire Adapters Beat Compatibility Shims: How Anthropic's /v1/messages API Differs from OpenAI's Inference APIs

- **Report type:** Analytical / recommendation (consulting and architecture variant)
- **Written for:** Platform, SDK, gateway, and agent-harness engineers integrating Claude alongside OpenAI or designing a multi-vendor inference layer
- **Decision served:** Determining which OpenAI route (`POST /v1/responses` vs `POST /v1/chat/completions`) corresponds to Anthropic's `POST /v1/messages`, and choosing the integration architecture
- **Sources and method:** 49 official Anthropic Markdown specifications (`platform.claude.com`) and 75 official OpenAI Markdown guides and API references (`developers.openai.com`), read on `2026-12-23` and cross-checked against workspace verification records (`2026-10-28` and `2026-11-22`). This study executed zero live API calls

## Executive summary

**Recommendation.** Multi-vendor callers should model each turn internally as an ordered list of typed blocks and speak native protocols on the wire. Route Anthropic traffic to `POST /v1/messages` (`anthropic-version: 2026-10-21`) [2][4] and first-party OpenAI traffic to `POST /v1/responses` (`store: false` default) [22][29]. Reserve `POST /v1/chat/completions` for third-party providers and local inference servers [21][32]. Do not run production Claude workloads through Anthropic's `POST /v1/chat/completions` OpenAI shim, and do not flatten turns into separate text, tool, and reasoning fields. Anthropic's OpenAI shim disables prompt caching (losing 90% to 97.5% input discounts), strips thinking output, ignores tool `strict`, and returns HTTP 400 on PDFs and `/v1/responses` [16][17]. Flattening turns destroys block order and triggers HTTP 400 signature errors under Anthropic's prefix check [10][15][33].

**Why "the equivalent OpenAI API" has two answers.** Anthropic serves chat, streaming, client and server tools, thinking, citations, and compaction through one stateless-by-default endpoint (`POST /v1/messages`) [1][2]. Anthropic isolates stateful cloud containers in its separate beta Managed Agents API (`/v1/agents` and `/v1/sessions`) [1][18]. OpenAI sunset `/v1/assistants` (`2026-08-26`), retired `o1`, `o3`, and `gpt-5` (`2026-12-11`), scheduled `gpt-4o` and `gpt-4.1` retirement (`2027-01-14`), and split inference across `POST /v1/chat/completions` and `POST /v1/responses` [19]. Starting with `gpt-5.4`, OpenAI blocks tools with reasoning on Chat Completions, and six GPT-6 models (`gpt-6-astra` through `gpt-6.3-astra`) forbid Chat Completions tools completely [19][26]. Therefore, `POST /v1/responses` is the functional peer to `POST /v1/messages`, while `POST /v1/chat/completions` is a legacy subset.

**Five wire differences that break naive translators.** Even native `POST /v1/messages` and `POST /v1/responses` diverge on five operational axes. First, Anthropic requires `anthropic-version: 2026-10-21` (which rejects `temperature`, `top_p`, and `top_k` with HTTP 400 on every model) and mandatory `max_tokens` [2][4]. OpenAI uses an unversioned `/v1` route, optional `max_output_tokens`, and top-level `instructions` that GPT-6.2+ places *after* `input` at uncached rates [20][22][28]. Second, Anthropic emits `tool_use.input` as a parsed JSON object, sets `stop_reason: "tool_use"`, packs parallel `tool_result` blocks into one `user` message, and rejects forced `tool_choice` (`any`/`tool`) on eight flagship models [2][8][15]. OpenAI Responses emits stringified JSON `arguments`, ends tool turns with `status: "completed"`, and correlates `function_call_output` items by `call_id` [22][24]. Third, prefix edits before replayed reasoning return HTTP 400 on flagship Claude models, whereas OpenAI (`gpt-6.2+`) silently removes the `reasoning` item on HTTP 200 and logs `input_transformations` [10][26]. Fourth, both platforms now support 4 explicit cache breakpoints and `1.25x`–`2.5x` write fees, yet OpenAI's `input_tokens` *includes* cached tokens while Anthropic's `input_tokens` *excludes* them [2][12][28]. Fifth, Anthropic offers zero-output-token character and page citations on user documents (`citations.enabled`) and `stop_reason: "refusal"` with server `fallbacks` [14][15]. OpenAI emits `annotations[]` only from server tools and returns refusals as `{type: "refusal"}` parts under `status: "completed"` [22][27][30].

**Key judgments and owned actions.** OpenAI is almost certain to confine new agentic features to `POST /v1/responses`, and both vendors are very unlikely to share a wire schema within 24 months. Confidence in both judgments is high given late-2026 parameter removals and model launches [4][17][19][26]. Section 9 assigns five implementation steps across engineering owners. Those steps adopt an append-only ordered block core, build native `/v1/messages` and `/v1/responses` adapters, enforce a model capability table, and normalize token counts. Section 8 flags three edge cases absent from vendor documentation.

## Contents

- [Terms used throughout](#terms-used-throughout)
- [1. Native adapters over an ordered block model preserve reasoning, caching, and tool loops](#1-native-adapters-over-an-ordered-block-model-preserve-reasoning-caching-and-tool-loops)
- [2. OpenAI splits inference across two endpoints while Anthropic unifies everything in /v1/messages](#2-openai-splits-inference-across-two-endpoints-while-anthropic-unifies-everything-in-v1messages)
- [3. Envelope, versioning, and role rules reject valid OpenAI requests with HTTP 400](#3-envelope-versioning-and-role-rules-reject-valid-openai-requests-with-http-400)
- [4. Content blocks, streaming events, and tool calls diverge in wire types and stop signals](#4-content-blocks-streaming-events-and-tool-calls-diverge-in-wire-types-and-stop-signals)
- [5. Reasoning replay, state management, and compaction fail in opposite directions](#5-reasoning-replay-state-management-and-compaction-fail-in-opposite-directions)
- [6. Prompt caching, token math, schemas, citations, and errors hide silent billing and parsing traps](#6-prompt-caching-token-math-schemas-citations-and-errors-hide-silent-billing-and-parsing-traps)
- [7. Key judgments separate event likelihood from evidentiary confidence](#7-key-judgments-separate-event-likelihood-from-evidentiary-confidence)
- [8. Documentation-only verification leaves three live edge cases untested](#8-documentation-only-verification-leaves-three-live-edge-cases-untested)
- [9. Owned implementation steps turn the comparison into working adapters](#9-owned-implementation-steps-turn-the-comparison-into-working-adapters)
- [References](#references)
- [Appendix A. Side-by-side wire payloads show a complete tool-calling reasoning turn](#appendix-a-side-by-side-wire-payloads-show-a-complete-tool-calling-reasoning-turn)
- [Appendix B. Stop reasons, terminal statuses, and HTTP error codes map asymmetrically](#appendix-b-stop-reasons-terminal-statuses-and-http-error-codes-map-asymmetrically)
- [Appendix C. Anthropic's OpenAI-compatible shim drops core production capabilities](#appendix-c-anthropics-openai-compatible-shim-drops-core-production-capabilities)

## Terms used throughout

Each specialist term carries one meaning throughout this report.

- **Messages API:** Anthropic's primary inference endpoint, `POST /v1/messages` on `https://api.anthropic.com` and cloud partner deployments [1][2].
- **Responses API:** OpenAI's flagship agentic inference endpoint, `POST /v1/responses` and `wss://api.openai.com/v1/responses` [22][23].
- **Chat Completions:** OpenAI's older turn-based endpoint, `POST /v1/chat/completions`, copied by third-party providers and local servers [21][32].
- **OpenAI shim:** Anthropic's non-production compatibility endpoint at `https://api.anthropic.com/v1/chat/completions` [17].
- **Caller:** The client library, application, agent harness, or API gateway sending HTTP requests and parsing responses.
- **Content block:** One typed object (discriminated by `"type"`) inside `messages[].content` in Anthropic's Messages API [2].
- **Item:** One typed polymorphic object inside `input[]` or `output[]` in OpenAI's Responses API [22].
- **Client tool:** A tool declared in `tools[]` that executes in the caller's environment and returns output on a later turn [8][24].
- **Server tool:** A tool executed on vendor infrastructure inside a single API turn (Anthropic calls these *server tools*; OpenAI calls them *built-in* or *hosted tools*) [8][25].
- **Reasoning replay:** Returning opaque vendor reasoning state (`thinking.signature` / `redacted_thinking.data` on Anthropic; `reasoning.encrypted_content` on OpenAI Responses) unchanged on subsequent turns [9][10][26].
- **Prefix check:** Verification that `system`, `tools`, and prior messages preceding a replayed reasoning block match the conversation prefix that produced it [10][26].
- **Zero Data Retention (ZDR):** An organizational agreement under which the vendor stores no prompt or completion payload after returning the HTTP response [13][29].
- **Likelihood scale:** Fixed ODNI ICD 203 probability terms used in Section 7: *very unlikely* (<10%), *unlikely* (10–35%), *roughly even chance* (35–65%), *likely* (65–90%), and *almost certain* (>90%).
- **Confidence scale:** Separate evidentiary ratings (*low*, *medium*, *high*) measuring documentation completeness and directness, never combined in one sentence with likelihood.

## 1. Native adapters over an ordered block model preserve reasoning, caching, and tool loops

Callers that integrate Claude alongside OpenAI should model each turn internally as an ordered list of typed blocks and speak native wire protocols. That design sends Anthropic traffic to the Messages API (`POST /v1/messages`) [2] and first-party OpenAI traffic to the Responses API (`POST /v1/responses`) [22]. It reserves Chat Completions (`POST /v1/chat/completions`) for third-party providers and local inference servers [21][32]. Keeping blocks in order preserves opaque payloads for reasoning replay and unlocks prompt caching that cuts repeated input costs by 90% to 97.5% [10][12][28].

Six engineering criteria govern this decision because cross-vendor mismatches either fail with HTTP 400 errors or degrade silently on HTTP 200 [4][15][32]. Table 1 defines those six criteria.

*Table 1. Six criteria for evaluating a multi-vendor inference integration across Anthropic and OpenAI.*

| Criterion | What it measures | Why it matters on the wire |
|---|---|---|
| Feature fidelity | Share of flagship models, server tools, multimodal inputs, and compaction modes the caller reaches | OpenAI blocks tool calls on six GPT-6 models in Chat Completions, and Anthropic's OpenAI shim omits `/v1/responses` [17][26] |
| Reasoning replay integrity | Ability to return signed or encrypted reasoning payloads in exact sequence without prefix errors | Anthropic returns HTTP 400 when history edits break a `thinking` block's `signature` on flagship models [10][15] |
| Prompt-cache economics | Access to explicit cache breakpoints, extended TTLs, cache pre-warming, and exact token accounting | Anthropic's OpenAI shim disables caching, forfeiting read rates of 0.025x to 0.10x of base input price [16][17] |
| Schema and refusal safety | Constrained JSON Schema decoding on outputs and tools, plus clean separation of refusals from text | Anthropic's OpenAI shim ignores tool `strict` and leaves `refusal` empty, whereas native routes isolate refusals [15][17][27] |
| Stateless and ZDR portability | Ability to run multi-turn tool loops under Zero Data Retention (ZDR) without vendor state lock-in | Both vendors exclude server-held threads and conversations from ZDR [13][29] |
| Maintenance surface | Volume of wire-translation code, streaming parsers, and per-model parameter rules the caller owns | Native adapters require three stream parsers and a model capability table for restricted fields [4][7][22][26] |

Teams that call both Anthropic and OpenAI choose among four architectures. Option A is the do-nothing baseline: keep one Chat Completions client and point it at Anthropic's OpenAI shim (`https://api.anthropic.com/v1/chat/completions`) [17]. Option B calls native endpoints at the edge, but flattens every assistant turn into separate `content`, `tool_calls`, and reasoning fields [32][33]. Option C stores an ordered block list (plus raw vendor blocks for lossless replay) and translates into native Messages API, Responses API, and Chat Completions payloads [2][22][33]. Option D hands the loop and state to vendor-hosted sessions: Anthropic Managed Agents (`/v1/agents` and `/v1/sessions`) and OpenAI stateful Responses (`store: true` or `/v1/conversations`) [18][29]. Table 2 scores all four options against the criteria in Table 1.

*Table 2. Comparison of four multi-vendor integration options against the six engineering criteria.*

| Option | Feature fidelity | Reasoning replay | Prompt caching | Schema and refusal safety | Stateless and ZDR portability | Maintenance surface |
|---|---|---|---|---|---|---|
| Option A: Do nothing (Anthropic OpenAI shim + OpenAI Chat Completions) | Fails: loses PDFs, citations, server tools, and GPT-6 Astra/Sol/Terra tool use [17][26] | Fails: shim strips thinking from replies and Chat Completions drops reasoning across turns [17][26] | Fails: shim disables prompt caching and Chat Completions lacks `12h` TTL and pre-warm [17][28] | Fails: shim ignores tool `strict`, rejects `json_object`, and leaves `refusal` empty [17] | Partial: stateless on wire, but drops encrypted reasoning needed on GPT-6 and Claude 5 [17][26] | Lowest: one Chat Completions HTTP client |
| Option B: Flatten turns into a Chat Completions internal struct | Partial: reaches native routes, but loses interleaved server-tool results [2][22][33] | Fails: splitting text, tools, and thinking breaks block order and prefix signatures [10][33] | High: supports native cache markers when serialized in deterministic order [12][28] | High: preserves native `strict` schemas, `stop_reason: "refusal"`, and `refusal` parts [11][15][27] | Partial: fails whenever interleaved thinking or compaction blocks require exact positions [10][13] | Medium: native HTTP adapters, one flat internal type, recurring ordering bugs [33] |
| Option C: Ordered block core with native wire adapters (Recommended) | Highest: full access to Messages API, Responses API, and legacy Chat Completions [2][21][22] | Highest: replays signed `thinking`, `redacted_thinking`, and `encrypted_content` in order [10][26] | Highest: supports 4 explicit breakpoints, pre-warming, diagnostics, and normalized token math [12][28] | Highest: full grammar enforcement, native refusal branches, and server-side fallbacks [11][15][27] | Highest: runs statelessly under ZDR on eligible models with portable local transcripts [10][26][29] | Medium-high: owns 3 wire translators and a model capability table [4][26][33] |
| Option D: Delegate loops to vendor-hosted stateful sessions | High on 1P cloud; Managed Agents and `/v1/conversations` absent on Bedrock and Vertex [18] | High within one vendor; session state cannot cross vendors mid-run [18][29] | High within session; Managed Agents adds `$0.08/session-hour` container runtime fees [16][18] | High: native schemas and permission policies per vendor [18][24] | Fails ZDR: Anthropic threads/sessions and OpenAI `/v1/conversations` are non-ZDR [13][18][29] | Low loop code, but two incompatible session, event, and sandbox control planes [18][23][29] |

Option A fails five of the six criteria. Anthropic documents its OpenAI shim as an evaluation convenience rather than a production interface [17]. Calling Claude through that shim drops prompt caching, strips thinking output, ignores tool `strict`, and returns HTTP 400 on PDF and audio parts [17]. Staying on Chat Completions for OpenAI also blocks frontier agent loops [19][26]. Starting with `gpt-5.4`, OpenAI Chat Completions rejects tool calls whenever `reasoning_effort` is not `"none"` [19][26]. Six active GPT-6 models (`gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-astra`, `gpt-6.2-sol`, and `gpt-6.3-astra`) forbid tool calling on Chat Completions altogether [26].

Option B reaches native endpoints but breaks reasoning replay. Both the Messages API and the Responses API interleave reasoning, commentary text, server-tool calls, and client-tool calls in one ordered array [2][22]. Separating those elements into three fields erases their original sequence [33]. When the caller rebuilds the assistant turn, Anthropic's prefix check detects the reordered blocks and returns HTTP 400 on `claude-fable-5-2`, `claude-mythos-5-2`, `claude-opus-5-6`, and `claude-sonnet-5-6` [10][15]. Option D fits single-vendor apps that do not need ZDR, but it locks transcripts inside incompatible session stores and blocks cross-vendor failover [18][29]. Option C alone satisfies every functional criterion while keeping transcript state portable.

## 2. OpenAI splits inference across two endpoints while Anthropic unifies everything in /v1/messages

Comparing Anthropic's Messages API to "the equivalent OpenAI API" requires examining two OpenAI routes, because OpenAI split inference across two endpoints while Anthropic kept one [1][19]. OpenAI's `POST /v1/chat/completions` is the older turn-based route that aggregators and local engines adopted as a compatibility baseline [21][32]. OpenAI's `POST /v1/responses` is its flagship agentic route, absorbing the retired Assistants API (`/v1/assistants`), which OpenAI shut down on `2026-08-26` [19]. Figure 1 illustrates how each vendor partitions core inference, utility endpoints, compatibility shims, and hosted agent runtimes.

*Figure 1. Endpoint partitioning across Anthropic and OpenAI as of 2026-12-23.*

```mermaid
flowchart TB
  subgraph Anthropic["Anthropic (api.anthropic.com)"]
    AM["POST /v1/messages<br/>Single core inference endpoint:<br/>chat, tools, server tools, thinking,<br/>caching, citations, compaction"]
    AU["Supporting GA endpoints:<br/>/v1/messages/count_tokens<br/>/v1/messages/batches<br/>/v1/files, /v1/models, /v1/skills"]
    AS["POST /v1/chat/completions<br/>Testing-only OpenAI shim<br/>(no caching, no thinking output,<br/>no /v1/responses)"]
    AMA["Managed Agents (beta, separate):<br/>/v1/agents, /v1/sessions,<br/>/v1/environments, /v1/vaults"]
    AU --> AM
  end

  subgraph OpenAI["OpenAI (api.openai.com)"]
    OR["POST /v1/responses (+ WSS)<br/>Flagship agentic endpoint:<br/>typed items, reasoning replay,<br/>server tools, state, compaction"]
    OU["Responses-tied & shared utilities:<br/>/v1/responses/input_tokens<br/>/v1/responses/compact, /v1/conversations<br/>/v1/batches, /v1/files, /v1/models"]
    OC["POST /v1/chat/completions<br/>Legacy turn-based endpoint:<br/>no reasoning replay, no server tools,<br/>GPT-5.4+/6.x tool bans"]
    OAG["Agents API (beta, separate):<br/>/v1/agents<br/>Managed Codex harness"]
    OU --> OR
  end
```

Functionally, OpenAI's Responses API is the true peer to Anthropic's Messages API, while Chat Completions covers a shrinking subset of OpenAI's catalog [2][19][22]. Between October and December 2026, OpenAI shut down `/v1/completions` base models, `o1`, `o3`, `o4-mini`, `gpt-4`, `gpt-3.5-turbo`, `/v1/prompts`, the `gpt-5` family (`2026-12-11`), and `/v1/fine_tuning/jobs` (`2026-12-15`) [19]. OpenAI also scheduled `gpt-4o` and `gpt-4.1` shutdown for `2027-01-14` [19]. On OpenAI's active GPT-6 lineup (led by `gpt-6.3-astra` at 1,050,000 context tokens), reasoning summaries, reasoning replay, server tools, background runs, WebSocket streaming, token counting, and compaction require `POST /v1/responses` [19][22][23][26]. Specialized `ResponsesOnlyModel` variants (`gpt-5.5-pro`, `*-cyber`, `*-rosalind`, `*-law`, and `*-healthcare`) reject Chat Completions outright [22]. Chat Completions keeps only seven exclusive features: `n > 1` choices, `prediction`, `logit_bias`, `seed`, `stop`, repetition penalties, and spoken audio output on `gpt-audio-1.5` [19][21][30]. Table 3 aligns the three endpoints across eight core capabilities.

*Table 3. Structural alignment across Anthropic Messages, OpenAI Responses, and OpenAI Chat Completions.*

| Capability | Anthropic `POST /v1/messages` | OpenAI `POST /v1/responses` | OpenAI `POST /v1/chat/completions` |
|---|---|---|---|
| Primary unit of payload | Alternating `messages[]` containing ordered `ContentBlock[]` [2] | Polymorphic `input[]` and `output[]` of 35+ typed `Item`s [22] | Non-alternating `messages[]` returning `choices[].message` [21] |
| Default state model | Stateless (`thread` beta optional, ~5m–1h in-memory) [6][13] | Stateful (`store: true` >=30 days by default; `store: false` opt-out) [22][29] | Stateless (`store` defaults to `false` on new orgs; no continuation ID) [21][29] |
| Transports offered | HTTP POST (JSON or named SSE) [1][7] | HTTP POST (JSON or named SSE) and multiplexed WebSocket (`wss://`) [22][23] | HTTP POST (JSON or unnamed `data:` SSE ending in `[DONE]`) [21] |
| Reasoning + client tools | Supported across all active Claude 4.x and 5.x/Fable models [8][9] | Supported across all active GPT-5.2+ and GPT-6.x models [24][26] | Blocked when `reasoning_effort != "none"` on GPT-5.4+; tools blocked on 6 GPT-6 models [19][26] |
| Reasoning replay | Signed `thinking` (`signature`) and `redacted_thinking` (`data`) blocks [9][10] | `reasoning` item with default-populated `encrypted_content` [22][26] | Unsupported; server discards chain of thought between turns [19][26] |
| Server tools | Web search, web fetch, code execution, tool search, beta MCP and advisor [8] | Web search, file search, code interpreter, MCP, image gen, shell, tool search, video read, clock [24][25] | None on general models (web search only on `*-search-api` models) [19][21] |
| Pre-flight token counter | `POST /v1/messages/count_tokens` (128 MB max) [1][14] | `POST /v1/responses/input_tokens` [23] | None (client-side `tiktoken` estimation only) [31] |
| Server-side compaction | Beta on-demand (`compact-2026-09-04`) and threshold (`compact-2026-01-12`) [13] | GA inline `context_management`, `compaction_trigger`, and `POST /v1/responses/compact` [29] | Unsupported [19][29] |

Anthropic keeps `POST /v1/messages` focused on single-request model execution, even when server tools run up to 10 internal model iterations during that call [1][8]. Anthropic isolates persistent server-hosted agent loops, cloud containers, credential vaults, and cron deployments in its separate beta Managed Agents API (`/v1/agents` and `/v1/sessions`) [1][18]. OpenAI's Responses API instead mixes stateless calls and stored server state (`store: true`, `previous_response_id`, `/v1/conversations`, and `background: true`) on one URL, while offering a beta Codex Agents API (`/v1/agents`) above it [22][23][29].

Cloud partner deployments add one more boundary for Anthropic callers. First-party `api.anthropic.com` (`128 MB` request cap), Claude Platform on AWS, Anthropic-managed Google Cloud, Microsoft Foundry, and Bedrock `bedrock-mantle` (`20 MB`–`32 MB` caps) preserve the `/v1/messages` wire shape [1][2]. Legacy Bedrock `bedrock-runtime` replaces plain SSE with binary event frames, and Google-managed Vertex AI moves `model` into the URL path and `anthropic_version` into the JSON body [2][7].

## 3. Envelope, versioning, and role rules reject valid OpenAI requests with HTTP 400

Copying headers, message roles, token caps, or sampling parameters directly from OpenAI to Anthropic triggers immediate HTTP 400 or 401 errors [2][4][5]. OpenAI accepts loose message ordering, optional output caps, and unversioned requests [20][21][22]. Anthropic requires explicit API version headers, mandatory output ceilings, strict role boundaries, and zero classical sampling parameters [2][4][6]. Table 4 contrasts these request-envelope rules across the three endpoints.

*Table 4. Request header, versioning, role, token-cap, and sampling differences across the three APIs.*

| Dimension | Anthropic `POST /v1/messages` | OpenAI `POST /v1/responses` | OpenAI `POST /v1/chat/completions` |
|---|---|---|---|
| Primary auth header | `Authorization: Bearer <token\|key>` (`x-api-key` legacy fallback for API keys only; OAuth tokens in `x-api-key` return 401) [1][4][5] | `Authorization: Bearer <key\|federated_token>` [20] | `Authorization: Bearer <key\|federated_token>` [20] |
| Tenant scoping headers | `anthropic-workspace-id` (required for org-scoped API keys); optional `anthropic-user-profile-id` [1][2] | Optional `OpenAI-Organization` and `OpenAI-Project` [20] | Optional `OpenAI-Organization` and `OpenAI-Project` [20] |
| API version header | Mandatory `anthropic-version` (`2026-10-21` current; `2023-06-01` prior) [1][4] | None on request (`openai-version: 2020-10-01` fixed response header) [20] | None on request (`openai-version: 2020-10-01` fixed response header) [20] |
| Feature-gate header | `anthropic-beta: flag1,flag2` (unknown or unauthorized value returns HTTP 400) [5] | None; preview tools and fields ship inline on rolling `/v1` schema [20][22] | None [20][21] |
| System / developer instructions | Top-level `system` (cached before `messages`) + mid-turn `role: "system"` on 13 models [2][6][12] | Top-level `instructions` (not persisted; uncached after `input` on GPT-6.2+) + `developer` items in `input` [22][28] | `developer` (preferred on reasoning models) or `system` messages anywhere in `messages[]` [21] |
| Turn ordering & prefill | Starts with `user`; consecutive same-role turns merge; trailing `assistant` prefill returns 400 on Claude 4.6+ [2][6][15] | Arbitrary item order; `assistant` messages carry optional `phase` (`commentary` \| `final_answer`) [22] | Arbitrary role order; multiple consecutive `user`, `developer`, or `tool` messages allowed [21] |
| Output token ceiling | Mandatory `max_tokens` (`>= 0`, no default; `0` pre-warms cache; `> 21,333` requires streaming in SDKs) [2][9][12] | Optional `max_output_tokens` (`>= 16`, defaults to model max output, e.g., 128,000) [22] | Optional `max_completion_tokens` (deprecated `max_tokens` fails on reasoning models) [21] |
| Sampling (`temperature`, `top_p`, `top_k`) | Removed in `2026-10-21`: any value (even `temperature: 1`) returns HTTP 400 on every model [4][9] | `temperature` and `top_p` return 400 when `reasoning.effort != "none"`; no `top_k` [22][26] | `temperature` and `top_p` return 400 when `reasoning_effort != "none"`; no `top_k` [21][26] |

### 3.1 Mandatory version and beta headers contrast with OpenAI's rolling /v1 surface

Both vendors now standardize on HTTP Bearer authentication while enforcing opposite versioning models [4][5][20]. Anthropic's late-2026 SDK updates (Python `2.0.0`, TypeScript `1.0.0`, Go `v2.0.0`, Java `3.0.0`, C# `13.0.0`, PHP `1.0.0`, Ruby `2.0.0`, and `ant` `2.0.0`) switched API keys to `Authorization: Bearer <key>` [4]. Anthropic still accepts Developer API keys in `x-api-key` as a legacy fallback [1][4]. However, sending an OAuth or Workload Identity Federation token in `x-api-key` returns HTTP 401, and organization-scoped keys require `anthropic-workspace-id` [1][5]. OpenAI accepts project keys and federated OIDC, SPIFFE, or X.509 tokens in `Authorization: Bearer`, with optional `OpenAI-Organization` and `OpenAI-Project` headers under a 64 KiB header cap [20].

Version negotiation separates the two platforms cleanly. Anthropic requires `anthropic-version` on every call so date-pinned versions can remove legacy parameters without breaking older clients [1][4]. Upgrading from `2023-06-01` to `2026-10-21` removes `temperature`, `top_p`, and `top_k`, bans direct `document` blocks in `assistant` turns, and rejects non-empty `citations` on `user` text blocks [4]. Note that Amazon Bedrock supports `2026-10-21` only on Claude 4.7 and newer models [4]. Anthropic also gates 18 preview features—such as compaction, message threads, context editing, task budgets, fallbacks, and MCP—behind `anthropic-beta` flags, returning HTTP 400 on unknown values [3][5]. OpenAI takes no request version header, returns a static `openai-version: 2020-10-01` response header, and versions behavior via dated model snapshots with at least 6 months GA deprecation notice [19][20].

### 3.2 System placement, role merging, and prefill bans break naive message arrays

System prompt placement produces opposite caching and persistence effects across the two vendors [12][28][29]. Anthropic renders top-level `system` ahead of `messages[]` (`tools` -> `system` -> `messages`), so a cache marker on `system` caches tools and instructions together [2][12]. Thirteen current Claude models (`claude-fable-5/5-1/5-2`, `claude-mythos-5/5-1/5-2`, `claude-opus-4-8/5/5-5/5-6`, `claude-sonnet-5-5/5-6`, and `claude-haiku-5-5`, excluding `claude-sonnet-5`) also accept GA mid-conversation `role: "system"` entries inside `messages[]` [6][12]. Anthropic enforces strict placement on those mid-turn `system` messages: they cannot sit at `messages[0]`, cannot separate `tool_use` from `tool_result`, and must follow a `user` turn or server-tool `assistant` turn [6][12]. Beta headers extend mid-turn `system` messages with one-turn `clear_at: "next_user_message"`, per-turn `output_config.effort`, and inline `tool_addition` or `tool_removal` blocks [3][6][12].

OpenAI treats system instructions differently on each route. Chat Completions replaces `system` with `role: "developer"` on reasoning models and permits `developer` messages at any position in `messages[]` [21]. The Responses API accepts both `role: "developer"` items inside `input[]` and a top-level `instructions` string, which carries two documented traps [22][28]. First, top-level `instructions` does not persist across `previous_response_id` turns, whereas a `developer` item in `input[]` stays in the chain [22][29]. Second, starting with `gpt-6.2`, OpenAI appends top-level `instructions` *after* `input[]` past every cache breakpoint and bills `instructions` at full uncached rates on every call [28]. Callers on GPT-6.2+ must put reusable instructions in `input[0]` as a `developer` message to get cache hits [28].

Assistant turn rules diverge as well. Anthropic merges consecutive `user` or `assistant` entries into one turn and requires `messages[0]` to be `user` (except after on-demand `compaction`) [2][13]. Every Claude 4.6+ and 5.x model rejects assistant prefill—ending `messages[]` with an `assistant` turn—with HTTP 400 [6][15]. Anthropic permits a trailing `assistant` message on modern models only when resuming `stop_reason: "pause_turn"` or redeeming a mid-stream `fallback_credit_token` [3][8][15]. OpenAI instead labels assistant message items in `POST /v1/responses` with `phase: "commentary" | "final_answer"` so stateless callers distinguish tool-loop preambles from final replies [22][26].

### 3.3 Token caps and removed sampling fields trigger immediate validation errors

Output-token limits differ in both field name and optionality. Anthropic mandates `max_tokens` (`>= 0`) on every `POST /v1/messages` request and defines no server default; omitting `max_tokens` returns HTTP 400 [2][15]. That cap bounds thinking tokens plus visible output per model call, though multi-iteration server-tool turns can exceed `max_tokens` in cumulative `usage.output_tokens` [2][9]. Sending `max_tokens: 0` runs prefill alone to warm the prompt cache [2][12]. Requesting `max_tokens > 21,333` without `stream: true` raises a client-side timeout error in Anthropic's official SDKs [9]. OpenAI makes `max_output_tokens` (`>= 16`, Responses) and `max_completion_tokens` (Chat Completions) optional, defaulting to the model's 128,000-token output ceiling while rejecting deprecated `max_tokens` on reasoning models [21][22].

Sampling parameters (`temperature`, `top_p`, `top_k`) now fail with HTTP 400 across flagship models on both vendors [4][9][26]. Under `anthropic-version: 2026-10-21`, Anthropic removed `temperature`, `top_p`, and `top_k` completely; even `temperature: 1` returns HTTP 400 on every Claude model [4]. Under legacy `2023-06-01`, Claude 4.7+ and 5.x models still return HTTP 400 on `temperature != 1`, `top_p != 0.99` (including `top_p: 1`), `top_k`, or `temperature` paired with `top_p` [9]. OpenAI rejects `temperature`, `top_p`, and `logprobs` whenever `effort != "none"`—so always-reasoning models (`gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.2-astra`, `gpt-6.2-sol`, and `gpt-6.3-astra`) never accept them [26].

## 4. Content blocks, streaming events, and tool calls diverge in wire types and stop signals

After a request passes validation, the three APIs structure replies, stream deltas, and correlate tool calls through incompatible schemas. Code built around Chat Completions assumptions—flat string content, `[DONE]` stream sentinels, stringified JSON arguments, separate `role: "tool"` messages, and a tool-specific finish status—breaks against both modern APIs [2][7][22][24].

### 4.1 Ordered content blocks and typed items replace flat Chat Completions choices

Chat Completions returns `choices[i].message`, which stores `content: string | null`, `refusal: string | null`, `tool_calls[]`, `annotations[]`, and `audio` in separate fields without recording inter-element order [21][33]. Both the Messages API and the Responses API drop `choices[]` (`n > 1` is absent on both) and return a single ordered polymorphic array, but at different nesting levels [2][22].

Anthropic's Messages API returns one `assistant` `Message` whose `content` array holds heterogeneous content blocks discriminated by `"type"` [2]. Those blocks cover `thinking`, `redacted_thinking`, `text`, `tool_use`, `server_tool_use`, server-tool results (`web_search_tool_result`, `web_fetch_tool_result`, `code_execution_tool_result`, `bash_code_execution_tool_result`, `text_editor_code_execution_tool_result`, `tool_search_tool_result`), and beta `advisor_tool_result`, `mcp_tool_use`, `mcp_tool_result`, `mcp_tool_listing`, `compaction`, and `fallback` [2][3].

OpenAI's Responses API instead returns `output: Item[]` at the top level of the `Response` object [22]. Rather than nesting everything inside one message, `output[]` sequences distinct items: `reasoning`, one or more `message` items (with `output_text`, `refusal`, and `phase`), and `function_call` [22]. It also holds server-tool call items (`web_search_call`, `file_search_call`, `code_interpreter_call`, `mcp_call`, `shell_call`, `apply_patch_call`, `image_generation_call`), `compaction`, and `configuration_update` [22]. Raw HTTP callers on `/v1/responses` must traverse `output[]` -> `message` -> `content[]` -> `output_text.text`, because `response.output_text` is an SDK-only computed property omitted from wire JSON [22].

### 4.2 Named SSE state machines replace data-only chunks and split usage differently

Streaming framing separates Chat Completions from both modern endpoints, while event granularity and usage placement separate Anthropic from OpenAI Responses [7][21][22]. Chat Completions sends unnamed `data:` JSON chunks ending in `data: [DONE]` and pads chunks with random `obfuscation` strings unless `stream_options.include_obfuscation` is `false` [21]. Chat Completions also omits `usage` unless the caller sets `stream_options.include_usage: true` [21]. Both the Messages API and the Responses API send named SSE events (`event: <name>`), omit `data: [DONE]`, and report token usage unconditionally [4][7][22]. Figure 2 compares their SSE lifecycles and tool-call continuations.

*Figure 2. Streaming SSE lifecycles and client tool-call handoffs in Anthropic `/v1/messages` versus OpenAI `/v1/responses`.*

```mermaid
sequenceDiagram
  participant C as Caller
  participant A as Anthropic POST /v1/messages
  participant O as OpenAI POST /v1/responses

  Note over C,A: Anthropic: 8 named SSE event types, 1-level block index
  C->>A: POST /v1/messages (stream: true)
  A-->>C: event: message_start (initial input/cache usage, speed, geo)
  A-->>C: event: content_block_start (index: 0, thinking) + thinking_delta + signature_delta + stop
  A-->>C: event: content_block_start (index: 1, tool_use, input: {}) + input_json_delta* + stop
  A-->>C: event: message_delta (stop_reason: "tool_use", cumulative output/thinking usage)
  A-->>C: event: message_stop
  C->>A: Next POST: assistant content[] + single user message with all tool_result blocks

  Note over C,O: OpenAI Responses: 54 named SSE event types, sequence_number, 2-level index
  C->>O: POST /v1/responses (stream: true)
  O-->>C: event: response.created -> response.in_progress (usage: null)
  O-->>C: event: response.output_item.added (reasoning) -> summary deltas -> output_item.done (encrypted_content)
  O-->>C: event: response.output_item.added (function_call) -> function_call_arguments.delta* -> output_item.done
  O-->>C: event: response.completed (status: "completed", full usage object)
  C->>O: Next POST: prior output[] items (or previous_response_id) + function_call_output items
```

Event granularity differs by an order of magnitude. Anthropic streams every block type through 8 event names (`message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`, `ping`, and `error`) [2][7]. Those events use one 0-based `index` and 6 delta types (`text_delta`, `input_json_delta`, `thinking_delta`, `signature_delta`, `citations_delta`, and beta `compaction_delta`) [2][3][7]. Anthropic delivers server-tool results, `redacted_thinking`, `fallback`, and on-demand `compaction` whole inside `content_block_start` [7][13]. OpenAI Responses defines 54 item-specific SSE events addressed by (`output_index`, `content_index`) and stamps each event with a monotonic `sequence_number` [22]. When a caller combines `background: true` and `stream: true` on OpenAI Responses, `GET /v1/responses/{id}?stream=true&starting_after={sequence_number}` resumes a dropped stream [29]. Anthropic offers beta Resumable Messages (`resumption: {type: "enabled"}`), returning a 24-hour token on `stop_details.resumption` [3]. OpenAI Responses also provides a persistent `wss://api.openai.com/v1/responses` WebSocket transport with 32 multiplexed `stream_id` lanes and mid-turn `response.steer` interruption, whereas Anthropic is HTTP-only [1][23].

Usage delivery and item finalization also differ during streaming. Anthropic splits usage across two events: `message_start.message.usage` carries initial input/cache counts plus `service_tier`, `speed`, and `inference_geo`, while `message_delta.usage` carries cumulative `output_tokens`, `thinking_tokens`, `server_tool_use`, and multi-iteration input updates [2][7]. Callers must merge `message_delta.usage` onto `message_start.message.usage` rather than replacing it [7]. OpenAI Responses sets `usage: null` until the terminal `response.completed` or `response.incomplete` event delivers the complete `usage` object [22]. Callers on OpenAI Responses must read `encrypted_content` from `response.output_item.done` (not `.added`, where it may be incomplete) and treat `response.output_text.done` as provisional until `response.completed` arrives [22]. On Anthropic, `signature_delta` arrives right before `content_block_stop`, and SDKs never auto-retry mid-stream `event: error` frames after HTTP 200 [7][15].

### 4.3 Tool schemas, argument types, result batching, and forced choice diverge on the wire

Tool loops expose eight distinct wire differences across the three endpoints, summarized in Table 5.

*Table 5. Client and server tool-calling mechanics across Anthropic Messages, OpenAI Responses, and OpenAI Chat Completions.*

| Tool mechanic | Anthropic `POST /v1/messages` | OpenAI `POST /v1/responses` | OpenAI `POST /v1/chat/completions` |
|---|---|---|---|
| Client function definition | Flat `{name, description, input_schema, strict?, eager_input_streaming?, defer_loading?, allowed_callers?, input_examples?}` [2][8] | Flat `{type: "function", name, description, parameters, strict?, defer_loading?, async?, allowed_callers?}` [22][24] | Nested `{type: "function", function: {name, description, parameters, strict?}}` [21][24] |
| Default when `strict` is omitted | Non-strict (`strict: false`) [8][11] | Attempts automatic strict normalization; falls back to `strict: false` if incompatible [24] | Non-strict (`strict: false`) [24] |
| Schema-less / freeform client tools | Fixed-name `bash_20250124`, `text_editor_20250728`, `memory_20250818`, `wait_20261101`; nameless `computer_toolset_20260801`, `browser_toolset_20260801` [8] | `custom` freeform string tool (optional `lark`/`regex` CFG), `computer`, local `shell`, `apply_patch` [24][25] | `custom` freeform string tool (optional `lark`/`regex` CFG) [24] |
| Call arguments wire type | Parsed JSON `object` in `tool_use.input` (streamed as `input_json_delta.partial_json` strings) [2][7] | JSON-encoded `string` in `function_call.arguments` [22][24] | JSON-encoded `string` in `tool_calls[].function.arguments` [21][24] |
| Call IDs and stop signal | One `id` (`toolu_...`); sets `stop_reason: "tool_use"` [2][15] | Dual IDs (`id: "fc_..."` item ID + `call_id: "call_..."`); sets **`status: "completed"`** [22][24] | One `id` (`call_...`); sets `finish_reason: "tool_calls"` [21] |
| Returning parallel tool results | **Single `role: "user"` message** holding all `tool_result` blocks before any `text` (`is_error: true` on failure; text, image, PDF, search_result allowed) [2][8] | Separate `function_call_output` items in `input[]` keyed by `call_id` (text, image, file, or audio output; no boolean error flag) [22][24] | Separate `role: "tool"` messages keyed by `tool_call_id` (**text-only** `content`; no boolean error flag) [21][24] |
| Forced tool choice & restrictions | `auto`, `any`, `tool`, `none` (`disable_parallel_tool_use: true` caps to 1); **`any` and `tool` return HTTP 400 on 8 flagship 5.x/Fable models** [8][15] | `auto`, `required`, `none`, named tool, `allowed_tools` subset (`parallel_tool_calls: false` caps to 1) [22][24] | `auto`, `required`, `none`, named function, `allowed_tools` (`parallel_tool_calls: false`); tools blocked with reasoning on GPT-5.4+ [21][24][26] |
| Programmatic & async tools | Python PTC in `code_execution_20260120`+ (`caller` tag + `container` ID, 4m timeout); GA async `status: "running"` + `wait_20261101` [2][8][18] | JS `programmatic_tool_calling` (`program` item + mandatory `fingerprint`); GPT-6 `async: true` non-blocking calls [24] | Unsupported [19][24] |

Four client-tool behaviors in Table 5 break naive translators. First, Anthropic returns `tool_use.input` as a parsed JSON object, whereas both OpenAI routes return `arguments` as a JSON-encoded string [2][21][22]. Callers must also validate schemas client-side when `strict` is false, or when Anthropic's `eager_input_streaming: true` streams unbuffered JSON chunks that `max_tokens` can truncate [8][24]. Second, Anthropic requires all parallel `tool_result` blocks inside one `role: "user"` message ahead of any user `text`, whereas OpenAI uses separate `role: "tool"` messages or `function_call_output` items [2][8][22]. Third, OpenAI Responses finishes client tool calls with `status: "completed"` rather than a tool-use status, so callers must scan `output[]` for `function_call` items [22]. Fourth, eight flagship Claude models (`claude-fable-5-1/5-2`, `claude-mythos-5-1/5-2`, `claude-opus-5-5/5-6`, and `claude-sonnet-5-5/5-6`) reject forced `tool_choice` (`any` and `tool`) with HTTP 400, whereas OpenAI Responses supports `"required"`, named tools, and cache-preserving `allowed_tools` subsets [8][15][24].

Both modern endpoints also execute server tools inside a single HTTP turn, pricing web search identically at `$10 / 1,000` searches plus input tokens [16][28]. Anthropic provides `web_search_20260318`, `web_fetch_20260318`, `code_execution_20260521` (1,550 free container-hours/month, then `$0.05/hr`), `tool_search_tool_regex_20251119` and `tool_search_tool_bm25_20251119` over `defer_loading: true` tools, beta `advisor_20260301`, and beta `mcp_servers` paired 1:1 with `mcp_toolset` [8][16]. When Anthropic's server loop hits 10 iterations, it returns `stop_reason: "pause_turn"`, which the caller resumes by echoing `response.content` as the final `assistant` turn [8][15][33]. OpenAI Responses provides 17 tool types—adding Vector Store `file_search`, `image_generation`, hosted or local `shell`, `apply_patch`, `mcp` with `mcp_approval_request`, `video_read`, `clock`, and `additional_tools` items—bounded by `max_tool_calls` [22][24][25].

## 5. Reasoning replay, state management, and compaction fail in opposite directions

Multi-turn loops depend on how each API controls internal reasoning, verifies replayed history, retains conversation state, and compacts long contexts. Both vendors moved to effort-steered adaptive reasoning and hid raw chain of thought, yet their replay checks and retention defaults work in opposite directions [9][10][26][29]. Table 6 contrasts these four mechanisms across the three endpoints.

*Table 6. Reasoning configuration, replay enforcement, server state, and compaction across Anthropic and OpenAI.*

| Mechanism | Anthropic `POST /v1/messages` | OpenAI `POST /v1/responses` | OpenAI `POST /v1/chat/completions` |
|---|---|---|---|
| Reasoning mode & effort | `thinking: {type: "adaptive"}` + `output_config.effort` (`low`..`max`; `budget_tokens` returns 400 on 4.7+/5.x) [9] | `reasoning: {effort, summary, mode, context}` (`none`, `minimal`, `low`..`max`; `none` returns 400 on 5 GPT-6 models) [26] | Scalar `reasoning_effort` (`none`..`max`; `gpt-6.3-astra` rejects `max` with HTTP 400) [26] |
| Raw CoT visibility & display | Raw CoT never exposed; `display` defaults to `"omitted"` (`""` text) on 4.7+/5.x, `"summarized"` opt-in [9] | Raw CoT never exposed; `reasoning.summary` (`auto`, `concise`, `detailed`) opt-in [26] | Raw CoT and summaries never returned [19][26] |
| Reasoning token billing | Billed as output tokens; counted in `usage.output_tokens_details.thinking_tokens` [2][9] | Billed as output tokens; counted in `usage.output_tokens_details.reasoning_tokens` [22][26] | Billed as output tokens; counted in `usage.completion_tokens_details.reasoning_tokens` [21][26] |
| Reasoning replay payload | `thinking` (`signature`) and `redacted_thinking` (`data`) blocks in `content[]` [9][10] | `reasoning` item with default-populated `encrypted_content` in `output[]` [22][26] | None; reasoning cannot cross turns [19][26] |
| Prefix-check failure mode | **Hard HTTP 400** by default on Fable 5.2, Mythos 5.1/5.2, Opus 5.6, Sonnet 5.6 (`drop_block` beta opt-in) [10][15] | **Silent HTTP 200 removal** on GPT-6.2+, logged in `response.input_transformations[]` (`400` only on corrupt ciphertext) [26][31] | Not applicable (no reasoning replay) [26] |
| Server-stored state | Stateless default; beta `thread` (`message-threads-2026-08-12`) holds ~5m–1h in memory (non-ZDR) [6][13] | **`store: true` default** (>=30 days); `previous_response_id` and durable `/v1/conversations` (non-ZDR) [22][29] | `store` defaults to `false` on new orgs; logging only, no continuation parameter [21][29] |
| Async / long-horizon execution | Advisory `output_config.task_budget` (`>=20,000` tokens, beta) + Resumable Messages (`15..60` min) [3][13] | `background: true` (`soonest`, `2h` at 30% off, `8h` at 40% off) + `persistent` `24h` reasoning (`clock` tool) [26][29] | Unsupported [19][29] |
| Context compaction | Beta on-demand (`compact-2026-09-04`, readable + `signature`) and threshold (`compact-2026-01-12`) + `context_management` clearing [13] | GA inline `context_management`, `compaction_trigger`, and `POST /v1/responses/compact` (opaque `encrypted_content`) + `truncation: "auto"` [29] | Unsupported [19][29] |

### 5.1 Adaptive effort controls replace fixed token budgets while hiding raw reasoning

Neither vendor exposes raw chain-of-thought tokens on any active model, and both bill internal reasoning at standard output rates [9][26]. Anthropic retired fixed thinking budgets (`thinking: {type: "enabled", budget_tokens: N}`) on Claude 4.7+ and 5.x models, returning HTTP 400 if sent [9][15]. Current Claude models run `thinking: {type: "adaptive"}`, and nine flagship models (`claude-fable-5/5-1/5-2`, `claude-mythos-5/5-1/5-2`, `claude-opus-5-5/5-6`, and `claude-sonnet-5-6`) also reject `thinking: {type: "disabled"}` with HTTP 400 [9]. Only `claude-sonnet-5-5` accepts `thinking: {type: "between_tools"}` at effort `high` or below [9]. Callers control depth via `output_config.effort` (`low` through `max`), which defaults to `medium` on Opus 5.5/5.6, Sonnet 5.6, and Haiku 5.5 and `high` elsewhere [9]. Furthermore, `thinking.display` defaults to `"omitted"` on Claude 4.7+ and 5.x models, returning empty `thinking: ""` strings unless the caller requests `"summarized"` (or beta `"updates"` / `"titles"`) [9]. On Opus 5.6 and Sonnet 5.6, a separate model writes the `"summarized"` text and emits it only after reasoning finishes [9].

OpenAI exposes seven effort levels (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`) through `reasoning.effort` on Responses and `reasoning_effort` on Chat Completions [26]. Five GPT-6 models (`gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.2-astra`, `gpt-6.2-sol`, and `gpt-6.3-astra`) reject `effort: "none"` with HTTP 400 and default to `medium` [26]. On `POST /v1/responses`, callers can opt into `reasoning.summary` (`auto`, `concise`, `detailed`), enable `reasoning.mode: "pro"` on GPT-5.6 through GPT-6.2, set `reasoning.context` (`auto`, `current_turn`, `all_turns`), and change effort mid-conversation without cache resets via `configuration_update` items [26]. For long-horizon tasks, Anthropic injects an advisory token countdown through beta `output_config.task_budget` (`>= 20,000` tokens) [13]. OpenAI instead offers experimental 24-hour persistent reasoning on `gpt-6.3-astra` paired with the `clock` server tool [26].

### 5.2 Prefix-bound reasoning replay raises HTTP 400 on Anthropic and drops silently on OpenAI

Stateless reasoning loops must echo encrypted vendor state in exact order, and history edits produce opposite outcomes across the two APIs [10][26]. Anthropic stores encrypted reasoning in `thinking.signature` and safety-filtered blocks in `redacted_thinking.data` [9]. OpenAI's Responses API populates `reasoning.encrypted_content` by default on every reasoning item, making the legacy `include: ["reasoning.encrypted_content"]` parameter optional [22][26]. Both platforms bind encrypted reasoning to the producing organization or cloud account and drop blocks silently across unlinked accounts [10][26].

Editing an earlier turn—altering one word of a tool description, deleting a message, or removing a reminder—triggers opposite prefix-check behaviors [10][26]. Anthropic fingerprints `system`, `tools`, and all prior `messages` inside `thinking.signature` [10]. When the caller leaves `prefix_mismatch_behavior` unset, any prefix edit causes an HTTP 400 error on `claude-fable-5-2`, `claude-mythos-5-1/5-2`, `claude-opus-5-6`, and `claude-sonnet-5-6` [10][15]. The same edit may also return HTTP 400 on `claude-fable-5-1`, `claude-opus-5-5`, `claude-sonnet-5-5`, and `claude-haiku-5-5` [10]. Harnesses that edit history on Anthropic must pass beta `thinking-binding-controls-2026-08-01` with `prefix_mismatch_behavior: "drop_block"`, which drops mismatched blocks and logs `input_transformations[]` [3][10]. OpenAI (`gpt-6.2+`) defaults to silent removal: prefix edits, `safety_identifier` changes, or model downgrades strip the `reasoning` item on HTTP 200 and populate `response.input_transformations`, raising HTTP 400 `invalid_encrypted_content` only on corrupted ciphertext [26][31].

### 5.3 Stateless defaults on Anthropic invert OpenAI's 30-day response retention and compaction

Server retention defaults are inverted between the Messages API and the Responses API [6][13][29]. Anthropic's Messages API is stateless by default, preserving ZDR on eligible models—though `claude-fable-5-2` and `claude-opus-5-6` require 30-day retention and return HTTP 400 for ZDR organizations without special authorization [6][15]. Anthropic's beta `thread` parameter (`message-threads-2026-08-12`) caches history in memory for roughly 5 minutes to 1 hour so `thread: {type: "continue", previous_message_id}` sends only new turns [13]. However, Anthropic threads expire unpredictably (`404 thread_not_found`), allow continuing each message ID only once, reject `system` and `tools` on continuations, and are non-ZDR [13]. OpenAI's Responses API defaults to `store: true` (`>= 30` days retention) unless ZDR or `store: false` overrides it [22][29]. Chaining via `previous_response_id` saves upload bandwidth, but OpenAI still bills every prior input token in the chain [29]. OpenAI also offers durable non-ZDR `/v1/conversations` and `background: true` async jobs, whose `"2h"` and `"8h"` windows discount tokens by 30% and 40% even under ZDR [29].

Server-side context compaction differs in both release status and summary visibility [13][29]. OpenAI offers three GA compaction paths on `POST /v1/responses`—inline `context_management`, inline `compaction_trigger` items, and standalone `POST /v1/responses/compact`—all emitting opaque `{type: "compaction", encrypted_content: "..."}` items compatible with ZDR [29]. Inline compaction also re-emits active `configuration_update` items automatically [29]. Anthropic offers two beta compaction modes [3][13]. On-demand compaction (`compact-2026-09-04`, `compaction: {type: "summarize"}`) returns a readable summary plus `signature` (`stop_reason: "compaction"`) placed at `messages[0]` [13]. Threshold compaction (`compact-2026-01-12`, default `150,000` tokens) instead emits an inline `compaction` block with `encrypted_content` [3][13]. Anthropic also provides beta deterministic pruning (`context-management-2025-06-27`) via `clear_tool_uses_20250919` and `clear_thinking_20251015` [3][13].

## 6. Prompt caching, token math, schemas, citations, and errors hide silent billing and parsing traps

Requests that return HTTP 200 still diverge in prompt caching, token-usage formulas, JSON Schema subsets, document citations, and refusal payloads [11][12][14][15][27][28]. Table 7 compares those six operational surfaces alongside HTTP error codes and batch APIs.

*Table 7. Prompt caching, token math, structured outputs, citations, refusals, errors, and batching.*

| Operational axis | Anthropic `POST /v1/messages` | OpenAI `POST /v1/responses` | OpenAI `POST /v1/chat/completions` |
|---|---|---|---|
| Cache breakpoints & TTLs | Up to 4 explicit `cache_control` markers or top-level auto-cache (`5m` at `1.25x` write, `1h` at `2.0x` write; `512`–`4,096` tok min) [12][16] | GPT-5.6/6.x: implicit OR up to 4 explicit `prompt_cache_breakpoint`s (`30m` at `1.25x` write, `12h` at `2.5x` write; `1,024` tok min, exact boundary); pre-5.6: implicit `1.0x` write, 128-tok rounding [28] | GPT-5.6/6.x: implicit or explicit (`30m` `1.25x` write only; no `12h` request TTL, no `prewarm`, no diagnostics); pre-5.6: implicit `1.0x` write [28] |
| Cache read multiplier | `0.025x` (Fable/Mythos 5.1–5.2), `0.05x` (Opus/Sonnet 5.5–5.6), `0.10x` (other Claude models) [16] | `0.05x` (GPT-6.1/6.2/6.3 Astra/Sol/Terra), `0.10x` (GPT-5.1..5.6, GPT-6 Sol/Luna/Astra), `0.25x` (GPT-4.1), `0.50x` (GPT-4o) [28] | Same per-model read multipliers as Responses (long-context >272K doubles input/cache rates on GPT-6.x) [28] |
| Input token formula (`usage`) | **Exclusive:** `total_input = input_tokens + cache_read_input_tokens + cache_creation_input_tokens` [2][12] | **Inclusive:** `total_input = input_tokens`; `uncached = input_tokens - cached_tokens - cache_write_tokens` [28] | **Inclusive:** `total_input = prompt_tokens`; `uncached = prompt_tokens - cached_tokens - cache_write_tokens` [21][28] |
| Structured output config | `output_config: {format: {type: "json_schema", schema}}` (no `json_object` mode; incompatible with `citations`, returns 400) [11][14] | `text: {format: {type: "json_schema", name, strict: true, schema}}` (also supports legacy `json_object`) [22][27] | `response_format: {type: "json_schema", json_schema: {name, strict: true, schema}}` (plus `json_object`) [21][27] |
| Grounded citations | Native zero-output-token spans (`char_location`, `page_location`, `content_block_location`) on user PDFs/text + web/RAG [14] | `annotations[]` (`url_citation`, `file_citation`, `container_file_citation`) **only from server tools**; direct `input_file` PDFs return `[]` [22][30] | `url_citation` only on search models; no PDF/document span citations [21][30] |
| Multimodal modalities | Images (`<=600`), PDFs (`<=600` pages), plain/custom text; **no audio or video** [14] | Images, PDFs, `.docx`/`.pptx`/`.xlsx`/`.csv`/code, audio in (`gpt-6.3-astra`), agentic `video_read`; **text out only** [30] | Images, PDFs (no URL/detail), synchronous **audio in and out** (`gpt-audio-1.5`); no video [21][30] |
| Safety refusal signal | `stop_reason: "refusal"` + `stop_details: {category, explanation}` + beta `fallbacks` [15] | `status: "completed"` + `{type: "refusal", refusal: "..."}` content part (classifier cutoffs set `incomplete` / `content_filter`) [22][27] | `choices[].message.refusal` string (`content: null`; classifier cutoffs set `finish_reason: "content_filter"`) [21][27] |
| Overload status & Batch input | HTTP `529 overloaded_error`; inline JSON array (`<=100k` reqs / `256 MB`, multi-model) at `POST /v1/messages/batches` [15][16] | HTTP `503 server_is_overloaded`; uploaded single-model `.jsonl` file (`<=50k` reqs / `200 MB`) at `POST /v1/batches` [31] | HTTP `503 server_is_overloaded`; uploaded single-model `.jsonl` file at `POST /v1/batches` [31] |

### 6.1 Prompt caching converged on explicit breakpoints while reversing input-token math

OpenAI's GPT-5.6 and GPT-6.x models adopted explicit cache breakpoints and cache-write fees much like Anthropic's, while keeping opposite input-token formulas [12][28]. Anthropic allows up to 4 `cache_control: {type: "ephemeral", ttl?: "5m" | "1h"}` markers across `tools` -> `system` -> `messages` (or top-level auto-caching, using 1 slot with a 20-position lookback) [12]. Anthropic requires 512 minimum tokens on Claude 5.x/Fable (up to 4,096 on Opus 4.6/Haiku 4.5), bills writes at `1.25x` (`5m`) or `2.0x` (`1h`), and bills reads at `0.025x` to `0.10x` [12][16]. Callers on Anthropic pre-warm caches with `max_tokens: 0` and diagnose misses via `diagnostics.previous_message_id` [12]. On `gpt-5.6-*` and `gpt-6-*` through `gpt-6.3-astra`, OpenAI supports both implicit caching and up to 4 explicit `prompt_cache_breakpoint` markers at exact boundaries (`>= 1,024` visible tokens) [28]. Those OpenAI models bill writes at `1.25x` (`30m`) or `2.5x` (`12h`, Responses only) and bill reads at `0.05x` to `0.10x` [28]. OpenAI also doubles all input and cache rates past 272,000 input tokens and adds `prewarm: true` and `prompt_cache_diagnostics` on Responses [28]. Older pre-5.6 OpenAI models still use implicit 128-token-rounded caching with no write fee [28].

Token-accounting formulas remain inverted between the two vendors [2][12][28]. Anthropic's `usage.input_tokens` counts **only uncached tokens after the last breakpoint**, so total prompt tokens equal `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` [2][12]. OpenAI's `input_tokens` (or `prompt_tokens`) **includes** cache reads and cache writes, so uncached tokens equal `input_tokens - cached_tokens - cache_write_tokens` (`12,000 - 4,000 - 7,000 = 1,000` in OpenAI's guide) [28]. Applying OpenAI's subtraction to Anthropic produces negative token counts on cache hits, while applying Anthropic's addition to OpenAI double-counts every cached prefix [32].

### 6.2 Structured schemas and native document citations impose asymmetric constraints

Both vendors enforce constrained JSON Schemas at GA—Anthropic via `output_config.format`, OpenAI Responses via `text.format`, and Chat Completions via `response_format`—under incompatible schema subsets [11][27]. OpenAI mandates root `type: "object"`, bans root `anyOf` and all `allOf`, requires `additionalProperties: false`, and forces **every property into `required`** (using `["string", "null"]` for optional fields), while supporting recursive `$defs` and numeric bounds [27]. Anthropic lets callers omit optional keys from `required` and accepts `allOf`, but rejects recursive `$defs`, `oneOf`, and numeric `minimum`/`maximum` with HTTP 400 [11]. Anthropic also caps `strict: true` tools at 256 per request (180-second grammar compile timeout, cached 24 hours; bursts can trigger `429 schema_compilation_rate_limit_exceeded`), adds `stop_reason: "schema_enforcement_failed"` on post-5.5 models, and omits schema-free `json_object` mode [11][15].

Citations and multimodal formats cover opposite use cases [14][30]. Setting `citations: {enabled: true}` across user `document` or `search_result` blocks on Anthropic splits replies into cited `text` blocks with 0-indexed `char_location`, 1-indexed PDF `page_location`, or `content_block_location` spans [14]. Anthropic omits `cited_text` from `output_tokens` billing, though combining document citations with `output_config.format` returns HTTP 400 [11][14]. OpenAI emits `annotations[]` (`url_citation`, `file_citation`, `container_file_citation`, `file_path`) **only** from server tools; direct `input_file` PDFs return `annotations: []`, and `file_citation` carries no page or character offsets [22][30]. Conversely, OpenAI Responses ingests `.docx`, `.pptx`, `.xlsx`, `.csv`, `input_audio`, and `video_read` (`gpt-6.3-astra`), and Chat Completions outputs audio (`gpt-audio-1.5`), while Anthropic `/v1/messages` accepts only images (`<= 600`) and PDF or text documents (`<= 600` pages) [14][30].

### 6.3 Refusal signals, error envelopes, and batch endpoints require distinct client branches

Safety refusals follow different response paths on the two platforms [15][27]. Anthropic returns HTTP 200 with `stop_reason: "refusal"` and `stop_details: {type: "refusal", category, explanation}` across six categories (`cyber`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`, `cryptanalysis`) [15]. Anthropic also provides beta `fallbacks` (`server-side-fallback-2026-07-01`) to re-run refused turns on a backup model inside the same request [3][15]. OpenAI avoids a refusal stop reason so JSON parsers never read refusal prose as output: Responses returns `status: "completed"` with a `{type: "refusal"}` part, and Chat Completions populates `message.refusal` with `content: null` [21][22][27].

Error envelopes and HTTP status codes also diverge [15][31]. Anthropic returns `{"type": "error", "error": {"type": "...", "message": "...", "details"?: {"error_code": "..."}}, "request_id": "req_..."}` with no `param` field, using HTTP `529 overloaded_error` for capacity spikes and `enforced_spend_limit_reached` (no `retry-after`) for monthly caps [2][15]. OpenAI returns `{"error": {"message": "...", "type": "...", "param": "...", "code": "..."}}`, uses HTTP `503 server_is_overloaded` for overload, and splits HTTP 429 across nine `error.code` values separating retryable rate limits (`rate_limit_exceeded`, `slow_down`, `flex_unavailable`) from non-retryable spend caps (`credit_balance_exhausted`, `*_spend_limit_exceeded`, `billing_not_active`) [31]. Both vendors' SDKs respect `x-should-retry: false` and never retry mid-stream SSE errors [15][20].

Asynchronous batch processing offers a 50% token discount and 24-hour SLA on both platforms through different submission workflows [16][31]. Anthropic's `POST /v1/messages/batches` accepts an inline JSON `requests[]` array in one call (`<= 100,000` requests or `256 MB`, multi-model allowed, 29-day retention, absent on Bedrock/Vertex/Foundry) [16][18]. OpenAI's `POST /v1/batches` requires uploading a single-model `.jsonl` file (`<= 50,000` requests or `200 MB`) to `POST /v1/files`, polling `GET /v1/batches/{id}`, and downloading `output_file_id` and `error_file_id` files (ineligible for ZDR) [29][31].

## 7. Key judgments separate event likelihood from evidentiary confidence

Four forward-looking judgments guide adapter architecture over the next 12 to 24 months. Each judgment states event likelihood and evidentiary confidence in separate sentences using the scales in *Terms used throughout*.

**Judgment 1 — Chat Completions obsolescence for frontier OpenAI agents.** OpenAI is almost certain to restrict future reasoning and agentic features to `POST /v1/responses` rather than `POST /v1/chat/completions` over the next 12 months. Confidence in this judgment is high [19][26]. OpenAI sunset `/v1/assistants` (`2026-08-26`), scheduled `gpt-4o` and `gpt-4.1` shutdown (`2027-01-14`), banned reasoning-with-tools on Chat Completions from `gpt-5.4` onward, and blocked Chat Completions tools on six GPT-6 models [19][26]. OpenAI adding `encrypted_content` replay or GPT-6 Astra tool support to Chat Completions would reverse this indicator.

**Judgment 2 — Strict append-only history checks across frontier models.** Both vendors are likely to expand prefix checks on replayed reasoning across future model tiers, penalizing harnesses that edit mid-conversation messages in place. Confidence in this judgment is high [6][10][24][26]. Anthropic enforces HTTP 400 prefix checks on `claude-fable-5-2`, `claude-mythos-5-2`, `claude-opus-5-6`, and `claude-sonnet-5-6`, while OpenAI strips mismatched prefixes on `gpt-6.2+` and added `configuration_update` and `additional_tools` items [6][10][24][26]. Either vendor removing prefix binding from new flagship releases would overturn this forecast.

**Judgment 3 — Persistent wire-schema divergence despite feature parity.** Anthropic and OpenAI are very unlikely to adopt a shared wire schema for streaming events, tool results, or token accounting within 24 months. Confidence in this judgment is high: Anthropic's `2026-10-21` version and OpenAI's GPT-6.x `/v1/responses` updates both deepened vendor-specific item schemas, and Anthropic explicitly keeps its OpenAI shim non-production without `/v1/responses` [4][17][22]. Anthropic launching a production `/v1/responses` shim with caching and signed thinking would falsify this judgment.

**Judgment 4 — Portability limits of vendor-encrypted compaction.** Multi-vendor harnesses that rely solely on server-side compaction (`POST /v1/responses/compact` or Anthropic `compact_20260112`) have a roughly even chance of hitting cross-model portability failures when switching vendors mid-session. Confidence in this judgment is medium: published `2026-12-23` docs confirm that compaction blocks carry vendor-bound signatures or ciphertexts, but neither vendor publishes cross-model failure rates after compaction [10][13][29]. OpenAI exposing plaintext summary text inside `compaction` items (matching Anthropic's `compact-2026-09-04` readable `content`) would reduce this lock-in risk.

## 8. Documentation-only verification leaves three live edge cases untested

This study read 49 official Anthropic Markdown specifications (`platform.claude.com`) and 75 official OpenAI Markdown guides and API references (`developers.openai.com`) on `2026-12-23`, cross-checked against workspace dossiers from `2026-10-28` and `2026-11-22` [1][19][32][33]. This study executed and billed zero live API calls. Relying on published specifications without live traffic introduces three explicit limits.

First, three edge-case wire behaviors remain `not in the sources`. OpenAI's guides state that six GPT-6 models require Responses for tool calling and that `gpt-5.4+` rejects Chat Completions tools when `reasoning_effort != "none"` [26]. However, the exact HTTP status and `error.code` returned by `POST /v1/chat/completions` in those cases are `not in the sources` [26][33]. Similarly, when a model populates `choices[0].message.refusal` on first-party OpenAI Chat Completions, whether `finish_reason` equals `"stop"` or `"content_filter"` is `not in the sources` (classifier cutoffs document `"content_filter"`, while model-written refusal `finish_reason` goes unstated) [21][27][33]. Finally, Anthropic's fallback prose mentions a `connector_text` block for inter-tool text, but its standalone JSON schema is `not in the sources` [3][15].

Second, vendor rollout gates vary by organization cohort and cloud provider. Anthropic documents that unset `prefix_mismatch_behavior` on `claude-opus-5-5` and `claude-sonnet-5-5` *"might or might not"* return HTTP 400 depending on account cohort and a `2026-08-31` Bedrock/Vertex cutoff [10]. Callers must run live smoke probes under their own credentials to verify cohort behavior.

Third, rapid model churn dates static parameter tables within weeks. Between `2026-11-22` and `2026-12-23`, Anthropic shipped `claude-opus-5-6` and `claude-sonnet-5-6`, promoted `schema_enforcement_failed` to GA, and added `cryptanalysis` refusal categories [3][15][16]. In the same month, OpenAI launched `gpt-6.3-astra`, retired `gpt-5`, `o3`, `/v1/prompts`, and `/v1/fine_tuning/jobs`, and documented `invalid_encrypted_content` [19][26][31]. Harnesses should pair static rules with `GET /v1/models` metadata (`capabilities` on Anthropic; `shutdown_date` on OpenAI) [14][19].

## 9. Owned implementation steps turn the comparison into working adapters

Implementing Option C divides into five concrete engineering deliverables. Table 8 assigns each step to an owner role, specifies the artifact to build, and states the verification test.

*Table 8. Actionable implementation plan by owner, deliverable, and verification check.*

| # | Owner | Action and deliverable | Verification check |
|---|---|---|---|
| 1 | Core Harness / Engine Lead | Replace flat Chat-Completions assistant structs with an ordered `Block[]` turn model and an append-only transcript rule that preserves opaque replay payloads (`signature`, `redacted_thinking.data`, `encrypted_content`, `phase`, `compaction`) in exact order. | Five-turn tool + thinking loop on `claude-opus-5-6` and `gpt-6.3-astra` (`store: false`) completes with zero HTTP 400 errors and zero `input_transformations` drops. |
| 2 | Anthropic Adapter Engineer | Build native `POST /v1/messages` on `anthropic-version: 2026-10-21` using `Authorization: Bearer`, mandatory `max_tokens`, stripped sampling fields, single-`user`-message `tool_result` batching, merged SSE `usage`, `pause_turn` continuation, and `fallbacks: "default"`. | Integration suite passes streaming tool calls, `stop_reason: "refusal"` fallback, `pause_turn` resume, and mid-turn `role: "system"` injection with zero calls to `/v1/chat/completions`. |
| 3 | OpenAI Adapter Engineer | Build native `POST /v1/responses` (`store: false` default) alongside legacy `POST /v1/chat/completions` for local engines; put system prompts in `input[0]` (`role: "developer"`) instead of uncached `instructions`; detect tool calls via `output[]` `function_call` items; read `encrypted_content` on `response.output_item.done`. | Integration suite runs parallel `function_call` + `reasoning` turns on `gpt-6.3-astra`, confirms `cached_tokens > 0` on turn 2, and routes `{type: "refusal"}` parts without JSON parse failures. |
| 4 | Platform / Capability Maintainer | Maintain a per-model capability table (backed by `GET /v1/models`) that strips unsupported settings pre-dispatch: forced `tool_choice` (`any`/`tool`) on the 8 restricted Claude models, `thinking: disabled` on always-thinking models, and sampling params during reasoning. | Unit matrix across active Claude 4.5–5.6/Fable 5.2 and OpenAI GPT-5.2–6.3 models produces zero preventable `invalid_request_error` or `unsupported_value` 400s. |
| 5 | Cost & Telemetry Engineer | Normalize adapter `usage` into three disjoint counters (`uncached_input_tokens`, `cache_read_tokens`, `cache_write_tokens`), subtracting `cached_tokens + cache_write_tokens` from OpenAI's inclusive `input_tokens` while keeping Anthropic's exclusive `input_tokens` direct. | Fixture with `12,000` total prompt tokens (`4,000` read, `7,000` write, `1,000` uncached) reports `1,000` uncached and `12,000` total tokens across both adapters. |

## References

All vendor documentation URLs below were fetched and verified as primary Markdown specifications on `2026-12-23` unless noted otherwise. OpenAI documentation URLs under `https://platform.openai.com/docs/...` redirect to canonical Markdown specifications at `https://developers.openai.com/api/...`.

1. Anthropic, *API Overview*, `https://platform.claude.com/docs/en/api/overview` (read 2026-12-23).
2. Anthropic, *Create a Message (`POST /v1/messages`)*, `https://platform.claude.com/docs/en/api/messages/create` (read 2026-12-23).
3. Anthropic, *Create a Message — Beta (`POST /v1/messages?beta=true`)*, `https://platform.claude.com/docs/en/api/beta/messages/create` (read 2026-12-23).
4. Anthropic, *Versions* and *Migrating to API version `2026-10-21`*, `https://platform.claude.com/docs/en/api/versioning` and `https://platform.claude.com/docs/en/api/migration-2026-10-21` (read 2026-12-23).
5. Anthropic, *Authentication* and *Beta Headers*, `https://platform.claude.com/docs/en/manage-claude/authentication` and `https://platform.claude.com/docs/en/api/beta-headers` (read 2026-12-23).
6. Anthropic, *Working with Messages* and *Mid-conversation System Messages*, `https://platform.claude.com/docs/en/build-with-claude/working-with-messages` and `https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages` (read 2026-12-23).
7. Anthropic, *Streaming Messages*, `https://platform.claude.com/docs/en/build-with-claude/streaming` (read 2026-12-23).
8. Anthropic, *Define Tools*, *Tool Reference*, *Programmatic Tool Calling*, and *MCP Connector*, `https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools`, `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference`, `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`, and `https://platform.claude.com/docs/en/agents-and-tools/mcp-connector` (read 2026-12-23).
9. Anthropic, *Thinking*, *Thinking Configuration Reference*, *Thinking Blocks Reference*, and *Effort*, `https://platform.claude.com/docs/en/build-with-claude/thinking`, `https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration`, `https://platform.claude.com/docs/en/build-with-claude/thinking/reference/blocks`, and `https://platform.claude.com/docs/en/build-with-claude/effort` (read 2026-12-23).
10. Anthropic, *Preserved Thinking* and *Prefix Checks*, `https://platform.claude.com/docs/en/build-with-claude/preserved-thinking` and `https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks` (read 2026-12-23).
11. Anthropic, *Structured Outputs*, *Schema Rules*, and *Troubleshooting*, `https://platform.claude.com/docs/en/build-with-claude/structured-outputs`, `https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules`, and `https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting` (read 2026-12-23).
12. Anthropic, *Prompt Caching* and *Cache Diagnostics*, `https://platform.claude.com/docs/en/build-with-claude/prompt-caching` and `https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics` (read 2026-12-23).
13. Anthropic, *Compaction*, *On-Demand Compaction*, *Threshold Compaction*, *Context Editing*, *Task Budgets*, and *Message Threads*, `https://platform.claude.com/docs/en/build-with-claude/compaction`, `https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand`, `https://platform.claude.com/docs/en/build-with-claude/compaction-threshold`, `https://platform.claude.com/docs/en/build-with-claude/context-editing`, `https://platform.claude.com/docs/en/build-with-claude/task-budgets`, and bundled `claude-api` reference `2.1.348` `shared/message-threads.md` (read 2026-12-23).
14. Anthropic, *Vision*, *PDF Support*, *Citations*, *Files API*, *Token Counting*, and *List Models*, `https://platform.claude.com/docs/en/build-with-claude/vision`, `https://platform.claude.com/docs/en/build-with-claude/pdf-support`, `https://platform.claude.com/docs/en/build-with-claude/citations`, `https://platform.claude.com/docs/en/build-with-claude/files`, `https://platform.claude.com/docs/en/build-with-claude/token-counting`, and `https://platform.claude.com/docs/en/api/models/list` (read 2026-12-23).
15. Anthropic, *Handling Stop Reasons*, *Refusals and Fallback*, *Server-Side Fallback*, and *Errors*, `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`, `https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback`, `https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback`, and `https://platform.claude.com/docs/en/api/errors` (read 2026-12-23).
16. Anthropic, *Models Overview*, *Pricing*, *Fast Mode*, *Data Residency*, and *Batch Processing*, `https://platform.claude.com/docs/en/models/overview`, `https://platform.claude.com/docs/en/about-claude/pricing`, `https://platform.claude.com/docs/en/build-with-claude/fast-mode`, `https://platform.claude.com/docs/en/manage-claude/data-residency`, and `https://platform.claude.com/docs/en/build-with-claude/batch-processing` (read 2026-12-23).
17. Anthropic, *OpenAI SDK Compatibility*, `https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk` (fetched via `https://platform.claude.com/docs/en/api/openai-sdk.md`, read 2026-12-23).
18. Anthropic, *Claude Managed Agents API Reference*, *Async Tools*, and *Platform Availability*, bundled `claude-api` reference `2.1.348` (`shared/managed-agents-api-reference.md`, `shared/async-tools.md`, `shared/platform-availability.md`, read 2026-12-23).
19. OpenAI, *Migrate to the Responses API*, *Assistants Migration Guide*, *Deprecations*, and *Models*, `https://developers.openai.com/api/docs/guides/migrate-to-responses.md`, `https://developers.openai.com/api/docs/assistants/migration.md`, `https://developers.openai.com/api/docs/deprecations.md`, and `https://developers.openai.com/api/docs/models.md` (read 2026-12-23).
20. OpenAI, *API Reference Overview*, *API Keys*, and *Workload Identity Federation*, `https://developers.openai.com/api/reference/overview.md`, `https://developers.openai.com/api/docs/guides/api-keys.md`, and `https://developers.openai.com/api/docs/guides/workload-identity-federation.md` (read 2026-12-23).
21. OpenAI, *Create Chat Completion (`POST /v1/chat/completions`)* and *Chat Streaming Events*, `https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create.md` and `https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events.md` (read 2026-12-23).
22. OpenAI, *Create a Model Response (`POST /v1/responses`)*, *Responses Streaming Events*, and *Streaming Responses Guide*, `https://developers.openai.com/api/reference/resources/responses/methods/create.md`, `https://developers.openai.com/api/reference/resources/responses/streaming-events.md`, and `https://developers.openai.com/api/docs/guides/streaming-responses.md` (read 2026-12-23).
23. OpenAI, *WebSocket Mode*, *Count Input Tokens*, and *Agents API*, `https://developers.openai.com/api/docs/guides/websocket-mode.md`, `https://developers.openai.com/api/reference/resources/responses/subresources/input_tokens/methods/count.md`, and `https://developers.openai.com/api/docs/guides/agents.md` (read 2026-12-23).
24. OpenAI, *Function Calling*, *Tools Guide*, *Async Tool Calling*, *Tool Search*, and *Programmatic Tool Calling*, `https://developers.openai.com/api/docs/guides/function-calling.md`, `https://developers.openai.com/api/docs/guides/tools.md`, `https://developers.openai.com/api/docs/guides/async-tool-calling.md`, `https://developers.openai.com/api/docs/guides/tools-tool-search.md`, and `https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling.md` (read 2026-12-23).
25. OpenAI, *Built-in Tools Guides (Web Search, File Search, Code Interpreter, Computer Use, Connectors & MCP, Image Generation, Apply Patch, and Shell)*, `https://developers.openai.com/api/docs/guides/tools-web-search.md`, `tools-file-search.md`, `tools-code-interpreter.md`, `tools-computer-use.md`, `tools-connectors-mcp.md`, `tools-image-generation.md`, `tools-apply-patch.md`, and `tools-shell.md` (read 2026-12-23).
26. OpenAI, *Reasoning*, *Persistent Reasoning*, and *Latest Model Guides (`gpt-5.4`, `gpt-6-astra`, `gpt-6.2-astra`, `gpt-6.3-astra`)*, `https://developers.openai.com/api/docs/guides/reasoning.md`, `https://developers.openai.com/api/docs/guides/persistent-reasoning.md`, `https://developers.openai.com/api/docs/guides/latest-model/gpt-5.4.md`, `gpt-6-astra.md`, `gpt-6.2-astra.md`, and `gpt-6.3-astra.md` (read 2026-12-23).
27. OpenAI, *Structured Outputs*, `https://developers.openai.com/api/docs/guides/structured-outputs.md` (read 2026-12-23).
28. OpenAI, *Prompt Caching*, *Prompt Cache Diagnostics*, and *Pricing*, `https://developers.openai.com/api/docs/guides/prompt-caching.md`, `https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics.md`, and `https://developers.openai.com/api/docs/pricing.md` (read 2026-12-23).
29. OpenAI, *Conversation State*, *Background Mode*, *Compaction*, *Compact a Response (`POST /v1/responses/compact`)*, and *Data Controls*, `https://developers.openai.com/api/docs/guides/conversation-state.md`, `https://developers.openai.com/api/docs/guides/background.md`, `https://developers.openai.com/api/docs/guides/compaction.md`, `https://developers.openai.com/api/reference/resources/responses/methods/compact.md`, and `https://developers.openai.com/api/docs/guides/your-data.md` (read 2026-12-23).
30. OpenAI, *File Inputs*, *Images and Vision*, *Audio*, *Video Understanding*, and *Citation Formatting*, `https://developers.openai.com/api/docs/guides/file-inputs.md`, `https://developers.openai.com/api/docs/guides/images-vision.md`, `https://developers.openai.com/api/docs/guides/audio-chat-completions.md`, `https://developers.openai.com/api/docs/guides/audio-understanding.md`, `https://developers.openai.com/api/docs/guides/tools-video-understanding.md`, and `https://developers.openai.com/api/docs/guides/citation-formatting.md` (read 2026-12-23).
31. OpenAI, *Error Codes*, *Rate Limits*, *Token Counting*, and *Batch API*, `https://developers.openai.com/api/docs/guides/error-codes.md`, `https://developers.openai.com/api/docs/guides/rate-limits.md`, `https://developers.openai.com/api/docs/guides/token-counting.md`, and `https://developers.openai.com/api/docs/guides/batch.md` (read 2026-12-23).
32. Runvil Design Research, *Proprietary inference APIs: the request body converged, the semantics did not*, `research/2026-10/2026-10-28-survey-proprietary-inference-apis.md` (read 2026-10-28).
33. Runvil Design Research, *Mapping vendor-specific model API features onto Runvil's universal inference API* and *Vendor Claims Verification*, `research/2026-11-22-openrouter-universal-api-deep-dive.md` and `research/evidence/2026-11-22-conduct-research-openrouter-verification-vendor-claims.md` (read 2026-11-22).

## Appendix A. Side-by-side wire payloads show a complete tool-calling reasoning turn

The three HTTP requests below illustrate the exact Turn 2 continuation payload across all three endpoints. Each request replays Turn 1's reasoning and parallel tool calls alongside the caller's tool outputs on Anthropic's Messages API [2][8][9], OpenAI's stateless Responses API [22][24][26], and legacy OpenAI Chat Completions [21][24].

### A.1 Anthropic POST /v1/messages replays signed blocks and batches tool results in one user turn

```http
POST /v1/messages HTTP/1.1
Host: api.anthropic.com
Authorization: Bearer $ANTHROPIC_API_KEY
anthropic-version: 2026-10-21
Content-Type: application/json

{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "high" },
  "cache_control": { "type": "ephemeral" },
  "system": [
    { "type": "text", "text": "Answer concisely using tools when needed." }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "Fetch current weather for a city.",
      "strict": true,
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"],
        "additionalProperties": false
      }
    }
  ],
  "messages": [
    { "role": "user", "content": "Weather in Paris and Tokyo?" },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..." },
        { "type": "tool_use", "id": "toolu_01A", "name": "get_weather", "input": { "city": "Paris" } },
        { "type": "tool_use", "id": "toolu_01B", "name": "get_weather", "input": { "city": "Tokyo" } }
      ]
    },
    {
      "role": "user",
      "content": [
        { "type": "tool_result", "tool_use_id": "toolu_01A", "content": "18C, clear" },
        { "type": "tool_result", "tool_use_id": "toolu_01B", "content": "22C, rain" }
      ]
    }
  ]
}
```

### A.2 OpenAI POST /v1/responses replays encrypted items and pairs call_id outputs in input[]

```http
POST /v1/responses HTTP/1.1
Host: api.openai.com
Authorization: Bearer $OPENAI_API_KEY
Content-Type: application/json

{
  "model": "gpt-6.3-astra",
  "store": false,
  "max_output_tokens": 16000,
  "reasoning": { "effort": "high" },
  "tools": [
    {
      "type": "function",
      "name": "get_weather",
      "description": "Fetch current weather for a city.",
      "strict": true,
      "parameters": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"],
        "additionalProperties": false
      }
    }
  ],
  "input": [
    { "role": "developer", "content": "Answer concisely using tools when needed." },
    { "role": "user", "content": "Weather in Paris and Tokyo?" },
    { "type": "reasoning", "id": "rs_01", "summary": [], "encrypted_content": "gAAAAAB..." },
    { "type": "function_call", "id": "fc_01", "call_id": "call_01A", "name": "get_weather", "arguments": "{\"city\":\"Paris\"}" },
    { "type": "function_call", "id": "fc_02", "call_id": "call_01B", "name": "get_weather", "arguments": "{\"city\":\"Tokyo\"}" },
    { "type": "function_call_output", "call_id": "call_01A", "output": "18C, clear" },
    { "type": "function_call_output", "call_id": "call_01B", "output": "22C, rain" }
  ]
}
```

### A.3 OpenAI POST /v1/chat/completions drops reasoning state and sends one tool message per call

On `gpt-5.4+` (`gpt-6-sol` and `gpt-6-luna`), sending `tools` on Chat Completions requires `"reasoning_effort": "none"` [19][26]. Six GPT-6 models (`gpt-6.3-astra` and `gpt-6-astra` included) forbid tool calling on Chat Completions completely [26]:

```http
POST /v1/chat/completions HTTP/1.1
Host: api.openai.com
Authorization: Bearer $OPENAI_API_KEY
Content-Type: application/json

{
  "model": "gpt-6-luna",
  "max_completion_tokens": 16000,
  "reasoning_effort": "none",
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Fetch current weather for a city.",
        "strict": true,
        "parameters": {
          "type": "object",
          "properties": { "city": { "type": "string" } },
          "required": ["city"],
          "additionalProperties": false
        }
      }
    }
  ],
  "messages": [
    { "role": "developer", "content": "Answer concisely using tools when needed." },
    { "role": "user", "content": "Weather in Paris and Tokyo?" },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        { "id": "call_01A", "type": "function", "function": { "name": "get_weather", "arguments": "{\"city\":\"Paris\"}" } },
        { "id": "call_01B", "type": "function", "function": { "name": "get_weather", "arguments": "{\"city\":\"Tokyo\"}" } }
      ]
    },
    { "role": "tool", "tool_call_id": "call_01A", "content": "18C, clear" },
    { "role": "tool", "tool_call_id": "call_01B", "content": "22C, rain" }
  ]
}
```

## Appendix B. Stop reasons, terminal statuses, and HTTP error codes map asymmetrically

Translators must map every terminal turn state and HTTP error code without collapsing retryable throttling into permanent billing errors or executing truncated tool calls. Table B.1 maps all ten Anthropic `stop_reason` values (8 GA, 2 Beta) to their closest OpenAI Responses and Chat Completions equivalents [2][3][15][21][22]. Table B.2 maps HTTP status codes and machine-readable sub-codes across both vendors [15][31].

*Table B.1. Complete stop-reason and terminal-status mapping across the three endpoints.*

| Anthropic `stop_reason` | Scope | OpenAI `POST /v1/responses` equivalent | OpenAI `POST /v1/chat/completions` equivalent | Required caller behavior |
|---|---|---|---|---|
| `"end_turn"` | GA | `status: "completed"` (with no `function_call` items and no `refusal` part) | `finish_reason: "stop"` (`refusal: null`) | Deliver assistant text; if async tools are running, keep listening or poll [15][18][22] |
| `"tool_use"` | GA | `status: "completed"` + `output[]` contains `function_call` or `custom_tool_call` | `finish_reason: "tool_calls"` | Validate and execute client tool calls; return results in next turn [8][15][22] |
| `"max_tokens"` | GA | `status: "incomplete"`, `incomplete_details.reason: "max_output_tokens"` | `finish_reason: "length"` | Never execute partial tool calls; retry with higher cap or resume [8][15][22] |
| `"model_context_window_exceeded"` | GA | `status: "incomplete"`, `incomplete_details.reason: "max_output_tokens"` (or HTTP 400 `context_length_exceeded` pre-generation) | `finish_reason: "length"` (or HTTP 400 `context_length_exceeded`) | Trigger context compaction or deterministic history pruning before retrying [15][31] |
| `"stop_sequence"` | GA | Unsupported on Responses (`stop` parameter absent) | `finish_reason: "stop"` (matched sequence not echoed) | Read `response.stop_sequence` on Anthropic to identify which string matched [2][21][22] |
| `"pause_turn"` | GA | No direct equivalent (`max_tool_calls` yields `completed` or `incomplete`) | No server-tool loop | Echo Anthropic's `response.content` as trailing `assistant` message to continue [8][15][33] |
| `"refusal"` | GA | `status: "completed"` + `{type: "refusal"}` part (classifier cutoffs: `incomplete` / `"content_filter"`) | `message.refusal` string (`finish_reason` for model refusal `not in the sources`; classifier cutoff: `"content_filter"`) | Discard partial content; never run tool calls; inspect `stop_details.category` or trigger fallback [15][27][33] |
| `"schema_enforcement_failed"` | GA (>5.5) | Prevented by grammar or surfaces as `incomplete` / `refusal` | Mapped to `finish_reason: "length"` on Anthropic's shim [11][17] | Discard malformed output; simplify schema or retry [11][15] |
| `"compaction"` | Beta | Inline `compaction` item inside `status: "completed"` (or `POST /v1/responses/compact`) | Unsupported | Replace summarized history with `compaction` block at `messages[0]` (on-demand) or append (threshold) [13][29] |
| `"server_timeout"` | Beta | `background: true` avoids HTTP timeout (`incomplete` / `"reasoning_deadline_exceeded"` at 24h) | HTTP timeout / connection close | Redeem `stop_details.resumption.token` within 24 hours on Anthropic [3][26][29] |

*Table B.2. HTTP status codes, error envelopes, and retryability rules across Anthropic and OpenAI.*

| HTTP status | Anthropic `error.type` and `details.error_code` | OpenAI `error.type` and `error.code` | Retry guidance |
|---|---|---|---|
| `400` | `invalid_request_error` (bad schema, unknown beta, prefill, sampling on `2026-10-21`, forced tool on 5.1+/5.5+, prefix signature mismatch, `"prompt is too long"`, self-set spend cap) | `invalid_request_error`: `context_length_exceeded`, `invalid_json_schema`, `unsupported_parameter`, `unsupported_value`, `invalid_encrypted_content`, `invalid_prompt`, `saved_prompts_deprecated` | Do not retry verbatim; compact on context overflow, strip unsupported parameter, or drop mismatched reasoning block [10][15][31] |
| `401` | `authentication_error` (bad key, OAuth token in `x-api-key`, disallowed CORS `Origin`) | Invalid/revoked key, wrong org, IP allowlist block | Do not retry; refresh OAuth/WIF token or fix header [5][15][20][31] |
| `402` / `403` | `402 billing_error`; `403 permission_error` (`organization_media_urls_disabled`, `linked_billing_required`) | `403`: unsupported region, missing RBAC scope, `misalignment_policy_violation`, `bio_policy` | Do not retry [15][31] |
| `404` | `not_found_error` (bad path, unknown/unauthorized/retired model, `thread_not_found`) | `model_not_found`, `previous_response_not_found`, unknown ID | Do not retry model 404; on `thread_not_found`, replay full local history with `thread: {type: "create"}` [13][15][31] |
| `409` / `413` | `409 conflict_error`; `413 request_too_large` (`>128 MB` Messages, `>256 MB` Batches, `>500 MB` Files) | Standard payload / state conflict errors (`<64 KiB` header cap) | Retry `409` only if state is refreshed; shrink payload on `413` [1][15][20] |
| `429` (transient) | `rate_limit_error`: RPM/ITPM/OTPM, `ramp_limit_exceeded`, `schema_compilation_rate_limit_exceeded` | `rate_limit_error`: `rate_limit_exceeded`, `slow_down`, `flex_unavailable` | Retry honoring `retry-after` / `retry-after-ms` and `x-should-retry` (or fall back from `speed: "fast"` / `flex`) [15][16][31] |
| `429` (quota/spend) | `rate_limit_error` with `details.error_code`: `enforced_spend_limit_reached` (no `retry-after`), `contract_spend_limit_reached` | `insufficient_quota` / spend codes: `credit_balance_exhausted`, `{organization,project,api_key}_spend_limit_exceeded`, `organization_usage_limit_exceeded`, `billing_not_active` | **Never retry**; halt loop and surface billing error to operator [15][31] |
| `500` / `503` / `504` / `529` | `500 api_error`, `503` (`cmek_key_unreachable`, `storage_not_ready`), `504 timeout_error`, **`529 overloaded_error`** (`compaction_unavailable`) | `500 server_error`, **`503 server_is_overloaded`** (`service_unavailable_error`) | Retry with exponential backoff + jitter (unless mid-stream SSE `error`, which caller must handle explicitly) [7][15][31] |

## Appendix C. Anthropic's OpenAI-compatible shim drops core production capabilities

Teams evaluating Option A often assume `https://api.anthropic.com/v1/chat/completions` behaves like a thin syntax translation over `/v1/messages`. Table C.1 catalogs every documented limitation from Anthropic's OpenAI SDK compatibility specification as of `2026-12-23` [17].

*Table C.1. Documented behavior of Anthropic's `POST /v1/chat/completions` compatibility shim.*

| Area | Documented shim behavior on `api.anthropic.com/v1/chat/completions` | Impact on caller |
|---|---|---|
| Endpoint coverage | `POST /v1/responses` is unsupported; cloud platforms (Bedrock, Vertex, Foundry) do not host this shim [17] | Cannot reuse an OpenAI Responses client; first-party API only [17] |
| Prompt caching | Completely unsupported [17] | Pays 1.0x full input rate on every turn instead of 0.025x–0.10x cached reads [16][17] |
| Reasoning / thinking | `reasoning_effort` silently ignored; `thinking: {type: "adaptive"}` returns HTTP 400; responses omit all thinking text and signatures [17] | Cannot control effort via OpenAI's parameter and cannot inspect or replay signed thinking blocks [17] |
| Function calling `strict` | `strict` on function tools is silently ignored [17] | Tool-call `arguments` have no grammar-constrained schema guarantee [17] |
| Structured outputs | Accepts only `response_format` with `json_schema` and `strict: true`; `"json_object"` and `"text"` return HTTP 400; `schema_enforcement_failed` maps to `finish_reason: "length"` [11][17] | Legacy JSON-mode callers fail with HTTP 400; schema failures masquerade as token truncation [11][17] |
| Multimodal inputs | Supports `image_url.url` (ignores `detail`); `input_audio` and `file` (PDF) parts return HTTP 400 [17] | No PDF understanding, no Files API references, no document citations, and no audio [17] |
| System / developer roles | All `system` and `developer` messages anywhere in `messages[]` are hoisted and `\n`-concatenated into top-level `system` [17] | Destroys mid-conversation operator instruction placement [6][17] |
| Sampling, `n`, and `tool_choice` | `n != 1` returns 400; `temperature < 1`, `top_p != 0.99`, or sending both on Claude 4.7+ returns 400; forced `tool_choice` on 5.1/5.2/5.5/5.6 returns 400 [17] | Standard OpenAI requests with `temperature: 0` or `tool_choice: "required"` fail with HTTP 400 [17] |
| Response & usage fields | `prompt_tokens_details`, `completion_tokens_details`, `message.refusal`, `message.audio`, `logprobs`, `service_tier`, and `system_fingerprint` are always empty [17] | Zero visibility into thinking token spend or structured refusal strings [17] |
| Ignored request fields & headers | Silently ignores `seed`, `presence_penalty`, `frequency_penalty`, `logit_bias`, `logprobs`, `prediction`, `store`, `metadata`, `user`, `service_tier`, `inference_geo`; sends `x-ratelimit-requests` instead of `x-ratelimit-limit-requests` [16][17] | Rate-limit header parsers and US data-residency pins silently fail [16][17] |
