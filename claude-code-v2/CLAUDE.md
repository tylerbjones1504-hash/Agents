# CLAUDE.md

## Core rules
- Never commit directly to `main` or `master`. Use feature branches.
- Never modify `.claude/agents/` or `.claude/settings.json` without explicit human approval.
- Tests must pass before any work is considered complete.
- Prefer small, reviewable diffs over large sweeping changes.
- All significant decisions must be logged; ephemeral reasoning is not enough.

## How to delegate
Use the agents in `.claude/agents/` for all non-trivial work:

| Need | Agent |
|---|---|
| Decompose + route a task | `orchestrator` |
| Challenge a plan before building | `critical-thinker` |
| Implement a scoped change | `builder` |
| UI / components / a11y | `specialist-frontend` |
| Schema / queries / migrations | `specialist-database` |
| API / services / business logic | `specialist-backend` |
| Test strategy + coverage | `specialist-testing` |
| Post-implementation review | `reviewer` |
| Log lessons + trigger self-updates | `retrospective-coach` |

## Workflow chain (enforced by hooks)
```
critical-thinker → builder → reviewer → retrospective-coach
```
No step may be skipped. The hook in `.claude/settings.json` enforces this.

## Learnings
Specialist learnings live in `.claude/learnings/`. They are injected into context
automatically on `SessionStart` and `PostCompact`. Do not manually edit them
mid-session; let `retrospective-coach` manage writes.

## Extending
See the "Extending" section in the project README for how to add new specialists.
