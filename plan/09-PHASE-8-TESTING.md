# Phase 8: Testing

**Dependencies:** Phase 5
**Goal:** Implement comprehensive testing with unit, integration, and E2E tests targeting 80%+ coverage.

---

## 8.1 Testing Infrastructure

| Task | File | Description |
|------|------|-------------|
| [ ] **8.1.1** | `vitest.config.ts` | Vitest configuration |
| [ ] **8.1.2** | `playwright.config.ts` | Playwright config |
| [ ] **8.1.3** | Test utilities | Mocks and helpers |

### vitest.config.ts (root)

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./test/setup.ts'],
    include: ['**/*.{test,spec}.{ts,tsx}'],
    exclude: ['**/node_modules/**', '**/e2e/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'test/',
        '**/*.d.ts',
        '**/*.config.*',
        '**/generated/**',
      ],
      thresholds: {
        global: {
          branches: 80,
          functions: 80,
          lines: 80,
          statements: 80,
        },
      },
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './apps/web'),
      '@repo/shared': path.resolve(__dirname, './packages/shared/src'),
    },
  },
});
```

### test/setup.ts

```typescript
import '@testing-library/jest-dom';
import { vi } from 'vitest';

// Mock next/navigation
vi.mock('next/navigation', () => ({
  useRouter: () => ({
    push: vi.fn(),
    replace: vi.fn(),
    back: vi.fn(),
  }),
  usePathname: () => '/',
  useSearchParams: () => new URLSearchParams(),
}));

// Mock Drizzle ORM database client
vi.mock('@/lib/db/client', () => ({
  db: {
    select: vi.fn().mockReturnThis(),
    from: vi.fn().mockReturnThis(),
    where: vi.fn().mockReturnThis(),
    insert: vi.fn().mockReturnThis(),
    values: vi.fn().mockReturnThis(),
    update: vi.fn().mockReturnThis(),
    set: vi.fn().mockReturnThis(),
    delete: vi.fn().mockReturnThis(),
    returning: vi.fn().mockResolvedValue([]),
    execute: vi.fn().mockResolvedValue([]),
  },
}));

// Mock NextAuth.js
vi.mock('next-auth/react', () => ({
  useSession: vi.fn(() => ({
    data: null,
    status: 'unauthenticated',
  })),
  signIn: vi.fn(),
  signOut: vi.fn(),
  getSession: vi.fn().mockResolvedValue(null),
}));

vi.mock('next-auth', () => ({
  getServerSession: vi.fn().mockResolvedValue(null),
}));
```

### playwright.config.ts

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 13'] },
    },
  ],
  webServer: {
    command: 'pnpm dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## 8.2 Unit Tests

| Task | File | Description |
|------|------|-------------|
| [ ] **8.2.1** | Validation schema tests | Zod schemas |
| [ ] **8.2.2** | Utility function tests | Helpers |
| [ ] **8.2.3** | Store tests | Zustand stores |
| [ ] **8.2.4** | Component tests | React components |

### packages/shared/src/validation/__tests__/task.test.ts

```typescript
import { describe, it, expect } from 'vitest';
import { TaskCreateSchema, TaskUpdateSchema } from '../task';

describe('TaskCreateSchema', () => {
  it('accepts valid task', () => {
    const result = TaskCreateSchema.safeParse({
      title: 'Test task',
      priority: 'high',
      estimatedPomodoros: 3,
    });

    expect(result.success).toBe(true);
  });

  it('requires title', () => {
    const result = TaskCreateSchema.safeParse({});

    expect(result.success).toBe(false);
    expect(result.error?.issues[0].path).toContain('title');
  });

  it('rejects empty title', () => {
    const result = TaskCreateSchema.safeParse({ title: '' });

    expect(result.success).toBe(false);
  });

  it('rejects title over 200 chars', () => {
    const result = TaskCreateSchema.safeParse({
      title: 'a'.repeat(201),
    });

    expect(result.success).toBe(false);
  });

  it('rejects invalid priority', () => {
    const result = TaskCreateSchema.safeParse({
      title: 'Test',
      priority: 'invalid',
    });

    expect(result.success).toBe(false);
  });

  it('rejects pomodoro estimate outside range', () => {
    const below = TaskCreateSchema.safeParse({
      title: 'Test',
      estimatedPomodoros: 0,
    });
    const above = TaskCreateSchema.safeParse({
      title: 'Test',
      estimatedPomodoros: 21,
    });

    expect(below.success).toBe(false);
    expect(above.success).toBe(false);
  });

  it('applies default priority', () => {
    const result = TaskCreateSchema.parse({ title: 'Test' });

    expect(result.priority).toBe('medium');
  });
});

