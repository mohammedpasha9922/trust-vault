# ⚛️ React Best Practices Skill

> **Cline skill for writing high-quality React components.**

---

## Component Patterns

### 1. Functional Components Only
```tsx
// ✅ GOOD
function UserCard({ user, onEdit }: UserCardProps) {
  return <div>{user.name}</div>;
}

// ❌ AVOID
class UserCard extends React.Component<UserCardProps> {
  render() {
    return <div>{this.props.user.name}</div>;
  }
}
```

### 2. Composition over Inheritance
```tsx
// ✅ GOOD: Compose small components
function UserProfile({ user }: UserProfileProps) {
  return (
    <Card>
      <UserAvatar user={user} />
      <UserDetails user={user} />
      <UserActions user={user} />
    </Card>
  );
}
```

### 3. Props Interface Every Time
```tsx
// ✅ GOOD: Always define props
interface ButtonProps {
  label: string;
  variant: 'primary' | 'secondary';
  onClick: () => void;
  disabled?: boolean;
}

function Button({ label, variant, onClick, disabled }: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant}`}
      onClick={onClick}
      disabled={disabled}
    >
      {label}
    </button>
  );
}
```

### 4. Extract Logic to Custom Hooks
```tsx
// ✅ GOOD: Component is pure UI
function UsersList() {
  const { users, loading, error } = useUsers();
  
  if (loading) return <Spinner />;
  if (error) return <ErrorFallback error={error} />;
  return <UsersGrid users={users} />;
}
```

### 5. Event Handlers Pattern
```tsx
// ✅ GOOD: Named handlers, not inline
function Form() {
  const handleSubmit = useCallback((e: FormEvent) => {
    e.preventDefault();
    // ... logic
  }, []);

  return <form onSubmit={handleSubmit}>...</form>;
}
```

---

## State Management Decision Tree

```
Is the state used by only one component?
├── Yes → useState
└── No → Is it used by a parent and children?
    ├── Yes → Lifted state (prop drilling < 3 levels)
    └── No → Is it server data?
        ├── Yes → TanStack Query / SWR
        └── No → Is it global app state?
            ├── Yes → Zustand / Context
            └── No → Keep local
```

---

## Common Anti-Patterns to Catch

| Anti-Pattern | Why It's Bad | Fix |
|-------------|--------------|-----|
| `useState` for derived data | State gets out of sync | Use `useMemo` |
| Props drilling > 3 levels | Hard to maintain | Composition / Context |
| `useEffect` for derived state | Extra re-render | Compute during render |
| Inline functions in JSX | New reference each render | Extract to `useCallback` |
| Large useEffect deps array | Hard to reason about | Split into multiple effects |
| State mutation | React won't re-render | Immutable updates |

---

## Performance Tricks (When Profiling Proves Needed)

```tsx
// 1. React.memo for pure components
const ExpensiveList = React.memo(function ExpensiveList({ items }: {
  items: Item[];
}) {
  return items.map(item => <ExpensiveItem key={item.id} item={item} />);
});

// 2. Virtualization for long lists
import { useVirtualizer } from '@tanstack/react-virtual';

// 3. Lazy loading routes
const Dashboard = React.lazy(() => import('./pages/Dashboard'));
```

---

## Connected To

| System | File | Connection |
|--------|------|------------|
| `.ai/RULES.md §3` | React Best Practices | Detailed rules this skill demonstrates |
| `.ai/RULES.md §3.4` | Performance Rules | Lazy loading, virtualization, memo patterns |
| `.ai/RULES.md §4` | DRY Principles | Code extraction decision tree, component reuse |
| `.ai/RULES.md §5` | Clean Code | Naming conventions, function rules |
| `.ai/RULES.md §7` | Architecture & Design | Composition patterns, atomic design |
| `.cline/rules/01-mandatory-read-first.md` | Cline Rules | CLINE-R010 (component limits: 200 lines, 5 props) |
| `.cline/workflows/02-implementation.md` | Implementation Workflow | Step 2 code generation references this skill |

*Maps to: .ai/RULES.md §3 (React Best Practices), §4 (DRY), §5 (Clean Code)*
*Last updated: 2026-07-13*
