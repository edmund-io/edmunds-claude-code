# Sprint 6: Sync & History

**Stories:** POM-06, ACT-01, ACT-02
**Goal:** Timer syncs across tabs/devices, users can view task activity history.

---

## 1. Sprint Overview

This sprint delivers real-time sync and activity history. By the end, users can:
- See timer state sync across browser tabs
- View complete activity history for any task
- See pomodoro counts on tasks

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Sections 4.4 and 4.5 for full acceptance criteria:
- **POM-06**: Timer Syncs Across Tabs/Devices
- **ACT-01**: View Task Activity Log
- **ACT-02**: See Pomodoro Count on Task

---

## 3. API Specifications

### 3.1 GET /api/v1/tasks/{id}/activities

**Purpose:** Get activity history for a task

**Headers:** `Authorization: Bearer {accessToken}`

**Query Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| page | number | 1 | Page number |
| pageSize | number | 20 | Items per page |

**Response 200:**
```
{
  data: [
    {
      id: uuid
      action: string
      changes: {
        [field]: { old: any, new: any }
      } | null
      createdAt: datetime
    }
  ],
  meta: { pagination: {...} }
}
```

**Action Types:**
- `created` - Task was created
- `updated` - Task fields changed (changes object has details)
- `moved` - Task moved between lanes
- `deleted` - Task was deleted
- `restored` - Task was restored
- `pomodoro_started` - Pomodoro started for this task
- `pomodoro_completed` - Pomodoro completed for this task
- `pomodoro_cancelled` - Pomodoro cancelled for this task

**Example Response:**
```json
{
  "data": [
    {
      "id": "abc-123",
      "action": "moved",
      "changes": {
        "laneId": {
          "old": "lane-todo-id",
          "new": "lane-progress-id"
        }
      },
      "createdAt": "2026-01-25T10:30:00Z"
    },
    {
      "id": "abc-122",
      "action": "updated",
      "changes": {
        "priority": {
          "old": "medium",
          "new": "high"
        }
      },
      "createdAt": "2026-01-25T10:15:00Z"
    },
    {
      "id": "abc-121",
      "action": "created",
      "changes": null,
      "createdAt": "2026-01-25T10:00:00Z"
    }
  ]
}
```

---

### 3.2 GET /api/v1/tasks/{id}/pomodoros

**Purpose:** Get pomodoro sessions for a task

**Headers:** `Authorization: Bearer {accessToken}`

**Response 200:**
```
{
  data: [
    {
      id: uuid
      status: "completed" | "cancelled"
      durationSeconds: number
      startedAt: datetime
      completedAt: datetime | null
      cancelledAt: datetime | null
    }
  ]
}
```

---

### 3.3 Real-time Subscriptions (Socket.io)

**Namespace: `/sync`**

**Room: `user:{userId}`**

**Events Emitted (Server → Client):**

`pomodoro:update`
```
{
  pomodoroId: uuid
  status: "running" | "paused" | "completed" | "cancelled"
  remainingSeconds: number
  taskId: uuid | null
}
```

`task:created`
```
{
  task: { id, title, status, ... }
}
```

`task:updated`
```
{
  taskId: uuid
  changes: { [field]: newValue }
}
```

`task:deleted`
```
{
  taskId: uuid
}
```

**Events Received (Client → Server):**
- `subscribe` - Join user's room for updates
- `unsubscribe` - Leave user's room

---

## 4. Database Requirements

### Tables Required

**activity_log** (already defined in Phase 2)
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| user_id | uuid | FK → users(id), not null |
| entity_type | varchar(50) | not null (task, pomodoro) |
| entity_id | uuid | not null |
| action | varchar(50) | not null |
| changes | jsonb | nullable |
| related_entity_type | varchar(50) | nullable |
| related_entity_id | uuid | nullable |
| created_at | timestamptz | default now() |
| date_bucket | date | generated, for partitioning |

### Indexes
```sql
CREATE INDEX idx_activity_entity ON activity_log(entity_type, entity_id, created_at DESC);
CREATE INDEX idx_activity_user_date ON activity_log(user_id, date_bucket DESC);
```

### Drizzle Schema

```typescript
import { pgTable, uuid, varchar, jsonb, timestamp, date, index } from 'drizzle-orm/pg-core';
import { sql } from 'drizzle-orm';

export const activityLog = pgTable('activity_log', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  entityType: varchar('entity_type', { length: 50 }).notNull(),
  entityId: uuid('entity_id').notNull(),
  action: varchar('action', { length: 50 }).notNull(),
  changes: jsonb('changes').$type<Record<string, { old: unknown; new: unknown }> | null>(),
  relatedEntityType: varchar('related_entity_type', { length: 50 }),
  relatedEntityId: uuid('related_entity_id'),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
  dateBucket: date('date_bucket').generatedAlwaysAs(sql`DATE(created_at)`),
}, (table) => ({
  entityIdx: index('idx_activity_entity').on(table.entityType, table.entityId, table.createdAt),
  userDateIdx: index('idx_activity_user_date').on(table.userId, table.dateBucket),
}));
```

---

## 5. High-Level Task Breakdown

### 5.1 POM-06: Timer Syncs Across Tabs

