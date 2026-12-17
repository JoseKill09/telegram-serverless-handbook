# Inside the isolate: what exists

Official SDK reference: `docs/tgcloud-sdk.md` in every scaffolded project, and <https://core.telegram.org/bots/serverless.md#the-sdk>.

## Available (verified)

| Thing | Notes |
|---|---|
| `sdk` → `db`, `api`, `fetch`, `InputFile`, `BotApiError`, `EndpointError`, `FormData` | The whole platform surface |
| `console.log/info/warn/error` | Shown by `tgcloud run` (`!` for warnings) |
| Modern JS: `async/await`, classes, `Map`, `Set`, optional chaining, `??`, spread… | — |
| **`Intl`** with **time zones** (`Intl.DateTimeFormat('es-ES', { timeZone: 'America/Mexico_City' })`, `formatToParts`, `hourCycle`) | Enough to implement per-user time zones without libraries |
| `String.prototype.normalize('NFD')` and Unicode property escapes in regexes (`/\p{L}/u`, `/\p{M}/gu`) | Accent-insensitive matching works |
| Regex lookbehind `(?<!…)` | Whole-word matching with Unicode letters |
| `Math.random()`, `Date.now()` | — |
| `Uint8Array`, `InputFile(bytes, name, { type })` | Upload files built in memory (`api.sendDocument`, `api.sendPhoto`) |
| `api.getFileContent(file_id)` → `Uint8Array` | Download a user's file (≤ 20 MB, Bot API limit) |

## Not available

- npm packages, `require`, Node built-ins (`fs`, `path`, `crypto`, `Buffer`, `process`).
- Filesystem.
- Background work after the handler returns; timers to "do something later"; cron.

## Globals

Probed on 2026-12-10 (CLI 0.2.0, via `tgcloud run`):

- **Present:** `TextEncoder`, `TextDecoder`, `crypto` (`getRandomValues`, `randomUUID`, `subtle.digest` — SHA-256 checked), `BigInt`, `SharedArrayBuffer`, `Atomics`, `WeakRef`, `FinalizationRegistry`, `Intl`, typed arrays, `DataView`.
- **Missing:** `setTimeout`, `setInterval`, `queueMicrotask`, `structuredClone`, `URL`, `URLSearchParams`, `AbortController`, `Blob`, `ReadableStream`, `CompressionStream`, `DecompressionStream`, `Headers`, `Request`, `Response`, `atob`, `btoa`, `performance`, `process`, `Buffer`, `require`.
- **Disabled:** `eval`, `new Function` (`eval is disabled on this platform`), dynamic `import()` (`Not supported`).
- `Date.now()` stays frozen during synchronous execution (it does advance across `await`), so you cannot time your own CPU work. `tgcloud run` fails with `Cannot convert: v8::Object key is not a string` if a returned object has numeric keys.
- Named imports only: `import { fetch } from 'sdk'` (there is no default export). Endpoint file names must be identifiers (no hyphens).

## WebAssembly

`WebAssembly` exists and `WebAssembly.validate()` works, but compiling or instantiating a module fails with `Wasm code generation disallowed by embedder`. Do not plan on running compiled code. `WebAssembly.Memory` can be created and grown to 1 GiB.

## fetch

The response has `status`, `statusText`, `headers`, `ok`, `url`, `redirected`, `bodyUsed`, `body`, `text()` and `json()`. There is **no `arrayBuffer()` or `blob()`**, and `text()` decodes as UTF-8, so binary data is corrupted (byte `0x89` becomes `U+FFFD`).

**Binary downloads work through the body iterator** (verified, CLI 0.2.0):

```js
const parts = []; let n = 0;
for await (const chunk of res.body) { parts.push(chunk); n += chunk.length; }   // Uint8Array chunks
const all = new Uint8Array(n); let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
```

`res.body` has no own properties (it looks empty) but it is async-iterable. A 10 MiB download rebuilt this way matched the original SHA-256.

- **Size:** up to 30 MiB (31,457,280 bytes); one byte more gives `fetch: response body too large`. A bigger `Content-Length` is refused immediately. For larger files send `Range: bytes=a-b` (the 206 response works) in pieces of at most 30 MiB.
- **No piping:** `new InputFile(res.body, …)` gives `InputFile: expected a Uint8Array or ArrayBuffer`; `fetch(url, { body: res.body })` gives `fetch: unsupported body type …`. Collect the chunks into one `Uint8Array` first; that array can be sent with `InputFile`/`FormData` (multipart) or as a raw body.
- **Speed:** about 30 MB in 0.9–1.0 s from a fast host.
- **Requests:** custom headers (including `User-Agent`, `Authorization`) are sent; GET/POST/PUT/PATCH/DELETE/HEAD work; `fetch.body.json()` / `fetch.body.form()` set the content type. `Accept-Encoding: deflate, gzip` is added automatically.
- **Redirects:** followed up to 20; 25 gives `fetch: too many redirects`; `redirect: 'manual'` returns the 3xx.
- **Network rules:** `http://` and `https://` only; ports **80 and 443 only** (`fetch: port is not allowed`); bad certificate gives `fetch: TLS/certificate error`; unknown host gives `fetch: request failed`; invalid URL or other scheme gives `fetch: invalid url`. (Internal/private addresses were deliberately not probed.)
- **Concurrency:** 5 requests in flight at once; extra `Promise.all` entries wait for a slot. 128 parallel and 100 sequential requests completed in one invocation.
- **Time:** the run's wall clock ends at about 30 s under `tgcloud run` (see [limits.md](limits.md)). `Date.now()` advances across `await`, so I/O waits can be measured.

## Memory

Typed arrays (`Uint8Array`, `ArrayBuffer`) and `WebAssembly.Memory` reached 1 GiB without error (the test cap). The JS heap is far smaller: about 1.4 million small objects (with strings) ended in `Terminated: Memory limit exceeded`. Strings stop at `Invalid string length` beyond ~256 Mi characters. Keep big data in typed arrays, not in objects/arrays.

## Key-value stores (from the bundled SDK guide)

✅ Limits and errors were measured on 2026-12-17 with CLI 0.3.0: see [tasks.md](tasks.md#cache-and-kv-measured). 🔎 The rest below is the SDK guide's own text. The SDK guide shipped in `.tgcloud/capabilities.json` documents `import { cache, kv } from 'sdk'`: `cache` is volatile, `kv` persistent; values ≤ 64 KB, keys ≤ 128 chars, ttl up to 30 days, `list({ limit })` ≤ 1000, errors `LIMIT_EXCEEDED` / `RATE_LIMITED`. It also documents `api.getFileStream(file_id)` (`{ file, body, bytes() }`).

## Still unverified

- CPU, memory and wall-clock limits of **deployed** handlers (an endpoint cannot be called without Mini App `initData`: HTTP 401; handlers need real updates).
- Whether `sendDocument`/`sendVideo` with a URL string makes Telegram fetch the file, and its limits (needs a real test chat).
- Whether the 30 MiB cap counts the bytes of a chunked response with no `Content-Length`.
- Database row/BLOB size, row count, latency, transactions.

## Module state

Module-level variables may survive between invocations in the same isolate, but nothing guarantees it, and invocations may run concurrently. Use them only as caches, never as the source of truth; never keep per-request data (like "the current user's time zone") in module globals — pass it explicitly.
