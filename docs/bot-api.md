# The Bot API from Serverless

`import { api } from 'sdk'`, then `await api.<method>({ snake_case_params })`. The `{ ok, result }` envelope is unwrapped; failures throw `BotApiError` with `.code`, `.description`, `.method`, `.parameters`. **Any** Bot API method works, including brand-new ones, because `api` is a proxy.

## Verified details

- New methods with no SDK helper work as-is, e.g. **Rich Messages**:
  ```js
  await api.sendRichMessage({ chat_id, rich_message: { html: '<h3>Title</h3><p>Text</p>' } });
  await api.editMessageText({ chat_id, message_id, rich_message: { html } });   // edit a rich message
  ```
  Full reference, limits, gotchas and a fallback pattern: [rich-messages.md](rich-messages.md).
  Buttons can live inside the HTML (`<tg-button-row><tg-button type="callback_data" data="x">OK</tg-button></tg-button-row>`) or in `reply_markup`. Keep a fallback to classic `sendMessage` with `parse_mode: 'HTML'`: if rich fails for a user/client, retry one level simpler. Spec: <https://core.telegram.org/bots/api/rich-messages.md>.
  In rich HTML, use `<br>` for line breaks inside `<blockquote>` and `<details>`; classic HTML does **not** accept `<br>` (use `\n`).
- `copyMessage` returns `{ message_id }`; `copyMessages` / `forwardMessages` return arrays; `forwardMessage` returns a `Message`. Keep the new IDs if you will need to edit the copies later.
- `copyMessage` accepts `caption` + `caption_entities` to **replace** a media caption while copying. A text message cannot be "copied with changes": send it again with `sendMessage({ text, entities })`.
- Entity offsets are in **UTF-16 code units** — exactly JavaScript's `string.length`, so shifting entities after prepending text is just `offset + prefix.length`, even with emoji.
- Errors you will meet: `400 chat not found` (fake IDs in tests), `403` (user blocked the bot), `message to edit not found`, `message is not modified` (harmless), `message thread not found` (forum topic deleted).
- `getMe` works; cache the result in the database (it never changes).
- Setting the profile from code works: `setMyName`, `setMyDescription`, `setMyShortDescription`, `setMyCommands` (with scopes), `setChatMenuButton` (with or without `chat_id`). Do it once per version (store a "setup done for vX" flag), not on every update.
- `request_chat` keyboard buttons can ask Telegram to add the bot as admin with specific rights (`bot_administrator_rights`): the user picks a channel/group and you receive `chat_shared` **and** a `my_chat_member` update.
- Before trusting "the user who added the bot", verify with `getChatMember(chat, user)` that they are `administrator`/`creator`.

## Webhook

The platform manages the webhook. `allowed_updates` = the handler files you deployed. If someone sets a webhook with the bot token, `tgcloud webhook` shows it out of sync; `tgcloud webhook sync` fixes it.

## Reading the bot's state from inside a handler

- `api.getMe()`, `api.getChatMenuButton({})` and `api.getMyCommands({})` work through the `api` proxy.
- **`api.getWebhookInfo()` is restricted** ("Method getWebhookInfo is restricted"): the cloud owns the webhook. Use the CLI instead: `tgcloud webhook` prints the webhook URL, the allowed updates, the **pending update count** and whether it is in sync with the deployed handlers.


## Which methods exist, which are blocked (measured 2026-12-17, CLI 0.3.0)

✅ Every call below was made through `tgcloud run` with a fictional chat (`chat_id: 1`) or fake IDs, on the throw-away test bot. "Chat not found" means the method exists and was parsed; the platform did not stop it.

