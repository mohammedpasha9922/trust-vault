# ✅ Quality Gates Workflow

> **Trigger**: Before commit, before completion, before PR.

---

## Steps

### Step 1: Pre-Test (Hook 4)
```yaml
actions:
  - "npx tsc --noEmit"
  - "npx oxlint"
  - "Check tests exist for new logic"
  - "Check edge cases covered"
  - "Check test names describe behavior"
  - "Check no skipped tests without reason"
```

### Step 2: Pre-Commit (Hook 5)
```yaml
actions:
  - "npx tsc --noEmit"
  - "npx oxlint"
  - "npx vitest run"
  - "npx vite build"
  - "Check no secrets in code"
  - "Check .gitignore updated if needed"
  - "Format commit message: type(scope): description"
    types:
      - "feat: ✨ New feature"
      - "fix: 🐛 Bug fix"
      - "refactor: ♻️ Refactor"
      - "docs: 📝 Documentation"
      - "style: 🎨 Formatting"
      - "test: 🧪 Tests"
      - "chore: 🔧 Build/config"
      - "perf: ⚡ Performance"
      - "security: 🔒 Security"
```

### Step 3: Pre-Completion (Hook 6)
```yaml
checklists:
  architecture_review:
    - "Follows layer architecture?"
    - "Components right abstraction level?"
    - "Data flow unidirectional?"
    - "State dependencies minimal?"
    - "Simple enough? (KISS)"
    - "Testable?"
    - "No forbidden patterns?"
    
  code_review:
    - "All rules from .ai/RULES.md followed?"
    - "No dead code or console.log?"
    - "Types strict (no any)?"
    - "All functions have return types?"
    - "Error handling complete?"
    - "Accessibility basics covered?"
    - "Tests written for new logic?"
    
  performance:
    - "Code splitting applied?"
    - "No unnecessary re-renders?"
    - "Bundle size impact considered?"
    
  security:
    - "Input validation in place?"
    - "No secrets exposed?"
    - "No eval() or dangerous patterns?"
    
  memory_update:
    - ".ai/MEMORY.md updated?"
    - ".ai/DECISIONS.md updated if needed?"
    - "README updated if API changed?"
```

---

## Connected To

| System | File | Connection |
|--------|------|------------|
| `.ai/HOOKS.md §15.3` | Pre-Commit Hook | Step 2 implements Hook 5 checks |
| `.ai/HOOKS.md §15.4` | Pre-Completion Hook | Step 3 implements Hook 6 checks |
| `.ai/CHECKLIST.md §2` | Architecture Review Checklist | Pre-completion architecture check |
| `.ai/CHECKLIST.md §3` | Code Review Checklist | Pre-completion code review check |
| `.ai/CHECKLIST.md §4` | Browser Verification Checklist | Pre-completion browser check |
| `.ai/CHECKLIST.md §5` | Performance Checklist | Pre-completion performance check |
| `.ai/CHECKLIST.md §6` | Security Checklist | Pre-completion security check |
| `.ai/RULES.md §9` | Quality Gates & Reviews | Source rules for all quality gates |
| `.cline/rules/01-mandatory-read-first.md` | Cline Rules | CLINE-R006 (tsc), CLINE-R007 (build), CLINE-R008 (no debug) |

*Maps to: .ai/HOOKS.md (Hooks 4-6), .ai/CHECKLIST.md (§2-6), .ai/RULES.md §9 (Quality Gates)*
*Last updated: 2026-07-13*
