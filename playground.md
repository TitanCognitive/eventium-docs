# API Playground

**`https://api.eventium.ai/playground`**

The Playground runs real requests against the live API. It is not a mock — what you see
is the actual HTTP status and response body, from the same endpoints your code will
call.

---

## What you can do

1. **Pick an operation** from the supported developer surface.
2. **Read what it does** and the permissions it needs.
3. **Inspect parameters** and the request schema.
4. **Authenticate** with an appropriate credential.
5. **Edit parameters** and submit.
6. **See the real status code** and the structured JSON response.
7. **Copy the equivalent cURL or Python**, ready to paste into your project.

---

## Read-only vs state-changing

Operations are distinguished by whether they change anything:

- **Read-only** (`GET`) — safe to run repeatedly. Start here.
- **State-changing** (`POST`, `PATCH`, `DELETE`) — these do real work against your
  account. Creating a key really creates one; revoking really revokes.

The Playground will not run a destructive operation on its own, and it does not surface
internal administrative endpoints. The catalogue is the supported developer surface, not
the full implementation inventory — see
[what is and is not a developer API](./api-reference.md#what-is-and-is-not-a-developer-api).

Defaults are chosen to be safe and to use example resources rather than anything real
you own.

---

## A good first run

`GET /api/me/capabilities` is the best starting operation: read-only, needs nothing but
a credential, and its response explains every later authorization result you will see.

Then try `GET /api/me/scopes` and `GET /api/skills`, both read-only and both returning
real data.

---

## Honest availability

Where an operation is unavailable because of a documented backend gate, the Playground
shows its **real availability state** rather than fabricating a successful response. If
you see a `503`, that is the platform's genuine answer — see
[troubleshooting](./troubleshooting.md).

In particular, a non-sandbox credential on a metered endpoint returns
`503 {"error":"Plan limits not configured"}`. That is accurate, not a Playground defect.

---

## Exporting your request

Once a request works, copy it out as cURL or Python. The exported snippet uses the same
endpoint, headers and body you just ran, with the credential represented as a
placeholder — substitute an environment variable rather than pasting a key into source.

See [examples](./examples/) for the same calls as standalone scripts.
