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
- Timers (`setTimeout`, `setInterval`) and any work that outlives the run. Since CLI 0.3.0 "do something later" is done with **background tasks** (`tasks.enqueue`) and **cron schedules**, see [tasks.md](tasks.md); each task still has its own ≈ 30 s wall / ≈ 1 s CPU limits (CPU was ≈ 3 s until 2026-12-17).

## Globals

Probed on 2026-12-10 (CLI 0.2.0) and **re-probed on 2026-12-17 with CLI 0.3.0 with the identical result** (via `tgcloud run`):

- **Present:** `TextEncoder`, `TextDecoder`, `crypto` (inside functions only; `getRandomValues`, `randomUUID`, partial `subtle`, see below), `BigInt`, `SharedArrayBuffer`, `Atomics`, `WeakRef`, `FinalizationRegistry`, `Intl`, typed arrays, `DataView`.
- **Missing:** `setTimeout`, `setInterval`, `queueMicrotask`, `structuredClone`, `URL`, `URLSearchParams`, `AbortController`, `Blob`, `ReadableStream`, `CompressionStream`, `DecompressionStream`, `Headers`, `Request`, `Response`, `atob`, `btoa`, `performance`, `process`, `Buffer`, `require`.
- **Disabled:** `eval`, `new Function` (`eval is disabled on this platform`), dynamic `import()` (`Not supported`).
- `Date.now()` stays frozen during synchronous execution (it does advance across `await`), so you cannot time your own CPU work. `tgcloud run` fails with `Cannot convert: v8::Object key is not a string` if a returned object has numeric keys.
- Named imports only: `import { fetch } from 'sdk'` (there is no default export). Endpoint file names must be identifiers (no hyphens).

## Globals and modern JS (measured 2026-12-22)

The engine is a recent V8. Besides the list above, these exist and are useful because the classic web globals are missing ✅:

- **Base64 / hex without `atob`/`btoa`:** `Uint8Array.fromBase64(s)`, `bytes.toBase64()` (also `{ alphabet: 'base64url', omitPadding: true }`), `bytes.setFromBase64()`, `bytes.toHex()`, `Uint8Array.fromHex()`.
- `Promise.withResolvers`, `Promise.try`, `Array.fromAsync`, `Object.groupBy`, `Map.groupBy`, the new `Set` methods (`union`, `intersection`…), `RegExp.escape`, `Error.isError`, `Math.sumPrecise`, `JSON.rawJSON`, iterator helpers (`Iterator.from`…), `Float16Array`, resizable `ArrayBuffer`, `DisposableStack`/`AsyncDisposableStack`, the regex `v` flag and duplicate named groups, `escape`/`unescape`, `encodeURIComponent`.
- Still missing: `structuredClone`, `Temporal`, `URL`, `URLSearchParams`, `Blob`, `AbortController`, `queueMicrotask`, `performance`, `navigator`, `process`, `TextEncoder.prototype.encodeInto`, and `fetch` as a global (import it from `sdk`). `Response` has no `arrayBuffer()`, `blob()`, `bytes()` or `clone()`.
- **`Intl`:** full ICU. Default time zone UTC (`getTimezoneOffset()` = 0), default locale `en-US`, 418 IANA zones; formatting in es, ar, ja, hi, zh, ru correct; `Segmenter` (Japanese words), `RelativeTimeFormat`, `PluralRules`, `ListFormat`, `DisplayNames`, `DurationFormat`, `Collator('es')` (ñ after n) work.
- **`TextDecoder`:** utf-8, utf-16le/be, iso-8859-1/2/7/15, windows-1251/1252/1256, koi8-r, shift_jis, euc-jp, gbk, gb18030, big5, euc-kr, macintosh, ibm866 decode correctly; `utf-7` and `x-user-defined` → `RangeError: Cannot open ICU converter: unsupported encoding`. Unlike browsers, `latin1`/`iso-8859-1` are real ISO-8859-1 (not windows-1252) and `.encoding` echoes the label. `{ stream: true }` and `fatal: true` work.
- **JSON:** no practical depth limit (1,000,000 nested levels parse and stringify); 50 MB parse ≈ 77 ms; the memory limit stops it before the CPU limit.
- **Regex:** catastrophic backtracking (`/^(a+)+$/` on 28+ characters) is stopped cleanly by the CPU limit (`CPU timer exceeded 1002ms`), so a malicious pattern costs at most one run.
- **Randomness:** `Math.random` and `crypto.getRandomValues` both passed a chi-square test (10⁶ samples, 100 buckets); `getRandomValues` takes ≤ 65,536 bytes per call and only integer typed arrays. Use `crypto` for draws.

## `crypto.subtle` (measured 2026-12-22)

`crypto.subtle` is a partial, custom implementation with only `digest`, `generateKey`, `importKey`, `exportKey`, `encrypt`, `decrypt`, `sign`, `verify` (no `deriveBits`, `deriveKey`, `wrapKey`, `unwrapKey`) ✅. Errors come as `Error: Error: …`.

