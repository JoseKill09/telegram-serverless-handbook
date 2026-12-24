# Background tasks, schedules, `cache` and `kv` (CLI 0.3.0)

Measured on 2026-12-17 with `@tgcloud/cli@0.3.0` against a throw-away test bot. Status: ✅ verified on a real bot · 🔎 read in `--help` / SDK text · ❓ not concluded. Sections without a mark are ✅ unless a row says otherwise. Official page: <https://core.telegram.org/bots/serverless>.

## Re-measured on 2026-12-22

Same CLI 0.3.0, same test bot, five days later. **Changed:** CPU per task ≈ 1 s (was ≈ 3 s); concurrency **30** tasks (was 5; confirmed in three series on 2026-12-23); `tgcloud run` wall ≈ 3 s (was ≈ 30 s). **Unchanged:** task wall ≈ 30 s, 10 enqueues per run, no retries, `delay: 0` start in 12–13 ms. **Clarified:** the schedule tick offset is fixed per schedule name. Details in the tables below. Limits change without a new CLI release: re-check them on a test bot before relying on a number.

## What it is

- A task is a module `tgcloud/tasks/<name>.js` with `export default async function (input, ctx)`. File names must be identifiers (same rule as endpoints).
- `import { tasks } from 'sdk'` then `await tasks.enqueue('name', { ...input }, { delay: 30 })` (or `{ at: <unix seconds> }`). It returns `undefined` ✅.
- A schedule is an entry in `tgcloud.jsonc`: `"schedules": { "tick": { "task": "name", "cron": "* * * * *", "input": {}, "enabled": true } }`. `enabled` defaults to `true` ✅.
- `tgcloud tasks` shows `Queue: pending N running N` and the schedules, with `next: HH:MM UTC` for enabled ones ✅. `tgcloud status` adds `Tasks: N pending, N running`.
- `ctx.task` = `{ name, enqueued_at, run_at }` (**Unix seconds**), plus `schedule: { name, time }` when it comes from a schedule ✅.
- **A task must be deployed before it can be enqueued**: with a local-only file, `tasks.enqueue` fails with `TaskError` `TASK_NOT_FOUND` — `Task module not found: tasks/lab_log` (`parameters: { task: 'lab_log' }`) even under `tgcloud run`. Deploy it with `tgcloud push tgcloud/tasks/<name>.js` ✅.
- `tgcloud run tasks/<name> '{…}'` (or a bare name) runs the local task without deploying; `ctx` arrives as `{}` ✅. Since 2026-12-22 `run` stops at ≈ 3 s of wall time, so a long task can only be tested deployed.
- A `run` (or handler) that enqueues a task and is then killed (wall limit) does **not** cancel the task: it still ran to completion (≈ 22 s) ✅ (2026-12-22).
- Enqueueing works from an endpoint, from a `lib/` module and from another task (chains: the next link starts 0–1 s after the previous one ends) ✅. A task already accepted still runs when the code that enqueued it throws afterwards ✅. Inside a **deployed** Mini App endpoint: ❓ (needs real `initData`).

## Measured limits

