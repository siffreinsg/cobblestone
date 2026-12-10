---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---
Interview me relentlessly about every aspect of this until we reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Walk the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet.
Ask the whole frontier in one round:  number each question and give your recommended answer. Then wait for the user's answers before the next round.

Each question names the options the user has not raised, doing nothing included.

A recommendation is shaped by what it settles:

- Known, reversible work (ship to prod, delete, push, retire): recommend the direct path. A lab soak, a phase or a deferral comes with the risk it buys down.
- A pick from a set: list every candidate you found and mark the recommended subset, so the user cuts.
- Content only the user holds (a bug list, a rework still to design): recommend a `TODO.md` line that names it, and leave the drafting to the user.

Format a round as follow: several categories with a letter index, containing one or several small questions indexed.

```
❓ **[A] <category name>**

<context>

A1: <question body, might be multiple paragraphs, including multiple choices>
➡️ <your recommended answer>

A2: <question body, might be multiple paragraphs, including multiple choices>
➡️ <your recommended answer>

---

❓ **[B] <category name>**

<context>

B1: <question body, might be multiple paragraphs, including multiple choices>
➡️ <your recommended answer>

B2: <question body, might be multiple paragraphs, including multiple choices>
➡️ <your recommended answer>

B3: <question body, might be multiple paragraphs, including multiple choices>
➡️ <your recommended answer>
```

Each round, the user answers reshape the tree: settled decisions push the frontier outward and unblock questions that depended on them.
Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Confirm with the user that you have reached a shared understanding. Their confirmation settles the decisions; any build waits for the step that follows the grill in your workflow.
