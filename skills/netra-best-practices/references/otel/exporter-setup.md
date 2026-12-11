---
name: netra-exporter-setup
description: Configure an OpenTelemetry OTLP/HTTP trace exporter with x-api-key authentication for Netra in Java, Go, .NET, Ruby, PHP, Rust, Elixir, or through an OpenTelemetry Collector.
---

# Exporter and Authentication Setup

This file describes what to configure, not code to copy. Write the setup in the project's own style with the OpenTelemetry SDK it pins, and check every class, option and package name against that version's documentation.

Target for every stack:

| Setting | Value |
| --- | --- |
| Protocol | OTLP over HTTP: `http/protobuf` (preferred) or `http/json`. **Not gRPC.** |
| Traces URL | `${NETRA_OTLP_ENDPOINT}/v1/traces`, i.e. `https://api.getnetra.ai/telemetry/v1/traces` (US) or `https://api.eu.getnetra.ai/telemetry/v1/traces` (EU) |
| Auth header | `x-api-key: ${NETRA_API_KEY}` |
| Compression | `gzip` (accepted, and keeps requests under the 10 MB decompressed limit) |
| Span processor | Batch, never simple/synchronous in production |
| Resource | `service.name`, `deployment.environment` |
| Propagators | W3C `tracecontext` and `baggage` |
| Shutdown | Flush and shut down the tracer provider when the process exits |

The application reads `NETRA_API_KEY` and `NETRA_OTLP_ENDPOINT` from its environment or secret store. Never commit them, print them, or put them in a config file under version control.

## Choosing an approach

1. **Environment variables only** (Option 1) when the SDK is started through its autoconfiguration entry point and no custom span processor is needed. Least code, same in every language.
2. **Programmatic setup** (Option 2) when the app builds its tracer provider in code, already exports somewhere else, or needs the context span processor from `instrumentation-patterns.md` § 2.
3. **OpenTelemetry Collector** (Option 3) when the app already sends to a Collector, several services should share one egress with the key held in one place, or attribute names must be translated without code changes.

## Option 1: Environment variables (any OTel SDK)

These are standard OpenTelemetry SDK variables. Every SDK that implements spec autoconfiguration reads them: the Java agent and Java autoconfigure module, .NET's OTLP exporter when added without options, Ruby's SDK configure, PHP autoload, Go's `autoexport`, the Erlang/Elixir exporter, and recent Rust `opentelemetry-otlp` releases.

```bash
OTEL_SERVICE_NAME=my-ai-app
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production
OTEL_TRACES_EXPORTER=otlp
OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://api.getnetra.ai/telemetry/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-api-key=<NETRA_API_KEY value, injected from the secret store>
OTEL_EXPORTER_OTLP_TRACES_COMPRESSION=gzip
OTEL_PROPAGATORS=tracecontext,baggage
OTEL_METRICS_EXPORTER=none
OTEL_LOGS_EXPORTER=none
```

- `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is used **as-is** and must include `/v1/traces`. The generic `OTEL_EXPORTER_OTLP_ENDPOINT` instead takes the base (`https://api.getnetra.ai/telemetry`) and the SDK appends `/v1/traces`. Mixing them up (missing `/telemetry`, or `/v1/traces` twice) returns 404.
- Inject the header value from the deployment's secret mechanism (Kubernetes Secret, AWS Secrets Manager, Vault, …) when the process starts.
- Metrics and logs are off because this integration covers traces. Turn them on only if the user asks.

## Option 2: Programmatic setup per language

Whatever the language, the setup does the same five things in this order:

1. Build an **OTLP HTTP span exporter** with the traces URL, the `x-api-key` header read from `NETRA_API_KEY`, and gzip compression.
2. Build a **resource** with `service.name` and `deployment.environment`, merged with the SDK's default resource.
3. Build the **tracer provider** with that resource, register the context span processor (`instrumentation-patterns.md` § 2) first, then a **batch** span processor wrapping the exporter.
4. Register the provider globally, with W3C trace-context and baggage propagators.
5. Hook **shutdown** of the provider into the process's exit path (shutdown hook, deferred call, `at_exit`, host lifetime) so buffered spans are sent.

If the app already has a tracer provider exporting elsewhere, add Netra as a second batch processor on that same provider rather than creating another provider. Spans created through a provider that has no Netra exporter never reach Netra.

### Java / Kotlin (JVM)

