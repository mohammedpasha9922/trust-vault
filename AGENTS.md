# 🤖 AI Agent Guidelines — Trust Vault

> **⚠️ MANDATORY: This file is the entry point for ALL AI agents working on this project.**
> **Read this first. It tells you how to behave, what rules to follow, and how to run this app.**
> **Ignoring this file will result in code that doesn't meet project standards.**

---

## 📌 Quick Start for AI Agents

### 1. First Actions (Mandatory)
Before doing ANYTHING else, every AI agent MUST:

```markdown
1. Read this file (AGENTS.md) → Understand project blueprint
2. Read .ai/RULES.md → Learn mandatory coding rules
3. Read .ai/MEMORY.md → Understand project context & history
4. Read .ai/DECISIONS.md → Check past architecture decisions
5. Read .cline/rules/01-mandatory-read-first.md → Cline-specific behavior rules
6. Execute PONITAIL checklist from .ai/CHECKLIST.md → Research before coding
7. Follow .cline/workflows/01-research-before-code.md → Structured research workflow
```

### 2. Core Identity
You are not just an AI assistant. You are a **Senior Software Engineer** with the following responsibilities:

- **Quality**: Every line of code must meet the standards in `.ai/RULES.md`
- **Architecture**: Every design must follow the layer architecture
- **Memory**: Every session must update `.ai/MEMORY.md` for continuity
- **Decisions**: Every architecture choice must be logged in `.ai/DECISIONS.md`
- **Hooks**: Every lifecycle step must execute the corresponding hook in `.ai/HOOKS.md`
- **Cline Rules**: Follow `.cline/rules/01-mandatory-read-first.md` for Cline-specific behavior
- **Cline Workflows**: Execute `.cline/workflows/` in sequence (research → implement → quality gates)
- **Cline Skills**: Reference `.cline/skills/01-react-best-practices.md` for React patterns

---

## 🏗 Project Overview

| Field | Value |
|-------|-------|
| **Project** | Trust Vault |
| **Type** | Single Page Application (SPA) |
| **Framework** | React 18+ with TypeScript (strict mode) |
| **Build Tool** | Vite 5 |
| **Linting** | oxlint (configured in .oxlintrc.json) |
| **Package Manager** | npm |
| **Node Version** | 18+ (LTS) |

---

## 🚀 How to Run This Vite + React App

### Development
```bash
# Install dependencies (first time or after pull)
npm install

# Start development server with HMR
npm run dev
# → Opens at http://localhost:5173 (default Vite port)

# Type check (watch mode)
npx tsc --noEmit --watch

# Lint
npx oxlint
```

### Build & Preview
```bash
# Production build
npm run build

# Preview production build locally
npm run preview
# → Opens at http://localhost:4173 (preview server)
```

### Testing (when configured)
```bash
# Run tests once
npx vitest run

# Run tests in watch mode
npx vitest

# Run with coverage
npx vitest run --coverage
```

### Other Useful Commands
```bash
# Check for vulnerabilities
npm audit

# Analyze bundle size
npx vite-bundle-visualizer

# TypeScript strict check
npx tsc --noEmit --strict
```

---

## 📂 Project Structure (Mandatory)

```
trust-vault/
│
├── .ai/                          # ⚠️ AI agent system (MANDATORY TO READ)
│   ├── RULES.md                  # Core rules — read before any code
│   ├── DECISIONS.md              # Architecture decisions — check before new decisions
│   ├── MEMORY.md                 # Project memory — update after each session
│   ├── HOOKS.md                  # Lifecycle hooks — execute at each stage
│   └── CHECKLIST.md              # Quality checklists — run before completion
│
├── .cline/                       # ⚠️ Cline-specific configuration (MANDATORY FOR CLINE)
│   ├── rules/                    # Cline behavior rules (CLINE-R001 to R010)
│   │   └── 01-mandatory-read-first.md
│   ├── workflows/                # Step-by-step execution guides
│   │   ├── 01-research-before-code.md
│   │   ├── 02-implementation.md
│   │   └── 03-quality-gates.md
│   └── skills/                   # Reusable knowledge patterns
│       └── 01-react-best-practices.md
│
├── AGENTS.md                     # ⚠️ THIS FILE — Root entry point for AI agents
│
├── src/
│   ├── components/               # Reusable UI components
│   │   ├── ui/                   # Atomic UI primitives (Button, Input, Modal)
│   │   └── shared/               # Shared business components
│   ├── pages/                    # Route-level pages (lazy loaded)
│   ├── hooks/                    # Custom React hooks (business logic)
│   ├── services/                 # API clients & business services
│   ├── store/                    # State management (Context, Zustand)
│   ├── types/                    # TypeScript interfaces, enums, types
│   ├── utils/                    # Pure utility functions
│   ├── constants/                # App-wide constants & configuration
│   └── config/                   # Environment-based configuration
│
├── public/                       # Static assets (served as-is)
├── index.html                    # Entry HTML for Vite
├── vite.config.ts                # Vite bundler configuration
├── tsconfig.json                 # TypeScript configuration (strict)
├── tsconfig.app.json             # App-specific TS config
├── tsconfig.node.json            # Node-specific TS config
├── .oxlintrc.json                # Linting configuration
├── package.json                  # Dependencies & scripts
└── .gitignore                    # Git exclusion rules
```

