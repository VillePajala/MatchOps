# Architecture

A technical deep-dive into the MatchOps system architecture.

## Dual-Mode Data Layer

The core architectural decision is a **backend-agnostic DataStore interface** with two implementations. The React UI never knows (or cares) which backend is active.

```
                        ┌───────────────────────┐
                        │    DataStore Interface │
                        │    (60+ methods)       │
                        └───────────┬───────────┘
                                    │
                     ┌──────────────┴──────────────┐
                     ▼                             ▼
            ┌─────────────────┐          ┌──────────────────┐
            │  LocalDataStore │          │ SupabaseDataStore │
            │   (IndexedDB)   │          │   (PostgreSQL)    │
            └─────────────────┘          └──────────────────┘
```

**DataStore Interface** (`src/interfaces/DataStore.ts`) defines every data operation the app needs: CRUD for players, teams, seasons, tournaments, games, personnel, assessments, and settings. Both implementations must satisfy the same contract.

**LocalDataStore** writes directly to IndexedDB using an async key-value adapter. All operations are instant (<50ms) and work completely offline.

**SupabaseDataStore** transforms between the app's TypeScript types and PostgreSQL's snake_case schema, handling NULL/empty-string conversions, JSONB flattening, and array normalization. Multi-table operations use PostgreSQL stored procedures for atomicity.

**Factory** (`src/datastore/factory.ts`) is a singleton that reads the backend config and returns the correct implementation. React Query hooks call `getDataStore()` and operate identically regardless of mode.

## Local-First Cloud Sync

Cloud mode doesn't hit Supabase directly for every operation. Instead, it uses a **local-first sync architecture**:

```
  User Action
       │
       ▼
  SyncedDataStore
       │
       ├──► LocalDataStore.save()     ← Instant (IndexedDB)
       │         │
       │         ▼
       │    UI updates immediately
       │
       └──► SyncQueue.enqueue()       ← Background
                  │
                  ▼
             SyncEngine
                  │
                  ▼
          SupabaseDataStore.save()    ← When online
```

**SyncedDataStore** wraps both `LocalDataStore` and `SupabaseDataStore`. Every write goes to IndexedDB first (instant, always succeeds), then enqueues a sync operation.

**SyncQueue** persists pending operations in IndexedDB. If the device is offline, operations accumulate and execute when connectivity returns.

**SyncEngine** processes the queue in order, pushing changes to Supabase. Conflict resolution uses last-write-wins — acceptable for single-user-per-account usage.

This means the app feels instant regardless of network conditions, and data is never lost due to connectivity issues.

## Game Session State Machine

The most complex client-side state is the live game session, managed by a `useReducer`-based state machine:

```
┌──────────────────────────────────────────────────────────────┐
│                    Game Session Reducer                        │
│                                                                │
│  State: score, timer, period, status, events, metadata        │
│                                                                │
│  Actions:                                                      │
│    START_GAME → PAUSE_TIMER → RESUME_TIMER                    │
│    ADD_EVENT → REMOVE_EVENT                                    │
│    NEXT_PERIOD → END_GAME                                      │
│    UPDATE_SCORE → UPDATE_METADATA                              │
│    RESTORE_TIMER_STATE (app resume / visibility change)       │
│                                                                │
│  Side effects:                                                 │
│    Auto-save (debounced, writes to DataStore)                 │
│    Undo/redo history (150-entry cap)                          │
│    Timer precision (requestAnimationFrame-based)              │
└──────────────────────────────────────────────────────────────┘
```

The reducer handles all game logic transitions. A separate `useGameState` hook manages the interactive field (player positions, tactical drawings, ball position) — keeping rendering concerns separate from game logic.

**Auto-save** writes the full game state to the DataStore on every meaningful change, debounced to avoid excessive writes. **Undo/redo** maintains a history stack of game states with a 150-entry cap.

## Supabase Cloud Backend

### Database Schema

15 PostgreSQL tables mirror the IndexedDB data model:

