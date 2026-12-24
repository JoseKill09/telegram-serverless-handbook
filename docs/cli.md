# The `tgcloud` CLI in practice

Package `@tgcloud/cli`. Versions covered here (publication dates from the npm registry): **0.2.0**, published 2026-10-06 (Mini App hosting, endpoints, `tgcloud.jsonc`, the `tgcloud/` folder), and **0.3.0**, published 2026-12-08 (background tasks, schedules, `cache` and `kv`, the `tasks` command). Measurements with 0.2.0 were made between 2026-11-17 and 2026-12-10; with 0.3.0 on 2026-12-17. Official reference: <https://core.telegram.org/bots/serverless.md#command-line-interface>.

## Installing and running

- `npm create @tgcloud/bot <folder>` scaffolds a project and installs the CLI as a dev dependency (`npx tgcloud …`). `npm install -g @tgcloud/cli` gives a global `tgcloud`.
- The CLI runs fine on **Node 18**, even if the project was created with a newer Node.
- No `npm` on the machine? Run it directly: `node node_modules/@tgcloud/cli/bin/tgcloud.js <command>`.
- Its dependencies are small (chalk, commander, diff, json5, ora). `npm install --ignore-scripts` works.

## Authentication without a terminal

- `tgcloud login` asks for the token interactively and **needs a TTY**. Agents and scripts must use the **`TGCLOUD_TOKEN`** environment variable instead (it is never written to disk).
- Token format: `app<digits>:<secret>`. Anything else → `TGCLOUD_TOKEN has invalid format. Expected "app<id>:<secret>".` (this happens before any network call).
- `--debug` logs HTTP requests with the secret masked.

## What makes a folder a "project"

- The CLI looks for a **`.tgcloud/` directory** in the current folder or its parents. That's all: an **empty** `.tgcloud/` is enough.
- `tgcloud fetch` then fills it with `state.json` (`last_known_revision`), `capabilities.json` (layout rules and valid handler names), `static.json` and `remote/` (a snapshot of the deployed modules).
- This makes it easy to deploy any folder that has a `tgcloud/` subfolder: `mkdir .tgcloud && tgcloud fetch && tgcloud status && tgcloud push`.

## Non-interactive flags

| Command | In scripts / agents |
|---|---|
| everything | add `--no-pager` |
| `migrate` | without a TTY it refuses to run unless you pass `--safe` (apply safe changes, skip warnings), `--yes` (apply safe **and** destructive, skip manual) or `--dry-run` |
| `migrate --local` | diff against your **local** `schema.js` instead of the deployed one — you can create tables **before** the first push |
| `push --force` | skip the revision check (overwrites the cloud) — only when you know nobody else deployed |

## Output formats (useful for automation)

`tgcloud status` (offline, after `fetch`):

```
Linked to app123 (from env)
Local revision: 7
Webhook: in sync

Modified:
  tgcloud/handlers/message.js
New (not yet deployed):
  tgcloud/lib/reply.js
Deleted locally (still in snapshot):
  tgcloud/endpoints/old.js

Static (webapp/ → https://app123.tgcloud.ai/)
Modified:
  webapp/index.html
```

After the `Static (…)` header, the same section names refer to Mini App files. When everything matches: `Working directory clean.`

`tgcloud migrate --dry-run` lists one change per line:

```
Schema out of sync — 4 changes:
  +  hits                new table          ← safe
  ✗  admins              drop table         ← warning (destructive)
  ~  users.name          type change        ← manual (example)
  ?  chats               not in schema      ← exists in the DB, not in schema.js (left alone)
```

`tgcloud push` ends with `Done in …`, prints `Static: https://app<id>.tgcloud.ai/` when there is a Mini App, and `Schema out of sync — N changes … Run "tgcloud migrate"` when the database needs a migration.

`tgcloud run` prints `> handler(payload)`, `- Running...`, `console.*` lines (`!` prefix for `console.warn`) and finally `< <return value>  <ms>` or `✗ Uncaught exception: …`.

