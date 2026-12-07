---
type: Reference
description: Commands to check and run the userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```bash
node --check gh-bulk-unfollow.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

## Copies match

```bash
cmp gh-bulk-unfollow.user.js gh-bulk-unfollow-userscript.user.js && echo SAME
```

Healthy output (verified 2026-12-07): `SAME`.

## Run

No CLI. Install the file in a userscript manager, open github.com signed in, press Alt+Shift+F. Test with a cap of 5 first.
