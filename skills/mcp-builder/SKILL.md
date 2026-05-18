---
name: mcp-builder
description: Wire the agent to private data sources, internal tools, and third-party APIs using the Model Context Protocol (MCP). Use when the user wants to "connect to" or "integrate with" a system the agent cannot currently reach — internal databases, custom APIs, on-prem services, or proprietary tooling.
---

# mcp-builder

MCP (Model Context Protocol) is the standardized bridge between an LLM agent and external capabilities. `mcp-builder` scaffolds new MCP servers and wires them into OpenClaw so the agent can call them like first-class tools.

## When to use

- The user says "connect Claude/OpenClaw to <our internal X>".
- The agent needs to read a system that has no off-the-shelf connector.
- You are exposing a private API to the agent and want it discoverable.
- The user wants to compose multiple existing tools into a higher-level MCP.

## When NOT to use

- A public MCP server already exists for the target system. Install that instead.
- The user only needs a one-off script. Write a Python helper, not an MCP server.

## Inputs

| Field | Required | Notes |
|---|---|---|
| `system_name` | yes | What you are bridging to (e.g. "Stripe", "internal-billing-db"). |
| `auth_model` | yes | `none / api-key / oauth / mtls / custom`. |
| `tools` | yes | The list of operations to expose, with name, description, and JSON-schema inputs. |
| `resources` | no | Read-only resources the agent can subscribe to (logs, files, streams). |
| `language` | no | `typescript` (default) or `python`. |

## Workflow

1. **Map the surface area.** Ask the user to list the 5–10 operations the agent will actually need. Resist exposing the entire underlying API.
2. **Choose transport.** `stdio` for local dev, `http+sse` for production.
3. **Scaffold the server.** Use the official MCP SDK in the chosen language. Generate `package.json` / `pyproject.toml`, a `server.ts` / `server.py`, and a `manifest.json`.
4. **Implement each tool.** For each operation: define inputs as JSON schema, implement the call, return a structured result. Always include an `error` branch.
5. **Auth.** Wire secrets through environment variables — never inline them into the manifest.
6. **Register with OpenClaw.** Add the server to the agent config and verify the agent can list its tools.
7. **Smoke test.** From the agent, call each tool with a happy-path input and one bad input. Confirm errors are readable.

## Tool description contract

Every tool description must answer three questions in this order:

1. **What does it do?** (one short clause)
2. **When should the agent call it?** (the trigger)
3. **What does it return?** (shape, not just type)

Bad: `getUser — gets a user`
Good: `getUser — fetch a single user by ID; use when the agent has a user_id and needs profile fields; returns { id, email, plan, createdAt }`.

## Safety

- Default to read-only tools. Write operations should require explicit confirmation in the description.
- Rate-limit the server so a runaway agent loop cannot exhaust your downstream quota.
- Log every call with the agent session ID for audit.

## Examples

**User:** "Hook OpenClaw up to our Postgres so it can answer questions about orders."
→ Scaffold an MCP server with three read-only tools: `listTables`, `describeTable`, `runQuery (SELECT-only)`. No write tools. mTLS auth.

**User:** "I want a custom MCP that wraps our internal feature-flag service."
→ Tools: `listFlags`, `getFlag`, `setFlag` (with confirmation in description). OAuth.