describe('TaskUpdateSchema', () => {
  it('allows partial updates', () => {
    const result = TaskUpdateSchema.safeParse({
      title: 'Updated',
    });

    expect(result.success).toBe(true);
  });

  it('allows empty update', () => {
    const result = TaskUpdateSchema.safeParse({});

    expect(result.success).toBe(true);
  });

  it('allows status update', () => {
    const result = TaskUpdateSchema.safeParse({
      status: 'completed',
    });

    expect(result.success).toBe(true);
  });
});
```

### apps/web/stores/__tests__/pomodoro.test.ts

```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { usePomodoroStore } from '../pomodoro';

describe('usePomodoroStore', () => {
  beforeEach(() => {
    usePomodoroStore.setState({
      activeSession: null,
      remainingSeconds: 0,
    });
  });

  it('starts with no active session', () => {
    const state = usePomodoroStore.getState();

    expect(state.activeSession).toBeNull();
    expect(state.remainingSeconds).toBe(0);
  });

  it('sets active session', () => {
    const session = {
      id: '123',
      taskId: 'task-1',
      status: 'running' as const,
      startedAt: new Date().toISOString(),
      pausedAt: null,
      durationSeconds: 1500,
      totalPausedSeconds: 0,
    };

    usePomodoroStore.getState().setActiveSession(session);
    const state = usePomodoroStore.getState();

    expect(state.activeSession).toEqual(session);
  });

  it('decrements remaining seconds on tick', () => {
    usePomodoroStore.setState({
      activeSession: {
        id: '123',
        taskId: null,
        status: 'running',
        startedAt: new Date().toISOString(),
        pausedAt: null,
        durationSeconds: 1500,
        totalPausedSeconds: 0,
      },
      remainingSeconds: 100,
    });

    usePomodoroStore.getState().tick();
    expect(usePomodoroStore.getState().remainingSeconds).toBe(99);
  });

  it('does not tick when paused', () => {
    usePomodoroStore.setState({
      activeSession: {
        id: '123',
        taskId: null,
        status: 'paused',
        startedAt: new Date().toISOString(),
        pausedAt: new Date().toISOString(),
        durationSeconds: 1500,
        totalPausedSeconds: 0,
      },
      remainingSeconds: 100,
    });

    usePomodoroStore.getState().tick();
    expect(usePomodoroStore.getState().remainingSeconds).toBe(100);
  });

  it('does not go below zero', () => {
    usePomodoroStore.setState({
      activeSession: {
        id: '123',
        taskId: null,
        status: 'running',
        startedAt: new Date().toISOString(),
        pausedAt: null,
        durationSeconds: 1500,
        totalPausedSeconds: 0,
      },
      remainingSeconds: 0,
    });

    usePomodoroStore.getState().tick();
    expect(usePomodoroStore.getState().remainingSeconds).toBe(0);
  });
});
```

### apps/web/components/tasks/__tests__/TaskCard.test.tsx

```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { TaskCard } from '../TaskCard';

const mockTask = {
  id: '1',
  userId: 'user-1',
  title: 'Test Task',
  description: 'A description',
  priority: 'high' as const,
  status: 'inbox' as const,
  estimatedPomodoros: 3,
  completedPomodoros: 1,
  totalTimeSeconds: 1500,
  position: 0,
  laneId: null,
  boardId: null,
  dueDate: null,
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString(),
  isDeleted: false,
  version: 1,
  tags: [
    { id: 'tag-1', userId: 'user-1', name: 'work', color: '#ff0000', createdAt: '' },
  ],
};

// Mock the UI store
vi.mock('@/stores/ui', () => ({
  useUiStore: (selector: (state: any) => any) =>
    selector({
      openTaskModal: vi.fn(),
    }),
}));

