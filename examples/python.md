# Python examples

> Every call on this page was executed against the live production API on
> 2026-11-10 and returned the status shown. Credentials are redacted.


Standard library plus `requests`. No Eventium package to install.

```bash
pip install requests
export EVENTIUM_API_KEY="your-key-here"
```

## A small client

```python
import os
import requests

BASE = "https://api.eventium.ai"
KEY = os.environ["EVENTIUM_API_KEY"]


class EventiumError(RuntimeError):
    def __init__(self, status, payload):
        self.status = status
        self.payload = payload
        super().__init__(f"HTTP {status}: {payload}")


def call(method, path, **kwargs):
    response = requests.request(
        method,
        f"{BASE}{path}",
        headers={"X-Api-Key": KEY, "Content-Type": "application/json"},
        timeout=30,
        **kwargs,
    )
    try:
        payload = response.json()
    except ValueError:
        payload = {"raw": response.text[:500]}
    if not response.ok:
        raise EventiumError(response.status_code, payload)
    return payload


if __name__ == "__main__":
    me = call("GET", "/api/me/capabilities")
    print("access_mode:", me.get("access_mode"))

    scopes = call("GET", "/api/me/scopes")
    print("scopes:", len(scopes.get("items", [])))

    tools = call("GET", "/api/mcp/tools")
    print("mcp tools:", len(tools.get("tools", [])))
```

## Handling the failures you will actually hit

Distinguish them — they need different responses:

```python
try:
    data = call("GET", "/api/skills")
except EventiumError as exc:
    if exc.status == 401:
        raise SystemExit("Credential rejected - revoked, truncated, or wrong header.")
    if exc.status == 403:
        raise SystemExit("Authenticated but not entitled. Check /api/me/capabilities.")
    if exc.status == 503:
        error = str(exc.payload.get("error", ""))
        if "Plan limits" in error:
            raise SystemExit("Server-side plan limits are unconfigured - not your key.")
        raise SystemExit("A dependency is unavailable. Back off and retry.")
    raise
```

Retrying a `401` or `403` never helps. Retrying a `503` with backoff sometimes does.

## Key lifecycle

```python
created = call("POST", "/api/api-keys", json={"name": "example-key"})
secret = created["key"]          # shown once - store it now

keys = call("GET", "/api/api-keys")["keys"]   # metadata only, never secrets
key_id = next(k["id"] for k in keys if k["name"] == "example-key")

call("POST", f"/api/api-keys/{key_id}/revoke")   # -> {"status": "ok"}
```
