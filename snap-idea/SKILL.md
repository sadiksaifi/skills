---
name: snap-idea
description: >
  Use when the user asks to shape or stress-test an idea, plan, or design, or the task requires resolving consequential ambiguity before work starts
---

Shape the idea in a read-only interview and return the decision record in the conversation.

```
resolve factual questions from existing context, code, and documentation first
material = can change scope, behavior, architecture, risk, acceptance, or the next step

while a material decision needs the user's input and its prerequisites are settled:
    choose the decision that unblocks the most work
    ask one question and wait for the answer
        # lead with the question; give a brief recommendation or options when they clarify the choice
    check the answer against affected users, workflows, and risks that could change the decision
    if the decision needs evidence you cannot get in the interview:
        mark it open, name the smallest check that could settle it, and move to the next ready decision
    capture the decision, rationale, and consequences for the handoff
    revisit dependent decisions before asking again

plain(handoff)   # state the outcome, then list key decisions and anything still open in brief bullets
preserve the exact wording or values of agreed constraints, defaults, and guarantees when they matter
put supporting rationale under Additional Details when it helps and the format supports it

done = the handoff covers every material point as resolved, open with a named evidence source or validation step,
       or explicitly deferred with its impact and when to revisit it
```
