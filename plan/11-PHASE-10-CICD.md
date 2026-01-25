# Phase 10: CI/CD & Deployment

**Dependencies:** Phase 8
**Goal:** Set up continuous integration, deployment pipelines, and production environment.

---

## 10.1 GitHub Actions

| Task | File | Description |
|------|------|-------------|
| [ ] **10.1.1** | `.github/workflows/ci.yml` | CI pipeline |
| [ ] **10.1.2** | `.github/workflows/deploy-web.yml` | Vercel deploy |
| [ ] **10.1.3** | `.github/workflows/generate-clients.yml` | Client gen |
| [ ] **10.1.4** | `.github/workflows/e2e.yml` | E2E tests |

### .github/workflows/ci.yml

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm lint

  typecheck:
    name: Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm typecheck

  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          files: ./coverage/lcov.info

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [lint, typecheck, test]
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm build

      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build
          path: apps/web/.next
          retention-days: 7
```

### .github/workflows/e2e.yml

```yaml
name: E2E Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  e2e:
    name: Playwright Tests
    runs-on: ubuntu-latest
    timeout-minutes: 30

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: gpd_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - name: Install Playwright
        run: pnpm exec playwright install --with-deps chromium

      - name: Run database migrations
        run: pnpm db:migrate
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/gpd_test

      - name: Seed test database
        run: pnpm db:seed
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/gpd_test

      - name: Build app
        run: pnpm build

      - name: Run E2E tests
        run: pnpm test:e2e
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/gpd_test
          NEXTAUTH_SECRET: test-secret-for-e2e-tests
          NEXTAUTH_URL: http://localhost:3000

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

### .github/workflows/deploy-web.yml

```yaml
name: Deploy Web

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    name: Deploy to Vercel
    runs-on: ubuntu-latest
    environment:
      name: production
      url: ${{ steps.deploy.outputs.url }}

    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - name: Deploy to Vercel
        id: deploy
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
          working-directory: apps/web
```

### .github/workflows/generate-clients.yml

```yaml
name: Generate API Clients

on:
  push:
    paths:
      - 'apps/web/app/api/**'
      - 'packages/shared/src/validation/**'
  workflow_dispatch:

jobs:
  generate:
    name: Generate Clients
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - name: Generate OpenAPI spec
        run: pnpm generate:openapi

      - name: Validate spec
        run: npx @stoplight/spectral-cli lint openapi/spec.yaml

      - name: Generate TypeScript client
        run: pnpm --filter @repo/api-client run generate

      - name: Generate Swift client
        run: ./scripts/generate-swift-client.sh

      - name: Commit changes
        uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: 'chore: regenerate API clients'
          file_pattern: |
            openapi/spec.yaml
            openapi/spec.json
            packages/api-client/src/generated/**
            clients/shared-swift/Sources/**
```

---

## 10.2 Deployment Setup

| Task | Description |
|------|-------------|
| [ ] **10.2.1** | Configure Vercel project |
| [ ] **10.2.2** | Set up production PostgreSQL database |
| [ ] **10.2.3** | Configure environment variables |
| [ ] **10.2.4** | Set up domain and SSL |

### Vercel Configuration

```json
// vercel.json (apps/web/)
{
  "framework": "nextjs",
  "buildCommand": "pnpm build",
  "installCommand": "pnpm install",
  "outputDirectory": ".next"
}
```

### Environment Variables (Vercel)

Set these in Vercel dashboard:

```
# Database (PostgreSQL)
DATABASE_URL=postgresql://user:password@host:5432/gpd_production

# NextAuth.js
NEXTAUTH_SECRET=your-production-secret
NEXTAUTH_URL=https://gettingpomodorosdone.com

# Socket.io (for realtime)
SOCKET_SERVER_URL=wss://socket.gettingpomodorosdone.com

# App
NEXT_PUBLIC_APP_URL=https://gettingpomodorosdone.com
```

### PostgreSQL Production Setup

1. Provision a managed PostgreSQL database (e.g., Neon, Railway, Supabase Postgres, AWS RDS)
2. Run migrations: `pnpm db:migrate` with production `DATABASE_URL`
3. Configure connection pooling (recommended for serverless)
4. Set up database backups and point-in-time recovery
5. Enable SSL for database connections

### NextAuth.js Production Setup

1. Generate a strong `NEXTAUTH_SECRET`: `openssl rand -base64 32`
2. Configure OAuth providers (Google, GitHub) with production callback URLs
3. Set up email provider for magic link authentication (optional)
4. Configure session strategy (JWT recommended for serverless)

---

## 10.3 Monitoring & Logging

| Task | Description |
|------|-------------|
| [ ] **10.3.1** | Set up error tracking (Sentry) |
| [ ] **10.3.2** | Configure logging |
| [ ] **10.3.3** | Set up uptime monitoring |

### Sentry Integration

```typescript
// apps/web/sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

```typescript
// apps/web/sentry.server.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});
```

---

## Verification Checklist

```bash
# Test CI locally
act -j lint        # Run lint job
act -j test        # Run test job

# Test deployment
vercel --prod      # Deploy to production
```

- [ ] CI runs on every PR
- [ ] All checks pass before merge
- [ ] Auto-deploy on main push
- [ ] E2E tests run in CI
- [ ] Client generation automated
- [ ] Production PostgreSQL configured
- [ ] NextAuth.js configured for production
- [ ] Environment variables set
- [ ] Domain configured
- [ ] SSL working
- [ ] Monitoring active
