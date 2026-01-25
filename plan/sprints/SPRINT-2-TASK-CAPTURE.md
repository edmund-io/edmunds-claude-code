# Sprint 2: Task Capture

**Stories:** INB-01, INB-02, INB-03, INB-04, INB-09
**Goal:** Users can capture tasks into inbox, view them, edit titles, and delete.

---

## 1. Sprint Overview

This sprint delivers the core GTD "capture" experience. By the end, users can:
- Quickly add tasks with just a title
- View their inbox as a list
- Click a task to open a modal
- Edit task titles
- Delete tasks

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Section 4.2 for full acceptance criteria:
- **INB-01**: Quick Add Task
- **INB-02**: View Inbox Tasks
- **INB-03**: Click Task to Open Modal
- **INB-04**: Edit Task Title
- **INB-09**: Delete Task

---

## 3. API Specifications

### 3.1 POST /api/v1/tasks

**Purpose:** Create a new task

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```
{
  title: string (required, max 200 chars)
}
```

**Response 201:**
```
{
  data: {
    id: uuid
    title: string
    description: null
    priority: "medium"
    status: "inbox"
    estimatedPomodoros: null
    completedPomodoros: 0
    position: number
    createdAt: datetime
    updatedAt: datetime
    tags: []
  }
}
```

**Response 400:** Validation error (title empty or too long)

---

### 3.2 GET /api/v1/tasks

**Purpose:** List tasks with optional filters

**Headers:** `Authorization: Bearer {accessToken}`

**Query Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| status | string | - | Filter by status: inbox, active, completed |
| page | number | 1 | Page number |
| pageSize | number | 20 | Items per page (max 100) |

**Response 200:**
```
{
  data: [
    {
      id: uuid
      title: string
      description: string | null
      priority: "low" | "medium" | "high" | "urgent"
      status: "inbox" | "active" | "completed"
      estimatedPomodoros: number | null
      completedPomodoros: number
      position: number
      createdAt: datetime
      updatedAt: datetime
      tags: [{ id: uuid, name: string, color: string }]
    }
  ],
  meta: {
    pagination: {
      page: number
      pageSize: number
      totalPages: number
      totalCount: number
    }
  }
}
```

---

### 3.3 GET /api/v1/tasks/{id}

**Purpose:** Get a single task by ID

**Headers:** `Authorization: Bearer {accessToken}`

**Response 200:**
```
{
  data: {
    id: uuid
    title: string
    description: string | null
    priority: "low" | "medium" | "high" | "urgent"
    status: "inbox" | "active" | "completed"
    estimatedPomodoros: number | null
    completedPomodoros: number
    position: number
    boardId: uuid | null
    laneId: uuid | null
    createdAt: datetime
    updatedAt: datetime
    completedAt: datetime | null
    tags: [{ id: uuid, name: string, color: string }]
  }
}
```

**Response 404:** Task not found

---

### 3.4 PATCH /api/v1/tasks/{id}

**Purpose:** Update a task

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:** (all fields optional)
```
{
  title?: string (max 200 chars)
}
```

**Response 200:**
```
{
  data: { ...task object }
}
```

**Response 404:** Task not found
**Response 400:** Validation error

---

### 3.5 DELETE /api/v1/tasks/{id}

**Purpose:** Soft-delete a task

**Headers:** `Authorization: Bearer {accessToken}`

**Response 204:** No content

**Response 404:** Task not found

---

## 4. Database Requirements

### Tables Required

**tasks**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK, default uuid_generate_v4() |
| user_id | uuid | FK → users(id), not null |
| title | varchar(200) | not null |
| description | text | nullable |
| priority | varchar(20) | default 'medium', check in (low, medium, high, urgent) |
| status | varchar(20) | default 'inbox', check in (inbox, active, completed, archived) |
| estimated_pomodoros | integer | nullable, check 1-20 |
| completed_pomodoros | integer | default 0 |
| position | integer | default 0 |
| board_id | uuid | FK → boards(id), nullable |
| lane_id | uuid | FK → lanes(id), nullable |
| created_at | timestamptz | default now() |
| updated_at | timestamptz | default now() |
| completed_at | timestamptz | nullable |
| is_deleted | boolean | default false |
| deleted_at | timestamptz | nullable |
| version | integer | default 1 |

**task_history** (for SCD Type 2)
| Column | Type | Constraints |
|--------|------|-------------|
| history_id | uuid | PK |
| task_id | uuid | FK → tasks(id) |
| title | varchar(200) | snapshot |
| description | text | snapshot |
| priority | varchar(20) | snapshot |
| status | varchar(20) | snapshot |
| version | integer | not null |
| valid_from | timestamptz | not null |
| valid_to | timestamptz | nullable |
| is_current | boolean | default false |
| change_type | varchar(20) | created, updated, deleted |
| changed_by | uuid | FK → users(id) |

### Drizzle Schema

```typescript
import { pgTable, uuid, varchar, text, integer, boolean, timestamp } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

export const tasks = pgTable('tasks', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  title: varchar('title', { length: 200 }).notNull(),
  description: text('description'),
  priority: varchar('priority', { length: 20 }).default('medium').notNull(),
  status: varchar('status', { length: 20 }).default('inbox').notNull(),
  estimatedPomodoros: integer('estimated_pomodoros'),
  completedPomodoros: integer('completed_pomodoros').default(0).notNull(),
  position: integer('position').default(0).notNull(),
  boardId: uuid('board_id').references(() => boards.id),
  laneId: uuid('lane_id').references(() => lanes.id),
  isDeleted: boolean('is_deleted').default(false).notNull(),
  deletedAt: timestamp('deleted_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow().notNull(),
  completedAt: timestamp('completed_at', { withTimezone: true }),
  version: integer('version').default(1).notNull(),
});

export const tasksRelations = relations(tasks, ({ many }) => ({
  taskTags: many(taskTags),
}));

export const taskTags = pgTable('task_tags', {
  taskId: uuid('task_id').references(() => tasks.id, { onDelete: 'cascade' }).notNull(),
  tagId: uuid('tag_id').references(() => tags.id, { onDelete: 'cascade' }).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow(),
});
```

