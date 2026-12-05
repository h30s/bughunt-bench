# Round 1 — The agent reads too little

**Score: OxCode 27, Claude 47, out of 250.**

## What we did

We gave both agents the same repo (a bug-injected copy of Lexical) and the same prompt:

> *"Please do not go to its GitHub. Analyse this repo only. Find as many bugs as you can.
> Make one file with all bugs you find."*

No internet. No hints. Same model family.

## What we saw

Claude read more files and found almost twice as many bugs.

OxCode's report listed many packages as "Not covered". It had **39 packages unread**.

## Why

OxCode has a feature called the *coverage ledger*. It tracks which files the agent has read.
When the agent finishes without reading everything, the ledger sends it back with a message
like: *"You have not read these files. Read them."*

That sounds good. But look at the message:

| Item | Size |
|---|---|
| Files still unread | 3,102 |
| Names sent in the message | 40 |
| Times the agent can be sent back | up to 82 |

Forty names out of three thousand is not a plan. It is a snippet.
The agent cannot tell which names matter, so it reads nothing more and stops.

Think of it like this: someone tells you "read these 3,000 books", then shows you a list
of 40 and walks away. You do not know where to start.

## The lesson

> The agent is not lazy. It does not know what to read next.

The next round fixes the message, not the model.

## Where the bugs were

The bugs OxCode did find were mostly in the files it happened to read:
list items (`LexicalListItemNode`), link auto-linking, and a few in the root node.
The core `lexical` package was almost unread.

Read next: [Round 2 — read more](round-2.md)