## `run` touches real things

`tgcloud run handlers/<name> '<json5>'` executes your **local** code on the platform **against the real database and the real Bot API** of the bot. It is the best test tool, but:
- use fake chat IDs (`chat: { id: 1 }`): the logic runs and only the final send fails with `chat not found`;
- clean up rows you create (a temporary endpoint that deletes them works well — and delete that endpoint afterwards);
- if your code notifies an owner/admin by ID, temporarily point that ID to a fake one.

## Running a one-off script without deploying it

`tgcloud run` also works for a file that was **never pushed**: put a temporary endpoint in `tgcloud/endpoints/` (e.g. `oneoff.js`), run `tgcloud run endpoints/oneoff '{}'` and delete the file. It runs on the platform with the bot's real Bot API and database, and the deployed bot is not changed. Useful for one-time setup (menu button, commands, profile) or maintenance from automation. A folder with just an empty `.tgcloud/` plus `fetch` is enough.

## Revisions and concurrency

Every deploy bumps a revision. `push` sends the revision you last synced; if the cloud moved ahead, it refuses. `fetch` / `pull` resync; `push --force` overwrites.

## New in 0.3.0 (tasks and schedules)

- New command `tgcloud tasks` (queue counts, schedules, next run). New directory `tgcloud/tasks/` and `tgcloud.jsonc` `schedules`. `run <module>` also searches `tasks/`. `tgcloud upgrade` moves a pre-0.2.0 layout into `tgcloud/`. Details and limits: [tasks.md](tasks.md).
- `push [files…]` narrows what is sent; schedules are only synced by a plain `push`. A plain `push` deletes cloud modules absent locally.
- `fetch` writes `.tgcloud/schedules.json`; `pull` imports schedules only into an existing `tgcloud.jsonc`.
- The management endpoint behind `run` is rate limited: `Too many requests: retry after N`. Tasks can be enqueued only for modules that are deployed, even from `tgcloud run`.
- Occasionally a `run` ends with a bare Node crash footer or `HTTP 500` when the isolate is killed (wall/CPU); simply retry.

## Behaviour seen on 2026-12-22 (CLI 0.3.0)

✅ Measured on a throw-away test bot.

- **`tgcloud run` now stops at ≈ 3 s of wall time** (`Terminated: Wall timer exceeded 3002ms`) and ≈ 1 s of CPU (`Terminated: CPU timer exceeded 1003ms`). Test long work as a deployed task. Work that was already sent (an upload, a `tasks.enqueue`) is not undone by the kill.
- `console.log` output in `run`: each argument is cut to ≈ 1,000 characters (`…[truncated]`) and only the **last 128 lines** are printed, without a warning.
- A file with an invalid module name anywhere under `tgcloud/` (dot, space or non-ASCII in the name, more than 64 characters) makes **every** `run` fail with `✗ Invalid module name: lib/<name>`, even of other modules. `.mjs`/`.json` files under `lib/` cannot be deployed (`not in a deployed module directory`).
- A module whose top level throws (for example uses `crypto`, which is `undefined` there) fails the push and `run` with `Module error: ReferenceError: crypto is not defined [endpoints/x:1:14]`.
- Limits enforced by `push`: one module ≤ 1,048,576 bytes (`Module code is too long (max 1048576 bytes)`), ≤ 300 modules per bot (`Too many modules per app`; the whole push is refused). A push of ≈ 20 MB of code returned `Invalid response from server (not JSON). HTTP 500` but the server revision still advanced, so the next `push` said the server had new revisions and `fetch` also failed with HTTP 500 until the big files were replaced and `push --force` was used. Keep projects small.
- In a folder that never synced with the bot, a `push` of named files is refused: `This bot already has 1 deployed module (revision 99), but this project has never synced with it. Run "tgcloud fetch" … or "tgcloud push --force"`. `fetch` first (it does not touch local files).
- The management endpoint behind `run` allowed several hundred calls per hour across agents without `Too many requests` this time.
