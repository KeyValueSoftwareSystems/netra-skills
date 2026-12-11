---
name: netra-existing-setup-cleanup
description: How to audit a service that already has tracing (OpenTelemetry, a Collector, GenAI instrumentation libraries, another LLM-observability SDK, or an earlier Netra integration) against the Netra contract, and clean it up with the user's approval.
---

# Auditing and Cleaning Up an Existing Setup

Use this when Phase 0 finds any tracing already in the service. The target is the same as for a new integration: the span tree, keys and export rules in `instrumentation.md`, `attribute-contract.md` and `exporter-setup.md`. Cleanup means bringing what exists to that target by **fixing, removing or adding** pieces. It does not mean adding a second, parallel setup on top.

Work in this order: inventory (read only) → findings → cleanup plan → user approval → apply step by step → before/after check.

## What counts as an existing setup

Any of these:

- an OpenTelemetry SDK dependency, an auto-instrumentation agent or starter, `OTEL_*` variables in deployment files, or an OTel Collector config;
- an exporter already pointed at Netra (`getnetra` in an endpoint), from an earlier integration;
- a GenAI instrumentation library (Spring AI observations, Semantic Kernel, LangChain4j, OTel GenAI instrumentations, OpenLLMetry ports);
- a provider SDK's own built-in tracing, switched on by an option, a feature flag or an environment variable;
- another LLM-observability SDK or proxy (for example Langfuse, LangSmith, Arize Phoenix, Helicone, Datadog LLM Observability, Weave);
- hand-written spans or a helper module around LLM calls, agents or tools.

## Step 1: Inventory (read only)

Record each item with file:line. Do not change anything yet. Read deployment files for variable **names** only; never print secret values, and do not open files that only hold secrets (`.env`, secret manifests) except to check which variable names they define.

1. **Tracer providers.** Every place a tracer provider or the OTel SDK is built or registered (code, agent flags, starter properties). Note which one is the global provider.
2. **Pipelines.** For each provider and each Collector pipeline: span processors (batch or simple), samplers, exporters, and per exporter its protocol, endpoint, header names and where the header value comes from.
3. **Span sources.** Each instrumentation that creates spans: auto-instrumentation (HTTP server and client, database, messaging), GenAI libraries, provider SDK built-in tracing, other vendors' SDKs, and hand-written spans. For .NET, list the registered `ActivitySource` names and the sources the code actually uses.
4. **Keys in use.** Every attribute key the code or a Collector processor writes on spans, with where it is written. Flag string literals scattered across files.
5. **LLM call map.** For every LLM and embedding call site from Phase 0 step 4, which spans one call produces today, and from which source. **This map finds duplicates:** the target is exactly one GENERATION (or EMBEDDING) span per call.
6. **Other destinations.** Every backend the service sends traces or LLM data to besides Netra, and whether it still seems to be in use. Ask the user when you can't tell.

## Step 2: Findings

Check the inventory against the rules below. Write each finding as: ID, severity, evidence (file:line), effect in Netra, proposed fix. Severities:

- **No data**: traces never reach Netra, or reach the wrong project.
- **Wrong numbers**: cost, token counts, error rates or span counts are wrong.
- **Missing views**: data arrives but input/output, agents, sessions or trace names are empty.
- **Hygiene**: secrets, PII, size, or dead code and configuration.

### Export and authentication (`exporter-setup.md`)

