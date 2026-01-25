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

**Target Versions (as of Jan 2026):**
| Tool | Version |
|------|---------|
| ESLint | 9.x (flat config) |
| typescript-eslint | 8.x |
| Prettier | 3.x |
| TypeScript | 5.x |

**ESLint Config (v9+ Flat Config):**
We use `eslint.configs.recommended`, `tseslint.configs.recommended`, and `eslint-plugin-react-hooks`.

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

**Note:** ESLint 9+ uses the new "flat config" format (`eslint.config.mjs`) instead of the legacy `.eslintrc.*` format.

| Task | File | Description |
|------|------|-------------|
| [ ] **0.4.1** | `eslint.config.mjs` | Root ESLint flat config |
| [ ] **0.4.2** | `packages/eslint-config/base.mjs` | Shared base config |
| [ ] **0.4.3** | `packages/eslint-config/react.mjs` | React-specific config |
| [ ] **0.4.4** | `.prettierrc.json` | Prettier configuration |
| [ ] **0.4.5** | `.editorconfig` | Editor settings |

### ESLint Flat Config (ESLint 9+)

```javascript
// eslint.config.mjs
// @ts-check
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactPlugin from 'eslint-plugin-react';
import reactHooksPlugin from 'eslint-plugin-react-hooks';
import prettierConfig from 'eslint-config-prettier';

export default tseslint.config(
  // Base configs
  eslint.configs.recommended,
  ...tseslint.configs.recommended,

  // React
  {
    plugins: {
      react: reactPlugin,
      'react-hooks': reactHooksPlugin,
    },
    rules: {
      ...reactHooksPlugin.configs.recommended.rules,
    },
  },

  // Custom rules
  {
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/explicit-function-return-type': ['warn', {
        allowExpressions: true,
        allowTypedFunctionExpressions: true,
      }],
      '@typescript-eslint/no-explicit-any': 'error',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },

  // Prettier must be last (disables conflicting rules)
  prettierConfig,
);
```

### Required Packages

```bash
pnpm add -D eslint typescript-eslint @eslint/js eslint-plugin-react eslint-plugin-react-hooks eslint-config-prettier prettier
```

### Prettier Configuration

```json
// .prettierrc.json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "plugins": ["prettier-plugin-tailwindcss"]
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

## 0.6 Local Development Environment

**Goal:** Run `docker compose up` to start the entire development stack with hot-reload.

| Task | File | Description |
|------|------|-------------|
| [ ] **0.6.1** | `docker-compose.yml` | Docker Compose configuration |
| [ ] **0.6.2** | `Dockerfile.dev` | Development Dockerfile for Next.js |
| [ ] **0.6.3** | `.env.example` | Environment variable template |

### Docker Compose Configuration

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    container_name: gpd-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-gpd}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-gpd_dev_password}
      POSTGRES_DB: ${POSTGRES_DB:-gpd_dev}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-gpd}"]
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    container_name: gpd-app
    restart: unless-stopped
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://${POSTGRES_USER:-gpd}:${POSTGRES_PASSWORD:-gpd_dev_password}@postgres:5432/${POSTGRES_DB:-gpd_dev}
      NEXT_TELEMETRY_DISABLED: 1
    ports:
      - "3000:3000"
    volumes:
      # Mount source code for hot-reload
      - .:/app
      # Preserve node_modules from container (don't override with host)
      - /app/node_modules
      - /app/.next
    depends_on:
      postgres:
        condition: service_healthy
    command: pnpm dev

volumes:
  postgres_data:
```

### Development Dockerfile

```dockerfile
# Dockerfile.dev
FROM node:22-alpine

# Install pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

WORKDIR /app

# Install dependencies first (for layer caching)
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/*/package.json ./packages/
COPY apps/*/package.json ./apps/

RUN pnpm install --frozen-lockfile

# Copy source code (mounted as volume in dev, but needed for initial build)
COPY . .

EXPOSE 3000

CMD ["pnpm", "dev"]
```

### Environment Template

```bash
# .env.example

# Database (for local Docker development)
POSTGRES_USER=gpd
POSTGRES_PASSWORD=gpd_dev_password
POSTGRES_DB=gpd_dev
DATABASE_URL=postgres://gpd:gpd_dev_password@localhost:5432/gpd_dev

# Supabase (for production/staging - get from Supabase dashboard)
# NEXT_PUBLIC_SUPABASE_URL=
# NEXT_PUBLIC_SUPABASE_ANON_KEY=
# SUPABASE_SERVICE_ROLE_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Usage

```bash
# Start everything
docker compose up

# Start in background
docker compose up -d

# View logs
docker compose logs -f app

# Stop
docker compose down

# Reset database (removes volume)
docker compose down -v
```

### Required Versions

| Tool | Version |
|------|---------|
| Docker | 24.x+ |
| Docker Compose | 2.x (v2 plugin) |
| Node.js | 22.x LTS |
| pnpm | 9.x |

---

## Verification Checklist

Before moving to Phase 1:

- [ ] PRD complete with all user stories
- [ ] Coding standards documented
- [ ] ESLint/Prettier configs created
- [ ] Git workflow defined
- [ ] ADRs written for key decisions
- [ ] Docker Compose runs successfully (`docker compose up`)
- [ ] Next.js hot-reload works with mounted code
