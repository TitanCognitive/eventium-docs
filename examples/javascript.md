# JavaScript / TypeScript examples

> Every call on this page was executed against the live production API on
> 2026-11-10 and returned the status shown. Credentials are redacted.


Uses built-in `fetch` (Node 18+). No Eventium package to install.

```bash
export EVENTIUM_API_KEY="your-key-here"
```

## A small client

```javascript
const BASE = "https://api.eventium.ai";
const KEY = process.env.EVENTIUM_API_KEY;

class EventiumError extends Error {
  constructor(status, payload) {
    super(`HTTP ${status}: ${JSON.stringify(payload)}`);
    this.status = status;
    this.payload = payload;
  }
}

async function call(method, path, body) {
  const response = await fetch(`${BASE}${path}`, {
    method,
    headers: { "X-Api-Key": KEY, "Content-Type": "application/json" },
    body: body ? JSON.stringify(body) : undefined,
  });

  let payload;
  try {
    payload = await response.json();
  } catch {
    payload = { raw: await response.text() };
  }

  if (!response.ok) throw new EventiumError(response.status, payload);
  return payload;
}

const me = await call("GET", "/api/me/capabilities");
console.log("access_mode:", me.access_mode);

const tools = await call("GET", "/api/mcp/tools");
console.log("mcp tools:", tools.tools.length);
```

## TypeScript types for what you get back

Only the fields documented as stable:

```typescript
interface Capabilities {
  access_mode: "free" | "paid" | "internal" | "guest" | "admin_test";
  access_overlays?: Array<{ kind: string; profile_key: string; version: number }>;
}

interface ApiKeyMeta {
  id: string;
  name: string;
  active: boolean;
  created_at: string;
  last_used_at: string | null;
}

interface ApiKeyListResponse { keys: ApiKeyMeta[]; }
```

## Never ship a key to the browser

```javascript
// WRONG - the key is now public to anyone who opens devtools
const res = await fetch("https://api.eventium.ai/api/skills", {
  headers: { "X-Api-Key": "TITA..." },
});
```

Call Eventium from your server and expose only what your frontend needs. An API key in
client-side code is a disclosed key, regardless of bundling or minification.
