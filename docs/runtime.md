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
- `Date.now()` stays frozen during synchronous execution, so you cannot time your own code.
- Named imports only: `import { fetch } from 'sdk'` (there is no default export). Endpoint file names must be identifiers (no hyphens).

## WebAssembly

`WebAssembly` exists and `WebAssembly.validate()` works, but compiling or instantiating a module fails with `Wasm code generation disallowed by embedder`. Do not plan on running compiled code. `WebAssembly.Memory` can be created and grown (≥ 256 MiB tried).

## fetch

The response has `status`, `statusText`, `headers`, `ok`, `url`, `redirected`, `bodyUsed`, `body`, `text()` and `json()`. There is **no `arrayBuffer()` or `blob()`**, and `body` is an empty plain object, not a stream. `text()` decodes as UTF-8, so binary data is corrupted (byte `0x89` → `U+FFFD`). Bodies over 30 MB fail with `fetch: response body too large`.

## Still unverified

- Whether the CPU limit and the other numbers above are the same for deployed handlers and for `tgcloud run`.
- Wall-clock limit, number of `fetch` calls per invocation, concurrency.

## Module state

Module-level variables may survive between invocations in the same isolate, but nothing guarantees it, and invocations may run concurrently. Use them only as caches, never as the source of truth; never keep per-request data (like "the current user's time zone") in module globals — pass it explicitly.
