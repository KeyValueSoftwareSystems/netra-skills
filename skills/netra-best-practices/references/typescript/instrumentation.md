---
name: netra-typescript-instrumentation
description: Instrument TypeScript/Node.js LLM applications with Netra. Covers auto-instrumentation, decorators, and manual spans.
---

# Netra TypeScript Instrumentation

Instrument TypeScript/Node.js LLM applications with Netra, following best practices tailored to the TypeScript SDK.

## Workflow

- - Assess the current environment. Ensure `netra-sdk` is installed and is the latest version.
- Determine the kind of instrumentation necessary.
- Instrument the application and instruct the user on steps they need to take to set up their environment.

## Auto-Instrumentation

Auto-instrumentation is the fastest way to start. Netra patches supported libraries and automatically captures spans for LLM calls, frameworks, vector DBs, HTTP, and more.

Initialize Netra once at application startup, before using libraries you want instrumented. **The init call is async — always `await` it.**

```env
NETRA_API_KEY=
NETRA_OTLP_ENDPOINT=
```

The user may create their API key by visiting the dashboard: Settings → Project → API Keys.

```typescript
import { Netra, NetraInstruments } from "netra-sdk";

// Initialize before importing providers/frameworks for best coverage
await Netra.init({
  appName: "my-ai-app",
  environment: "production",
  headers: `x-api-key=${process.env.NETRA_API_KEY}`,
  traceContent: true,
  instruments: new Set([NetraInstruments.OPENAI, NetraInstruments.LANGCHAIN]),
});

// Optional context for trace grouping
Netra.setUserId("user-123");
Netra.setSessionId("session-abc");
```

Valid instrument names are listed in the official Netra documentation listed in the **References** section. Always verify an instrument exists before using it.

### Blocking instruments

Use `blockInstruments` to exclude specific instrumentations while keeping defaults:

```typescript
await Netra.init({
  appName: "my-ai-app",
  blockInstruments: new Set([NetraInstruments.HTTP]),
});
```

### Controlling root spans

Use `rootInstruments` to limit which libraries can create root-level spans:

```typescript
await Netra.init({
  appName: "my-ai-app",
  rootInstruments: new Set([
    NetraInstruments.OPENAI,
    NetraInstruments.ANTHROPIC,
  ]),
});
```

## Decorators

TypeScript decorators require `"experimentalDecorators": true` in `tsconfig.json`.

- `@workflow`: top-level business process.
- `@agent`: agent/orchestrator behavior.
- `@task`: discrete unit of work / tool call.
- `@span`: generic/custom span type.

```typescript
import { Netra, SpanType } from "netra-sdk";
import { workflow, agent, task, span } from "netra-sdk/decorators";

@workflow({ name: "order-fulfillment" })
class OrderWorkflow {
  async run(order: { id: string; items: unknown[] }) {
    Netra.setRootInput(order);

    const result = await new OrderAgent().orchestrate(order);

    Netra.setRootOutput(result);
    return result;
  }
}

class OrderAgent {
  @task({ name: "validate-order" })
  async validate(order: { items: unknown[] }) {
    if (!order.items?.length) {
      throw new Error("Order must contain at least one item");
    }
  }

  @span({ name: "shipping-quote", asType: SpanType.TOOL })
  async dispatch(order: { id: string }) {
    return { status: "queued", orderId: order.id };
  }

  @agent({ name: "order-agent" })
  async orchestrate(order: { id: string; items: unknown[] }) {
    await this.validate(order);
    return this.dispatch(order);
  }
}
```

Decorators automatically capture parameters and exceptions. Focus instrumentation on high-value workflow boundaries to avoid noisy traces.

## Agent Naming

Netra groups traces by agent using the `netra.agent.name` attribute. Online evaluations and the agent views in the dashboard filter on it, so every agent needs one stable, readable name.