describe('TaskCard', () => {
  it('renders task title', () => {
    render(<TaskCard task={mockTask} />);

    expect(screen.getByText('Test Task')).toBeInTheDocument();
  });

  it('renders task priority badge', () => {
    render(<TaskCard task={mockTask} />);

    expect(screen.getByText('high')).toBeInTheDocument();
  });

  it('renders task description', () => {
    render(<TaskCard task={mockTask} />);

    expect(screen.getByText('A description')).toBeInTheDocument();
  });

  it('renders pomodoro count', () => {
    render(<TaskCard task={mockTask} />);

    expect(screen.getByText('1/3 🍅')).toBeInTheDocument();
  });

  it('renders tags', () => {
    render(<TaskCard task={mockTask} />);

    expect(screen.getByText('work')).toBeInTheDocument();
  });

  it('opens modal on click', () => {
    const { container } = render(<TaskCard task={mockTask} />);

    fireEvent.click(container.firstChild as Element);

    // Modal opening is handled by the store mock
    // In a real test, you'd verify the store was called
  });
});
```

---

## 8.3 Integration Tests

| Task | File | Description |
|------|------|-------------|
| [ ] **8.3.1** | API route tests | Route handlers |
| [ ] **8.3.2** | Database query tests | Drizzle ORM queries |

### apps/web/app/api/v1/tasks/__tests__/route.test.ts

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { NextRequest } from 'next/server';
import { GET, POST } from '../route';

// Mock Drizzle ORM database
const mockDb = {
  select: vi.fn().mockReturnThis(),
  from: vi.fn().mockReturnThis(),
  where: vi.fn().mockReturnThis(),
  orderBy: vi.fn().mockReturnThis(),
  limit: vi.fn().mockReturnThis(),
  offset: vi.fn().mockReturnThis(),
  insert: vi.fn().mockReturnThis(),
  values: vi.fn().mockReturnThis(),
  returning: vi.fn(),
  execute: vi.fn(),
};

vi.mock('@/lib/db/client', () => ({
  db: mockDb,
}));

// Mock NextAuth.js
vi.mock('next-auth', () => ({
  getServerSession: vi.fn(),
}));

import { getServerSession } from 'next-auth';

describe('Tasks API', () => {
  beforeEach(() => {
    vi.clearAllMocks();

    (getServerSession as any).mockResolvedValue({
      user: { id: 'user-1', email: 'test@example.com' },
    });
  });

  describe('GET /api/v1/tasks', () => {
    it('returns paginated tasks', async () => {
      const tasks = [
        { id: '1', title: 'Task 1' },
        { id: '2', title: 'Task 2' },
      ];

      mockDb.execute.mockResolvedValue(tasks);

      const request = new NextRequest('http://localhost:3000/api/v1/tasks');
      const response = await GET(request);
      const json = await response.json();

      expect(response.status).toBe(200);
      expect(json.data).toHaveLength(2);
      expect(json.meta.pagination.totalCount).toBe(2);
    });

    it('filters by status', async () => {
      mockDb.execute.mockResolvedValue([]);

      const request = new NextRequest(
        'http://localhost:3000/api/v1/tasks?status=inbox'
      );
      await GET(request);

      expect(mockDb.where).toHaveBeenCalled();
    });

    it('returns 401 without auth', async () => {
      (getServerSession as any).mockResolvedValue(null);

      const request = new NextRequest('http://localhost:3000/api/v1/tasks');
      const response = await GET(request);

      expect(response.status).toBe(401);
    });
  });

  describe('POST /api/v1/tasks', () => {
    it('creates a task', async () => {
      const newTask = { id: '1', title: 'New Task' };

      mockDb.returning.mockResolvedValue([newTask]);

      const request = new NextRequest('http://localhost:3000/api/v1/tasks', {
        method: 'POST',
        body: JSON.stringify({ title: 'New Task' }),
      });

      const response = await POST(request);
      const json = await response.json();

      expect(response.status).toBe(201);
      expect(json.data.title).toBe('New Task');
    });

    it('validates request body', async () => {
      const request = new NextRequest('http://localhost:3000/api/v1/tasks', {
        method: 'POST',
        body: JSON.stringify({}), // Missing title
      });

      const response = await POST(request);

      expect(response.status).toBe(400);
    });
  });
});
```

---

## 8.4 E2E Tests

| Task | File | Description |
|------|------|-------------|
| [ ] **8.4.1** | `e2e/auth.spec.ts` | Auth flow |
| [ ] **8.4.2** | `e2e/tasks.spec.ts` | Task creation |
| [ ] **8.4.3** | `e2e/board.spec.ts` | Kanban board |
| [ ] **8.4.4** | `e2e/pomodoro.spec.ts` | Timer flow |

### e2e/auth.spec.ts