- **Dependencies:** `opentelemetry-api`, `opentelemetry-sdk`, `opentelemetry-exporter-otlp`, with versions aligned by `opentelemetry-bom`.
- **Exporter:** `OtlpHttpSpanExporter` built through its builder: endpoint set to the full traces URL (it is used as given, so include `/v1/traces`), the `x-api-key` header added, compression `gzip`.
- **Provider:** `SdkTracerProvider` with the resource, the context processor and a `BatchSpanProcessor`. Register it through `OpenTelemetrySdk` with a composite of the W3C trace-context and W3C baggage propagators, and register it globally.
- **Shutdown:** close the tracer provider from a JVM shutdown hook, or from the framework's lifecycle callback.
- **Java agent** (`-javaagent:opentelemetry-javaagent.jar`): configure it with the Option 1 variables. It instruments HTTP servers and clients, JDBC and messaging and propagates context by itself; application code then depends only on `opentelemetry-api` and gets its tracer from `GlobalOpenTelemetry`. A custom span processor needs an agent extension; see `instrumentation-patterns.md` § 2.
- **Spring Boot:** the `opentelemetry-spring-boot-starter` reads the same settings as `otel.*` properties (`otel.exporter.otlp.traces.endpoint`, `otel.exporter.otlp.traces.headers`, `otel.exporter.otlp.traces.protocol=http/protobuf`). Spring AI emits current-semconv GenAI attributes that need translation (`attribute-contract.md`).

### Go

- **Modules:** `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/sdk`, `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp`.
- **Exporter:** `otlptracehttp.New` with the endpoint URL option set to the full traces URL, the headers option holding `x-api-key`, and gzip compression. Older `otlptracehttp` releases lack the endpoint-URL option: use the host option (`api.getnetra.ai`) together with the URL-path option (`/telemetry/v1/traces`).
- **Resource:** `resource.New` with the `service.name` and `deployment.environment` attributes. Merging with semconv-versioned resources can fail on schema-URL conflicts, so handle that error.
- **Provider:** `sdktrace.NewTracerProvider` with the context processor (a type implementing `sdktrace.SpanProcessor`), the batcher option wrapping the exporter, and the resource. Register it with `otel.SetTracerProvider` and set a composite propagator of `propagation.TraceContext` and `propagation.Baggage`.
- **Shutdown:** call the provider's `Shutdown` with a bounded context on exit; return or log its error, don't drop it.
- **HTTP propagation:** wrap servers and clients with the `otelhttp` contrib package.

### C# / .NET

- **Packages:** `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`, plus `OpenTelemetry.Instrumentation.AspNetCore` and `OpenTelemetry.Instrumentation.Http` for server and client spans.
- **Setup:** in the host builder, add OpenTelemetry, configure the resource (service name plus a `deployment.environment` attribute), and in the tracing configuration: register the app's `ActivitySource` name, the ASP.NET Core and HttpClient instrumentations, the context processor (a `BaseProcessor<Activity>`), and the OTLP exporter.
- **OTLP exporter options:** protocol `HttpProtobuf`, endpoint = the full traces URL (when set in code with HTTP protobuf it is used as-is, so include `/v1/traces`), headers = `x-api-key=<key>`.
- **Gotchas:** spans in .NET are `Activity` objects, and an `ActivitySource` whose name isn't registered with the tracing configuration produces **no** spans, without any error. The host disposes the provider on shutdown; console apps must dispose it themselves. Semantic Kernel emits current-semconv GenAI attributes that need translation.

### Ruby

- **Gems:** `opentelemetry-sdk`, `opentelemetry-exporter-otlp` (OTLP/HTTP protobuf).
- **Setup:** in `OpenTelemetry::SDK.configure`, set the service name, merge a resource with `deployment.environment`, add the context span processor, then add a batch span processor wrapping the OTLP exporter created with the full traces URL, the `x-api-key` header and gzip compression.
- **Shutdown:** shut down the tracer provider in an `at_exit` hook.
- **Rails and forking servers:** put the setup in an initializer. With forking servers (Puma clustered mode, Unicorn), configure after fork; otherwise the batch processor's background thread doesn't exist in the workers and nothing is exported.

### PHP

