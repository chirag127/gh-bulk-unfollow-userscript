---
type: Reference
description: How the single-file userscript scans and unfollows.
tags: [userscript, github, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `gh-bulk-unfollow.user.js`, `@grant none`, `@noframes`, matches `https://github.com/*`.

- `me()` reads `meta[name="user-login"]`; throws if not signed in.
- `listFollowing()` fetches `/<you>?page=N&tab=following` up to `MAX_PAGES` (80). It stops when a page adds no new logins.
- `parseFollowing()` uses `DOMParser`. It reads each `form[action$='/unfollow']` and its `authenticity_token`. Fallback: user hovercard links with the page token.
- `unfollow()` POSTs form body `authenticity_token` to `/users/<login>/unfollow`. One retry: 429/5xx after a 2.2 s wait; any other first-attempt error (network error, other non-OK status such as 403, or "session lost") after 0.9 s. A redirect to `/login` means "session lost".
- `runQueue()` runs workers (`concurrency`, default 3, clamped to 1-5, UI field "Parallel workers") with 150-400 ms jitter.
- Queue rules: whitelist rows are unselected; rows beyond `cap` are marked "over cap". `HARD_CAP` is 500.
- Settings: `localStorage` key `ghbu.settings.v1`.
- Shortcut Alt+Shift+F toggles the panel, ignored while typing.
- A `setInterval` watches `location.href` and re-mounts the panel after SPA navigation.
- `skipMutual` exists only in defaults (line 26); nothing in the UI or logic reads it, so it is unused.
