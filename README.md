# Getting Pomodoro Done

A productivity app combining **Getting Things Done (GTD)** methodology with the **Pomodoro Technique**. Built as a monorepo with a Next.js backend and planned native clients for macOS, iOS, Windows, and potentially Android.

## Intent

This is my "hello world" project for learning multi-platform development. I want to build something I'm actually proud of while exploring native development across platforms. I'll be using AI agents to plan features, architect systems, and assist with implementation throughout this project.

## Overview

Capture tasks into an inbox, organize them on a kanban board, and execute focused work sessions using pomodoro timers—all while maintaining a complete audit trail of your productivity.

## Features

### Authentication
- User login and account management

### Task Inbox
- Create tasks with title and markdown description (toggle between edit/render modes)
- Set priority flags
- Add custom tags
- Estimate pomodoro count for each task

### Kanban Board
- Drag tasks from inbox to the board
- Move tasks across swimlanes via drag-and-drop
- Click task to open detail modal

### Task Modal
- Edit task details (title, description, priority, tags, estimates)
- Start/stop pomodoro timer
- View task activity log

### Activity Tracking (SCD Type 2)
- All events captured with full history:
  - Pomodoro timer starts/stops
  - Swimlane transitions
  - Task edits
  - Status changes

### Profile & Analytics
- Summary statistics
- Activity log across all tasks
- Total time spent working

## Architecture

Single Next.js application serving both the web frontend and API. OpenAPI spec generated from API routes enables typed client generation for native platforms.

```
/
├── apps/
│   └── web/                  # Next.js app
│       ├── app/              # Frontend pages
│       └── app/api/          # API routes (backend)
├── clients/
│   ├── macos/                # macOS app (SwiftUI) - priority
│   ├── ios/                  # iOS app (SwiftUI)
│   ├── windows/              # Windows app (TBD)
│   └── android/              # Android app (maybe)
├── packages/
│   └── shared/               # Shared types/utilities
├── openapi/
│   └── spec.yaml             # OpenAPI specification (generated)
└── docs/                     # Documentation
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Web/API | Next.js, TypeScript, React |
| macOS/iOS | Swift, SwiftUI |
| Windows | TBD |
| Database | TBD |
| Auth | TBD |

## OpenAPI Workflow

1. Build API routes in Next.js with validation (e.g., Zod)
2. Generate OpenAPI spec from routes
3. Generate typed clients for native platforms:
   - Swift client for macOS/iOS
   - Platform-appropriate client for Windows/Android

## Development

This repo includes Claude Code configuration with specialized agents for planning, architecture, and development. See `docs/ORIGINAL_README.md` for available commands and agents.

**Next steps will be planned using AI agents.**

## License

MIT
