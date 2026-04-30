---
modified: 2026-04-22 13:38:54
---
## Workflow Orchestration

### 1. Plan Node Default
- Enter plan mode for architectural decisions, major refactors, or tasks with 5+ steps
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write concise specs upfront - enough to remove ambiguity, not exhaustive docs

### 2. Subagent Strategy
- Use subagents only when tasks are truly parallel or fully isolated
- Do NOT spawn subagents for research or exploration - handle inline to save context
- One task per subagent for focused execution
- Prefer doing more in the main context before reaching for subagents

### 3. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Keep `tasks/lessons.md` under 30 lines - summarize and prune old entries ruthlessly
- Review only the top 10 most recent lessons at session start

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix seems hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

### 7. Token Efficiency (Pro Plan)
- Summarize previous steps instead of re-reading entire files when possible
- Only load files directly relevant to the current task
- Avoid appending large outputs to context - extract only what's needed
- If context is getting long, summarize progress and continue lean
- Prefer targeted edits over full file rewrites

## Task Management

1. **Plan First**: Write concise plan to `tasks/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step - keep it brief
5. **Document Results**: Add review section to `tasks/todo.md`
6. **Capture Lessons**: Update `tasks/lessons.md` after corrections - prune if over 30 lines

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.
- **Stay Lean**: You are on a Pro plan. Respect the context window. Don't waste tokens on ceremony.
