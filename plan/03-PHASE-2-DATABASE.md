# Phase 2: Database & Backend Infrastructure

**Dependencies:** Phase 1
**Goal:** Set up PostgreSQL with TypeORM for migrations, entities, and repositories.

---

## 2.1 Database Choice

**Primary:** PostgreSQL via Supabase
- Supabase provides hosted PostgreSQL with auth integration
- We use TypeORM for migrations and entity management (not Supabase client directly)
- Supabase Realtime still used for real-time sync features

**Why TypeORM over Supabase Client:**
- Proper migration system with versioning
- Entity definitions with decorators
- Repository pattern for data access
- Type safety at the ORM level
- Industry-standard approach for production apps

---

## 2.2 Project Setup

| Task | File | Description |
|------|------|-------------|
| [ ] **2.2.1** | `pnpm add typeorm pg reflect-metadata` | Install TypeORM dependencies |
| [ ] **2.2.2** | `apps/web/typeorm.config.ts` | TypeORM data source configuration |
| [ ] **2.2.3** | `.env.local` | Database connection string |
| [ ] **2.2.4** | `apps/web/lib/db/data-source.ts` | Initialize TypeORM |
| [ ] **2.2.5** | `tsconfig.json` | Enable decorators |

### TypeORM Configuration

**apps/web/typeorm.config.ts** (for CLI migrations)
```typescript
import { DataSource } from 'typeorm';
import { config } from 'dotenv';

config({ path: '.env.local' });

export default new DataSource({
  type: 'postgres',
  url: process.env.DATABASE_URL,
  entities: ['src/entities/**/*.ts'],
  migrations: ['src/migrations/**/*.ts'],
  synchronize: false, // Never in production
  logging: process.env.NODE_ENV === 'development',
});
```

### Environment Variables

**.env.local**
```bash
# Database
DATABASE_URL=postgresql://postgres:password@localhost:54322/postgres

# Supabase (for auth and realtime only)
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-local-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-local-service-key

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## 2.3 Entity Definitions

| Task | File | Description |
|------|------|-------------|
| [ ] **2.3.1** | `apps/web/src/entities/UserProfile.ts` | User profile entity |
| [ ] **2.3.2** | `apps/web/src/entities/Task.ts` | Task entity |
| [ ] **2.3.3** | `apps/web/src/entities/Tag.ts` | Tag entity |
| [ ] **2.3.4** | `apps/web/src/entities/Pomodoro.ts` | Pomodoro entity |
| [ ] **2.3.5** | `apps/web/src/entities/Board.ts` | Board entity |
| [ ] **2.3.6** | `apps/web/src/entities/Lane.ts` | Lane entity |
| [ ] **2.3.7** | `apps/web/src/entities/ActivityLog.ts` | Activity log entity |
| [ ] **2.3.8** | `apps/web/src/entities/TaskHistory.ts` | Task history entity (SCD Type 2) |

### Entity Signatures

See sprint documents for detailed entity definitions. Summary:

```typescript
// UserProfile - extends Supabase auth.users
@Entity('user_profiles')
export class UserProfile {
  @PrimaryColumn('uuid') id: string;
  @Column({ nullable: true }) displayName: string | null;
  @Column({ nullable: true }) avatarUrl: string | null;
  @Column({ default: 'UTC' }) timezone: string;
  @CreateDateColumn() createdAt: Date;
  @UpdateDateColumn() updatedAt: Date;
}

// Task
@Entity('tasks')
export class Task {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') userId: string;
  @Column() title: string;
  @Column({ nullable: true }) description: string | null;
  @Column({ default: 'medium' }) priority: Priority;
  @Column({ default: 'inbox' }) status: TaskStatus;
  @Column({ nullable: true }) estimatedPomodoros: number | null;
  @Column({ default: 0 }) completedPomodoros: number;
  @Column({ default: 0 }) position: number;
  @Column({ nullable: true }) boardId: string | null;
  @Column({ nullable: true }) laneId: string | null;
  @Column({ default: false }) isDeleted: boolean;
  @CreateDateColumn() createdAt: Date;
  @UpdateDateColumn() updatedAt: Date;
  @Column({ nullable: true }) completedAt: Date | null;
  @ManyToMany(() => Tag) @JoinTable() tags: Tag[];
}

// Tag
@Entity('tags')
@Unique(['userId', 'name'])
export class Tag {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') userId: string;
  @Column() name: string;
  @Column({ default: '#808080' }) color: string;
  @CreateDateColumn() createdAt: Date;
}

// Pomodoro
@Entity('pomodoros')
export class Pomodoro {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') userId: string;
  @Column({ nullable: true }) taskId: string | null;
  @Column({ default: 'running' }) status: PomodoroStatus;
  @Column({ default: 1500 }) durationSeconds: number;
  @Column() startedAt: Date;
  @Column({ nullable: true }) pausedAt: Date | null;
  @Column({ nullable: true }) completedAt: Date | null;
  @Column({ default: 0 }) totalPausedSeconds: number;
  @ManyToOne(() => Task) task: Task;
}

// Board
@Entity('boards')
export class Board {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') userId: string;
  @Column() name: string;
  @Column({ default: false }) isDefault: boolean;
  @OneToMany(() => Lane, l => l.board) lanes: Lane[];
}

