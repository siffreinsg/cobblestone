# Writing knowledge

`KNOWLEDGE.md` lets a new session start from what earlier ones worked out, and lets the user read the project cold. It describes today: history stays in `LOG.md`, the grills and the tasks.

## What earns a line

A fact a later session would otherwise work out again, or get wrong: how the parts fit, a trap and its cause, a measured limit, what the project depends on and who owns it. What one look at the code shows stays in the code.

| The fact | Goes to |
|---|---|
| any reader of the repo needs it | the repo's docs; in a client repo, only as its own rules say |
| spans several repos, or is about people, the client or the user | `KNOWLEDGE.md` |
| is needed by a second project | a plugin skill, the client's or a generic one: propose the move to the user. Facts about people go to the client's folder |
| is a choice and its reason | `LOG.md`; `KNOWLEDGE.md` states the result and links to it |
| is a procedure | `guides/` |

## How it is written

- One heading per topic, the facts under it in plain sentences. A new fact joins its topic.
- A fact the code cannot show ends with its source and date: `(measured in a real meeting, 2026-12-17)`.
- A fact that became false is replaced or removed, never followed by a correction.
- Past about 1,000 words, the largest topic moves to `knowledge/<topic>.md`. A one-line summary and a link stay.