| Algorithm | Result |
|---|---|
| `digest` SHA-1, SHA-256, SHA-512 | ✅ (SHA-256 of 1 MB ≈ 0.55 ms) |
| `digest` SHA-384, MD5, SHA3 | ❌ `Unknown hash` |
| HMAC with SHA-1 / SHA-256 / SHA-512 (`importKey`, `generateKey`, `sign`, `verify`) | ✅ (HMAC-SHA256 of 1 KB ≈ 2.4 µs) |
| HMAC SHA-384 | ❌ `Unknown hash` |
| AES-GCM 128/192/256 (with `additionalData`, `tagLength: 96`) | ✅ |
| AES-CBC, AES-CTR | ❌ `only AES-GCM is implemented`; AES-KW ❌ `invalid key usage` |
| Ed25519 (`generateKey`, `sign`, `verify`, `raw`/`pkcs8` import and export) | ✅ (sign ≈ 52 µs, verify ≈ 78 µs); at most 512 key generations per run (`Too many keys in this generation`; 1,024 for HMAC/`importKey`) |
| ECDSA P-256/P-384, RSA-PSS, RSASSA-PKCS1-v1_5, RSA-OAEP | ❌ `unsupported algorithm` |
| ECDH, X25519, PBKDF2, HKDF | ❌ `invalid key usage` (no derivation at all) |
| `exportKey('jwk')` | ❌ `only 'raw' and 'pkcs8' export is supported` |

PBKDF2 written by hand on top of HMAC matches the RFC test vectors (100,000 iterations ≈ 192 ms of CPU). Verifying Telegram's `initData` signature yourself (HMAC-SHA256) is possible; verifying RSA/ECDSA JWTs (e.g. third-party OAuth) is not.

## WebAssembly

`WebAssembly` exists and `WebAssembly.validate()` works, but compiling or instantiating a module fails with `Wasm code generation disallowed by embedder` (`new WebAssembly.Module` and `WebAssembly.instantiate`, **unchanged in CLI 0.3.0**, re-checked 2026-12-17). Do not plan on running compiled code. `WebAssembly.Memory` can be created and grown to 1 GiB (the declared maximum; a further `grow` gives `Maximum memory size exceeded`).

## fetch

The response has `status`, `statusText`, `headers`, `ok`, `url`, `redirected`, `bodyUsed`, `body`, `text()` and `json()`. There is **no `arrayBuffer()` or `blob()`**, and `text()` decodes as UTF-8, so binary data is corrupted (byte `0x89` becomes `U+FFFD`).

**Binary downloads work through the body iterator** (verified, CLI 0.2.0):

```js
const parts = []; let n = 0;
for await (const chunk of res.body) { parts.push(chunk); n += chunk.length; }   // Uint8Array chunks
const all = new Uint8Array(n); let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
```

`res.body` has no own properties (it looks empty) but it is async-iterable. A 10 MiB download rebuilt this way matched the original SHA-256.

- **Size:** 2026-12-22: up to **50 MiB (52,428,800 bytes)**; one byte more gives `fetch: response body too large` (before 2026-12-22 the cap was 30 MiB). Request bodies are capped at 50 MiB too (`Upload: offset/size out of bounds`). gzip responses are decoded automatically (`content-encoding` stays in the headers). Remember the 128 MiB memory limit: a 50 MiB download collected into one `Uint8Array` needs ≈ 100 MiB. A bigger `Content-Length` is refused immediately. For larger files send `Range: bytes=a-b` (the 206 response works) in pieces of at most 30 MiB.
- **No piping:** `new InputFile(res.body, …)` gives `InputFile: expected a Uint8Array or ArrayBuffer`; `fetch(url, { body: res.body })` gives `fetch: unsupported body type …`. Collect the chunks into one `Uint8Array` first; that array can be sent with `InputFile`/`FormData` (multipart) or as a raw body.
- **Speed:** about 30 MB in 0.9–1.0 s from a fast host.
- **Requests:** custom headers (including `User-Agent`, `Authorization`) are sent; GET/POST/PUT/PATCH/DELETE/HEAD work; `fetch.body.json()` / `fetch.body.form()` set the content type. `Accept-Encoding: deflate, gzip` is added automatically.
- **Redirects:** followed up to 20; 25 gives `fetch: too many redirects`; `redirect: 'manual'` returns the 3xx.
- **Network rules** (re-checked with CLI 0.3.0, same): `http://` and `https://` only; ports **80 and 443 only** (`fetch: port is not allowed`: 8080, 8000, 81, 25, 444, 8443, 8444 refused); bad certificate gives `fetch: TLS/certificate error` (once, for `expired.badssl.com` inside a larger batch, `fetch: request failed`; three more attempts gave the TLS error); unknown host gives `fetch: request failed`; invalid URL or other scheme gives `fetch: invalid url`. (Internal/private addresses were deliberately not probed.)
- **Concurrency:** 5 requests in flight at once; extra `Promise.all` entries wait for a slot. 128 parallel and 100 sequential requests completed in one invocation.
- **Time:** the run's wall clock ends at about 30 s under `tgcloud run` (see [limits.md](limits.md)). `Date.now()` advances across `await`, so I/O waits can be measured.

