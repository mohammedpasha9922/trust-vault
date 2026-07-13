# 🔬 Research Before Code Workflow

> **Trigger**: Every new task, feature request, bug report, or refactor.

---

## Steps

### Step 1: Context Acquisition
```yaml
actions:
  - read_file: .ai/AGENTS.md
  - read_file: .ai/MEMORY.md
  - read_file: .ai/DECISIONS.md
  - read_file: .ai/CHECKLIST.md
  - output: "Project context acquired. Current phase: {phase}. Known decisions: {decisions}"
```

### Step 2: PONITAIL Execution
```yaml
actions:
  - analyze:
      problem: "State the exact problem in one sentence"
      constraints: "List all constraints"
      root_cause: "Identify root cause, not symptoms"
  - explore:
      alternatives: "List 3+ approaches with trade-offs"
      existing_solutions: "Check npm/GitHub for existing solutions"
  - evaluate:
      reuse: "Can this reuse existing code?"
      patterns: "Is there a pattern in the codebase for this?"
  - plan:
      pseudocode: "Write high-level implementation plan"
      files_changed: "Identify all files that need modification"
  - test_strategy:
      how: "How will this be tested?"
      edge_cases: "What edge cases exist?"
      risks: "What could break?"
  - anti_patterns:
      check: "Am I violating .ai/RULES.md?"
      overengineered: "Is this over-engineered?"
      underengineered: "Is this under-engineered?"
  - impact:
      integrations: "Will this affect other parts?"
      contracts: "Does this change API contracts?"
      performance: "Performance implications?"
      security: "Security implications?"
  - history:
      decisions: "Check DECISIONS.md for related decisions"
      memory: "Check MEMORY.md for known issues"
```

### Step 3: Research Output
```yaml
output:
  format: "Plain text summary in task_progress"
  includes:
    - Problem definition
    - Selected approach with justification
    - Files to change
    - Testing strategy
    - Potential risks
```

---

## Connected To

| System | File | Connection |
|--------|------|------------|
| `.ai/RULES.md §2` | PONITAIL checklist | This workflow executes PONITAIL step-by-step |
| `.ai/HOOKS.md §15.1` | Pre-Research Hook | This workflow implements Hook 1 checks |
| `.ai/CHECKLIST.md §1` | PONITAIL Checklist | Detailed checklist items to verify |
| `.ai/MEMORY.md` | Project Memory | Updates memory with findings (CLINE-R004) |
| `.ai/DECISIONS.md` | Decision Log | Logs architecture decisions found (CLINE-R005) |
| `.cline/rules/01-mandatory-read-first.md` | Cline Rules | CLINE-R003 enforces hook execution |

*Maps to: .ai/RULES.md §2 (PONITAIL), .ai/HOOKS.md §15.1 (Pre-Research), .ai/CHECKLIST.md §1 (PONITAIL Checklist)*
*Last updated: 2026-07-13*
