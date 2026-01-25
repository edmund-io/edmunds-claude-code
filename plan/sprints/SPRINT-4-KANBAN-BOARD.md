# Sprint 4: Kanban Board

**Stories:** KAN-01, KAN-02, KAN-03, KAN-04, KAN-05
**Goal:** Users can view and organize tasks on a kanban board with drag-and-drop.

---

## 1. Sprint Overview

This sprint delivers the kanban board for task organization. By the end, users can:
- View tasks in three columns (To Do, In Progress, Done)
- Drag tasks between columns
- Reorder tasks within columns
- Click to open task modal from board

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Section 4.3 for full acceptance criteria:
- **KAN-01**: View Kanban Board
- **KAN-02**: Drag Task from Inbox to Board
- **KAN-03**: Drag Task Between Columns
- **KAN-04**: Reorder Tasks Within Column
- **KAN-05**: Click Task Card on Board

---

## 3. API Specifications

### 3.1 GET /api/v1/tasks (Board View)

**Purpose:** Get tasks for board display

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| status | string | Comma-separated: "active,completed" |

**Response 200:**
```
{
  data: [
    {
      id: uuid
      title: string
      priority: "low" | "medium" | "high" | "urgent"
      status: "active" | "completed"
      laneId: uuid | null
      position: number
      estimatedPomodoros: number | null
      completedPomodoros: number
      tags: [{ id, name, color }]
    }
  ]
}
```

---

### 3.2 PATCH /api/v1/tasks/{id}/move

**Purpose:** Move task to different column/position (optimized for drag-drop)

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```
{
  status?: "inbox" | "active" | "completed"
  laneId?: uuid | null
  position?: number
}
```

**Response 200:**
```
{
  data: {
    id: uuid
    status: string
    laneId: uuid | null
    position: number
  }
}
```

**Behavior:**
- Moving to "Done" column sets status to "completed" and completedAt
- Moving out of "Done" clears completedAt
- Position uses fractional indexing (midpoint between neighbors)

---

### 3.3 GET /api/v1/boards/{id}/lanes

**Purpose:** Get lanes for a board (fixed lanes for MVP)

**Response 200:**
```
{
  data: [
    {
      id: uuid
      name: string
      position: number
      isDoneLane: boolean
    }
  ]
}
```

**MVP Note:** Board/lanes are auto-created for user with fixed structure:
- Lane 1: "To Do" (position 0)
- Lane 2: "In Progress" (position 1)
- Lane 3: "Done" (position 2, isDoneLane: true)

---

## 4. Database Requirements

### Tables Required

**boards**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| user_id | uuid | FK → users(id), not null |
| name | varchar(100) | not null |
| is_default | boolean | default false |
| position | integer | default 0 |
| created_at | timestamptz | default now() |
| is_deleted | boolean | default false |

**lanes**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| board_id | uuid | FK → boards(id), not null |
| name | varchar(100) | not null |
| position | integer | default 0 |
| is_done_lane | boolean | default false |
| created_at | timestamptz | default now() |

### Default Board Setup

On user registration, auto-create:
```
Board: "My Board" (is_default: true)
  Lane: "To Do" (position: 0)
  Lane: "In Progress" (position: 1)
  Lane: "Done" (position: 2, is_done_lane: true)
```

### Drizzle Schema

```typescript
import { pgTable, uuid, varchar, integer, boolean, timestamp } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

export const boards = pgTable('boards', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  name: varchar('name', { length: 100 }).notNull(),
  isDefault: boolean('is_default').default(false).notNull(),
  position: integer('position').default(0).notNull(),
  isDeleted: boolean('is_deleted').default(false).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
});

export const boardsRelations = relations(boards, ({ many }) => ({
  lanes: many(lanes),
}));

export const lanes = pgTable('lanes', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').references(() => boards.id).notNull(),
  name: varchar('name', { length: 100 }).notNull(),
  position: integer('position').default(0).notNull(),
  isDoneLane: boolean('is_done_lane').default(false).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
});

export const lanesRelations = relations(lanes, ({ one }) => ({
  board: one(boards, {
    fields: [lanes.boardId],
    references: [boards.id],
  }),
}));
```

---

## 5. High-Level Task Breakdown

### 5.1 KAN-01: View Kanban Board

