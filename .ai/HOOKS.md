# 🪝 AI Hooks & Lifecycle Procedures

> **These hooks are MANDATORY execution points that every AI agent MUST follow.**
> **Purpose**: Ensure consistent quality gates at every stage of development.
> **Reference**: These implement and expand on Section 15 of RULES.md.

---

## Hook Execution Model

```
[TASK START]
    │
    ▼
┌──────────────────┐
│  HOOK 1:         │  ◀── Pre-Research: Understand before doing
│  PRE-RESEARCH    │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  HOOK 2:         │  ◀── Pre-Implementation: Plan before coding
│  PRE-IMPLEMENT   │
└──────┬───────────┘
       │
       ▼
   [CODE/WRITE]
       │
       ▼
┌──────────────────┐
│  HOOK 3:         │  ◀── Post-Edit: Validate immediately after changes
│  POST-EDIT       │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  HOOK 4:         │  ◀── Pre-Test: Verify before running tests
│  PRE-TEST        │
└──────┬───────────┘
       │
       ▼
   [TEST/RUN]
       │
       ▼
┌──────────────────┐
│  HOOK 5:         │  ◀── Pre-Commit: Gate before git commit
│  PRE-COMMIT      │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  HOOK 6:         │  ◀── Pre-Completion: Final verification
│  PRE-COMPLETION  │
└──────┬───────────┘
       │
       ▼
   [MARK COMPLETE]
```

---

## 🔍 Hook 1: Pre-Research Hook

**When**: Before planning or writing any code.
**Trigger**: Any new task, feature, bug fix, or refactor.
**See**: `.cline/workflows/01-research-before-code.md` (maps this hook to the full research workflow)

```markdown
## 🔍 PRE-RESEARCH HOOK CHECKLIST
Execute in order:

⚡ [ ] 1. Read .ai/MEMORY.md → Understand current project state
⚡ [ ] 2. Read .ai/DECISIONS.md → Check past architecture decisions
⚡ [ ] 3. Read .ai/RULES.md → Refresh rules compliance
⚡ [ ] 4. Execute PONITAIL checklist (RULES.md §2)
⚡ [ ] 5. Search codebase for existing similar code/patterns
⚡ [ ] 6. Check if proposed changes conflict with architecture (RULES.md §6)
⚡ [ ] 7. Verify the task doesn't duplicate existing functionality
⚡ [ ] 8. Document assumptions and unknowns

Result: [PASS / FAIL / NEEDS_CLARIFICATION]
```

---

## 📐 Hook 2: Pre-Implementation Hook

**When**: After research, before writing actual code.
**Trigger**: When you have a clear plan but haven't started coding.

```markdown
## 📐 PRE-IMPLEMENTATION HOOK CHECKLIST

⚡ [ ] 1. Architecture Review Checklist (RULES.md §9.1) complete
⚡ [ ] 2. All files that need to change are identified
⚡ [ ] 3. Component hierarchy is clear (parent/child relationships)
⚡ [ ] 4. Data flow is documented (unidirectional?)
⚡ [ ] 5. State management approach is chosen (local/context/global)
⚡ [ ] 6. Error handling strategy is defined
⚡ [ ] 7. Edge cases are considered (loading, empty, error, boundary)
⚡ [ ] 8. Performance implications are considered (will this re-render a lot?)
⚡ [ ] 9. Security implications are considered (user input, auth, data exposure)
⚡ [ ] 10. Accessibility is considered (keyboard nav, screen readers)

Result: [PASS / FAIL / NEEDS_REVISION]
```

---

## ✅ Hook 3: Post-Edit Hook

**When**: Immediately after writing or modifying code.
**Trigger**: After any file is created or modified.

```markdown
## ✅ POST-EDIT HOOK CHECKLIST

⚡ [ ] 1. Component follows single responsibility principle
⚡ [ ] 2. Types are strict (no `any`, `// @ts-ignore`, or unnecessary `as` casts)
⚡ [ ] 3. No unused imports, variables, or parameters
⚡ [ ] 4. No console.log, debugger, alert, or debug code
⚡ [ ] 5. All functions have explicit return types
⚡ [ ] 6. No potential infinite re-render loops
⚡ [ ] 7. Error boundaries are in place for new components
⚡ [ ] 8. No magic numbers or strings (check for constants)
⚡ [ ] 9. Props interface/type is defined and exported
⚡ [ ] 10. Default exports for components, named exports for utilities
⚡ [ ] 11. File naming follows conventions (RULES.md §14.2)
⚡ [ ] 12. Imports are organized (React → third-party → internal)
⚡ [ ] 13. Function is < 30 lines (if not, extract sub-functions)
⚡ [ ] 14. Component is < 200 lines (if not, split it)
⚡ [ ] 15. Side effects are properly handled (useEffect cleanup)

⚡ Quick Validation:
    [ ] Run: npx tsc --noEmit
    [ ] Run: npx oxlint@$XDG_CONFIG_HOME || npx eslint src/ (if available)

Result: [PASS / FAIL / NEEDS_FIX]
```

---

## 🧪 Hook 4: Pre-Test Hook

**When**: Before running tests.
**Trigger**: After code changes are made and before test execution.

```markdown
## 🧪 PRE-TEST HOOK CHECKLIST

