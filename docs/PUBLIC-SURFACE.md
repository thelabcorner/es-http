# eshttp — HTTP Client for ExtendScript

eshttp provides a consistent HTTP client for Adobe ExtendScript hosts such as Illustrator, InDesign, and Photoshop. It supports standard methods (GET, POST, PUT, DELETE, and custom verbs), query parameters, headers, JSON or raw bodies, redirects, timeouts, and TLS where available.

## Transports

The library automatically selects from three transports (CLI first):

- **CLI (default)**: Runs in a separate `eshttp-cli.exe` process using a named pipe. This escapes per-app firewall rules that block the host executable. A persistent worker keeps connections warm. Uses the same engine as the native DLL.
- **Native (opt-in)**: Loads `eshttp.dll` via `ExternalObject` for in-process WinHTTP with full TLS, gzip, proxy, and reliable timeouts. Stage the native accel bundle or call `forceTransport("native")` to use it.
- **Socket**: Pure ES3 `Socket` fallback for cleartext HTTP only. No TLS support.

Call `eshttp.forceTransport("native"|"cli"|"socket"|"auto")` to override selection. `eshttp.resetTransport()` clears caches and re-probes. Check `eshttp.transportInfo()` or the `transport` property for the active lane.

## Public API

```js
// Full request (always returns a Result object)
var result = eshttp.request({
  method: "GET",                    // default GET, case-insensitive token
  url: "https://api.example.com/items", // required, absolute http/https
  query: { page: 2, tags: ["a","b"] }, // merged into URL (arrays repeat keys)
  headers: { "Accept": "application/json" },
  body: { name: "test" },           // object → JSON with Content-Type; string sent raw
  timeout: 30000,                   // ms (0 = no timeout)
  redirect: "follow",               // "follow" (default) or "manual"
  maxRedirects: 5,
  json: true                        // parse 2xx JSON into result.data
});

// Convenience wrappers (pass through to request)
eshttp.get(url, opts);
eshttp.post(url, body, opts);       // body object auto-JSON
eshttp.put(url, body, opts);
eshttp.del(url, opts);              // DELETE (ES3 reserved-word safe)

// JSON helper (no global JSON in ES3)
eshttp.json.parse(str);             // returns null on invalid input, never throws
eshttp.json.stringify(value);       // cycles → null for offending branch, depth-capped
eshttp.json(str);                   // alias for parse

// Configuration and diagnostics
eshttp.configure({ timeout: 15000, userAgent: "my-app/1.0" }); // returns previous defaults
var info = eshttp.transportInfo(); // {host, platform, transport, ...}
```

**Result shape** (always returned, never throws for normal failures):
- `ok` (boolean: 2xx), `status`, `statusText`
- `headers` (lowercased keys, repeated values joined with ", " or "; " for cookies)
- `body` (string: decoded text or binary-safe), `bodyText`
- `data` (present only if `json:true` and 2xx; parsed object or null on parse failure)
- `error` (present only on no-response cases: {code, category, message, retryable, detail?})
- `meta` (path, final url, redirects, timeMs, bytes, httpVersion, tlsVersion, etc.)

## Errors

Normal failures return a Result with `error` instead of throwing. The 14 stable codes are:

- **Usage**: `invalid-args`, `bad-url`, `invalid-header`, `unsupported`
- **Transport**: `dns`, `connect`, `network` (retryable)
- **TLS**: `tls`
- **Timeout**: `timeout` (retryable)
- **Protocol**: `too-many-redirects`, `body-too-large`, `invalid-json`
- **Other**: `aborted`, `internal`

Each error includes `category` and `retryable`. Use `result.error.code` and `result.error.retryable`.

## Limits and Behavior

- Response body capped at 50 MiB default (`maxBodyBytes`; 0 = unlimited on native)
- JSON depth limited to 512 levels (cycles and deep objects degrade safely)
- Redirects default to 5 (native enforces ≤10000)
- CLI jobs limited to 1 MiB; IPC payloads spill to temporary files above ~4 KiB
- Timeouts: CLI/native enforce per-phase; Socket is best-effort only
- Headers: CR/LF or ":" in names/values rejected (no sanitization)
- User-Agent: explicit header wins; empty string suppresses it; dynamic host-aware default otherwise
- Authorization dropped on cross-host or http-downgrade redirects
- CLI v1 does not support request bodies (non-empty body or `bodyIsBase64` returns "unsupported")

## Install and Commands

Copy the appropriate bundle from a release or build it:

```bash
npm install
npm run build                  # produces dist/eshttp.jsx + accel bundles
npm test                       # runs harness (auto-builds)
npm run typecheck
npm run verify                 # full gate (typecheck, tests, parity, live probes)
```

For native/CLI binaries (Windows only):

See `native/BUILD.md` for MSVC `cl` commands (`/MT /O2` static builds for DLL, CLI, and selftest).

**Unreleased changes**: build-script, package-version (1.2.1), and manifest-test changes are not part of the released contract. The API, transports, limits, and commands above are the released surface.
