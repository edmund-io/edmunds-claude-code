# Sprint 5: Pomodoro Timer

**Stories:** POM-01, POM-02, POM-03, POM-04, POM-05
**Goal:** Users can start, pause, stop, and complete pomodoro timers attached to tasks.

---

## 1. Sprint Overview

This sprint delivers the core pomodoro timer functionality. By the end, users can:
- Start a 25-minute pomodoro for a task
- See the active timer in the header on all pages
- Pause and resume the timer
- Stop/cancel a timer early
- Receive notifications when timer completes

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Section 4.4 for full acceptance criteria:
- **POM-01**: Start Pomodoro for Task
- **POM-02**: See Active Timer in Header
- **POM-03**: Pause Pomodoro
- **POM-04**: Stop/Cancel Pomodoro
- **POM-05**: Complete Pomodoro

---

## 3. API Specifications

### 3.1 POST /api/v1/pomodoros

**Purpose:** Start a new pomodoro session

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```
{
  taskId: uuid (optional - can run timer without task)
  durationSeconds: number (optional, default 1500 = 25 min)
}
```

**Response 201:**
```
{
  data: {
    id: uuid
    taskId: uuid | null
    status: "running"
    durationSeconds: number
    startedAt: datetime
    pausedAt: null
    totalPausedSeconds: 0
    task: { id, title } | null
  }
}
```

**Behavior:**
- If user has an active pomodoro (running/paused), it is cancelled first
- Only one active pomodoro per user enforced at DB level

---

### 3.2 GET /api/v1/pomodoros/active

**Purpose:** Get the user's currently active pomodoro (if any)

**Headers:** `Authorization: Bearer {accessToken}`

**Response 200:**
```
{
  data: {
    id: uuid
    taskId: uuid | null
    status: "running" | "paused"
    durationSeconds: number
    startedAt: datetime
    pausedAt: datetime | null
    totalPausedSeconds: number
    task: { id, title } | null
  } | null
}
```

---

### 3.3 PATCH /api/v1/pomodoros/{id}

**Purpose:** Update pomodoro state (pause, resume, complete, cancel)

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```
{
  action: "pause" | "resume" | "complete" | "cancel"
}
```

**Response 200:**
```
{
  data: {
    id: uuid
    status: "running" | "paused" | "completed" | "cancelled"
    pausedAt: datetime | null
    completedAt: datetime | null
    cancelledAt: datetime | null
    totalPausedSeconds: number
  }
}
```

**Action Behaviors:**

| Action | From Status | To Status | Side Effects |
|--------|-------------|-----------|--------------|
| pause | running | paused | Sets pausedAt |
| resume | paused | running | Adds to totalPausedSeconds |
| complete | running | completed | Sets completedAt, increments task.completedPomodoros |
| cancel | running/paused | cancelled | Sets cancelledAt, no increment |

---

### 3.4 GET /api/v1/pomodoros

**Purpose:** List pomodoro history

**Headers:** `Authorization: Bearer {accessToken}`

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| taskId | uuid | Filter by task |
| status | string | Filter by status |
| from | datetime | Start date |
| to | datetime | End date |
| page | number | Page number |
| pageSize | number | Items per page |

**Response 200:**
```
{
  data: [
    {
      id: uuid
      taskId: uuid | null
      status: "completed" | "cancelled"
      durationSeconds: number
      startedAt: datetime
      completedAt: datetime | null
      cancelledAt: datetime | null
      totalPausedSeconds: number
      task: { id, title } | null
    }
  ],
  meta: { pagination: {...} }
}
```

---

## 4. Database Requirements

### Tables Required

**pomodoros**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| user_id | uuid | FK → users(id), not null |
| task_id | uuid | FK → tasks(id), nullable |
| status | varchar(20) | default 'running', check in (running, paused, completed, cancelled) |
| duration_seconds | integer | default 1500 |
| started_at | timestamptz | default now() |
| paused_at | timestamptz | nullable |
| completed_at | timestamptz | nullable |
| cancelled_at | timestamptz | nullable |
| total_paused_seconds | integer | default 0 |
| notes | text | nullable |
| interruptions | integer | default 0 |
| version | integer | default 1 |
| created_at | timestamptz | default now() |

