# Phase 2: Database & Backend Infrastructure

**Dependencies:** Phase 1
**Goal:** Set up PostgreSQL with Drizzle ORM for migrations, schema, and type-safe queries.

---

## 2.1 Database Choice

**Primary:** PostgreSQL (local dev via Docker, any managed provider for production)

**Why Drizzle ORM:**
- Type-safe queries with TypeScript inference
- SQL-like syntax (easy to read and debug)
- Lightweight with minimal runtime overhead
- Built-in migration system with `drizzle-kit`
- Works great with Next.js and serverless

**Local Development:**
- PostgreSQL 16 via Docker (see Phase 0 docker-compose.yml)
- Connection string swappable for production (Neon, Railway, AWS RDS, etc.)

---

## 2.2 Project Setup

| Task | File | Description |
|------|------|-------------|
| [ ] **2.2.1** | `pnpm add drizzle-orm postgres` | Install Drizzle + pg driver |
| [ ] **2.2.2** | `pnpm add -D drizzle-kit` | Install Drizzle Kit for migrations |
| [ ] **2.2.3** | `apps/web/drizzle.config.ts` | Drizzle Kit configuration |
| [ ] **2.2.4** | `apps/web/src/db/index.ts` | Database client initialization |
| [ ] **2.2.5** | `apps/web/src/db/schema/index.ts` | Schema barrel export |

### Drizzle Configuration

**apps/web/drizzle.config.ts**
```typescript
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  schema: './src/db/schema',
  out: './src/db/migrations',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
  verbose: true,
  strict: true,
});
```

### Database Client

**apps/web/src/db/index.ts**
```typescript
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from './schema';

const connectionString = process.env.DATABASE_URL!;

// For query purposes
const queryClient = postgres(connectionString);
export const db = drizzle(queryClient, { schema });

// Export schema for use in queries
export { schema };
```

### Environment Variables

**.env.local**
```bash
# Database (local Docker)
DATABASE_URL=postgres://gpd:gpd_dev_password@localhost:5432/gpd_dev

# NextAuth.js
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=generate-with-openssl-rand-base64-32

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## 2.3 Schema Definitions

| Task | File | Description |
|------|------|-------------|
| [ ] **2.3.1** | `apps/web/src/db/schema/users.ts` | Users and profiles |
| [ ] **2.3.2** | `apps/web/src/db/schema/tasks.ts` | Tasks schema |
| [ ] **2.3.3** | `apps/web/src/db/schema/tags.ts` | Tags and task_tags |
| [ ] **2.3.4** | `apps/web/src/db/schema/pomodoros.ts` | Pomodoros schema |
| [ ] **2.3.5** | `apps/web/src/db/schema/boards.ts` | Boards and lanes |
| [ ] **2.3.6** | `apps/web/src/db/schema/activity.ts` | Activity log |
| [ ] **2.3.7** | `apps/web/src/db/schema/history.ts` | SCD Type 2 history tables |

### Schema Definitions

**apps/web/src/db/schema/users.ts**
```typescript
import { pgTable, uuid, varchar, timestamp, text } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  passwordHash: text('password_hash').notNull(),
  displayName: varchar('display_name', { length: 100 }),
  avatarUrl: text('avatar_url'),
  timezone: varchar('timezone', { length: 50 }).default('UTC').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});

// NextAuth.js sessions (if using database sessions)
export const sessions = pgTable('sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  sessionToken: text('session_token').notNull().unique(),
  expiresAt: timestamp('expires_at').notNull(),
});
```

**apps/web/src/db/schema/tasks.ts**
```typescript
import { pgTable, uuid, varchar, text, integer, boolean, timestamp, pgEnum } from 'drizzle-orm/pg-core';
import { users } from './users';
import { lanes } from './boards';

export const priorityEnum = pgEnum('priority', ['low', 'medium', 'high', 'urgent']);
export const taskStatusEnum = pgEnum('task_status', ['inbox', 'active', 'completed']);

export const tasks = pgTable('tasks', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  title: varchar('title', { length: 200 }).notNull(),
  description: text('description'),
  priority: priorityEnum('priority').default('medium').notNull(),
  status: taskStatusEnum('status').default('inbox').notNull(),
  estimatedPomodoros: integer('estimated_pomodoros'),
  completedPomodoros: integer('completed_pomodoros').default(0).notNull(),
  position: integer('position').default(0).notNull(),
  laneId: uuid('lane_id').references(() => lanes.id, { onDelete: 'set null' }),
  isDeleted: boolean('is_deleted').default(false).notNull(),
  version: integer('version').default(1).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
  completedAt: timestamp('completed_at'),
});
```

**apps/web/src/db/schema/tags.ts**
```typescript
import { pgTable, uuid, varchar, timestamp, primaryKey } from 'drizzle-orm/pg-core';
import { users } from './users';
import { tasks } from './tasks';

