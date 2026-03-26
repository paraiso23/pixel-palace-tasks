# Product Requirements Document
## Pixel Palace Tasks — Gamified Household Task Manager

**Version:** 1.0
**Date:** 2026-03-26
**Status:** Draft

---

## 1. Overview

### 1.1 Product Summary

Pixel Palace Tasks is a two-player, gamified household task management web application with a retro 16-bit pixel-art aesthetic. Two cohabitants (Eli and Orlando) collaboratively schedule, claim, and complete domestic tasks across a weekly calendar. Completing tasks earns tokens; a live scoreboard creates friendly competition and motivates consistent participation.

### 1.2 Problem Statement

Shared-living task management suffers from:
- Unequal distribution of household labor leading to friction
- Lack of visibility into who is doing what and when
- No motivation mechanism beyond obligation
- Manual coordination overhead (verbal agreements, paper lists)

### 1.3 Goals

| Goal | Metric |
|------|--------|
| Equal task distribution | Score differential < 20% between players at week end |
| High weekly completion rate | ≥ 80% of scheduled tasks completed per week |
| Engagement | Both players interact with the app ≥ 4 days per week |
| Reduced coordination friction | Zero "I thought you were doing it" conflicts per week |

---

## 2. Users

### 2.1 Primary Users

The app is purpose-built for exactly two users:

| User | ID | Role |
|------|----|------|
| Eli | `eli` | Player 1 |
| Orlando | `orlando` | Player 2 |

Both users share equal capabilities. There is no admin/moderator distinction.

### 2.2 User Needs

- See the full week's task schedule at a glance
- Know which tasks are available to pick up
- Claim and complete tasks with minimal friction
- Track their own and their partner's progress in real time
- Compete in a low-stakes, fun way

---

## 3. Core Concepts

### 3.1 Game Session (Week)

A **session** represents one week of play. Each session has:
- A unique `week_number`
- A `week_start_date`
- A `status` (active / completed)

A new session is started manually via the "New Week" button. Sessions are stored in Supabase.

### 3.2 Tasks

A **task** is a reusable household chore template with:
- `name` — human-readable label (e.g., "Limpiar baño")
- `icon` — emoji identifier
- `energy` — effort rating (used for display; currently mirrors token value)
- `tokens` — reward points earned upon completion

Tasks are predefined and shared across all sessions.

### 3.3 Task Assignments

A **task assignment** is an instance of a task scheduled for a specific:
- `date` (ISO 8601)
- `time_slot` — `morning` or `afternoon`
- `session_id` — the active week

Assignments have a lifecycle: `pending` → `in_progress` → `completed`.

### 3.4 Tokens & Scoring

Completing a task awards tokens to the completing player. Weekly scores are aggregated per user per session and displayed on the scoreboard sorted descending. A "difference" indicator shows the gap between the two players.

### 3.5 Catch-Up Mode

On Saturday mornings, a catch-up banner appears. The player with fewer points can complete additional tasks to close the gap before the week resets.

---

## 4. Features

### 4.1 User Selection

**Description:** A player selects their identity at the start of a session. All subsequent task interactions (start, complete) are attributed to the selected user.

**Requirements:**
- Display both users with their names
- Selection persists for the session (or until changed)
- No authentication required — trust-based selection

### 4.2 Weekly Task Calendar

**Description:** A scrollable 14-day calendar (today + 13 future days) showing all task assignments organized by date and time slot.

**Requirements:**
- Today's card is highlighted with a glowing border and a "HOY" badge
- Each day card shows two columns: Morning (🌅) and Afternoon (🌆)
- Each column lists all assigned task cards for that slot
- An "Add Task" (+) button per slot opens the Task Manager dialog
- Dates are localized in Spanish

### 4.3 Task Card

**Description:** Displays a single task assignment with status and action controls.

**States:**

| Status | Visual | Actions |
|--------|--------|---------|
| `pending` | Gray border | Start, Remove |
| `in_progress` | Yellow border + ⚡ | Complete |
| `completed` | Green fill + ✅ | None |

**Requirements:**
- Show task icon, name, energy, and tokens earned
- "Start" button available only when a user is selected and task is `pending`
- "Complete" button available when task is `in_progress`
- Spark animation (✨ bounce) plays on completion
- Completed tasks show who completed them and when

### 4.4 Task Manager Dialog

**Description:** A modal that lets users add or remove task assignments for a specific date + time slot.

**Requirements:**
- Lists currently assigned tasks for the slot with a remove button (only for `pending` tasks)
- Lists available tasks not yet assigned to that slot
- Shows task icon, name, energy, and tokens for each available task
- Adding a task immediately reflects in the calendar (optimistic update or real-time sync)
- Removing a task is only permitted for `pending` assignments

### 4.5 Scoreboard

**Description:** A persistent leaderboard showing each player's weekly token total.

**Requirements:**
- Sorted descending by `weeklyTokens`
- Top player shows a crown (👑), others show rank number
- Point difference between the two players is always displayed
- Updates in real time as tasks are completed

