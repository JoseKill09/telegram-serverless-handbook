# Patterns that work

Tested in real bots in production on Telegram Serverless (CLI 0.2.0, published 2026-10-06; tested in November 2026). Sections marked with a date were measured later with CLI 0.3.0. For a bot-by-bot porting table see [porting-existing-bots.md](porting-existing-bots.md).

## Multi-user bots (each user has a private space)

- Every table that holds user data gets a `tenant_id` (the Telegram user ID) and an index on it.
- **All authorization lives in one module** (e.g. `lib/actions.js`) used by both handlers and endpoints: `ownRule(uid, id)`, `ownChat(uid, id)`… throw a typed error when the resource is not theirs. The Mini App only *hides* buttons; the server decides.
- When a user adds the bot to a channel/group, assign the chat to them **only after** checking `getChatMember(chat, user)` is `administrator`/`creator`. If the chat already belongs to someone who is still admin, refuse.
- A fixed bot owner: a constant `OWNER_ID` (there is no `.env` on Serverless) plus settings in the database for everything else (open sign-ups, limits, blocked users).

## Testing without breaking real data

- `tgcloud run` hits the real database and Bot API. Use **fake IDs** (`111111`, `222222`) as users and chats.
- Seed fixtures with a **temporary endpoint** (`endpoints/tmpSeed.js`), run it with `tgcloud run endpoints/tmpSeed '{}'`, and delete the file before the next `push`. Clean only the rows of your fake IDs; never empty tables of a live bot.
- If your code messages the owner, swap `OWNER_ID` for a fake value during tests and restore it before deploying.
- Test isolation between users explicitly: user B must not see or modify user A's data.

## Housekeeping and "later" work

- Since CLI 0.3.0 there are real [background tasks and cron schedules](tasks.md): a schedule such as `"0 3 * * *"` (UTC, 5 fields) can run housekeeping, and `tasks.enqueue(name, input, { delay })` covers reminders up to 24 h ahead (longer reminders: re-enqueue from a daily schedule). Keep each task under ≈ 30 s wall / ≈ 1 s CPU (since 2026-12-22) and the input under 32 KB.
- On older CLIs, housekeeping runs **opportunistically**: e.g. `if (Math.random() < 0.05) await housekeeping()` at the end of a frequent handler.
- Time-window rules (only between 22:00 and 08:00, weekdays…) are evaluated when the update arrives, using the user's time zone with `Intl.DateTimeFormat(…, { timeZone })`.

## Atomic counters and claims without transactions (measured 2026-12-22, CLI 0.3.0)

Five tasks running at the same time on one key ✅:

| Pattern | Result of 5 × 200 (or 5 × 100) operations |
|---|---|
| `kv.incr` / `cache.incr` | exactly 1,000 |
| `kv.get` then `kv.set` | **289 of 1,000** (71 % of updates lost); `cache` the same (281) |
| `kv.compareAndSwap` in a retry loop | exactly 500, with 1,150 retries (≈ 2.3 per operation) |

Use `incr` for counters, `add` for "only once" (`if (!await kv.add('done:'+id, 1)) return`), and a `compareAndSwap` loop for anything else. In SQL use `insert … onConflictDoNothing().returning()` or `update … where status = 'pending' returning()` and check the returned length.

## Broadcast that survives silent kills

Measured 2026-12-22 against fake chats: one chain of tasks sends ≈ 150 messages/min (≈ 0.4 s per `sendMessage`), three chains ≈ 450/min, and **3 of 4 chains died silently in the middle of a 20-call link** ✅ (see [bot-api.md](bot-api.md#silent-kills-in-loops-of-bot-api-calls-important)). A broadcast therefore needs:

1. A per-recipient "sent" marker (`kv.add('bc:<id>:<user>', 1)` before sending, or a status column), so a restarted link never sends twice.
2. The cursor saved **after each send**, not after each link.
3. Each link enqueues the next one **first** (as early as possible), then sends at most ~15–20 messages.
4. A watchdog schedule (every minute) that looks at the cursor's last update time and re-enqueues the chain if it has not moved for 2 minutes.
5. On `BotApiError` 429, re-enqueue with `delay: e.parameters.retry_after` (no 429 was seen in these tests, so the real rates are not known ❓).

## Polling an outside service instead of a webhook

There is no inbound HTTP (see [cannot-do.md](cannot-do.md)). Poll from a schedule and keep it cheap with conditional requests: store the `ETag` / `Last-Modified` of the last answer in `kv` and send `If-None-Match` / `If-Modified-Since`; a `304` has no body and costs no Bot API call. Verified 2026-12-22 against a public API (200 → 304 with both headers) and an Atom feed (`ETag` only) ✅.

## Conversations in a private chat

- Keep a `states` table (`user_id` primary key, `kind`, `data` JSON, the menu `message_id`). A button sets the state ("waiting for a name"); the next text message consumes it.
- Any button press clears the pending state (so a stale state never captures unrelated text).
- Edit the menu message in place (`editMessageText`) instead of sending new messages.

## Channel → forum topics (forwarding bots)

- Albums arrive as **separate updates**, one per item, possibly concurrently. Decide once per `media_group_id` with an atomic insert (`onConflictDoNothing().returning()`): the first item decides, the others follow its decision.
- Duplicates (two channels posting the same thing): fingerprint posts by the largest `file_unique_id` of their media or by a hash of the normalized text, and skip if the same fingerprint reached the same topic in the last 24 h.
- To propagate edits (`edited_channel_post`), store the **destination message IDs** of each copy; forwarded messages cannot be edited, copies can (`editMessageText` / `editMessageCaption`).

## Text matching for rules

- Accent/case-insensitive: `s.normalize('NFD').replace(/\p{M}/gu, '').toLowerCase()`.
- Whole words with Unicode: `new RegExp(\`(?<![\\p{L}\\p{N}_])${escaped}(?![\\p{L}\\p{N}_])\`, 'u')`.
- User-supplied regexes: cap their length and reject nested quantifiers like `(a+)+` before compiling (catastrophic backtracking would block your handler).

## Rich Messages with fallback

Try `sendRichMessage` with embedded buttons → rich with `reply_markup` → classic HTML. When a level fails and the next one works, remember it for an hour (in the database) to avoid repeating the failure.

## Moving a project to another bot

Code moves; data doesn't (one database per bot). Steps: new access token, update any hard-coded `app<id>` URLs, deploy into a folder **without** the old `.tgcloud/` (or with a fresh `fetch`), `migrate`, then re-run your one-time setup (`setMyCommands`, menu button…). Users re-create their data or use your export/import.