**Constraint:** Only one active pomodoro per user
```sql
CREATE UNIQUE INDEX idx_one_active_pomodoro
ON pomodoros (user_id)
WHERE status IN ('running', 'paused');
```

### Drizzle Schema

```typescript
import { pgTable, uuid, varchar, integer, text, timestamp, uniqueIndex } from 'drizzle-orm/pg-core';
import { relations, sql } from 'drizzle-orm';

export const pomodoros = pgTable('pomodoros', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  taskId: uuid('task_id').references(() => tasks.id),
  status: varchar('status', { length: 20 }).default('running').notNull(),
  durationSeconds: integer('duration_seconds').default(1500).notNull(),
  startedAt: timestamp('started_at', { withTimezone: true }).defaultNow().notNull(),
  pausedAt: timestamp('paused_at', { withTimezone: true }),
  completedAt: timestamp('completed_at', { withTimezone: true }),
  cancelledAt: timestamp('cancelled_at', { withTimezone: true }),
  totalPausedSeconds: integer('total_paused_seconds').default(0).notNull(),
  notes: text('notes'),
  interruptions: integer('interruptions').default(0).notNull(),
  version: integer('version').default(1).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
}, (table) => ({
  // Only one active pomodoro per user (running or paused)
  oneActivePomodoro: uniqueIndex('idx_one_active_pomodoro')
    .on(table.userId)
    .where(sql`status IN ('running', 'paused')`),
}));

export const pomodorosRelations = relations(pomodoros, ({ one }) => ({
  task: one(tasks, {
    fields: [pomodoros.taskId],
    references: [tasks.id],
  }),
  user: one(users, {
    fields: [pomodoros.userId],
    references: [users.id],
  }),
}));
```

---

## 5. High-Level Task Breakdown

### 5.1 POM-01: Start Pomodoro for Task

| Task | Description |
|------|-------------|
| 5.1.1 | Create pomodoro Drizzle schema and migration |
| 5.1.2 | Create `PomodoroCreateSchema` (Zod) |
| 5.1.3 | Create `POST /api/v1/pomodoros` route |
| 5.1.4 | Implement `PomodoroRepository.create(userId, taskId, duration)` |
| 5.1.5 | Implement auto-cancel of existing active pomodoro |
| 5.1.6 | Create `usePomodoroStore` (Zustand) for client state |
| 5.1.7 | Create `PomodoroTimer` component |
| 5.1.8 | Create `TimerDisplay` component (shows MM:SS) |
| 5.1.9 | Create `useStartPomodoro()` mutation hook |
| 5.1.10 | Add "Timer" tab to TaskModal |
| 5.1.11 | Add "Start Pomodoro" button |
| 5.1.12 | Write tests |

### 5.2 POM-02: See Active Timer in Header

| Task | Description |
|------|-------------|
| 5.2.1 | Create `GET /api/v1/pomodoros/active` route |
| 5.2.2 | Implement `PomodoroRepository.findActive(userId)` |
| 5.2.3 | Create `HeaderTimer` component (compact display) |
| 5.2.4 | Create `useActivePomodoro()` query hook |
| 5.2.5 | Add timer to Header component |
| 5.2.6 | Implement client-side countdown (tick every second) |
| 5.2.7 | Sync server time on page load/focus |
| 5.2.8 | Click timer opens task modal |
| 5.2.9 | Write tests |

### 5.3 POM-03: Pause Pomodoro

| Task | Description |
|------|-------------|
| 5.3.1 | Create `PATCH /api/v1/pomodoros/{id}` route |
| 5.3.2 | Implement `PomodoroRepository.pause(id, userId)` |
| 5.3.3 | Implement `PomodoroRepository.resume(id, userId)` |
| 5.3.4 | Calculate totalPausedSeconds on resume |
| 5.3.5 | Create `TimerControls` component (pause/resume buttons) |
| 5.3.6 | Create `usePausePomodoro()` mutation hook |
| 5.3.7 | Create `useResumePomodoro()` mutation hook |
| 5.3.8 | Update UI to show "Paused" state |
| 5.3.9 | Write tests |