### 4.6 Weekly Summary

**Description:** A summary panel for the current session showing overall task statistics and session metadata.

**Requirements:**
- Display counts: completed ✅, in-progress ⚡, pending ⏱️
- Show completion rate as a percentage
- Show session start date and status
- Catch-up mode banner appears Saturday AM if applicable
- "New Week" button starts a fresh session

### 4.7 Catch-Up Mode

**Description:** A mechanic to prevent large score imbalances from accumulating.

**Requirements:**
- Triggered automatically on Saturday mornings (day 6, hour < 12)
- Displays a banner explaining the mechanic
- The trailing player can complete extra tasks; tokens are still awarded
- No automatic point adjustments — natural catch-up through extra tasks

---

## 5. Data Model

```
sessions
  id          uuid PK
  week_number integer
  week_start_date date
  status      enum(active, completed)
  created_at  timestamp

users
  id          text PK ('eli' | 'orlando')
  name        text
  created_at  timestamp

tasks
  id          uuid PK
  name        text
  icon        text
  energy      integer
  tokens      integer
  created_at  timestamp

task_assignments
  id          uuid PK
  session_id  uuid FK → sessions
  task_id     uuid FK → tasks
  assigned_date date
  time_slot   enum(morning, afternoon)
  status      enum(pending, in_progress, completed)
  completed_by text FK → users (nullable)
  completed_at timestamp (nullable)
  tokens      integer (snapshot at completion time)
  created_at  timestamp

scores
  id          uuid PK
  session_id  uuid FK → sessions
  user_id     text FK → users
  weekly_tokens integer
  created_at  timestamp
```

---

## 6. Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + TypeScript |
| Build | Vite |
| Styling | Tailwind CSS + custom retro theme |
| Component Library | shadcn/ui |
| State / Data Fetching | TanStack Query (React Query) |
| Backend / Database | Supabase (PostgreSQL + Realtime) |
| Routing | React Router v6 |
| Hosting | Lovable.dev |

---

## 7. Design System

### 7.1 Theme

Pixel Palace uses a retro 16-bit arcade aesthetic:
- **Background:** Dark gray (`retro-darkgray`)
- **Primary accent:** Neon green (`neon-green`) — primary text, borders, CTAs
- **Secondary accent:** Neon cyan (`neon-cyan`) — section headers, secondary buttons
- **Warning/highlight:** Neon yellow (`neon-yellow`) — in-progress state, catch-up banner
- **Pink:** Neon pink (`neon-pink`) — summary headers
- **Typography:** `font-pixel` (pixel font) for headings; `font-mono` for data/body

### 7.2 Animations

- `animate-glow` — pulsing neon glow on today's card
- `animate-pixel-blink` — blinking "HOY" badge
- `animate-bounce` — spark effect on task completion

### 7.3 UI Components

All interactive elements use custom `btn-16bit` and `btn-16bit-cyan` classes that simulate pressed/raised pixel-art buttons. Cards use `card-16bit` with a hard-shadow border aesthetic.

---

## 8. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Page load time | < 2 seconds on broadband |
| Real-time score update latency | < 500ms (Supabase Realtime) |
| Mobile responsiveness | Fully usable on 375px+ viewport |
| Language | UI in Spanish (es-ES locale) |
| Browser support | Last 2 versions of Chrome, Firefox, Safari |
| Offline behavior | Show cached data; queue mutations when reconnected |

---

## 9. Routes

| Path | Component | Description |
|------|-----------|-------------|
| `/` | `SupabaseIndex` | Main app — live Supabase-backed view |
| `/local` | `Index` | Local-state prototype (development/fallback) |
| `*` | `NotFound` | 404 catch-all |

---

## 10. Out of Scope (v1.0)

- User authentication / login
- More than two players
- Push / email notifications
- Task creation/editing UI (tasks are seeded in DB)
- Historical session archives / analytics dashboard
- Mobile native app
- Dark/light theme toggle (dark only)
- Recurring task auto-scheduling

---

## 11. Future Considerations (v2.0+)

- **Achievement badges** — unlock pixel-art trophies for streaks or milestones
- **Task creation UI** — let users define custom tasks with custom icons and token values
- **Historical analytics** — week-over-week completion trends per user
- **Push notifications** — morning reminder for assigned tasks
- **Multi-household support** — extend beyond two users with authentication
- **Recurring schedules** — auto-populate tasks on a weekly cadence
- **Token redemption** — spend tokens on agreed real-world rewards

---

## 12. Open Questions

| # | Question | Owner | Status |
|---|----------|-------|--------|
| 1 | Should `energy` and `tokens` be decoupled? Currently mirrored. | Product | Open |
| 2 | Should task removal be permitted for `in_progress` tasks, or only `pending`? | Product | Open |
| 3 | How is a new week triggered — manually only, or also on a schedule? | Product | Open |
| 4 | Should catch-up mode award bonus tokens or standard tokens? | Product | Open |
| 5 | What happens to incomplete tasks when a new week starts — rolled over or dropped? | Product | Open |