| Check | Severity |
| --- | --- |
| An OTLP/**gRPC** exporter points at Netra. gRPC exports are not ingested, often without any error; switch it to OTLP/HTTP. | No data |
| The endpoint is missing `/telemetry` or `/v1/traces`, or has `/v1/traces` twice (environment variables append it; some languages' in-code endpoint options do not). | No data |
| The key is sent as `Authorization: Bearer` or under another header name instead of `x-api-key`. | No data |
| Services in one trace use keys from different Netra projects. | No data |
| Spans are created through a provider other than the one holding the Netra exporter, or a .NET `ActivitySource` is not registered. | No data |
| No flush or shutdown on exit in short-lived processes (jobs, serverless, CLIs). | No data |
| The key is hardcoded, committed, logged, or put in a URL. | Hygiene (treat as urgent and tell the user the key must be rotated) |
| A simple (synchronous) span processor feeds the Netra exporter in production. | Hygiene |
| A console or debug span exporter is left on in production. | Hygiene |

### Duplicates and double counting

| Check | Severity |
| --- | --- |
| One LLM call produces two or more spans that carry token usage (for example a GenAI library and a hand-written span, or provider built-in tracing plus a wrapper). | Wrong numbers |
| Token usage is copied onto agent, workflow or root spans. | Wrong numbers |
| The same spans reach Netra twice: two exporters pointed at Netra, or the app exporting to Netra while a Collector it also exports to forwards to Netra. | Wrong numbers |
| A request is wrapped by two root-level spans (for example an HTTP server span and a separate no-parent workflow span), so it shows as two traces. | Missing views |
| Two context processors set the same keys, possibly with different values. | Hygiene |

### Keys and span shape (`attribute-contract.md`, `instrumentation-patterns.md`)

| Check | Severity |
| --- | --- |
| Current-semconv keys that Netra doesn't read (`gen_ai.usage.input_tokens`, message events, `gen_ai.agent.name`) without the translation in § "Translating other conventions". | Wrong numbers / Missing views |
| Invented keys (`netra.*` or others not in the contract) expected to drive Netra features. | Missing views |
| `gen_ai.request.model` missing, or holding a deployment or alias name that doesn't match the price catalog. | Wrong numbers |
| `gen_ai.usage.prompt_tokens` not cache-inclusive for the provider (Anthropic). | Wrong numbers |
| System message missing from the prompt, prompt indexes not starting at 0, or message content not a string. | Missing views |
| Errors set only as span status, with no `exception` event. | Wrong numbers |
| Root `input`/`output` missing, set on a child span, or set by more than one service. | Missing views |
| `netra.agent.name` only on the agent span, not on its descendants; session/user/tenant IDs only on the root. | Missing views |
| An incoming `traceparent` from an untraced edge leaves the trace without a root in Netra. | Missing views |
| Netra keys written as literals in many files instead of one helper module. | Hygiene |

### Data hygiene

| Check | Severity |
| --- | --- |
| Secrets in attributes (API keys, tokens, cookies, provider request headers inside serialized payloads). | Hygiene (urgent) |
| PII in message content with no agreed policy. | Hygiene (ask the user) |
| Export batches that can exceed 10 MB, or attribute length limits that cut JSON in `input`/`output` mid-value. | No data / Missing views |
| Span names that contain IDs or user text (high cardinality); the root span name becomes the trace name. | Hygiene |
| Dependencies, exporters or vendor SDKs that send to backends nobody uses any more. | Hygiene |

## Step 3: Cleanup plan

Present the findings table, then a plan with four groups. Every item names its file(s) and the finding IDs it resolves.

- **Keep**: what already meets the contract, so the user sees it was checked.
- **Fix**: changes to existing code or config (exporter protocol, endpoint, header, key names, translation processor, moving root I/O).
- **Remove**: duplicate spans, dead exporters, debug exporters, unused dependencies, other vendors' SDKs. For each removal, say what stops working (for example "traces stop arriving in Langfuse") and ask about each one separately.
- **Add**: what is still missing, done by the normal integration phases (Phases 1–5 in `instrumentation.md`).

Tell the user what will change in Netra once the plan is applied: for example, cost per trace drops because a duplicate GENERATION span is gone, or traces move from two roots to one. Dashboards, alerts and evaluations built on the old numbers will shift.

### Choosing which duplicate to keep

When one LLM call has two spans, keep **one**:

1. Prefer the span that sits in the right place in the tree (a child of its agent span) and already carries the most contract keys.
2. If it comes from a maintained library that captures messages and usage, keep it, translate its keys in-process, and delete the hand-written span.
3. If the library span lacks message content or usage, keep the hand-written span and switch the library's LLM spans off through its own configuration option, not by deleting the library, when other parts of it are still used.
4. Never keep both and try to subtract cost: Netra sums token usage over every span in the trace.

### Rules

- Do not remove or disable an exporter to another backend, another vendor's SDK, or an instrumentation library without the user's explicit approval **for that item**. Adding Netra beside an existing backend is the default.
- Fix root causes. Don't hide a duplicate by filtering it out in the Collector when the app can stop creating it.
- Don't rewrite instrumentation that already meets the contract just to match the patterns' style.

## Step 4: Apply

Apply approved items in this order, and build and run the project's checks after each step:

1. Export and authentication fixes, so data reaches Netra at all.
2. Duplicate removal, so the numbers are right.
3. Key consolidation into the one helper module (hard rule 5), translating library keys where they are kept.
4. Missing pieces through Phases 1–5.
5. Approved removals of dead exporters, dependencies and other SDKs.

## Step 5: Before and after

Run the same request (or the same small set of requests) before the first change and after the last one, and compare:

- spans per trace, and GENERATION spans per trace, against the number of LLM calls the request makes (they must be equal after cleanup);
- trace cost and token totals;
- root span name, input and output;
- agent names, and session/user IDs on every span;
- errors on a request that fails on purpose;
- any backend the user chose to keep still receiving data.

Finish with a short report: what was kept, fixed, removed and added (each with finding IDs); the before/after numbers; and any finding left open with the reason.
