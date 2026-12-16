---
name: git
description: How a change lands in a git repo. Use when starting a branch, committing, pushing, or opening or updating a pull request.
---

# Git

These steps are for the user's own repos. In any other repo, commit, push and open a pull request only as the project's `AGENTS.md` says, and ask when it says nothing.

## Steps

1. **Branch.** One task, one branch, `<type>/<slug>`, from the up-to-date default branch, in the repo's normal checkout. Use a worktree when the project's `AGENTS.md` asks for one or another task holds the checkout. Uncommitted changes you did not make: ask before going on.
2. **Commit** per concern and push the branch after each commit.
3. **Pull request** against the default branch, once every result of the Brief is shown. Put its link in the task's State. The user reviews and merges it there.
4. **After the merge**, switch to the default branch, pull, and delete the task branch.

## Commits

- `type(scope): what changed`, 60 characters at most. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`. Leave the scope out for a repo-wide change.
- Most commits are a subject alone. A body is a line or two naming a trap the next reader would hit.
- Commits, pull requests and comments read as the user's own work: no AI co-author, session link or "Generated with" line.

## With the code

- Logic ships with a test that fails without it. See it fail: undo the source change, run the test, put the change back.
- A change that makes the README wrong fixes the README in the same pull request.
- Code comments are short and in plain English.

## Pull request description

The title is a commit subject. The body is about 150 words, with no path, link or ID from the project folder:

    ## What
    - <one bullet per concern, 5 at most>

    ## Why
    <the problem, and any choice the diff does not show>

    ## Checked
    - `<command>`: <one-line result>

    ## For the reviewer
    - <where to look first, what is uncertain; leave the section out when empty>
