# SNAP

> **SNAP's Not A Prompt**

Portable, opinionated [Agent Skills](https://agentskills.io) for shaping work, implementing it, publishing it, and closing the review loop.

## Flow

```mermaid
flowchart LR
    U[Unclear idea] --> I[snap-idea]
    R[Ready context] --> S[snap-tickets]
    I -->|track as issues| S
    I -->|implement directly| F
    S --> F[snap-forge]
    F --> P[snap-pr]
    P --> V[snap-review]
    V -->|feedback| X[snap-resolve]
    X --> P
    V -->|clean| D[Done]
```

## Skills

| Stage | Skill | Use it when |
| --- | --- | --- |
| Shape | `snap-idea` | Consequential ambiguity or tradeoffs must be resolved before work starts. |
| Shape | `snap-tickets` | Context must become one GitHub issue or an approved set of vertical slice issues. |
| Build | `snap-forge` | Substantial work should be implemented with meaningful tests and atomic commits. |
| Audit | `snap-test-audit` | Existing tests need a read-only audit for false, duplicate, noisy, or slow coverage. Requires parallel subagents. |
| Publish | `snap-pr` | Relevant changes must be staged, committed, pushed, and published as a reviewer-ready PR. |
| Review | `snap-review` | A PR, branch, commit, local diff, or set of files needs read-only review for correctness, architecture, test quality, and material risk. |
| Resolve | `snap-resolve` | Review feedback or failing CI must be fixed, answered, and resolved. |
| Loop | `snap-loop` | Issues or context must become one merge-ready PR through budgeted rounds of fresh Codex review and resolve. Requires Codex. |

## Install

All skills:

```bash
npx skills add sadiksaifi/skills
```

One skill:

```bash
npx skills add sadiksaifi/skills --skill snap-forge
```

After installation, ask naturally or invoke a skill by name where the harness supports explicit skill invocation.