| Task | Description |
|------|-------------|
| 5.1.1 | Set up Socket.io server with `/sync` namespace |
| 5.1.2 | Create `SocketManager` class for connection management |
| 5.1.3 | Implement `subscribeToPomodoroSync(userId)` via Socket.io room |
| 5.1.4 | Emit pomodoro updates on start/pause/resume/complete/cancel |
| 5.1.5 | Create `useRealtimePomodoro()` hook with Socket.io client |
| 5.1.6 | Update `usePomodoroStore` to handle incoming sync events |
| 5.1.7 | Add Socket.io connection in dashboard layout |
| 5.1.8 | Handle tab visibility (disconnect when hidden, reconnect on focus) |
| 5.1.9 | Write tests |

### 5.2 ACT-01: View Task Activity Log

| Task | Description |
|------|-------------|
| 5.2.1 | Create `GET /api/v1/tasks/{id}/activities` route |
| 5.2.2 | Implement `ActivityRepository.findByEntity(type, id)` |
| 5.2.3 | Ensure activity is logged on all task mutations |
| 5.2.4 | Create `ActivityLog` component (list of events) |
| 5.2.5 | Create `ActivityItem` component (single event) |
| 5.2.6 | Create `useTaskActivities(taskId)` query hook |
| 5.2.7 | Add "Activity" tab to TaskModal |
| 5.2.8 | Format timestamps in user's timezone |
| 5.2.9 | Format change descriptions (e.g., "Priority changed from Medium to High") |
| 5.2.10 | Write tests |

### 5.3 ACT-02: See Pomodoro Count on Task

| Task | Description |
|------|-------------|
| 5.3.1 | Ensure task.completedPomodoros is incremented on pomodoro complete |
| 5.3.2 | Create `GET /api/v1/tasks/{id}/pomodoros` route |
| 5.3.3 | Implement `PomodoroRepository.findByTask(taskId)` |
| 5.3.4 | Update `TaskCard` to show "X/Y 🍅" (completed/estimated) |
| 5.3.5 | Add pomodoro session list to Timer tab |
| 5.3.6 | Create `PomodoroSessionList` component |
| 5.3.7 | Create `useTaskPomodoros(taskId)` query hook |
| 5.3.8 | Write tests |

### 5.4 Task Sync (Real-time Updates)

| Task | Description |
|------|-------------|
| 5.4.1 | Set up Socket.io events for task changes (created/updated/deleted) |
| 5.4.2 | Create `subscribeToTaskChanges(userId)` via Socket.io |
| 5.4.3 | Create `useRealtimeTasks()` hook with Socket.io client |
| 5.4.4 | Invalidate React Query cache on task change events |
| 5.4.5 | Test multi-tab task updates |
| 5.4.6 | Write tests |

---

## 6. Test Requirements

### 6.1 POM-06 Tests

**API/Socket.io Tests:**
- `starting pomodoro emits to user's room`
- `pausing pomodoro emits updated state`
- `completing pomodoro emits completion event`

**UI Tests:**
- `timer in tab 2 updates when started in tab 1`
- `pause in tab 1 reflects in tab 2`
- `completion in tab 1 shows in tab 2`

### 6.2 ACT-01 Tests

**API Tests:**
- `get activities returns history for task`
- `activities ordered newest first`
- `activities paginated correctly`
- `creating task logs 'created' activity`
- `updating task logs 'updated' activity with changes`
- `moving task logs 'moved' activity`
- `deleting task logs 'deleted' activity`

**UI Tests:**
- `activity tab shows event list`
- `events show timestamp and description`
- `changes show old and new values`

### 6.3 ACT-02 Tests

**API Tests:**
- `completing pomodoro increments task.completedPomodoros`
- `get task pomodoros returns sessions`

**UI Tests:**
- `task card shows pomodoro count`
- `shows completed vs estimated (2/4 🍅)`
- `timer tab shows session history`

---

## 7. Activity Logging Implementation

**Where to Log Activities:**

| Operation | Action | Changes |
|-----------|--------|---------|
| Task created | `created` | null |
| Task title changed | `updated` | `{ title: { old, new } }` |
| Task priority changed | `updated` | `{ priority: { old, new } }` |
| Task moved between lanes | `moved` | `{ laneId: { old, new } }` |
| Task completed | `updated` | `{ status: { old, new } }` |
| Task deleted | `deleted` | null |
| Pomodoro started | `pomodoro_started` | `{ pomodoroId }` |
| Pomodoro completed | `pomodoro_completed` | `{ pomodoroId, duration }` |
| Pomodoro cancelled | `pomodoro_cancelled` | `{ pomodoroId }` |

**Implementation Pattern:**
```typescript
// In TaskRepository.update()
async update(id: string, userId: string, data: Partial<Task>) {
  const existing = await this.findById(id, userId);
  const updated = await this.repository.save({ ...existing, ...data });

  // Log changes
  const changes = this.diffChanges(existing, updated);
  if (Object.keys(changes).length > 0) {
    await this.activityRepository.log({
      userId,
      entityType: 'task',
      entityId: id,
      action: 'updated',
      changes
    });
  }

  return updated;
}
```

---

## 8. Definition of Done

- [ ] Timer state syncs across browser tabs within 2 seconds
- [ ] Task changes sync across tabs
- [ ] Activity tab shows complete history
- [ ] Activities include old/new values for changes
- [ ] Pomodoro count visible on task cards
- [ ] Session history visible in timer tab
- [ ] All Socket.io subscriptions clean up on unmount
- [ ] All API endpoints working
- [ ] All tests passing
