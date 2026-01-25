# Sprint 7: Profile & Polish

**Stories:** PRO-01, PRO-02, AUTH-04, INB-10
**Goal:** Users can view/edit profile, reset password, and filter inbox by tag.

---

## 1. Sprint Overview

This sprint completes MVP with profile and polish features. By the end, users can:
- View their profile with stats
- Update their display name
- Reset forgotten password via email
- Filter inbox tasks by tag

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) for full acceptance criteria:
- **PRO-01**: View Profile (Section 4.6)
- **PRO-02**: Update Display Name (Section 4.6)
- **AUTH-04**: Reset Password (Section 4.1)
- **INB-10**: Filter Inbox by Tag (Section 4.2)

---

## 3. API Specifications

### 3.1 GET /api/v1/users/me (Extended)

**Purpose:** Get current user profile with stats

**Headers:** `Authorization: Bearer {accessToken}`

**Response 200:**
```
{
  data: {
    id: uuid
    email: string
    displayName: string | null
    avatarUrl: string | null
    timezone: string
    createdAt: datetime
    stats: {
      totalPomodorosCompleted: number
      totalFocusTimeSeconds: number
      tasksCompleted: number
      memberSince: datetime
    }
  }
}
```

---

### 3.2 PATCH /api/v1/users/me

**Purpose:** Update user profile

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:** (all fields optional)
```
{
  displayName?: string | null (max 100 chars)
  timezone?: string
}
```

**Response 200:**
```
{
  data: {
    id: uuid
    displayName: string | null
    timezone: string
    updatedAt: datetime
  }
}
```

**Response 400:** Validation error

---

### 3.3 POST /api/v1/auth/forgot-password

**Purpose:** Request password reset email

**Request Body:**
```
{
  email: string (required)
}
```

**Response 200:**
```
{
  data: {
    message: "If an account exists, a reset link has been sent"
  }
}
```

**Note:** Always returns success to prevent email enumeration.

---

### 3.4 POST /api/v1/auth/reset-password

**Purpose:** Set new password using reset token

**Request Body:**
```
{
  token: string (required, from email link)
  password: string (required, min 8 chars)
}
```

**Response 200:**
```
{
  data: {
    message: "Password updated successfully"
  }
}
```

**Response 400:** Invalid or expired token
**Response 400:** Password doesn't meet requirements

---

### 3.5 GET /api/v1/tasks (Tag Filter)

**Purpose:** List tasks filtered by tag

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| status | string | Filter by status |
| tagId | uuid | Filter by tag |
| page | number | Page number |
| pageSize | number | Items per page |

**Response 200:** Same as existing tasks list endpoint

---

## 4. Database Requirements

### No New Tables

This sprint uses existing tables:
- `users` (display_name update)
- `tasks` (tag filter)
- `tags` (for filter UI)

### Password Reset

**password_reset_tokens**
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| user_id | uuid | FK → users(id), not null |
| token | text | unique, not null |
| expires_at | timestamptz | not null |
| used_at | timestamptz | nullable |
| created_at | timestamptz | default now() |

Handled by NextAuth.js credentials provider:
- Password reset tokens stored in database
- Email sent via configured email provider (e.g., Resend, SendGrid)

---

## 5. High-Level Task Breakdown

### 5.1 PRO-01: View Profile

| Task | Description |
|------|-------------|
| 5.1.1 | Extend `GET /api/v1/users/me` to include stats |
| 5.1.2 | Implement stats calculation (total pomodoros, focus time, tasks) |
| 5.1.3 | Create `/profile` page component |
| 5.1.4 | Create `ProfileCard` component (user info display) |
| 5.1.5 | Create `ProfileStats` component (stats display) |
| 5.1.6 | Create `useProfile()` query hook |
| 5.1.7 | Add Profile link to header navigation |
| 5.1.8 | Write tests |

### 5.2 PRO-02: Update Display Name

| Task | Description |
|------|-------------|
| 5.2.1 | Create `ProfileUpdateSchema` (Zod) |
| 5.2.2 | Create `PATCH /api/v1/users/me` route |
| 5.2.3 | Implement `UserProfileRepository.update(userId, data)` |
| 5.2.4 | Create `ProfileEditForm` component |
| 5.2.5 | Create `useUpdateProfile()` mutation hook |
| 5.2.6 | Update header to show display name if set |
| 5.2.7 | Write tests |

### 5.3 AUTH-04: Reset Password

| Task | Description |
|------|-------------|
| 5.3.1 | Create `ForgotPasswordSchema` (Zod) |
| 5.3.2 | Create `POST /api/v1/auth/forgot-password` route |
| 5.3.3 | Implement password reset token generation and email sending |
| 5.3.4 | Create `/forgot-password` page component |
| 5.3.5 | Create `ForgotPasswordForm` component |
| 5.3.6 | Create `ResetPasswordSchema` (Zod) |
| 5.3.7 | Create `POST /api/v1/auth/reset-password` route |
| 5.3.8 | Create `/reset-password` page component |
| 5.3.9 | Create `ResetPasswordForm` component |
| 5.3.10 | Add "Forgot password?" link to login page |
| 5.3.11 | Configure email provider and password reset email template |
| 5.3.12 | Write tests |

