# cobblestone

How I work with an agent, as a marketplace of Claude Code plugins.

| Plugin | Holds |
|---|---|
| `cobblestone` | `core.md`, the rules a SessionStart hook prints when the session starts in a folder with a `PROJECT.md`; the skills `task`, `grilling`, `project` and `writing-for-agents` (vendored, see its `UPSTREAM`); the agent `devil`, an adversarial reviewer |
| `coding` | the skills `git` and `python` |
| `decks` | the skill `storyboard`, from a deck's story to its last slide |

## Install

```
claude plugin marketplace add ~/projects/AI-PLUGINS/cobblestone
claude plugin install cobblestone@cobblestone --scope user
claude plugin install coding@cobblestone --scope user
claude plugin install decks@cobblestone --scope user
```

Enabling a plugin in `settings.json` without this install does not load it.

Then, in a project's folder, `/cobblestone:project` writes the project's files, or moves an old project. Anywhere else a session gets the skills without the rules.

## Editing

A plugin from a local-path marketplace loads in place: an edit takes effect at the next session start or after `/reload-plugins`. Work in a worktree and try it with `claude --plugin-dir <worktree>/plugins`, which loads the three plugins for that session only.
