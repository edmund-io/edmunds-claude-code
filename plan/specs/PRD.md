# Getting Pomodoros Done - Product Requirements Document

**Version:** 2.0
**Date:** January 25, 2026

---

## 1. App Description

**Getting Pomodoros Done (GPD)** is a personal productivity application that combines the **Getting Things Done (GTD)** capture-and-organize methodology with the **Pomodoro Technique** for focused execution.

### Core Concept

Users capture tasks into an **Inbox** (GTD-style brain dump), then organize them onto a **Kanban Board** for execution. When ready to work, users start a **Pomodoro Timer** attached to a task. The app tracks all changes and completed pomodoros, providing visibility into productivity patterns.

### Key Differentiators

- **Single-user focus**: No team features, optimized for personal productivity
- **Timer-first design**: Pomodoro timer is central, not an afterthought
- **Complete history**: Every change is tracked (SCD Type 2) for full audit trail
- **Cross-platform sync**: Timer state syncs across all devices in real-time

---

## 2. User Personas

### Primary: "Focused Developer"
- Works on complex coding tasks requiring deep focus
- Needs 25-minute protected focus blocks
- Wants to track time spent on different projects
- Uses macOS primarily, sometimes iOS
- Values keyboard shortcuts and minimal friction

### Secondary: "Organized Professional"
- Manages multiple responsibilities and projects
- Uses GTD methodology for task organization
- Needs quick capture and review workflows
- Works across Windows and mobile devices

---

## 3. Application Pages & Navigation

### 3.1 Page Map

```
/ (root)
├── /login                    # Login page
├── /register                 # Registration page
├── /forgot-password          # Password reset request
├── /reset-password           # Password reset form (from email link)
│
└── /app (authenticated)
    ├── /inbox               # Task inbox (default landing)
    ├── /board               # Kanban board
    ├── /profile             # User profile & settings
    └── /analytics           # Productivity statistics (Phase 2)
```

### 3.2 Global UI Elements

**Header Bar** (present on all authenticated pages)
- Logo/app name (links to /inbox)
- Navigation: Inbox | Board | Profile
- Active timer indicator (always visible if pomodoro running)
- User avatar dropdown (Profile, Logout)

**Active Timer Widget** (header)
- Shows: task title (truncated), countdown MM:SS
- Click expands to show pause/stop controls
- Pulses/animates when < 5 minutes remaining

---

## 4. Detailed User Stories

### 4.1 Authentication Stories

---

#### AUTH-01: Create Account

**As a** new user
**I want to** create an account with my email and password
**So that** I can save my tasks and access them from any device

**What the user sees:**
- Registration page with form fields: Email, Password, Confirm Password
- "Create Account" button
- Link to login page ("Already have an account?")
- Form validation errors inline below fields

**Acceptance Criteria:**
- [ ] Email field validates format (shows error: "Please enter a valid email")
- [ ] Password requires minimum 8 characters (shows error if too short)
- [ ] Password and Confirm Password must match
- [ ] Submit button disabled until form is valid
- [ ] On success: redirect to /inbox with welcome message
- [ ] On duplicate email: show error "An account with this email already exists"
- [ ] Loading state shows spinner on button during submission

**API Requirements:**
- `POST /api/v1/auth/register`

---

#### AUTH-02: Log In

**As a** returning user
**I want to** log in with my credentials
**So that** I can access my tasks

**What the user sees:**
- Login page with Email and Password fields
- "Log In" button
- "Forgot password?" link
- Link to registration ("Don't have an account?")

**Acceptance Criteria:**
- [ ] Email and password fields required
- [ ] On success: redirect to /inbox (or last visited page)
- [ ] On invalid credentials: show error "Invalid email or password"
- [ ] Rate limiting after 5 failed attempts (show "Too many attempts, try again in X minutes")
- [ ] Session persists across browser close (remember me default on)

**API Requirements:**
- `POST /api/v1/auth/login`

---

#### AUTH-03: Log Out

**As a** logged-in user
**I want to** log out
**So that** I can secure my account on shared devices

**What the user sees:**
- "Logout" option in user avatar dropdown menu
- Confirmation is instant (no modal)

**Acceptance Criteria:**
- [ ] Clicking logout immediately clears session
- [ ] Redirect to /login
- [ ] If pomodoro was active, it is paused (not cancelled)
- [ ] Works from any page

**API Requirements:**
- `POST /api/v1/auth/logout`

---

#### AUTH-04: Reset Password

