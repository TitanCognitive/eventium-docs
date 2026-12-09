# cURL examples

> Every call on this page was executed against the live production API on
> 2026-11-10 and returned the status shown. Credentials are redacted.


## Setup

```bash
export EVENTIUM_API_KEY="your-key-here"
export EVENTIUM_API="https://api.eventium.ai"
```

## Health — no credential needed

```bash
curl -s "$EVENTIUM_API/api/health"
```

## Who am I, and what may I do?

The best first call. `200`.

```bash
curl -s "$EVENTIUM_API/api/me/capabilities" -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{
  "access_mode": "internal",
  "access_overlays": [
    { "kind": "verified_titanvx_domain",
      "profile_key": "titanvx_internal_product_access_v1",
      "version": 1 }
  ]
}
```

`access_mode` matters — see [authentication](../authentication.md#capabilities).

## Which workspaces can this credential act in?

`200`.

```bash
curl -s "$EVENTIUM_API/api/me/scopes" -H "X-Api-Key: $EVENTIUM_API_KEY"
```

## Installed skills

`200`.

```bash
curl -s "$EVENTIUM_API/api/skills" -H "X-Api-Key: $EVENTIUM_API_KEY"
```

## MCP tools visible to this credential

`200`. Returns `{"tools":[]}` today — accurate for the credential, see
[MCP status](../mcp/README.md#status--read-before-you-spend-time-on-setup).

```bash
curl -s "$EVENTIUM_API/api/mcp/tools" -H "X-Api-Key: $EVENTIUM_API_KEY"
```

## Key lifecycle

```bash
# Create (secret returned once)
curl -s -X POST "$EVENTIUM_API/api/api-keys" \
  -H 'Content-Type: application/json' \
  -d '{"name":"example-key"}'

# List (metadata only)
curl -s "$EVENTIUM_API/api/api-keys" -H "X-Api-Key: $EVENTIUM_API_KEY"

# Revoke
curl -s -X POST "$EVENTIUM_API/api/api-keys/<KEY_ID>/revoke" \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

After revocation the next call returns `401 {"error":"Invalid API key"}`.

## Always check the status code

```bash
curl -s -o /tmp/body.json -w '%{http_code}\n' \
  "$EVENTIUM_API/api/me/capabilities" -H "X-Api-Key: $EVENTIUM_API_KEY"
cat /tmp/body.json
```

A `503` body distinguishes "plan limits not configured" from an Atlas outage — both are
`503` but need different responses from you.
