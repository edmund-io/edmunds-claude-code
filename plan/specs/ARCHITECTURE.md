# Getting Pomodoros Done - System Architecture

## Overview

A monorepo-based productivity application with Next.js backend serving web frontend and API, with native clients consuming the API via generated typed clients.

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                           Clients                                │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │   Web    │  │  macOS   │  │   iOS    │  │ Windows  │        │
│  │ (Next.js)│  │(SwiftUI) │  │(SwiftUI) │  │  (TBD)   │        │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │
│       │             │             │             │                │
│       └─────────────┴──────┬──────┴─────────────┘                │
│                            │                                      │
│                            ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                   Next.js API Routes                      │    │
│  │                   (/api/v1/*)                            │    │
│  └────────────────────────────┬─────────────────────────────┘    │
│                               │                                   │
│       ┌───────────────────────┼───────────────────────┐          │
│       │                       │                       │          │
│       ▼                       ▼                       ▼          │
│  ┌──────────┐          ┌──────────┐          ┌──────────┐       │
│  │ Supabase │          │ Supabase │          │ Supabase │       │
│  │   Auth   │          │    DB    │          │ Realtime │       │
│  └──────────┘          └──────────┘          └──────────┘       │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Monorepo** | Turborepo + pnpm | Fast builds, remote caching |
| **Web/API** | Next.js 14+ (App Router) | Full-stack React, great DX |
| **Database** | Supabase (PostgreSQL) | RLS, Realtime, Auth integration |
| **Auth** | Supabase Auth | JWT tokens, OAuth, native SDKs |
| **Validation** | Zod | Runtime + TypeScript inference |
| **State** | Zustand + React Query | Lightweight, server state caching |
| **UI** | shadcn/ui + Tailwind | Accessible, customizable |
| **Testing** | Vitest + Playwright | Fast units, reliable E2E |
| **Native** | Swift + SwiftUI | Shared code between macOS/iOS |

---

## 3. Database Architecture

### Core Tables

```
users (auth.users)     → user_profiles
        │
        ├── boards ──────→ lanes
        │
        ├── tasks ───────→ task_tags ←── tags
        │       │
        │       └── pomodoros
        │
        └── activity_log
```

### SCD Type 2 Implementation

History tables (`task_history`, `pomodoro_history`) store complete snapshots with:
- `version` - Incrementing version number
- `valid_from` / `valid_to` - Temporal validity
- `is_current` - Quick access to current state
- `change_type` - What kind of change occurred
- `changed_by` - Who made the change

Database triggers automatically:
1. Close previous history record (`valid_to = NOW()`)
2. Create new history record with snapshot
3. Increment entity version

---

## 4. API Design

### Versioning
URL-based: `/api/v1/...`

### Response Format

```typescript
// Success
{
  "data": T,
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalPages": 5,
      "totalCount": 100
    }
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": { ... },
    "requestId": "uuid"
  }
}
```

### Endpoints

| Resource | Endpoints |
|----------|-----------|
| Auth | register, login, logout, refresh, me |
| Tasks | list, create, get, update, delete, move, activities |
| Tags | list, create, update, delete |
| Pomodoros | list, create, active, update |
| Analytics | summary, activities |

---

## 5. Real-time Architecture

### Supabase Realtime Channels

1. **Pomodoro Sync** (`pomodoro:{userId}`)
   - Broadcast timer state across devices
   - Presence tracking for connected devices

2. **Task Changes** (`tasks:{userId}`)
   - Postgres changes subscription
   - Invalidate React Query cache on changes

### Conflict Resolution
- Last-Write-Wins with version vectors
- `version` column on entities for optimistic locking
- Server state is authoritative for timers

---

## 6. Security Layers

```
Layer 1: Transport Security
├── TLS 1.3 everywhere
├── HSTS headers
└── Certificate pinning (native apps)

Layer 2: Authentication
├── JWT with 1-hour expiry
├── Refresh tokens (7 days)
└── Secure token storage (Keychain)

Layer 3: Authorization
├── Row Level Security (database)
├── API middleware validation
└── Resource ownership checks

Layer 4: Input Validation
├── Zod schema validation
├── Parameterized queries
└── XSS prevention (React)

Layer 5: Rate Limiting
├── Per-IP limits
├── Per-user limits
└── Exponential backoff
```

---

## 7. Client Architecture

### Native Clients (Swift)

```
Presentation Layer
├── Views (SwiftUI)
├── ViewModels (Observable)
└── State Machines

Domain Layer
├── Use Cases (Interactors)
├── Entities (Models)
└── Repositories (Protocols)

Data Layer
├── API Client (Generated)
├── Local Storage (SwiftData)
└── Sync Engine (Combine)
```

### Offline Support
1. Local persistence with SwiftData
2. Optimistic updates
3. Sync queue for pending changes
4. Conflict resolution on reconnection

---

## 8. OpenAPI Workflow

```
Zod Schemas → zod-to-openapi → spec.yaml → openapi-generator
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
                Swift Client   TypeScript    Kotlin Client
                (macOS/iOS)     Client        (Android)
```

CI/CD automatically regenerates clients when API routes change.

---

## 9. Deployment

| Component | Platform |
|-----------|----------|
| Web/API | Vercel (Edge + Serverless) |
| Database | Supabase (managed PostgreSQL) |
| Realtime | Supabase Realtime |
| Auth | Supabase Auth |
| macOS | Mac App Store + Direct (DMG) |
| iOS | App Store + TestFlight |

---

## 10. Monitoring

- **Error Tracking**: Sentry
- **Uptime**: Vercel Analytics + custom health endpoint
- **Database**: Supabase dashboard
- **Logs**: Vercel logs + structured logging
