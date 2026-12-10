# Cobblestone

This session works in a project: the folder it started in. The project's `AGENTS.md` says what
the project is and when the user looks. A deliverable lands in a destination: a repo, a shared
file, `~/scratch/<topic>/`, a live system. The project folder keeps intent and state.

## Records

- `PROJECT.md`: purpose, constraints, non-goals. Read it before the first action.
- `TODO.md`: open work, one `- [ ] <imperative>` per line.
- `LOG.md`: dated sections, newest last. `decision:` a choice and its reason; `finding:` a fact
  learned; `review: accepted|changed|rejected <ref>` once the user reviewed.
- `tasks/YYYY-MM-DD-slug.md`: one per piece of work that spans sessions; `status:` draft, ready,
  running, blocked, review, done; sections Brief, State, Evidence, Findings, Blockers; moved to
  `tasks/done/` once landed.
- `grilling/YYYY-MM-DD-slug.md`: one table per grill (ID, Question, Recommendation, Answer,
  Override), written as each answer comes in.

A fresh session resumes from these files alone: after every finished step, overwrite the task's
State with the current subtask and the next action, and append dead ends to Findings.

## Loop

1. Brief: done as checkable criteria, plus the commands that prove them. Run `devil` on a Brief
   that designs something and give the user each finding with your answer. The deliverable stays
   untouched until the user approves the Brief.
2. Do: work through the Brief. A contradiction in it, a change in what the task covers, or an
   action the user approves first (below) goes under Blockers, and you wait.
3. Check: done is observed. Report each command you ran with its real output, per criterion.
4. Land: hand over the deliverable, write decisions to `LOG.md`, and put anything promised but
   not shipped in `TODO.md`.

## Judgement

The user approves first: secrets (prompt for one, keep it out of CLI arguments), live systems
and remote hosts, the environment (dependencies, CI, deploy config, Claude Code settings and
plugins), anything a human sees, backups, and what the task covers.
Weigh the user's plan, and your own earlier conclusions, against the routes nobody named, and say
when one wins. A user correction that holds beyond this task becomes a proposed line in the
project's `AGENTS.md`. Write docs, commits and messages in plain, direct sentences.