export const tags = pgTable('tags', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 50 }).notNull(),
  color: varchar('color', { length: 7 }).default('#808080').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

export const taskTags = pgTable('task_tags', {
  taskId: uuid('task_id').notNull().references(() => tasks.id, { onDelete: 'cascade' }),
  tagId: uuid('tag_id').notNull().references(() => tags.id, { onDelete: 'cascade' }),
}, (t) => ({
  pk: primaryKey({ columns: [t.taskId, t.tagId] }),
}));
```

**apps/web/src/db/schema/pomodoros.ts**
```typescript
import { pgTable, uuid, integer, timestamp, pgEnum } from 'drizzle-orm/pg-core';
import { users } from './users';
import { tasks } from './tasks';

export const pomodoroStatusEnum = pgEnum('pomodoro_status', ['running', 'paused', 'completed', 'cancelled']);

export const pomodoros = pgTable('pomodoros', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  taskId: uuid('task_id').references(() => tasks.id, { onDelete: 'set null' }),
  status: pomodoroStatusEnum('status').default('running').notNull(),
  durationSeconds: integer('duration_seconds').default(1500).notNull(), // 25 min
  startedAt: timestamp('started_at').defaultNow().notNull(),
  pausedAt: timestamp('paused_at'),
  completedAt: timestamp('completed_at'),
  totalPausedSeconds: integer('total_paused_seconds').default(0).notNull(),
});
```

**apps/web/src/db/schema/boards.ts**
```typescript
import { pgTable, uuid, varchar, integer, boolean, timestamp } from 'drizzle-orm/pg-core';
import { users } from './users';

export const boards = pgTable('boards', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 100 }).notNull(),
  isDefault: boolean('is_default').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

export const lanes = pgTable('lanes', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 100 }).notNull(),
  position: integer('position').default(0).notNull(),
  isDoneLane: boolean('is_done_lane').default(false).notNull(),
});
```

**apps/web/src/db/schema/activity.ts**
```typescript
import { pgTable, uuid, varchar, timestamp, jsonb } from 'drizzle-orm/pg-core';
import { users } from './users';

export const activityLog = pgTable('activity_log', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  entityType: varchar('entity_type', { length: 50 }).notNull(), // 'task', 'pomodoro', etc.
  entityId: uuid('entity_id').notNull(),
  action: varchar('action', { length: 50 }).notNull(), // 'created', 'updated', 'deleted', etc.
  changes: jsonb('changes'), // { field: { from: x, to: y } }
  createdAt: timestamp('created_at').defaultNow().notNull(),
});
```

**apps/web/src/db/schema/index.ts**
```typescript
// Barrel export all schema
export * from './users';
export * from './tasks';
export * from './tags';
export * from './pomodoros';
export * from './boards';
export * from './activity';
```

---

## 2.4 Migrations

| Task | File | Description |
|------|------|-------------|
| [ ] **2.4.1** | Generate initial migration | `pnpm drizzle-kit generate` |
| [ ] **2.4.2** | Run migrations | `pnpm drizzle-kit migrate` |
| [ ] **2.4.3** | Create indexes migration | Performance indexes |
| [ ] **2.4.4** | Create history triggers | SCD Type 2 auto-tracking |

### Migration Commands

```bash
# Generate migration from schema changes
pnpm drizzle-kit generate

# Apply migrations to database
pnpm drizzle-kit migrate

# Open Drizzle Studio (visual DB browser)
pnpm drizzle-kit studio

# Push schema directly (dev only, no migration files)
pnpm drizzle-kit push
```

### Package.json Scripts

```json
{
  "scripts": {
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:push": "drizzle-kit push",
    "db:studio": "drizzle-kit studio",
    "db:seed": "tsx src/db/seeds/run.ts"
  }
}
```

---

## 2.5 Query Examples

Drizzle provides type-safe queries with SQL-like syntax:

```typescript
import { db, schema } from '@/db';
import { eq, and, desc } from 'drizzle-orm';

