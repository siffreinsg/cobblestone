---
name: project
description: Set up a new project, or move an old one to cobblestone.
disable-model-invocation: true
argument-hint: <folder>
---

# Project

Bring one folder to the state under The finished project: `$ARGUMENTS`. Ask for the folder when none is given. A parent folder and the projects inside it are separate runs.

Everything happens in that folder and its settings. A code repo is only read: what should change in one becomes a line in the project's `TODO.md`.

## Steps

1. **Read.** Read every record, guide and setting in the folder, and list its other files. Find the repo it works on, if any, and read that repo's `AGENTS.md` and README. Find Claude's old memories about the project: search the `memory/` folders under `~/.claude/projects/` for the project's and the repo's names and paths, older paths included. Then pick the case:
   - **No `AGENTS.md`**: a new project, even when the folder already holds notes, which stay in place.
   - **`AGENTS.md` with `layers:` in its frontmatter**: read `from-handbook.md`, next to this file.
   - **Anything else**: compare with The finished project and plan only what is missing.

   In every case, when `claude plugin list --json` shows the `handbook` plugin on at user scope, the project's settings turn it off (`from-handbook.md`, Settings).

   Done when every file has been read or listed, and every memory about the project found.
2. **Ask.** For a new project, ask what it is for, its limits, what it will not do, and which repo it works on. Propose the `grilling` skill when the answers leave real unknowns. For an old one, ask only what the files do not say.
3. **Plan.** Show one plan, then stop until the user approves it. The folder, its settings and its plugins stay untouched until then. The plan holds:
   - where each old file, fact, rule and memory goes, and what is dropped, with the reason;
   - the plugins, each with the reason it fits (Choosing plugins, below);
   - each contradiction between a project rule, a memory and cobblestone's rules, with the side you recommend;
   - what will work differently afterwards. With a repo, that includes: a session started in the repo gets nothing from the project.
4. **Back up.** Copy the whole folder to `~/.local/state/cobblestone/<project>-<YYYY-MM-DD-HHMM>/`, and compare the two with `diff -r`. An empty or new folder needs no copy.
5. **Write** what the plan says and nothing else. A file that already exists is edited, never replaced by a blank one.
6. **Install** each plugin from inside the folder: `claude plugin install <plugin>@<marketplace> --scope project`. A line in the settings alone does not load it.
7. **Prove.** From inside the folder, start a new session and show what it loaded:
   - `claude -p "Where is this project's code, and what do you read before changing it?" --output-format stream-json --verbose`
   - its first `system` event of subtype `init` lists plugins, skills and agents: each expected plugin once, and nothing from a system the project left;
   - its answer names the repo and the project's own rules.

   Fix what is wrong and run it again. Done when both hold, with the real output shown.
8. **Report.** Tell the user where each thing went, what was dropped, where the backup is and how to put it back, and what is left for them in `TODO.md`. Their first session in the folder may ask to trust it: without that, its settings do not apply.

## The finished project

| File | Holds |
|---|---|
| `AGENTS.md` | `# <name>`, one line saying what the project is, then one bullet per rule true only here. No frontmatter, and nothing the cobblestone core already says |
| `PROJECT.md` | the purpose in two or three sentences, then `## Constraints`, `## Non-goals`, and `## Done` when the project has an end |
| `TODO.md` | open work |
| `LOG.md` | a dated section whose first `decision:` is this setup or move |
| `.claude/settings.json` | below |

Every other record appears at its first use.

With a repo, the first bullets of `AGENTS.md` are its path and remote, then "Read `<repo>/AGENTS.md` before planning a change" when that file exists, since a session in the project folder does not load it. When other people work in the repo, a bullet says what an agent may do there: commit, push, open a pull request. Ask the user when nothing says it.

Each file in `guides/` has a bullet in `AGENTS.md` saying when to read it.

```json
{
  "permissions": {
    "additionalDirectories": ["<repo path>"]
  },
  "autoMemoryEnabled": false
}
```

Leave `permissions` out without a repo. Claude's automatic memory is off because `KNOWLEDGE.md` and `AGENTS.md` hold what it would. Keep the settings already there, apart from `autoMemoryDirectory`, which goes. `claude plugin install` adds the plugins.

## Choosing plugins

The candidates change over time, so read them at each run:

1. `claude plugin marketplace list` gives the marketplaces. Keep those whose source is a folder on this machine: they are the user's own.
2. In each, `.claude-plugin/marketplace.json` lists the plugins. The description says which projects need each one.
3. `claude plugin list --json` gives what is installed. A plugin enabled at user scope already loads everywhere: name it in the plan as present and install nothing.
4. Propose the plugin this skill belongs to, and each other one whose description fits the project. Name the ones left out in one line.
