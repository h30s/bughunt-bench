# Round 3 — Read the tests and docs like a reviewer

**Score: about 110, out of 250.** More than twice Claude's 47.
The report wrote 72 findings. One was later taken back (it was wrong), so 71 stay.
Those findings cover about 110 of the 250 planted bugs: [why 72 and 110 differ](score.md).

Same files read as round 2 (168). The reading got smarter, not wider.

## The big change: three witnesses

Every feature tells you what it should do in three places:

| Witness | Example | What it tells you |
|---|---|---|
| The **source** | `if (state.installs.size !== 0) attach()` | what the code does |
| The **test** | `install(); expect(listener).toBeAttached()` | what it must do |
| The **doc / README** | "call it first so we win the race" | what the author promised |

If the source disagrees with the test or the README, that is a bug. In round 3 the agent
started reading the test file and the README **as the rule**, not as proof the code is fine.

**Example from the run (Dragon package):**

- The README says: call `installDragonSupport()` first, so the listener is attached before
  the extension starts.
- The test calls it and expects the listener to be there.
- The code says: attach only if a listener is *already* there.

So the listener was never attached. Dragon support did nothing.

The agent first called this a "design choice" when it read the code alone. Reading the
test changed its mind. That is the lesson: **the test tells you what was meant.**

## Small changes that mattered

1. **Rules about meaning.**
   - An `origin` check must *accept* its own page. The buggy code *returns* for its own page.
   - Walking backwards to a sibling must land on its **last** child, not its first.
   - A range that ends at `start + length` must use `+`.
   - A loop that moves items out of a list must include index `0`.
   These do not need a comment to be wrong. The name of the thing is enough.

2. **Read big files whole.** In round 2, the agent sampled small files and found nearly
   nothing. In round 3, one 777-line accessibility file gave 4 bugs. Clusters hide in big files.

3. **Every finding quotes a line and the rule it breaks.** No "this might be a bug".

## The honest problem

The run has a 400-step limit. It hit the limit at about step 250.
After step 50 it mostly wrote "final report" again and again. That is wasted work.
It also said *"I have no room to read another file"*, but it still kept going without reading.

So the next fix is simple: **when a turn finds nothing, go to the next folder.
Do not write another summary.**

## What is left

| Where | Bugs still missed | Why |
|---|---|---|
| Core `lexical` package | about 100 | never opened |
| Playground helpers | about 14 | never opened |
| `ClipboardImportExtension` | 7 | never opened |

## The lesson

> A bug is a line that disagrees with a rule. Find all three places the rule is written:
> the comment, the test, the doc. Then read the line.

That is how a reviewer works. It is how we want the agent to work.

Back to the journey: [progress](../README.md) · [STATUS.md](../STATUS.md)