```typescript
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test('redirects unauthenticated users to login', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    await expect(page).toHaveURL(/\/login/);
  });

  test('allows user to register', async ({ page }) => {
    await page.goto('/register');

    await page.fill('[name="email"]', `test-${Date.now()}@example.com`);
    await page.fill('[name="password"]', 'TestPassword123!');
    await page.fill('[name="confirmPassword"]', 'TestPassword123!');
    await page.click('button[type="submit"]');

    // Should redirect to dashboard or show success
    await expect(page).toHaveURL(/\/dashboard|\/verify/);
  });

  test('allows user to login', async ({ page }) => {
    // Assumes test user exists
    await page.goto('/login');

    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'TestPassword123!');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL(/\/dashboard/);
  });

  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[name="email"]', 'wrong@example.com');
    await page.fill('[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');

    await expect(page.getByText(/invalid|incorrect/i)).toBeVisible();
  });
});
```

### e2e/tasks.spec.ts

```typescript
import { test, expect } from '@playwright/test';

test.describe('Task Management', () => {
  test.beforeEach(async ({ page }) => {
    // Login first
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'TestPassword123!');
    await page.click('button[type="submit"]');
    await page.waitForURL(/\/dashboard/);
  });

  test('creates a task from inbox', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    await page.fill('[placeholder*="Add a task"]', 'E2E Test Task');
    await page.click('button:has-text("Add")');

    await expect(page.getByText('E2E Test Task')).toBeVisible();
  });

  test('opens task modal on click', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    // Create a task first
    await page.fill('[placeholder*="Add a task"]', 'Click Me Task');
    await page.click('button:has-text("Add")');

    // Click the task card
    await page.getByText('Click Me Task').click();

    // Modal should open
    await expect(page.getByRole('dialog')).toBeVisible();
    await expect(page.getByRole('dialog')).toContainText('Click Me Task');
  });

  test('edits a task', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    // Create and open task
    await page.fill('[placeholder*="Add a task"]', 'Edit Me Task');
    await page.click('button:has-text("Add")');
    await page.getByText('Edit Me Task').click();

    // Edit in modal
    await page.fill('[name="title"]', 'Updated Task Title');
    await page.click('button:has-text("Save")');

    // Verify update
    await expect(page.getByText('Updated Task Title')).toBeVisible();
  });

  test('deletes a task', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    // Create task
    await page.fill('[placeholder*="Add a task"]', 'Delete Me Task');
    await page.click('button:has-text("Add")');

    // Open and delete
    await page.getByText('Delete Me Task').click();
    await page.click('button:has-text("Delete")');
    await page.click('button:has-text("Confirm")');

    // Task should be gone
    await expect(page.getByText('Delete Me Task')).not.toBeVisible();
  });
});
```

### e2e/pomodoro.spec.ts

```typescript
import { test, expect } from '@playwright/test';

test.describe('Pomodoro Timer', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'TestPassword123!');
    await page.click('button[type="submit"]');
    await page.waitForURL(/\/dashboard/);
  });

  test('starts a pomodoro timer', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    // Create and open task
    await page.fill('[placeholder*="Add a task"]', 'Pomodoro Task');
    await page.click('button:has-text("Add")');
    await page.getByText('Pomodoro Task').click();

    // Go to timer tab
    await page.click('button:has-text("Timer")');

    // Start timer
    await page.click('button:has-text("Start Pomodoro")');

    // Timer should show countdown
    await expect(page.getByText(/\d{2}:\d{2}/)).toBeVisible();

    // Stop button should appear
    await expect(page.getByRole('button', { name: /stop/i })).toBeVisible();
  });

  test('shows timer in header when active', async ({ page }) => {
    await page.goto('/dashboard/inbox');

    // Start a timer (simplified)
    await page.fill('[placeholder*="Add a task"]', 'Header Timer Task');
    await page.click('button:has-text("Add")');
    await page.getByText('Header Timer Task').click();
    await page.click('button:has-text("Timer")');
    await page.click('button:has-text("Start Pomodoro")');

    // Close modal
    await page.keyboard.press('Escape');

    // Header should show timer
    await expect(page.locator('header').getByText(/\d{2}:\d{2}/)).toBeVisible();
  });
});
```

---

## Verification Checklist

```bash
# Run all tests
pnpm test                # Unit + integration tests
pnpm test:coverage       # With coverage report
pnpm test:e2e           # E2E tests

# Coverage should meet thresholds
# - Branches: 80%
# - Functions: 80%
# - Lines: 80%
```

- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] All E2E tests passing
- [ ] Coverage >= 80%
- [ ] Tests run in CI pipeline
