# Netra Skills

Agent skills for [Netra](https://docs.getnetra.ai), the AI observability platform. They teach coding agents (Claude Code, Cursor, Codex and any other skills-ready agent) to add Netra tracing, evaluations and simulations to an application, and to debug traces through the Netra MCP server.

## Quick Start

### One prompt

Paste this into your coding agent:

```text
Install the Netra skills from https://github.com/KeyValueSoftwareSystems/netra-skills and use them to add tracing to this application with Netra, following best practices.
```

### Install the skills yourself

Install them with the Skills CLI. It detects your coding agents and places the skills where each one expects them:

```bash
npx skills add KeyValueSoftwareSystems/netra-skills
```

To install a single skill, add `--skill <name>`:

```bash
npx skills add KeyValueSoftwareSystems/netra-skills --skill netra-best-practices
```

Then ask your agent: "Use the Netra best practices skill to add tracing to this application."

## Set Your API Key And Region

The skills install and instrument the Netra SDK, but they cannot create an API key for you.

1. Sign in to Netra in your data region ([US](https://app.getnetra.ai/login) or [EU](https://app.eu.getnetra.ai/login)) and create an API key.
2. Set these environment variables for your application:

   | Variable | US | EU |
   | :--- | :--- | :--- |
   | `NETRA_API_KEY` | your API key | your API key |
   | `NETRA_OTLP_ENDPOINT` | `https://api.getnetra.ai/telemetry` | `https://api.eu.getnetra.ai/telemetry` |

Without `NETRA_OTLP_ENDPOINT`, the SDK prints spans to the console instead of sending them to Netra.

## Skills

| Skill | Use it for |
| :--- | :--- |
| `netra-best-practices` | Setting up the SDK and instrumenting your app: tracing, request context (`user_id`, `session_id`, `tenant_id`), custom spans and metrics, evaluations, simulations and troubleshooting. Python and TypeScript. |
| `netra-mcp-usage` | Debugging traces through the Netra MCP server: exact inputs for trace and session queries, filters, operators, sorting and pagination. Needs the [MCP server](#optional-netra-mcp-server). |
| `netra-evaluation-setup` | Turning a QA or development spec into evaluation datasets, evaluators and variable mappings, with an editable plan for you to review first. Needs the [MCP server](#optional-netra-mcp-server). |
| `netra-otel-integration` | Adding Netra tracing to apps in stacks without a Netra SDK (Java/Kotlin, Go, C#/.NET, Ruby, PHP, Rust, Elixir) through OpenTelemetry: OTLP/HTTP export with `x-api-key`, LLM and message tracing, token and cost attributes, agents and tools, root input/output and distributed tracing. Also audits and cleans up tracing that already exists (duplicate LLM spans, double-counted cost, wrong exporters or keys, dead pipelines), with approval for each removal. |

Typical prompts:

- "Use Netra best practices to instrument this FastAPI app."
- "Analyze a failing trace with Netra MCP and identify the root cause."
- "Set up Netra evaluations for this retrieval workflow."

## Optional: Netra MCP Server

`netra-mcp-usage` and `netra-evaluation-setup` call Netra through its MCP server. Tracing with `netra-best-practices` does not need it.

1. Export your API key and the MCP URL for your region:

   ```bash
   export NETRA_API_KEY="your-netra-api-key"
   export NETRA_MCP_URL="https://api.getnetra.ai/mcp" # EU: https://api.eu.getnetra.ai/mcp
   ```

2. Add the Netra server from [`mcp.json`](mcp.json) to your agent's MCP config:

   ```json
   {
     "mcpServers": {
       "netra": {
         "url": "${NETRA_MCP_URL}",
         "headers": {
           "x-api-key": "${NETRA_API_KEY}"
         }
       }
     }
   }
   ```

3. Reload your editor or agent so it discovers the server.

In Cursor the tools appear with a prefix, for example `mcp_netra_netra_query_traces` and `mcp_netra_netra_get_trace_by_id`.

## Cursor Plugin

This repository is also a Cursor-compatible plugin package. Loading it as a plugin gives you the skills and the MCP server config together; set the environment variables above and reload Cursor.

## Repository Layout

- `skills/<name>/SKILL.md`: the skills. `netra-best-practices` keeps its Python and TypeScript guides under `references/`.
- `mcp.json`: the Netra MCP server endpoint and authentication header.
- `.cursor-plugin/plugin.json`: Cursor plugin metadata (name, version, description, keywords, logo).
- `assets/`: plugin assets such as the logo.

## Issues

Report problems at https://github.com/KeyValueSoftwareSystems/netra-skills/issues.
