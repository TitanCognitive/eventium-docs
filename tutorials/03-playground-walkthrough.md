# Tutorial 3 — Explore the API in the Playground

**What you will do:** run a real request in the browser, read the real response, and
export working code.

---

## 1. Open it

**`https://api.eventium.ai/playground`**

Requests here hit the live API. Responses are real, including the failures.

## 2. Start with a read-only operation

Choose **`GET /api/me/capabilities`**. It is read-only, needs only a credential, and its
response explains every authorization result you will see afterwards.

Note the distinction the Playground draws between read-only (`GET`) and state-changing
(`POST`, `PATCH`, `DELETE`) operations. State-changing operations do real work on your
account — creating a key really creates one.

## 3. Authenticate

Supply a credential. If you are signed in, the browser session is used; otherwise
provide an API key. See [authentication](../authentication.md) for which is appropriate.

## 4. Run it

Submit, then read **three** things, in this order:

1. **The status code** — `200`, `401`, `403`, `503` each mean something specific.
2. **The response body** — on an error it names the problem.
3. **`access_mode`** in the body — it tells you what kind of principal you are.

## 5. Try an operation that fails

Deliberately. Run a metered operation with a non-sandbox key and you should see:

```json
{ "error": "Plan limits not configured" }
```

with `503`. The Playground shows the platform's genuine answer rather than fabricating a
success. Learning to read that as "server-side configuration gap" rather than "my key is
broken" will save you real time — see
[troubleshooting](../troubleshooting.md#503--errorplan-limits-not-configured).

## 6. Export the request

Copy the generated **cURL** or **Python**. It uses the same endpoint, headers and body
you just ran, with the credential as a placeholder — substitute an environment variable
rather than pasting a key into source.

## 7. Run it outside the browser

Paste into your terminal with `EVENTIUM_API_KEY` exported. You should get the identical
status and body. If the Playground succeeds and your terminal does not, the difference
is your environment — wrong key, stripped header, or egress filtering. See
[troubleshooting](../troubleshooting.md#requests-succeed-locally-but-fail-from-your-server).

## Next

The [API reference](../api-reference.md) for the full supported surface, or
[examples](../examples/) for the same calls as standalone scripts.
