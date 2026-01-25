# Phase 0: Foundation & Standards

**Dependencies:** None
**Goal:** Establish all documentation, conventions, and standards before writing code.

---

## 0.1 Documentation & Specifications

| Task | File | Description |
|------|------|-------------|
| [x] **0.1.1** | `plan/specs/PRD.md` | Complete product requirements document |
| [ ] **0.1.2** | `docs/specifications/API-SPEC.md` | Full API endpoint specification |
| [ ] **0.1.3** | `docs/specifications/DATA-MODEL.md` | Database schema documentation |

---

## 0.2 Architecture Decision Records

| Task | File | Decision |
|------|------|----------|
| [ ] **0.2.1** | `docs/architecture/ADR/001-monorepo-structure.md` | Turborepo + pnpm workspaces |
| [ ] **0.2.2** | `docs/architecture/ADR/002-database-choice.md` | PostgreSQL via Supabase + TypeORM |
| [ ] **0.2.3** | `docs/architecture/ADR/003-auth-strategy.md` | Supabase Auth with JWT |
| [ ] **0.2.4** | `docs/architecture/ADR/004-realtime-sync.md` | Supabase Realtime channels |
| [ ] **0.2.5** | `docs/architecture/ADR/005-scd-type-2-implementation.md` | Trigger-based history tables |

---

## 0.3 Coding Standards & Conventions

### Standards Basis

Our coding standards are based on widely-adopted industry standards:

| Category | Standard | Reference |
|----------|----------|-----------|
| **TypeScript** | TypeScript Strict Mode + ESLint recommended | [typescript-eslint](https://typescript-eslint.io/) |
| **React** | React Hooks Rules + Airbnb React Guide | [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) |
| **Formatting** | Prettier defaults | [Prettier](https://prettier.io/) |
| **Naming** | Based on Google TypeScript Style | [Google TS Guide](https://google.github.io/styleguide/tsguide.html) |
| **API Design** | REST conventions + JSON:API inspired | [JSON:API](https://jsonapi.org/) |

**ESLint Config:**
We extend `eslint:recommended`, `@typescript-eslint/recommended`, and `plugin:react-hooks/recommended`.

---

### TypeScript Standards

```typescript
// tsconfig.json strict settings
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

**Rules:**
- Strict mode enabled (no implicit any)
- Never use `any` type - use `unknown` if type is truly unknown
- Prefer interfaces over types for object shapes
- Use enums sparingly - prefer const objects with `as const`
- Explicit return types on exported functions
- Use `readonly` for arrays/objects that shouldn't be mutated

---

### React Standards (Airbnb-based)

**Rules:**
- Functional components only (no class components)
- Hooks must be at the top of the component
- Props destructured in function parameters
- Named exports only (no default exports)
- Co-locate tests with components (`Component.test.tsx`)
- One component per file

**Component Structure:**
```typescript
// 1. Imports (external, then internal, then styles)
import { useState } from 'react';
import { cn } from '@/lib/utils';
import type { Task } from '@repo/shared/types';

// 2. Types
interface TaskCardProps {
  task: Task;
  onClick?: (task: Task) => void;
  className?: string;
}

// 3. Component (named export)
export function TaskCard({ task, onClick, className }: TaskCardProps) {
  // 4. Hooks at top
  const [isHovered, setIsHovered] = useState(false);

  // 5. Handlers
  const handleClick = () => onClick?.(task);

  // 6. Render
  return (
    <div className={cn('...', className)} onClick={handleClick}>
      {task.title}
    </div>
  );
}
```

---

### Naming Conventions (Google TS Style)

**Files & Folders:**
| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase.tsx | `TaskCard.tsx` |
| Hooks | camelCase.ts | `useTasks.ts` |
| Utilities | camelCase.ts | `formatDate.ts` |
| Types | camelCase.ts | `task.ts` |
| Constants | SCREAMING_SNAKE | `MAX_POMODOROS` |

**Variables & Functions:**
| Type | Convention | Example |
|------|------------|---------|
| Variables | camelCase | `taskCount` |
| Functions | camelCase, verb prefix | `createTask`, `getUser` |
| Booleans | is/has/should prefix | `isLoading`, `hasError` |
| Event handlers | handle prefix | `handleClick`, `handleSubmit` |
| Async functions | verb prefix | `fetchTasks`, `saveTask` |

**React Specific:**
| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `TaskCard` |
| Props interfaces | ComponentNameProps | `TaskCardProps` |
| Context | ComponentNameContext | `AuthContext` |
| Hooks | use prefix | `useAuth`, `useTasks` |
| Stores | use prefix + Store | `useTaskStore` |

**API:**
| Type | Convention | Example |
|------|------------|---------|
| Endpoints | kebab-case | `/api/v1/task-history` |
| Query params | camelCase | `?pageSize=20` |
| Request/Response | camelCase | `{ taskId: "..." }` |
| Database columns | snake_case | `created_at` |

---

### API Conventions (REST + JSON:API inspired)

**Response Format:**
```typescript
// Success
{
  data: T | T[],
  meta?: {
    pagination?: {
      page: number,
      pageSize: number,
      totalPages: number,
      totalCount: number
    }
  }
}

// Error
{
  error: {
    code: string,       // Machine-readable: "VALIDATION_ERROR"
    message: string,    // Human-readable: "Invalid request"
    details?: unknown,  // Additional context
    requestId: string   // For debugging
  }
}
```

**HTTP Status Codes:**
| Code | Usage |
|------|-------|
| 200 | Success (GET, PATCH) |
| 201 | Created (POST) |
| 204 | No Content (DELETE) |
| 400 | Validation Error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 429 | Rate Limited |
| 500 | Server Error |

---

### Git Workflow

**Branch Naming:**
```
feature/AUTH-01-user-registration
fix/INB-03-modal-not-closing
refactor/task-repository
```

**Commit Messages (Conventional Commits):**
```
feat(auth): add user registration endpoint
fix(inbox): resolve modal close on escape
refactor(tasks): extract repository pattern
test(pomodoro): add timer completion tests
docs(readme): update setup instructions
```

**PR Process:**
1. Create feature branch from `main`
2. Make changes, commit with conventional commits
3. Open PR with description referencing story ID
4. Ensure tests pass
5. Request review
6. Squash merge to main

---

## 0.4 ESLint & Prettier Configuration

| Task | File | Description |
|------|------|-------------|
| [ ] **0.4.1** | `packages/eslint-config/base.js` | Base ESLint rules |
| [ ] **0.4.2** | `packages/eslint-config/react.js` | React-specific rules |
| [ ] **0.4.3** | `.prettierrc` | Prettier configuration |
| [ ] **0.4.4** | `.editorconfig` | Editor settings |

### ESLint Base Configuration

```javascript
// packages/eslint-config/base.js
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier', // Must be last
  ],
  rules: {
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/explicit-function-return-type': ['warn', {
      allowExpressions: true,
      allowTypedFunctionExpressions: true,
    }],
    '@typescript-eslint/no-explicit-any': 'error',
    'no-console': ['warn', { allow: ['warn', 'error'] }],
  },
};
```

### Prettier Configuration

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

---

## 0.5 Project Templates

| Task | File | Description |
|------|------|-------------|
| [ ] **0.5.1** | `docs/templates/COMPONENT.md` | React component template |
| [ ] **0.5.2** | `docs/templates/API-ROUTE.md` | Next.js API route template |
| [ ] **0.5.3** | `docs/templates/HOOK.md` | Custom hook template |
| [ ] **0.5.4** | `docs/templates/ENTITY.md` | TypeORM entity template |

---

## Verification Checklist

Before moving to Phase 1:

- [ ] PRD complete with all user stories
- [ ] Coding standards documented
- [ ] ESLint/Prettier configs created
- [ ] Git workflow defined
- [ ] ADRs written for key decisions