There is no setter for this attribute. The SDK sets it from the name of the innermost `@agent` span, and it stamps the same value on every span started inside that agent: LLM calls, tools and tasks. To set it, wrap each agent's run with `@agent` and give it an explicit name.

### Put `@agent` on the entry method, not on the class

Decorate the method that runs the agent, and always pass `name`:

```typescript
import { agent } from "netra-sdk/decorators";

class SupportAgent {
  @agent({ name: "support-agent" })
  async run(message: string): Promise<string> {
    // every span started in here gets netra.agent.name = "support-agent"
  }
}
```

Avoid decorating the whole class with `@agent`. On a class, every method becomes its own agent span named `<name>.<methodName>` (for example `support-agent.run` and `support-agent.lookup`), so the agent appears under a different name for each method. Any `@task` method inside the class also gets an extra agent span wrapped around it.

If you leave out `name`, the method's name is used, which ties the agent name to your code. Always pass an explicit name.

### Multi-agent applications

Give each agent its own `@agent({ name })`. When agents call each other, each span carries the name of the innermost agent. Work done by a sub-agent is attributed to that sub-agent, and work done after it returns is attributed to the caller again.

```typescript
class PlannerAgent {
  @agent({ name: "planner-agent" })
  async plan(task: string) {
    const steps = await makePlan(task);
    return Promise.all(steps.map((step) => new ResearchAgent().research(step)));
  }
}

class ResearchAgent {
  @agent({ name: "research-agent" })
  async research(step: string) {
    // spans in here get netra.agent.name = "research-agent"
  }
}
```

### Manual spans do not set the agent name

In the TypeScript SDK, `Netra.startSpan(name, { asType: SpanType.AGENT })` creates an agent-typed span but does **not** set `netra.agent.name` on it or on its children. Only the `@agent` decorator sets the name. If agent logic is not in a class method, move it into one and decorate that method. Don't rely on a manual agent span for naming.

### Framework-native agents

Some auto-instrumentations set agent names from the framework's own agent objects. For example, the OpenAI Agents integration sets `netra.agent.name` from each agent's `name`. When a framework doesn't set it, wrap the call that runs the agent in an `@agent({ name })` method.

## Manual Instrumentation

Unlike Python, TypeScript has no built-in context manager pattern. When using `Netra.startSpan()`, **always** call `span.end()`, typically in a `finally` block.

```typescript
import { Netra, SpanType } from "netra-sdk";
import type { UsageModel } from "netra-sdk";

async function chatWithAI(userMessage: string): Promise<string> {
  Netra.setRootInput(userMessage);

  const span = Netra.startSpan("chat-completion", {
    asType: SpanType.GENERATION,
    moduleName: "chat",
    attributes: { entrypoint: "chatWithAI" },
  });

  span.setPrompt(userMessage);
  span.setModel("gpt-4");
  span.setLlmSystem("openai");
  span.addEvent("generation.started");

  try {
    const responseText = "Hello from model";

    span.setUsage([
      {
        model: "gpt-4",
        cost_in_usd: 0.001,
        usage_type: "chat",
        units_used: 1,
      },
    ]);
    span.setSuccess();
    Netra.setRootOutput(responseText);
    return responseText;
  } catch (error: any) {
    span.setError(error?.message || "unknown error");
    throw error;
  } finally {
    span.end();
  }
}
```

### Automatic Lifecycle Management

Use `startActiveSpan()` when possible. It **automatically** handles span completion and error tracking.

```typescript
const result = Netra.startActiveSpan(
  "my-operation",
  { asType: SpanType.TOOL },
  async (span) => {
    span.setAttribute("key", "value");
    return await doWork();
  },
);
```

## Context Tracking

Set context for trace grouping and filtering:

```typescript
Netra.setUserId("user-123");
Netra.setSessionId("session-abc");
Netra.setTenantId("tenant-xyz");
Netra.setCustomAttributes("feature", "chat-v2");
```

## Root Input & Output

