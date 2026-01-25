# Phase 9: Analytics & Polish

**Dependencies:** Phase 5
**Goal:** Build analytics dashboard, add polish features like dark mode and keyboard shortcuts.

---

## 9.1 Analytics Dashboard

| Task | File | Description |
|------|------|-------------|
| [ ] **9.1.1** | `apps/web/app/(dashboard)/analytics/page.tsx` | Analytics page |
| [ ] **9.1.2** | `apps/web/components/analytics/SummaryCards.tsx` | Summary stats |
| [ ] **9.1.3** | `apps/web/components/analytics/PomodoroChart.tsx` | Chart component |
| [ ] **9.1.4** | `apps/web/components/analytics/ActivityFeed.tsx` | Activity feed |

### apps/web/app/(dashboard)/analytics/page.tsx

```tsx
import { Suspense } from 'react';
import { SummaryCards } from '@/components/analytics/SummaryCards';
import { PomodoroChart } from '@/components/analytics/PomodoroChart';
import { ActivityFeed } from '@/components/analytics/ActivityFeed';
import { DateRangePicker } from '@/components/ui/date-range-picker';

export default function AnalyticsPage() {
  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Analytics</h1>
        <DateRangePicker />
      </div>

      <Suspense fallback={<SummaryCardsSkeleton />}>
        <SummaryCards />
      </Suspense>

      <div className="grid gap-6 lg:grid-cols-2">
        <Suspense fallback={<ChartSkeleton />}>
          <PomodoroChart />
        </Suspense>

        <Suspense fallback={<ActivitySkeleton />}>
          <ActivityFeed />
        </Suspense>
      </div>
    </div>
  );
}
```

### apps/web/components/analytics/SummaryCards.tsx

```tsx
'use client';

import { useAnalyticsSummary } from '@/hooks/api/useAnalytics';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { ClockIcon, CheckCircleIcon, TimerIcon, TrendingUpIcon } from 'lucide-react';

export function SummaryCards() {
  const { data: summary, isLoading } = useAnalyticsSummary();

  if (isLoading) return <SummaryCardsSkeleton />;

  const cards = [
    {
      title: 'Pomodoros Completed',
      value: summary?.totals.pomodorosCompleted ?? 0,
      icon: TimerIcon,
      description: 'Focus sessions finished',
    },
    {
      title: 'Focus Time',
      value: formatDuration(summary?.totals.focusTimeSeconds ?? 0),
      icon: ClockIcon,
      description: 'Total time in focus mode',
    },
    {
      title: 'Tasks Completed',
      value: summary?.totals.tasksCompleted ?? 0,
      icon: CheckCircleIcon,
      description: 'Tasks marked as done',
    },
    {
      title: 'Avg. Daily Focus',
      value: formatDuration(
        Math.round((summary?.totals.focusTimeSeconds ?? 0) / 30)
      ),
      icon: TrendingUpIcon,
      description: 'Average over 30 days',
    },
  ];

  return (
    <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
      {cards.map((card) => (
        <Card key={card.title}>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">{card.title}</CardTitle>
            <card.icon className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{card.value}</div>
            <p className="text-xs text-muted-foreground">{card.description}</p>
          </CardContent>
        </Card>
      ))}
    </div>
  );
}

function formatDuration(seconds: number): string {
  const hours = Math.floor(seconds / 3600);
  const minutes = Math.floor((seconds % 3600) / 60);

  if (hours > 0) {
    return `${hours}h ${minutes}m`;
  }
  return `${minutes}m`;
}
```

### apps/web/components/analytics/PomodoroChart.tsx

