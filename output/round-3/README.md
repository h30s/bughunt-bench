# Round 3 — Read like a reviewer (version 3)

**Date:** 5 December 2026
**Who:** OxCode only

| Agent | Bugs found | Out of |
|---|---|---|
| OxCode | **about 110** | 250 |

This is more than twice Claude's Round 1 result. The run wrote 72 findings
(it later took back one of them, so 71 stay).

## What changed

1. **The test file is the rulebook.** A test says what the code *must* do. If the test
   says "Tab moves focus" and the code does nothing on Tab, that is a bug.
   In Round 3, OxCode read test files and READMEs and compared them with the code.
   This found several real bugs that reading code alone missed. Example: Dragon support.
   Its README, its test file and its comment all say the message listener must be
   attached. The code did the opposite, and nothing worked.

2. **New rules for "the code agrees with itself, but is still wrong".**
   Example: a message handler that returns for its *own* page and handles every other
   page. The comment never says which is right. The old rules could not see it.
   New rules check what the names mean: an "origin" check must *accept* its own origin.

3. **Better folder choice.** It reads big unread files first, not small config files.

4. **It reports less noise.** Only a bug it can point to a line for gets written down.

## What round 3 still missed

- The core `lexical` package: about 100 bugs sit there.
- The playground helpers: about 14 bugs.
- `ClipboardImportExtension`: 7 bugs.

## One honest problem

The run hit its 400-step limit. After about step 50 it repeated "final report" many
times instead of opening more files. Half of the run was wasted. Fixing this is the
next job.

## File in this folder

- `OxCode_v3.md` — full report (72 findings, about 8,600 lines)

← Previous: [Round 2](../round-2/README.md) · [STATUS.md](../../STATUS.md)
