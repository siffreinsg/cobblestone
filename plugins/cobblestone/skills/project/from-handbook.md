# From the handbook

The old system, replaced by cobblestone. Its projects have `layers:`, `profile:` and `locations:` in the frontmatter of `AGENTS.md`. This file and the lines of `SKILL.md` that point to it go away with the handbook.

## Settings

The handbook plugin is on everywhere at user scope and would load next to cobblestone. The project's settings turn it off: `"enabledPlugins": { "handbook@handbook": false }`.

## Where each thing goes

| Before | After |
|---|---|
| `locations:` | the repo bullets in `AGENTS.md`, and `additionalDirectories` |
| `shared: true` on a location | a bullet: other people work in this repo, so no task path, project link or private note goes into it |
| `layers:`, `profile:` | nothing: plugins replace them. A layer no plugin covers is named in the plan |
| `## Scope rules` | plain bullets in `AGENTS.md`, without the ones the core or a plugin already says |
| `FUTURE.md` | `BACKLOG.md`, every idea as it is. `TODO.md` gets one line: give each backlog idea what would make it worth doing, or drop it (user) |
| `ARCHI.md`, `domains/` | `KNOWLEDGE.md`, `knowledge/` |
| `finding:` lines of `LOG.md` | checked one by one, below. The old lines stay |
| Claude's memories | facts are checked like findings, rules go to `AGENTS.md`. The old files stay where they are |
| `guides/` | same place. The `when:` line becomes a bullet in `AGENTS.md`, and the frontmatter goes |
| tasks, open or done | unchanged. `TODO.md` gets one line for each open `draft`: rewrite its Brief when it is taken up |
| `grilling/` | unchanged |
| a mention of the handbook in the repo | a line in `TODO.md`, to fix in the next pull request |

Links to a renamed file, in the project and from the projects next to it, follow the new name.

## Checking a finding or a memory

Each one ends in exactly one place, and the plan shows them all in one table:

- **Still true, and a later session would get it wrong without it**: `KNOWLEDGE.md`, under its topic, with its source and date. Check it against the repo first. What cannot be checked from here keeps its old date and says so.
- **Any reader of the repo needs it**: in the repo's docs already, or a line in `TODO.md` to add it.
- **A rule**: `AGENTS.md`. When a later decision says otherwise, it is a contradiction for the plan.
- **Out of date, or only about work that is finished**: dropped, with the reason.

How `KNOWLEDGE.md` is written: `../task/knowledge.md`.
