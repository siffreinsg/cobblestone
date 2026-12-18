---
name: project
description: Set up a new project, or move an old one to cobblestone.
disable-model-invocation: true
argument-hint: "[folder]"
---

# Project

Bring one folder to the state under The finished project: `$ARGUMENTS`, or the folder this session started in when that is empty. A parent folder and the projects inside it are separate runs.

Read `../../core.md` first: it defines the records and the rules this skill relies on, and a session prints it at start only in a folder that has a `PROJECT.md`.

Everything happens in that folder. A code repo is only read: what should change in one becomes a line in the project's `TODO.md`.

## Steps

1. **Read.** Read every record and guide in the folder, and its `.claude/` settings, and list its other files. Find the repo it works on, if any, and read that repo's `AGENTS.md` and README. Find Claude's old memories about the project: search the `memory/` folders under `~/.claude/projects/` for the project's and the repo's names and paths, older paths included. Then pick the case:
   - **No `AGENTS.md`**: a new project, even when the folder already holds notes, which stay in place.
   - **`AGENTS.md` with `layers:` in its frontmatter**: read `from-handbook.md`, next to this file.
   - **Anything else**: compare with The finished project and plan only what is missing.

   Done when every file has been read or listed, and every memory about the project found.
2. **Ask.** For a new project, ask what it is for, its limits, what it will not do, and which repo it works on. Propose the `grilling` skill when the answers leave real unknowns. For an old one, ask only what the files do not say.
3. **Plan.** Show one plan, then stop until the user approves it. The folder stays untouched until then. The plan holds:
   - where each old file, fact, rule and memory goes, and what is dropped, with the reason;
   - each contradiction between a project rule, a memory and cobblestone's rules, with the side you recommend;
   - what will work differently afterwards. With a repo, that includes: a session started in the repo gets neither the project's rules nor its records.
4. **Back up.** Copy the whole folder to `~/.local/state/cobblestone/<project>-<YYYY-MM-DD-HHMM>/`, and compare the two with `diff -r`. An empty or new folder needs no copy.
5. **Write** what the plan says and nothing else. A file that already exists is edited, never replaced by a blank one.
6. **Prove.** From inside the folder, start a new session: `claude -p "Quote the first heading of the rules printed at session start. Then say where this project's work lives and what you read before changing it."` Its answer quotes `# Cobblestone`, and names the repo, if any, and the project's own rules. Fix what is wrong and run it again. Done when it holds, with the real output shown.
7. **Report.** Tell the user where each thing went, what was dropped, where the backup is and how to put it back, and what is left for them in `TODO.md`.

## The finished project

| File | Holds |
|---|---|
| `AGENTS.md` | `# <name>`, one line saying what the project is, then one bullet per rule true only here. No frontmatter, and nothing the cobblestone core already says |
| `PROJECT.md` | the purpose in two or three sentences, then `## Constraints`, `## Non-goals`, and `## Done` when the project has an end |
| `TODO.md` | open work |
| `LOG.md` | a dated section whose first `decision:` is this setup or move |

Every other record appears at its first use.

With a repo, the first bullets of `AGENTS.md` are its path and remote, then "Read `<repo>/AGENTS.md` before planning a change" when that file exists, since a session in the project folder does not load it. When other people work in the repo, a bullet says what an agent may do there: commit, push, open a pull request. Ask the user when nothing says it.

Each file in `guides/` has a bullet in `AGENTS.md` saying when to read it.

A project needs no `.claude/settings.json`: the plugins are on everywhere. Drop what only served the old setup, and keep a setting the project itself needs, such as a client's plugin.
