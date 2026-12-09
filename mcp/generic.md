# Any standards-compatible MCP client — Eventium MCP setup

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

Eventium implements standard MCP over streamable HTTP, so any compliant client works.

| Setting | Value |
|---|---|
| URL | `https://mcp.eventium.ai/mcp` |
| Transport | Streamable HTTP |
| Protocol version | `2025-06-18` |
| Authorization | **OAuth 2.1**, discovered per RFC 9728 from the `401`'s `WWW-Authenticate` header. PKCE `S256`. |
| Auth header (legacy) | `Authorization: Bearer <token>` — the API-key lane, not authorized today |
| Content type | `application/json` |
| Accept | `application/json, text/event-stream` |

## Handshake

Send `initialize`, then `tools/list`:

```bash
curl -sS -X POST https://mcp.eventium.ai/mcp \
  -H "Authorization: Bearer $EVENTIUM_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize",
       "params":{"protocolVersion":"2025-06-18","capabilities":{},
                 "clientInfo":{"name":"my-client","version":"1.0.0"}}}'
```

A successful response carries the server identity and negotiated protocol version.

## Connection lifecycle

- Re-run `initialize` on reconnect; do not assume prior state survives.
- Treat `401` as terminal for that token — retrying unchanged will not help.
- Back off on `503`; it signals a dependency is unavailable, not a client error.
- Tool catalogues are per-credential, so refresh `tools/list` after any entitlement
  change rather than caching indefinitely.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| `401` | Token present and spelled `Authorization: Bearer <token>`. Today, also the external-lane gate above. |
| Server not listed | Config file path and JSON validity — a trailing comma silently disables the whole file in most clients. |
| Connects, no tools | Your credential may be authorized for no tools, or the curated catalogue is not deployed yet. Both are expected today. |
| Memory tool times out | Atlas recall availability — see [troubleshooting](../troubleshooting.md#503--atlas-unavailable). |

Full guide: [troubleshooting](../troubleshooting.md).
