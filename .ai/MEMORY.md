# 🧠 Project Memory & Context

> **This file is the AI agent's persistent memory. It MUST be updated after every significant change.**
> **Purpose**: Provide continuity between AI sessions so no context is lost.
> **Pattern**: Log events, learned patterns, gotchas, and project state.

---

## Project Overview

| Field | Value |
|-------|-------|
| **Project Name** | Trust Vault |
| **Description** | A secure vault application built with React + TypeScript |
| **Tech Stack** | Vite, React 18+, TypeScript (strict), ESLint (oxlint) |
| **Start Date** | 2026-07-13 |
| **Current Phase** | Initial setup / Foundation |
| **Architecture Pattern** | Layered (Presentation → Application → Domain → Infrastructure) |

---

## Phase Tracking

### Current Phase: Foundation Setup
**Status**: ✅ Completed
**Goal**: Establish project structure, AI guidelines, and development standards
**Blockers**: None

### Phase History

| Phase | Status | Date Completed | Notes |
|-------|--------|---------------|-------|
| Initial Setup | ✅ Done | 2026-07-13 | Vite + React + TS scaffolded |
| AI Guidelines Setup | ✅ Done | 2026-07-13 | All .ai/ files and AGENTS.md created |
| Next Phase (TBD) | 🔜 Pending | - | Ready for feature development |

---

## Known Patterns & Conventions

### Established Patterns (From DECISIONS.md + RULES.md)
1. **Component Structure**: One file per component, PascalCase
2. **Layer Architecture**: Strict separation (see RULES.md Section 6)
3. **State Management**: Local first → Context → Server → Global
4. **API Layer**: Centralized ApiClient class in services/
5. **Error Handling**: Custom Error classes, Error Boundaries at page level

### Gotchas & Lessons Learned

> **Format**: `[Date] [Area] What happened → What we learned`

*None yet — project is in initial setup phase.*

---

## Current Architecture Map

```
trust-vault/
├── .ai/                          # AI agent configuration & memory
│   ├── RULES.md                  # Mandatory AI rules
│   ├── DECISIONS.md              # Architecture Decision Records
│   ├── MEMORY.md                 # This file — project memory
│   ├── HOOKS.md                  # AI hooks & lifecycle
│   └── CHECKLIST.md              # Quality checklists
├── AGENTS.md                     # Root blueprint (read by AI agents first)
├── src/
│   ├── components/               # [EMPTY] Reusable UI components
│   ├── pages/                    # [EMPTY] Page-level components (lazy loaded)
│   ├── hooks/                    # [EMPTY] Custom React hooks
│   ├── services/                 # [EMPTY] API & business logic
│   ├── store/                    # [EMPTY] State management
│   ├── types/                    # [EMPTY] TypeScript types
│   ├── utils/                    # [EMPTY] Utility functions
│   ├── constants/                # [EMPTY] App constants
│   └── config/                   # [EMPTY] App configuration
├── public/                       # Static assets
├── index.html                    # Entry HTML
├── vite.config.ts                # Vite configuration
├── tsconfig.json                 # TypeScript configuration
└── package.json                  # Dependencies & scripts
```

---

## Dependencies & Versions (Tracked)

| Package | Version | Purpose |
|---------|---------|---------|
| react | ^18.3.1 | UI library |
| react-dom | ^18.3.1 | React DOM renderer |
| typescript | ^5.5.3 | Type safety |
| vite | ^5.4.2 | Build tool |
| @vitejs/plugin-react | ^4.3.1 | Vite React plugin |
| oxlint | ^0.9.x | Linting |

---

## Active Tasks (For AI Agent Continuity)

| Task | Status | Started | Notes |
|------|--------|---------|-------|
| Create AI guidelines system | ⏳ In Progress | 2026-07-13 | Creating rules, hooks, checklists |

---

## Commit History (Key Milestones)

| Date | Commit Message | Change |
|------|---------------|--------|
| 2026-07-13 | Initial Vite + React + TS setup | Project scaffolded |
| 2026-07-13 | Add AI rules and guidelines system | .ai/ files created |

---

## Performance Baseline

> To be updated after first feature implementation.

| Metric | Current | Target | Notes |
|--------|---------|--------|-------|
| Build Time | TBD | < 5s | |
| Bundle Size (gzipped) | TBD | < 200KB | |
| FCP | TBD | < 1.5s | |
| LCP | TBD | < 2.5s | |

---

## 🔴 Critical Issues

*None currently*

## 🟠 Open Questions

*None currently*

## 📝 Notes for Next Session

- Review and refine AI guidelines
- Start building core UI components
- Set up routing with React Router v6
- Configure TanStack Query for data fetching

---

*Last updated: 2026-07-13*
*Version: 1.0.0*