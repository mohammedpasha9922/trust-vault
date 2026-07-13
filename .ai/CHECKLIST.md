# ✅ Quality Checklists Compendium

> **Central repository of all quality checklists referenced in RULES.md.**
> **Purpose**: Quick access to run any checklist without searching through RULES.md.
> **Usage**: Copy the relevant checklist into your task context and check items off.

---

## Table of Contents

1. [PONITAIL Research Checklist](#1-ponitail-research-checklist)
2. [Architecture Review Checklist](#2-architecture-review-checklist)
3. [Code Review Checklist](#3-code-review-checklist)
4. [Browser Verification Checklist](#4-browser-verification-checklist)
5. [Performance Checklist](#5-performance-checklist)
6. [Security Checklist](#6-security-checklist)
7. [Accessibility Checklist](#7-accessibility-checklist)
8. [API Design Checklist](#8-api-design-checklist)
9. [Testing Checklist](#9-testing-checklist)
10. [Deployment Checklist](#10-deployment-checklist)

---

## 1. PONITAIL Research Checklist

> **Execute BEFORE writing any code. Source: RULES.md §2**

```markdown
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
```

---

## 2. Architecture Review Checklist

> **Execute BEFORE starting implementation. Source: RULES.md §9.1**

```markdown
- [ ] Does the design follow the layer architecture (RULES.md §6)?
- [ ] Are components at the right level of abstraction?
- [ ] Is the data flow unidirectional and clear?
- [ ] Are state dependencies explicit and minimal?
- [ ] Could this be simpler? (KISS check)
- [ ] Does this scale? (What happens at 10x usage?)
- [ ] Is this testable? Can we mock dependencies?
- [ ] Are there any forbidden patterns (RULES.md §7.4)?
- [ ] Is the API design consistent with existing patterns?
- [ ] Have we checked DECISIONS.md and MEMORY.md for context?
- [ ] Is the component hierarchy clear (parent/child)?
- [ ] Is state management at the right level (local/context/global)?
- [ ] Are error boundaries planned at appropriate levels?
- [ ] Is the loading/error/empty state strategy defined?
```

---

## 3. Code Review Checklist

> **Execute BEFORE committing. Source: RULES.md §9.2**

```markdown
### Structure & Architecture
- [ ] Component follows single responsibility principle
- [ ] One component = one file
- [ ] Component < 200 lines
- [ ] Function < 30 lines
- [ ] Props < 5 parameters (use composition if more)
- [ ] No logic in render (extracted to hooks/utils)

### TypeScript & Types
- [ ] No `any` types
- [ ] No `// @ts-ignore` or `@ts-expect-error`
- [ ] No unnecessary `as` type casts
- [ ] All functions have explicit return types
- [ ] Props interface/type is defined and exported
- [ ] Generics used where appropriate

### Clean Code
- [ ] No dead code, commented code, or console.log
- [ ] No debugger statements
- [ ] No magic numbers or strings (use constants)
- [ ] No nested ternary operators in JSX
- [ ] No inline styles (use CSS modules/Tailwind)
- [ ] Imports are organized and unused imports removed
- [ ] File naming follows conventions (RULES.md §14.2)

### React Best Practices
- [ ] Component renders are pure (no side effects in render)
- [ ] useEffect has proper dependency array
- [ ] useEffect has cleanup function (if needed)
- [ ] No conditional hook calls
- [ ] Event handlers use useCallback if passed as prop to memoized child
- [ ] State updates use functional form when depending on previous state

### Error Handling
- [ ] Error handling is complete (no uncaught promises)
- [ ] Custom error classes used (not generic Error)
- [ ] Error boundaries in place for new components
- [ ] User-facing errors are human-readable
- [ ] API errors are handled at service layer

### Accessibility
- [ ] All images have alt text
- [ ] Interactive elements have aria labels
- [ ] Keyboard navigation works (tab order, focus management)
- [ ] Color contrast meets WCAG AA standards
- [ ] Form inputs have associated labels

### Performance
- [ ] No unnecessary re-renders (check parent re-renders)
- [ ] Lazy loading for route-level components
- [ ] List virtualization for lists > 100 items
- [ ] Debounced search inputs (300ms+)
- [ ] Bundle size impact considered

### Testing
- [ ] Tests are written for new logic
- [ ] Edge cases covered: success, loading, error, empty
- [ ] Test names describe behavior, not implementation
- [ ] No skipped tests without documented reason
```

---

## 4. Browser Verification Checklist

> **Execute BEFORE release/PR merge. Source: RULES.md §9.4**

```markdown
### Cross-Browser
- [ ] Chrome (latest 2 versions)
- [ ] Firefox (latest 2 versions)
- [ ] Edge (latest 2 versions)
- [ ] Safari (latest 2 versions — especially for iOS)

### Mobile
- [ ] Chrome on Android
- [ ] Safari on iOS
- [ ] Touch interactions work (tap, swipe, long-press)

### Responsive Design
- [ ] 320px (small mobile)
- [ ] 375px (iPhone)
- [ ] 768px (tablet)
- [ ] 1024px (small desktop)
- [ ] 1440px (large desktop)
- [ ] 1920px+ (ultrawide)

### DevTools Checks
- [ ] Console: no errors or warnings
- [ ] Network: all API calls succeed, no CORS issues
- [ ] Performance: no layout thrashing, no long tasks
- [ ] Coverage: no unused CSS/JS (if applicable)

### Lighthouse Scores (Incognito)
- [ ] Performance ≥ 90
- [ ] Accessibility ≥ 90
- [ ] Best Practices ≥ 90
- [ ] SEO ≥ 90

### Interaction Testing
- [ ] Keyboard navigation: tab through all interactive elements
- [ ] Focus indicators visible
- [ ] Screen reader: basic screen reader testing
- [ ] Zoom: page works at 200% zoom
- [ ] Reduced motion: animations respect prefers-reduced-motion
```

---

## 5. Performance Checklist

> **Execute for performance-sensitive changes. Source: RULES.md §10**

```markdown
### Build Performance
- [ ] Code splitting at route level (lazy loading)
- [ ] Tree shaking enabled (Vite default)
- [ ] Bundle size < 200KB gzipped (initial load)
- [ ] CSS purging configured (if using Tailwind)
- [ ] No large dependencies added without justification

### Runtime Performance
- [ ] FCP < 1.5s
- [ ] LCP < 2.5s
- [ ] FID < 100ms
- [ ] CLS < 0.1
- [ ] TTI < 3.5s
- [ ] Component render time < 16ms (60fps)

### Optimization Applied (if needed)
- [ ] Memoization only where profiling proves benefit
- [ ] Virtual scrolling for long lists
- [ ] Debouncing/throttling for frequent events
- [ ] Image optimization (WebP, lazy loading, proper dimensions)
- [ ] CSS contain for isolated components
- [ ] Web Workers for heavy computations
- [ ] Resource hints (preload, prefetch, preconnect)

### Network Performance
- [ ] API response caching configured (React Query stale times)
- [ ] Request deduplication in place
- [ ] Pagination for large datasets
- [ ] Optimistic updates for better UX
- [ ] Prefetching for anticipated user actions

### Profiling
- [ ] Profiled before optimizing (measure, don't guess)
- [ ] No premature optimization
- [ ] Performance regression checked against baseline
```

---

## 6. Security Checklist

> **Execute for security-sensitive changes. Source: RULES.md §11**

```markdown
### OWASP Top 10 Checks
- [ ] XSS: All user content is sanitized before rendering
- [ ] CSRF: API uses SameSite cookies or CSRF tokens
- [ ] Sensitive Data: No tokens in localStorage (use httpOnly cookies)
- [ ] Injection: All user inputs validated (Zod schema)
- [ ] Broken Auth: Proper auth flows (OAuth2, PKCE)
- [ ] Security Misconfig: No secrets in code

### Input Validation
- [ ] All user inputs validated with schema (Zod/Yup/Joi)
- [ ] File uploads validated (type, size, content)
- [ ] URL parameters validated
- [ ] API responses validated before use

### Authentication & Authorization
- [ ] Auth tokens stored in httpOnly cookies (not localStorage)
- [ ] API routes check authorization
- [ ] Session timeout configured
- [ ] Logout invalidates tokens

### Data Protection
- [ ] No sensitive data in URL parameters
- [ ] No sensitive data in console.log
- [ ] No secrets in client-side code
- [ ] CSP headers configured
- [ ] HTTPS enforced

### Dependency Security
- [ ] npm audit run (no critical vulnerabilities)
- [ ] Dependencies pinned to exact versions
- [ ] No unused dependencies
- [ ] New dependencies audited (GitHub stars, maintenance)

### Code Security
- [ ] No eval() or similar (Function(), setTimeout(string))
- [ ] No dangerouslySetInnerHTML without sanitization
- [ ] Rate limiting awareness (handle 429 responses)
- [ ] Error messages don't leak sensitive info
```

---

## 7. Accessibility Checklist

> **Execute for UI changes. Based on WCAG 2.1 AA standards.**

```markdown
### Perceivable
- [ ] All images have meaningful alt text
- [ ] Decorative images have alt=""
- [ ] Color is not the only way to convey information
- [ ] Color contrast ratio ≥ 4.5:1 for normal text
- [ ] Color contrast ratio ≥ 3:1 for large text
- [ ] Text can be resized up to 200% without loss of content

### Operable
- [ ] All functionality available via keyboard
- [ ] No keyboard traps
- [ ] Focus order follows visual order
- [ ] Focus indicators are visible (not outline: none)
- [ ] Skip navigation link present
- [ ] Motion/animation respects prefers-reduced-motion
- [ ] No content flashes more than 3 times per second

### Understandable
- [ ] Page has meaningful title
- [ ] Form inputs have associated labels
- [ ] Error messages are descriptive
- [ ] Language attribute set on HTML element
- [ ] Navigation is consistent across pages
- [ ] Components behave predictably

### Robust
- [ ] ARIA attributes used correctly (when needed)
- [ ] Custom components have appropriate ARIA roles
- [ ] Semantic HTML used (not div soup)
- [ ] Landmarks used (header, nav, main, footer)
```

---

## 8. API Design Checklist

> **Execute when designing or modifying API endpoints. Source: RULES.md §8**

```markdown
### RESTful Conventions
- [ ] Semantic HTTP methods used (GET/POST/PUT/PATCH/DELETE)
- [ ] Plural resource names (/users, not /user)
- [ ] Nested routes for relationships (/users/:id/posts)
- [ ] API versioned (/api/v1/users)
- [ ] Consistent error response format
- [ ] Consistent pagination format

### API Client
- [ ] Centralized API client class (not fetch in components)
- [ ] All API calls go through service layer
- [ ] API responses are typed (no `any`)
- [ ] Request cancellation for unmounted components
- [ ] Request/response interceptors for auth, logging
- [ ] Retry logic for network failures (max 3, exponential backoff)

### Error Handling
- [ ] Loading state handled
- [ ] Error state handled
- [ ] Empty state handled
- [ ] Success state handled
- [ ] Optimistic updates with rollback on failure
- [ ] Global error boundary at app root
- [ ] Per-page error boundary for isolated errors

### Data Flow
- [ ] Unidirectional data flow
- [ ] No direct mutation of props or external state
- [ ] Callbacks for child-to-parent communication
- [ ] Services are stateless
```

---

## 9. Testing Checklist

> **Execute when writing or reviewing tests.**

```markdown
### Test Structure
- [ ] Tests are co-located with source files (__tests__/)
- [ ] Test file name matches component name (Component.test.tsx)
- [ ] Test suite describes the component/function
- [ ] Test names describe expected behavior, not implementation

### Coverage
- [ ] Happy path tested
- [ ] Error/edge cases tested
- [ ] Loading state tested
- [ ] Empty state tested
- [ ] Boundary conditions tested
- [ ] Async behavior tested (with proper await/act)

### Test Quality
- [ ] No shared mutable state between tests
- [ ] Tests are isolated (cleanup after each test)
- [ ] No test is skipped without documented reason
- [ ] No test is flaky (deterministic)
- [ ] Mocks are minimal and focused
- [ ] Integration tests for critical user flows

### Testing Tools
- [ ] Vitest for unit/integration tests
- [ ] React Testing Library for component tests
- [ ] MSW (Mock Service Worker) for API mocking
- [ ] Playwright/Cypress for E2E tests (if applicable)
```

---

## 10. Deployment Checklist

> **Execute BEFORE every deployment.**

```markdown
### Pre-Deployment
- [ ] All tests pass (npx vitest run)
- [ ] Type check passes (npx tsc --noEmit)
- [ ] Linter passes (npx eslint src/)
- [ ] Build succeeds (npx vite build)
- [ ] Bundle size checked (no unexpected increase)
- [ ] npm audit passed (no critical vulnerabilities)
- [ ] Environment variables configured
- [ ] Feature flags configured (if applicable)

### Deployment
- [ ] Database migrations run (if applicable)
- [ ] CDN cache purged (if applicable)
- [ ] DNS records updated (if applicable)
- [ ] SSL certificates valid

### Post-Deployment
- [ ] Smoke test in production
- [ ] Monitoring dashboards checked
- [ ] Error tracking (Sentry/LogRocket) checked
- [ ] Performance metrics checked
- [ ] Rollback plan documented
```

---

## Quick Reference: Which Checklist to Use

| Situation | Checklist(s) |
|-----------|-------------|
| Starting a new feature | PONITAIL (1) + Architecture Review (2) |
| Writing code | Code Review (3) |
| Adding UI | Accessibility (7) + Browser Verification (4) |
| Performance-sensitive change | Performance (5) |
| Auth/data handling | Security (6) |
| Creating API endpoints | API Design (8) |
| Writing tests | Testing (9) |
| Before commit | Code Review (3) |
| Before PR/merge | All applicable checklists |
| Before deploy | Deployment (10) |

---

*Last updated: 2026-07-13*
*Version: 1.0.0*