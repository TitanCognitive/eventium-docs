# Getting started

From nothing to a working API call in about five minutes.

Everything on this page was executed against the live production API on 2026-11-10. The
responses shown are real, with identifiers and credentials redacted.

---

## What Eventium gives you

Eventium is a platform for building agents and applications that **remember**. Beyond the
usual request/response API, it provides a persistent representation and memory foundation
(**Atlas**) so your agents keep continuity and grounded context across sessions, rather
than starting cold every time.

For developers that means three things:

1. A **REST API** for workspaces, agents, chat, skills, rules, webhooks and marketplace
   operations.
2. An **MCP endpoint** so MCP-compatible clients (Claude Code, Claude Desktop, Codex,
   Cursor) can discover and invoke Eventium tools directly.
3. A **browser Playground** for trying operations without writing code first.

See [Platform concepts](./concepts.md) for how Nova, Orion, Forge, Apex, Pilot, Aurora and
Exchange fit together.

---

## Step 1 — Get a credential

You have two options, and the right one depends on what you are doing.

> **Important — read before using a sandbox key.**
> Sandbox keys are a **documentation and testing utility**, not a preview of a normal
> developer account. Every anonymous sandbox key is issued against a single shared
> sandbox owner, and that owner currently resolves to an internal identity. A sandbox
> key therefore reports `access_mode: internal` and carries an internal billing bypass.
>
> Two consequences you should not ignore:
> 1. **A sandbox key does not represent external developer permissions.** Anything you
>    verify with it may behave differently with a real account key, so do not use it to
>    conclude that your integration's authorization is correct.
> 2. **All sandbox keys share one account.** Treat anything you do with one as
>    effectively shared, and do not put real or sensitive data behind it.
>
> Use an **account key** (Option B) for anything you intend to ship.

### Option A — Sandbox key (evaluation and documentation only)

```bash
curl -X POST https://api.eventium.ai/api/dev/sandbox-key \
  -H 'Content-Type: application/json' \
  -d '{
        "email": "you@example.com",
        "usecase": "Evaluating the Eventium API"
      }'
```

Response:

```json
{ "key": "TITA..." }
```

Note the field is `usecase`, not `use_case`. Both `email` and `usecase` are required; omit
either and you get `400 {"error":"Valid email is required"}` or
`400 {"error":"Use case is required"}`.

**The key is shown once.** Store it now; there is no way to retrieve it later.

To list the keys you created, pass the **same email** you registered with — it is a
required parameter, and requests without it are rejected:

```bash
curl -s "https://api.eventium.ai/api/dev/sandbox-keys?email=you%40example.com"
```

### Option B — Account key (use this for real integrations)

Sign in at `https://api.eventium.ai/keys` and create a key in the UI, or call the API with
your session:

```bash
curl -X POST https://api.eventium.ai/api/api-keys \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-first-key"}'
```

Response: `{ "key": "..." }` — again, shown once only.

> **Heads up.** Non-sandbox keys currently authenticate correctly but return
> `503 {"error":"Plan limits not configured"}` on metered endpoints, because the per-plan
> allowance table is empty and the API fails closed rather than permitting unmetered use.
> This is a configuration gate, not a defect in your key. Sandbox keys are exempt.

---

## Step 2 — Make your first request

Send the key in the **`X-Api-Key`** header:

```bash
curl -s https://api.eventium.ai/api/me/capabilities \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

Real response (truncated):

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

This endpoint is the best first call: it tells you who the platform thinks you are and what
you are allowed to do, which makes every later authorization result interpretable.

### A few more that work immediately

```bash
# Which workspaces/scopes can this credential act in?
curl -s https://api.eventium.ai/api/me/scopes -H "X-Api-Key: $EVENTIUM_API_KEY"

# Installed skills
curl -s https://api.eventium.ai/api/skills -H "X-Api-Key: $EVENTIUM_API_KEY"

# MCP tools visible to this credential
curl -s https://api.eventium.ai/api/mcp/tools -H "X-Api-Key: $EVENTIUM_API_KEY"
```

`/api/mcp/tools` returns `{"tools":[]}` for a sandbox credential today — the curated tool
catalogue is **implemented but not yet deployed**. The endpoint itself is working; the
empty list is accurate for that credential, not an error.

---

## Step 3 — Check your work in the Playground

Open **`https://api.eventium.ai/playground`**, pick the same operation, and run it in the
browser. The Playground shows the real HTTP status and response body, and exports the
equivalent cURL and Python. See the [Playground guide](./playground.md).

---

## Step 4 — Revoke when you are done

Credentials should be short-lived when you are only evaluating. List your keys (metadata
only — secrets are never returned):

```bash
curl -s https://api.eventium.ai/api/api-keys -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{ "keys": [ { "id": "58ac0d7d-…", "name": "Sandbox key (you@example.com)",
              "active": true, "created_at": "2026-11-10T10:50:39Z",
              "last_used_at": null } ] }
```

Revoke by id:

```bash
curl -s -X POST https://api.eventium.ai/api/api-keys/<KEY_ID>/revoke \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{ "status": "ok" }
```

Revocation takes effect immediately. The next request with that key returns:

```json
{ "error": "Invalid API key" }
```

with HTTP `401`. (Verified end to end on 2026-11-10.)

---

## Next

- **[Authentication](./authentication.md)** — credential types, and when an API key is the
  wrong tool.
- **[API reference](./api-reference.md)** — the 30 operations supported for external
  developers.
- **[MCP integration](./mcp/README.md)** — connect your editor or agent client.
- **[Tutorial 1](./tutorials/01-first-api-call.md)** — the same journey, with more
  explanation of each response.
