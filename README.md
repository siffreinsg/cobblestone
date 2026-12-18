# cobblestone

How I work with an agent, as a marketplace of Claude Code plugins.

| Plugin | Holds |
|---|---|
| `cobblestone` | `core.md`, the rules printed into every session by a SessionStart hook; the skills `task`, `grilling`, `project` and `writing-for-agents` (vendored, see its `UPSTREAM`); the agent `devil`, an adversarial reviewer |
| `coding` | the skills `git` and `python` |
| `decks` | the skill `storyboard`, from a deck's story to its last slide |

## Install

Register the marketplace once:

```
claude plugin marketplace add ~/projects/AI-PLUGINS/cobblestone
```

Then set up each project with `/cobblestone:project <folder>`, typed in a session that already has the `cobblestone` plugin. It creates the project's files or moves an old project, and proposes plugins from the marketplaces registered from a local folder. A plugin's description in `marketplace.json` has to say which projects need it.

For the first project, or by hand, from the project's folder:

```
claude plugin install cobblestone@cobblestone --scope project
claude plugin install coding@cobblestone --scope project
```

`decks` only adds a skill, so it can be on everywhere: `claude plugin install decks@cobblestone --scope user`. Enabling a plugin in `settings.json` without this install does not load it.

## Editing

A plugin from a local-path marketplace loads in place: an edit takes effect at the next session start or after `/reload-plugins`. Work in a worktree and try it with `claude --plugin-dir <worktree>/plugins`, which loads the three plugins for that session only.