**As a** user who forgot my password
**I want to** reset it via email
**So that** I can regain access to my account

**What the user sees:**
1. Forgot password page: email field + "Send Reset Link" button
2. Success message: "Check your email for a reset link"
3. Email contains link to /reset-password?token=xxx
4. Reset page: new password + confirm password fields

**Acceptance Criteria:**
- [ ] Email field validates format
- [ ] Always shows success message (don't reveal if email exists)
- [ ] Reset link expires after 1 hour
- [ ] Reset link is single-use
- [ ] New password must meet complexity requirements
- [ ] On success: redirect to /login with "Password updated" message

**API Requirements:**
- `POST /api/v1/auth/forgot-password`
- `POST /api/v1/auth/reset-password`

---

#### AUTH-05: View Current Session

**As a** logged-in user
**I want to** see my account information
**So that** I can verify I'm logged in as the right user

**What the user sees:**
- User avatar and email in header dropdown
- Profile page shows full account details

**Acceptance Criteria:**
- [ ] Header shows user avatar (or initial if no avatar)
- [ ] Dropdown shows user email
- [ ] Profile page shows: email, display name, member since date

**API Requirements:**
- `GET /api/v1/auth/me`

---

### 4.2 Task Inbox Stories

---

#### INB-01: Quick Add Task

**As a** user
**I want to** quickly capture a task with just a title
**So that** I can dump thoughts without friction (GTD capture)

**What the user sees:**
- Prominent text input at top of inbox: "Add a task..."
- Input + Add button on same line
- New task appears at top of inbox list

**Acceptance Criteria:**
- [ ] Pressing Enter submits (no mouse required)
- [ ] Input clears after successful add
- [ ] Task appears immediately (optimistic update)
- [ ] Title is required (button disabled if empty)
- [ ] Title max length: 200 characters
- [ ] Task gets default priority: "medium"
- [ ] Focus returns to input after adding

**API Requirements:**
- `POST /api/v1/tasks`

---

#### INB-02: View Inbox Tasks

**As a** user
**I want to** see all my inbox tasks in a list
**So that** I can review what needs to be organized

**What the user sees:**
- List of task cards, most recent at top
- Each card shows: title, priority badge, tags, pomodoro estimate
- Empty state: "Your inbox is empty. Add a task above."

**Acceptance Criteria:**
- [ ] Tasks ordered by creation date (newest first) by default
- [ ] Pagination or infinite scroll after 20 tasks
- [ ] Shows loading skeleton while fetching
- [ ] Empty state is friendly, not an error

**API Requirements:**
- `GET /api/v1/tasks?status=inbox`

---

#### INB-03: Click Task to Open Modal

**As a** user
**I want to** click a task card to see full details
**So that** I can view and edit all task information

**What the user sees:**
- Click anywhere on task card
- Modal slides in from right (or overlay)
- Modal shows all task fields and activity log

**Acceptance Criteria:**
- [ ] Modal opens on click
- [ ] ESC key closes modal
- [ ] Clicking outside modal closes it
- [ ] URL updates to /inbox?task={id} (shareable)
- [ ] Back button closes modal (browser history)

---

#### INB-04: Edit Task Title

**As a** user
**I want to** edit a task's title
**So that** I can clarify or correct it

**What the user sees:**
- In modal: title is editable text field
- Changes save automatically (debounced)

**Acceptance Criteria:**
- [ ] Title field is pre-filled with current value
- [ ] Auto-save after 500ms of no typing
- [ ] Show "Saving..." indicator during save
- [ ] Show "Saved" confirmation briefly
- [ ] Validation: title cannot be empty

**API Requirements:**
- `PATCH /api/v1/tasks/{id}`

---

#### INB-05: Edit Task Description (Markdown)

**As a** user
**I want to** add a detailed description with markdown
**So that** I can include notes, links, and formatted text

**What the user sees:**
- In modal: description textarea with toolbar
- Toggle between Edit and Preview modes
- Preview renders markdown

**Acceptance Criteria:**
- [ ] Supports: headers, bold, italic, lists, links, code blocks
- [ ] Edit mode: plain textarea with markdown
- [ ] Preview mode: rendered HTML
- [ ] Auto-saves like title
- [ ] Optional (can be empty)

**API Requirements:**
- `PATCH /api/v1/tasks/{id}`

---

#### INB-06: Set Task Priority

**As a** user
**I want to** set a priority level on a task
**So that** I can identify what's most important

**What the user sees:**
- In modal: priority dropdown
- Options: Low, Medium (default), High, Urgent
- Each level has distinct color

**Acceptance Criteria:**
- [ ] Four levels: low (blue), medium (yellow), high (orange), urgent (red)
- [ ] Default is "medium" for new tasks
- [ ] Change saves immediately
- [ ] Priority badge visible on task card in list

**API Requirements:**
- `PATCH /api/v1/tasks/{id}`

---

#### INB-07: Add Tags to Task

**As a** user
**I want to** add tags to a task
**So that** I can categorize and filter tasks

**What the user sees:**
- In modal: tag input with autocomplete
- Shows existing tags as pills
- Can create new tag inline

**Acceptance Criteria:**
- [ ] Autocomplete shows user's existing tags
- [ ] Typing new name + Enter creates new tag
- [ ] Tags have user-customizable colors
- [ ] Click X on tag pill to remove
- [ ] Max 10 tags per task

**API Requirements:**
- `GET /api/v1/tags`
- `POST /api/v1/tags`
- `PATCH /api/v1/tasks/{id}` (tagIds array)

---

#### INB-08: Set Pomodoro Estimate

**As a** user
**I want to** estimate how many pomodoros a task will take
**So that** I can plan my work and see progress

**What the user sees:**
- In modal: number input or stepper (1-8)
- Shows as "Estimated: X 🍅"

**Acceptance Criteria:**
- [ ] Range: 1-8 pomodoros
- [ ] Optional (can be null)
- [ ] Shows completed vs estimated on card: "2/4 🍅"

**API Requirements:**
- `PATCH /api/v1/tasks/{id}`

---

#### INB-09: Delete Task

**As a** user
**I want to** delete a task
**So that** I can remove items I no longer need

**What the user sees:**
- In modal: "Delete" button (destructive style)
- Confirmation: "Delete this task? This cannot be undone."

**Acceptance Criteria:**
- [ ] Requires confirmation
- [ ] Soft delete (is_deleted flag)
- [ ] Task disappears from list
- [ ] Modal closes after delete
- [ ] Activity log records deletion

**API Requirements:**
- `DELETE /api/v1/tasks/{id}`

---

#### INB-10: Filter Inbox by Tag

**As a** user
**I want to** filter inbox tasks by tag
**So that** I can focus on a specific category

**What the user sees:**
- Filter dropdown or tag pills above list
- Shows "Filtered by: [tag]" indicator
- "Clear filter" option

**Acceptance Criteria:**
- [ ] Single tag filter at a time
- [ ] URL updates: /inbox?tag={tagId}
- [ ] Count shows filtered total
- [ ] Clear returns to unfiltered view

**API Requirements:**
- `GET /api/v1/tasks?status=inbox&tagId={id}`

---

### 4.3 Kanban Board Stories

---

#### KAN-01: View Kanban Board

**As a** user
**I want to** see my tasks organized in columns
**So that** I can visualize my workflow

**What the user sees:**
- Three columns: "To Do", "In Progress", "Done"
- Tasks displayed as cards in each column
- Horizontal scroll if needed on mobile

**Acceptance Criteria:**
- [ ] Board shows only tasks with status "active" or "completed"
- [ ] "To Do" = active tasks not in progress
- [ ] "In Progress" = active tasks with lane_id set
- [ ] "Done" = completed tasks
- [ ] Columns have task count in header

**API Requirements:**
- `GET /api/v1/tasks?status=active,completed`

---

#### KAN-02: Drag Task from Inbox to Board

**As a** user
**I want to** drag a task from inbox to the board
**So that** I can start working on it

**What the user sees:**
- Inbox sidebar (or tasks can be dragged from /inbox)
- Drop onto any board column

**Acceptance Criteria:**
- [ ] Dragging task shows ghost/preview
- [ ] Drop zones highlight on hover
- [ ] Task moves from inbox to board column
- [ ] Status changes from "inbox" to "active"
- [ ] Activity logged: "Moved from Inbox to To Do"

**API Requirements:**
- `PATCH /api/v1/tasks/{id}` (status, lane_id)

---

#### KAN-03: Drag Task Between Columns

**As a** user
**I want to** drag tasks between columns
**So that** I can update their status

**What the user sees:**
- Drag card from one column to another
- Card animates to new position

**Acceptance Criteria:**
- [ ] Drag works with mouse and touch
- [ ] Keyboard accessible (select + arrow keys)
- [ ] Dropping in "Done" sets status to "completed"
- [ ] Activity logged with previous and new column

**API Requirements:**
- `PATCH /api/v1/tasks/{id}` (status, lane_id)

---

#### KAN-04: Reorder Tasks Within Column

**As a** user
**I want to** reorder tasks within a column
**So that** I can prioritize visually

**What the user sees:**
- Drag task up/down within same column
- Other cards shift to make room

**Acceptance Criteria:**
- [ ] Position persists across sessions
- [ ] Uses fractional positioning (no reindex needed)
- [ ] Smooth animation during reorder

**API Requirements:**
- `PATCH /api/v1/tasks/{id}` (position)

---

#### KAN-05: Click Task Card on Board

**As a** user
**I want to** click a task on the board to open details
**So that** I can edit or start a pomodoro

**What the user sees:**
- Same modal as inbox
- Modal includes timer controls

**Acceptance Criteria:**
- [ ] Same modal behavior as inbox
- [ ] URL: /board?task={id}
- [ ] Timer tab is visible for board tasks

---

### 4.4 Pomodoro Timer Stories

---

#### POM-01: Start Pomodoro for Task

**As a** user
**I want to** start a 25-minute pomodoro timer for a task
**So that** I can focus on that task

**What the user sees:**
- In task modal: "Timer" tab
- "Start Pomodoro" button
- Countdown display: 25:00

**Acceptance Criteria:**
- [ ] Default duration: 25 minutes
- [ ] Timer starts immediately on click
- [ ] Only one pomodoro can be active at a time
- [ ] Starting new pomodoro cancels previous
- [ ] Task association recorded

**API Requirements:**
- `POST /api/v1/pomodoros` (taskId, durationSeconds)

---

#### POM-02: See Active Timer in Header

**As a** user
**I want to** see my active timer regardless of which page I'm on
**So that** I always know time remaining

**What the user sees:**
- Header widget shows: "Task Title - 14:32"
- Click expands to show controls

**Acceptance Criteria:**
- [ ] Timer visible on all authenticated pages
- [ ] Updates every second
- [ ] Task title truncated if long
- [ ] Clicking opens task modal

---

#### POM-03: Pause Pomodoro

**As a** user
**I want to** pause the timer
**So that** I can handle interruptions without losing progress

**What the user sees:**
- Pause button appears while timer running
- Timer freezes, shows "Paused"
- "Resume" button replaces pause

**Acceptance Criteria:**
- [ ] Pause stops countdown
- [ ] Tracks total paused time
- [ ] Resume continues from where paused
- [ ] Paused time doesn't count toward focus time

**API Requirements:**
- `PATCH /api/v1/pomodoros/{id}` (status: "paused")

---

#### POM-04: Stop/Cancel Pomodoro

**As a** user
**I want to** stop the timer early
**So that** I can abandon an unproductive session

**What the user sees:**
- Stop button (destructive style)
- Confirmation: "Stop this pomodoro? Progress will be lost."

**Acceptance Criteria:**
- [ ] Requires confirmation
- [ ] Pomodoro marked as "cancelled"
- [ ] Does not increment task's completed count
- [ ] Activity logged as cancelled

**API Requirements:**
- `PATCH /api/v1/pomodoros/{id}` (status: "cancelled")

---

#### POM-05: Complete Pomodoro

**As a** user
**I want to** be notified when my pomodoro completes
**So that** I know to take a break

**What the user sees:**
- Timer reaches 00:00
- Sound plays (if enabled)
- Browser notification (if permitted)
- Modal: "Pomodoro Complete! Time for a break."

**Acceptance Criteria:**
- [ ] Audio notification plays
- [ ] Browser notification if permitted
- [ ] Task's completed_pomodoros increments
- [ ] Activity logged as completed
- [ ] Modal offers: "Start Break" or "Start Another"

**API Requirements:**
- `PATCH /api/v1/pomodoros/{id}` (status: "completed")
- Auto-updates task's completed_pomodoros

---

#### POM-06: Timer Syncs Across Tabs/Devices

**As a** user
**I want to** see the same timer state on all my devices
**So that** I can switch devices without confusion

**What the user sees:**
- Open app in two tabs
- Start timer in tab 1
- Timer appears in tab 2 within 2 seconds

**Acceptance Criteria:**
- [ ] Real-time sync via WebSocket/Supabase Realtime
- [ ] State includes: remaining time, status, task
- [ ] Pause/resume syncs
- [ ] Stop syncs

---

### 4.5 Activity & History Stories

---

#### ACT-01: View Task Activity Log

**As a** user
**I want to** see the history of changes to a task
**So that** I can understand what happened

**What the user sees:**
- In task modal: "Activity" tab
- List of events, newest first
- Each event: timestamp, action, details

**Acceptance Criteria:**
- [ ] Shows: created, title changed, moved, pomodoro completed, etc.
- [ ] Shows old and new values for changes
- [ ] Timestamps in user's timezone
- [ ] Paginated if > 20 items

**API Requirements:**
- `GET /api/v1/tasks/{id}/activities`

---

#### ACT-02: See Pomodoro Count on Task

**As a** user
**I want to** see how many pomodoros I've completed for a task
**So that** I can track progress

**What the user sees:**
- On task card: "2/4 🍅" (completed/estimated)
- In modal: same, plus list of pomodoro sessions

**Acceptance Criteria:**
- [ ] Shows completed count always
- [ ] Shows estimate if set
- [ ] Updates immediately after pomodoro completes

---

### 4.6 Profile Stories

---

#### PRO-01: View Profile

**As a** user
**I want to** see my profile information
**So that** I can verify my account details

**What the user sees:**
- Profile page with: email, display name, avatar, member since
- "Edit Profile" button

**Acceptance Criteria:**
- [ ] Email is read-only
- [ ] Shows member since date
- [ ] Shows total pomodoros completed (all time)

**API Requirements:**
- `GET /api/v1/auth/me`

---

#### PRO-02: Update Display Name

**As a** user
**I want to** set a display name
**So that** I can personalize my account

**What the user sees:**
- Edit form with display name field
- Save button

**Acceptance Criteria:**
- [ ] Max 100 characters
- [ ] Can be empty (falls back to email)
- [ ] Updates header avatar dropdown

**API Requirements:**
- `PATCH /api/v1/users/me`

---

## 5. UI Wireframes (Text Description)

### 5.1 Login Page

```
┌─────────────────────────────────────┐
│           [Logo] GPD                │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Email                       │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ Password                    │   │
│  └─────────────────────────────┘   │
│                                     │
│  [      Log In (primary)      ]    │
│                                     │
│  Forgot password?                   │
│                                     │
│  ─────────── or ───────────        │
│                                     │
│  Don't have an account? Sign up    │
└─────────────────────────────────────┘
```

### 5.2 Inbox Page

```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Inbox | Board | Profile      [🍅 14:32] [Avatar]│
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Inbox                           [Filter: All Tags ▾]  │
│                                                         │
│  ┌───────────────────────────────────┬─────────┐       │
│  │ Add a task...                     │ [+ Add] │       │
│  └───────────────────────────────────┴─────────┘       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Refactor authentication module         [urgent] │   │
│  │ #backend  #auth                         2/4 🍅  │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Write unit tests for timer component   [medium] │   │
│  │ #frontend  #testing                             │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Review PR #42                            [high] │   │
│  │ #review                                   1 🍅   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.3 Kanban Board

```
┌────────────────────────────────────────────────────────────────┐
│ [Logo]  Inbox | Board | Profile           [🍅 14:32] [Avatar] │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   TO DO (3)          │  IN PROGRESS (1)   │  DONE (5)         │
│  ──────────────────  │  ─────────────────  │  ──────────────── │
│  ┌──────────────┐   │  ┌──────────────┐   │  ┌──────────────┐ │
│  │ Task A       │   │  │ Task D       │   │  │ Task G  ✓    │ │
│  │ [med] 2 🍅   │   │  │ [high] 1/2🍅 │   │  │ 2/2 🍅       │ │
│  └──────────────┘   │  └──────────────┘   │  └──────────────┘ │
│  ┌──────────────┐   │                     │  ┌──────────────┐ │
│  │ Task B       │   │                     │  │ Task H  ✓    │ │
│  │ [low]        │   │                     │  │ 1/1 🍅       │ │
│  └──────────────┘   │                     │  └──────────────┘ │
│  ┌──────────────┐   │                     │                   │
│  │ Task C       │   │                     │                   │
│  │ [urg] 4 🍅   │   │                     │                   │
│  └──────────────┘   │                     │                   │
│                     │                     │                   │
└────────────────────────────────────────────────────────────────┘
```

### 5.4 Task Modal

```
┌────────────────────────────────────────────┐
│ Edit Task                              [X] │
├────────────────────────────────────────────┤
│ [Details] [Timer] [Activity]               │
├────────────────────────────────────────────┤
│                                            │
│ Title                                      │
│ ┌────────────────────────────────────────┐ │
│ │ Refactor authentication module         │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ Description                    [Edit|View] │
│ ┌────────────────────────────────────────┐ │
│ │ Need to split the auth service into:   │ │
│ │ - Token management                     │ │
│ │ - Session handling                     │ │
│ │ - Password validation                  │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ Priority        │ Estimated Pomodoros      │
│ [Urgent    ▾]  │ [4 🍅            ▾]      │
│                                            │
│ Tags                                       │
│ [backend ×] [auth ×] [+ Add tag]          │
│                                            │
│ Progress: 2/4 pomodoros completed          │
│                                            │
│ [Delete Task]                     [Saved ✓]│
└────────────────────────────────────────────┘
```

### 5.5 Timer Tab (in Modal)

```
┌────────────────────────────────────────────┐
│ Edit Task                              [X] │
├────────────────────────────────────────────┤
│ [Details] [Timer] [Activity]               │
├────────────────────────────────────────────┤
│                                            │
│              ┌───────────┐                 │
│              │           │                 │
│              │   14:32   │                 │
│              │           │                 │
│              └───────────┘                 │
│                                            │
│         [⏸ Pause]  [⏹ Stop]               │
│                                            │
│ ─────────────────────────────────────────  │
│                                            │
│ Session History                            │
│ • Today 10:15am - Completed (25:00)        │
│ • Today 9:30am - Completed (25:00)         │
│ • Yesterday - Cancelled (12:34)            │
│                                            │
└────────────────────────────────────────────┘
```

---

## 6. Non-Functional Requirements

### Performance

| Requirement | Target |
|-------------|--------|
| Page load time | < 2 seconds |
| API response time | < 200ms (95th percentile) |
| Timer accuracy | +/- 1 second |
| Real-time sync latency | < 2 seconds |

### Security

| Requirement | Implementation |
|-------------|----------------|
| Encryption in transit | TLS 1.3 |
| Password hashing | bcrypt (cost 12) |
| JWT security | Short expiry (1hr), refresh tokens (7d) |
| Input validation | Server-side validation on all endpoints |
| Rate limiting | 100 req/min per user |

### Accessibility

| Requirement | Standard |
|-------------|----------|
| WCAG compliance | Level AA |
| Keyboard navigation | Full functionality |
| Screen reader support | ARIA labels |
| Color contrast | Minimum 4.5:1 |

---

## 7. MVP Scope

### In Scope (MVP)
- Authentication (email/password only)
- Task inbox with full CRUD
- Kanban board (3 fixed columns)
- Task modal with all fields
- Pomodoro timer (start/pause/stop/complete)
- Activity logging
- Real-time timer sync
- Web application only

### Out of Scope for MVP
- Native clients (macOS, iOS)
- OAuth/social login
- 2FA
- Custom kanban columns
- Analytics dashboard
- Offline support
- Push notifications
- Team/sharing features

---

## 8. Story Prioritization for Build

### Sprint 1: Foundation
1. AUTH-01: Create Account
2. AUTH-02: Log In
3. AUTH-03: Log Out
4. AUTH-05: View Current Session

### Sprint 2: Task Capture
5. INB-01: Quick Add Task
6. INB-02: View Inbox Tasks
7. INB-03: Click Task to Open Modal
8. INB-04: Edit Task Title
9. INB-09: Delete Task

### Sprint 3: Task Details
10. INB-05: Edit Task Description
11. INB-06: Set Task Priority
12. INB-07: Add Tags to Task
13. INB-08: Set Pomodoro Estimate

### Sprint 4: Kanban Board
14. KAN-01: View Kanban Board
15. KAN-02: Drag Task from Inbox
16. KAN-03: Drag Task Between Columns
17. KAN-04: Reorder Tasks Within Column
18. KAN-05: Click Task Card on Board

### Sprint 5: Pomodoro Timer
19. POM-01: Start Pomodoro for Task
20. POM-02: See Active Timer in Header
21. POM-03: Pause Pomodoro
22. POM-04: Stop/Cancel Pomodoro
23. POM-05: Complete Pomodoro

### Sprint 6: Sync & History
24. POM-06: Timer Syncs Across Tabs
25. ACT-01: View Task Activity Log
26. ACT-02: See Pomodoro Count on Task

### Sprint 7: Profile & Polish
27. PRO-01: View Profile
28. PRO-02: Update Display Name
29. AUTH-04: Reset Password
30. INB-10: Filter Inbox by Tag
