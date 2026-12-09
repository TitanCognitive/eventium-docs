# Plans, allowances and usage

What you are allowed to do, how it is counted, and what happens when you run out.

> **Pricing status: proposed.** The allowances on this page come from the approved
> commercial model, but no Atlas API plan is purchasable yet — there is no live
> checkout, no metered overage and no customer charge. Treat the numbers as the
> shape of the product, not as a bill you can incur today.

---

## Two separate subscriptions

This trips people up, so it is worth being blunt about: **the Eventium application
plan and the Atlas API plan are different products, bought separately.**

| | Eventium application plan | Atlas API plan |
|---|---|---|
| What it buys | Nova, Orion, and the specialist surfaces | External API access to Atlas |
| Tiers | Free, Pro, Max, Enterprise, Custom | API Free, API Pro, API Max, API Enterprise, API Custom |
| Counted in | chat units and execution credits | **AAU** (Atlas API Units) |

Buying Eventium Pro does **not** give you API Pro, and buying API Max does **not**
give you execution credits, specialist-surface access or marketplace rights. You can
hold an Atlas API subscription with no paid application plan at all.

The two ladders share tier *names* and nothing else. An application "Starter"
entitlement is not an Atlas API subscription and resolves to **API Free**.

---

## Atlas API allowances

| Plan | Monthly allowance | Active keys | Basis |
|---|---:|---:|---|
| **API Free** | 10,000 AAU | 2 | Proposed |
| **API Pro** | 250,000 AAU | 10 | Proposed |
| **API Max** | 2,000,000 AAU | 25 | Proposed |
| **API Enterprise** | Contracted | 100 | Per contract |

Enterprise has no published allowance: it is agreed per customer. The service applies
a conservative ceiling to an Enterprise subject that has no contracted figure
configured, and that ceiling is **not** an entitlement you can rely on.

Read your own current position — plan, allowance, consumption and remaining balance —
from the usage endpoint. It is free to call:

```bash
curl -s https://api.eventium.ai/api/commercial/atlas-api/usage \
  -H "X-Api-Key: $EVENTIUM_API_KEY"
```

---

## How AAU are counted

AAU are **weighted units, not request counts**. A small key lookup and a recall across
five memory Banks are not the same amount of work, and the rate card prices them
accordingly. The current card is `atlas-aau-v1-draft`.

| Operation | Cost |
|---|---|
| Exact / paginated read | **1** per started 4 KiB returned, minimum 1 |
| Write or update | **2** per started 4 KiB of normalized payload, minimum 2 per record |
| Semantic recall | **5 per authorized Bank searched** |
| Bounded graph query | **5 per authorized Bank scope** |
| Supported resource mutation | **1** |
| Health, usage reads, key revocation, owner deletion | **0** |

Two consequences worth internalising:

- **Recall scales with Banks, not with results.** A query across three Banks costs 15
  AAU whether it returns thirty matches or none. Narrow the authorized Bank set if you
  want to spend less; narrowing the result count will not help.
- **Every started increment is charged.** A 4,097-byte write costs 4 AAU, not 2.

### What is never charged

- **Failed requests.** Malformed input, a denied scope, a throttled request and a
  platform-side failure all cost 0 AAU. You are billed for work performed on your
  behalf, not for attempts.
- **Retries of the same operation.** Send an `Idempotency-Key` and a retry replays the
  original charge rather than adding a second one. Without one, a retried write is a
  new logical operation and is charged as such.
- **Observing and leaving.** Reading your usage and revoking a key are free by design,
  so an exhausted allowance can never trap you.
- **Atlas work inside a first-party Eventium feature.** When Nova recalls from Atlas to
  answer you in the product, that is accounted inside the application plan. It is not
  also billed to your external API allowance.

---

## Rate limits are a separate thing

Allowance and rate limiting answer different questions, and satisfying one does not
satisfy the other:

- **Allowance (AAU)** is *how much* you may consume over a month.
- **Rate limits** are *how fast* you may consume it — requests per second, burst
  capacity and concurrent in-flight requests.

A request can be rejected for pace while you have plenty of allowance left, and
accepted on pace while exhausting your allowance. Rate limits exist for abuse
prevention and physical capacity; they are engineering defaults, **not** throughput
guarantees, and are not advertised as an SLA.

---

## When you run out

Exhausting the monthly allowance returns `429` with
`ATLAS_API_QUOTA_EXCEEDED`:

```json
{
  "error": {
    "code": "ATLAS_API_QUOTA_EXCEEDED",
    "message": "The monthly Atlas API allowance for this plan is exhausted."
  },
  "details": {
    "plan_key": "atlas_api_free",
    "allowance": 10000,
    "used": 10000,
    "rate_card": "atlas-aau-v1-draft"
  }
}
```

The allowance resets at the start of the next monthly period (`YYYY-MM`, UTC).

**Overage is off by default,** with a $0 additional-spend cap. Nothing you do at the
API will start charging you more; enabling overage is an explicit act by the billing
owner, with an explicit ceiling. There is no silent postpaid spend.

Distinguish `429` from `503 {"error":"Plan limits not configured"}`. The second is not
about your consumption at all — see [troubleshooting](./troubleshooting.md).

---

## Sandbox keys do not reflect plan behaviour

Sandbox keys bypass the plan-limit gate, which is what makes them useful for a first
call. That also makes them **unrepresentative**: they report
`access_mode: "sandbox"`, are bounded by their own daily cap rather than an AAU
allowance, and carry none of the standing of the account they are issued against.

Do not use a sandbox key to validate how your integration behaves under a real plan.
See [Getting started](./getting-started.md).

---

## What Eventium decides, and what Stripe decides

- **Eventium** is the entitlement and quota authority. Every admission decision —
  whether a request is allowed, and whether allowance remains — is made locally,
  synchronously, and fails closed if it cannot be determined.
- **Stripe** is the financial system of record. It is not consulted in the request
  path and never gates a call.
- **Atlas** remains authoritative for identity, memory and permitted operations. A
  commercial allowance never overrides an Atlas authorization decision: holding
  budget is not the same as holding access.

Metering is billing *input*. No amount of remaining allowance grants you a capability
you do not otherwise hold.