---

## 5. High-Level Task Breakdown

### 5.1 INB-01: Quick Add Task

| Task | Description |
|------|-------------|
| 5.1.1 | Create `TaskCreateSchema` (Zod) - title only for quick add |
| 5.1.2 | Create `POST /api/v1/tasks` route handler |
| 5.1.3 | Implement `TaskRepository.create(userId, data): Promise<Task>` |
| 5.1.4 | Implement position calculation (last + 1000) |
| 5.1.5 | Create `QuickAddTask` component with input + button |
| 5.1.6 | Create `useCreateTask()` mutation hook |
| 5.1.7 | Implement optimistic update on create |
| 5.1.8 | Write tests |

### 5.2 INB-02: View Inbox Tasks

| Task | Description |
|------|-------------|
| 5.2.1 | Create `GET /api/v1/tasks` route handler with pagination |
| 5.2.2 | Implement `TaskRepository.findByUser(userId, filters): Promise<Task[]>` |
| 5.2.3 | Create `/inbox` page component |
| 5.2.4 | Create `TaskList` component |
| 5.2.5 | Create `TaskCard` component (title, priority badge) |
| 5.2.6 | Create `useTasks(filters)` query hook |
| 5.2.7 | Create `TaskListSkeleton` for loading state |
| 5.2.8 | Create empty state component |
| 5.2.9 | Write tests |

### 5.3 INB-03: Click Task to Open Modal

| Task | Description |
|------|-------------|
| 5.3.1 | Create `GET /api/v1/tasks/{id}` route handler |
| 5.3.2 | Implement `TaskRepository.findById(id, userId): Promise<Task>` |
| 5.3.3 | Create `TaskModal` component (dialog wrapper) |
| 5.3.4 | Create `useUiStore` with modal state (open, selectedTaskId) |
| 5.3.5 | Create `useTask(id)` query hook |
| 5.3.6 | Implement URL sync (/inbox?task={id}) |
| 5.3.7 | Implement ESC key close |
| 5.3.8 | Write tests |

### 5.4 INB-04: Edit Task Title

| Task | Description |
|------|-------------|
| 5.4.1 | Create `TaskUpdateSchema` (Zod) |
| 5.4.2 | Create `PATCH /api/v1/tasks/{id}` route handler |
| 5.4.3 | Implement `TaskRepository.update(id, userId, data): Promise<Task>` |
| 5.4.4 | Create `TaskForm` component with title field |
| 5.4.5 | Create `useUpdateTask()` mutation hook |
| 5.4.6 | Implement debounced auto-save (500ms) |
| 5.4.7 | Add save indicator ("Saving...", "Saved") |
| 5.4.8 | Write tests |

### 5.5 INB-09: Delete Task

| Task | Description |
|------|-------------|
| 5.5.1 | Create `DELETE /api/v1/tasks/{id}` route handler |
| 5.5.2 | Implement `TaskRepository.softDelete(id, userId): Promise<void>` |
| 5.5.3 | Add delete button to `TaskForm` |
| 5.5.4 | Create `ConfirmDialog` component |
| 5.5.5 | Create `useDeleteTask()` mutation hook |
| 5.5.6 | Close modal after delete |
| 5.5.7 | Write tests |

---

## 6. Test Requirements

### 6.1 INB-01 Tests

**API Tests:**
- `create task with title → 201 + task with defaults`
- `create task with empty title → 400`
- `create task with title > 200 chars → 400`
- `create task unauthorized → 401`

**UI Tests:**
- `typing title and pressing Enter creates task`
- `clicking Add button creates task`
- `input clears after successful add`
- `new task appears at top of list`

### 6.2 INB-02 Tests

**API Tests:**
- `list tasks returns user's inbox tasks`
- `list tasks with status filter`
- `list tasks pagination works`
- `list tasks doesn't show deleted tasks`
- `list tasks doesn't show other user's tasks`

**UI Tests:**
- `inbox page shows task list`
- `shows loading skeleton while fetching`
- `shows empty state when no tasks`

### 6.3 INB-03 Tests

**API Tests:**
- `get task by id → 200`
- `get non-existent task → 404`
- `get other user's task → 404`

**UI Tests:**
- `clicking task card opens modal`
- `modal shows task details`
- `ESC key closes modal`
- `clicking outside closes modal`
- `URL updates with task id`

### 6.4 INB-04 Tests

**API Tests:**
- `update task title → 200`
- `update task with empty title → 400`
- `update non-existent task → 404`

**UI Tests:**
- `can edit title in modal`
- `changes auto-save after typing stops`
- `shows save indicator`

### 6.5 INB-09 Tests

**API Tests:**
- `delete task → 204`
- `delete non-existent task → 404`
- `deleted task not returned in list`

**UI Tests:**
- `clicking delete shows confirmation`
- `confirming deletes task`
- `modal closes after delete`
- `task removed from list`

---

## 7. Definition of Done

- [ ] Quick add creates tasks in inbox
- [ ] Inbox page lists tasks with pagination
- [ ] Clicking task opens modal
- [ ] Can edit task title with auto-save
- [ ] Can delete task with confirmation
- [ ] All API endpoints return correct responses
- [ ] All tests passing
- [ ] Task history records changes
