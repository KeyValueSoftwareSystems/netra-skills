---
name: netra-instrumentation-patterns
description: Language-neutral, step-by-step patterns for Netra root input/output, agent and tool spans, LLM generation spans, streaming, context inheritance and distributed tracing over plain OpenTelemetry.
---

# Instrumentation Patterns

These patterns are written as steps, not code. Implement each one with the OpenTelemetry API of the project's language, in the project's own style, and check every API name against the OTel SDK version the project pins. The attribute keys and values are in `attribute-contract.md`; this file says **where** and **when** to set them.

Common OpenTelemetry operations go by these names in each SDK. Use the table to find the right API, then confirm it in that SDK's documentation:

| Operation | Java / Kotlin | Go | .NET | Ruby |
| --- | --- | --- | --- | --- |
| Start a span | `Tracer.spanBuilder(name).startSpan()` | `Tracer.Start(ctx, name)` | `ActivitySource.StartActivity(name)` | `Tracer#start_span` / `in_span` |
| Make it current | `Span.makeCurrent()` (closed by try-with-resources) | use the returned `ctx` | automatic (`Activity.Current`) | `OpenTelemetry::Trace.with_span` |
| Set an attribute | `Span.setAttribute` | `Span.SetAttributes` | `Activity.SetTag` | `Span#set_attribute` |
| Record an error event | `Span.recordException` | `Span.RecordError` | `Activity.AddException` | `Span#record_exception` |
| Set error status | `Span.setStatus(StatusCode.ERROR)` | `Span.SetStatus(codes.Error, msg)` | `Activity.SetStatus(ActivityStatusCode.Error)` | `Span#status=` with `Status.error` |
| End the span | `Span.end()` in `finally` | `defer span.End()` | dispose the `Activity` (`using`) | block form, or `Span#finish` in `ensure` |
| Start a new trace (no parent) | `SpanBuilder.setNoParent()` | `trace.WithNewRoot()` | set `Activity.Current = null` before starting | pass an empty context as parent |
| Span processor hook | `SpanProcessor.onStart` | `SpanProcessor.OnStart` | `BaseProcessor<Activity>.OnStart` | `#on_start(span, parent_context)` |

For PHP, Rust and Elixir, find the equivalent of each row in that language's OpenTelemetry API documentation before writing code.

## 1. The helper module

Create one module in the app (for example `NetraTracing`) that owns every Netra attribute key as a constant. Call sites use its functions and never type a key themselves. It provides:

- **start workflow / set root input / set root output**: create or find the root span and set `input`/`output` on it (§ 3).
- **run agent**: wrap an agent invocation in an AGENT span (§ 4).
- **run tool**: wrap a tool execution in a TOOL span (§ 4).
- **start LLM span / record LLM result**: open a GENERATION span with the request data, and later add the response data (§ 5).
- **the context span processor**: copies agent name and request identifiers onto every new span (§ 2).
- **a JSON serializer**: uses the JSON library the project already depends on. If serialization fails, it falls back to the value's plain string form instead of throwing, because tracing must never fail a user request.

## 2. Context inheritance (agent name, session, user, tenant)

Goal: `netra.agent.name`, `netra.session_id`, `netra.user_id` and `netra.tenant_id` end up on **every** span, including spans created by auto-instrumentation libraries the app doesn't control.

Steps:

1. Define one context entry for each of the four values, using the language's OTel context mechanism (Java `ContextKey`, Go `context.Context` values, .NET baggage or an `AsyncLocal`, Ruby context keys).
2. At each entry point (HTTP handler, queue consumer, CLI command), put the session, user and tenant values into the context and make that context current for the whole request.
3. When an agent starts, add the agent name to the context **before** starting the agent span, so the agent span gets it as well as its children. A sub-agent replaces the name in its own context, and the outer name returns once the sub-agent finishes.
4. Write a span processor whose on-start hook reads the four values from the parent context and sets them as attributes on the new span when they're non-empty. It needs no on-end behaviour.
5. Register this processor on the tracer provider **before** the batch exporter's processor.

