# Claude Code v2 — Lean Core + Specialist Self-Improvement

A project-scoped multi-agent setup for Claude Code built around:
1. A **lean CLAUDE.md** that stays minimal — pointers only, no bloat.
2. **Specialist agents** that own their domain and accumulate knowledge.
3. A **self-improvement loop** where agents append to their own learnings files.
4. **Hooks** that enforce the `critic → build → review → retrospective` chain.

## File layout

```
CLAUDE.md
.claude/
  settings.json                       ← Hooks wiring
  agents/
    orchestrator.md                   ← Decomposes tasks, routes agents
    builder.md                        ← Narrow-scope implementation (worktree isolated)
    critical-thinker.md               ← Rejects weak plans, blocks on fatal issues
    reviewer.md                       ← Read-only correctness + security gate
    retrospective-coach.md            ← Logs lessons, triggers specialist self-updates
    specialist-frontend.md            ← UI, components, state, a11y
    specialist-database.md            ← Schema, queries, migrations
    specialist-backend.md             ← API, services, business logic
    specialist-testing.md             ← Test strategy, coverage, assertions
  learnings/
    general.md                        ← Cross-cutting lessons
    frontend.md                       ← Frontend-specific patterns
    database.md                       ← Database-specific patterns
    backend.md                        ← Backend-specific patterns
    testing.md                        ← Testing-specific patterns
```

## Install

```bash
# From inside your existing repo:
cp -r path/to/claude-code-v2/CLAUDE.md .
cp -r path/to/claude-code-v2/.claude .
```

Then open Claude Code in your repo root. The hooks and agents are picked up automatically.

## Prompts to use

```
Use orchestrator to plan and execute: [task]
Ask critical-thinker to challenge this before we build: [plan]
Have specialist-frontend implement this: [component description]
Have specialist-database design this schema: [description]
Have specialist-backend build this endpoint: [description]
Have specialist-testing write tests for: [feature]
Run reviewer on the current implementation
Have retrospective-coach log lessons from this task
```

## How the self-improvement loop works

```
Task completes
     │
     ▼
retrospective-coach reads:
  • critical-thinker verdict
  • builder handoff
  • reviewer verdict
     │
     ▼
Extracts concrete lessons
     │
     ├── Cross-cutting ──▶ .claude/learnings/general.md
     ├── UI patterns ────▶ .claude/learnings/frontend.md
     ├── DB patterns ────▶ .claude/learnings/database.md
     ├── API patterns ───▶ .claude/learnings/backend.md
     └── Test patterns ──▶ .claude/learnings/testing.md
     │
     ▼
On next SessionStart / PostCompact:
hooks re-inject the last 40 lines of each file into context
     │
     ▼
Specialists start the next task already knowing project patterns
```

## Extending — adding a new specialist

1. Copy `specialist-backend.md` as a template:
   ```bash
   cp .claude/agents/specialist-backend.md .claude/agents/specialist-auth.md
   ```
2. Update the `name`, `description`, defaults table, and learnings path inside the file.
3. Add `specialist-auth` to the orchestrator's `tools:` list in `orchestrator.md`.
4. Create the learnings stub:
   ```bash
   echo "# Learnings: auth\n\n<!-- appended by retrospective-coach -->" \
     > .claude/learnings/auth.md
   ```
5. Add `specialist-auth` to the `SubagentStop` hook matcher in `settings.json`.

## Hook summary

| Hook | Trigger | What it does |
|---|---|---|
| `SessionStart` | Session opens | Injects last 40 lines of all learnings files |
| `PostToolUse` (Bash) | Any bash call | Reminds to verify tests still pass |
| `PostToolUse` (Write/Edit) | Any file write | Reminds reviewer sign-off is required |
| `Stop` | Session ends | Prompts to confirm retrospective-coach logged lessons |
| `PostCompact` | Context compacted | Re-injects all learnings files |
| `SubagentStop` | Specialist finishes | Prompts retrospective-coach to record patterns |
