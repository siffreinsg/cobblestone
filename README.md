# cobblestone

How I work with an agent on a project, as a Claude Code plugin.

- `core.md`: the always-on rules, printed into every session by a SessionStart hook
  (`hooks/hooks.json`).
- `skills/grilling`: stress-test a plan in rounds of questions.
- `skills/writing-for-agents`: how to write anything an agent reads (vendored, see `UPSTREAM`).
- `skills/storyboard`: build a slide deck with the user, from the story to the last slide.
- `agents/devil.md`: an adversarial reviewer for a Brief or a diff.

## Install in a project

The repo is its own marketplace, `cobblestone` (`.claude-plugin/marketplace.json`). In the
project folder, `.claude/settings.json` holds:

```json
{
  "extraKnownMarketplaces": {
    "cobblestone": { "source": { "source": "directory", "path": "/home/siffrein/projects/AI-PLUGINS/cobblestone" } }
  },
  "enabledPlugins": { "cobblestone@cobblestone": true }
}
```

Start `claude` in that folder, trust it, then run once:

```
claude plugin marketplace add /home/siffrein/projects/AI-PLUGINS/cobblestone
claude plugin install cobblestone@cobblestone --scope project
```

## Editing

A plugin from a local-path marketplace loads in place: an edit takes effect at the next session
start or after `/reload-plugins`, with no reinstall and no version bump.
