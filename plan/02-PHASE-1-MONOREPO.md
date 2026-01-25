# Phase 1: Monorepo Setup & Tooling

**Dependencies:** Phase 0
**Goal:** Set up the complete monorepo structure with all tooling configured.

---

## 1.1 Initialize Monorepo

| Task | File | Description |
|------|------|-------------|
| [ ] **1.1.1** | `package.json` | Root package.json with workspace config |
| [ ] **1.1.2** | `pnpm-workspace.yaml` | Define workspace packages |
| [ ] **1.1.3** | `turbo.json` | Build pipeline configuration |
| [ ] **1.1.4** | `.gitignore` | Expanded for monorepo |
| [ ] **1.1.5** | `.npmrc` | pnpm settings |

### Root package.json

```json
{
  "name": "getting-pomodoros-done",
  "private": true,
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "lint": "turbo lint",
    "typecheck": "turbo typecheck",
    "test": "turbo test",
    "test:e2e": "turbo test:e2e",
    "clean": "turbo clean && rm -rf node_modules",
    "db:generate": "pnpm --filter @repo/web drizzle-kit generate",
    "db:migrate": "pnpm --filter @repo/web drizzle-kit migrate",
    "db:studio": "pnpm --filter @repo/web drizzle-kit studio",
    "generate:openapi": "pnpm --filter web run generate:openapi",
    "generate:clients": "./scripts/generate-api-clients.sh"
  },
  "devDependencies": {
    "turbo": "^2.0.0",
    "typescript": "^5.3.0",
    "prettier": "^3.2.0"
  },
  "packageManager": "pnpm@8.15.0",
  "engines": {
    "node": ">=20.0.0"
  }
}
```

### pnpm-workspace.yaml

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### turbo.json

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": [".env"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "typecheck": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["^build"]
    },
    "test:e2e": {
      "dependsOn": ["build"]
    },
    "clean": {
      "cache": false
    }
  }
}
```

---

## 1.2 TypeScript Configuration

| Task | File | Description |
|------|------|-------------|
| [ ] **1.2.1** | `tsconfig.json` | Root base configuration |
| [ ] **1.2.2** | `packages/shared/tsconfig.json` | Shared package config |
| [ ] **1.2.3** | `apps/web/tsconfig.json` | Next.js config |

### Root tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "incremental": true
  },
  "exclude": ["node_modules"]
}
```

---

## 1.3 Linting & Formatting

| Task | File | Description |
|------|------|-------------|
| [ ] **1.3.1** | `packages/eslint-config/base.js` | Base ESLint rules |
| [ ] **1.3.2** | `packages/eslint-config/react.js` | React rules |
| [ ] **1.3.3** | `packages/eslint-config/package.json` | Package config |
| [ ] **1.3.4** | `.prettierrc` | Prettier rules |
| [ ] **1.3.5** | `.prettierignore` | Prettier ignore |
| [ ] **1.3.6** | Pre-commit hooks | lint-staged + husky |

### packages/eslint-config/base.js

```javascript
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  rules: {
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/explicit-function-return-type': 'off',
    'no-console': ['warn', { allow: ['warn', 'error'] }],
  },
  ignorePatterns: ['dist', 'node_modules', '.next', 'generated'],
};
```

### packages/eslint-config/react.js

```javascript
module.exports = {
  extends: [
    './base.js',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:jsx-a11y/recommended',
  ],
  plugins: ['react', 'react-hooks', 'jsx-a11y'],
  settings: {
    react: { version: 'detect' },
  },
  rules: {
    'react/react-in-jsx-scope': 'off',
    'react/prop-types': 'off',
    'react-hooks/rules-of-hooks': 'error',
    'react-hooks/exhaustive-deps': 'warn',
  },
};
```

### .prettierrc

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

---

## 1.4 Shared Package Setup

| Task | File | Description |
|------|------|-------------|
| [ ] **1.4.1** | `packages/shared/package.json` | Package config |
| [ ] **1.4.2** | `packages/shared/src/types/index.ts` | Export barrel |
| [ ] **1.4.3** | `packages/shared/src/types/task.ts` | Task types |
| [ ] **1.4.4** | `packages/shared/src/types/pomodoro.ts` | Pomodoro types |
| [ ] **1.4.5** | `packages/shared/src/types/user.ts` | User types |
| [ ] **1.4.6** | `packages/shared/src/types/activity.ts` | Activity types |
| [ ] **1.4.7** | `packages/shared/src/constants/index.ts` | Constants |
| [ ] **1.4.8** | `packages/shared/src/validation/index.ts` | Zod schemas |