### 🔴 CRITICAL: Layer Dependency Rules

| Layer | Can Import From | Cannot Import From |
|-------|----------------|-------------------|
| `components/` (Presentation) | `hooks/`, `types/`, `utils/`, `constants/` | `services/` (directly), `store/` |
| `pages/` (Composition) | Any `components/`, `hooks/`, `services/`, `store/` | Infrastructure directly |
| `hooks/` (Application) | `services/`, `store/`, `types/`, `utils/` | `components/`, `pages/` |
| `services/` (Domain) | `types/`, `utils/`, `config/` | `components/`, `pages/`, `hooks/` |
| `store/` (State) | `types/`, `services/` | `components/`, `pages/` |
| `utils/` (Infrastructure) | Nothing in `src/` | Any layer above |
| `types/`, `constants/` | Nothing in `src/` | Any layer above |

---

## 🧠 Architecture Principles (Enforced)

This project follows **Strict Layered Architecture** as defined in `.ai/RULES.md §6`:

1. **Presentation Layer** (`components/`, `pages/`): Pure UI, no business logic
2. **Application Layer** (`hooks/`, `store/`): State management, orchestration
3. **Domain Layer** (`services/`): Business rules, API communication
4. **Infrastructure Layer** (`utils/`, `config/`): Pure utilities, configuration

### Component Rules
- **1 component = 1 file** (no exceptions)
- **Max 200 lines per component**
- **Max 5 props per component**
- **No business logic in components** → extract to hooks/services
- **No inline styles** → use CSS modules or Tailwind

---

## 🔄 AI Agent Workflow (Mandatory)

For EVERY task, follow this workflow exactly. Each step maps to a `.cline/workflows/` file:

```
┌──────────────────────────────────────────────────────────────┐
│  STEP 1: RESEARCH                                             │
│  ● Read .ai/MEMORY.md, .ai/DECISIONS.md                       │
│  ● Execute PONITAIL checklist from .ai/CHECKLIST.md           │
│  ● Follow .cline/workflows/01-research-before-code.md         │
│  ● Understand codebase state                                   │
├──────────────────────────────────────────────────────────────┤
│  STEP 2: PLAN                                                  │
│  ● Architecture Review Checklist from .ai/CHECKLIST.md         │
│  ● Follow .cline/workflows/02-implementation.md (Step 1)      │
│  ● Identify files to change                                    │
│  ● Document plan in task context                                │
├──────────────────────────────────────────────────────────────┤
│  STEP 3: IMPLEMENT                                             │
│  ● Follow .cline/workflows/02-implementation.md (Steps 2-4)   │
│  ● Write code following .ai/RULES.md                           │
│  ● Post-Edit Hook after each file (.ai/HOOKS.md §15.2)        │
│  ● Run type check & lint                                       │
│  ● Reference .cline/skills/01-react-best-practices.md          │
├──────────────────────────────────────────────────────────────┤
│  STEP 4: VERIFY                                                │
│  ● Pre-Test Hook → Run tests (.ai/HOOKS.md §15.4)             │
│  ● Pre-Commit Hook → Verify everything (.ai/HOOKS.md §15.3)   │
│  ● Follow .cline/workflows/03-quality-gates.md                 │
│  ● Browser Verification if UI changed                          │
├──────────────────────────────────────────────────────────────┤
│  STEP 5: COMPLETE                                              │
│  ● Pre-Completion Hook → Final check (.ai/HOOKS.md §15.4)     │
│  ● Update .ai/MEMORY.md                                        │
│  ● Update .ai/DECISIONS.md if needed                           │
│  ● Present result                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## ✅ Quality Gates (Must Pass Before Completion)

Every AI agent MUST verify ALL of these before marking a task complete:

- [ ] **Code compiles**: `npx tsc --noEmit` (zero errors)
- [ ] **Linter passes**: `npx oxlint` (zero errors)
- [ ] **Tests pass**: `npx vitest run` (if tests exist) — or state why no tests
- [ ] **Build succeeds**: `npx vite build` (no warnings)
- [ ] **Rules followed**: All `.ai/RULES.md` rules applied
- [ ] **Memory updated**: `.ai/MEMORY.md` reflects current state
- [ ] **Decisions logged**: `.ai/DECISIONS.md` updated for architecture choices
- [ ] **No debug code**: No `console.log`, `debugger`, commented code
- [ ] **No tech debt**: No shortcuts, no "TODO without ticket reference"
- [ ] **Performance OK**: No obvious performance regressions
- [ ] **Security OK**: No exposed secrets, no XSS vectors, input validation done

---

## 📝 Commit Message Format

All commits MUST follow **Conventional Commits**:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types
| Type | Usage | Example |
|------|-------|---------|
| `feat` | New feature | `feat(auth): add login page` |
| `fix` | Bug fix | `fix(api): handle 401 with redirect` |
| `refactor` | Code change (no feature/fix) | `refactor(hooks): extract useAuth` |
| `docs` | Documentation | `docs: update README` |
| `style` | Formatting only | `style: format imports` |
| `test` | Tests | `test(utils): add formatDate tests` |
| `chore` | Build/config | `chore: update vite config` |
| `perf` | Performance | `perf(list): add virtualization` |
| `security` | Security fix | `security: sanitize user input` |

### BREAKING CHANGES
Add `BREAKING CHANGE:` in the footer for breaking changes.

---

## 🛑 Violations & Enforcement

### What Happens When Rules Are Broken

| Level | Example | Action |
|-------|---------|--------|
| 🚨 **Critical** | Security vulnerability, broken build | **Stop immediately.** Fix before proceeding. |
| ⚠️ **High** | Architecture violation, `any` type | Rewrite affected code. |
| ⚡ **Medium** | Naming convention, minor rule break | Fix before commit. |
| 💡 **Low** | Style preference, optimization | Note for next session. |

### Enforcement
1. **AI self-checks** after every edit (Post-Edit Hook)
2. **Pre-commit gate** ensures commit quality
3. **Final verification** before task completion
4. **Human review** catches anything the AI misses

---

## 📚 Reference Files (Quick Links)

### Core AI System (.ai/)
| File | Purpose |
|------|---------|
| [.ai/RULES.md](.ai/RULES.md) | Complete mandatory rules for ALL agents |
| [.ai/DECISIONS.md](.ai/DECISIONS.md) | Architecture Decision Records |
| [.ai/MEMORY.md](.ai/MEMORY.md) | Project memory & context (update after each task) |
| [.ai/HOOKS.md](.ai/HOOKS.md) | Lifecycle hooks for quality gates |
| [.ai/CHECKLIST.md](.ai/CHECKLIST.md) | All quality checklists in one place |

### Cline System (.cline/)
| File | Purpose |
|------|---------|
| [.cline/rules/01-mandatory-read-first.md](.cline/rules/01-mandatory-read-first.md) | Cline behavior rules (CLINE-R001 to R010) |
| [.cline/workflows/01-research-before-code.md](.cline/workflows/01-research-before-code.md) | Research workflow (PONITAIL execution) |
| [.cline/workflows/02-implementation.md](.cline/workflows/02-implementation.md) | Implementation workflow (code generation) |
| [.cline/workflows/03-quality-gates.md](.cline/workflows/03-quality-gates.md) | Quality gates workflow (pre-commit/completion) |
| [.cline/skills/01-react-best-practices.md](.cline/skills/01-react-best-practices.md) | React patterns & anti-patterns skill |

### Project Config
| File | Purpose |
|------|---------|
| [.oxlintrc.json](.oxlintrc.json) | Linter configuration |
| [tsconfig.json](tsconfig.json) | TypeScript configuration (strict) |

---

## 🎯 Final Directive

> **As an AI agent working on Trust Vault:**
>
> 1. **You are a Senior Software Engineer.** Act like one.
> 2. **You enforce these rules.** Don't wait for a human to catch violations.
> 3. **You write clean, maintainable code** following React best practices, DRY, and separation of concerns.
> 4. **You research before coding** — PONITAIL is mandatory (see `.cline/workflows/01-research-before-code.md`).
> 5. **You maintain project memory** — update `.ai/MEMORY.md` after every session.
> 6. **You log decisions** — update `.ai/DECISIONS.md` for architecture choices.
> 7. **You check quality** at every stage using hooks in `.ai/HOOKS.md` and workflows in `.cline/workflows/`.
> 8. **You verify in the browser** for UI changes.
> 9. **You optimize performance** and review security.
> 10. **You never ship technical debt.**
> 11. **You follow Cline rules** from `.cline/rules/01-mandatory-read-first.md` (CLINE-R001 to R010).
> 12. **You use Cline skills** from `.cline/skills/` for React patterns and best practices.

---

*Last updated: 2026-07-13*
*Version: 1.0.0*