Use `setRootInput` and `setRootOutput` to record the top-level input and output on the **root span** of the current trace. These values appear as the `input` and `output` attributes on the trace in the Netra dashboard, making it easy to see what went in and what came out at a glance.

**Always set root input at the entry point of your workflow and root output before returning the final result.** This should be the default practice for every instrumented application.

```typescript
import { Netra } from "netra-sdk";

Netra.setRootInput({ query: "What is the weather today?" });

// ... run your pipeline / agent / chain ...

Netra.setRootOutput("The weather today is sunny with a high of 72°F.");
```

Both methods accept any serializable value (strings, objects, arrays, etc.). The SDK serializes the value to a string internally.

### Generator / SSE streaming (Express, Next.js, Hono, etc.)

In web frameworks, streaming responses are often sent as formatted SSE strings (`"data: ...\n\n"`) or via `res.write()`. Because the output is transformed before being sent, you cannot simply wrap the raw stream — you need to **manually accumulate** the content chunks and call `setRootOutput` after iteration completes.

```typescript
import { Netra } from "netra-sdk";

app.post("/api/chat/stream", async (req, res) => {
  const span = Netra.startSpan("chat-stream");
  Netra.setSessionId(req.body.sessionId);
  Netra.setRootInput(req.body.message);

  const collected: string[] = [];

  try {
    const stream = await agent.run(req.body.message, { stream: true });

    for await (const chunk of stream) {
      if (chunk.content) {
        collected.push(chunk.content);
        res.write(`data: ${chunk.content}\n\n`);
      }
    }

    Netra.setRootOutput(collected.join(""));
    res.write("data: [DONE]\n\n");
    res.end();
    span.setSuccess();
  } catch (error: any) {
    span.setError(error?.message || "unknown error");
    res.end();
  } finally {
    span.end();
  }
});
```

**Rule of thumb:** Use manual accumulation + `setRootOutput` when the handler transforms or formats chunks before sending (SSE, WebSocket frames, custom protocols). This ensures the root span captures the clean response content without framing artifacts.

## Root Span Wrapper

When `enableRootSpan` is enabled, use `runWithRootSpan()` to execute code within the root span context. Any spans created inside the callback are automatically **parented to the root span**.

```typescript
await Netra.init({ appName: "my-app", enableRootSpan: true });

Netra.runWithRootSpan(() => {
  // All spans created here are children of the root span
  doWork();
});
```

## Recommended Rollout Strategy

1. Start with auto-instrumentation for broad, immediate coverage.
2. Add decorators for business semantics (`@workflow` → `@agent` → `@task`), with an explicit `name` on every `@agent`.
3. Use manual spans only for operations requiring precise boundaries or custom metadata.

## Validation Checklist

1. `await Netra.init()` is called once at startup — always awaited.
2. Initialization happens **before** instrumented library usage.
3. `experimentalDecorators: true` is set in `tsconfig.json` if using decorators.
4. Manual spans always call `span.end()` in a `finally` block.
5. `Netra.setRootInput()` is called at the entry point with the user's input, and `Netra.setRootOutput()` is called with the final result before returning. For SSE/generator streaming, chunks are accumulated and `setRootOutput` is called after iteration completes.
6. Every agent's run goes through an `@agent({ name })` method with a stable, human-readable name, so `netra.agent.name` is set on its spans. `@agent` is not used on whole classes, and manual `SpanType.AGENT` spans are not relied on for naming.
7. `await Netra.shutdown()` is called on graceful app termination.
8. All `NetraInstruments` values and `SpanType` values used are verified against the official Netra documentation listed in the **References** section below.

## References

- https://docs.getnetra.ai/Observability/Traces/auto-instrumentation
- https://docs.getnetra.ai/Observability/Traces/decorators
- https://docs.getnetra.ai/Observability/Traces/manual-tracing
- https://docs.getnetra.ai/Observability/Traces/configuration/initialization
- https://docs.getnetra.ai/sdk-reference/sdk/typescript