| Result | Methods |
|---|---|
| **Works** (real answer) | `getMe`, `getMyCommands`, `getMyName`, `getMyDefaultAdministratorRights`, `getForumTopicIconStickers`, `getAvailableGifts`, `getStarTransactions` (`{ transactions: [] }`), `createInvoiceLink` (Stars, `currency: 'XTR'`; needs no chat: returns a `https://t.me/$…` link) |
| `400 Bad Request: chat not found` (exists; needs a real chat) | `sendMessage`, `sendPhoto`, `sendDocument`, `sendMediaGroup`, `sendVideo`, `sendAudio`, `sendVoice`, `sendSticker`, `sendLocation`, `sendDice`, `sendPoll`, `sendInvoice`, `sendRichMessage`, `sendChatAction`, `editMessageText`, `deleteMessage`, `setMessageReaction`, `forwardMessage`, `copyMessage`, `pinChatMessage`, `getChat`, `getChatMember`, `getChatMemberCount`, `banChatMember`, `unbanChatMember`, `restrictChatMember`, `createForumTopic`, `leaveChat`, `setChatTitle`, `exportChatInviteLink`, `setMyCommands` (with `scope: { type: 'chat', chat_id }`) |
| Other `400` (exists; needs real IDs) | `answerCallbackQuery` and `answerPreCheckoutQuery`: `query is too old and response timeout expired or query ID is invalid`; `answerInlineQuery`: `USER_BOT_INVALID` (fake `inline_query_id`); `answerShippingQuery`: `there must be at least one shipping option`; `getFile`: `invalid file_id`; `getUserProfilePhotos`: `user not found`; `getBusinessConnection`: `business connection not found` |
| **Blocked: `403 Method X is restricted`** | `getUpdates`, `setWebhook`, `getWebhookInfo` (the cloud owns the webhook). Not tried on purpose: `deleteWebhook`, `logOut`, `close` |
| Unknown method | `404 Not Found` (e.g. `api.labNoSuchMethod()`); the `api` proxy forwards any name, so a typo only fails at run time |

Errors arrive as `BotApiError` with `.code` and `.description` (e.g. `400` and `Bad Request: chat not found`). A single fixed 50-method sequence in one `run` ended with `HTTP 500` (the silent-kill hazard below); run such probes in groups of ~10.

Update types a handler file can be named after (`.tgcloud/capabilities.json`, `allowed_names`): all 23 classic ones (`message`, `edited_message`, `channel_post`, `edited_channel_post`, `business_connection`, `business_message`, `edited_business_message`, `deleted_business_messages`, `message_reaction`, `message_reaction_count`, `inline_query`, `chosen_inline_result`, `callback_query`, `shipping_query`, `pre_checkout_query`, `purchased_paid_media`, `poll`, `poll_answer`, `my_chat_member`, `chat_member`, `chat_join_request`, `chat_boost`, `removed_chat_boost`) plus `stopped_message_generation`, `widget_query`, `shared_widget_query`, `guest_message`, `subscription` and `managed_bot`. No classic update type is missing from that list (compared with the Bot API list known when this was written ❓).

## Real test chats (2026-12-22)

✅ Measured with `tgcloud run` against **a test channel** and **a test group (a forum)** where the bot is an administrator. Always read the bot's rights first (`getMe` → `getChatMember(chat, me.id)`); do not assume them.

| Action | Result |
|---|---|
| Channel: `sendMessage` (HTML), `editMessageText`, `editMessageReplyMarkup`, `pinChatMessage` / `unpinChatMessage`, `sendPoll` + `stopPoll`, `deleteMessage` / `deleteMessages`, `copyMessage` to the group (returns `{ message_id }`), `forwardMessage` (returns the `Message` with `forward_origin`) | all worked; channel messages carry `sender_chat` and `author_signature` |
| `setMessageReaction` by the bot on its own channel post | returns `true` even with `available_reactions: []` (whether it shows in clients ❓) |
| Group: message with inline buttons re-edited with a tally; `sendPoll` `type: 'quiz'` (with `explanation`) + `stopPoll` (returns the counts); pin/unpin; delete | worked. Deleting twice → `400 Bad Request: message to delete not found` |
| `createForumTopic` without the **Manage topics** right | `400 Bad Request: not enough rights to create a topic`; a message to a missing topic → `400 Bad Request: message thread not found` |
| Sending speed | each `sendMessage` 155–290 ms (one 1,306 ms); **about 5–10 sequential sends fit in one 3 s `run`**; 49 channel messages over a few minutes gave no 429 |
| Formatted dates | `<tg-time unix="1797980000" format="wDT">…</tg-time>` (HTML) / `![…](tg://time?unix=…&format=…)` (MarkdownV2) accepted; the message returns a `date_time` entity with `unix_time` and `date_time_format`; format grammar `r` or `w?[dD]?[tT]?`; bad format → `400 Bad Request: can't parse entities: Invalid date format used` |
| `sendDocument` with a URL (Telegram downloads it) | 5 MiB and 20 MiB (20,971,520 B) arrived; 50 and 100 MiB → `400 Bad Request: failed to get HTTP URL content`. Several hosts failed even for 1–10 MB files with the same error (one plain-HTTP host: `wrong type of the web page content`), so a failure does not always mean "too big" |
| Download (two `Range` requests, ≈ 1.4 s) then upload a 40,761,958-byte file from memory with `InputFile` | arrived intact (`file_size` matches). The `run` was killed at 3 s **after** the upload started and the file still arrived: a kill does not cancel a request already sent |
| `sendPhoto` with an 11,042,508-byte PNG | `400 Bad Request: file of size 11042508 bytes is too big for a photo; the maximum size is 10485760 bytes` (a 1 MB PNG is accepted) |
| Channel statistics | `getChatMemberCount` works; `getChat` and messages have no views or reaction counts; `getMessageStatistics` → `404 Not Found` |

