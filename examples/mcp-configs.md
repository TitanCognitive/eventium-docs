# MCP client configurations

Ready-to-paste blocks for every supported client. Endpoint and protocol are identical
across all of them; only the file format and location differ.

| | |
|---|---|
| URL | `https://mcp.eventium.ai/mcp` |
| Transport | Streamable HTTP |
| Protocol | `2025-06-18` |
| Auth | `Authorization: Bearer <token>` |

See [MCP status](../mcp/README.md#status--read-before-you-spend-time-on-setup) before
assuming these will complete discovery today.

## Claude Code — `.mcp.json`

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

## Claude Desktop — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "eventium": {
      "type": "http",
      "url": "https://mcp.eventium.ai/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN_HERE" }
    }
  }
}
```

## Cursor — `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "eventium": {
      "url": "https://mcp.eventium.ai/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN_HERE" }
    }
  }
}
```

## Codex — `~/.codex/config.toml`

```toml
[mcp_servers.eventium]
url = "https://mcp.eventium.ai/mcp"

[mcp_servers.eventium.headers]
Authorization = "Bearer ${EVENTIUM_TOKEN}"
```

## Credential handling

Prefer `${EVENTIUM_TOKEN}` where the client expands environment variables (Claude Code,
Codex). Claude Desktop and Cursor do not, so the token is written literally — restrict
file permissions and add the file to `.gitignore`.

Never commit a token. If one reaches a repository, revoke it rather than rewriting
history.