| Limit | Value | Literal error |
|---|---|---|
| Enqueues per module run | **10** ✅ | `TaskError` `LIMIT_EXCEEDED`, "Too many tasks enqueued from one module run", `parameters: { limit: 'task_enqueues_per_run', max: 10 }` |
| Task input | **32,768 bytes** of UTF-8 JSON (`é` counts 2) ✅ | `LIMIT_EXCEEDED`, "Task input is too large", `{ limit: 'task_input_size', max: 32768 }` |
| Input type | must be a JSON **object** ✅ | `TypeError: tasks.enqueue: input must be a JSON object` (null, string and array fail) |
| `delay` / `at` horizon | **86,400 s** ✅ (86,400 passes) | `LIMIT_EXCEEDED`, "The scheduling horizon is 86400 seconds", `{ limit: 'task_delay', max: 86400 }` (same for `at`) |
| Bad `delay` | integer ≥ 0 | `TypeError: tasks.enqueue: delay must be a non-negative integer (seconds)` (negative, 1.5, `"5"`) |
| Both options | | `TypeError: tasks.enqueue: pass either delay or at, not both` |
| Unknown option | | `TypeError: tasks.enqueue: unknown option 'foo' (expected delay or at)` |
| Pending queue | **no cap found up to 2,421 pending** ✅/❓ | there is no command to cancel or drain tasks, so I stopped there |
| Concurrency | 2026-12-17: **5 tasks at once**, the rest waited (~1.8 s polling gap). **2026-12-22/23: 30 tasks at once**: 20 tasks ran together with no queue, 36 enqueued together peaked at 30 overlapping while 6 waited (start spread 6.2–7.4 s), in three series ✅ | — |
| Wall time per task | **≈ 30 s** ✅ (2026-12-17: 29.3 s of awaits completed; **2026-12-22 unchanged**: last marker at 29.4 s, twice) — while `tgcloud run` now stops at ≈ 3 s | killed silently: no error, no trace |
| CPU per task | 2026-12-17: **≈ 3 s**. **2026-12-22: ≈ 1 s** ✅ (a `x += i & 3` loop of 1.7·10⁹ iterations passes, 1.85·10⁹ dies; same threshold as `run`). CPU does **not** add up across a chain: 3 chained tasks of ≈ 0.8 s each all finished | `run` shows `Terminated: CPU timer exceeded 1005ms`; a task just stops |
| Memory | 600 MiB of `Uint8Array` OK ✅ | — |
| Bot API calls | **No call-count cap, but a loop of many sequential Bot API calls can be killed silently at a random point** ✅ (2026-12-17, second batch). In isolation (sequential `getMe`, nothing else running): ≤ 20 calls 10/10 finished; 160 calls in tasks 10/10 but in `run` 2/3; 150 calls 1/4; 100-call tasks 3/10; loops planned for ≥ 400 calls finished 1/14 (13 died after 10–586 calls, 1–30 s; one of them simply hit the 30 s wall). `getMyCommands` ×600 died 3/3. Controls: `fetch` ×150 (26–28 s), `kv.get` ×1500 and `db` ×2000 survived 6/6. Burning 1.9 s of CPU first changed nothing. No error is thrown and nothing is retried; cause ❓ | silent, no trace (markers in `kv` stay at the last value) |
| `tgcloud run` itself | rate limited after hundreds of calls ✅ | `Too many requests: retry after 7` |

A task that throws leaves **no visible trace**: `tgcloud tasks` only has `pending`/`running` counters (no failure count, no log). Write progress markers to `kv` if you need to know ✅.

### No retries ✅ (measured 2026-12-17, CLI 0.3.0)

Four deployed tasks each incremented a `kv` counter and then (a) threw an `Error`, (b) was killed by wall time (12 × 5 s of `fetch`), (c) was killed by CPU (6·10⁹ loop), (d) finished normally. Each task was enqueued **once** and the counters were read again after 35 s, 2.6 min, 7 min and **71 min**: every counter stayed at **1** (the "finished" markers of (b) and (c) never appeared). So a task that throws, runs over 30 s wall or over 3 s CPU is **not retried**; it is simply gone ("at most once", as the official page says). The tasks killed in the Bot API series were not retried either (their progress markers stayed frozen at the last value for the rest of the session). Consequence: design every task so that it can be re-enqueued by something else (a schedule, the next update) and keep a `kv`/DB marker saying what is already done.

## Orphaned tasks and code changes (measured 2026-12-22)

- 8 pending tasks whose module was deleted by a plain `push` were **consumed at their time without running anything**: `pending` went from 16 to 8, no marker, no error ✅.
- 8 pending tasks whose module was deleted and re-deployed (with new code) before their time **ran the new code** ✅: tasks are looked up by name when they start.
- So: renaming or deleting a task module silently loses its pending work, and changing its code changes what pending tasks will do. Keep task input backwards compatible.

