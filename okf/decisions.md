---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no dependencies, no build. Updates come from raw `main` via `@updateURL`.
- Use GitHub's own unfollow form endpoint and token, not simulated clicks.
- Dry run first, one confirm, then act. Scan never unfollows.
- Small concurrency (3) plus jitter and retry keep load low and avoid 429.
- Hard cap 500 per run limits damage; there is no undo.
- Install steps live in the shared install guide; link it, do not copy.