// Lane
@Entity('lanes')
export class Lane {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') boardId: string;
  @Column() name: string;
  @Column({ default: 0 }) position: number;
  @Column({ default: false }) isDoneLane: boolean;
  @ManyToOne(() => Board, b => b.lanes) board: Board;
}

// ActivityLog
@Entity('activity_log')
export class ActivityLog {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column('uuid') userId: string;
  @Column() entityType: string;
  @Column('uuid') entityId: string;
  @Column() action: string;
  @Column({ type: 'jsonb', nullable: true }) changes: object | null;
  @CreateDateColumn() createdAt: Date;
}
```

---

## 2.4 Migrations

| Task | File | Description |
|------|------|-------------|
| [ ] **2.4.1** | `1706000000000-InitialSchema.ts` | Core tables |
| [ ] **2.4.2** | `1706000001000-CreateHistoryTables.ts` | SCD Type 2 history |
| [ ] **2.4.3** | `1706000002000-CreateIndexes.ts` | Performance indexes |
| [ ] **2.4.4** | `1706000003000-CreateTriggers.ts` | Auto-history triggers |

### Migration Commands

```bash
# Generate migration from entity changes
pnpm typeorm migration:generate -d apps/web/typeorm.config.ts src/migrations/MigrationName

# Run migrations
pnpm typeorm migration:run -d apps/web/typeorm.config.ts

# Revert last migration
pnpm typeorm migration:revert -d apps/web/typeorm.config.ts

# Show migration status
pnpm typeorm migration:show -d apps/web/typeorm.config.ts
```

### Package.json Scripts

```json
{
  "scripts": {
    "db:migrate": "typeorm migration:run -d typeorm.config.ts",
    "db:migrate:revert": "typeorm migration:revert -d typeorm.config.ts",
    "db:migrate:generate": "typeorm migration:generate -d typeorm.config.ts",
    "db:migrate:create": "typeorm migration:create",
    "db:seed": "ts-node src/seeds/run.ts"
  }
}
```

---

## 2.5 Repository Pattern

| Task | File | Description |
|------|------|-------------|
| [ ] **2.5.1** | `apps/web/src/repositories/BaseRepository.ts` | Abstract base |
| [ ] **2.5.2** | `apps/web/src/repositories/TaskRepository.ts` | Task operations |
| [ ] **2.5.3** | `apps/web/src/repositories/TagRepository.ts` | Tag operations |
| [ ] **2.5.4** | `apps/web/src/repositories/PomodoroRepository.ts` | Pomodoro operations |
| [ ] **2.5.5** | `apps/web/src/repositories/UserProfileRepository.ts` | Profile operations |
| [ ] **2.5.6** | `apps/web/src/repositories/ActivityRepository.ts` | Activity logging |

### Repository Signatures

```typescript
// TaskRepository
class TaskRepository {
  create(userId: string, data: CreateTaskDto): Promise<Task>;
  findById(id: string, userId: string): Promise<Task | null>;
  findByUser(userId: string, filters: TaskFilters): Promise<Task[]>;
  update(id: string, userId: string, data: UpdateTaskDto): Promise<Task>;
  softDelete(id: string, userId: string): Promise<void>;
  move(id: string, userId: string, status: string, laneId: string, position: number): Promise<Task>;
}

// PomodoroRepository
class PomodoroRepository {
  create(userId: string, taskId: string | null, duration: number): Promise<Pomodoro>;
  findActive(userId: string): Promise<Pomodoro | null>;
  findByTask(taskId: string): Promise<Pomodoro[]>;
  pause(id: string, userId: string): Promise<Pomodoro>;
  resume(id: string, userId: string): Promise<Pomodoro>;
  complete(id: string, userId: string): Promise<Pomodoro>;
  cancel(id: string, userId: string): Promise<Pomodoro>;
}

// ActivityRepository
class ActivityRepository {
  log(entry: CreateActivityDto): Promise<ActivityLog>;
  findByEntity(entityType: string, entityId: string): Promise<ActivityLog[]>;
  findByUser(userId: string, from: Date, to: Date): Promise<ActivityLog[]>;
}
```

---

## 2.6 SCD Type 2 History

For complete audit trail, task changes are recorded in `task_history`:

**Trigger-based Approach:**
```sql
-- PostgreSQL trigger (created in migration)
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
  WHERE task_id = NEW.id AND is_current = TRUE AND history_id != currval('task_history_history_id_seq');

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
| [ ] **2.7.1** | `apps/web/src/seeds/run.ts` | Seed runner |
| [ ] **2.7.2** | `apps/web/src/seeds/development.ts` | Dev seed data |

**Development Seed:**
- Create test user (via Supabase Auth)
- Create default board with 3 lanes
- Create sample tasks across different states
- Create sample tags

---

## 2.8 Verification Checklist

```bash
# All should succeed:
pnpm db:migrate                  # Migrations run cleanly
pnpm typeorm migration:show      # Shows all as executed
pnpm db:seed                     # Seed data loads
```

- [ ] TypeORM configured and connected
- [ ] All entities defined
- [ ] All migrations created and run
- [ ] Repository pattern implemented
- [ ] History triggers active
- [ ] Seed data script working
- [ ] Indexes created for query performance
