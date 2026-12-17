# Limits and missing pieces

| Area | Limit / status | Source |
|---|---|---|
| Upload a file to Telegram | 50 MB per file, 10 MB per photo | Official docs (Bot API) |
| Download a user's file (`getFile`, `api.getFileContent`) | 20 MB | Official docs (Bot API) |
| `fetch` response | 30 MiB (31,457,280 B) total, checked up front via `Content-Length`; streaming does not raise it. Use `Range` for bigger files | Verified 2026-12-10 |
| Batch insert | SQLite variable limit (rows × columns) | Official docs |
| Foreign keys | Not supported (throw at declaration) | Official docs |
| Scheduled jobs / cron | **Available since CLI 0.3.0**: 5-field UTC cron in `tgcloud.jsonc`, ticks start 12.0 s after the minute | Verified 2026-12-17 — [tasks.md](tasks.md) |
| Background tasks | 10 enqueues per run, 32,768-byte JSON object input, horizon 86,400 s, 5 concurrent, ≈ 30 s wall, ≈ 3 s CPU, no pending-queue cap found up to 2,421 | Verified 2026-12-17 (CLI 0.3.0) — [tasks.md](tasks.md) |
| `cache` / `kv` | value ≤ 65,536 bytes JSON, key ≤ 128 chars, ttl 1…2,592,000 s, `getMany` ≤ 100; consistent reads ≈ 100 then `RATE_LIMITED`; 48 MB written without hitting a cap | Verified 2026-12-17 (CLI 0.3.0) — [tasks.md](tasks.md) |
| `tgcloud run` rate | `Too many requests: retry after N` after hundreds of calls | Verified 2026-12-17 |
| npm packages at runtime | None | Official docs |
| CPU time per invocation | **≈ 3 s** (`CPU timer exceeded 3003ms`), measured with `tgcloud run` | Verified 2026-12-10 |
| Wall time per invocation | **≈ 30 s under `tgcloud run`** (26 s OK, 30 s → HTTP 500). Deployed limit ❓ not measured (endpoints need `initData`) | Verified 2026-12-10 |
| `fetch` binary download | `for await (chunk of res.body)` gives `Uint8Array` chunks (SHA-256 verified at 10 MiB); `text()` corrupts binary | Verified 2026-12-10 |
| `fetch` concurrency | 5 parallel; more are queued. 128 `Promise.all` and 100 sequential requests passed; no request-count cap found | Verified 2026-12-10 |
| `fetch` redirects / ports / schemes | ≤ 20 redirects; ports 80 and 443 only; `http` and `https` only | Verified 2026-12-10 |
| Memory | Typed arrays: **7 GiB** in one `Uint8Array` and 6 GiB in 64 MiB pieces were allocated and touched without error; 8 GiB fails with `Script execution failed` (the 0.2.0 note of "1 GiB" was only the test cap). `WebAssembly.Memory`: max 1 GiB (`grow` beyond the declared maximum fails). JS heap still dies at ~1.4 M small objects (`Terminated: Memory limit exceeded`) | Verified 2026-12-17 (CLI 0.3.0) |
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
