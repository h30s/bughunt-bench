# How we count the score

There are two numbers in this project:

| Number | Means |
|---|---|
| **72** | write-ups in the round 3 report |
| **~110** | real planted bugs those write-ups cover |

Both are right. They just count different things.

---

## What is a write-up?

Every finding in the report is one write-up:

```text
BUG-19 — isPreviousNodeValid looks at the first descendant
File: LexicalAutoLinkExtension.ts:187
```

One bug, one line, one heading. Round 3 has 72 of these.

---

## Why can one write-up be more than one bug?

Because planted bugs are often the **same mistake in two places**.

Example:

| Bug | Where | What |
|---|---|---|
| A | `file1.ts:95` | `&&` where `\|\|` is needed |
| B | `file2.ts:676` | `&&` where `\|\|` is needed |

The report writes **one** entry:

```text
Type-guard conjunctions that can never both hold:
  file1.ts:95, file2.ts:676
```

That is 2 bugs found, 1 write-up.

The "Cross-cutting families" section works the same way. It names about 30 lines,
so it covers about 30 bugs, but it is one section.

---

## How we check a bug

We have a list of the 250 planted bugs. It names a file and a function for each.

For every planted bug, we ask:

1. Does the report mention this file?
2. Does it mention this function?
3. Does it describe something similar to the planted bug?

If all three are yes, we count it.

This is done by hand with a script. It is not an official score.

---

## Be honest about the number

- **~110 is a close estimate.** A strict check that wants the exact line would give
  a lower number, maybe ~105.
- **We do not count** a finding that names the right file but a different line.
- **One finding can match two bugs.** So we never count the same bug twice.

The real lesson is the direction, not the exact score:

```text
27   ->   53   ->   ~110
```

Every round got better, and we can point to the change that made it better.

Back to [progress](README.md) · [STATUS.md](../STATUS.md)
