# Discoveries log

Findings that the official documentation does not state (or states differently). Newest first.
**Status:** ✅ verified on a real bot · 🔎 read in the CLI source · ❓ unverified inference.

| Date | CLI | Status | Finding | Details |
|---|---|---|---|---|
| 2026-12-10 | 0.2.0 | ✅ | **WebAssembly cannot run.** `WebAssembly` exists and `validate()` works, but `new WebAssembly.Module(...)` and `WebAssembly.instantiate(...)` fail with `Wasm code generation disallowed by embedder`. (`WebAssembly.Memory` can still be created and grown to ≥ 256 MiB.) So compiled programs (ffmpeg, yt-dlp ports…) are out. | [runtime.md](docs/runtime.md#webassembly) |
| 2026-12-10 | 0.2.0 | ✅ | **CPU limit ≈ 3 s**: a plain 10⁹-iteration loop ends with `Terminated: CPU timer exceeded 3003ms`; 2·10⁸ iterations take ~745 ms and pass. Measured with `tgcloud run`; a deployed handler may differ. | [limits.md](docs/limits.md) |
| 2026-12-10 | 0.2.0 | ✅ | `fetch` response objects only have `status, statusText, headers, ok, url, redirected, bodyUsed, body, text(), json()`: **no `arrayBuffer()`/`blob()`**, and `body` is an empty plain object (not a stream). `text()` **corrupts binary data** (byte `0x89` becomes `U+FFFD`). Binary downloads need a source that returns text (e.g. base64/JSON). | [runtime.md](docs/runtime.md#fetch) |
| 2026-12-10 | 0.2.0 | ✅ | `fetch` bodies up to 30 MB work (30 MB as text in ~750 ms); 35 MB fails with `fetch: response body too large`. | [limits.md](docs/limits.md) |
| 2026-12-10 | 0.2.0 | ✅ | `eval` and `new Function` are disabled (`eval is disabled on this platform`); dynamic `import()` fails with `Not supported`. | [runtime.md](docs/runtime.md#globals) |
| 2026-12-10 | 0.2.0 | ✅ | Missing globals: `setTimeout`, `setInterval`, `queueMicrotask`, `structuredClone`, `URL`, `URLSearchParams`, `AbortController`, `Blob`, `ReadableStream`, `Compression/DecompressionStream`, `Headers`, `Request`, `Response`, `atob`, `btoa`, `performance`. Present: `TextEncoder/Decoder`, `crypto` (`getRandomValues`, `randomUUID`, `subtle.digest` SHA-256 verified), `BigInt`, `SharedArrayBuffer`, `Atomics`, `WeakRef`, `Intl`. | [runtime.md](docs/runtime.md#globals) |
| 2026-12-10 | 0.2.0 | ✅ | `Date.now()` does **not advance during synchronous execution** (a 2·10⁷-iteration loop measured 0 ms): the clock is frozen, so you cannot time your own CPU work. | [runtime.md](docs/runtime.md#globals) |
| 2026-12-10 | 0.2.0 | ✅ | Endpoint file names must be valid identifiers: `endpoints/probe-globals` → `Invalid module name`, `probe_globals` works. `import sdk from 'sdk'` fails (no default export); use named imports (`import { fetch } from 'sdk'`). | [cli.md](docs/cli.md) |
| 2026-11-19 | 0.2.0 | ✅ | `api.getWebhookInfo()` is **restricted** inside handlers/endpoints; `tgcloud webhook` shows URL, allowed updates, pending updates and sync state instead. `getMe`, `getChatMenuButton` and `getMyCommands` do work. | [bot-api.md](docs/bot-api.md#reading-the-bots-state-from-inside-a-handler) |
| 2026-11-19 | 0.2.0 | ✅ | A bot's published Mini App can be downloaded file by file with `GET /manage/static/blob/<hash>` (hashes from `.tgcloud/static.json`); `tgcloud pull` only brings the modules. Together they allow a full export/migration to another bot. | [management-api.md](docs/management-api.md#downloading-a-bots-published-code-and-mini-app-export--migrate-to-another-bot) |
| 2026-11-19 | 0.2.0 | ✅ | `tgcloud run endpoints/<name>` runs a **local file that was never pushed** (temporary one-off scripts) against the real bot, without changing the deployment. | [cli.md](docs/cli.md#running-a-one-off-script-without-deploying-it) |
| 2026-11-19 | 0.2.0 | ✅ | `setChatMenuButton` without `chat_id` sets the default menu button; `getChatMenuButton` can lag a few seconds and reports `default` as `commands`. | [mini-apps.md](docs/mini-apps.md) |
| 2026-11-19 | 0.2.0 | ✅ | `push` only prints `Static: https://app<id>.tgcloud.ai/` when Mini App files changed. | [mini-apps.md](docs/mini-apps.md) |
| 2026-11-17 | 0.2.0 | ✅ | An **empty `.tgcloud/` folder** is enough for the CLI to treat a folder as a project; `fetch` fills `state.json`, `capabilities.json`, `static.json`, `remote/`. | [cli.md](docs/cli.md#what-makes-a-folder-a-project) |
| 2026-11-17 | 0.2.0 | ✅ | `.tgcloud/capabilities.json` contains the **live list of valid handler names** (`directories[].allowed_names`). | [platform.md](docs/platform.md#valid-handler-names) |
| 2026-11-17 | 0.2.0 | 🔎 | The CLI only talks to **`https://cloud.telegram.org/<app_id>/manage/…`** with `Authorization: Bearer <token>`: `/get`, `/deploy`, `/run`, `/migrate`, `/webhook`, `/webhook/sync`, `/static/prepare`, `/static/blob/<hash>`. | [management-api.md](docs/management-api.md) |
| 2026-11-17 | 0.2.0 | ✅ | `migrate --dry-run` marks tables that exist in the database but not in `schema.js` with **`?`** ("not in schema"); they are left alone. | [cli.md](docs/cli.md#output-formats-useful-for-automation) |
| 2026-11-17 | 0.2.0 | ✅ | If `tgcloud.jsonc` has no `static` key, an already deployed Mini App **stays** and `status` warns "the bot has a deployed Mini App that this project does not manage". | [platform.md](docs/platform.md#what-gets-deployed) |
| 2026-11-17 | 0.2.0 | ✅ | In `status`, after the `Static (…)` header the sections `Modified:` / `New…:` refer to Mini App files. | [cli.md](docs/cli.md) |
| 2026-11-17 | 0.2.0 | ✅ | `Intl` with arbitrary IANA **time zones** works in the runtime (`formatToParts`, `hourCycle: 'h23'`). | [runtime.md](docs/runtime.md) |
| 2026-11-17 | 0.2.0 | ✅ | `desc(sql\`…\`)` generates invalid SQL (`no such column: "undefined"`); use ``sql`… DESC` ``. | [database.md](docs/database.md) |
| 2026-11-17 | 0.2.0 | ✅ | `.returning().run()` resolves to an **array** of rows. | [database.md](docs/database.md) |
| 2026-11-17 | 0.2.0 | ✅ | `migrate --local` diffs against the local `schema.js`: tables can be created **before** the first `push`. | [cli.md](docs/cli.md#non-interactive-flags) |
| 2026-11-17 | 0.2.0 | ✅ | `tgcloud run` executes against the **real database and Bot API**; fake chat IDs make the final send fail with `chat not found` after the logic ran. | [cli.md](docs/cli.md#run-touches-real-things) |
| 2026-11-17 | 0.2.0 | ✅ | `tgcloud login` needs a TTY; `TGCLOUD_TOKEN` works everywhere. The CLI runs on **Node 18**. | [cli.md](docs/cli.md) |
| 2026-11-17 | 0.2.0 | ✅ | New Bot API methods such as **`sendRichMessage`** work through the `api` proxy; `editMessageText` accepts `rich_message`. | [bot-api.md](docs/bot-api.md) |
| 2026-11-17 | 0.2.0 | ✅ | Removing a table needs `.deprecated()` + `migrate --yes` (each drop is a warning); deleting the declaration alone leaves it as `?`. | [database.md](docs/database.md#schema-and-migrations) |
| 2026-11-17 | 0.2.0 | ✅ | `.svg` files in the Mini App are served as `image/svg+xml`; custom `headers` (e.g. `Cache-Control: no-store`) apply. | [mini-apps.md](docs/mini-apps.md) |
| 2026-11-17 | 0.2.0 | ✅ | `allowed_updates` is refreshed automatically on `push` when handler files are added or removed (e.g. adding `edited_channel_post`). | [bot-api.md](docs/bot-api.md#webhook) |

## How to add a finding

1. Reproduce it on a test bot (never a production bot's data) and note the CLI version (`tgcloud --version`).
2. Add a row here (newest first) and a short explanation in the matching `docs/` page.
3. No tokens, IDs or personal data.
