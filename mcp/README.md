# MCP integration

Eventium exposes a Model Context Protocol endpoint so MCP-compatible clients — Claude
Code, Claude Desktop, OpenAI Codex, Cursor and others — can discover and invoke Eventium
tools directly.

| | |
|---|---|
| **Endpoint** | `https://mcp.eventium.ai/mcp` |
| **Transport** | Streamable HTTP |
| **Protocol version** | `2025-06-18` |
| **Authentication** | OAuth 2.1 (RFC 9728 discovery, PKCE `S256`) — or `Authorization: Bearer <token>` on the API-key lane, which is not authorized today |
| **Health** | `https://mcp.eventium.ai/health` → `200` |

---

## Status — read before you spend time on setup

Being straight with you, because this is the part most likely to waste an afternoon:

| Capability | Status |
|---|---|
| MCP endpoint reachable | **Available** — `/health` 200 (3/3); `/mcp` returns `401` without a credential, which is correct. |
| **OAuth discovery chain** | **Verified 2026-12-09** — the `401` carries `WWW-Authenticate: Bearer realm="Eventium MCP", resource_metadata=…`; that URL resolves 200 and names `https://api.eventium.ai`; that host serves `authorize` and `token` with PKCE `S256`. |
| **OAuth flow end to end** | **NOT VERIFIED** — no third party has independently completed consent, exchanged a code and listed tools. Discovery working is a smaller claim and we are only making the smaller one. |
| **Connecting with an Eventium API key** | **Blocked** — the developer-role grant table that authorizes the external API-key lane is empty, so registered keys are not accepted for MCP. Unchanged. |
| **Authorizing `rule_add`, `rules_list`, `memory_persist`** | **Blocked** — these need `rule.read`/`rule.write`, which the API cannot currently grant. See below. |
| Browser Playground reaching MCP | **Available** — the Playground uses a different, working internal lane that does not depend on the role table. |

### Before anything works: enable external access ONCE

**This is the step that is missing if your key is refused, and until 2026-12-09 nothing
told you it existed.** An owner installed the published CLI, signed in, created a key, and
got `401` from MCP and `403 Atlas access required` from the account endpoint — two
failures, one missing step.

```
POST /api/developer/sandbox/external-access
```

Sign in to the [Developer Portal](https://developer.eventium.ai/docs/keys/) and enable
external access. **One action grants both** the MCP developer authority and the Atlas
entitlement — they are written together, which is why their absence looks like two
unrelated problems.

| what you see | what it means |
|---|---|
| `401` from `mcp.eventium.ai/mcp` with a valid credential | no MCP developer authority on the account |
| `403` with `"reason": "atlas_entitlement_absent"` | no Atlas entitlement on the account |
| both at once | the single grant above has never been made |

**It is per-ACCOUNT, not per-key.** Creating another API key will not help, and neither
will reinstalling the CLI.

**An API key cannot do it, deliberately.** The action requires a signed-in browser
session, because a credential must not be able to provision its own entitlement. The CLI
will tell you to do this; it will not do it for you, and you should be suspicious of any
tool that offers to.

The `403` body carries the remedy in machine-readable form under `remedy`, with
`action`, `method`, `path` and `portal_url`, so tooling can route you here rather than
printing a dead end.

### The three tools you cannot authorize yet, and why

The endpoint advertises `rule.read` and `rule.write` in its protected-resource metadata, and
the MCP service genuinely enforces them. The **API** that issues tokens does not recognise
them, so a client that asks for exactly what the endpoint advertises has those two scopes
**silently dropped — no error, no `invalid_scope`**. The capability guard is all-of, so:

| Tool | Requires | Authorizable today |
|---|---|---|
| `memory_recall`, `memory_recent` | `memory.read` | yes |
| `memory_store`, `memory_consolidate` | `memory.write` | yes |
| `memory_persist` | `memory.write` **and** `rule.write` | **no** |
| `rule_add` | `rule.write` | **no** |
| `rules_list` | `rule.read` | **no** |

`memory_persist` is the one most likely to surprise you: it is a memory tool, and it is
blocked by a *rule* scope.

Fix agreed and scheduled: add the two scopes to the API's vocabulary and align the published
`scopes_supported`. Not shipped as of this page's date, which is why the table says no.

**What this means practically:** configure OAuth, not a Bearer header. An MCP client that
implements OAuth needs no credential from you — it discovers the authorization server from
the endpoint and runs a browser sign-in once. Four of the seven memory tools will be
available to it.

**What we are not telling you:** that it works end to end. The discovery chain is verified
and the flow is not. If you complete a sign-in and list tools, you will have done something
nobody here has independently confirmed, and we would rather say so than let a verified
first step stand in for a verified journey. See [troubleshooting](../troubleshooting.md#mcp-401-on-every-call).

---

## Client setup

Per-client guides, each with prerequisites, configuration, authentication, discovery,
first invocation and troubleshooting:

- **[Claude Code](./claude-code.md)**
- **[Claude Desktop](./claude-desktop.md)**
- **[OpenAI Codex](./codex.md)**
- **[Cursor](./cursor.md)**
- **[Any standards-compatible client](./generic.md)**

Ready-to-paste configuration blocks for all of them are collected in
[examples/mcp-configs.md](../examples/mcp-configs.md).

---

## How authorization works

Two distinct things happen on every MCP call, and both are enforced server-side:

1. **Authentication** — who is calling. A Bearer token is resolved to an Eventium
   identity. No token, or an unknown one, is `401`.
2. **Authorization** — what that identity may do. The server resolves the caller's
   capabilities and filters accordingly.

**Tool discovery and tool invocation are authorized independently.** A tool absent from
your `tools/list` is not merely hidden — invoking it by name is still refused. Discovery
filtering is a usability feature; the invocation check is the control. Do not design
around a tool you can name but are not entitled to call.

The server's complete internal tool inventory is deliberately **not** the same as the
catalogue any individual developer sees. You receive the tools your credential is
authorized for.

### What is not exposed over MCP

Native engine administration — memory-bank destruction, domain administration,
agent lifecycle management — is **not** part of the developer MCP catalogue. Those
operations are gated on an internal administrative capability. Atlas capability reaches
developers through supported, scoped tools, not raw engine administration. See the
[API reference](../api-reference.md#why-the-internal-infrastructure-tier-is-not-a-developer-api).

---

## Verifying connectivity yourself

The endpoint should reject an unauthenticated request. That is the correct response and
a useful first check:

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  -X POST https://mcp.eventium.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize",
       "params":{"protocolVersion":"2025-06-18","capabilities":{},
                 "clientInfo":{"name":"probe","version":"0"}}}'
```

Expected: `401`. If you get a connection error instead, the problem is network or DNS,
not authorization.

With a Bearer token, add `-H "Authorization: Bearer $TOKEN"`. A successful `initialize`
returns the server identity and protocol version; `tools/list` then returns the
catalogue your credential is authorized for.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401` on every call | No token, malformed header, or — most likely today — the external API-key lane is not authorized. See the status table above. |
| Client connects, `tools/list` is empty | Your credential is authorized for no tools, **or** the curated catalogue is not deployed on the running service. |
| Tool named but invocation refused | Working as intended: invocation is authorized separately from discovery. |
| Timeouts on memory-related tools | Atlas recall availability — see [troubleshooting](../troubleshooting.md#503--atlas-unavailable). |

More in the main [troubleshooting guide](../troubleshooting.md).
