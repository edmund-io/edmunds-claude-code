# Sprint 3: Task Details

**Stories:** INB-05, INB-06, INB-07, INB-08
**Goal:** Users can set full task details: description, priority, tags, and pomodoro estimates.

---

## 1. Sprint Overview

This sprint completes the task editing experience. By the end, users can:
- Add markdown descriptions to tasks
- Set priority levels (low/medium/high/urgent)
- Create and attach tags
- Set pomodoro estimates

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Section 4.2 for full acceptance criteria:
- **INB-05**: Edit Task Description (Markdown)
- **INB-06**: Set Task Priority
- **INB-07**: Add Tags to Task
- **INB-08**: Set Pomodoro Estimate

---

## 3. API Specifications

### 3.1 PATCH /api/v1/tasks/{id} (Extended)

**Purpose:** Update task with all fields

**Request Body:** (all fields optional)
```
{
  title?: string (max 200 chars)
  description?: string | null
  priority?: "low" | "medium" | "high" | "urgent"
  estimatedPomodoros?: number | null (1-8)
  tagIds?: uuid[]
}
```

**Response 200:**
```
{
  data: {
    id: uuid
    title: string
    description: string | null
    priority: "low" | "medium" | "high" | "urgent"
    estimatedPomodoros: number | null
    completedPomodoros: number
    ...other fields
    tags: [{ id: uuid, name: string, color: string }]
  }
}
```

---

### 3.2 GET /api/v1/tags

**Purpose:** List user's tags

**Headers:** `Authorization: Bearer {accessToken}`

**Response 200:**
```
{
  data: [
    {
      id: uuid
      name: string
      color: string (hex, e.g., "#ff5733")
      createdAt: datetime
    }
  ]
}
```

---

### 3.3 POST /api/v1/tags

**Purpose:** Create a new tag

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```
{
  name: string (required, max 50 chars)
  color: string (optional, hex format, default "#808080")
}
```

**Response 201:**
```
{
  data: {
    id: uuid
    name: string
    color: string
    createdAt: datetime
  }
}
```

**Response 400:** Validation error
**Response 409:** Tag with this name already exists

---

### 3.4 DELETE /api/v1/tags/{id}

**Purpose:** Delete a tag

**Headers:** `Authorization: Bearer {accessToken}`

**Response 204:** No content (tag removed from all tasks)

**Response 404:** Tag not found

---

## 4. Database Requirements

### Tables Required

**tags**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK, default uuid_generate_v4() |
| user_id | uuid | FK → users(id), not null |
| name | varchar(50) | not null |
| color | varchar(7) | default '#808080' |
| created_at | timestamptz | default now() |
| | | UNIQUE(user_id, name) |

**task_tags** (junction table)
| Column | Type | Constraints |
|--------|------|-------------|
| task_id | uuid | PK, FK → tasks(id) ON DELETE CASCADE |
| tag_id | uuid | PK, FK → tags(id) ON DELETE CASCADE |
| created_at | timestamptz | default now() |

### Drizzle Schema

```typescript
import { pgTable, uuid, varchar, timestamp, unique } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

export const tags = pgTable('tags', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  name: varchar('name', { length: 50 }).notNull(),
  color: varchar('color', { length: 7 }).default('#808080').notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
}, (table) => ({
  uniqueUserTag: unique().on(table.userId, table.name),
}));

export const tagsRelations = relations(tags, ({ many }) => ({
  taskTags: many(taskTags),
}));
```

---

## 5. High-Level Task Breakdown

### 5.1 INB-05: Edit Task Description

| Task | Description |
|------|-------------|
| 5.1.1 | Extend `TaskUpdateSchema` to include description |
| 5.1.2 | Update `PATCH /api/v1/tasks/{id}` to handle description |
| 5.1.3 | Create `MarkdownEditor` component with edit/preview toggle |
| 5.1.4 | Create `MarkdownPreview` component (renders markdown) |
| 5.1.5 | Add description field to `TaskForm` |
| 5.1.6 | Implement debounced auto-save for description |
| 5.1.7 | Write tests |

