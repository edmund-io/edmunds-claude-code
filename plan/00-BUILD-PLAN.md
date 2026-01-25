# Getting Pomodoros Done - Comprehensive Build Plan

## Overview

A GTD + Pomodoro productivity app with Next.js backend and native clients (macOS, iOS, Windows, Android). This plan covers the complete build process from specifications to deployment.

---

## Technology Stack (Finalized)

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Package Manager** | pnpm | Fast, disk-efficient, great monorepo support |
| **Monorepo** | Turborepo | Incremental builds, remote caching |
| **Web/API** | Next.js 15+ (App Router) | Full-stack React, great DX |
| **Database** | PostgreSQL + Drizzle ORM | Type-safe queries, easy migrations |
| **Auth** | NextAuth.js v5 | Battle-tested, credentials + OAuth ready |
| **Realtime** | Socket.io | Timer sync across devices |
| **Validation** | Zod | Runtime validation, TypeScript inference |
| **State (Client)** | Zustand + React Query | Lightweight, server state caching |
| **UI Components** | shadcn/ui + Tailwind | Accessible, customizable |
| **Drag & Drop** | @dnd-kit | Accessible, performant |
| **Testing** | Vitest + Playwright | Fast unit tests, reliable E2E |
| **macOS/iOS** | Swift + SwiftUI | Native performance (post-MVP) |

---

## Build Phases

### Infrastructure (Phases 0-3)

| Phase | Description | Output |
|-------|-------------|--------|
| **0** | [Foundation & Standards](./01-PHASE-0-FOUNDATION.md) | Coding standards, ADRs |
| **1** | [Monorepo Setup](./02-PHASE-1-MONOREPO.md) | pnpm + Turborepo configured |
| **2** | [Database Infrastructure](./03-PHASE-2-DATABASE.md) | Drizzle ORM + migrations |
| **3** | [Next.js Setup](./04-PHASE-3-NEXTJS.md) | App shell, auth middleware |

### Feature Sprints (MVP)

Each sprint delivers complete user stories with API + Frontend + Tests.

| Sprint | Stories | Goal |
|--------|---------|------|
| **1** | [Foundation](./sprints/SPRINT-1-FOUNDATION.md) | AUTH-01, AUTH-02, AUTH-03, AUTH-05 |
| **2** | [Task Capture](./sprints/SPRINT-2-TASK-CAPTURE.md) | INB-01, INB-02, INB-03, INB-04, INB-09 |
| **3** | [Task Details](./sprints/SPRINT-3-TASK-DETAILS.md) | INB-05, INB-06, INB-07, INB-08 |
| **4** | [Kanban Board](./sprints/SPRINT-4-KANBAN-BOARD.md) | KAN-01 through KAN-05 |
| **5** | [Pomodoro Timer](./sprints/SPRINT-5-POMODORO-TIMER.md) | POM-01 through POM-05 |
| **6** | [Sync & History](./sprints/SPRINT-6-SYNC-HISTORY.md) | POM-06, ACT-01, ACT-02 |
| **7** | [Profile & Polish](./sprints/SPRINT-7-PROFILE-POLISH.md) | PRO-01, PRO-02, AUTH-04, INB-10 |

### Post-MVP Phases

| Phase | Description |
|-------|-------------|
| **8** | [Testing & QA](./09-PHASE-8-TESTING.md) | Full test coverage, E2E |
| **9** | [Analytics](./10-PHASE-9-ANALYTICS.md) | Productivity dashboard |
| **10** | [CI/CD](./11-PHASE-10-CICD.md) | Automated deployment |
| **11** | [Native Clients](./12-PHASE-11-NATIVE.md) | macOS, iOS apps |

---

## Supporting Documents

- [Product Requirements Document](./specs/PRD.md) - User stories, wireframes, acceptance criteria
- [System Architecture](./specs/ARCHITECTURE.md) - Technical architecture decisions

---

## File Structure (Final)

```
getting-pomodoros-done/
├── apps/
│   └── web/                    # Next.js application
│       ├── app/
│       │   ├── (auth)/         # Auth pages (login, register)
│       │   ├── (dashboard)/    # Protected pages (inbox, board, profile)
│       │   └── api/v1/         # API routes
│       ├── components/         # React components
│       ├── hooks/              # Custom hooks
│       ├── lib/                # Utilities
│       ├── stores/             # Zustand stores
│       └── src/
│           └── db/             # Drizzle ORM
│               ├── schema/     # Database schema
│               ├── migrations/ # SQL migrations
│               └── seeds/      # Seed data
├── clients/
│   ├── macos/                  # macOS SwiftUI app (post-MVP)
│   └── ios/                    # iOS SwiftUI app (post-MVP)
├── packages/
│   ├── shared/                 # Shared types/validation (Zod schemas)
│   └── eslint-config/          # Shared ESLint config
├── docs/
│   ├── specifications/         # PRD, API spec
│   ├── architecture/           # ADRs
│   └── standards/              # Coding standards
└── plan/
    ├── specs/                  # PRD, Architecture
    └── sprints/                # Sprint documents
```

---

## Sprint Workflow

For each sprint:

1. **Read the sprint document** - Understand stories, API specs, task breakdown
2. **Implement API endpoints** - Following specs exactly
3. **Implement frontend components** - Connecting to API
4. **Write tests** - As specified in the sprint document
5. **Verify acceptance criteria** - Check all boxes in the story
6. **Mark sprint complete** - All tests passing

---

## Success Criteria (MVP)

After Sprint 7, verify:

- [ ] User can register and login
- [ ] User can create/edit/delete tasks
- [ ] User can drag tasks between kanban columns
- [ ] User can start/stop pomodoro timer
- [ ] Timer syncs across browser tabs
- [ ] Activity history is recorded
- [ ] App is responsive on mobile
- [ ] All tests passing
