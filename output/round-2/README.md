# Round 2 — Read more (version 2)

**Date:** 4–5 December 2026
**Who:** OxCode only

| Agent | Bugs found | Out of |
|---|---|---|
| OxCode | **53** | 250 |

OxCode now beats Claude's Round 1 result of 47. But it still read only 168 of 1,575 files.

## What changed

1. **Read one folder at a time.** Instead of a list of 40 file names, the agent now gets
   one folder per turn. That is a plan it can follow.

2. **Find bugs by comparing the comment and the code.** Many bugs are one character:
   `>` instead of `>=`, `&&` instead of `||`, a loop that stops one item too early.
   The comment above still says the right thing. OxCode now reads the comment, reads
   the line under it, and flags the line that does not match.

3. **Check the same bug everywhere.** If one place has the bug, other places copied from
   it usually have it too. OxCode now reports the whole group.

4. **Quieter scan.** Before, the static scan gave 69 fake "password" warnings and 35
   useless ones. Those hid the real bugs. Now it only shows real ones.

## What round 2 still missed

- The core `lexical` package: number sets, text merging, keyboard shortcuts, commands.
  OxCode never opened these files.
- Test files and READMEs. These say what the code *should* do. Reading them finds bugs
  that reading code alone misses.

That gap led to Round 3.

## File in this folder

- `oxcode_v2.md` — full report (53 bugs, more than 1,800 lines)

← Previous: [Round 1](../round-1/README.md) · [STATUS.md](../../STATUS.md) · Next: [Round 3](../round-3/README.md)
