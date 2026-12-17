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
| Memory | 1 GiB of typed arrays / `WebAssembly.Memory` OK (cap of the test); JS heap dies at ~1.4 M small objects (`Memory limit exceeded`) | Verified 2026-12-10 |
| WebAssembly | `validate()` only; compiling/instantiating is blocked | Verified 2026-12-10 |
| `WebAssembly.Memory` | Grows to 1 GiB (tested up to the declared maximum) | Verified 2026-12-10 |
| `eval` / `new Function` / dynamic `import()` | Disabled | Verified 2026-12-10 |
| Requests per second | Not published | — |
| Database size | Not published; **not measured yet** (pending) | — |
| Download by URL through Telegram (`sendDocument` with a URL) | ❓ Not tested (needs a real test chat) | Pending |
| Calling a deployed endpoint without `initData` | Impossible: HTTP 401 `UNAUTHORIZED` | Verified 2026-12-10 |
| Mini App hosting | Static files only; `/api/` reserved | Official docs |
| CLI login | Needs a TTY; use `TGCLOUD_TOKEN` in automation | Verified |
| `migrate` | Needs a TTY unless `--safe`, `--yes` or `--dry-run` | Official docs + verified |

## Things that would help (wish list)

- Cancelling / draining queued tasks and seeing task failures (today `tgcloud tasks` shows only pending/running counts).
- A documented deploy API (today: [`management-api.md`](management-api.md) is reverse-engineered).
- Published execution limits.
