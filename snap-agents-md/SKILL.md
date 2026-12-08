---
name: snap-agents-md
description: Use when the user asks to create or refactor a project's AGENTS.md.
disable-model-invocation: true
---

Write the project's AGENTS.md from the perspective below, then hold every line to the rules.

## Perspective

- The reader is a capable agent. It loads AGENTS.md on every task, applies each line literally, and can explore the repo on its own.
- Every line costs attention on every task. A line earns its place only when the agent would get common work wrong without it.
- The repo is the source of truth. Code, configuration, scripts, tooling, tests, and docs already show how things are. AGENTS.md holds only what they cannot: what the project is, the taste behind its decisions, its guardrails, and conventions nobody wrote down.
- A line that restates the repo is a copy that drifts. Leave the fact where it lives; the agent will find it.
- What hooks, CI, linters, and type checks enforce needs no line, because the tooling already catches the mistake.
- Agents find and load skills on their own. Name a skill only when skipping it would break most tasks.
- Everyone who works in the repo shares this file. It holds what is true for the whole team, and one person's tools and habits belong in their own instructions.
- The file should outlive the code. Intent and principles stay true while features are added, renamed, and removed, and descriptions of the current implementation go stale.
- Each line applies to every task, including ones its author never pictured. Picture it applied everywhere before keeping it.
- When unsure, leave it out. The agent can look.

## Flow

```
mode = refactor if AGENTS.md exists else create
if AGENTS.md has uncommitted changes: ask before touching it   # someone may be working in it
explore the repo until you know what it already says for itself, including what its hooks and CI enforce
gather what it cannot say: identity, taste, guardrails, unwritten conventions, temporary policy,
    and dependencies agents misremember   # rewritten or released after their training
ask the user once for what only they know   # skip what the conversation already holds

if refactor:
    for line in AGENTS.md:
        keep, rewrite, or cut   # cut pointers to docs the agent doesn't need; leave those docs in place
    keep text the user wrote word for word unless asked to change it

draft = AGENTS.md template filled with what you gathered
for line in draft:
    rewrite or cut until it passes the perspective and every rule

show draft (create) or diff (refactor) in a markdown block; stop until the user approves
write AGENTS.md exactly as approved
done = the user approved the exact text, and every line in AGENTS.md passes the perspective and every rule
```

## Rules

- One line per rule, grouped under a few short headings named after the project's own concerns.
- State the behavior you want. Use a prohibition only as a hard guardrail, paired with the positive target.
- When the reason isn't obvious, give it in the same line.
- Name anything inside the source by its concept so the agent can search for it, because paths, file names, and symbols get renamed. Point only to files that stay put, such as manifests, tool configs, and top-level docs.
- Tie each pointer to the moment it matters: before doing X, read Y.
- For building, running, testing, or releasing, name the tool and point to the file that defines its tasks or scripts. Spell out commands or steps only when no file holds them.
- For a dependency agents misremember, tell them to check the installed version instead of memory.
- State the general rule, without examples or lists.
- Give each fact one home across AGENTS.md and the docs it points to, and keep lines from overlapping.
- Temporary policy says when it ends.
- Use short words and one term per concept. Address the agent as "you" and the human as "the user".

## AGENTS.md template

```markdown
# <Project name>

<One sentence: what the project is and what it is for.>

## <Concern>

- <One-line rule.>
```