| Task | Description |
|------|-------------|
| 5.1.1 | Create board/lane Drizzle schema and migration |
| 5.1.2 | Implement auto-create default board on registration |
| 5.1.3 | Create `GET /api/v1/boards/{id}/lanes` route |
| 5.1.4 | Create `/board` page component |
| 5.1.5 | Create `KanbanBoard` component (container) |
| 5.1.6 | Create `KanbanColumn` component |
| 5.1.7 | Create `useBoardTasks()` hook (fetches active + completed) |
| 5.1.8 | Implement task grouping by lane/status |
| 5.1.9 | Write tests |

### 5.2 KAN-02: Drag Task from Inbox to Board

| Task | Description |
|------|-------------|
| 5.2.1 | Install and configure @dnd-kit/core |
| 5.2.2 | Create `PATCH /api/v1/tasks/{id}/move` route |
| 5.2.3 | Implement `TaskRepository.move(id, status, laneId, position)` |
| 5.2.4 | Create `DraggableTaskCard` component |
| 5.2.5 | Create `DroppableColumn` component |
| 5.2.6 | Create `useMoveTask()` mutation hook |
| 5.2.7 | Implement optimistic update for drag |
| 5.2.8 | Log activity: "Moved from Inbox to {Lane}" |
| 5.2.9 | Write tests |

### 5.3 KAN-03: Drag Task Between Columns

| Task | Description |
|------|-------------|
| 5.3.1 | Extend DndContext to handle cross-column drops |
| 5.3.2 | Implement status change on drop (active ↔ completed) |
| 5.3.3 | Update completedAt when moving to Done |
| 5.3.4 | Clear completedAt when moving out of Done |
| 5.3.5 | Add drag overlay (ghost card) |
| 5.3.6 | Log activity with old/new lane |
| 5.3.7 | Write tests |

### 5.4 KAN-04: Reorder Tasks Within Column

| Task | Description |
|------|-------------|
| 5.4.1 | Implement sortable within columns using @dnd-kit/sortable |
| 5.4.2 | Implement fractional positioning algorithm |
| 5.4.3 | Update position on reorder |
| 5.4.4 | Add smooth reorder animation |
| 5.4.5 | Write tests |

**Fractional Positioning Algorithm:**
- Initial tasks get position 1000, 2000, 3000...
- Moving between positions 1000 and 2000 → new position 1500
- If precision exhausted, rebalance all positions

### 5.5 KAN-05: Click Task Card on Board

| Task | Description |
|------|-------------|
| 5.5.1 | Add onClick to board task cards |
| 5.5.2 | Reuse TaskModal from Sprint 2 |
| 5.5.3 | Update URL to /board?task={id} |
| 5.5.4 | Ensure modal works the same as inbox |
| 5.5.5 | Write tests |

### 5.6 Accessibility

| Task | Description |
|------|-------------|
| 5.6.1 | Add keyboard navigation (arrow keys to move) |
| 5.6.2 | Add ARIA labels for drag handles |
| 5.6.3 | Announce drag actions to screen readers |

---

## 6. Test Requirements

### 6.1 KAN-01 Tests

**API Tests:**
- `list board tasks returns active and completed`
- `lanes endpoint returns default lanes`

**UI Tests:**
- `board shows three columns`
- `columns show correct tasks`
- `columns show task count`

### 6.2 KAN-02 Tests

**API Tests:**
- `move task changes status from inbox to active`
- `move task sets lane_id`

**UI Tests:**
- `can drag task to board column`
- `task appears in target column`
- `task removed from inbox`

### 6.3 KAN-03 Tests

**API Tests:**
- `move to Done sets status=completed and completedAt`
- `move from Done clears completedAt`

**UI Tests:**
- `can drag between columns`
- `visual feedback during drag`
- `task moves to new column on drop`

### 6.4 KAN-04 Tests

**API Tests:**
- `move task updates position`
- `position calculation is correct (midpoint)`

**UI Tests:**
- `can reorder within column`
- `order persists after page reload`

### 6.5 KAN-05 Tests

**UI Tests:**
- `clicking card opens modal`
- `URL updates with task id`
- `can edit task from board modal`

---

## 7. Definition of Done

- [ ] Board page shows three columns
- [ ] Tasks grouped correctly by status/lane
- [ ] Drag-and-drop works between columns
- [ ] Drag-and-drop works within columns
- [ ] Clicking task opens modal
- [ ] Keyboard accessible
- [ ] All API endpoints working
- [ ] All tests passing
- [ ] Activity log records moves