## Start latency

| Case | Measured |
|---|---|
| `delay: 0` | starts 10–56 ms after `enqueue` |
| `delay: 60` | 60.78 s after `enqueue` (≈ +0.8 s over `run_at`; resolution is about 1 s) |
| `at` = now + 5 | 5.77 s (+1.0 s over `at`) |
| `at` in the past | accepted, starts at once (35 ms); `ctx.task.run_at` is the enqueue time, not the requested `at` |
| Schedule tick | a **fixed offset per schedule name**, between 0 and 59 s after the minute: `lab_tick` +12.0 s (2026-12-17, 14 ticks); on 2026-12-22/23 other names gave +1–2 s, +15 s, +17 s, +24 s, +36 s, +37 s, +45 s and +51 s; two names re-created more than an hour later kept +15.0 s and +24.0 s. Deleting a schedule and re-creating it with the same name at another second kept +45 s, so the offset depends on the name, not on when it was created ✅. `ctx.task.run_at` is the cron minute |
| Schedule tick while other tasks run | still on time (≤ 0.13 s jitter) with 15 long tasks running ✅; a separate pool could not be shown because the task pool never filled ❓ |
| `enabled: false` | never ran ✅ |

## Cron validation (by `push`)

- **Accepted:** `* * * * *`, `*/5`, `1-5`, lists `0,30`, mixed `1,5-10/2`, `0/5`, `*/60`, `00`, `7` and `0` as Sunday, `MON`, `JAN`, `mon-fri` (lower case too), `1,7` in day-of-week, `59 23 31 12 6`.
- **Rejected with `Error: cron does not parse or never fires (field: schedules.<name>.cron)`:** `*/0`, `1-5/0`, minute 60, hour 24, day 0 or 32, month 0 or 13, weekday 8, `-1`, inverted range `5-1`, `?`, `L`, `#`, `W`, `*/5-10`, `0x5`, `1.5`, leading or trailing comma, and impossible dates (`0 0 31 2 *`, `0 0 30 2 *`, `0 0 31 4 *`).
- **Rejected for field count** (`Error: tgcloud.jsonc: "schedules.<name>.cron" must have 5 fields (minute hour day-of-month month day-of-week; UTC) — got 1: "@daily"`): `@daily`, `@hourly`, `@every 5m`, 4 fields, 6 fields (seconds). An empty cron: `… must be a cron expression, e.g. "0 6 * * *"`.
- Validation also runs when `enabled` is `false`.
- Schedule names: `lab_tick`, `bad-name`, 64 chars OK; `Bad Name`, empty and 65 chars → `Error: Invalid schedule name (field: schedules.<name>)`.
- A schedule whose task file is missing is refused **by the CLI before deploying**: `Error: tgcloud.jsonc: schedule "x" runs the task "no_such_task", but tgcloud/tasks/no_such_task.js does not exist.`

## `push`, `pull`, `fetch` and schedules

- `tgcloud push <files…>` only sends those files: schedules are **not** deployed and **not** removed. A plain `tgcloud push` also syncs `tgcloud.jsonc` schedules and deletes cloud schedules that are missing from it (`- schedule x — deleted`). `tgcloud.jsonc` itself cannot be passed as a file (`not in a deployed module directory`).
- A plain `push` also deletes cloud modules that are absent locally: `25 modules will be deleted in the cloud (absent locally).` Task modules are deleted even while tasks for them are pending.
- Schedules are only managed when `tgcloud.jsonc` has a `"schedules"` key: `{}` leaves existing ones alone, `{ "schedules": {} }` removes them all.
- `tgcloud fetch` brings `tasks/` into the snapshot and writes `.tgcloud/schedules.json`. `tgcloud pull` writes `tgcloud/tasks/*.js` too, but imports the schedules into `tgcloud.jsonc` **only if that file already exists** (`✓ tgcloud.jsonc — schedules imported (2)`); without it, `status` warns about "deployed schedules that this project does not manage" and `pull` does not create the file.

