# Status — where we are

Last updated: 5 December 2026

We want OxCode to be the best bug finder. This page shows where we started,
what we changed, and where we are now. It is short. Details are in `progress/`.

---

## The scoreboard

The test repo has **250 bugs** planted in it. One prompt. No internet.

| Round | Who | Bugs found | Files read | Result |
|---|---|---|---|---|
| 1 | Claude Code | **47** / 250 | — | best result |
| 1 | OxCode | 27 / 250 | 65 / 1575 | oxcode was losing |
| 2 | OxCode | **53** / 250 | 168 / 1575 | oxcode now wins |
| 3 | OxCode | **~110** / 250 | 168 / 1575 | more than 2x Claude |

> **Version words:** "version 2" means the second run (`round-2`), not a software release.
> Same for version 3.

**How we score:** we take each finding in the report, look up its `file:line` in the
planted-bug list, and see if a real planted bug is there. A finding counts once, even
if the agent repeats it.

---

## What changed, round by round

### Round 1 → 2: it read too few files

**Problem.** After reading a file, OxCode was sent a list of up to 40 file names to read
next. A list that long is not a plan. The agent stopped reading.

**Fix.**
- Send **one folder per turn**, biggest unread folder first.
- Skip type files (`.d.ts`) and folders that only hold them.
- Tell the agent how much is left, and when a folder is the last one.

**Also in round 2 (new tools):**
- **Comment vs code check.** Flag a line when its own comment says otherwise
  (`>` under "at least", `&&` where the text says "or", a loop that skips the last item).
- **Look for the family.** If one place has a bug, look for the same shape everywhere.
- **Check callers.** Compare each call with its definition (missing argument, wrong key).
- **Cleaner scan.** Only real secrets and real dynamic `RegExp` are reported.

**Result:** 27 → 53 bugs, and 65 → 168 files read.

### Round 2 → 3: it only believed the code

**Problem.** Some bugs are one character that makes the code disagree with *another
file*, not with itself. Example: Dragon's README and test both say "attach the message
listener". The code attaches it only when a listener already exists. Nothing works.
Reading the code alone, this looks like a design choice.

**Fix.**
- **Read tests and docs as a rulebook.** The test says what must happen. Compare it with
  the code.
- **New rules about meaning.** An "origin" check must accept its own origin. A walk that
  steps back must land on the *last* child. A range that ends at start + length must use
  `+`.
- **Read big files whole.** Small config files are clean. Big logic files hold the bugs.

**Result:** 53 → ~110 bugs. Same number of files read. Better reading.

---

## Where the bugs were found

| Area | Bugs planted | Caught in round 3 |
|---|---|---|
| Accessibility (`lexical-a11y`) | 8 | all 8 |
| History | 9 | all 9 |
| Range selection | 9 | 9 |
| Auto-link (`LexicalAutoLinkExtension`) | 13 | about 10 |
| Hashtag | 5 | most |
| Caret from point | 4 | 4 |
| Dragon | 4 | 3 |
| List helpers (`lexical-list/utils.ts`) | 5 | most |
| Core `lexical` package | ~100 | very few |
| Playground helpers | ~14 | none |
| `ClipboardImportExtension` | 7 | none |

"Most" means the agent found the bug, but its `file:line` or its wording differs from
the list, so we do not count it in the exact score.

---

## What is still not done

| # | Problem | Why it matters |
|---|---|---|
| 1 | The run hits its 400-step limit and then repeats "final report" | Half the run is wasted, so fewer files are read |
| 2 | The core `lexical` package is barely opened | About 100 planted bugs sit there |
| 3 | Two Tab-key bugs in the accessibility file are not caught | Known gap, no rule yet |

---

## Timeline of changes

| When | What | Where |
|---|---|---|
| 4 Dec | Round 1 run (OxCode 27, Claude 47) | `output/round-1/` |
| 4 Dec | New engine: comment-vs-code check, bug family, caller check, faster scan | OxCode PR #1087 |
| 5 Dec | Coverage fix: one folder per turn | OxCode PR #1087 |
| 5 Dec | New prompt text for `/bughunt` | OxCode-Backend PR #228 |
| 5 Dec | Round 2 run (53 bugs) | `output/round-2/` |
| 5 Dec | New meaning rules (origin, range, walk) | OxCode PR #1087 |
| 5 Dec | Round 3 run (~110 bugs) | `output/round-3/` |

---

## Read more

- **New here?** Read `progress/README.md`, then `progress/round-1.md`.
- Each round page teaches one lesson: `progress/round-1.md`, `round-2.md`, `round-3.md`.
- The full reports are in `output/round-N/`.