### 5.2 INB-06: Set Task Priority

| Task | Description |
|------|-------------|
| 5.2.1 | Extend `TaskUpdateSchema` to include priority |
| 5.2.2 | Update `PATCH /api/v1/tasks/{id}` to handle priority |
| 5.2.3 | Create `PrioritySelect` component (dropdown) |
| 5.2.4 | Define priority colors: low=blue, medium=yellow, high=orange, urgent=red |
| 5.2.5 | Add priority field to `TaskForm` |
| 5.2.6 | Update `TaskCard` to show priority badge |
| 5.2.7 | Write tests |

### 5.3 INB-07: Add Tags to Task

| Task | Description |
|------|-------------|
| 5.3.1 | Create `TagCreateSchema` (Zod) |
| 5.3.2 | Create `GET /api/v1/tags` route handler |
| 5.3.3 | Create `POST /api/v1/tags` route handler |
| 5.3.4 | Create `DELETE /api/v1/tags/{id}` route handler |
| 5.3.5 | Implement `TagRepository.findByUser(userId): Promise<Tag[]>` |
| 5.3.6 | Implement `TagRepository.create(userId, data): Promise<Tag>` |
| 5.3.7 | Extend `TaskUpdateSchema` to include tagIds |
| 5.3.8 | Update `TaskRepository.update()` to sync tags |
| 5.3.9 | Create `TagSelect` component with autocomplete |
| 5.3.10 | Create `TagPill` component (with remove button) |
| 5.3.11 | Create `useTags()` query hook |
| 5.3.12 | Create `useCreateTag()` mutation hook |
| 5.3.13 | Add tags field to `TaskForm` |
| 5.3.14 | Update `TaskCard` to show tag pills |
| 5.3.15 | Write tests |

### 5.4 INB-08: Set Pomodoro Estimate

| Task | Description |
|------|-------------|
| 5.4.1 | Extend `TaskUpdateSchema` to include estimatedPomodoros |
| 5.4.2 | Update `PATCH /api/v1/tasks/{id}` to handle estimate |
| 5.4.3 | Create `PomodoroEstimateInput` component (1-8 stepper) |
| 5.4.4 | Add estimate field to `TaskForm` |
| 5.4.5 | Update `TaskCard` to show "X/Y 🍅" progress |
| 5.4.6 | Write tests |

---

## 6. Test Requirements

### 6.1 INB-05 Tests

**API Tests:**
- `update task description → 200`
- `update task description to null → 200`

**UI Tests:**
- `can enter markdown in description`
- `can toggle between edit and preview`
- `preview renders markdown correctly`
- `description auto-saves`

### 6.2 INB-06 Tests

**API Tests:**
- `update task priority → 200`
- `update task with invalid priority → 400`

**UI Tests:**
- `can select priority from dropdown`
- `priority badge shows correct color`
- `priority change saves immediately`

### 6.3 INB-07 Tests

**API Tests:**
- `list tags returns user's tags`
- `create tag → 201`
- `create duplicate tag name → 409`
- `delete tag → 204`
- `update task with tagIds → 200 + tags attached`

**UI Tests:**
- `can search existing tags`
- `can create new tag inline`
- `can remove tag from task`
- `tags show on task card`

### 6.4 INB-08 Tests

**API Tests:**
- `update task estimatedPomodoros → 200`
- `update task with estimate outside 1-8 → 400`
- `update task with null estimate → 200`

**UI Tests:**
- `can set estimate with stepper`
- `shows progress on task card (completed/estimated)`

---

## 7. Definition of Done

- [ ] Description field with markdown edit/preview
- [ ] Priority dropdown with color-coded badges
- [ ] Tag autocomplete with inline creation
- [ ] Pomodoro estimate (1-8) with progress display
- [ ] All fields auto-save
- [ ] All API endpoints return correct responses
- [ ] All tests passing
- [ ] Task history records all field changes
