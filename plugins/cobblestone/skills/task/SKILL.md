---
name: task
description: A task file's life, from idea to done. Use when asked to change a deliverable (code, deck, document), when a TODO item becomes a task, and when resuming, handing over or finishing a task.
---

# Task

One file per piece of work, `tasks/YYYY-MM-DD-slug.md`, copied from `template.md` next to this file.

| Status | Means | Next move |
|---|---|---|
| `todo` | a title and raw ideas under Notes | user |
| `draft` | the Brief is being written or waits for approval | user |
| `ready` | the Brief is approved | agent |
| `running` | work in progress | agent |
| `blocked` | a question stands in State, under Waiting on you | user |
| `review` | every result is shown in Evidence | user |
| `done` | the user accepted it; the file is in `tasks/done/` | |
| `dropped` | the user gave it up; the file is in `tasks/done/` | |

## Steps

1. **Brief.** Set `draft`. Grill first when real unknowns remain. Write the Brief in the user's words, on one screen (about 250 words): each result under Done when names what will show it. Split work that would not fit one review. Done when someone who missed the conversation could do the work from it.
2. **Devil.** Run `cobblestone:devil` on the task file, one pass. Change the Brief for each finding that holds; put each rejected one in Notes with the reason.
3. **Approval.** Give the user the Brief and the findings with your answers, then stop. Set `ready` when they approve the Brief itself: the end of a grill approves decisions, not a Brief. The deliverable stays untouched until then.
4. **Work.** Set `running`. Overwrite State after each finished step, and add dead ends to Notes. When the Brief turns out wrong, or the work would go beyond it, set `blocked` and ask.
5. **Show.** Produce what each result names and put the real output in Evidence. Check every fact in `KNOWLEDGE.md` against the work, add what the work taught, and list under Knowledge each fact added, changed or removed, with the old text, or "nothing new" (`knowledge.md`, next to this file, has the rules). Set `review`, then tell the user what changed, the Knowledge list, where to look first, and what you are unsure of. Done when every result has its evidence and the Knowledge list is filled.
6. **Finish.** On the user's word: set `done`, move the file to `tasks/done/`, log decisions and the review line in `LOG.md`, tick `TODO.md`, and add to it anything promised but not shipped. Changes asked: back to `running`. Changed or dropped work: correct the facts that depended on it, from the old text under Knowledge.