## Memory

**2026-12-22: the memory limit is below 128 MiB** (typed arrays and JS heap together, in `run` and in tasks): 127 MiB passes, 128–130 MiB end with `Terminated: Memory limit exceeded` (it cannot be caught), ≈ 5.5–6 million small objects, a 100 MB `JSON.parse` and a 3072×3072 RGB image built in memory also die. The text below is the 2026-12-17 measurement, kept for history.

On 2026-12-17 typed arrays (`Uint8Array`, `ArrayBuffer`) reached **7 GiB in one array and 6 GiB in 64 MiB pieces** (every 4 KiB page touched) without error on 2026-12-17 (CLI 0.3.0; the 1 GiB of 0.2.0 was only the test cap); 8 GiB fails with `Script execution failed`. `WebAssembly.Memory` stops at its 1 GiB maximum. The JS heap is far smaller: about 1.4 million small objects (with strings) ended in `Terminated: Memory limit exceeded`. Strings stop at `Invalid string length` beyond ~256 Mi characters. Keep big data in typed arrays, not in objects/arrays.

## Key-value stores (from the bundled SDK guide)

✅ Limits and errors were measured on 2026-12-17 with CLI 0.3.0: see [tasks.md](tasks.md#cache-and-kv-measured). 🔎 The rest below is the SDK guide's own text. The SDK guide shipped in `.tgcloud/capabilities.json` documents `import { cache, kv } from 'sdk'`: `cache` is volatile, `kv` persistent; values ≤ 64 KB, keys ≤ 128 chars, ttl up to 30 days, `list({ limit })` ≤ 1000, errors `LIMIT_EXCEEDED` / `RATE_LIMITED`. It also documents `api.getFileStream(file_id)` (`{ file, body, bytes() }`).

## Re-check with CLI 0.3.0 (2026-12-17)

> Superseded on 2026-12-22 for CPU (≈ 1 s), `run` wall (≈ 3 s), memory (< 128 MiB) and the `fetch` cap (50 MiB): see [limits.md](limits.md#re-measured-on-2026-12-22-same-cli-030).

Unchanged: the global list (no `setTimeout`, `URL`, `structuredClone`, `atob`/`btoa`, `Blob`, streams…; `TextEncoder`/`TextDecoder`, `crypto.subtle`, `WebAssembly`, `SharedArrayBuffer`, `Atomics` present; `eval`/`new Function` disabled; dynamic `import()` → `Not supported`), WebAssembly blocked, CPU ≈ 3 s (`Terminated: CPU timer exceeded 3004ms`; 5·10⁸ plain iterations = 1.9 s passes, 10⁹ dies), wall ≈ 30 s (25.8 s of `fetch` waits passes, ≈ 30 s → `HTTP 500`), `fetch` cap exactly 31,457,280 bytes (a `Range` slice of 31,457,280 bytes passes, one more byte, 50 MiB slices and un-ranged 100 MB downloads fail with `fetch: response body too large`), 10 MiB SHA-256 round trip, ports, 20 redirects, concurrency 5 (a 6th request waits: 5 × 2 s = 2.2 s, 6 × = 4.3 s, 10 × = 4.5 s). **Changed:** only the memory ceiling (typed arrays reach 7 GiB; see above).

## Still unverified

- CPU, memory and wall-clock limits of **deployed** handlers (an endpoint cannot be called without Mini App `initData`: HTTP 401; handlers need real updates).
- ~~Whether `sendDocument` with a URL makes Telegram fetch the file~~: verified 2026-12-22 in a real channel (≤ 20 MiB, host-dependent), see [bot-api.md](bot-api.md#real-test-chats-2026-12-22).
- Whether the 50 MiB cap counts the bytes of a chunked response with no `Content-Length` (only 512 KiB chunked bodies were available), and whether it counts compressed or decoded bytes.
- Database limits are now measured: [database.md](database.md#measured-limits-cli-030).

## Module state

✅ 2026-12-22: module-level variables **never** survived: 10 chained tasks, 5 concurrent tasks and 5 consecutive `run`s each saw a fresh module (a random id generated at load time was different every time, a counter was always 1). Treat every update, task and run as a cold start.

At module top level `crypto` is `undefined` (`ReferenceError: crypto is not defined` fails the deploy and `run`); use it inside the exported function. `Date.now()` at top level returns the same frozen value as inside.

Earlier wording: module-level variables may survive between invocations in the same isolate, but nothing guarantees it, and invocations may run concurrently. Use them only as caches, never as the source of truth; never keep per-request data (like "the current user's time zone") in module globals — pass it explicitly.
