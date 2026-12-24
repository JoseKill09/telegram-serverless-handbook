# Mini Apps on Serverless

Official: <https://core.telegram.org/bots/serverless.md#mini-app-front-end> and <https://core.telegram.org/bots/webapps.md> (*Serverless*).

## Hosting

- `tgcloud.jsonc` → `"static": { "source": "<built folder>" }`. The site is served at `https://app<id>.tgcloud.ai/` (printed by `push`).
- `push` uploads the folder **as it is**: build first. A framework-free Mini App (plain HTML/CSS/JS) needs no build at all — ideal for AI-generated projects.
- Useful config (verified):
  ```jsonc
  { "static": { "source": "webapp",
      "headers": [ { "path": "/", "set": { "Cache-Control": "no-store" } },
                   { "path": "/index.html", "set": { "Cache-Control": "no-store" } } ] } }
  ```
  Telegram's WebView caches aggressively: serve `index.html` with `no-store` and add `?v=N` to your CSS/JS URLs when they change (or use hashed file names + `"immutable"`).
- `.svg` files are served as `image/svg+xml` (verified).
- `/api/` is reserved for endpoints. Don't add `X-Frame-Options` (Telegram Web uses an iframe).

## Calling endpoints

```js
Telegram.WebApp.Serverless.call('getState', { page: 1 }, (err, result) => {
  if (err) { /* err.message, err.type ('ENDPOINT_ERROR', 'UNAUTHORIZED'…), err.status, err.parameters */ return; }
  render(result);
});
```

- The platform verifies `initData`; your endpoint gets `ctx.initData.user`. No login to build.
- `throw new EndpointError('Text for the user', { code: 'X' })` → the client receives `err.type === 'ENDPOINT_ERROR'`, `err.message`, `err.parameters`. Any other exception becomes a generic error (details only in logs).
- `err.status === 0` means the request did not complete (network): retry with backoff and show "Reconnecting…".
- Return the new state from mutating endpoints so the UI can re-render without a second call. Skip expensive parts (statistics) in those responses.

## Practical notes

- Opened in a normal browser (not from Telegram), `Telegram.WebApp.initData` is empty, so endpoint calls cannot be authorized (the docs say they are rejected with `UNAUTHORIZED`). Check `initData` at start-up and show a friendly "open it from the bot" message.
- `Intl.DateTimeFormat().resolvedOptions().timeZone` gives the device time zone: a nice default for per-user time zone settings.
- Set the menu button from the bot (`setChatMenuButton` with `web_app: { url }`) instead of asking users to configure BotFather. Without `chat_id` it becomes the default for everyone. `getChatMenuButton({})` may still return the old value for a few seconds after a change, and `type: 'default'` is reported back as `type: 'commands'`.
- After a deploy with no Mini App file changes, `push` does **not** print the `Static:` URL; the URL is always `https://app<id>.tgcloud.ai/`.

## What the hosting actually sends (measured 2026-12-22)

✅ `curl` against a test bot's `https://app<id>.tgcloud.ai/`:

- Static files: served by nginx over HTTP/2 with `x-robots-tag: noindex`, `referrer-policy: no-referrer`, `x-content-type-options: nosniff`, `strict-transport-security`; **no `Content-Security-Policy` and no `X-Frame-Options`**, so the page itself may load scripts and call any host that allows CORS (the browser's rules apply, not the platform's). Default `cache-control` for JS is `public, max-age=0, must-revalidate`; a missing file → 404.
- `http://app<id>.tgcloud.ai/` redirects (301) to `https://tgcloud.ai/`, **not** to the app: always link the `https://` URL.
- `/api/<name>`: `GET` → 405; `POST` without valid `initData` → `401 {"ok":false,"description":"Unauthorized","error_code":401,"error_type":"UNAUTHORIZED"}`, also for endpoint names that do not exist (authorization is checked first) and for a forged `Authorization: TMA …` header; a CORS preflight (`OPTIONS`) → **501** and no `Access-Control-*` headers. So endpoints can only be called by a page served from the same origin inside Telegram.
- 🔎 `telegram-web-app.js` implements `Telegram.WebApp.Serverless.call(name, input, cb)` as `fetch('/api/' + name, { method: 'POST', headers: { Authorization: 'TMA ' + btoa(initData), 'Content-Type': 'application/json' }, body: JSON.stringify(input), credentials: 'omit' })`, and unwraps `{ ok, result }` / `{ ok: false, description, error_code, error_type, parameters }`. The relative URL is why a Mini App hosted elsewhere cannot use it.
- An endpoint result of 2 MiB or more fails under `tgcloud run` (`Max serialized size reached`); 2,000 KB passed. Paginate. (The deployed limit was not measurable ❓.)
