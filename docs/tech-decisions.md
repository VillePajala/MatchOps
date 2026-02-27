# Technology Decisions

Why we chose specific technologies and the trade-offs we accepted.

## Decision Framework

Every technology choice is evaluated against:

1. **Local-first compatibility** — Does it support offline-first operation?
2. **Cloud sync option** — Can it integrate with an optional cloud backend?
3. **Performance** — Does it optimize for instant local data access?
4. **Privacy** — Does it preserve user choice between local and cloud?
5. **Long-term viability** — Will it remain stable and supported?

## Why Local-First?

Soccer coaching happens on the sideline — often with poor connectivity, limited battery, and zero tolerance for loading spinners.

**The sideline reality:**
- Many soccer fields have weak or no cellular service
- Public WiFi at sports complexes is unreliable
- Coaches need instant access to player data during games
- Substitutions and stats must be recorded in real-time
- Software failures during a match are unacceptable

**What local-first gives us:**
- **<50ms** response times (vs 200-2000ms cloud-dependent)
- Full functionality without internet
- No subscription fees in local mode
- Complete data privacy — data never leaves the device
- Consistent, predictable performance regardless of network

**The privacy imperative:** Youth soccer coaching involves data about minors — names, ages, performance assessments. Local-first means this data stays on the coach's device by default. Cloud sync is opt-in, not forced.

## Why Progressive Web App?

| Consideration | PWA | Native (Android/iOS) | Hybrid (Capacitor) |
|---------------|-----|----------------------|---------------------|
| **Codebase** | Single | 2 codebases | Single + native layer |
| **Distribution** | URL + installable | App stores | App stores |
| **Updates** | Instant (service worker) | Store review process | Store review process |
| **Offline** | Service worker + IndexedDB | Native storage | Native storage |
| **Performance** | Near-native | Best | Good |
| **Cost** | Low | High (2 platforms) | Medium |

**Why PWA won:**
- Single TypeScript codebase for all platforms
- No app store gatekeeping for initial distribution
- Instant updates without store review cycles
- IndexedDB provides sufficient storage (50MB+) for coaching data
- Modern PWAs deliver near-native performance

**Trade-off accepted:** Some native features (push notifications, background sync) are limited compared to native apps. For a single-user coaching tool, this is acceptable.

## Why Next.js 16?

- **PWA support** — Built-in service worker integration and static export capability
- **Automatic code splitting** — Critical for keeping initial load fast on mobile
- **App Router** — Modern React patterns with streaming and layouts
- **TypeScript native** — First-class TypeScript support without extra configuration
- **Active development** — Largest React meta-framework with strong community

**Over alternatives:** Vite + React was considered (excellent DX) but requires manual PWA setup. Create React App is deprecated. SvelteKit has a smaller ecosystem.

## Why React 19?

- **Concurrent rendering** — Better performance with large datasets (100+ games)
- **Suspense** — Elegant loading states for async data operations
- **Ecosystem** — Largest component library and community support
- **TypeScript integration** — Excellent type safety for complex data structures

## Why IndexedDB?

| Storage | Capacity | Persistence | API | Privacy |
|---------|----------|-------------|-----|---------|
| **IndexedDB** | GB+ | Permanent | Async | Local only |
| localStorage | 5-10MB | Permanent | Sync | Local only |
| WebSQL | 5MB | Permanent | SQL | Deprecated |
| Cloud DB | Unlimited | Permanent | Async | External |

**IndexedDB was the only viable option:**
- localStorage's 5-10MB limit is insufficient for 100+ games with events, players, and assessments
- Async API integrates well with React Query's async-first design
- Transaction support ensures data integrity
- Universal browser support

**Trade-off accepted:** IndexedDB has a more complex API than localStorage, which is why we built an adapter layer (`LocalDataStore`) that provides a clean interface. Private/incognito browsing is not supported — but PWA installation requires persistent storage anyway.

## Why Supabase for Cloud Backend?

| Consideration | Supabase | Firebase | Custom Backend |
|---------------|----------|----------|----------------|
| **Database** | PostgreSQL (relational) | Firestore (NoSQL) | Choice |
| **Row-Level Security** | Built-in RLS policies | Security rules | Manual implementation |
| **Auth** | Included (email/password) | Included | Build it yourself |
| **Edge Functions** | Deno-based | Cloud Functions | Deploy infrastructure |
| **EU Data Residency** | Available | Limited | Choice |
| **Self-Host Option** | Yes | No | Yes |
| **Pricing** | Generous free tier | Pay-per-use | Infrastructure costs |

**Why Supabase won:**
- **PostgreSQL** — Relational model maps naturally to our IndexedDB schema
- **RLS** — Database-level isolation means users can only access their own data without app-level checks
- **TypeScript SDK** — Type-safe client that matches our codebase
- **Edge Functions** — Server-side subscription verification without managing infrastructure
- **EU region** — GDPR compliance for European users

## Why React Query for State Management?

Traditional state management (Redux, Zustand) is designed for in-memory state. Our state is **persistent** (IndexedDB/Supabase), making it inherently asynchronous.

React Query excels here:
- Automatic caching reduces storage read operations
- Background refetching keeps data fresh across components
- Built-in error handling and retry logic
- Optimistic updates for immediate UI feedback
- Cache invalidation after mutations

The game session itself (timer, score, period) uses `useReducer` — synchronous state that doesn't need caching or persistence until auto-save fires.

## Why Tailwind CSS 4?

- **Mobile-first** — Built-in responsive design system, critical for a coaching app used on phones
- **Performance** — Purged CSS ensures minimal bundle size
- **Consistency** — Design tokens prevent inconsistent spacing and colors
- **Touch optimization** — Utility classes designed for touch-friendly interfaces

## Why Jest 30 for Testing?

- **4,700+ tests** — Comprehensive coverage from unit to integration
- **React Testing Library** — Tests user behavior, not implementation details
- **`detectOpenHandles: true`** — Catches resource leaks that prevent clean exit
- **No `forceExit`** — We fix resource leaks rather than masking them
- **Auto-fail on console warnings** — Catches React warnings and unhandled errors

## Why i18next for Internationalization?

- Full English and Finnish support
- Type-safe translation keys via auto-generated TypeScript types
- Runtime language switching
- Interpolation and pluralization support
- Small bundle footprint

## Architecture Decision Records

| Decision | Choice | Key Rationale |
|----------|--------|---------------|
| Local storage | IndexedDB | 50MB+ capacity, async API, transaction support |
| Distribution | PWA | Single codebase, no app store, instant updates |
| Framework | Next.js 16 | PWA support, code splitting, TypeScript native |
| UI | React 19 | Concurrent rendering, ecosystem, team expertise |
| State | React Query + useReducer | Async persistence + synchronous game logic |
| Cloud backend | Supabase | PostgreSQL, RLS, auth, Edge Functions, EU region |
| Styling | Tailwind CSS 4 | Mobile-first, purged CSS, design consistency |
| Type safety | TypeScript | Critical for local-first data integrity |
| Testing | Jest 30 + RTL | Comprehensive coverage, behavior-focused tests |
| Backend abstraction | DataStore interface | Same hooks work with both local and cloud |