Not possible without a person: incoming updates (`message`, `channel_post`, `callback_query`, `poll_answer`, `chat_join_request`, `inline_query`, reactions), restricting or banning a real member, and therefore the CPU/wall limits of **deployed** handlers ❓.

### Stars invoices (2026-12-22)

`createInvoiceLink` with `currency: 'XTR'` and no (or empty) `provider_token` returns a `https://t.me/$…` link ✅; **two price items → `400 Bad Request: STARS_INVOICE_INVALID`** (Stars invoices take exactly one price) ✅; `refundStarPayment` with invented data → `400 Bad Request: CHARGE_ID_EMPTY`; `answerPreCheckoutQuery` with an invented id → `query is too old and response timeout expired or query ID is invalid`. A real payment was not made ❓.

## Sending files and the bandwidth quota

✅ Measured 2026-12-17 with `api.sendDocument({ chat_id: 1, document: new InputFile(bytes, …) })` (bytes in memory, fictional chat; `chat not found` therefore means the size checks passed; a 49 MiB call took ≈ 0.9 s, which suggests the bytes are sent before the chat is checked ❓):

| Size (one file) | Result |
|---|---|
| 5, 11, 40, 49, 49.9, 49.99 MiB (11 MiB also as `sendPhoto`) | reaches Telegram: `400 chat not found` (no 10 MB photo error appears before the chat check) |
| exactly 50 MiB | `413 Request Entity Too Large` (from Telegram, 0.4 s) |
| 49.998–49.999 MiB | `Upload: bytes limit exceeded` (13–16 ms, refused inside the platform) |
| 50 MiB + 1 byte, 51 MiB | `Upload: offset/size out of bounds` (≈ 0.4 s) |
| after ~230–290 MiB sent within a few minutes | `botapi: upload bandwidth limit exceeded` (≈ 0.3 s). A 1 MiB upload still passes; **the quota refills: 12 minutes later 1 + 40 + 40 MiB passed** |
| a 7th file of 40 MiB in the same invocation (after six) | `Upload: bytes limit exceeded` in 10 ms (❓ whether this is a per-invocation total of ≈ 256 MiB) |

Practical limit for a bot: one file **≤ 49.9 MiB**, and a few hundred MiB per quarter-hour at most. A real chat was **not** used: whether `sendDocument` with a URL string makes Telegram download it is still ❓.

## Silent kills in loops of Bot API calls (important)

✅ A sequence of many sequential `api.*` calls (`getMe`, `getMyCommands`) can be **killed silently at a random point**: no exception is thrown, a task leaves no trace and `tgcloud run` ends with `Invalid response from server (not JSON). HTTP 500`. Survival measured in isolation: ≤ 20 calls 10/10, 160 calls mostly (tasks 10/10, `run` 2/3, another series 1/4), 100-call tasks 3/10, loops of ≥ 400 calls 1/14. The same loop with `fetch` (150 requests, 28 s), `kv.get` (1,500) or `db` queries (2,000) survived 6/6, a CPU burn beforehand changed nothing, and progress markers in `kv` (every call or every 10) show the kill lands anywhere between the 10th and the 586th call. Cause ❓ (not the 3 s CPU limit, not the 30 s wall, not Bot API errors: none was thrown). Rules until proven otherwise: keep Bot API calls per invocation small (a handful is the normal case), write a progress marker before each batch, make each step idempotent and resumable, and never assume a task that sends N messages finished.

**2026-12-22 (broadcast test):** chained tasks sending ≤ 20 `sendMessage` each (to fake chats, all `chat not found`) still died silently in the middle of a link in 3 of 4 chains, although each link lasted only ≈ 8 s and no 429 appeared ✅. Even 20 calls per run is not safe: persist progress after **every** call. See [patterns.md](patterns.md#broadcast-that-survives-silent-kills).
