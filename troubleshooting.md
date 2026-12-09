# Troubleshooting

Grouped by what you actually see. Every status below is a real response from the
deployed API.

---

## 401 — `{"error":"Invalid API key"}`

The credential was rejected. In order of likelihood:

1. **The key was revoked.** Revocation is immediate. Check with
   `GET /api/api-keys` — a revoked key shows `"active": false`.
2. **Wrong header.** It is `X-Api-Key`, not `Authorization`, `Api-Key` or `X-API-KEY`
   with different casing in a client that forwards headers literally.
3. **Truncated key.** Secrets are shown once; a copy/paste that clipped a character
   fails identically to a wrong key.
4. **Wrong environment.** A key issued against one deployment is meaningless on another.

Confirm the key works at all before debugging anything else:

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  https://api.eventium.ai/api/me/capabilities -H "X-Api-Key: $EVENTIUM_API_KEY"
```

`200` means the credential is fine and your problem is elsewhere.

---

## 403 — authenticated but not entitled

Your credential is valid; it does not hold the capability the endpoint requires. This is
not a bug and retrying will not help.

```bash
curl -s https://api.eventium.ai/api/me/capabilities -H "X-Api-Key: $EVENTIUM_API_KEY"
```

Compare what you hold against the capability named for that endpoint in the
[API reference](./api-reference.md). If you expected a capability you do not have, the
question is about your account's entitlement, not your code.

---

## 503 — `{"error":"Plan limits not configured"}`

**This is not a problem with your key.** The per-plan request allowance table is empty,
and the API fails closed rather than permitting unmetered use. Any non-sandbox key hits
it on metered endpoints.

Fail-closed is deliberate here: silently allowing unlimited usage when the limit is
unknown would be worse than refusing. There is nothing you can do client-side — the
limits must be configured server-side. Sandbox keys are exempt, which is why the
quickstart uses one.

---

## 503 — Atlas unavailable

Calls depending on live memory recall may return `503` or time out. The transport
between the API and the memory service is healthy; the backing engine is under active
triage.

Design for it rather than assuming it away:

- Treat memory recall as **best-effort** and degrade gracefully.
- Back off and retry rather than hammering — the failure is upstream of you.
- Do not interpret it as an authorization problem; your credential is fine.

---

## 400 — field name mismatches

The most common cause is a near-miss on a field name. Two that catch people:

| Endpoint | Correct | Commonly mistyped |
|---|---|---|
| `POST /api/dev/sandbox-key` | `usecase` | `use_case` |
| `GET /api/dev/sandbox-keys` | `email` (required) | omitted entirely |

The response names the offending field — read it literally before changing anything
else.

---

## 404 — feature disabled, not missing

`404` sometimes means a feature is switched off rather than a wrong path:

```json
{ "error": "Sandbox keys disabled" }
```

A bare 404 with no body is a wrong path; a 404 with an explanatory body is a disabled
feature. The distinction matters because one is your bug and the other is not.

---

## MCP: 401 on every call

If an external MCP client cannot authenticate at all today, that is expected: the
developer-role grant authorizing the **external API-key lane** is not configured. The
endpoint is live and the Bearer mechanism works, but third-party clients are not yet
admitted.

Check the endpoint is reachable and correctly refusing:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://mcp.eventium.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
```

`401` is the correct answer. A connection error means DNS or network instead.

---

## MCP: connected but `tools/list` is empty

Two possible causes, and they are indistinguishable from the client:

1. Your credential is authorized for no tools.
2. The curated tool catalogue is **implemented but not deployed** on the running
   service.

Both are expected today. An empty list is an accurate answer, not a malfunction.

---

## MCP: a tool is listed but invocation is refused

Working as designed. Discovery and invocation are authorized **independently** —
filtering the catalogue is a usability feature, and the invocation check is the actual
control. Do not build around a tool you can name but are not entitled to call.

---

## Requests succeed locally but fail from your server

Almost always one of:

- **Different key per environment** — check which one is actually loaded.
- **Egress filtering** — your host cannot reach `api.eventium.ai`. Test with `curl`
  from that host, not your laptop.
- **Header stripped by a proxy** — some proxies drop unknown `X-` headers. Log the
  outbound request as sent, not as constructed.

---

## Still stuck

Capture, with the credential redacted:

1. The full request line and headers.
2. The complete response status and body.
3. The timestamp in UTC.

The response body almost always names the specific problem. Reading it literally
resolves most issues faster than changing code.
