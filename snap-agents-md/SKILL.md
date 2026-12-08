---
name: snap-agents-md
description: Use when the user asks to create or refactor a project's AGENTS.md.
disable-model-invocation: true
---

Write the project's AGENTS.md from the perspective below, then hold every line to the rules.

## Perspective

- The reader is a capable agent. It loads AGENTS.md on every task, applies each line literally, and can explore the repo on its own.
- Every line costs attention on every task. A line earns its place only when the agent would get work wrong without it.
- The repo is the source of truth. Code, configuration, scripts, tooling, tests, and docs already show how things are. AGENTS.md holds only what they cannot: what the project is, the taste behind its decisions, its guardrails, and conventions nobody wrote down.
- A line that restates the repo is a copy that drifts. Point to the file that owns the fact instead.
- The file should outlive the code. Intent and principles stay true while features are added, renamed, and removed, and descriptions of the current implementation go stale.
- Each line applies to every task, including ones its author never pictured. Picture it applied everywhere before keeping it.
- When unsure, leave it out. The agent can look.

## Flow

```
mode = refactor if AGENTS.md exists else create
if AGENTS.md has uncommitted changes: ask before touching it   # someone may be working in it
explore the repo until you know what it already says for itself
gather what it cannot say: identity, taste, guardrails, unwritten conventions, temporary policy
ask the user once for what only they know   # skip what the conversation already holds

if refactor:
    for line in AGENTS.md:
        keep, rewrite, move, or cut   # move detail to the file that owns it and leave a pointer
    keep text the user wrote word for word unless asked to change it

draft = AGENTS.md template filled with what you gathered
for line in draft:
    rewrite or cut until it passes every rule

show draft (create) or diff (refactor) in a markdown block; stop until the user approves
write AGENTS.md exactly as approved
done = the user approved the exact text, and every line in AGENTS.md passes the perspective and every rule
```

## Rules

- One line per rule, grouped under a few short headings named after the project's own concerns.
- State the behavior you want. Use a prohibition only as a hard guardrail, paired with the positive target.
- When the reason isn't obvious, give it in the same line.
- Tie each pointer to the moment it matters: before doing X, read Y.
- State the general rule, without examples or lists.
- For building, running, testing, or releasing, name the tool and point to the file that defines its tasks or scripts. Spell out commands or steps only when no file holds them.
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
