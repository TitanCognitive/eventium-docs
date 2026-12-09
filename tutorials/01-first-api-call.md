# Tutorial 1 — Your first API call

**What you will do:** obtain a credential, call the API, read the response, and clean up
after yourself. About five minutes.

> Every call on this page was executed against the live production API on
> 2026-11-10 and returned the status shown. Credentials are redacted.


---

## 1. Get a credential

```bash
curl -s -X POST https://api.eventium.ai/api/dev/sandbox-key \
  -H 'Content-Type: application/json' \
  -d '{"email":"you@example.com","usecase":"Following tutorial 1"}'
```

```json
{ "key": "TITA..." }
```

Both fields are required, and the field is `usecase` — not `use_case`.

```bash
export EVENTIUM_API_KEY="the-key-you-just-received"
```

> Sandbox keys are a testing utility issued against a shared owner, and they currently
> report `access_mode: internal`. They are fine for this tutorial and wrong for
> production — see [getting started](../getting-started.md#step-1--get-a-credential).

## 2. Ask who you are

```bash
curl -s https://api.eventium.ai/api/me/capabilities \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

Start here rather than with a feature endpoint. The `access_mode` and capabilities in
this response explain every authorization result you will get later — without it, a
`403` is a mystery.

## 3. Call something real

```bash
curl -s https://api.eventium.ai/api/skills -H "X-Api-Key: $EVENTIUM_API_KEY"
```

Returns `200` with the installed skills. Try `/api/me/scopes` too — it shows which
workspaces this credential may act in.

## 4. Read a status code deliberately

```bash
curl -s -o /tmp/out.json -w 'status=%{http_code}\n' \
  https://api.eventium.ai/api/mcp/tools -H "X-Api-Key: $EVENTIUM_API_KEY"
cat /tmp/out.json
```

`200` with `{"tools":[]}`. An empty list is a successful answer meaning "no tools
authorized for this credential" — not a failure. Distinguishing "empty but successful"
from "failed" is the single most useful habit when integrating.

## 5. Clean up

```bash
curl -s "https://api.eventium.ai/api/api-keys" -H "X-Api-Key: $EVENTIUM_API_KEY"
curl -s -X POST "https://api.eventium.ai/api/api-keys/<KEY_ID>/revoke" \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

Verify it is really gone:

```bash
curl -s https://api.eventium.ai/api/me/capabilities -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{ "error": "Invalid API key" }
```

`401`. Revocation is immediate.

## Next

[Tutorial 2 — connect an MCP client](./02-connect-mcp-client.md), or the
[API reference](../api-reference.md).