```tsx
'use client';

import { useMemo } from 'react';
import { useAnalyticsSummary } from '@/hooks/api/useAnalytics';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import {
  BarChart,
  Bar,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  ResponsiveContainer,
} from 'recharts';

export function PomodoroChart() {
  const { data: summary } = useAnalyticsSummary({ groupBy: 'day' });

  const chartData = useMemo(() => {
    if (!summary?.byPeriod) return [];

    return summary.byPeriod.map((period) => ({
      date: new Date(period.date).toLocaleDateString('en-US', {
        month: 'short',
        day: 'numeric',
      }),
      pomodoros: period.pomodorosCompleted,
      focusHours: Math.round(period.focusTimeSeconds / 3600 * 10) / 10,
    }));
  }, [summary]);

  return (
    <Card>
      <CardHeader>
        <CardTitle>Daily Pomodoros</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="h-[300px]">
          <ResponsiveContainer width="100%" height="100%">
            <BarChart data={chartData}>
              <CartesianGrid strokeDasharray="3 3" className="stroke-muted" />
              <XAxis
                dataKey="date"
                className="text-xs"
                tick={{ fill: 'hsl(var(--muted-foreground))' }}
              />
              <YAxis
                className="text-xs"
                tick={{ fill: 'hsl(var(--muted-foreground))' }}
              />
              <Tooltip
                contentStyle={{
                  backgroundColor: 'hsl(var(--card))',
                  border: '1px solid hsl(var(--border))',
                  borderRadius: 'var(--radius)',
                }}
              />
              <Bar
                dataKey="pomodoros"
                fill="hsl(var(--primary))"
                radius={[4, 4, 0, 0]}
              />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

## 9.2 Settings & Profile

| Task | File | Description |
|------|------|-------------|
| [ ] **9.2.1** | `apps/web/app/(dashboard)/settings/page.tsx` | Settings page |
| [ ] **9.2.2** | Profile editing | User profile form |
| [ ] **9.2.3** | Timer settings | Pomodoro duration |

### apps/web/app/(dashboard)/settings/page.tsx

```tsx
'use client';

import { ProfileForm } from '@/components/settings/ProfileForm';
import { TimerSettings } from '@/components/settings/TimerSettings';
import { AppearanceSettings } from '@/components/settings/AppearanceSettings';
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs';

export default function SettingsPage() {
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Settings</h1>

      <Tabs defaultValue="profile">
        <TabsList>
          <TabsTrigger value="profile">Profile</TabsTrigger>
          <TabsTrigger value="timer">Timer</TabsTrigger>
          <TabsTrigger value="appearance">Appearance</TabsTrigger>
        </TabsList>

        <TabsContent value="profile" className="mt-6">
          <ProfileForm />
        </TabsContent>

        <TabsContent value="timer" className="mt-6">
          <TimerSettings />
        </TabsContent>

        <TabsContent value="appearance" className="mt-6">
          <AppearanceSettings />
        </TabsContent>
      </Tabs>
    </div>
  );
}
```

### apps/web/components/settings/TimerSettings.tsx

```tsx
'use client';

import { useState } from 'react';
import { useUpdateProfile } from '@/hooks/api/useProfile';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Label } from '@/components/ui/label';
import { Slider } from '@/components/ui/slider';
import { Button } from '@/components/ui/button';

export function TimerSettings() {
  const [pomodoroDuration, setPomodoroDuration] = useState(25);
  const [shortBreak, setShortBreak] = useState(5);
  const [longBreak, setLongBreak] = useState(15);
  const [longBreakInterval, setLongBreakInterval] = useState(4);

  const updateProfile = useUpdateProfile();

  const handleSave = () => {
    updateProfile.mutate({
      pomodoro_duration_minutes: pomodoroDuration,
      short_break_minutes: shortBreak,
      long_break_minutes: longBreak,
      pomodoros_until_long_break: longBreakInterval,
    });
  };

  return (
    <Card>
      <CardHeader>
        <CardTitle>Timer Settings</CardTitle>
        <CardDescription>
          Customize your pomodoro and break durations.
        </CardDescription>
      </CardHeader>
      <CardContent className="space-y-6">
        <div className="space-y-2">
          <Label>Pomodoro Duration: {pomodoroDuration} minutes</Label>
          <Slider
            value={[pomodoroDuration]}
            onValueChange={([v]) => setPomodoroDuration(v)}
            min={15}
            max={60}
            step={5}
          />
        </div>

        <div className="space-y-2">
          <Label>Short Break: {shortBreak} minutes</Label>
          <Slider
            value={[shortBreak]}
            onValueChange={([v]) => setShortBreak(v)}
            min={3}
            max={15}
            step={1}
          />
        </div>

        <div className="space-y-2">
          <Label>Long Break: {longBreak} minutes</Label>
          <Slider
            value={[longBreak]}
            onValueChange={([v]) => setLongBreak(v)}
            min={10}
            max={30}
            step={5}
          />
        </div>

        <div className="space-y-2">
          <Label>Long Break After: {longBreakInterval} pomodoros</Label>
          <Slider
            value={[longBreakInterval]}
            onValueChange={([v]) => setLongBreakInterval(v)}
            min={2}
            max={8}
            step={1}
          />
        </div>

        <Button onClick={handleSave} disabled={updateProfile.isPending}>
          Save Settings
        </Button>
      </CardContent>
    </Card>
  );
}
```

---

## 9.3 Polish & UX

| Task | File | Description |
|------|------|-------------|
| [ ] **9.3.1** | Dark mode | Theme toggle |
| [ ] **9.3.2** | Keyboard shortcuts | Global shortcuts |
| [ ] **9.3.3** | Loading states | Skeletons |
| [ ] **9.3.4** | Error boundaries | Error handling |
| [ ] **9.3.5** | Performance | Memoization |

### apps/web/components/theme-provider.tsx

```tsx
'use client';

