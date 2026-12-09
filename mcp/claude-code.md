# Claude Code — Eventium MCP setup

> **Status, measured 2026-12-09. There are TWO lanes and they are in different states.**
>
> **OAuth (use this one).** The discovery chain is complete and verified: an unauthenticated
> request returns `401` with `WWW-Authenticate: Bearer realm="Eventium MCP",
> resource_metadata=...`; that URL resolves; it names `https://api.eventium.ai` as the
> authorization server; and that host serves `authorize` and `token` with PKCE `S256`. A
> client that implements OAuth needs no header and no token from you.
> **What is NOT verified: the flow end to end.** Nobody has independently completed consent,
> exchanged a code and listed tools from a third-party client. Discovery working is not the
> same claim, and this page does not make the larger one.
>
> **API key / Bearer header.** Still **not authorized** for third-party MCP clients — the
> developer-role grant table is empty. Unchanged, and not expected to work today.
>
> **Three of the seven memory tools cannot be authorized on the OAuth lane yet**:
> `rule_add`, `rules_list` and `memory_persist`. See
> [MCP status](./README.md#status--read-before-you-spend-time-on-setup).

---

Claude Code reads MCP servers from `.mcp.json` in your project root, or from your
user-level configuration.

## Prerequisites

- Claude Code installed and working.
- Nothing else. The OAuth lane below needs no credential from you.

## Configure — OAuth (recommended)

No token, no header. The client discovers the authorization server from the endpoint
itself and runs the browser sign-in once.

```json
{
  "mcpServers": {
    "eventium": {
      "type": "http",
      "url": "https://mcp.eventium.ai/mcp"
    }
  }
}
```

On first use the client opens a browser for consent. Nothing is stored in this file, so
it is safe to commit.

**Ask only for the scopes you need.** The resource advertises `rule.read` and
`rule.write` alongside the memory scopes, but the API cannot grant them yet — see the
status note above. Requesting a scope the API does not recognise currently yields the
full default set rather than an error, so an over-broad consent screen is a symptom of
that defect, not of the client.

## Configure — API key header (not authorized today)

Kept for when the external API-key lane is enabled. **It will not work now, and
there is currently no way to obtain a token that would make it work** — the
developer-role grant table is empty. This section has one prerequisite, an
Eventium Bearer token, and that prerequisite is the reason the section does not
apply to you yet. Use OAuth above.


Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "eventium": {
      "type": "http",
      "url": "https://mcp.eventium.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${EVENTIUM_TOKEN}"
      }
    }
  }
}
```

Export the token in the shell you launch Claude Code from:

```bash
export EVENTIUM_TOKEN="your-token-here"
```

Keep the token in the environment, not in the file — `.mcp.json` is usually committed.

## Verify

Run `/mcp` inside Claude Code. The `eventium` server should appear as connected, and its
authorized tools should be listed.

## First invocation

Ask Claude Code to use an Eventium tool by name once one is listed. If the tool is named
but refused, that is authorization working as designed — discovery and invocation are
checked separately.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| `401` | Token present and spelled `Authorization: Bearer <token>`. Today, also the external-lane gate above. |
| Server not listed | Config file path and JSON validity — a trailing comma silently disables the whole file in most clients. |
| Connects, no tools | Your credential may be authorized for no tools, or the curated catalogue is not deployed yet. Both are expected today. |
| Memory tool times out | Atlas recall availability — see [troubleshooting](../troubleshooting.md#503--atlas-unavailable). |

Full guide: [troubleshooting](../troubleshooting.md).