Notes:
- With the Java agent, a custom processor must be registered through an agent extension. If that isn't practical, have the helper functions set these attributes on every span they create, and accept that auto-instrumented spans won't carry them.
- When the values arrive from another service, read them where the service receives the request (§ 7) and put them into the context exactly as in step 2.

## 3. Root span: workflow name, input and output

The root span is the span with no parent. Its name becomes the trace name, and its `input`/`output` are what Netra shows as the trace's input and output.

**Find or create the root:**

- **An auto-instrumented server span already exists** (HTTP server instrumentation, the Java agent, ASP.NET Core): that span is the root. At the top of the handler, rename it to the workflow's name (e.g. `support-chat`), because otherwise the trace is named after the route (`POST /chat`).
- **No server span exists** (CLI, batch job, uninstrumented worker): start a workflow span yourself with no parent, give it `netra.span.type = SPAN`, and make it current for the whole run. End it on every exit path. On failure, record the exception and set error status before ending it.

**Set the input** as soon as the request is parsed: the user's query as text, or a small JSON object if the request has structure (query plus attachments or selected options). Never the system prompt, the RAG context or the assembled LLM prompt; those belong on the LLM span.

**Set the output** just before the response goes back: exactly what the user receives, either the final text or the payload the client renders. Never an intermediate LLM completion that is later post-processed.

**Reaching the root from deep code:** below the handler, the current span is a child, not the root. Keep a reference to the root span (pass it down or store it in the request context) so the code that produces the final answer can set `output` on it.

**Streaming to the user** (SSE, websockets, chunked responses): accumulate the text sent to the client and set `output` once the stream finishes, before the root span ends. Some frameworks end the server span when the handler returns while the stream is still being written. In that case the output can't be added later: confirm the behaviour during verification, and if it happens, start your own workflow span that ends when the stream finishes.

## 4. Agent and tool spans

**Agent span:**

1. Put the agent name into the context (§ 2, step 3).
2. Start a span named after the agent and make it current.
3. Set `netra.span.type = AGENT`, `netra.agent.name = <agent name>`, and `input` = the task the agent received.
4. Run the agent. Every LLM call, tool call and retrieval inside it becomes a child span and inherits the agent name through the processor.
5. On success, set `output` = the agent's final answer (serialize it to JSON if it is structured).
6. On failure, record the exception, set error status, and rethrow/return the error unchanged.
7. End the span on every path.

**Agent loops:** one AGENT span for the whole invocation; each model turn is a separate GENERATION child; each tool execution is a separate TOOL child. A planner that hands work to sub-agents produces nested AGENT spans, each setting its own name for its own subtree.

**Tool span:** the same steps without changing the agent name: span name = tool name, `netra.span.type = TOOL`, `input` = the arguments as JSON, `output` = the result as JSON or text. Optionally add `gen_ai.tool.name` and `gen_ai.tool.call.id`.

**Other steps** (retrieval, reranking, parsing, routing): `netra.span.type = SPAN`, with `input`/`output` where they help debugging. Embedding calls use `EMBEDDING` and the model/usage keys from the LLM section.

## 5. LLM generation span

One span per provider call. Retries are separate spans, because each attempt is billed.

**Before sending the request:**

1. Build the message list exactly as it will be sent: system message first (even when the provider takes it as a separate parameter, as with Anthropic, Gemini and Bedrock Converse), then the conversation in order.
2. Start a span of kind CLIENT named `chat <model>` and make it current.
3. Set `netra.span.type = GENERATION`, `gen_ai.operation.name = chat`, `gen_ai.request.model` (the model id actually sent; for Azure OpenAI the underlying model, not the deployment name), and `gen_ai.provider.name` plus `gen_ai.system` with the same value.
4. For each message at position `i`, set `gen_ai.prompt.<i>.role` (lowercase) and `gen_ai.prompt.<i>.content`. Content must be a string: serialize image/file parts, tool calls and tool results to JSON.
5. Set `input` = the whole message list as a JSON array of `{"role", "content"}` objects.

**After a successful response:**

