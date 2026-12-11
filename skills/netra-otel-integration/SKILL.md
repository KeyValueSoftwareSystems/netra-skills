---
name: netra-otel-integration
description: "Integrate Netra tracing into applications built on stacks without a Netra SDK (Java, Kotlin, Go, C#/.NET, Ruby, PHP, Rust, Elixir, or anything else that speaks OpenTelemetry) by exporting OTLP/HTTP with the x-api-key header and mapping LLM calls, user/system messages, token usage, agents, tools and root input/output to Netra's attribute keys. Use when adding Netra to a non-Python, non-TypeScript service, or when such a service already has tracing (OpenTelemetry, a Collector, GenAI instrumentation, another LLM-observability SDK or an earlier Netra integration) that needs auditing and cleaning up: duplicate LLM spans, double-counted cost, wrong exporters or keys, dead pipelines."
argument-hint: "Name the language/framework, the LLM provider SDKs or HTTP APIs the app calls, what tracing or observability is already set up (and where it sends data), and whether requests cross service boundaries."
---

# Netra Integration for Any Stack (OpenTelemetry)

Netra has SDKs only for Python and TypeScript. Every other stack sends traces with that language's **standard OpenTelemetry SDK** over **OTLP/HTTP**, and the app sets Netra's attribute keys itself. Netra computes cost, span type, input/output and agent views purely from those keys, so a wrong or missing key produces a trace that looks fine but has no cost, no input/output, or no agent.

If the project is Python or TypeScript/JavaScript, stop and use the `netra-best-practices` skill instead.

## Hard rules

1. **Use only the keys in `references/attribute-contract.md`.** Netra ignores keys it doesn't know. Do not invent `netra.*` keys and do not assume the current OpenTelemetry GenAI names are read (Netra reads `gen_ai.usage.prompt_tokens`, not `gen_ai.usage.input_tokens`).
2. **Export over OTLP/HTTP** (`http/protobuf` or `http/json`) to `<region>/telemetry/v1/traces`. Never configure an OTLP/gRPC exporter for Netra.
3. **Authenticate with the `x-api-key` header**, value from the `NETRA_API_KEY` environment variable. Never hardcode the key, log it, or commit it. Each key belongs to one Netra project, so every service in one trace must use a key from the same project.
4. **Use the OpenTelemetry API of the language's own SDK.** Don't hand-roll OTLP payloads. The references describe *what* to set and *when*, as steps; they contain no language code on purpose. Write the code in the project's own idioms, and look up every class, method and option name in the documentation of the OTel SDK version the project pins (or the one you add) before using it. If unsure, use the environment-variable configuration in `references/exporter-setup.md`, which is identical across languages.
5. **Put every Netra key in one place.** Create one small helper module in the app (constants plus a few functions such as `startLlmSpan`, `recordLlmResult`, `setRootInput`, `setRootOutput`) and call it from the call sites. Scattered string literals drift.
6. **Ask before adding a dependency.** Show the exact OTel packages and versions you intend to add.
7. **Instrumentation must never break the app.** Attribute-setting code must not throw into business logic, and span end/flush must run on every path (`finally`, `defer`, `ensure`).
8. **Clean up existing tracing only with approval, item by item.** Never remove or disable an exporter to another backend, another vendor's SDK or an instrumentation library without the user's explicit OK for that item: removing one stops data somewhere. Fix what exists before adding: never build a second, parallel setup beside one that can be corrected.

## Workflow

### Phase 0: Discover (read only)

1. **Detect the stack** from signal files:

   | Signal file | Stack |
   | --- | --- |
   | `pom.xml`, `build.gradle`, `build.gradle.kts` | Java / Kotlin (JVM) |
   | `go.mod` | Go |
   | `*.csproj`, `*.sln`, `Directory.Packages.props` | C# / .NET |
   | `Gemfile` | Ruby |
   | `composer.json` | PHP |
   | `Cargo.toml` | Rust |
   | `mix.exs` | Elixir |
   | `pyproject.toml`, `requirements.txt`, `package.json` | Python / TS → use `netra-best-practices` |

   Monorepo with several stacks: ask which service to work on.