import { ThemeProvider as NextThemesProvider } from 'next-themes';
import { type ThemeProviderProps } from 'next-themes/dist/types';

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
}
```

### apps/web/components/theme-toggle.tsx

```tsx
'use client';

import { MoonIcon, SunIcon } from 'lucide-react';
import { useTheme } from 'next-themes';
import { Button } from '@/components/ui/button';

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();

  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
    >
      <SunIcon className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <MoonIcon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
      <span className="sr-only">Toggle theme</span>
    </Button>
  );
}
```

### apps/web/hooks/useKeyboardShortcuts.ts

```tsx
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useUiStore } from '@/stores/ui';

const shortcuts: Record<string, () => void> = {};

export function useKeyboardShortcuts() {
  const router = useRouter();
  const { openTaskModal, toggleSidebar } = useUiStore();

  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      // Ignore if typing in input
      if (
        e.target instanceof HTMLInputElement ||
        e.target instanceof HTMLTextAreaElement
      ) {
        return;
      }

      const isMod = e.metaKey || e.ctrlKey;

      // Cmd/Ctrl + K: Command palette (future)
      if (isMod && e.key === 'k') {
        e.preventDefault();
        // Open command palette
      }

      // Cmd/Ctrl + N: New task
      if (isMod && e.key === 'n') {
        e.preventDefault();
        router.push('/dashboard/inbox');
        // Focus quick add input
        setTimeout(() => {
          document.querySelector<HTMLInputElement>('[placeholder*="Add"]')?.focus();
        }, 100);
      }

      // Cmd/Ctrl + B: Toggle sidebar
      if (isMod && e.key === 'b') {
        e.preventDefault();
        toggleSidebar();
      }

      // G then I: Go to inbox
      // G then B: Go to board
      // G then A: Go to analytics

      // Navigation shortcuts (vim-style)
      if (e.key === 'g') {
        const handler = (next: KeyboardEvent) => {
          if (next.key === 'i') router.push('/dashboard/inbox');
          if (next.key === 'b') router.push('/dashboard/board');
          if (next.key === 'a') router.push('/dashboard/analytics');
          if (next.key === 's') router.push('/dashboard/settings');
          window.removeEventListener('keydown', handler);
        };
        window.addEventListener('keydown', handler, { once: true });
        setTimeout(() => window.removeEventListener('keydown', handler), 1000);
      }
    };

    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [router, toggleSidebar]);
}
```

### apps/web/components/error-boundary.tsx

```tsx
'use client';

import { Component, type ReactNode } from 'react';
import { Button } from '@/components/ui/button';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="flex flex-col items-center justify-center gap-4 p-8">
            <h2 className="text-xl font-semibold">Something went wrong</h2>
            <p className="text-muted-foreground">
              {this.state.error?.message || 'An unexpected error occurred'}
            </p>
            <Button onClick={() => this.setState({ hasError: false })}>
              Try again
            </Button>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

---

## Verification Checklist

- [ ] Analytics page shows summary cards
- [ ] Charts render with data
- [ ] Activity feed shows history
- [ ] Dark mode toggles correctly
- [ ] Keyboard shortcuts work
- [ ] Loading skeletons show
- [ ] Error boundaries catch errors
- [ ] No performance issues