### packages/shared/package.json

```json
{
  "name": "@repo/shared",
  "version": "0.0.0",
  "private": true,
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./types": "./src/types/index.ts",
    "./validation": "./src/validation/index.ts",
    "./constants": "./src/constants/index.ts"
  },
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint src/"
  },
  "dependencies": {
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "@repo/eslint-config": "workspace:*",
    "typescript": "^5.3.0"
  }
}
```

### Sample Type Definitions

```typescript
// packages/shared/src/types/task.ts

export type TaskPriority = 'low' | 'medium' | 'high' | 'urgent';
export type TaskStatus = 'inbox' | 'active' | 'completed' | 'archived';

export interface Task {
  id: string;
  userId: string;
  title: string;
  description: string | null;
  priority: TaskPriority;
  status: TaskStatus;
  estimatedPomodoros: number | null;
  completedPomodoros: number;
  totalTimeSeconds: number;
  position: number;
  laneId: string | null;
  boardId: string | null;
  dueDate: string | null;
  createdAt: string;
  updatedAt: string;
  isDeleted: boolean;
  version: number;
  tags?: Tag[];
}

export interface TaskCreate {
  title: string;
  description?: string;
  priority?: TaskPriority;
  estimatedPomodoros?: number;
  tagIds?: string[];
  dueDate?: string;
}

export interface TaskUpdate extends Partial<TaskCreate> {
  status?: TaskStatus;
  position?: number;
  laneId?: string;
}
```

### Validation Schemas

```typescript
// packages/shared/src/validation/task.ts

import { z } from 'zod';

export const TaskPrioritySchema = z.enum(['low', 'medium', 'high', 'urgent']);
export const TaskStatusSchema = z.enum(['inbox', 'active', 'completed', 'archived']);

export const TaskCreateSchema = z.object({
  title: z.string().min(1, 'Title is required').max(200),
  description: z.string().max(10000).optional(),
  priority: TaskPrioritySchema.default('medium'),
  estimatedPomodoros: z.number().int().min(1).max(20).optional(),
  tagIds: z.array(z.string().uuid()).max(10).optional(),
  dueDate: z.string().datetime().optional(),
});

export const TaskUpdateSchema = TaskCreateSchema.partial().extend({
  status: TaskStatusSchema.optional(),
  position: z.number().int().optional(),
  laneId: z.string().uuid().nullable().optional(),
});

export type TaskCreate = z.infer<typeof TaskCreateSchema>;
export type TaskUpdate = z.infer<typeof TaskUpdateSchema>;
```

---

## 1.5 Scripts & Tooling

| Task | File | Description |
|------|------|-------------|
| [ ] **1.5.1** | `scripts/setup-dev.sh` | Development setup |
| [ ] **1.5.2** | `scripts/db-reset.sh` | Database reset |
| [ ] **1.5.3** | `scripts/generate-api-clients.sh` | Client generation |
| [ ] **1.5.4** | Root npm scripts | Added to package.json |

### scripts/setup-dev.sh

```bash
#!/bin/bash
set -e

echo "Setting up development environment..."

# Check prerequisites
command -v pnpm >/dev/null 2>&1 || { echo "pnpm is required"; exit 1; }
# Install dependencies
pnpm install

# Copy environment files
if [ ! -f .env.local ]; then
  cp .env.example .env.local
  echo "Created .env.local - please update with your values"
fi

# Start Docker services (PostgreSQL)
docker compose up -d postgres

# Wait for PostgreSQL to be ready
echo "Waiting for PostgreSQL..."
sleep 3

# Run migrations
pnpm db:migrate

echo "Development environment ready!"
echo "Run 'pnpm dev' to start the development server"
```

---

## Verification Checklist

Before moving to Phase 2:

```bash
# All commands should succeed:
pnpm install              # Dependencies install
pnpm build                # Build passes (may be empty)
pnpm lint                 # Linting passes
pnpm typecheck            # Type checking passes
```

- [ ] Root package.json configured
- [ ] pnpm workspaces working
- [ ] Turborepo pipelines defined
- [ ] TypeScript configured across packages
- [ ] ESLint + Prettier working
- [ ] Pre-commit hooks active
- [ ] Shared package builds successfully
- [ ] Scripts executable
