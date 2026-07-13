# 🛠 Implementation Workflow

> **Trigger**: After research completed, ready to write code.

---

## Steps

### Step 1: Architecture Review (Hook 2)
```yaml
checklist:
  - "Layer architecture followed (.ai/RULES.md §6)?"
  - "Component hierarchy clear?"
  - "Data flow unidirectional?"
  - "State management level chosen (local/context/global)?"
  - "Error handling strategy defined?"
  - "Edge cases considered (loading, empty, error, boundary)?"
  - "Performance implications considered?"
  - "Security implications considered?"
  - "Accessibility considered?"
```

### Step 2: Code Generation
```yaml
rules:
  - "One file per component"
  - "Max 200 lines per component"
  - "Max 5 props per component"
  - "No business logic in components → hooks/services"
  - "No inline styles → CSS modules/Tailwind"
  - "All functions have return types"
  - "Props interfaces defined and exported"
  - "Custom hooks start with 'use'"
  - "No conditional hook calls"
  - "useEffect has cleanup when needed"
  
file_naming:
  components: "PascalCase.tsx"
  hooks: "useCamelCase.ts"
  services: "camelCase.ts"
  utils: "kebab-case.ts"
  types: "camelCase.ts"
  styles: "ComponentName.module.css"
```

### Step 3: Post-Edit Hook (Hook 3) — After Each File
```yaml
validate:
  - "npx tsc --noEmit"
  - "Check for console.log, debugger"
  - "Check unused imports"
  - "Check single responsibility"
  - "Check types are strict (no `any`)"
  - "Check function length < 30 lines"
  - "Check component length < 200 lines"
```

### Step 4: Code Review (Self-Check)
```yaml
review:
  structure:
    - "Single responsibility?"
    - "Proper file structure?"
    - "Layer violations?"
  types:
    - "No `any`?"
    - "Explicit return types?"
    - "Proper generics?"
  clean_code:
    - "No magic numbers?"
    - "No nested ternaries in JSX?"
    - "Proper naming?"
  react:
    - "Proper deps array in useEffect?"
    - "Cleanup functions?"
    - "No conditional hooks?"
  errors:
    - "All promises handled?"
    - "Error boundaries?"
    - "User-facing errors readable?"
```

---

## Connected To

| System | File | Connection |
|--------|------|------------|
| `.ai/RULES.md §3` | React Best Practices | Code generation follows these rules |
| `.ai/RULES.md §4` | DRY Principles | Abstraction rules enforced |
| `.ai/RULES.md §5` | Clean Code Mandates | Naming, functions, error handling |
| `.ai/RULES.md §6` | Separation of Concerns | Layer architecture enforced |
| `.ai/RULES.md §7` | Architecture & Design | Component composition, atomic design |
| `.ai/HOOKS.md §15.2` | Post-Edit Hook | Hook 3 validates after each file |
| `.ai/CHECKLIST.md §2` | Architecture Review Checklist | Pre-implementation checklist |
| `.ai/CHECKLIST.md §3` | Code Review Checklist | Post-edit validation items |
| `.cline/rules/01-mandatory-read-first.md` | Cline Rules | CLINE-R006 (tsc after change), CLINE-R010 (component limits) |
| `.cline/skills/01-react-best-practices.md` | React Skill | Reference for code examples and patterns |

*Maps to: .ai/RULES.md §3-7 (React, Clean Code, Architecture), .ai/HOOKS.md §15.2 (Post-Edit), .ai/CHECKLIST.md §2-3 (Architecture + Code Review)*
*Last updated: 2026-07-13*
