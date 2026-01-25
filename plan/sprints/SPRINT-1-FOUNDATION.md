# Sprint 1: Foundation (Authentication)

**Stories:** AUTH-01, AUTH-02, AUTH-03, AUTH-05
**Goal:** Users can create accounts, log in, log out, and view their session.

---

## 1. Sprint Overview

This sprint establishes the authentication foundation. By the end, users can:
- Register with email/password
- Log in and receive a session
- Log out
- See their account info in the header

---

## 2. User Stories (Reference)

See [PRD.md](../specs/PRD.md) Section 4.1 for full acceptance criteria:
- **AUTH-01**: Create Account
- **AUTH-02**: Log In
- **AUTH-03**: Log Out
- **AUTH-05**: View Current Session

---

## 3. API Specifications

### 3.1 POST /api/v1/auth/register

**Purpose:** Create a new user account

**Request Body:**
```
{
  email: string (required, valid email format)
  password: string (required, min 8 characters)
}
```

**Response 201:**
```
{
  data: {
    user: {
      id: uuid
      email: string
      createdAt: datetime
    }
    session: {
      accessToken: string
      refreshToken: string
      expiresAt: datetime
    }
  }
}
```

**Response 400 (Validation):**
```
{
  error: {
    code: "VALIDATION_ERROR"
    message: "Invalid request"
    details: { field: string, message: string }[]
  }
}
```

**Response 409 (Duplicate):**
```
{
  error: {
    code: "CONFLICT"
    message: "An account with this email already exists"
  }
}
```

---

### 3.2 POST /api/v1/auth/login

**Purpose:** Authenticate and receive session tokens

**Request Body:**
```
{
  email: string (required)
  password: string (required)
}
```

**Response 200:**
```
{
  data: {
    user: {
      id: uuid
      email: string
      displayName: string | null
      avatarUrl: string | null
    }
    session: {
      accessToken: string
      refreshToken: string
      expiresAt: datetime
    }
  }
}
```

**Response 401:**
```
{
  error: {
    code: "UNAUTHORIZED"
    message: "Invalid email or password"
  }
}
```

**Response 429 (Rate Limited):**
```
{
  error: {
    code: "RATE_LIMITED"
    message: "Too many attempts, try again in X minutes"
    details: { retryAfter: number (seconds) }
  }
}
```

---

### 3.3 POST /api/v1/auth/logout

**Purpose:** End the current session

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:** None

**Response 204:** No content

**Response 401:** Unauthorized (invalid/expired token)

---

### 3.4 GET /api/v1/auth/me

**Purpose:** Get current user information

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
  }
}
```

**Response 401:** Unauthorized

---

### 3.5 POST /api/v1/auth/refresh

**Purpose:** Exchange refresh token for new access token

**Request Body:**
```
{
  refreshToken: string (required)
}
```

**Response 200:**
```
{
  data: {
    accessToken: string
    refreshToken: string
    expiresAt: datetime
  }
}
```

**Response 401:** Invalid/expired refresh token

---

## 4. Database Requirements

### Tables Required

**users** (managed by NextAuth.js)
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK, default uuid_generate_v4() |
| email | varchar(255) | unique, not null |
| email_verified | timestamptz | nullable |
| password_hash | text | not null |
| display_name | varchar(100) | nullable |
| avatar_url | text | nullable |
| timezone | varchar(50) | default 'UTC' |
| created_at | timestamptz | default now() |
| updated_at | timestamptz | default now() |

**sessions** (managed by NextAuth.js)
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PK |
| session_token | text | unique, not null |
| user_id | uuid | FK → users(id), not null |
| expires | timestamptz | not null |

### Drizzle Schema

```typescript
// Signature only - implementation in sprint
import { pgTable, uuid, varchar, text, timestamp } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).unique().notNull(),
  emailVerified: timestamp('email_verified', { withTimezone: true }),
  passwordHash: text('password_hash').notNull(),
  displayName: varchar('display_name', { length: 100 }),
  avatarUrl: text('avatar_url'),
  timezone: varchar('timezone', { length: 50 }).default('UTC'),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow(),
});

