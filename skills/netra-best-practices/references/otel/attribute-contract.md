---
name: netra-attribute-contract
description: The span and resource attribute keys Netra reads from OTLP traces, their value types, provider token mappings, and how to translate other GenAI conventions into them.
---

# Netra Attribute Contract

Netra derives everything (span type, input/output, cost, agent views, sessions) from these keys. Keys not listed here are stored as metadata but drive nothing. All values are OTel attribute primitives: strings, integers or doubles. Structured values (message lists, JSON payloads) are sent as **JSON strings**.

## Resource attributes (set once on the TracerProvider)

| Key | Type | Meaning |
| --- | --- | --- |
| `service.name` | string | Service / app name; shown and filterable in Netra. |
| `deployment.environment` | string | Environment (`production`, `staging`, …); Netra's environment filter. |

## Span type

| Key | Values |
| --- | --- |
| `netra.span.type` | `GENERATION` (LLM call), `EMBEDDING`, `TOOL`, `AGENT`, `SPAN` (any other step), `USAGE` (usage-only record) |

Always set it explicitly. Exact uppercase values only. Without it Netra guesses: `gen_ai.operation.name` of `chat`/`completion`/`generate_content`/`generate` → GENERATION, `embeddings` → EMBEDDING, `execute_tool` → TOOL, any other operation (including `invoke_agent`) → SPAN; else any span carrying `gen_ai.request.model`, `gen_ai.response.model`, `llm.model_name` or `model` → GENERATION. So a non-LLM span that happens to carry a model attribute becomes a GENERATION unless the type is set.

## Context (set on every span)

