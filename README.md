<!-- provenance block: added at export time, not part of the served corpus -->

> **This repository is a published snapshot of the Eventium developer documentation.**
>
> Taken from the API source tree at commit `80a79aa` on 2026-12-09.
> The documentation is also served live at
> <https://developer.eventium.ai/docs/developer/> — **that is the authoritative copy.**
> If this snapshot and the served pages disagree, the served pages are current and this
> repository is stale. Nothing here is generated from this repository.
>
> **Licence:** Apache-2.0 (see `LICENSE`), the same licence as every Eventium SDK.
>
> **What is deliberately absent.** The source directory also holds three `.py` validators
> and one JSON classification fixture. They are build and test machinery, not
> documentation, and the fixture in particular enumerates internal operations that are
> not part of the developer contract. Neither the website nor this repository publishes
> them, and that exclusion is enforced in the serving route rather than left to a
> reviewer to remember.

---
# Eventium Developer Documentation

Build with Eventium: call the API, connect an MCP client, and give your agents
persistent memory and context.

This documentation is written against the **real deployed implementation**. Every
endpoint, header and example here was read from the live OpenAPI specification at
`https://api.eventium.ai/api/openapi.json` or from the service source, not from a design
document.

---

## Status legend — read this first

Eventium is an active platform and not every capability is at the same stage. Every page
in this documentation labels capabilities with one of these, and we do not blur them:

| Label | Meaning |
|---|---|
| **Available** | Deployed and callable right now. |
| **Implemented, not deployed** | The code exists and is merged to a branch, but the running service does not have it yet. |
| **Experimental** | Deployed but subject to change without notice. |
| **Blocked** | Deployed, but a known configuration or operational gate prevents normal use. The gate is named so you can tell whether it affects you. |
| **Planned** | Not built. Mentioned only where its absence would otherwise confuse. |

If you hit behaviour that contradicts a label, the label is the bug — please report it.

---

## Where things live

| Surface | URL | What it is |
|---|---|---|
| API | `https://api.eventium.ai` | The developer API. OpenAPI at `/api/openapi.json`. |
| API keys | `https://api.eventium.ai/keys` | Create, list and revoke your API keys. |
| Playground | `https://api.eventium.ai/playground` | Try API operations in the browser. |
| Docs site | `https://developer.eventium.ai/docs` | The hosted rendering of this documentation. |
| MCP | `https://mcp.eventium.ai/mcp` | MCP endpoint for compatible clients. |
| Interactive reference | `https://api.eventium.ai/swagger/` | Swagger UI over the live specification. |

**Documentation ownership (2026-11-10).** REST and MCP are complementary access methods
to one governed platform, so each subject has exactly one canonical explanation and
contextual cross-links everywhere else:

| Surface | Owns |
|---|---|
| Developer portal | Onboarding, concepts, tutorials, plans, AAU accounting, integration guides, troubleshooting. The hosted portal is the published copy; this repository is the reviewable source. |
| REST | Authoritative endpoint definitions, schemas, authentication, scopes, errors and examples - generated from the running service, so they cannot drift from it. |
| MCP | Authoritative tool definitions, the discovery and invocation contract, and service readiness. Tool definitions are not duplicated into this repository. |

Which method exposes which Atlas capability is documented once, in
[REST or MCP](https://developer.eventium.ai/docs/integrations/rest-or-mcp.html).

---

## Start here

1. **[Getting started](./getting-started.md)** — account, first credential, first request.
   Five minutes.
2. **[Authentication](./authentication.md)** — API keys, sessions, and when you need
   OAuth instead.
3. **[API reference](./api-reference.md)** — the implemented endpoints, grouped by what
   you would actually use them for.
4. **[Plans, allowances and usage](./plans-and-usage.md)** — what an AAU is, what each
   plan allows, and what happens when you run out.
5. **[Playground](./playground.md)** — run a request in the browser and export it as
   cURL or Python.
6. **[MCP integration](./mcp/README.md)** — connect Claude Code, Claude Desktop, Codex,
   Cursor or any standards-compatible client.
7. **[Platform concepts](./concepts.md)** — Nova, Orion, Forge, Apex, Pilot, Aurora,
   Exchange, and Atlas.
8. **[Troubleshooting](./troubleshooting.md)** — what the common failures actually mean.

### Tutorials

- **[1. Your first API call](./tutorials/01-first-api-call.md)** — create a key, call the
  API, read the response.
- **[2. Connect an MCP client](./tutorials/02-connect-mcp-client.md)** — configure a
  client, discover tools, invoke one.
- **[3. Explore the API in the Playground](./tutorials/03-playground-walkthrough.md)** —
  from operation picker to exported code.

### Examples

Runnable snippets live in **[examples/](./examples/)** — [cURL](./examples/curl.md),
[Python](./examples/python.md), [JavaScript / TypeScript](./examples/javascript.md), and
[MCP client configurations](./examples/mcp-configs.md).

> **On SDKs:** Eventium does **not** currently publish a packaged SDK for any language.
> What we provide are tested example scripts using standard HTTP clients. Anywhere you
> see "SDK" used loosely elsewhere, treat it as meaning these examples.

---

## Known gates affecting developers today

Being direct about this, because discovering it from a 503 is a waste of your time.

| Gate | Effect on you | Status |
|---|---|---|
| **Plan limits not configured** | A non-sandbox API key can authenticate but requests return `503 {"error":"Plan limits not configured"}`, because the per-plan rate allowance table is empty and the API fails closed rather than allowing unmetered use. | **Blocked** — awaiting limit values. Last verified 2026-11-07. |
| **MCP external API-key lane** | Using an Eventium API key to authenticate a *external* MCP client is not currently authorized; the developer role table is empty. The browser Playground reaches MCP by a different, working path. | **Blocked** — awaiting a role-grant decision. |
| **Atlas recall availability** | Calls that depend on live Atlas memory recall may return `503` or time out. The transport is healthy; the backing engine is under active triage. | **Blocked** — see [troubleshooting](./troubleshooting.md#503--atlas-unavailable). |

Sandbox keys are **not** affected by the plan-limit gate, which makes them the only way
to exercise the API end to end today. They are a **testing utility, not a preview of a
normal account**: they are issued against a single shared owner that currently resolves
to an internal identity, so they report `access_mode: internal` and carry an internal
billing bypass. Do not use one to validate your integration's authorization, and do not
put sensitive data behind one. See [Getting started](./getting-started.md) for the full
caveat.

---

## Conventions

- Base URL is `https://api.eventium.ai` unless stated otherwise.
- All request and response bodies are JSON; send `Content-Type: application/json`.
- Authentication header for API keys is **`X-Api-Key`**.
- Errors are JSON objects with at least an `error` field. See
  [troubleshooting](./troubleshooting.md).
- Examples use placeholder credentials like `evk_your_key_here`. Never commit a real key.

## Reporting a problem

If something here is wrong, out of date, or an example does not run, that is a
documentation defect and worth reporting. Include the page, the exact request you made,
and the full response status and body — with any credential redacted.
