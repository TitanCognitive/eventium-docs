# Authentication

Eventium accepts several credential types. Picking the right one matters, because they
are not interchangeable and an API key is the wrong answer for some integrations.

---

## Credential types

| Type | Header / cookie | Use it for |
|---|---|---|
| **API key** | `X-Api-Key: <key>` | Server-to-server calls, scripts, CI, your own backend. |
| **Bearer token** | `Authorization: Bearer <jwt>` | Clients holding a user's session token, including MCP. |
| **Session cookie** | `__Host-eventium_session` | Browser use — the portal and Playground. Not for your code. |

The authoritative list is the `securitySchemes` block of
[`/api/openapi.json`](https://api.eventium.ai/api/openapi.json).

---

## API keys

### Creating

Via the UI at `https://api.eventium.ai/keys`, or:

```bash
curl -X POST https://api.eventium.ai/api/api-keys \
  -H 'Content-Type: application/json' \
  -d '{"name": "ci-deploy-bot"}'
```

```json
{ "key": "..." }
```

**The secret is returned exactly once.** There is no endpoint that returns it again —
that is deliberate, and the listing endpoint is metadata-only by design. If you lose it,
revoke the key and create another.

### Using

```bash
curl -s https://api.eventium.ai/api/me/capabilities \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

### Listing

```bash
curl -s https://api.eventium.ai/api/api-keys -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{ "keys": [ { "id": "58ac0d7d-…",
              "name": "ci-deploy-bot",
              "active": true,
              "created_at": "2026-11-10T10:50:39Z",
              "last_used_at": null } ] }
```

`last_used_at` is useful for finding keys you can safely retire.

### Revoking

```bash
curl -s -X POST https://api.eventium.ai/api/api-keys/<KEY_ID>/revoke \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

```json
{ "status": "ok" }
```

Revocation is immediate — the next request returns `401 {"error":"Invalid API key"}`.
Verified end to end on 2026-11-10.

### Expiry and scopes

Keys carry a `scopes` column and are checked against it server-side. There is currently
**no self-service UI or API for setting a custom scope set or an expiry at creation
time**; keys are issued with the default scope set for your account and remain valid
until revoked. Treat revocation as your rotation mechanism, and rotate on a schedule you
control.

This is stated plainly rather than implied: if you need short-lived or narrowly scoped
credentials today, you must implement that lifecycle yourself.

---

## When an API key is the wrong credential

An API key authenticates **you, or your service**. It does not represent another user's
consent.

Use **OAuth** (user-delegated authorization) when your application acts *on behalf of a
signed-in Eventium user* — reading their workspaces, their threads, their memory. The
sign-in flow starts at `/api/auth/oauth/google/start` and completes at
`/api/auth/oauth/callback`.

Do not substitute an API key for OAuth in that situation. It would make your application
act as *your* account rather than the user's, which breaks the tenant boundary, gives
your users no way to revoke your access independently, and attributes their actions to
you. The platform's authorization checks are per-credential, so this is not something a
scope setting can paper over.

| Situation | Credential |
|---|---|
| Your backend calling Eventium as itself | API key |
| A CI job | API key |
| An MCP client you run locally for yourself | Bearer token (see [MCP](./mcp/README.md)) |
| Your product acting for its signed-in users | **OAuth** |

---

## Capabilities

Authorization is capability-based, not role-name-based. Endpoints declare a required
capability (`single_agent`, `multi_agent`, `marketplace_browse`, `media_upload`, …) and
the server resolves whether your credential holds it.

Check what you have before debugging a `403`:

```bash
curl -s https://api.eventium.ai/api/me/capabilities -H "X-Api-Key: $EVENTIUM_API_KEY"
```

The response includes `access_mode` (`free`, `paid`, `internal`, `guest`, `admin_test`)
and any access overlays. `access_mode` is **not** cosmetic — `internal`, for example,
carries a billing bypass. If you see a mode you did not expect, that is worth
understanding before you rely on the behaviour it produces.

Capability resolution **fails closed**. If the platform cannot resolve your entitlement
it returns `503`, never an implicit allow.

---

## Handling credentials safely

- Pass keys in the `X-Api-Key` header. Never in a query string — URLs land in logs,
  browser history and referrer headers.
- Keep keys in environment variables or a secret manager; never commit them. If one
  reaches a Git history, revoke it rather than rewriting history.
- Use separate keys per environment and per service, so you can revoke one without an
  outage everywhere.
- Never put a key in client-side code. Anything shipped to a browser or mobile app is
  public.
- Rotate on a schedule, and revoke keys whose `last_used_at` shows they are idle.

If you believe a key has leaked, revoke it first and investigate afterwards — revocation
is immediate and cheap.