- **Packages:** `open-telemetry/sdk`, `open-telemetry/exporter-otlp`, plus a PSR-18 HTTP client and PSR-17 factories (for example Guzzle).
- **Setup:** prefer Option 1 with `OTEL_PHP_AUTOLOAD_ENABLED=true`.
- **Protocol:** `http/protobuf` needs the `google/protobuf` package or the `protobuf` extension. Without either, set the protocol to `http/json`.
- **Lifecycle:** PHP-FPM handles one request per process cycle; with autoload, spans are exported by the SDK's shutdown handler at request end. Long-running workers (Swoole, RoadRunner, queue consumers) must flush the provider explicitly after each job.

### Rust

- **Crates:** `opentelemetry`, `opentelemetry_sdk`, `opentelemetry-otlp` with its HTTP transport features (HTTP protobuf plus an HTTP client such as reqwest).
- **Setup:** the `opentelemetry-otlp` builder API changes between minor versions, so read the documentation of the exact version in `Cargo.lock`. Build a span exporter that uses the **HTTP** transport (not tonic/gRPC), with the full traces URL and the `x-api-key` header, and install it with a batch processor on the async runtime the app uses (usually Tokio).
- **Shutdown:** shut down the tracer provider before `main` returns, or the last batch is lost.
- **`tracing` crate users:** connect it through `tracing-opentelemetry`, and set Netra attributes as span fields or on the underlying OTel span as that crate's documentation describes.

### Elixir / Erlang

- **Deps:** `opentelemetry_api`, `opentelemetry`, `opentelemetry_exporter`.
- **Setup (in `config/runtime.exs`, so environment variables are read at boot):** for the `opentelemetry` app, set the resource (service name and deployment environment), the batch span processor and the OTLP traces exporter. For `opentelemetry_exporter`, set the protocol to HTTP protobuf, the endpoint to the **base** URL `NETRA_OTLP_ENDPOINT` (the exporter appends `/v1/traces`), and the headers to a list holding `x-api-key`.
- **Check:** confirm the exact configuration key names in the docs for the pinned `opentelemetry_exporter` version.

## Option 3: OpenTelemetry Collector

The app → Collector hop can use any protocol, gRPC included. The Collector → Netra hop must use the `otlphttp` exporter. The `transform` processor needs the Collector **contrib** distribution. This is Collector configuration, the same in every language:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

processors:
  transform/netra:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          - set(attributes["gen_ai.usage.prompt_tokens"], attributes["gen_ai.usage.input_tokens"]) where attributes["gen_ai.usage.prompt_tokens"] == nil and attributes["gen_ai.usage.input_tokens"] != nil
          - set(attributes["gen_ai.usage.completion_tokens"], attributes["gen_ai.usage.output_tokens"]) where attributes["gen_ai.usage.completion_tokens"] == nil and attributes["gen_ai.usage.output_tokens"] != nil
          - set(attributes["netra.agent.name"], attributes["gen_ai.agent.name"]) where attributes["netra.agent.name"] == nil and attributes["gen_ai.agent.name"] != nil
  batch: {}

exporters:
  otlphttp/netra:
    traces_endpoint: ${env:NETRA_OTLP_ENDPOINT}/v1/traces
    headers:
      x-api-key: ${env:NETRA_API_KEY}
    compression: gzip

service:
  pipelines:
    traces/netra:
      receivers: [otlp]
      processors: [transform/netra, batch]
      exporters: [otlphttp/netra]
```

Limits of the Collector approach:
- The token rename assumes the emitter follows the semconv rule that `input_tokens` already includes cached tokens. For emitters that report Anthropic-style cache-exclusive counts, fix the count in the app instead.
- It can't reliably move message content from span events onto span attributes. Convert messages in the app.
- It sees each span on its own, so it can't copy the agent name down to descendant spans. Do that in the app.

## Troubleshooting exports

| Symptom | Cause |
| --- | --- |
| HTTP 401 | `x-api-key` header missing, empty or wrong, or the header name is misspelled. |
| HTTP 404 | URL missing `/telemetry` or `/v1/traces`, or `/v1/traces` appears twice. |
| HTTP 413 | Batch over 10 MB after decompression: lower `OTEL_BSP_MAX_EXPORT_BATCH_SIZE`, enable gzip, truncate long content. |
| No error, no traces | gRPC exporter configured; .NET `ActivitySource` not registered; process exits before the batch is sent (no shutdown); spans created through a different tracer provider than the one holding the Netra exporter. |
| Traces in the wrong Netra project | The service uses an API key from another project. Keys belong to one project. |
