# The learning journey

This folder explains **how** we went from 27 bugs to about 110 bugs.
Each round teaches one lesson. Read them in order. Each page is short.

---

## The picture

```
Round 1   OxCode 27     Claude 47     <- OxCode was losing
Round 2   OxCode 53                   <- OxCode passes Claude
Round 3   OxCode ~110                 <- more than twice Claude
```

Same repo. Same prompt. Same model. Only the tooling changed.

---

## The three lessons

| Round | Lesson | In one line |
|---|---|---|
| 1 | Read the room | The agent stops when it does not know what to read next |
| 2 | Plan the reading | Send one folder per turn, not 40 file names |
| 3 | Read with a critic | Compare code with its comment, its tests and its docs |

---

## How we measure

Every round, we take the agent's report and check each finding against a hidden list
of 250 planted bugs. A finding counts if it points at a planted line or names the
planted bug. We ignore duplicate mentions.

That is the only number we trust. More text is not a better result.

Round 3 wrote 72 findings, and they cover about 110 bugs. That is not a mistake.
[Here is why the two numbers differ](score.md).

---

## The one idea that matters most

> **A bug is a line that disagrees with a rule written somewhere.**
>
> The rule can be in the comment above the line.
> It can be in the function's name.
> It can be in the test file.
> It can be in the README.
>
> Find the rule. Read the line next to it. If they disagree, you found a bug.

Rounds 2 and 3 are both ways to make the agent better at finding "the rule".

---

## Pages

1. [Round 1 — the start](round-1.md)
2. [Round 2 — read more](round-2.md)
3. [Round 3 — read like a reviewer](round-3.md)
4. [How we count the score](score.md) — why the report says 72 and the score says ~110
5. [What I built](my-work.md) — my side: what changed, and why

Back to [STATUS.md](../STATUS.md)
