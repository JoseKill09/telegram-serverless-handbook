# Limits and missing pieces

| Area | Limit / status | Source |
|---|---|---|
| Upload a file to Telegram | 50 MB per file, 10 MB per photo | Official docs (Bot API) |
| Download a user's file (`getFile`, `api.getFileContent`) | 20 MB | Official docs (Bot API) |
| `fetch` response | 30 MB total (streaming does not raise it) | Official docs |
| Batch insert | SQLite variable limit (rows × columns) | Official docs |
| Foreign keys | Not supported (throw at declaration) | Official docs |
| Scheduled jobs / cron | **None** | Official docs (absence) — verified in practice |
| npm packages at runtime | None | Official docs |
| CPU time per invocation | **≈ 3 s** (`CPU timer exceeded 3003ms`), measured with `tgcloud run` | Verified 2026-12-10 |
| Wall time per invocation | Not published | — |
| `fetch` response body | 30 MB works, 35 MB → `response body too large`; read only via `text()`/`json()` (binary is corrupted) | Verified 2026-12-10 |
| WebAssembly | `validate()` only; compiling/instantiating is blocked | Verified 2026-12-10 |
| `WebAssembly.Memory` | Grows to ≥ 256 MiB (higher not tried) | Verified 2026-12-10 |
| `eval` / `new Function` / dynamic `import()` | Disabled | Verified 2026-12-10 |
| Requests per second | Not published | — |
| Database size | Not published | — |
| Mini App hosting | Static files only; `/api/` reserved | Official docs |
| CLI login | Needs a TTY; use `TGCLOUD_TOKEN` in automation | Verified |
| `migrate` | Needs a TTY unless `--safe`, `--yes` or `--dry-run` | Official docs + verified |

## Things that would help (wish list)

- Scheduled handlers (cron-like).
- A documented deploy API (today: [`management-api.md`](management-api.md) is reverse-engineered).
- Published execution limits.
