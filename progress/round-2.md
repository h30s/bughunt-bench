# Round 2 — Give the agent a plan, and teach it "comment vs code"

**Score: OxCode 53, out of 250.** Claude's Round 1 score was 47.
Files read went from 65 to **168**.

## Change 1: one folder per turn

Instead of 40 names out of 3,102, the agent now gets:

- **one folder per turn** (a package like `lexical-list` or `lexical-y`)
- the biggest unread folder first
- inside the folder, up to 60 files, riskiest first
- a line at the end: *"After this, 12 packages are left."*

And when a folder is the last one, the message says: *"This is the last package."*

Why this works:

| Before | After |
|---|---|
| 40 names, no order, nothing else | One folder you can finish |
| No idea what comes next | Knows what is left |
| Stops reading | Keeps going |

We also shrank the list of files it must read. Type files (`.d.ts`) and folders that only
hold types are skipped. In this repo, in-scope files went **3,167 → 2,967**. A bug cannot
hide in a type declaration.

## Change 2: the comment vs the code

Most planted bugs are one character:

```js
// The indent must be non-negative.
if (indent > 0) { throw ... }      // BUG: 0 is non-negative, this throws on 0
```

```js
for (let i = 0; i < list.length - 1; i++) { }   // BUG: skips the last item
```

```js
// Returns true if at least one block was handled.
return handled.size === 0;                       // BUG: true when NONE was handled
```

The code looks normal. The compiler is happy. The comment next to it is the witness.

So we added a checker that reads each line **together with the comment or the message on
that line**, and flags a line that contradicts it.

**Rule of the checker:** only report when both the text and the code are visible on the same
line or the same small block. No guessing.

## Change 3: look for the family

If `getChecked()` is inverted in one place, look for other inverted getters in the same file.
Planters copy their mistakes. So we added a tool that counts every place with the same shape
and shows it next to the opposite shape (`&&` vs `||`, `>` vs `>=`). Then the agent can say
"this one is the odd one out" instead of listing all 200 places.

## Change 4: quieter static scan

The old scan gave **69 fake "hardcoded password"** warnings (like `const key = node.getKey()`)
and **35 useless `new RegExp(`** warnings. They buried the real bugs. Now:

- a secret must look like a secret (`ghp_…`, `sk_live_…`, `AKIA…`)
- `new RegExp(` only counts when it is built from user or request text

## What round 2 still missed

- The core `lexical` package: about 100 bugs, almost none read.
- Test files and docs. A test says what the code *must* do. If you never read the test, you
  never learn that rule.

That gap is Round 3.

## The lesson

> Give the agent a plan it can finish. And give it a witness for each bug.

Read next: [Round 3 — read like a reviewer](round-3.md)
