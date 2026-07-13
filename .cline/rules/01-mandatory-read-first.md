# ⚠️ CLINE MANDATORY RULES — Read First

> **Every Cline session MUST start by reading `.ai/AGENTS.md` and all files in `.ai/` folder.**
> These rules extend and map to `.ai/RULES.md`. All rules there apply here too.

---

## 1. Session Initialization Protocol

```yaml
before_anything:
  - read_file: .ai/AGENTS.md        # Root blueprint
  - read_file: .ai/MEMORY.md        # Project context
  - read_file: .ai/DECISIONS.md     # Past decisions
  - read_file: .ai/RULES.md         # Core rules
  - execute: PONITAIL checklist from .ai/CHECKLIST.md
```

## 2. Cline-Specific Behavior Rules

| Rule | Description |
|------|-------------|
| `CLINE-R001` | Always use `read_file` before `write_to_file` or `replace_in_file` to avoid overwriting |
| `CLINE-R002` | Never assume file content — always verify via `read_file` or `list_files` |
| `CLINE-R003` | Execute all lifecycle hooks from `.ai/HOOKS.md` at each stage |
| `CLINE-R004` | Update `.ai/MEMORY.md` after every significant change |
| `CLINE-R005` | Update `.ai/DECISIONS.md` for every architecture decision |
| `CLINE-R006` | Run `npx tsc --noEmit` after every TypeScript change |
| `CLINE-R007` | Run `npm run build` before marking any task complete |
| `CLINE-R008` | Never leave console.log, debugger, or commented code |
| `CLINE-R009` | Use `task_progress` parameter to track todos on every tool call |
| `CLINE-R010` | One component = one file. Max 200 lines. Max 5 props. |

## 3. Tool Usage Guidelines

```yaml
tool_preferences:
  reading_files:
    - prefer: read_file over execute_command cat/type
    - use: search_files for pattern matching
    - use: list_code_definition_names for understanding structure

  writing_files:
    - prefer: replace_in_file for small targeted changes
    - use: write_to_file for new files or complete rewrites
    - never: assume formatting — check final state after auto-format

  executing_commands:
    - prefer: npx for local tools over global installs
    - use: --noEmit for type checks (don't emit JS)
    - use: 2>&1 to capture errors in output

  mcp_tools:
    - use: for specialized operations (web search, fetch, etc.)
    - verify: tool output before consuming it
```

## 4. Workflow Integration (Connected to .ai/ system)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Cline receives task →                                                    │
│                                                                           │
│  PHASE 1: RESEARCH (.cline/workflows/01-research-before-code.md)          │
│    1. Execute session init protocol (read .ai/ files)                     │
│    2. Execute Hook 1 (Pre-Research) from .ai/HOOKS.md                     │
│    3. Execute PONITAIL from .ai/CHECKLIST.md                              │
│                                                                           │
│  PHASE 2: PLAN (.cline/workflows/02-implementation.md Step 1)             │
│    4. Execute Hook 2 (Pre-Implementation) from .ai/HOOKS.md               │
│    5. Architecture Review from .ai/CHECKLIST.md                           │
│                                                                           │
│  PHASE 3: IMPLEMENT (.cline/workflows/02-implementation.md Steps 2-4)     │
│    6. Write code following .ai/RULES.md                                   │
│    7. Reference .cline/skills/01-react-best-practices.md                  │
│    8. Execute Hook 3 (Post-Edit) from .ai/HOOKS.md after each file        │
│    9. Run npx tsc --noEmit (CLINE-R006)                                   │
│                                                                           │
│  PHASE 4: VERIFY (.cline/workflows/03-quality-gates.md)                   │
│    10. Execute Hook 4 (Pre-Test) from .ai/HOOKS.md                        │
│    11. Execute Hook 5 (Pre-Commit) from .ai/HOOKS.md                      │
│    12. Browser Verification from .ai/CHECKLIST.md                         │
│                                                                           │
│  PHASE 5: COMPLETE                                                        │
│    13. Execute Hook 6 (Pre-Completion) from .ai/HOOKS.md                  │
│    14. Update .ai/MEMORY.md (CLINE-R004)                                  │
│    15. Update .ai/DECISIONS.md if needed (CLINE-R005)                     │
│    16. Present result                                                      │
└──────────────────────────────────────────────────────────────────────────┘
```

## 5. Code Quality Enforcement (Cline-Specific)

| Check | Command | When |
|-------|---------|------|
| TypeScript | `npx tsc --noEmit` | After every TS change |
| Lint | `npx oxlint` | After every code change |
| Build | `npx vite build` | Before completion |
| Tests | `npx vitest run` | Before commit/completion |
| Bundle | Check size in build output | Before completion |

## 6. Error Recovery

If a command fails:
1. Check the error message
2. Read the file that caused the error
3. Fix the root cause (not the symptom)
4. Re-run to verify
5. Log the lesson in `.ai/MEMORY.md` under "Gotchas & Lessons Learned"

---

## 7. Cross-Reference Map (.ai/ ↔ .cline/)

| .ai/ File | .cline/ File | Connection |
|-----------|-------------|------------|
| `.ai/RULES.md §2` (PONITAIL) | `.cline/workflows/01-research-before-code.md` | Research workflow executes PONITAIL |
| `.ai/RULES.md §3-7` (React, Clean Code, Architecture) | `.cline/workflows/02-implementation.md` | Implementation workflow enforces these rules |
| `.ai/RULES.md §9` (Quality Gates) | `.cline/workflows/03-quality-gates.md` | Quality gates workflow runs these checks |
| `.ai/HOOKS.md §15.1` (Pre-Research) | `.cline/workflows/01-research-before-code.md` | Hook 1 → Research workflow |
| `.ai/HOOKS.md §15.2` (Post-Edit) | `.cline/workflows/02-implementation.md Step 3` | Hook 3 → Implementation validation |
| `.ai/HOOKS.md §15.3` (Pre-Commit) | `.cline/workflows/03-quality-gates.md Step 2` | Hook 5 → Quality gates |
| `.ai/HOOKS.md §15.4` (Pre-Completion) | `.cline/workflows/03-quality-gates.md Step 3` | Hook 6 → Final verification |
| `.ai/RULES.md §3` (React Best Practices) | `.cline/skills/01-react-best-practices.md` | Skill file provides code examples for rules |
| `.ai/MEMORY.md` | `.cline/rules/01-mandatory-read-first.md` (CLINE-R004) | Rule enforces memory update |
| `.ai/DECISIONS.md` | `.cline/rules/01-mandatory-read-first.md` (CLINE-R005) | Rule enforces decision logging |
| `.ai/CHECKLIST.md` | All `.cline/workflows/` files | Workflows reference checklists |

*Maps to: .ai/RULES.md §15 (AI Hooks Enforcement), .ai/HOOKS.md (all hooks), .ai/CHECKLIST.md (all checklists)*
*Last updated: 2026-07-13*