### 5.4 INB-10: Filter Inbox by Tag

| Task | Description |
|------|-------------|
| 5.4.1 | Update `GET /api/v1/tasks` to support tagId filter |
| 5.4.2 | Update `TaskRepository.findByUser()` to filter by tag |
| 5.4.3 | Create `TaskFilters` component |
| 5.4.4 | Create `TagFilterDropdown` component |
| 5.4.5 | Update URL with filter: `/inbox?tag={tagId}` |
| 5.4.6 | Show "Filtered by: {tag}" indicator |
| 5.4.7 | Add "Clear filter" option |
| 5.4.8 | Update `useTasks()` hook to accept tagId |
| 5.4.9 | Write tests |

### 5.5 Polish Tasks

| Task | Description |
|------|-------------|
| 5.5.1 | Review and fix any accessibility issues |
| 5.5.2 | Add loading states to all async operations |
| 5.5.3 | Add error boundaries for graceful error handling |
| 5.5.4 | Review mobile responsiveness |
| 5.5.5 | Add favicon and meta tags |
| 5.5.6 | Performance audit (Lighthouse) |

---

## 6. Test Requirements

### 6.1 PRO-01 Tests

**API Tests:**
- `get profile returns user info and stats`
- `stats calculation is accurate`

**UI Tests:**
- `profile page displays user info`
- `shows total pomodoros completed`
- `shows member since date`

### 6.2 PRO-02 Tests

**API Tests:**
- `update display name → 200`
- `update with name > 100 chars → 400`
- `update with null clears display name`

**UI Tests:**
- `can edit display name`
- `header updates after save`

### 6.3 AUTH-04 Tests

**API Tests:**
- `forgot password always returns success`
- `reset with valid token → 200`
- `reset with invalid token → 400`
- `reset with expired token → 400`
- `reset with weak password → 400`

**UI Tests:**
- `can request password reset`
- `shows success message after request`
- `can set new password from email link`
- `redirects to login after reset`

### 6.4 INB-10 Tests

**API Tests:**
- `list tasks with tagId filter returns filtered results`
- `filter only returns tasks with that tag`

**UI Tests:**
- `can select tag to filter`
- `shows filtered indicator`
- `URL updates with tag filter`
- `clear filter removes filter`

---

## 7. Stats Calculation

**Total Pomodoros Completed:**
```sql
SELECT COUNT(*) FROM pomodoros
WHERE user_id = :userId AND status = 'completed'
```

**Total Focus Time:**
```sql
SELECT COALESCE(SUM(duration_seconds - total_paused_seconds), 0)
FROM pomodoros
WHERE user_id = :userId AND status = 'completed'
```

**Tasks Completed:**
```sql
SELECT COUNT(*) FROM tasks
WHERE user_id = :userId AND status = 'completed' AND is_deleted = false
```

---

## 8. Email Templates

**Password Reset Email:**
```
Subject: Reset your Getting Pomodoros Done password

Hi,

You requested to reset your password for Getting Pomodoros Done.

Click this link to reset your password:
{resetUrl}

This link will expire in 1 hour.

If you didn't request this, you can safely ignore this email.

Best,
Getting Pomodoros Done
```

**Implementation Note:**
Use an email service like Resend, SendGrid, or Nodemailer to send emails. Configure the email provider in environment variables.

---

## 9. Definition of Done

- [ ] Profile page shows user info and stats
- [ ] Can update display name
- [ ] Forgot password sends email
- [ ] Reset password works from email link
- [ ] Inbox can be filtered by tag
- [ ] All API endpoints working
- [ ] All tests passing
- [ ] Mobile responsive
- [ ] Accessibility audit passed
- [ ] Lighthouse performance > 90

---

## 10. MVP Complete Checklist

After this sprint, verify all MVP requirements:

**Authentication:**
- [ ] Register with email/password
- [ ] Login with credentials
- [ ] Logout
- [ ] Password reset

**Task Management:**
- [ ] Quick add tasks to inbox
- [ ] Edit task details (title, description, priority, tags, estimate)
- [ ] Delete tasks
- [ ] Filter inbox by tag

**Kanban Board:**
- [ ] View tasks in columns
- [ ] Drag between columns
- [ ] Reorder within columns

**Pomodoro Timer:**
- [ ] Start pomodoro for task
- [ ] Timer visible in header
- [ ] Pause/resume
- [ ] Stop/cancel
- [ ] Completion notification

**Sync & History:**
- [ ] Timer syncs across tabs
- [ ] Activity history for tasks
- [ ] Pomodoro count on tasks

**Profile:**
- [ ] View profile with stats
- [ ] Update display name
