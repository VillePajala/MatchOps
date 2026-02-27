# MatchOps

**Professional Soccer Coaching Made Simple**

The sideline management tool for soccer coaches. Plan tactics, track statistics, and manage your team — all from one app that works offline.

<p align="center">
  <img src="assets/screenshots/hero-preview.png" alt="MatchOps - Live Tactical Board" width="700">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase" alt="Supabase">
  <img src="https://img.shields.io/badge/PWA-Installable-5A0FC8?logo=pwa" alt="PWA">
  <img src="https://img.shields.io/badge/Tests-4700+-brightgreen" alt="4700+ Tests">
</p>

---

## What is MatchOps?

MatchOps is a **local-first Progressive Web App** for soccer and futsal coaches. It provides professional-grade match management, tactical planning, and performance analytics — all running directly in the browser with no account required.

**Choose your mode:**
- **Local Mode (Free)** — All data stays on your device. Works offline, no account needed.
- **Cloud Mode** — Optional Supabase backend for cross-device sync with email/password auth.

Start locally with zero setup. Enable cloud sync later if you want cross-device access. Migrate data between modes anytime.

---

## Features

### Interactive Tactical Board

Plan formations, position players, and draw tactical instructions with a touch-friendly soccer field interface. Supports both soccer (11v11) and futsal (5v5).

<img src="assets/screenshots/player-positioning.png" alt="Player Positioning" width="600">

### Live Game Tracking

Record goals, substitutions, and game events in real-time. Built-in timer with period management, fair-play substitution reminders, and full event history.

<img src="assets/screenshots/live-tracking.png" alt="Live Game Tracking" width="600">

### Competition Statistics

Track performance across seasons and tournaments. Visualize trends, compare results, and analyze team progression over time.

<img src="assets/screenshots/competition-stats.png" alt="Competition Statistics" width="600">

### Player Performance Analysis

Individual player metrics with 10-skill assessment system (intensity, courage, technique, creativity, decisions, awareness, teamwork, fair play, duels, impact). Track development over time.

<img src="assets/screenshots/player-stats.png" alt="Player Statistics" width="600">

### Player Assessments

Rate players on a 1-10 scale across 10 skill dimensions. Build development history and identify areas for improvement.

<img src="assets/screenshots/player-assessments.png" alt="Player Assessments" width="600">

### Team & Roster Management

Manage player profiles with jersey numbers, positions, nicknames, and notes. Support for multiple teams with goalkeeper management.

<img src="assets/screenshots/team-roster.png" alt="Team & Roster Management" width="600">

### Season & Tournament Management

Organize games into seasons and tournaments. Track standings, manage schedules, and archive completed competitions.

<img src="assets/screenshots/season-management.png" alt="Season & Tournament Management" width="600">

### Save & Load Games

Save complete match sessions and reload them anytime for review or to continue play. All state preserved — timer, score, positions, events.

<img src="assets/screenshots/save-load.png" alt="Save & Load Games" width="600">

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Next.js 16 (App Router) | SSR, routing, PWA shell, code splitting |
| **UI** | React 19 + TypeScript | Component architecture, type safety |
| **Styling** | Tailwind CSS 4 | Utility-first responsive design |
| **State** | React Query + useReducer | Async data operations + game session state |
| **Local Storage** | IndexedDB | 50MB+ persistent offline storage |
| **Cloud Backend** | Supabase (PostgreSQL) | Optional cross-device sync |
| **Auth** | Supabase Auth | Email/password authentication |
| **Edge Functions** | Supabase Edge (Deno) | Subscription verification, account deletion |
| **i18n** | react-i18next | English & Finnish localization |
| **Testing** | Jest 30 + React Testing Library | 4,700+ tests, 100% pass rate |
| **Error Monitoring** | Sentry | Production error tracking with session replay |
| **PWA** | Custom Service Worker | Offline-first, installable, auto-updates |

---

## Architecture Overview