export const sessions = pgTable('sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  sessionToken: text('session_token').unique().notNull(),
  userId: uuid('user_id').references(() => users.id).notNull(),
  expires: timestamp('expires', { withTimezone: true }).notNull(),
});
```

---

## 5. High-Level Task Breakdown

### 5.1 AUTH-01: Create Account

| Task | Description |
|------|-------------|
| 5.1.1 | Create `RegisterSchema` (Zod) for request validation |
| 5.1.2 | Create `POST /api/v1/auth/register` route handler |
| 5.1.3 | Implement `AuthService.register(email, password): Promise<AuthResult>` |
| 5.1.4 | Create `UserProfileRepository.createForUser(userId): Promise<UserProfile>` |
| 5.1.5 | Create `/register` page component |
| 5.1.6 | Create `RegisterForm` component with validation |
| 5.1.7 | Write tests (see section 6) |

### 5.2 AUTH-02: Log In

| Task | Description |
|------|-------------|
| 5.2.1 | Create `LoginSchema` (Zod) for request validation |
| 5.2.2 | Create `POST /api/v1/auth/login` route handler |
| 5.2.3 | Implement `AuthService.login(email, password): Promise<AuthResult>` |
| 5.2.4 | Implement rate limiting middleware (5 attempts/15 min) |
| 5.2.5 | Create `/login` page component |
| 5.2.6 | Create `LoginForm` component with validation |
| 5.2.7 | Write tests |

### 5.3 AUTH-03: Log Out

| Task | Description |
|------|-------------|
| 5.3.1 | Create `POST /api/v1/auth/logout` route handler |
| 5.3.2 | Implement `AuthService.logout(sessionId): Promise<void>` |
| 5.3.3 | Add logout to `UserDropdown` component |
| 5.3.4 | Clear client-side session state on logout |
| 5.3.5 | Write tests |

### 5.4 AUTH-05: View Current Session

| Task | Description |
|------|-------------|
| 5.4.1 | Create `GET /api/v1/auth/me` route handler |
| 5.4.2 | Implement `UserProfileRepository.findById(userId): Promise<UserProfile>` |
| 5.4.3 | Create `useSession()` hook for client |
| 5.4.4 | Create `Header` component with user dropdown |
| 5.4.5 | Create `UserDropdown` component showing email/avatar |
| 5.4.6 | Write tests |

### 5.5 Shared Infrastructure

| Task | Description |
|------|-------------|
| 5.5.1 | Create `createRouteHandler()` middleware wrapper |
| 5.5.2 | Create `ApiError` class and error response helpers |
| 5.5.3 | Create auth middleware for protected routes |
| 5.5.4 | Set up Drizzle ORM connection and migrations |
| 5.5.5 | Create base layout with Header for authenticated pages |

---

## 6. Test Requirements

### 6.1 AUTH-01 Tests

**API Tests (Integration):**
- `register with valid email/password → 201 + user + session`
- `register with invalid email format → 400 validation error`
- `register with short password → 400 validation error`
- `register with existing email → 409 conflict`

**UI Tests (E2E):**
- `can navigate to register page`
- `shows validation errors for invalid input`
- `successful register redirects to /inbox`

### 6.2 AUTH-02 Tests

**API Tests:**
- `login with valid credentials → 200 + session`
- `login with wrong password → 401`
- `login with non-existent email → 401`
- `login rate limited after 5 failures → 429`

**UI Tests:**
- `can navigate to login page`
- `shows error for invalid credentials`
- `successful login redirects to /inbox`

### 6.3 AUTH-03 Tests

**API Tests:**
- `logout with valid token → 204`
- `logout with invalid token → 401`

**UI Tests:**
- `clicking logout clears session and redirects to /login`

### 6.4 AUTH-05 Tests

**API Tests:**
- `get me with valid token → 200 + user data`
- `get me with invalid token → 401`

**UI Tests:**
- `header shows user email when logged in`
- `header shows avatar/initial when logged in`

---

## 7. Definition of Done

- [ ] All API endpoints implemented and return correct responses
- [ ] All tests passing (API + E2E)
- [ ] Register page functional with validation
- [ ] Login page functional with error handling
- [ ] Logout clears session and redirects
- [ ] Header shows logged-in user info
- [ ] Rate limiting active on login
- [ ] Drizzle migration runs cleanly
