# Examples

Runnable examples against the live API.

| File | What it covers |
|---|---|
| [curl.md](./curl.md) | Shell — the quickest way to confirm something works. |
| [python.md](./python.md) | Python with `requests`. |
| [javascript.md](./javascript.md) | Node / TypeScript with `fetch`. |
| [mcp-configs.md](./mcp-configs.md) | MCP client configuration blocks. |

## On SDKs

Eventium does **not** publish a packaged SDK for any language. These are example scripts
using standard HTTP clients — nothing to install beyond your usual HTTP library. Treat
any reference to an "Eventium SDK" elsewhere as meaning these examples.

## Credentials in examples

Every example reads the key from the environment:

```bash
export EVENTIUM_API_KEY="your-key-here"
```

Never hard-code a key, and never commit one. See
[credential handling](../authentication.md#handling-credentials-safely).
