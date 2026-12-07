> Maintained in [chirag127/gh-bulk-unfollow-userscript](https://github.com/chirag127/gh-bulk-unfollow-userscript). [Install](https://raw.githubusercontent.com/chirag127/gh-bulk-unfollow-userscript/main/gh-bulk-unfollow.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# GitHub Bulk Unfollow

Review everyone you follow on GitHub, then unfollow in bulk with a cap and whitelist.

## What it does

Reads your following pages, builds a dry-run queue with a whitelist and hard cap, then POSTs GitHub's own unfollow form with the page `authenticity_token`.

## Install

Read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** once (ScriptCat / Tampermonkey setup), then install:

**[Install gh-bulk-unfollow.user.js](https://raw.githubusercontent.com/chirag127/gh-bulk-unfollow-userscript/main/gh-bulk-unfollow.user.js)**

## Use

1. Open github.com signed in; the panel appears at the top right. **Alt+Shift+F** hides or shows it.
2. Set the cap and whitelist, then press **Scan following**.
3. Review the queue, untick anyone to keep, then press **Unfollow N** once to confirm.
4. Watch the per-login status column; **Pause** / **Stop** work mid-run.

Everything runs in a floating panel: drag it by the header, resize from the corner, collapse it to a chip. The dry run always comes first; exactly one confirm starts the work.

## Limits

- Following pages are parsed from HTML (`?tab=following`), 80 pages maximum.
- Unfollow is a form POST to `/users/<login>/unfollow` with the page `authenticity_token`; a stale token needs a page reload.
- Hard cap of 500 per run.
- No undo - re-following is manual and some accounts will not follow back.

## Risk note

Unfollowing is immediate. A bad token can fail partway through; the log marks every failure so nothing fails silently.

The script acts with your own signed-in session against your own account. It is not an anti-bot bypass - it uses the same endpoints the site's own page uses.

## Test

No build and no test suite. Syntax check: `node --check gh-bulk-unfollow.user.js` (prints nothing on success). Then test in a browser on a small cap (for example 5).

## Configuration

Settings live in `localStorage` key `ghbu.settings.v1`: `cap` (default 50, hard limit 500), `concurrency` (default 3, range 1-5, the "Parallel workers" field) and `whitelist`.

## Project layout

- `gh-bulk-unfollow.user.js` - the product.
- `gh-bulk-unfollow-userscript.user.js` - identical copy.
- `AGENTS.md` - agent rules. `okf/` - knowledge bundle.

## Documentation

See the [migration documentation](https://github.com/chirag127/userscripts/blob/main/docs/migration.md) for source provenance, installation migration, and verification commands.

## License

[MIT](LICENSE) (c) 2026 chirag127