MatchOps uses a **dual-mode architecture** with a backend-agnostic DataStore abstraction. Both local and cloud modes share the same React UI and hooks — only the storage layer differs.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Browser / PWA Shell                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   React UI ──► React Query ──► DataStore Factory                    │
│   (Components)   (Cache)        (Mode Selection)                    │
│                                      │                              │
│                          ┌───────────┴───────────┐                  │
│                          ▼                       ▼                  │
│                   LocalDataStore          SyncedDataStore            │
│                    (IndexedDB)         (Local + Cloud Sync)         │
│                          │                  │         │              │
│                          ▼                  ▼         ▼              │
│                     IndexedDB         IndexedDB   SyncQueue         │
│                     (offline)         (local)     (background)      │
│                                                      │              │
└──────────────────────────────────────────────────────┼──────────────┘
                                                       │
                                                       ▼
                                            ┌──────────────────┐
                                            │  Supabase Cloud   │
                                            │  · PostgreSQL     │
                                            │  · Auth (JWT)     │
                                            │  · RLS Policies   │
                                            │  · Edge Functions │
                                            └──────────────────┘
```

### Key Architectural Patterns

**DataStore Abstraction** — A 60+ method interface (`DataStore`) with two implementations: `LocalDataStore` (IndexedDB) and `SupabaseDataStore` (PostgreSQL). A factory returns the correct one based on user's mode. React Query hooks are completely backend-agnostic.

**Local-First Cloud Sync** — Cloud mode uses `SyncedDataStore` which writes to IndexedDB first (instant, works offline), then syncs to Supabase in the background via a `SyncQueue`/`SyncEngine`. If offline, changes queue locally and sync when connectivity returns.

**Game Session State** — Core game logic (timer, score, periods, substitutions) is managed by a `useReducer`-based state machine with undo/redo history and auto-save. The interactive field (player positions, tactical drawings) runs in a separate `useGameState` hook.

**PWA Architecture** — Custom service worker with precaching, offline support, and controlled update flow. Install prompts, update notifications, and cache management are all handled client-side.

For a deeper technical dive, see [Architecture Documentation](docs/architecture.md).

---

## Technical Highlights

### Quality & Testing
- **4,700+ tests** across 226 test suites — 100% pass rate
- **0 security vulnerabilities** (npm audit)
- **Jest 30** with React Testing Library, `detectOpenHandles`, no `forceExit`
- Centralized test fixtures for deterministic, realistic test data
- Auto-fail on unexpected console warnings/errors

### Performance & UX
- **<50ms** local data operations (vs 200-2000ms cloud-dependent)
- Dynamic imports for heavy modules (modals, xlsx export)
- Bundle-optimized with automatic code splitting
- Touch-friendly interface designed for sideline use

### Data Architecture
- Bidirectional migration between local and cloud modes
- Composite uniqueness validation at the application layer
- JSONB columns for flexible nested data (tactical drawings, event arrays)
- Atomic multi-table saves via PostgreSQL stored procedures

### Security & Privacy
- **Local mode**: Data never leaves the device — browser sandbox is the security boundary
- **Cloud mode**: Row-Level Security on all 15 tables — users can only access their own data
- Edge Functions for server-side subscription verification
- GDPR-compliant account deletion
- CSP headers, sanitized error messages, no leaked implementation details

### Internationalization
- Full English and Finnish localization
- Type-safe translation keys with auto-generated TypeScript types

---

## Why Local-First?

Soccer coaching happens on the sideline — often with poor connectivity, limited battery, and no time to wait for loading spinners.

**Traditional cloud apps fail coaches because:**
- Soccer fields often have weak or no cellular service
- Network latency makes real-time game tracking sluggish
- Cloud subscriptions add up for volunteer coaches
- Player data (especially youth) deserves privacy by default

**MatchOps solves this by keeping everything local by default.** Data is instant, the app works fully offline, and coaches own their data completely. Cloud sync is there when you want it — not forced on you.

Read more: [Technology Decisions](docs/tech-decisions.md)

---

## Status

**Production-ready.** The app is feature-complete with all core coaching workflows implemented and thoroughly tested. Play Store release is planned.

---

## License

All Rights Reserved. This repository serves as a project showcase. The source code is maintained in a private repository.

---

<p align="center">
  Built with Next.js, React, TypeScript, Supabase & a passion for soccer
</p>
