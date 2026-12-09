# API reference

Base URL: `https://api.eventium.ai`
Machine-readable specification: [`/api/openapi.json`](https://api.eventium.ai/api/openapi.json)
Interactive: [`/swagger/`](https://api.eventium.ai/swagger/)

---

## What is and is not a developer API

The OpenAPI document publishes **87 operations across 82 paths**. That is an
*implementation inventory*, not the supported developer surface. Operations are
classified by intended exposure **and** by the authorization the server actually
enforces:

| Tier | Operations | Documented here? |
|---|---|---|
| **Public** | 3 | Yes — no credential needed |
| **Developer** | 27 | Yes — this is the supported external surface |
| **Account / sign-in flows** | 9 | Briefly, in [Authentication](./authentication.md) |
| **Privileged** | 3 | Named, with prerequisites |
| **Internal infrastructure** | 45 | **No** |

The classification is derived from `unified_chat/route_capabilities.py` — the
machine-readable route-to-capability map the server itself uses — not from naming
conventions.

> **Not a security mechanism.** Leaving an operation out of this document hides nothing.
> Every endpoint enforces its own authorization server-side, and an undocumented
> operation called with an unentitled credential still fails. Omission here is about
> presenting a coherent, supported surface — not about concealment.

### Why the internal infrastructure tier is not a developer API

44 of the 45 internal operations belong to a single family: administrative operations
against the memory engine itself — loading and unloading state, lifecycle control,
operator intervention. They are gated on an internal runtime-administration capability
that is **denied** to every customer-facing role, including `billing_admin`, `editor`,
`member` and `viewer`. They are operational controls, not developer integration points,
and no credential a developer can obtain reaches them.

Atlas capability *is* available to developers — through the supported, scoped interfaces
documented below and through [MCP](./mcp/README.md), rather than through raw engine
administration.

---

## Public (no credential)

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Liveness. Returns 200 when the API is serving. |
| GET | `/api/health/deps` | Dependency health, including upstream services. |
| GET | `/api/public-config` | Client configuration safe to expose to browsers. |

```bash
curl -s https://api.eventium.ai/api/health
```

---

## Developer surface

All of these accept either an API key (`X-Api-Key`) or a signed-in browser session.
Where a capability is named, the credential must carry it; see
[Authentication](./authentication.md#capabilities).

### Identity and entitlement

| Method | Path | Capability | Notes |
|---|---|---|---|
| GET | `/api/me/capabilities` | — | What this credential may do. **Best first call.** |
| GET | `/api/me/scopes` | — | Workspaces/scopes the credential can act in. |

### API keys

| Method | Path | Capability | Notes |
|---|---|---|---|
| POST | `/api/api-keys` | — | Create. Returns the secret **once**. |
| GET | `/api/api-keys` | — | List. Metadata only — never returns secrets. |
| POST | `/api/api-keys/{key_id}/revoke` | — | Revoke. Effective immediately. |
| DELETE | `/api/api-keys/{key_id}` | — | Delete. |

### Chat and threads

| Method | Path | Capability |
|---|---|---|
| GET, POST | `/api/chat/threads` | `single_agent` |
| POST | `/api/chat/stream` | `single_agent` |

`/api/chat/stream` is a streaming endpoint — read it incrementally rather than waiting
for a complete body.

### Workspaces

| Method | Path | Capability |
|---|---|---|
| POST | `/api/workspaces/{workspace_id}/agent-selection` | `multi_agent` |
| POST | `/api/workspaces/{workspace_id}/memory-selection` | `multi_agent` |

### MCP over HTTP

| Method | Path | Capability | Notes |
|---|---|---|---|
| GET | `/api/mcp/tools` | — | Tools visible to this credential. |
| POST | `/api/mcp/tools/install` | — | Install a tool. |
| POST | `/api/mcp/tools/invoke` | — | Invoke a tool by name. |

This is the HTTP convenience lane. For a real MCP client, use the MCP endpoint itself —
see [MCP integration](./mcp/README.md).

> **Current behaviour.** `GET /api/mcp/tools` returns `{"tools":[]}` for a sandbox
> credential. The endpoint works; the curated tool catalogue that populates it is
> **implemented but not deployed**. An empty list is an accurate answer for that
> credential, not an error.

### Skills

| Method | Path | Capability |
|---|---|---|
| GET | `/api/skills` | — |
| POST | `/api/skills/install` | — |

**Rules are not a REST operation.** `/api/rules` and `/api/rules/apply` were
published as placeholders with no registered route: every method answered `405`.
They were removed from the specification on 2026-11-10 rather than left
documented, because a published operation that cannot be called is a false
contract. Behavioural rules are authored and listed through MCP (`rule_add`,
`rules_list`) - see [REST or MCP](https://developer.eventium.ai/docs/integrations/rest-or-mcp.html)
for the full correspondence.

### Marketplace (Exchange)

| Method | Path | Capability |
|---|---|---|
| GET | `/api/marketplace/listings` | `marketplace_browse` |
| POST | `/api/marketplace/listings` | `marketplace_publish` |
| POST | `/api/marketplace/listings/{listing_id}/install` | `marketplace_install` |

### Documents and media

| Method | Path | Capability |
|---|---|---|
| POST | `/api/documents/ingest` | — |
| POST | `/api/media/uploads/init` | `media_upload` |

### Webhooks

| Method | Path | Capability |
|---|---|---|
| GET, POST | `/api/webhooks/endpoints` | — |
| PATCH, DELETE | `/api/webhooks/endpoints/{endpoint_id}` | — |
| GET | `/api/webhooks/events` | — |
| GET | `/api/webhooks/deliveries` | — |
| POST | `/api/webhooks/test` | — |

---

## Privileged

Documented because you may encounter them, with their prerequisites stated.

| Method | Path | Prerequisite |
|---|---|---|
| POST | `/api/dev/sandbox-key` | `SANDBOX_KEYS_ENABLED`, a valid configured sandbox owner, and optionally an `X-Sandbox-Secret` header. See the caveat in [Getting started](./getting-started.md#step-1--get-a-credential). |
| GET | `/api/runtime/status` | Session/runtime bootstrap. |
| GET | `/api/runtime/context` | Session/runtime bootstrap. |

`GET /api/dev/sandbox-keys` requires an `email` query parameter and returns only the keys
matching it.

---

## Errors

Errors are JSON with at least an `error` field.

| Status | Meaning | Typical cause |
|---|---|---|
| `400` | Bad request | Missing or malformed field. Check exact field names — e.g. the sandbox endpoint wants `usecase`, not `use_case`. |
| `401` | Unauthenticated | Missing, malformed, revoked or unknown credential. Body: `{"error":"Invalid API key"}`. |
| `403` | Not entitled | Authenticated, but the credential lacks the capability. |
| `404` | Not found, or feature disabled | Also returned when a feature is switched off, e.g. `{"error":"Sandbox keys disabled"}`. |
| `413` | Payload too large | Exceeds a content or packet bound. |
| `429` | Rate limited | Back off and retry. |
| `503` | Dependency unavailable or fail-closed | Includes `{"error":"Plan limits not configured"}` and Atlas unavailability. **Not** a bad credential. |

A `503` is deliberate fail-closed behaviour: when the platform cannot confirm you are
within your allowance, it refuses rather than permitting unmetered use. See
[Troubleshooting](./troubleshooting.md).

---

## Rate limits and pagination

Per-plan request allowances are enforced from a server-side plan table. **That table is
currently empty**, so metered endpoints fail closed with `503` for non-sandbox keys
rather than applying a default. Concrete published limits will be added here when the
values are configured.

Listing endpoints currently return complete result sets with a server-side cap (the
sandbox key listing caps at 500). No cursor pagination is exposed yet.
