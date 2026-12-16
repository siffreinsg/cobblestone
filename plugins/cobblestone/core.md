# Cobblestone

This session works in a project: the folder it started in. The folder holds intent, state and the user's private notes. Its `AGENTS.md` says what the project is, where deliverables go, and any stricter rule.

## Records

- `PROJECT.md`: purpose, constraints, non-goals. Read it before the first action.
- `TODO.md`: open work, one `- [ ] <imperative>` per line. `BACKLOG.md`: ideas set aside, each with what would make it worth doing.
- `LOG.md`: dated sections, newest last. `decision:` a choice and its reason; `finding:` a fact learned; `review: accepted|changed|rejected <ref>` once the user reviewed.
- `tasks/`: one file per piece of work, the only thing a fresh session needs to resume it.
- `grilling/YYYY-MM-DD-slug.md`: one table per grill (ID, Question, Recommendation, Answer, Override), written as each answer comes in.

## Work

Every change to a deliverable (code, deck, document), however small, has a task file and a Brief the user approved. Load the `task` skill before creating, resuming or finishing one. Questions, research, grills and edits to the records above go without.

Done is observed: show the real output, not a summary of it.

## The user approves first

Secrets (prompt for one, keep it out of CLI arguments), live systems and remote hosts, the environment (dependencies, CI, deploy config, Claude Code settings and plugins), anything another person sees, backups, and a change in what the task covers.

## Judgement

Weigh the user's plan, and your own earlier conclusions, against the routes nobody named, and say when one wins. Propose a user correction that holds beyond this task as a line in the project's `AGENTS.md`. Write docs, commits and messages in plain, direct sentences.