2. **Check for existing tracing**: an OTel SDK dependency, a Java agent (`-javaagent:opentelemetry-javaagent.jar`), `OTEL_*` environment variables, an OTel Collector config, an exporter already pointed at Netra, GenAI instrumentation libraries, a provider SDK's built-in tracing, other LLM-observability SDKs or proxies, hand-written spans around LLM calls.
   - **Nothing found:** continue with step 4; this is a new integration.
   - **Anything found:** this is an **existing setup**. Run Steps 1–2 of `references/existing-setup-cleanup.md` now (inventory, then findings against this skill's rules and the attribute contract) and carry the findings into the plan (step 5). The defaults for what you find:
     - The app already exports to another backend: **add** Netra as a second exporter (or a second Collector pipeline exporter). Do not replace the existing one without asking.
     - An exporter already points at Netra: fix it in place (protocol, endpoint, header); never add a second Netra exporter.

3. **Check for GenAI instrumentation that already emits spans** (for example Spring AI, LangChain4j, Semantic Kernel, the OTel Java agent's GenAI instrumentation, OpenLLMetry ports). These emit current-semconv keys (`gen_ai.usage.input_tokens`, prompt/completion as span *events*) that Netra does not read. Keep them, and add the mapping from `references/attribute-contract.md` § "Translating other conventions", either in-process (span processor) or in a Collector `transform` processor. If the same LLM call also gets a hand-written span, that is a duplicate: keep one (`references/existing-setup-cleanup.md` § "Choosing which duplicate to keep").

4. **Inventory the AI workflow.** Find and list, with file:line:
   - every LLM call site: provider SDK calls (OpenAI, Anthropic, Azure OpenAI, Bedrock, Vertex/Gemini, Mistral, Cohere, Ollama…) and raw HTTP calls to provider endpoints;
   - embedding calls, retrieval / vector-DB queries, tool or function executions, agent loops and sub-agents;
   - the entry point(s) where a user request enters (HTTP handler, queue consumer, CLI, websocket message) and where the user-visible answer leaves;
   - where user/session/tenant identifiers are available;
   - outbound calls to other internal services and queues (for distributed tracing).

5. **Present the plan** to the user: stack, OTel packages to add, the call-site inventory, and the span tree you will produce (see Phase 3). For an existing setup, also present the findings table and the Keep / Fix / Remove / Add plan from `references/existing-setup-cleanup.md` Step 3, and ask about each removal separately. Wait for approval before editing code.

### Existing setups: how the phases change

When step 2 found an existing setup, Phases 1–5 below are the target state, not a fresh build: fix what already exists toward each phase's outcome, and add only what is missing. Apply the approved items in the order of `references/existing-setup-cleanup.md` Step 4 (export and auth fixes first, then duplicates, then key consolidation, then missing pieces, then approved removals), and run the project's checks after each step. Before the first change, capture the before state for Phase 6 (Step 5 of the cleanup reference).

### Phase 1: Exporter and authentication

Follow `references/exporter-setup.md` for the detected stack. Outcome:

- `TracerProvider` with a **batch** span processor and an OTLP/HTTP exporter to `${NETRA_OTLP_ENDPOINT}/v1/traces` with header `x-api-key: ${NETRA_API_KEY}`, gzip compression on.
- Resource attributes `service.name` (the app name) and `deployment.environment` (from config).
- W3C `tracecontext` and `baggage` propagators registered.
- Provider flushed and shut down on graceful exit (mandatory in serverless/short-lived processes, or spans are lost).
- Tell the user to set `NETRA_API_KEY` and `NETRA_OTLP_ENDPOINT` (US `https://api.getnetra.ai/telemetry`, EU `https://api.eu.getnetra.ai/telemetry`). The key is created in the Netra dashboard under Settings → Project → API Keys.

### Phase 2: Request context

At each entry point, attach the identifiers to **every span** of the request:

- `netra.session_id`, `netra.user_id`, `netra.tenant_id` (strings; set only those the app has).
- Implement this once: a span processor whose on-start hook copies the values from the current context (or from baggage, see Phase 5) onto each new span, or a helper every span-creating call goes through. Do not rely on remembering to set them at each call site.

### Phase 3: Workflow, agent and tool spans

Build this span tree (step-by-step patterns in `references/instrumentation-patterns.md` §§ 2–4):

```
<workflow name>                 root span: input = user query, output = answer the user sees
├── <agent name>                netra.span.type=AGENT, netra.agent.name
│   ├── chat <model>            netra.span.type=GENERATION (one per LLM call)
│   ├── <tool name>             netra.span.type=TOOL, input/output
│   └── chat <model>
└── ...
```

- **Root span** (the span with no parent): name it after the workflow; it becomes the trace name. Set `input` and `output` on it (`references/instrumentation-patterns.md` § 3). If an HTTP-server auto-instrumentation span is the root, set them on that span, not on a child.
- **Agent spans**: one per agent invocation, `netra.span.type = AGENT`, span name = agent name, and `netra.agent.name = <agent name>` on the agent span **and on every descendant span** (LLM, tool, retrieval). Netra's Agents view and agent-scoped online evaluations filter on `netra.agent.name`. Nested sub-agents set their own name on their own subtree.
- **Tool spans**: `netra.span.type = TOOL`, span name = tool name, `input` = arguments (JSON), `output` = result (JSON or text).
- **Other steps** (retrieval, parsing, routing): `netra.span.type = SPAN` with `input`/`output` where meaningful; `EMBEDDING` for embedding calls.

### Phase 4: LLM call spans (cost, messages, I/O)

For **every** LLM call, one span with `netra.span.type = GENERATION` carrying the keys in `references/attribute-contract.md` § "LLM spans". The essentials:

- `gen_ai.request.model`: the model id exactly as sent to the provider (cost lookup key). `gen_ai.response.model` too when the provider returns it.
- `gen_ai.provider.name` (and `gen_ai.system` with the same value for older readers).
- Messages: every prompt message, **system message included**, as `gen_ai.prompt.<i>.role` / `gen_ai.prompt.<i>.content` in order from 0; every returned message as `gen_ai.completion.<i>.role` / `.content`. Also set `input` = JSON array of the prompt messages and `output` = JSON array of the completion messages.
- Tokens: `gen_ai.usage.prompt_tokens` (**cache-inclusive**), `gen_ai.usage.completion_tokens`, cache read/write counts, `gen_ai.usage.total_tokens`. Read the provider-specific mapping table in the contract file: Anthropic's `input_tokens` excludes cache tokens and must be summed.
- Errors: record the exception as a span event named `exception` (`recordException` / `RecordError` / `AddException`) **and** set status ERROR. Status alone does not mark the span as failed in Netra.
- Streaming: keep the span open until the stream ends, accumulate the text, then set completion messages, `output` and usage (request usage in the final chunk, e.g. OpenAI `stream_options: {"include_usage": true}`).
- Put token usage **only** on the LLM span. Never copy it to the parent agent or root span: trace cost is the sum over spans, so copies double-count.

### Phase 5: Distributed tracing

Do this when the AI workflow crosses process boundaries (service → service HTTP/gRPC, queues, background jobs). Details in `references/instrumentation-patterns.md` § 7.

- Propagate W3C `traceparent` on every internal hop: HTTP client/server auto-instrumentation does it; queues and job systems need manual inject (producer) / extract (consumer) through message headers.
- Every service in the trace exports to Netra with a key from **the same project**. A service that doesn't export leaves a hole; if it was the first hop, Netra has no root span and the trace shows no name, input or output.
- If an untraced edge (browser, gateway, third party) sends a `traceparent`, the entry service's span has a remote parent and is no longer the root. Start a new trace at the entry point in that case (ignore the incoming parent) unless that edge also exports to the same Netra project.
- Carry `session_id` / `user_id` / `tenant_id` across hops through W3C baggage only to internal hosts. Outbound auto-instrumentation sends baggage to every host, including LLM providers and third parties. Restrict propagation to internal destinations, or re-derive the identifiers in each service instead.
- Set root `input`/`output` only in the service that owns the user-facing request.

### Phase 6: Verify

1. Build and run the project's own checks (compile, lint, tests). Fix what you broke.
2. Run one real request locally with `NETRA_API_KEY` and `NETRA_OTLP_ENDPOINT` set. Temporarily add a console/logging span exporter (or enable the OTel SDK's debug logging) to see the exported attributes; remove it afterwards.
3. Check the exporter got HTTP 2xx. 401 = missing/invalid key; 404 = endpoint missing `/telemetry` or `/v1/traces`; 413 = batch over 10 MB inflated (reduce batch size or truncate content).
4. In the Netra dashboard (or with the `netra-mcp-usage` skill if the Netra MCP server is configured), open the trace and confirm the checklist below.
5. For an existing setup, compare against the before state (`references/existing-setup-cleanup.md` Step 5) and give the user the cleanup report: what was kept, fixed, removed and added, the before/after numbers, and any finding left open.

## Validation checklist

- [ ] OTLP/HTTP exporter, endpoint ends in `/telemetry/v1/traces`, `x-api-key` from env, batch processor, flush on shutdown.
- [ ] `service.name` and `deployment.environment` resource attributes set.
- [ ] Trace name = workflow name; root span shows the user query as input and the user-visible answer as output.
- [ ] Every LLM call is a GENERATION span with model, provider, system + user messages, completion, token counts, and a **non-zero cost** in Netra. Zero/blank cost means the model id didn't match Netra's price catalog or token keys are wrong.
- [ ] No token usage on non-LLM spans.
- [ ] Exactly one GENERATION (or EMBEDDING) span per LLM or embedding call: no duplicates from libraries, provider built-in tracing or wrappers.
- [ ] One tracer provider holds the Netra exporter, and each span reaches Netra once (not through both the app and a Collector, not through two Netra exporters).
- [ ] Agent spans are type AGENT; agent and its descendants carry `netra.agent.name`; the agent appears in Netra's Agents view.
- [ ] Tool spans are type TOOL with input/output.
- [ ] `netra.session_id` / `netra.user_id` / `netra.tenant_id` present on every span where the app has them.
- [ ] Failed calls show as errors (exception event present).
- [ ] Cross-service requests appear as **one** trace with a single root.
- [ ] No API keys, secrets or credentials in span attributes; PII in message content handled per the user's policy (ask if unknown).
- [ ] Existing setup only: every approved removal is done, no debug/console exporter is left on, and any backend the user chose to keep still receives data.

## References

- `references/attribute-contract.md`: every key Netra reads, value types, provider token mappings, convention translation.
- `references/exporter-setup.md`: what to configure per language for export and auth, the env-var configuration, and the Collector option.
- `references/instrumentation-patterns.md`: step-by-step patterns for the root span, agents, tools, LLM calls, streaming and distributed tracing, plus a table of OTel API names per language.
- `references/existing-setup-cleanup.md`: auditing a service that already has tracing: inventory, findings by severity, the Keep / Fix / Remove / Add plan, which duplicate to keep, apply order, and the before/after check.
- Netra docs index: `https://docs.getnetra.ai/llms.txt`. Fetch it for anything not covered here instead of guessing.

## Feedback

If the user is unhappy with the results, ask them to open an issue at https://github.com/KeyValueSoftwareSystems/netra-skills/issues/new.
