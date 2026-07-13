# ⚠️ MANDATORY AI RULES & INSTRUCTIONS

> **These rules are NOT optional. Every AI agent (Cline, Copilot, Code Assist, etc.) MUST follow them without exception.**
> Violations of these rules must be flagged and corrected before proceeding.

---

## 📋 Table of Contents
1. [General Principles](#1-general-principles)
2. [Research Before Coding (PONITAIL)](#2-research-before-coding-ponitail)
3. [React Best Practices](#3-react-best-practices)
4. [DRY Principles](#4-dry-principles)
5. [Clean Code Mandates](#5-clean-code-mandates)
6. [Separation of Concerns](#6-separation-of-concerns)
7. [Architecture & Design](#7-architecture--design)
8. [API Design](#8-api-design)
9. [Quality Gates & Reviews](#9-quality-gates--reviews)
10. [Performance Optimization](#10-performance-optimization)
11. [Security Review](#11-security-review)
12. [Browser Verification](#12-browser-verification)
13. [Debugging Protocol](#13-debugging-protocol)
14. [File & Folder Structure](#14-file--folder-structure)
15. [AI Hooks Enforcement](#15-ai-hooks-enforcement)

---

## 1. General Principles

### 1.1 Mandatory Compliance
- Every AI agent MUST read this file before any code generation
- These rules take precedence over any other instructions
- No exceptions without explicit human approval in writing

### 1.2 First Principles Thinking
- Before solving any problem, decompose it to its fundamental truths
- Question every assumption and requirement
- Build up solutions from verified foundations, not existing patterns

### 1.3 Engineering Mindset
- **Build for maintainability, not just functionality**
- Code is read far more often than it is written → optimize for readability
- Every line of code is a liability → keep it minimal and purposeful
- Technical debt is unacceptable in new code

### 1.4 Software Engineering Best Practices
- **SOLID Principles** (especially in TypeScript/React context):
  - **S**ingle Responsibility: Each component/hook/util does ONE thing
  - **O**pen/Closed: Open for extension, closed for modification
  - **L**iskov Substitution: Components accept props that fulfill their contracts
  - **I**nterface Segregation: Small, focused prop interfaces
  - **D**ependency Inversion: Depend on abstractions, not concretions
- **YAGNI** (You Aren't Gonna Need It): Don't add functionality until needed
- **KISS** (Keep It Simple, Stupid): Simpler is always better
- **Fail Fast**: Validate inputs at boundaries, not deep in logic
- **Idempotency**: Same inputs → same outputs (pure functions where possible)

---

## 2. Research Before Coding (PONITAIL)

> **MANDATORY: Before writing ANY code, execute the PONITAIL checklist.**

### P - Problem Definition
- [ ] State the exact problem in one sentence
- [ ] List all constraints and requirements
- [ ] Identify the root cause, not just symptoms

### O - Options & Alternatives
- [ ] List at least 3 different approaches
- [ ] Document trade-offs for each approach
- [ ] Check if existing libraries/solutions solve this

### N - New vs Existing
- [ ] Can this reuse existing code/business logic?
- [ ] Is there a pattern in the codebase for this?
- [ ] Would extending an existing component work?

### I - Implementation Plan
- [ ] Write pseudocode or architecture diagram first
- [ ] Identify all files that need to change
- [ ] State the expected behavior and side effects

### T - Testing Strategy
- [ ] How will this be tested?
- [ ] What edge cases exist?
- [ ] What could break?

### A - Anti-patterns Check
- [ ] Am I violating any existing rule in this document?
- [ ] Is this over-engineered?
- [ ] Is this under-engineered?

### I - Integrations Impact
- [ ] Will this affect other parts of the system?
- [ ] Does this change any API contracts?
- [ ] Does this affect performance or security?

### L - Lessons from History
- [ ] Check DECISIONS.md for past related decisions
- [ ] Check MEMORY.md for known issues/patterns
- [ ] Learn from previous mistakes documented in the project

---

## 3. React Best Practices

### 3.1 Component Architecture

```typescript
// ✅ GOOD: Small, focused component
interface UserCardProps {
  user: User;
  onEdit: (userId: string) => void;
}

function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="user-card">
      <UserAvatar user={user} />
      <UserName user={user} />
      <EditButton onClick={() => onEdit(user.id)} />
    </div>
  );
}
```

#### Rules:
- **One component = one file** (exceptions only for tiny tightly-coupled sub-components)
- **Max 200 lines per component** (if exceeded, split it)
- **Max 5 props per component** (if exceeded, consider composition)
- **No logic in render** — extract to hooks or utils
- **No inline styles** (use CSS modules, Tailwind, or styled-components)
- **No nested ternary operators** in JSX (extract to variables)

### 3.2 Hooks Rules

```typescript
// ✅ GOOD: Custom hook with clear responsibility
function useUserData(userId: string) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let mounted = true;
    
    async function fetchUser() {
      try {
        setLoading(true);
        const data = await userService.getById(userId);
        if (mounted) setUser(data);
      } catch (err) {
        if (mounted) setError(err as Error);
      } finally {
        if (mounted) setLoading(false);
      }
    }
    
    fetchUser();
    return () => { mounted = false; };
  }, [userId]);

  return { user, loading, error };
}
```

#### Rules:
- **Custom hooks start with `use`** — non-negotiable
- **One hook = one responsibility** (no mega-hooks)
- **No conditional hook calls** (React rules of hooks)
- **All side effects go in `useEffect` or event handlers**
- **Cleanup every subscription/event listener** (return cleanup function)
- **Use `useCallback`/`useMemo` only when profiling proves benefit** (don't pre-optimize)
- **State co-location**: keep state as close to where it's used

### 3.3 State Management

```
State Location Hierarchy (choose the lowest that works):
1. Local state (useState) → component only
2. Lifted state → parent component
3. Context → for shared UI state (theme, locale)
4. Server state → React Query / SWR / TanStack Query
5. Global state → Zustand / Jotai (avoid Redux unless proven necessary)
```

#### Rules:
- **No prop drilling beyond 3 levels** (use composition or context)
- **State should be serializable** (no functions/classes in state)
- **Normalize complex state** (treat like database tables)
- **Derive state, don't duplicate it** (use `useMemo` for computed values)

### 3.4 Performance Rules (React-specific)
- **Lazy load route-level components** with `React.lazy()` and `Suspense`
- **List virtualization** for lists > 100 items (use `react-window` or `@tanstack/virtual`)
- **Debounce search inputs** (300ms+)
- **Avoid anonymous functions in JSX props** for frequently re-rendering components
- **Use `React.memo` only on components that re-render with same props** (profile first)

---

## 4. DRY Principles

### 4.1 Abstraction Rules
- **Rule of Three**: Don't abstract until the pattern appears 3 times
- **One level of abstraction per function**: Don't mix high-level and low-level code
- **Business logic in services, not components**
- **Duplicate code on different tech layers is NOT duplication** (e.g., validation in frontend and backend)

### 4.2 Code Extraction Decision Tree
```
Is this code used more than once?
├── Yes → Extract to shared utility/hook/component
│   ├── Is it UI? → Component
│   ├── Is it stateful logic? → Custom hook
│   └── Is it pure logic? → Utility function
└── No → Keep it in place (don't pre-extract)
```

### 4.3 Template/Pattern Reuse
- **Create shared component patterns** for repetitive UI (modals, forms, data tables)
- **Use TypeScript generics** for reusable types
- **Create factory functions** for similar object creation
- **Use higher-order components or render props** for cross-cutting concerns

### 4.4 What NOT to DRY
- Tests (test code should be explicit, not DRY)
- Configuration files
- Different architectural layers (controller vs service vs repository)
- Mocks and fixtures

---

## 5. Clean Code Mandates

### 5.1 Naming Conventions

```typescript
// ✅ GOOD
const MAX_RETRY_COUNT = 3;
function calculateUserScore(user: User): number {}
const isAuthenticated = checkAuth();
const [users, setUsers] = useState<User[]>([]);

// ❌ BAD
const max_retry = 3;
function calc(u: User): number {}
const auth = checkAuth();
const [data, setData] = useState<any[]>([]);
```

| Concept | Convention | Example |
|---------|-----------|---------|
| Variables/functions | camelCase | `getUserData()` |
| Classes/Components | PascalCase | `UserProfile` |
| Constants (global) | UPPER_SNAKE_CASE | `API_BASE_URL` |
| Types/Interfaces | PascalCase | `UserProfileProps` |
| Files | PascalCase for components | `UserCard.tsx` |
| Files | kebab-case for utilities | `format-date.ts` |
| Booleans | prefix with is/has/should | `isLoading`, `hasError` |

### 5.2 Function Rules

- **One function = one job** (single responsibility)
- **Max 30 lines per function** (if exceeded, extract sub-functions)
- **Max 3 parameters** (use config object if more)
- **No side effects in pure functions** (mark impure functions clearly)
- **Return early, avoid deep nesting** (use guard clauses)
- **Name functions as verbs** (`getUser`, `validateEmail`, not `user`, `email`)

### 5.3 Comment Rules

- **Comments should explain WHY, not WHAT** (code should explain what)
- **No commented-out code** (use version control)
- **TODO comments must include a ticket/issue reference**
- **JSDoc for all public APIs and exported functions**
- **Complex logic requires explanation comment**

### 5.4 Error Handling

```typescript
// ✅ GOOD
async function fetchUser(userId: string): Promise<User> {
  try {
    const response = await api.get(`/users/${userId}`);
    return response.data;
  } catch (error) {
    if (isNotFoundError(error)) {
      throw new UserNotFoundError(userId);
    }
    if (isNetworkError(error)) {
      throw new NetworkError('Failed to fetch user');
    }
    throw new UnexpectedError('Unknown error fetching user', { cause: error });
  }
}
```

- **Use custom error classes**, not generic `Error`
- **Handle errors at the boundary** (API layer, not in every component)
- **Never swallow errors silently** (always log or propagate)
- **User-facing errors must be human-readable**

---

## 6. Separation of Concerns

### 6.1 Layer Architecture

```
┌─────────────────────────────────────┐
│          Presentation Layer         │
│  Components / Pages / Layouts       │
├─────────────────────────────────────┤
│           Application Layer         │
│  Hooks / Context / State Mgmt       │
├─────────────────────────────────────┤
│             Domain Layer            │
│  Services / Business Logic / Types  │
├─────────────────────────────────────┤
│          Infrastructure Layer       │
│  API Clients / Storage / Utils      │
└─────────────────────────────────────┘
```

### 6.2 Strict Layer Rules

| Layer | Can Import From | Cannot Import From |
|-------|----------------|-------------------|
| Presentation | Application, Domain | Infrastructure (directly) |
| Application | Domain | Presentation |
| Domain | Infrastructure (interfaces only) | Presentation, Application |
| Infrastructure | Nothing in project | Any layer above |

### 6.3 Folder Structure (Mandatory)

```
src/
├── components/       # Reusable UI components
│   ├── ui/           # Primitive UI (Button, Input, Modal)
│   └── shared/       # Shared business components
├── pages/            # Route-level components (lazy loaded)
├── hooks/            # Custom React hooks
├── services/         # Business logic & API calls
├── store/            # State management (Context/Zustand)
├── types/            # TypeScript types/interfaces
├── utils/            # Pure utility functions
├── constants/        # App constants & enums
├── config/           # Configuration (env, feature flags)
└── __tests__/        # Co-located test files
```

### 6.4 Data Flow

```
User Action → Event Handler → Hook/Service → API/Store → Response → State Update → Re-render
     ↑                                                                              │
     └────────────────────────── Data Display ◄────────────────────────────────────┘
```

- **Unidirectional data flow**: Actions flow down, events flow up
- **No component should directly mutate props or external state**
- **Use callbacks for child-to-parent communication**
- **Services are stateless** (state lives in hooks/store)

---

## 7. Architecture & Design

### 7.1 Component Composition over Inheritance

```typescript
// ✅ GOOD: Composition
function UserProfile({ user, actions }: UserProfileProps) {
  return (
    <Card>
      <UserAvatar user={user} />
      <UserDetails user={user} />
      <UserActions actions={actions} />
    </Card>
  );
}

// ❌ BAD: Deep inheritance
class UserProfile extends BaseProfile {
  // ... nightmare to maintain
}
```

### 7.2 Atomic Design (Recommended Pattern)
```
Atoms → Molecules → Organisms → Templates → Pages
```
- **Atoms**: Button, Input, Label, Icon
- **Molecules**: InputGroup, Card, Table
- **Organisms**: UserForm, DataTable, NavigationBar
- **Templates**: Page layouts (structure without data)
- **Pages**: Complete views (structure + data)

### 7.3 Design Patterns Allowed
- **Compound Components** (for complex flexible components like Tabs, Accordion)
- **Render Props** (for cross-cutting concerns)
- **Factory Pattern** (for complex object creation)
- **Observer Pattern** (via Zustand/Context subscriptions)
- **Adapter Pattern** (for third-party library abstractions)

### 7.4 Design Patterns FORBIDDEN
- **Singleton** (use dependency injection instead)
- **Prototype** (use factory functions instead)
- **God Objects/Classes** (any file > 500 lines)
- **Circular Dependencies** (enforce with ESLint `import/no-cycle`)

### 7.5 Infrastructure Decisions

| Decision | Default Choice | Justification |
|----------|---------------|---------------|
| Bundler | Vite | Fast HMR, tree-shaking |
| Language | TypeScript (strict mode) | Type safety |
| CSS | Tailwind CSS / CSS Modules | Scoped styles, no conflicts |
| Routing | React Router v6 | Industry standard |
| Data Fetching | TanStack Query (React Query) | Caching, dedup, auto-refetch |
| Form Management | React Hook Form + Zod | Performance + validation |
| Testing | Vitest + React Testing Library | Fast, React-centric |

---

## 8. API Design

### 8.1 RESTful API Conventions

- **Use semantic HTTP methods**: GET (read), POST (create), PUT (replace), PATCH (update), DELETE (remove)
- **Plural resource names**: `/users`, `/posts`, `/comments`
- **Nested routes for relationships**: `/users/:userId/posts`
- **Version APIs**: `/api/v1/users`
- **Consistent error responses**:
```typescript
interface ApiError {
  status: number;
  code: string;
  message: string;
  details?: Record<string, string[]>; // field-level errors
}
```

### 8.2 API Client Rules

```typescript
// ✅ GOOD: Centralized API layer with typed responses
class ApiClient {
  private baseUrl: string;
  private headers: HeadersInit;

  async get<T>(path: string): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`, {
      headers: this.headers,
    });
    return this.handleResponse<T>(response);
  }

  async post<T>(path: string, body: unknown): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`, {
      method: 'POST',
      headers: this.headers,
      body: JSON.stringify(body),
    });
    return this.handleResponse<T>(response);
  }

  private async handleResponse<T>(response: Response): Promise<T> {
    if (!response.ok) {
      const error = await response.json().catch(() => ({}));
      throw new ApiClientError(response.status, error);
    }
    return response.json();
  }
}
```

- **All API calls go through a service layer**, not directly from components
- **API responses must be typed** (no `any`)
- **Handle loading, error, and success states** consistently
- **Implement request cancellation** for unmounted components
- **Add request/response interceptors** for auth tokens, logging

### 8.3 Error Handling Strategy

```
API Response → Service Layer (transform/validate) → Hook (state mgmt) → Component (display)
                                                       ↓
                                              Error Boundary (UI fallback)
```

- **Global error boundary** at app root
- **Per-page error boundary** for isolated error handling
- **Retry logic** for network failures (max 3 retries with exponential backoff)
- **Optimistic updates** with rollback on failure

---

## 9. Quality Gates & Reviews

### 9.1 Architecture Review Checklist (Before Starting)

- [ ] Does the design follow the layer architecture (Section 6)?
- [ ] Are components at the right level of abstraction?
- [ ] Is the data flow unidirectional and clear?
- [ ] Are state dependencies explicit and minimal?
- [ ] Could this be simpler? (KISS check)
- [ ] Does this scale? (What happens at 10x usage?)
- [ ] Is this testable? Can we mock dependencies?
- [ ] Are there any forbidden patterns (Section 7.4)?
- [ ] Is the API design consistent with existing patterns?
- [ ] Have we checked DECISIONS.md and MEMORY.md for context?

### 9.2 Code Review Checklist (Before Committing)

- [ ] Does code follow all rules in this document?
- [ ] No dead code, commented code, or console.log statements
- [ ] Types are strict (no `any`, `// @ts-ignore`, or `as` casts)
- [ ] All functions have proper return types
- [ ] Error handling is complete (no uncaught promises)
- [ ] Imports are organized and unused imports removed
- [ ] No magic numbers or strings (use constants)
- [ ] Component renders are pure (no side effects in render)
- [ ] Accessibility basics covered (alt text, aria labels, keyboard nav)
- [ ] Tests are written for new logic
- [ ] No performance regressions (check re-renders, bundle size)

### 9.3 Debugging Protocol

1. **Reproduce**: Create minimal reproduction of the bug
2. **Isolate**: Determine the layer (component/hook/service)
3. **Hypothesize**: What could cause this? List all possibilities
4. **Test**: Add console.log or use DevTools to verify hypothesis
5. **Fix**: Apply minimal fix, not workaround
6. **Verify**: Ensure fix works and doesn't break existing tests
7. **Document**: Add to MEMORY.md so other AI agents learn
8. **Prevent**: Add tests to catch regression

### 9.4 Browser Verification Checklist

- [ ] **Chrome** (latest 2 versions)
- [ ] **Firefox** (latest 2 versions)
- [ ] **Edge** (latest 2 versions)
- [ ] **Safari** (latest 2 versions — especially for iOS)
- [ ] **Mobile** (Chrome + Safari on mobile devices)
- [ ] **Responsive** (320px, 768px, 1024px, 1440px)
- [ ] **Console** (no errors or warnings)
- [ ] **Network** (all API calls succeed, no CORS issues)
- [ ] **Lighthouse** (Performance ≥ 90, Accessibility ≥ 90, Best Practices ≥ 90, SEO ≥ 90)
- [ ] **Keyboard navigation** (tab through all interactive elements)
- [ ] **Screen reader** (basic screen reader testing)

---

## 10. Performance Optimization

### 10.1 Build Performance

- **Code splitting** at route level (lazy loading)
- **Tree shaking** enabled (Vite does this by default)
- **Bundle analysis** monthly (use `vite-bundle-visualizer`)
- **Total bundle size** target: < 200KB (gzipped) for initial load
- **CSS purging** (remove unused CSS — Tailwind does this)

### 10.2 Runtime Performance

#### Measurement First
```typescript
// Profile before optimizing
console.time('expensiveOperation');
const result = expensiveOperation();
console.timeEnd('expensiveOperation');
```

| Metric | Target | Tool |
|--------|--------|------|
| First Contentful Paint (FCP) | < 1.5s | Lighthouse |
| Largest Contentful Paint (LCP) | < 2.5s | Lighthouse |
| First Input Delay (FID) | < 100ms | Web Vitals |
| Cumulative Layout Shift (CLS) | < 0.1 | Lighthouse |
| Time to Interactive (TTI) | < 3.5s | Lighthouse |
| Component render time | < 16ms (60fps) | React DevTools |

#### Optimization Techniques (in priority order)
1. **Code splitting** (lazy load routes and heavy components)
2. **Memoization** only when necessary (`React.memo`, `useMemo`, `useCallback`)
3. **Virtual scrolling** for long lists
4. **Debouncing/Throttling** for frequent events (scroll, resize, input)
5. **Image optimization** (WebP, lazy loading, proper dimensions)
6. **CSS contain** for isolated components
7. **Web Workers** for heavy computations
8. **Resource hints** (preload, prefetch, preconnect)

### 10.3 Network Performance

- **API response caching** (React Query with stale times)
- **Request deduplication** (multiple components requesting same data)
- **Pagination** for large datasets (cursor-based preferred)
- **Optimistic updates** for better UX
- **Prefetching** for anticipated user actions

---

## 11. Security Review

### 11.1 OWASP Top 10 (Web Focus)

| Risk | Prevention in React |
|------|-------------------|
| XSS | React auto-escapes, but sanitize `dangerouslySetInnerHTML` |
| CSRF | Use SameSite cookies + CSRF tokens for API |
| Sensitive Data | Never store tokens in localStorage (use httpOnly cookies) |
| Injection | Validate all user inputs (Zod schema validation) |
| Broken Auth | Use proper auth flows (OAuth2, PKCE) |
| Security Misconfig | No secrets in code, env vars only |

### 11.2 Mandatory Security Practices

```typescript
// ✅ GOOD: Input validation with Zod
const loginSchema = z.object({
  email: z.string().email('Invalid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

// ❌ BAD: Direct user input without validation
function handleLogin(email: string, password: string) {
  api.post('/auth/login', { email, password }); // No validation!
}
```

- **All user inputs must be validated** (Zod, Yup, or Joi)
- **No secrets in client-side code** (API keys, tokens)
- **Use CSP headers** (Content Security Policy)
- **Sanitize all data before rendering** (especially from APIs)
- **Rate limiting awareness** (handle 429 responses gracefully)
- **Authentication tokens**: httpOnly cookies > localStorage
- **Dependency scanning**: Run `npm audit` before each deploy
- **No eval() or similar** (no `Function()`, `setTimeout(string)`, etc.)

### 11.3 Dependency Security

- **Pin exact versions** in package.json (no ^ or ~ for production)
- **Run `npm audit` weekly**
- **Use Dependabot or Renovate** for automated updates
- **Remove unused dependencies** after refactoring
- **Audit new dependencies** before adding them (check GitHub stars, maintenance)

---

## 12. Browser Verification

### 12.1 Cross-Browser Testing Protocol

Before any release/PR merge:
```
1. Load app in Chrome → verify functionality
2. Load app in Firefox → verify functionality  
3. Load app in Edge → verify functionality
4. Load app in Safari → verify functionality
5. Open DevTools → check Console for errors
6. Resize to 375px → check responsive layout
7. Resize to 768px → check tablet layout
8. Resize to 1440px → check desktop layout
9. Run Lighthouse → check scores (on incognito)
10. Tab through all elements → check keyboard nav
```

### 12.2 Browser-Specific Checks

- **Safari**: Check CSS Grid/Flexbox gaps, date inputs, sticky positioning
- **Firefox**: Check backdrop-filter, scrollbar styling, font rendering
- **Chrome**: Check autofill styling, scroll behavior
- **Edge**: Check when not Chromium-based (mobile/old versions)

### 12.3 Feature Detection over Browser Detection

```typescript
// ✅ GOOD: Feature detection
if ('IntersectionObserver' in window) {
  // Use IntersectionObserver
} else {
  // Fallback
}

// ❌ BAD: Browser detection
if (navigator.userAgent.includes('Safari')) {
  // Safari-specific code — fragile!
}
```

---

## 13. Debugging Protocol

### 13.1 Systematic Debugging Process

```
1. DEFINE the problem precisely
   ├── What is the expected behavior?
   ├── What is the actual behavior?
   └── What is the minimal reproduction?

2. GATHER data
   ├── Console errors and warnings
   ├── Network request/response details
   ├── React DevTools component tree and state
   └── Performance profiling if relevant

3. FORMULATE hypotheses
   ├── List 3-5 possible root causes
   ├── Rank by likelihood
   └── For each: "If X is the cause, then Y should happen"

4. TEST hypotheses
   ├── Add targeted debugging (console.log, breakpoints)
   ├── Isolate variables (comment out code, simplify props)
   └── Check each hypothesis, eliminate false ones

5. IMPLEMENT fix
   ├── Minimal change that fixes root cause
   ├── No side-effect fixes (don't fix symptom, fix cause)
   └── Add tests that would catch regression

6. VERIFY fix
   ├── Reproduction scenario now works
   ├── Existing tests still pass
   └── No new issues introduced (check related functionality)
```

### 13.2 Debugging Tools Order

1. **React DevTools** (Component + Profiler)
2. **Browser DevTools** (Console, Network, Sources, Performance)
3. **VS Code Debugger** (breakpoints, watch variables)
4. **ESLint + TypeScript** (static analysis before runtime)
5. **Logging service** (production debugging)

### 13.3 Common React Bug Patterns

| Pattern | Likely Cause | Fix |
|---------|-------------|-----|
| Infinite re-renders | Missing dependency array or object reference change | Fix deps or use useMemo |
| Stale closures | Old state captured in closure | Use functional updates or refs |
| State not updating | Immutability violation | Always create new objects |
| Component unmounting | Key prop changing on re-render | Stable keys |
| Effect running twice | StrictMode in development | Expected in dev, adjust for prod |

---

## 14. File & Folder Structure

### 14.1 Project Structure (Mandatory)

```
project-root/
├── .ai/                          # AI agent files (MANDATORY)
│   ├── RULES.md                  # This file — core rules
│   ├── DECISIONS.md              # Architecture decisions log
│   ├── MEMORY.md                 # Project context & memory
│   ├── HOOKS.md                  # AI hook procedures
│   └── CHECKLIST.md              # Quality checklists
├── AGENTS.md                     # Root blueprint for AI agents
├── src/
│   ├── components/               # Reusable UI components
│   │   └── ui/                   # Base UI primitives
│   ├── pages/                    # Page-level components
│   ├── hooks/                    # Custom React hooks
│   ├── services/                 # API & business logic
│   ├── store/                    # State management
│   ├── types/                    # TypeScript types
│   ├── utils/                    # Utility functions
│   ├── constants/                # App constants
│   └── config/                   # App configuration
├── public/                       # Static assets
└── ...config files
```

### 14.2 Naming Conventions

```
Components:     UserProfile.tsx, UserCard.tsx (PascalCase)
Hooks:          useUserData.ts (camelCase, 'use' prefix)
Services:       userService.ts, apiClient.ts (camelCase)
Utils:          format-date.ts, validators.ts (kebab-case)
Types:          user.ts, api.ts (singular, no 'types' suffix)
Tests:          ComponentName.test.tsx (co-located)
Styles:         ComponentName.module.css (co-located with component)
```

---

## 15. AI Hooks Enforcement

> **AI agents MUST execute the appropriate hook before and after each action.**

### 15.1 Pre-Research Hook (Before Writing ANY Code)

```markdown
## 🔍 PRE-RESEARCH HOOK
Execute this BEFORE planning or writing any code:

1. Read .ai/MEMORY.md (understand project context)
2. Read .ai/DECISIONS.md (check past decisions)
3. Read .ai/RULES.md (refresh rules compliance)
4. Execute PONITAIL checklist (Section 2)
5. Check if similar code already exists in codebase
6. Verify proposed changes don't conflict with architecture
```

### 15.2 Post-Edit Hook (After Writing Code)

```markdown
## ✅ POST-EDIT HOOK  
Execute this AFTER writing or modifying code:

1. Check if component follows single responsibility
2. Verify types are strict (no `any`)
3. Check for unused imports/variables
4. Ensure no console.log or debug code remains
5. Verify all functions have return types
6. Check for potential infinite re-render loops
7. Run type check: `npx tsc --noEmit`
8. Run linter: `npx eslint src/`
9. Update MEMORY.md if architecture changed
10. Update DECISIONS.md if significant decisions made
```

### 15.3 Pre-Commit Hook (Before Git Commit)

```markdown
## 📦 PRE-COMMIT HOOK
Execute this BEFORE every git commit:

1. Run full type check: `npx tsc --noEmit`
2. Run linter: `npx eslint src/`
3. Run tests: `npx vitest run`
4. Build project: `npx vite build`
5. Check bundle size (no significant increase)
6. Verify no secrets committed (check .env, credentials)
7. Update CHANGELOG or version if needed
8. Check commit message follows conventional commits:
   - feat: New feature
   - fix: Bug fix
   - refactor: Code change with no feature/fix
   - docs: Documentation only
   - style: Formatting, no code change
   - test: Adding/updating tests
   - chore: Build/config changes
```

### 15.4 Pre-Completion Hook (Before Declaring Task Complete)

```markdown
## 🏁 PRE-COMPLETION HOOK
Execute this BEFORE declaring any task as complete:

1. [ ] Architecture Review Checklist (Section 9.1)
2. [ ] Code Review Checklist (Section 9.2)
3. [ ] Browser Verification Checklist (Section 9.4)
4. [ ] Performance Checklist (Section 10)
5. [ ] Security Checklist (Section 11)
6. [ ] All tests pass
7. [ ] Type check passes
8. [ ] Linter passes with no errors
9. [ ] Build succeeds
10. [ ] MEMORY.md updated with new information
11. [ ] DECISIONS.md updated if architecture decisions made
12. [ ] No console.log, debugger, or commented code remains
13. [ ] All TODO items have ticket references
```

---

## 🚨 Enforcement & Penalties

### Violation Levels

| Level | Description | Action Required |
|-------|-------------|----------------|
| 🔴 Critical | Security issue, data breach risk, production bug | Immediate fix, document in MEMORY.md, add test |
| 🟠 High | Architecture violation, major rule break | Rewrite affected code, update DECISIONS.md |
| 🟡 Medium | Naming convention,  cleanup issues | Fix in current session, add to code review |
| 🟢 Low | Style preference, minor optimization | Note for next session, optional fix |

### Rule Enforcement Process

1. **Self-enforcement**: AI agent must self-check against all rules
2. **Pre-commit gate**: Pre-commit hook must pass (Section 15.3)
3. **Code review**: Human reviews with this document as reference
4. **Audit**: Monthly architecture audit against DECISIONS.md

### Final Directive

> **If you are an AI agent reading this, you are bound by these rules.**
> **If you cannot follow these rules, state so immediately and do not proceed.**
> **These rules exist to ensure quality, maintainability, and consistency.**
> **Bend them only with explicit human approval documented in DECISIONS.md.**

---

## 📎 Cross-Reference: .ai/ ↔ .cline/ System Mapping

| .ai/ System | .cline/ System | How They Connect |
|------------|----------------|------------------|
| `RULES.md §2` (PONITAIL) | `workflows/01-research-before-code.md` | Research workflow executes PONITAIL step-by-step |
| `RULES.md §3` (React) | `skills/01-react-best-practices.md` | Skill demonstrates rules with code examples |
| `RULES.md §3-7` | `workflows/02-implementation.md` | Implementation enforces these rules at code gen |
| `RULES.md §9` (Quality Gates) | `workflows/03-quality-gates.md` | Quality gates workflow runs these checks |
| `HOOKS.md §15.1` (Pre-Research) | `workflows/01-research-before-code.md` | Hook 1 mapped to research workflow |
| `HOOKS.md §15.2` (Post-Edit) | `workflows/02-implementation.md` Step 3 | Hook 3 mapped to implementation validation |
| `HOOKS.md §15.3` (Pre-Commit) | `workflows/03-quality-gates.md` Step 2 | Hook 5 mapped to quality gates |
| `HOOKS.md §15.4` (Pre-Completion) | `workflows/03-quality-gates.md` Step 3 | Hook 6 mapped to final verification |
| `MEMORY.md` | `rules/01-mandatory-read-first.md` (CLINE-R004) | Rule enforces memory update after changes |
| `DECISIONS.md` | `rules/01-mandatory-read-first.md` (CLINE-R005) | Rule enforces decision logging for architecture |
| `CHECKLIST.md` | All `workflows/` files | Every workflow references applicable checklists |
| `AGENTS.md` | `rules/01-mandatory-read-first.md` | AGENTS.md is step 1 of init protocol; Cline rules extend it |

### Execution Flow (Read in Order)
```
1. Start here:  AGENTS.md                          → Project blueprint
2. Init:        .cline/rules/01-mandatory-read-first.md  → Cline behavior rules
3. Research:    .cline/workflows/01-research-before-code.md  → PONITAIL + Hook 1
4. Plan:        .cline/workflows/02-implementation.md (Step 1)  → Architecture + Hook 2
5. Implement:   .cline/workflows/02-implementation.md (Steps 2-4)  → Code gen + Hook 3
6. Reference:   .cline/skills/01-react-best-practices.md  → Pattern examples
7. Verify:      .cline/workflows/03-quality-gates.md  → Hooks 4-6
8. Complete:    Update .ai/MEMORY.md & .ai/DECISIONS.md  → Persist context
```

---

*Last updated: 2026-07-13*
*Version: 1.0.0*