| Key | Type | Meaning |
| --- | --- | --- |
| `netra.session_id` | string | Conversation/session; groups traces into a session. |
| `netra.user_id` | string | End user. |
| `netra.tenant_id` | string | Customer/tenant of a multi-tenant app. |
| `netra.custom.<key>` | string/number | Free-form metadata (the Netra SDKs' convention for custom attributes). |

## Input / output (any span, and the root span)

| Key | Type | Meaning |
| --- | --- | --- |
| `input` | string (JSON or text) | What went into this span. On the **root span** it is the trace's input: the user's query. |
| `output` | string (JSON or text) | What came out. On the **root span** it is the trace's output: the answer the user sees. |

Netra stores a value that is valid JSON as-is and JSON-encodes anything else. An empty string counts as unset.

The trace-level input/output shown in Netra is read from the span with **no parent** (the root): the earliest-started root span's `input` and the latest-ended root span's `output`. Setting them on a child span does not populate the trace.

Fallbacks Netra uses when `input`/`output` are unset:
- TOOL spans: `netra.entity.input` / `netra.entity.output`.
- GENERATION / EMBEDDING spans: the **last** `user` message of `gen_ai.prompt.*` and the **last** `assistant` message of `gen_ai.completion.*`, each as `{"role","content"}`.

Set `input`/`output` explicitly anyway; the fallbacks lose the system prompt and earlier turns.

## LLM spans (`netra.span.type = GENERATION`)

### Model and provider

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `gen_ai.request.model` | string | **yes** | Model id as sent to the provider. **This is the cost lookup key**: matched case-insensitively against Netra's price catalog (spaces become `-`). `gen_ai.response.model` is not used for pricing. |
| `gen_ai.response.model` | string | recommended | Model id the provider reports back. |
| `gen_ai.provider.name` | string | recommended | Provider. |
| `gen_ai.system` | string | recommended | Same value as `gen_ai.provider.name` (older readers use it). |
| `gen_ai.operation.name` | string | optional | `chat`, `completion`, `generate_content`, `embeddings`, `execute_tool`. |
| `llm.request.type` | string | optional | Provider endpoint family (`chat`, `completion`, `embedding`, `response`, …); selects endpoint-specific prices for models billed differently per endpoint. |

Provider values Netra recognises: `openai`, `azure.ai.openai`, `anthropic`, `aws.bedrock`, `gcp.gemini`, `gcp.vertex_ai`, `gcp.gen_ai`, `mistral_ai`, `cohere`, `groq`, `deepseek`, `perplexity`, `x_ai`, `ibm.watsonx.ai`. If the provider isn't recognised, Netra infers it from the model name prefix (`gpt-`, `claude`, `gemini`, `mistral`, `llama`, …).

Model id gotchas:
- **Azure OpenAI**: set the underlying model (`gpt-4o`), not the deployment name. The deployment name never matches the price catalog.
- **Self-hosted / fine-tuned / unknown models**: if the cost shows blank in Netra, the id didn't match. Send the cost yourself with `netra.usage` (below).

### Messages (user, system, assistant, tool)

| Key | Type | Meaning |
| --- | --- | --- |
| `gen_ai.prompt.<i>.role` | string | Role of prompt message `i` (0-based, contiguous, request order): `system`, `user`, `assistant`, `tool`. |
| `gen_ai.prompt.<i>.content` | string | Its content. Must be a string: serialize multimodal/structured content (parts arrays, tool calls) to JSON. |
| `gen_ai.completion.<i>.role` | string | Role of returned message `i` (normally `assistant`). |
| `gen_ai.completion.<i>.content` | string | Its content. For tool-call responses, serialize the tool calls to JSON. |
| `input` | string | JSON array of all prompt messages: `[{"role":"system","content":"…"},{"role":"user","content":"…"}]`. |
| `output` | string | JSON array of all completion messages: `[{"role":"assistant","content":"…"}]`. |

Rules:
- **Include the system message.** Providers that take it as a separate parameter (Anthropic `system`, Gemini `systemInstruction`, Bedrock Converse `system`) still get it as `gen_ai.prompt.0` with role `system`, followed by the conversation.
- Record the messages **actually sent** (after templating, truncation, RAG injection), not the raw user input. The raw user query belongs on the root span.
- Roles must be lowercase: Netra matches `user` / `assistant` case-insensitively but the UI shows what you send.

### Token usage (cost)

| Key | Type | Meaning |
| --- | --- | --- |
| `gen_ai.usage.prompt_tokens` | int | **All** input tokens, **including** cache reads and cache writes. Netra subtracts the cache counts to price fresh input. |
| `gen_ai.usage.completion_tokens` | int | Output tokens, including reasoning/thinking tokens. |
| `gen_ai.usage.cache_read.input_tokens` | int | Input tokens served from the prompt cache. |
| `gen_ai.usage.cache_creation.input_tokens` | int | Input tokens written to the prompt cache. |
| `gen_ai.usage.total_tokens` | int | Total; used only when the parts above are absent. |

Netra does **not** read `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` (current OTel semconv names). Write the keys above.

Provider mapping (read the values from the provider's response, never estimate them):

| Provider / API | `prompt_tokens` | `completion_tokens` | `cache_read.input_tokens` | `cache_creation.input_tokens` |
| --- | --- | --- | --- | --- |
| OpenAI / Azure OpenAI Chat Completions | `usage.prompt_tokens` (already includes cached) | `usage.completion_tokens` | `usage.prompt_tokens_details.cached_tokens` | — |
| OpenAI Responses API | `usage.input_tokens` (already includes cached) | `usage.output_tokens` | `usage.input_tokens_details.cached_tokens` | — |
| Anthropic Messages | `usage.input_tokens` **+** `cache_read_input_tokens` **+** `cache_creation_input_tokens` (Anthropic's `input_tokens` excludes cache) | `usage.output_tokens` | `usage.cache_read_input_tokens` | `usage.cache_creation_input_tokens` |
| Google Gemini / Vertex | `usageMetadata.promptTokenCount` (includes cached) | `candidatesTokenCount` + `thoughtsTokenCount` | `cachedContentTokenCount` | — |
| AWS Bedrock Converse | `usage.inputTokens` + `cacheReadInputTokens` + `cacheWriteInputTokens` (verify against the model's response; cache counts are reported separately) | `usage.outputTokens` | `cacheReadInputTokens` | `cacheWriteInputTokens` |
| Ollama | `prompt_eval_count` | `eval_count` | — | — |

Getting `prompt_tokens` wrong in the cache-exclusive direction under-reports cost; in the other direction cached tokens get billed at the full input price.

Streaming: usage arrives in the final event (OpenAI needs `stream_options: {"include_usage": true}`; Anthropic sends input usage in `message_start` and output in `message_delta`). Set the attributes after the stream ends.

### Custom usage and explicit cost: `netra.usage`

When the model isn't in Netra's price catalog, or the provider reports cost directly, set `netra.usage` to a **JSON string** holding a list:

```json
[
  {"model": "my-finetune-v3", "usage_type": "input",  "units_used": 1200, "cost_in_usd": 0.0024},
  {"model": "my-finetune-v3", "usage_type": "output", "units_used": 300,  "cost_in_usd": 0.0018}
]
```

- `usage_type` (required, string): `input`, `output`, `cache`, `cache_creation_input_tokens`, `audio_duration` (seconds), `character_count`.
- `units_used` (number ≥ 0): overrides the matching `gen_ai.usage.*` count.
- `cost_in_usd` (number): used as-is instead of catalog pricing.
- `model` (string): the first entry's model replaces `gen_ai.request.model` for pricing.
- One malformed entry (missing `usage_type`, not a list, not JSON) makes Netra ignore the whole attribute and fall back to `gen_ai.*`.

### Rules for cost correctness

- Token keys go **only** on the LLM span. Trace cost is the sum of span costs; copying usage to the agent or root span double-counts.
- One span per provider call. Retries are separate spans (each one is billed).

## Agent spans (`netra.span.type = AGENT`)

| Key | Type | Where | Meaning |
| --- | --- | --- | --- |
| `netra.agent.name` | string | the agent span **and every descendant** (LLM, tool, retrieval spans inside it) | Agent identity. Drives Netra's Agents view and agent-scoped online evaluations. |
| `input` / `output` | string | agent span | The agent's task and final answer. |

Span name = agent name. A sub-agent's subtree carries the sub-agent's name. Implement the inheritance once (a span processor that copies `netra.agent.name` from the current context onto each new span, or a helper that sets it on every child), not at each call site.

## Tool spans (`netra.span.type = TOOL`)

| Key | Type | Meaning |
| --- | --- | --- |
| `input` | string | Tool arguments as JSON. |
| `output` | string | Tool result (JSON or text). |

Span name = tool name. Optionally also `gen_ai.tool.name` and `gen_ai.tool.call.id` (stored as metadata).

## Errors

Netra marks a span as failed only when it has a span **event named `exception`** (`exception.type`, `exception.message`, `exception.stacktrace`). Every OTel SDK writes that event with its record-exception call (`recordException`, `RecordError`, `AddException`, `record_exception`). Also set the span status to ERROR for other OTel tooling. Status ERROR without the event is not shown as an error.

## Translating other conventions

Libraries that already emit GenAI spans (Spring AI, LangChain4j, Semantic Kernel, OTel GenAI instrumentations) use names Netra doesn't read. Map them:

| Emitted | Write as |
| --- | --- |
| `gen_ai.usage.input_tokens` | `gen_ai.usage.prompt_tokens` (check the cache-inclusiveness rule above for the provider) |
| `gen_ai.usage.output_tokens` | `gen_ai.usage.completion_tokens` |
| `gen_ai.input.messages` (JSON), or span events `gen_ai.system.message`, `gen_ai.user.message`, `gen_ai.assistant.message`, `gen_ai.tool.message`, `gen_ai.content.prompt` | `gen_ai.prompt.<i>.role` / `.content`, plus `input` |
| `gen_ai.system_instructions` | `gen_ai.prompt.0` with role `system` |
| `gen_ai.output.messages` (JSON), or span events `gen_ai.choice`, `gen_ai.content.completion` | `gen_ai.completion.<i>.role` / `.content`, plus `output` |
| `gen_ai.agent.name` | `netra.agent.name` (and propagate to descendants) |
| `gen_ai.operation.name = invoke_agent` / `create_agent` | `netra.span.type = AGENT` |
| `gen_ai.operation.name = execute_tool` | `netra.span.type = TOOL` |
| `traceloop.entity.input` / `traceloop.entity.output` | `input` / `output` |

Where to translate:
- **In-process (preferred)**: a span processor in the app. Messages delivered as span events must be converted in-process (or by changing how the library is configured), because event content lives on the event, not the span.
- **OTel Collector**: a `transform` processor in front of the Netra exporter handles key renames. See `exporter-setup.md` § "Option 3: OpenTelemetry Collector".

## Size limits

- One export request may be at most **10 MB** after decompression. Large prompts/RAG contexts in a big batch hit this; cap the batch size (`OTEL_BSP_MAX_EXPORT_BATCH_SIZE`) or truncate content.
- Truncate very long content with the SDK limit `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` or in the helper, rather than dropping the attribute.

## Never put in attributes

API keys, bearer tokens, cookies, passwords, provider request headers. Scrub them from any request/response payload before serializing it into `input`/`output`. Ask the user how PII in message content must be handled if the project has no stated policy.