### 5.4 POM-04: Stop/Cancel Pomodoro

| Task | Description |
|------|-------------|
| 5.4.1 | Implement `PomodoroRepository.cancel(id, userId)` |
| 5.4.2 | Add Stop button to TimerControls |
| 5.4.3 | Create `useCancelPomodoro()` mutation hook |
| 5.4.4 | Add confirmation dialog before cancel |
| 5.4.5 | Clear client state on cancel |
| 5.4.6 | Log activity as cancelled |
| 5.4.7 | Write tests |

### 5.5 POM-05: Complete Pomodoro

| Task | Description |
|------|-------------|
| 5.5.1 | Implement `PomodoroRepository.complete(id, userId)` |
| 5.5.2 | Increment task.completedPomodoros on complete |
| 5.5.3 | Detect completion on client (remainingSeconds = 0) |
| 5.5.4 | Create `useCompletePomodoro()` mutation hook |
| 5.5.5 | Add audio notification file (/sounds/complete.mp3) |
| 5.5.6 | Implement audio playback on complete |
| 5.5.7 | Request browser notification permission |
| 5.5.8 | Send browser notification on complete |
| 5.5.9 | Create completion dialog/modal |
| 5.5.10 | Log activity as completed |
| 5.5.11 | Write tests |

---

## 6. Test Requirements

### 6.1 POM-01 Tests

**API Tests:**
- `start pomodoro → 201 + running status`
- `start pomodoro with task → task attached`
- `start pomodoro cancels existing active`
- `only one active pomodoro per user (DB constraint)`

**UI Tests:**
- `clicking Start shows countdown`
- `timer displays correct duration`

### 6.2 POM-02 Tests

**API Tests:**
- `get active returns running pomodoro`
- `get active returns paused pomodoro`
- `get active returns null when none`

**UI Tests:**
- `header shows timer when active`
- `timer updates every second`
- `clicking header timer opens modal`

### 6.3 POM-03 Tests

**API Tests:**
- `pause sets status=paused and pausedAt`
- `resume sets status=running and updates totalPausedSeconds`
- `pause non-running → 400`
- `resume non-paused → 400`

**UI Tests:**
- `pause button stops countdown`
- `shows "Paused" indicator`
- `resume button continues countdown`

### 6.4 POM-04 Tests

**API Tests:**
- `cancel sets status=cancelled and cancelledAt`
- `cancel does not increment completedPomodoros`

**UI Tests:**
- `stop button shows confirmation`
- `confirming stops timer`
- `timer clears from header`

### 6.5 POM-05 Tests

**API Tests:**
- `complete sets status=completed and completedAt`
- `complete increments task.completedPomodoros`

**UI Tests:**
- `timer reaching 0 triggers completion`
- `audio plays on completion`
- `notification shown (if permitted)`
- `completion modal appears`

---

## 7. Timer Calculation Logic

**Remaining Time Formula:**
```
elapsedSeconds = (now - startedAt) / 1000
if (status === 'paused'):
  elapsedSeconds = (pausedAt - startedAt) / 1000
effectiveElapsed = elapsedSeconds - totalPausedSeconds
remainingSeconds = max(0, durationSeconds - effectiveElapsed)
```

**Client Sync:**
- On page load: fetch active pomodoro, calculate remaining
- On focus: re-fetch to sync with server
- Tick locally every second
- Auto-complete when remaining hits 0

---

## 8. Definition of Done

- [ ] Can start pomodoro for a task
- [ ] Timer visible in header on all pages
- [ ] Can pause and resume timer
- [ ] Can stop/cancel timer with confirmation
- [ ] Completion triggers audio + notification
- [ ] Task's completedPomodoros incremented on complete
- [ ] All API endpoints working
- [ ] All tests passing
- [ ] Activity logged for start/pause/complete/cancel
