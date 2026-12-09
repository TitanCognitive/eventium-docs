# Tutorial 2 — Connect an MCP client

**What you will do:** configure an MCP client against Eventium, verify the endpoint, and
understand what you should expect today.

> **Read this first.** The Eventium MCP endpoint is live and authenticates Bearer
> tokens, but the **external API-key lane for third-party MCP clients is not currently
> authorized** — the developer-role grant table is empty. You can complete the setup and
> verify connectivity; you should **not** expect successful tool discovery yet. This
> tutorial is honest about where it stops.

---

## 1. Verify the endpoint is reachable

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://mcp.eventium.ai/health
```

`200`.

## 2. Verify it refuses an unauthenticated call

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://mcp.eventium.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
```

`401` — correct. A connection error instead means DNS or egress, not authorization.

## 3. Configure your client

Pick your client's guide: [Claude Code](../mcp/claude-code.md),
[Claude Desktop](../mcp/claude-desktop.md), [Codex](../mcp/codex.md),
[Cursor](../mcp/cursor.md), or [any compliant client](../mcp/generic.md).

For Claude Code, `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "eventium": {
      "type": "http",
      "url": "https://mcp.eventium.ai/mcp",
      "headers": { "Authorization": "Bearer ${EVENTIUM_TOKEN}" }
    }
  }
}
```

```bash
export EVENTIUM_TOKEN="your-token-here"
```

Keep the token in the environment — `.mcp.json` is usually committed.

## 4. Check the connection

In Claude Code, run `/mcp`. Other clients have an equivalent MCP panel.

**What you should expect today:** a `401`, because of the gate described at the top.
That is the current platform state, not a mistake in your configuration — and knowing
the difference is the point of steps 1 and 2.

## 5. Once the lane is open

`initialize` returns the server identity and negotiated protocol; `tools/list` returns
the tools **your credential is authorized for** — not the server's full inventory.

Two things worth knowing before you build:

- **Discovery and invocation are authorized separately.** A tool missing from your list
  is not merely hidden; calling it by name is still refused. Do not design around a tool
  you can name but cannot call.
- **Engine administration is not exposed.** Memory-bank destruction, domain
  administration and agent lifecycle are internal administrative operations, not
  developer tools.

## Next

[Tutorial 3 — the Playground](./03-playground-walkthrough.md).