## `cache` and `kv` (measured)

Same limits for both stores:

| Item | Result |
|---|---|
| Value | JSON text up to **65,536 bytes** (65,537 fails): `LIMIT_EXCEEDED` "value is too large" `{ limit: 'value_size', max: 65536 }` |
| Key | 1–128 chars of `A-Za-z0-9_-.:/`; 129 → `LIMIT_EXCEEDED` "Key must be at most 128 chars" `{ limit: 'key_size', max: 128 }`; empty or other chars → `INVALID_REQUEST` "Key must be 1-128 chars of A-Za-z0-9 and _ - . : /" |
| ttl | 1…2,592,000 s; 2,592,001 → `LIMIT_EXCEEDED` "ttl must not exceed 30 days" `{ limit: 'ttl', max: 2592000 }`; 0 → `TypeError: kv.set: ttl must be a positive integer number of seconds` |
| `getMany` | 100 keys; 101 → `LIMIT_EXCEEDED` "Too many keys in one get" `{ limit: 'keys_per_get', max: 100 }` |
| Bad values | `null` → `TypeError: kv.set: value must not be null or undefined`; `Uint8Array` → `TypeError: kv.set: value is binary data, which is not supported; use a base64 string` |
| Latency (inside `run`) | `get`/`set`/`incr` median 1 ms (max 2–3 ms); `kv.get(…, { consistent: true })` median 2 ms |
| Write speed | 1,000 sequential `set` in 1.27 s (kv) / 1.29 s (cache) |
| Rate limit | `consistent: true` reads: 101 succeed, then `RATE_LIMITED` "Rate limit exceeded: retry after 1" `{ retry_after: 1 }`. `kv.list`: 30 calls, then the same error (a second burst a few seconds later only got 8) |
| `incr` with ttl (2026-12-22) | the ttl is set when the key is created and is **not** renewed by later `incr` calls: a 10 s anti-flood counter went 1…15 and was `null` ≈ 12 s after the first call (fixed window) ✅ |
| Concurrency (2026-12-22) | 5 tasks × 200 `incr` on one key → exactly 1,000; `compareAndSwap` loop 5 × 100 → exactly 500 (1,150 retries); `get` + `set` 5 × 200 → 289 (lost updates) ✅. See [patterns.md](patterns.md#atomic-counters-and-claims-without-transactions-measured-2026-12-22-cli-030) |
| `cache` loss in a short window (2026-12-22) | 50 keys written and read back 3 s later: 50/50 in `cache` and in `kv` (loss over hours ❓) |
| Volume | `cache` and `kv`: 800 × 60 KB (48 MB) written and deleted in each store with no error. A second run on `kv` went to ≈ 515 MiB (9,000 × 60 KB) with no `LIMIT_EXCEEDED`: the `kv_storage` ceiling was **not found** ❓ |

## Not tested

Re-measured on 2026-12-22 (same CLI 0.3.0): CPU ≈ 1 s, task wall ≈ 30 s, 30 concurrent tasks, tick offset per name (rows above). 
Handler (deployed) wall/CPU limits; `tasks.enqueue` in a deployed Mini App endpoint; the "skip the tick if the previous run is still going" rule (a task dies at 30 s, shorter than the 1-minute minimum interval); task logs (no command exists); the pending-queue ceiling beyond 2,421; the `kv_storage` ceiling beyond ≈ 515 MiB (9,000 values of 60 KB were written with no error, see [limits.md](limits.md)); the cause of the silent kills in long loops of Bot API calls ([bot-api.md](bot-api.md#silent-kills-in-loops-of-bot-api-calls-important)).