⚡ [ ] 1. Type check passes (npx tsc --noEmit)
⚡ [ ] 2. Linter passes with no errors
⚡ [ ] 3. Tests exist for new logic (unit tests for utils, integration for hooks)
⚡ [ ] 4. Test data/mocks are isolated (no shared mutable state in tests)
⚡ [ ] 5. Edge cases covered: success, loading, error, empty states
⚡ [ ] 6. Test names describe expected behavior (not implementation)
⚡ [ ] 7. No test is skipped or disabled without documented reason
⚡ [ ] 8. Async tests use proper await/act patterns

Result: [PASS / SKIP_NO_TESTS / FAIL]
```

---

## 📦 Hook 5: Pre-Commit Hook

**When**: Before every git commit (simulate git hooks).
**Trigger**: When ready to commit changes.

```markdown
## 📦 PRE-COMMIT HOOK CHECKLIST

⚡ [ ] 1. Full type check: npx tsc --noEmit
⚡ [ ] 2. Full lint: npx eslint src/ (or npx oxlint)
⚡ [ ] 3. All tests pass: npx vitest run
⚡ [ ] 4. Build succeeds: npx vite build
⚡ [ ] 5. No secrets committed (API keys, passwords, .env content)
⚡ [ ] 6. No large binary files (> 1MB without justification)
⚡ [ ] 7. .gitignore is updated if new generated files added
⚡ [ ] 8. Commit message follows conventional commits:
     - feat: ✨ New feature
     - fix: 🐛 Bug fix
     - refactor: ♻️ Code change (no feature/fix)
     - docs: 📝 Documentation
     - style: 🎨 Formatting
     - test: 🧪 Tests
     - chore: 🔧 Build/config
     - perf: ⚡ Performance
     - security: 🔒 Security fix
⚡ [ ] 9. CHANGELOG updated if needed (for user-facing changes)
⚡ [ ] 10. BREAKING CHANGES noted in commit footer with `BREAKING CHANGE:`

Result: [PASS / FAIL / NEEDS_FIX]
```

---

## 🏁 Hook 6: Pre-Completion Hook

**When**: Before declaring any task as complete.
**Trigger**: Task is believed to be finished.

```markdown
## 🏁 PRE-COMPLETION HOOK CHECKLIST

### Quality Gates
⚡ [ ] 1. Architecture Review Checklist (RULES.md §9.1) — all items pass
⚡ [ ] 2. Code Review Checklist (RULES.md §9.2) — all items pass
⚡ [ ] 3. Browser Verification Checklist (RULES.md §9.4) — all items pass
⚡ [ ] 4. Performance Checklist (RULES.md §10) — reviewed
⚡ [ ] 5. Security Checklist (RULES.md §11) — reviewed

### Build & Test
⚡ [ ] 6. All tests pass (npx vitest run)
⚡ [ ] 7. Type check passes (npx tsc --noEmit)
⚡ [ ] 8. Linter passes with no errors
⚡ [ ] 9. Build succeeds (npx vite build)

### Documentation & Memory
⚡ [ ] 10. MEMORY.md updated with new information
⚡ [ ] 11. DECISIONS.md updated if architecture decisions made
⚡ [ ] 12. No console.log, debugger, or commented code remains
⚡ [ ] 13. All TODO comments have ticket/issue references
⚡ [ ] 14. README updated if public API changed

### Final Check
⚡ [ ] 15. Does the code solve the original problem? (re-read task)
⚡ [ ] 16. Are there any lingering side effects?
⚡ [ ] 17. Is there any code that could be simplified?
⚡ [ ] 18. Would I be happy to maintain this code in 6 months?

Result: [PASS / FAIL / NEEDS_REVISION]
```

---

## 🔄 Hook Integration with Git (via .husky or manual)

For teams using git hooks (husky), these checklists map to:

```bash
# pre-commit hook → Hook 5 (Pre-Commit)
npx tsc --noEmit && npx eslint src/ && npx vitest run

# commit-msg hook → Conventional commit format check
# post-commit hook → Update MEMORY.md
# pre-push hook → npx vite build && npx vitest run
```

---

## 🚨 Emergency Override

If a hook finds a critical issue that needs immediate attention:

1. **STOP** all further work
2. Log the issue in MEMORY.md under "🔴 Critical Issues"
3. Create a decision record in DECISIONS.md if needed
4. Do NOT proceed until the issue is resolved or explicitly overridden by human

### Override Protocol
```
Override requested by: [HUMAN NAME]
Date: YYYY-MM-DD
Reason: [Why this override is necessary]
Hooks skipped: [List of hooks]
Re-entry point: [Where AI should resume]
```

---

## 📊 Hook Status Summary

| Hook | Status | Last Executed | Result |
|------|--------|---------------|--------|
| 1. Pre-Research | ⏳ Pending | - | - |
| 2. Pre-Implementation | ⏳ Pending | - | - |
| 3. Post-Edit | ⏳ Pending | - | - |
| 4. Pre-Test | ⏳ Pending | - | - |
| 5. Pre-Commit | ⏳ Pending | - | - |
| 6. Pre-Completion | ⏳ Pending | - | - |

---

## 🔧 Customizing Hooks

If a hook doesn't fit your workflow:

1. Document the modification in DECISIONS.md
2. Note the deviation in the hook's "Result" field
3. Get human approval before permanent changes

---

*Last updated: 2026-07-13*
*Version: 1.0.0*