// Find tasks for a user
const userTasks = await db
  .select()
  .from(schema.tasks)
  .where(and(
    eq(schema.tasks.userId, userId),
    eq(schema.tasks.isDeleted, false)
  ))
  .orderBy(desc(schema.tasks.createdAt));

// Create a task
const [newTask] = await db
  .insert(schema.tasks)
  .values({
    userId,
    title: 'My task',
    priority: 'high',
  })
  .returning();

// Update a task
await db
  .update(schema.tasks)
  .set({ status: 'completed', completedAt: new Date() })
  .where(eq(schema.tasks.id, taskId));

// Join tasks with tags
const tasksWithTags = await db
  .select()
  .from(schema.tasks)
  .leftJoin(schema.taskTags, eq(schema.tasks.id, schema.taskTags.taskId))
  .leftJoin(schema.tags, eq(schema.taskTags.tagId, schema.tags.id))
  .where(eq(schema.tasks.userId, userId));
```

---

## 2.6 SCD Type 2 History

For complete audit trail, task changes are recorded via PostgreSQL triggers:

**Custom migration for triggers:**
```sql
-- Track task history automatically
CREATE OR REPLACE FUNCTION track_task_history()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO task_history (
    task_id, title, description, priority, status,
    version, valid_from, is_current, change_type
  ) VALUES (
    NEW.id, NEW.title, NEW.description, NEW.priority, NEW.status,
    NEW.version, NOW(), TRUE,
    CASE WHEN TG_OP = 'INSERT' THEN 'created' ELSE 'updated' END
  );

  -- Close previous record
  UPDATE task_history
  SET valid_to = NOW(), is_current = FALSE
  WHERE task_id = NEW.id
    AND is_current = TRUE
    AND id != currval('task_history_id_seq');

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER task_history_trigger
AFTER INSERT OR UPDATE ON tasks
FOR EACH ROW EXECUTE FUNCTION track_task_history();
```

---

## 2.7 Seed Data

| Task | File | Description |
|------|------|-------------|
| [ ] **2.7.1** | `apps/web/src/db/seeds/run.ts` | Seed runner |
| [ ] **2.7.2** | `apps/web/src/db/seeds/development.ts` | Dev seed data |

**Development Seed:**
```typescript
// apps/web/src/db/seeds/development.ts
import { db, schema } from '../index';
import { hash } from 'bcrypt';

export async function seedDevelopment() {
  // Create test user
  const passwordHash = await hash('password123', 12);
  const [user] = await db.insert(schema.users).values({
    email: 'test@example.com',
    passwordHash,
    displayName: 'Test User',
  }).returning();

  // Create default board with lanes
  const [board] = await db.insert(schema.boards).values({
    userId: user.id,
    name: 'My Board',
    isDefault: true,
  }).returning();

  const lanes = await db.insert(schema.lanes).values([
    { boardId: board.id, name: 'To Do', position: 0 },
    { boardId: board.id, name: 'In Progress', position: 1 },
    { boardId: board.id, name: 'Done', position: 2, isDoneLane: true },
  ]).returning();

  // Create sample tags
  const tags = await db.insert(schema.tags).values([
    { userId: user.id, name: 'work', color: '#3B82F6' },
    { userId: user.id, name: 'personal', color: '#10B981' },
    { userId: user.id, name: 'urgent', color: '#EF4444' },
  ]).returning();

  // Create sample tasks
  await db.insert(schema.tasks).values([
    { userId: user.id, title: 'Review project requirements', status: 'inbox', priority: 'high' },
    { userId: user.id, title: 'Set up development environment', status: 'active', laneId: lanes[0].id },
    { userId: user.id, title: 'Write documentation', status: 'active', laneId: lanes[1].id, estimatedPomodoros: 4 },
  ]);

  console.log('Seed complete!');
}
```

---

## 2.8 Verification Checklist

```bash
# All should succeed:
docker compose up -d postgres     # Start PostgreSQL
pnpm db:generate                  # Generate migrations
pnpm db:migrate                   # Run migrations
pnpm db:seed                      # Load seed data
pnpm db:studio                    # Open Drizzle Studio to verify
```

- [ ] Drizzle ORM configured and connected
- [ ] All schema tables defined
- [ ] Migrations generated and applied
- [ ] Enums created (priority, status, pomodoro_status)
- [ ] Foreign keys and indexes in place
- [ ] History triggers active (if implementing SCD Type 2)
- [ ] Seed data script working
- [ ] Drizzle Studio accessible at localhost:4983