6. Set `gen_ai.response.model` when the provider returns it.
7. For each returned message, set `gen_ai.completion.<i>.role` and `.content`. If the model answered with tool calls instead of text, the content is the tool calls serialized as JSON (name and arguments for each).
8. Set `output` = the completion messages as a JSON array.
9. Set the token counts from the provider's usage object, using the provider table in `attribute-contract.md`. Remember that `gen_ai.usage.prompt_tokens` must **include** cached tokens: for Anthropic, add `cache_read_input_tokens` and `cache_creation_input_tokens` to `input_tokens`. Never estimate token counts.
10. For a model Netra can't price (self-hosted, fine-tuned, unknown id), also set `netra.usage` with `cost_in_usd`.

**On failure:**

11. Record the exception (this creates the `exception` event Netra uses to mark failures), set error status, and pass the error on unchanged.

**Always:**

12. End the span on every path. Never copy the token counts to the agent or root span.

## 6. Streaming LLM responses

1. Start the GENERATION span and set the request attributes (§ 5, steps 1 to 5) before sending the request.
2. Keep the span current while the stream is consumed, and append each text delta to a buffer.
3. Request usage in the stream where the provider requires it (OpenAI: `stream_options.include_usage = true`). Anthropic sends input usage at message start and output usage near the end.
4. When the stream completes, set the completion messages, `output` and usage from the buffer and the final usage event, then end the span.
5. If the stream fails or the consumer cancels, record what happened (an exception event, or `netra.custom.cancelled = true` for a cancellation), set whatever partial output exists, and end the span. Every exit path must end the span exactly once.

Reactive and coroutine-based code (Reactor, RxJava, Kotlin Flow, Akka, async iterators) needs two extra things: end the span in the stream's terminal handler (completion, error, cancel), and carry the OTel context into the operators with the framework's context-propagation integration. Without it, child spans attach to the wrong parent.

## 7. Distributed tracing

### Propagate context on every internal hop

- **HTTP and gRPC between services:** the client and server auto-instrumentations inject and extract the W3C `traceparent` header once the propagators are registered (`exporter-setup.md`). Check that both the outbound client and the inbound server in each hop are instrumented.
- **Queues and background jobs** (Kafka, SQS, RabbitMQ, Pub/Sub, Sidekiq, job tables):
  1. Producer: get the globally registered text-map propagator and inject the current context into a string map, then attach that map to the message as headers or attributes.
  2. Consumer: extract the context from the message headers with the same propagator, start the processing span with the extracted context as its parent and span kind CONSUMER, and make it current while the message is handled.
  3. If the messaging library has an OpenTelemetry instrumentation, use it instead of doing this by hand.

### Keep exactly one root, inside Netra

- Every service on the path must export to Netra with an API key from the same Netra project. Spans from a service that doesn't export are missing, and their children point at a parent Netra never received.
- The service that receives the user's request owns the root. If something in front of it (browser instrumentation, an API gateway, a partner system) sends a `traceparent` but doesn't export to the same Netra project, start a **new** trace at your entry point instead of continuing the incoming one. If the upstream id matters, store it as `netra.custom.upstream_trace_id`. If you continue the incoming trace instead, Netra has no root for it: no trace name, no input, no output.
- Only the root-owning service sets the trace-level `input`/`output`. Downstream services set `input`/`output` on their own spans.
- **Long asynchronous work** (a request enqueues a job that finishes minutes later): either keep the job in the same trace through propagation (the trace then completes late), or start a new trace for the job and connect the two with an OpenTelemetry span link and the same `netra.session_id`. Agree on one approach with the user and use it everywhere.

### Session and user identifiers across services

W3C baggage carries key/value pairs to downstream services, but auto-instrumented HTTP clients attach it to **every** outbound request, including calls to LLM providers and other third parties.

- Don't put user identifiers or anything sensitive in baggage unless outbound baggage is limited to internal hosts (for example a custom propagator or client interceptor that drops baggage for external destinations).
- The safe default: pass `session_id`, `user_id` and `tenant_id` the way the services already pass request metadata (internal headers or message fields), and put them into the OTel context at each service's entry point (§ 2, step 2).

### Services that use a Netra SDK

Python and TypeScript services that use `netra-sdk` use the same W3C propagation and the same attribute keys, so one trace can cross SDK and non-SDK services. Each service follows its own setup: `netra-best-practices` for SDK services, this skill for the rest.
