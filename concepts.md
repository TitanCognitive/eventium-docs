# Platform concepts

What the parts of Eventium are, and which of them you can reach as a developer.

---

## Atlas — the memory foundation

Atlas is Eventium's persistent representation and memory foundation. It is what lets an
agent carry continuity across sessions instead of starting cold each time, and it is the
difference between an assistant that re-derives context every call and one that is
grounded in what came before.

For developers, Atlas provides:

- **Continuity** — context that survives beyond a single conversation.
- **Grounding** — responses anchored in retrieved material rather than invented.
- **Context persistence** — memory scoped to a workspace and its authorized members.

Atlas is reached through **supported, scoped interfaces** — the developer API and the
MCP tool catalogue — not through direct engine access. Raw engine administration
(memory-bank destruction, domain administration, agent lifecycle) is an internal
administrative surface and is not part of the developer API. See
[the API reference](./api-reference.md#why-the-internal-infrastructure-tier-is-not-a-developer-api).

Atlas internals — algorithms, storage design, native implementation — are proprietary
and deliberately not documented here. You do not need them to build against it.

---

## Workspaces: Nova and Orion

| | |
|---|---|
| **Nova** | The **personal** workspace. One user, their own agents, threads and memory. |
| **Orion** | The **team** workspace. Shared membership, shared channels, team-scoped memory with authorization enforced per member. |

Both can route work to Forge and Apex.

Use `GET /api/me/scopes` to see which workspaces a credential can act in — the response
distinguishes personal from team scopes and marks which is selected.

---

## Capabilities

| Surface | What it does | Developer reach |
|---|---|---|
| **Forge** | Produces artifacts — generated, downloadable outputs. | Via workspace routing. |
| **Apex** | Executes governed plans and multi-step work. | Via workspace routing. |
| **Pilot** | Browser and computer-use capability — driving real interfaces. | Not an open developer API today. |
| **Aurora** | Simulation and digital-twin capability. | Not an open developer API today. |
| **Exchange** | Discovery and marketplace — publishing and installing listings. | **Yes** — `/api/marketplace/*`, gated on `marketplace_browse`, `marketplace_publish`, `marketplace_install`. |

Where a surface is marked "not an open developer API today", that is a statement about
the current public surface, not about whether the capability exists.

---

## Skills and rules

**Skills** are packaged capabilities that can be installed into a workspace
(`GET /api/skills`, `POST /api/skills/install`).

**Rules** govern behaviour within a workspace (`GET`/`POST /api/rules`,
`POST /api/rules/apply`).

Both are part of the supported developer surface.

---

## How authorization is organised

Eventium authorizes on **capabilities**, not role names. An endpoint declares what it
requires; the server resolves whether your credential holds it, and **fails closed** if
it cannot tell.

Three consequences worth internalising:

1. **Tenant boundaries are enforced server-side.** A valid credential for one account
   cannot reach another account's resources, regardless of how a request is shaped.
2. **Discovery and invocation are separate checks.** Not seeing a tool or endpoint is
   not what stops you calling it — the authorization check does.
3. **An unresolvable entitlement is a refusal, not an allow.** That is why you see `503`
   rather than silent success when configuration is incomplete.

See [Authentication](./authentication.md#capabilities).
