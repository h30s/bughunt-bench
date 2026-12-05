# What I built

This page is about **my work**: what I changed in OxCode to make it find more bugs.
It is not the agent's score. That is in [score.md](score.md).

---

## The short story

| I noticed | I changed | Result |
|---|---|---|
| OxCode read only 65 files and stopped | Send one folder per turn, not 40 names | 65 → 168 files |
| It could not see a one-character bug under a wrong comment | Read the comment and the code together | 27 → 53 bugs |
| It trusted code that disagreed with its tests | Read tests and docs as the rule | 53 → ~110 bugs |

---

## The work, in order

### 1. Started from the first result

Round 1: OxCode 27, Claude 47.

I read both reports and compared them against the bug list. Most of Claude's extra
bugs were **one character**: `&&` vs `||`, `>` vs `>=`, a loop off by one.

OxCode had no tool that looked for this.

### 2. Built the first engine

- A checker that reads a line with its own comment and reports a disagreement.
- A tool that counts the same code shape across all packages, so one bug
  becomes the whole family.
- A tool that compares calls with definitions (missing argument, wrong key).
- Moved the static scan to the background (130 s → 8.7 s).
- Fixed the background scan: in the built extension it died silently.
- Wrote a test that runs the real built extension.

Result: Round 2 → **53 bugs**.

### 3. Fixed the reading plan

The agent was sent 40 file names out of 3,102. That is not a plan.

- One folder per turn, biggest unread folder first.
- At most 60 files inside it.
- A line saying what is left.
- Type files (`.d.ts`) are skipped: 3,167 → 2,967 files in scope.

### 4. New rules about meaning

Some bugs agree with their own comment and are still wrong:

- an `origin` check that returns for its own page
- a range end computed as `start - length`
- a backward walk that lands on the first child
- an unwrap loop that skips index `0`

Result: Round 3 → **~110 bugs**.

### 5. New prompt text

Two new prompt versions for `/bughunt`:

- **2026-12-05.1**: look for comment-vs-code disagreements.
- **2026-12-05.2**: the "still unread" message gives one folder at a time.

### 6. Packaged the results

- Round reports grouped in `output/round-1` to `round-3`.
- `STATUS.md`: the scoreboard and what changed.
- This `progress/` folder: the lessons.

---

## Where it lives

| Repo | What | Where |
|---|---|---|
| OxCode | Engine and fixes | PR #1087, branch `feat/bughunt-engine-and-skills` |
| OxCode-Backend | Prompt versions | PR #228, branch `feat/bughunt-prompts-2026-12-01` |
| bughunt-bench | Reports and this journey | `main` |

---

## What is next

| # | Job | Why |
|---|---|---|
| 1 | Stop the run repeating "final report" | It wastes half the run |
| 2 | Open the core `lexical` package early | ~100 bugs sit there |
| 3 | Add the two Tab-key rules | Known misses |

Back to [progress](README.md) · [STATUS.md](../STATUS.md)