| Table | Purpose |
|-------|---------|
| `players` | Player profiles (name, jersey, position, notes) |
| `teams` | Team definitions with bound season/tournament |
| `seasons` | Season metadata and date ranges |
| `tournaments` | Tournament definitions with series |
| `games` | Game metadata (teams, date, score, settings) |
| `game_events` | Goal/substitution/card events with ordering |
| `game_players` | Per-game player state (position, selection, field placement) |
| `game_personnel` | Non-player staff assignments per game |
| `player_assessments` | 10-dimension skill ratings per game |
| `personnel` | Coaching staff profiles |
| `settings` | User preferences |
| `warmup_plans` | Pre-game warmup configurations |
| `tactical_data` | Drawings, disc positions, ball position (JSONB) |
| `user_profiles` | Account metadata and preferences |
| `marketing_consent` | GDPR consent tracking |

### Row-Level Security

Every table has RLS policies ensuring users can only access their own data:

```sql
CREATE POLICY "Users can only access own data"
  ON players FOR ALL
  USING (user_id = auth.uid());
```

No application-level authorization checks needed — PostgreSQL enforces isolation at the database layer.

### Atomic Multi-Table Operations

Saving a game involves writing to 5+ tables (games, game_events, game_players, game_personnel, player_assessments, tactical_data). This uses a PostgreSQL stored procedure (`save_game_with_relations`) that runs in a single transaction:

```
save_game_with_relations(game_data JSONB)
  → BEGIN TRANSACTION
  → UPSERT games
  → DELETE + INSERT game_events (with order_index)
  → DELETE + INSERT game_players (with field positions)
  → DELETE + INSERT game_personnel
  → DELETE + INSERT player_assessments
  → UPSERT tactical_data
  → COMMIT
```

The RPC also injects `user_id` and `game_id` server-side, preventing client-side injection of wrong ownership.

### Edge Functions

Two Deno-based Edge Functions handle server-side operations:

- **`verify-subscription`** — Validates Google Play Store purchase tokens against the Play Developer API. Implements distributed rate limiting.
- **`delete-account`** — GDPR-compliant account deletion that removes all user data across all tables and deletes the Supabase Auth account.

## Authentication Architecture

```
┌──────────────────────────────────────────────────┐
│               AuthService Interface               │
│  signIn() · signUp() · signOut() · getSession()  │
└──────────────────────┬───────────────────────────┘
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
   ┌─────────────────┐  ┌──────────────────┐
   │ LocalAuthService │  │SupabaseAuthService│
   │   (no-op)       │  │ (email/password)  │
   └─────────────────┘  └──────────────────┘
```

**LocalAuthService** is a no-op — local mode needs no authentication. **SupabaseAuthService** wraps Supabase Auth with retry logic for transient network errors, session management, and password reset flows.

## PWA Architecture

The app is a fully installable Progressive Web App:

- **Custom Service Worker** (`public/sw.js`) — Precaches app shell assets, handles offline navigation, manages cache versioning
- **Dynamic Manifest** — Generated at build time with branch-specific app names and theme colors
- **Update Flow** — Detects new service worker versions, prompts user to update, clears caches on reload
- **Install Prompt** — Captures `beforeinstallprompt` event for custom install UI

## Component Architecture

The main page (`src/app/page.tsx`) orchestrates all state:

```
page.tsx (Central Orchestrator)
  ├── useGameSessionReducer    → Game logic state machine
  ├── useGameState             → Field interaction state
  ├── useRoster                → Player CRUD operations
  ├── React Query hooks        → Async data (games, seasons, tournaments)
  ├── useAutoSave              → Debounced persistence
  ├── useUndoRedo              → History management
  ├── usePrecisionTimer        → requestAnimationFrame-based timer
  └── UI Components
       ├── SoccerField          → Interactive player positioning
       ├── PlayerBar            → Roster management
       ├── ControlBar           → App controls
       └── Modals (dynamic)     → Settings, stats, management
```

Heavy modals are loaded with `next/dynamic` to keep the initial bundle lean.

## Data Transform Rules

The Supabase implementation requires careful transforms between the app's TypeScript types and PostgreSQL schema. Key patterns:

- **Empty string ↔ NULL** — 10 game fields use empty strings in the app but NULL in PostgreSQL
- **Nested ↔ Flat** — Assessment sliders are a nested object in TypeScript but flat columns in PostgreSQL
- **Array ordering** — Game events use `order_index` in PostgreSQL to preserve insertion order
- **Player array normalization** — Three overlapping arrays (available, selected, on-field) are reconstructed from the `game_players` table
- **JSONB defaults** — Tactical data uses `??` (not `||`) to preserve `null` as a valid value

These transforms are documented as 19 implementation rules that both DataStore implementations must follow for parity.
