# Limits and missing pieces

> ⚠️ **Several limits changed on 2026-12-22 without a new CLI release** (still `@tgcloud/cli@0.3.0`). The first table has the current numbers; the long table below keeps the history. Re-check on a test bot before relying on any number.

## Re-measured on 2026-12-22 (same CLI 0.3.0)

All ✅, measured on a throw-away test bot and **repeated on 2026-12-23 in two or three series at least 60 minutes apart** (CPU, `run` wall, task wall, memory, `fetch` caps, concurrency and tick offsets gave the same numbers each time; 20 tasks running in the background did not move the CPU or memory cut-off), with `tgcloud run`, deployed tasks and schedules; every surprising value was repeated (several of them independently by two people).

| Limit | 2026-12-17 | **2026-12-22** | Literal error / evidence |
|---|---|---|---|
| CPU per run (`run`, tasks) | ≈ 3 s | **≈ 1 s** (a `x += i & 3` loop of 1.2–1.7·10⁹ iterations passes, 1.85–2·10⁹ dies) | `Terminated: CPU timer exceeded 1003ms` |
| Wall time of `tgcloud run` | ≈ 30 s | **≈ 3 s** (one `fetch` of 2.26 s passes, a 5 s one dies) | `Terminated: Wall timer exceeded 3002ms` |
| Wall time of a task | ≈ 30 s | **≈ 30 s** (unchanged: last marker at 29.4 s, twice) | killed silently |
| Wall time of a deployed handler / endpoint | ❓ | ❓ (needs real updates / `initData`; plan for the `run` value, ≈ 3 s) | — |
| Memory (typed arrays and JS heap together) | 7 GiB `Uint8Array` | **< 128 MiB** in `run` **and** in tasks (127 MiB passes, 128–130 MiB die; 15 × 8 MiB pass, 16 die; ≈ 5.5–6 M small objects; a 100 MB `JSON.parse` dies) | `Terminated: Memory limit exceeded` (not catchable with `try`) |
| `fetch` response body | 30 MiB (31,457,280 B) | **50 MiB (52,428,800 B)** passes in ≈ 1.2 s; one byte more is refused before any data (≈ 45–60 ms) | `fetch: response body too large` |
| `fetch` request body | — | **50 MiB** (52,428,800 B) passes; one byte more fails at ≈ 0.4 s | `Upload: offset/size out of bounds` |
| `fetch` concurrency | 5 | 5 (6 × 1 s requests: five end at 1.26 s, the sixth at 2.51 s) | — |
| Concurrent tasks | 5 | **30** (36 tasks enqueued together: at most 30 overlapped, the other 6 waited for a slot; 20 run at once with no queue; same result in three series on 2026-12-23) | `tasks`: `pending 0 running 20` |
| Schedule tick offset | +12.0 s | fixed **per schedule name** (+1 … +51 s seen) | see [tasks.md](tasks.md#start-latency) |
| Value returned by `run` | — | < 2 MiB (2,000 KB passes, 2,048 KB fails) | `Invalid run result: cannot convert to JSValue: Max serialized size reached` |
| Module file size | — | **1,048,576 bytes** per module | `Error: Module code is too long (max 1048576 bytes)` |
| Modules per bot | — | **300** (all `lib/`, `handlers/`, `endpoints/`, `tasks/` together; a push that would exceed it deploys nothing) | `Error: Too many modules per app` |
| Module name | — | ≤ 64 chars without `.js` (including `lib/…`); letters, digits, `_`, `-`, upper case and sub-folders (12 levels tested) are fine; dots, spaces, non-ASCII → error; `.mjs`/`.json` are not deployed | `Error: Invalid module name: lib/x.y`; `not in a deployed module directory` |
| Total code per push | — | 10 modules of ≈ 1 MB (10 MB) passed; ≈ 20 MB in one push → `HTTP 500` **and the revision still advanced** (the next `push`/`fetch` failed until the big files were replaced and `push --force` was used) ❓ exact ceiling | `Error: Invalid response from server (not JSON). HTTP 500` |
| `console.log` in `run` | — | each argument cut to ≈ 1,000 chars (`…[truncated]`); only the **last 128 lines** are shown | — |
| `crypto` at module top level | — | `undefined` while the module is evaluated; present inside the exported function | `ReferenceError: crypto is not defined` |
| `crypto.getRandomValues` | — | ≤ 65,536 bytes per call | `crypto.getRandomValues: array byte length exceeds 65536` |
| Network | 80/443, 20 redirects | unchanged; IPv4 only (IPv6 hosts hang or fail), HTTP/2 and TLS 1.3 to Cloudflare; **`fetch` has no own timeout** (a silent host eats the whole wall time); outgoing `User-Agent` is `TelegramCloud/1.0 (app<id>; +https://core.telegram.org/bots)`, so every host you call sees your app id | `fetch: port is not allowed`, `fetch: too many redirects`, `fetch: request failed` |

What did **not** change: globals (plus many modern JS APIs, see [runtime.md](runtime.md)), WebAssembly blocked, ports, 10 enqueues per run, 32 KB task input, 24 h horizon, no retries, `kv`/`cache` value and key limits.

## History (all measurements)

| Area | Limit / status | Source |
|---|---|---|
| Upload a file to Telegram | 50 MB per file, 10 MB per photo | Official docs (Bot API) |
| Download a user's file (`getFile`, `api.getFileContent`) | 20 MB | Official docs (Bot API) |
| `fetch` response | 2026-12-10/17: 30 MiB (31,457,280 B). **2026-12-22: 50 MiB (52,428,800 B)**, checked up front via `Content-Length`; streaming does not raise it. Use `Range` for bigger files. Chunked bodies without `Content-Length` were only tested up to 512 KiB (read fine) ❓ whether they are counted byte by byte; gzip is decoded automatically ❓ whether the cap counts compressed bytes | Verified 2026-12-22 |
| Batch insert | SQLite variable limit (rows × columns) | Official docs |
| Foreign keys | Not supported (throw at declaration) | Official docs |
| Scheduled jobs / cron | **Available since CLI 0.3.0**: 5-field UTC cron in `tgcloud.jsonc`, ticks start a fixed number of seconds after the minute, different for each schedule name | Verified 2026-12-17 — [tasks.md](tasks.md) |
| Background tasks | 10 enqueues per run, 32,768-byte JSON object input, horizon 86,400 s, 30 concurrent (5 on 2026-12-17), ≈ 30 s wall, ≈ 1 s CPU (≈ 3 s on 2026-12-17), no pending-queue cap found up to 2,421 | Verified 2026-12-17 (CLI 0.3.0) — [tasks.md](tasks.md) |
| `cache` / `kv` | value ≤ 65,536 bytes JSON, key ≤ 128 chars, ttl 1…2,592,000 s, `getMany` ≤ 100; consistent reads ≈ 100 then `RATE_LIMITED`; 48 MB written without hitting a cap | Verified 2026-12-17 (CLI 0.3.0) — [tasks.md](tasks.md) |
| `tgcloud run` rate | `Too many requests: retry after N` after hundreds of calls | Verified 2026-12-17 |
| npm packages at runtime | None | Official docs |
| CPU time per invocation | 2026-12-10/17: ≈ 3 s. **2026-12-22: ≈ 1 s** (`CPU timer exceeded 1003ms`), in `run` and in tasks | Verified 2026-12-22 |
| Wall time per invocation | **2026-12-22: ≈ 3 s under `tgcloud run`** (`Wall timer exceeded 3002ms`), ≈ 30 s in tasks. Before: **≈ 30 s under `tgcloud run`** (26 s OK, 30 s → HTTP 500). Deployed limit ❓ not measured (endpoints need `initData`) | Verified 2026-12-10 |
| `fetch` binary download | `for await (chunk of res.body)` gives `Uint8Array` chunks (SHA-256 verified at 10 MiB); `text()` corrupts binary | Verified 2026-12-10 |
| `fetch` concurrency | 5 parallel; more are queued. 128 `Promise.all` and 100 sequential requests passed; no request-count cap found | Verified 2026-12-10 |
| `fetch` redirects / ports / schemes | ≤ 20 redirects; ports 80 and 443 only; `http` and `https` only | Verified 2026-12-10 |
| Memory | **2026-12-22: below 128 MiB** in `run` and in tasks (`Terminated: Memory limit exceeded`). On 2026-12-17: typed arrays: **7 GiB** in one `Uint8Array` and 6 GiB in 64 MiB pieces were allocated and touched without error; 8 GiB fails with `Script execution failed` (the 0.2.0 note of "1 GiB" was only the test cap). `WebAssembly.Memory`: max 1 GiB (`grow` beyond the declared maximum fails). JS heap still dies at ~1.4 M small objects (`Terminated: Memory limit exceeded`) | Verified 2026-12-17 (CLI 0.3.0) |
| WebAssembly | `validate()` only; compiling/instantiating is blocked | Verified 2026-12-10 |
| `WebAssembly.Memory` | Grows to 1 GiB (tested up to the declared maximum) | Verified 2026-12-10 |
| `eval` / `new Function` / dynamic `import()` | Disabled | Verified 2026-12-10 |
| Requests per second | Not published | — |
| Database size | Rows of ≈ 1,040 B: **370,000 rows (≈ 380 MB of data, ≈ 480–510 MiB on disk) then `Sqlite query failed (commit) [13] database or disk is full`**; the cap is probably 512 MiB (❓ exact value, `PRAGMA` is blocked). Deleting rows works while full; the file does not shrink (`VACUUM` unsupported) | Verified 2026-12-17 (CLI 0.3.0) — [database.md](database.md#measured-limits-cli-030) |
| Database per query | **50,000 rows read** and **10,000 rows written** per statement; 4,095 bound parameters; text/blob value ≤ 1,048,576 bytes; no transactions | Verified 2026-12-17 — [database.md](database.md#measured-limits-cli-030) |
| `kv` total size | 9,000 values × 60 KB (**≈ 515 MiB**) written with no error and no `kv_storage` limit: **not found** up to 515 MiB (not tested beyond) | Verified 2026-12-17 (CLI 0.3.0) |
| Upload to Telegram from Serverless | One file ≤ **49.99 MiB** reaches Telegram (50 MiB exactly → `413 Request Entity Too Large`; > 49.997 MiB → `Upload: bytes limit exceeded`; > 50 MiB → `Upload: offset/size out of bounds`). Cumulative uploads of ~230–290 MiB within a few minutes → `botapi: upload bandwidth limit exceeded`; recovers within ~12 min | Verified 2026-12-17 (CLI 0.3.0) — [bot-api.md](bot-api.md#sending-files-and-the-bandwidth-quota) |
| Bot API loops | A loop of many sequential `api.*` calls can die silently at a random point (tasks and `run`); not seen with `fetch`/`kv`/`db` loops. Keep Bot API work per invocation short (≤ ~20 calls is safe, ≤ 160 is a coin flip) | Verified 2026-12-17 — [tasks.md](tasks.md#measured-limits) |
| Download by URL through Telegram (`sendDocument` with a URL) | ❓ Not tested (needs a real test chat) | Pending |
| Calling a deployed endpoint without `initData` | Impossible: HTTP 401 `UNAUTHORIZED` | Verified 2026-12-10 |
| Re-check of the 0.2.0 numbers with CLI 0.3.0 | Globals, `WebAssembly`, CPU ≈ 3 s (`CPU timer exceeded 3004ms`; 5·10⁸ iterations = 1.9 s passes, 10⁹ dies), wall ≈ 30 s (12 × 2 s of `fetch` = 25.8 s passes, 14 × 2 s dies with HTTP 500), `fetch` 30 MiB cap (31,457,279 and 31,457,280 pass, 31,457,281 → `response body too large`), ports 80/443 only, 20 redirects (21 → `too many redirects`), concurrency 5 (5 × `/delay/2` = 2.2 s, 6 = 4.3 s): **all unchanged** | Verified 2026-12-17 (CLI 0.3.0) |
| Mini App hosting | Static files only; `/api/` reserved | Official docs |
| CLI login | Needs a TTY; use `TGCLOUD_TOKEN` in automation | Verified |
| `migrate` | Needs a TTY unless `--safe`, `--yes` or `--dry-run` | Official docs + verified |

## Things that would help (wish list)

- Cancelling / draining queued tasks and seeing task failures (today `tgcloud tasks` shows only pending/running counts).
- A way to tell a silently killed task from a finished one (and a stable Bot API loop: see the silent kills above).
- A documented deploy API (today: [`management-api.md`](management-api.md) is reverse-engineered).
- Published execution limits.
