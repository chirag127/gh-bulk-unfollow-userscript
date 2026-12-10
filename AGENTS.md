# gh-bulk-unfollow

Single-file product. `gh-bulk-unfollow.user.js` at the repo root **is** the product. No build, no deps, plain IIFE, `@grant none`.

## Endpoints actually used

- `GET https://github.com/<you>?page=N&tab=following` - HTML list, parsed with `DOMParser`.
- `POST https://github.com/users/<login>/unfollow` - form body `authenticity_token=`, taken from the same page's unfollow form.

GitHub auth: the page `authenticity_token` from the unfollow form.

## Rules

- One file, zero dependencies, no build step. Bump `@version` and keep `@updateURL` / `@downloadURL` on raw `main`.
- Read the following list and its form tokens from GitHub HTML; use the unfollow endpoint rather than simulating button clicks.
- Dry run first, exactly one confirm, then execute. Never delete or unfollow on scan.
- 3 concurrent workers, 150-400 ms jitter, live per-row status, pause and stop always available.
- Never handle a shortcut while focus is in an input, textarea or contenteditable.
- Survive SPA navigation: the panel re-mounts on a URL change and keeps its state.
- `@noframes`; the panel is draggable, resizable and collapsible to a chip.

## Test with sctl

Install the reviewed artifact through the normal approval flow when separately authorized.

```bash
sctl page goto "<a matching page>"
# press the panel shortcut, run a scan, check the dry-run table
sctl debug console --level error
```

Verify on a throwaway slice first: a narrow date range, one page of results, or a 5-item cap. Then widen.

## Install docs

Shared guide: https://github.com/chirag127/userscript-install-guide - link it, never duplicate install steps.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check gh-bulk-unfollow.user.js` from this repository. This checks syntax, not installed or live-site behavior.
