# Round 1 — The start (version 1)

**Date:** 4 December 2026
**Who:** OxCode and Claude Code

This is the first test. We did not know how good either agent was.

| Agent | Bugs found | Out of |
|---|---|---|
| OxCode | 27 | 250 |
| Claude Code | **47** | 250 |

Claude won this round. OxCode found less than 60% of what Claude found.

## Why did OxCode lose?

Two reasons:

1. **OxCode stopped reading too early.** It read only about 65 files out of 1,575.
   Each time it finished a file, it waited for a message telling it which files to read next.
   That message listed 40 file names at once. The agent could not act on a list that long,
   so it stopped.

2. **It had no rule for the most common bug type.**
   Most planted bugs are one small character change, like `&&` instead of `||`.
   The code still compiles, and the tests may still pass.
   OxCode's static scan had nothing that looked for this.

## What we learned (the big lesson)

> The agent is not lazy. It just does not know what to read next.

Rounds 2 and 3 are built on this one lesson.

## Files in this folder

- `oxcode04_12_26v1.md` — full OxCode report
- `claude04_12_26v1.md` — full Claude Code report

← Back to [STATUS.md](../../STATUS.md) · Next: [Round 2](../round-2/README.md)
