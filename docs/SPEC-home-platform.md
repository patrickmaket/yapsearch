# YapThread Home Platform — Technical Specification

**Companion to:** `PRD-home-platform.md`
**Version:** 1.0
**Date:** 2026-02-26
**Status:** Draft

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack Decisions](#2-tech-stack-decisions)
3. [Project Structure](#3-project-structure)
4. [Data Models](#4-data-models)
5. [API Design](#5-api-design)
6. [Authentication & Authorization](#6-authentication--authorization)
7. [State Management](#7-state-management)
8. [AI Integration Architecture](#8-ai-integration-architecture)
9. [Real-Time & Collaboration](#9-real-time--collaboration)
10. [Performance Strategy](#10-performance-strategy)
11. [Testing Strategy](#11-testing-strategy)
12. [Infrastructure & Deployment](#12-infrastructure--deployment)
13. [Migration Plan](#13-migration-plan)

---

## 1. Architecture Overview

### 1.1 High-Level Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client (Browser)                        │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Next.js App Router                      │  │
│  │  ┌─────────┐ ┌─────────┐ ┌────────┐ ┌────────┐          │  │
│  │  │  Home   │ │ Search  │ │ Studio │ │  ...   │          │  │
│  │  │ Module  │ │ Module  │ │ Module │ │Modules │          │  │
│  │  └────┬────┘ └────┬────┘ └───┬────┘ └───┬────┘          │  │
│  │       │           │          │           │                │  │
│  │  ┌────▼───────────▼──────────▼───────────▼────────────┐  │  │
│  │  │              Shared Services Layer                   │  │  │
│  │  │  Auth │ Data │ AI │ Analytics │ Notifications       │  │  │
│  │  └───────────────────┬────────────────────────────────┘  │  │
│  └──────────────────────┼────────────────────────────────────┘  │
└─────────────────────────┼───────────────────────────────────────┘
                          │ HTTPS / WSS
┌─────────────────────────▼───────────────────────────────────────┐
│                      API Layer (Next.js)                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐   │
│  │ /api/    │ │ /api/    │ │ /api/    │ │ /api/            │   │
│  │ auth     │ │ search   │ │ studio   │ │ analytics        │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └───────┬──────────┘   │
│       │            │            │               │               │
│  ┌────▼────────────▼────────────▼───────────────▼───────────┐   │
│  │                   Middleware Layer                         │   │
│  │  Rate Limiting │ Auth Validation │ Input Validation       │   │
│  └──────────────────────┬────────────────────────────────────┘   │
└─────────────────────────┼───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                      External Services                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │Firestore │ │  Redis   │ │  AI APIs │ │  Platform APIs    │  │
│  │(Database)│ │(Upstash) │ │(Claude,  │ │(YouTube, Spotify, │  │
│  │          │ │          │ │ DeepSeek,│ │ X, etc.)          │  │
│  │          │ │          │ │ Tavily)  │ │                   │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                        │
│  │ Firebase │ │ Algolia  │ │ Posthog  │                        │
│  │  Auth    │ │ (Search) │ │(Analytic)│                        │
│  └──────────┘ └──────────┘ └──────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Key Architectural Principles

1. **Module isolation:** Each module (Home, Search, Studio, Library, Calendar, Analytics, Settings) is a self-contained Next.js route group with its own layouts, loading states, and error boundaries.
2. **Server Components first:** Default to React Server Components; use Client Components (`"use client"`) only when interactivity or browser APIs are required.
3. **Edge where possible:** Lightweight API routes (auth validation, redirects, proxies) run on Vercel Edge Runtime. Heavy computation (AI orchestration, analytics aggregation) runs on Node.js serverless functions.
4. **Streaming everything:** AI responses, search results, and analytics data stream to the client via Server-Sent Events (SSE) or React Suspense boundaries.
5. **Progressive enhancement:** The app works without JavaScript for read-only views (Server Components). Interactive features gracefully degrade with loading states.

---

## 2. Tech Stack Decisions

### 2.1 Retained from Current Stack

| Technology | Current Use | Home Platform Use |
|---|---|---|
| Next.js 14 (App Router) | Core framework | Core framework (upgrade to 15 when stable) |
| React 18 | UI library | UI library (upgrade to 19 for Server Components improvements) |
| TypeScript 5 | Type safety | Type safety — strict mode enabled |
| TailwindCSS 3.4 | Styling | Styling — with design token layer |
| Framer Motion | Animations | Animations — behind `prefers-reduced-motion` guard |
| Firebase Auth | Authentication | Authentication (evaluate migration in Phase 4) |
| Tavily API | Web search | Web search (YapSearch module) |
| Vercel AI SDK | AI streaming | AI streaming (all modules) |

### 2.2 New Additions

| Technology | Purpose | Rationale |
|---|---|---|
| **Firestore** | Primary database | Replaces Realtime Database. Better querying, offline support, stronger consistency guarantees. |
| **Upstash Redis** | Rate limiting, caching, real-time counters | Serverless Redis compatible with Vercel Edge Runtime. |
| **Tiptap** | Rich text editor (Studio) | ProseMirror-based; extensible; Yjs integration for collaboration; active community. |
| **Yjs + Hocuspocus** | Real-time collaboration (Phase 4) | CRDT-based; proven at scale; Hocuspocus handles WebSocket infrastructure. |
| **Algolia** | Full-text search | Sub-50ms search across Library items; typo tolerance; faceted filtering. |
| **Zod** | Runtime schema validation | Validates all API inputs and Firestore documents; integrates with TypeScript types. |
| **Posthog** | Product analytics | Open-source; event tracking + session replay + feature flags. |
| **Sentry** | Error tracking | Automatic error capture; performance monitoring; source maps. |
| **date-fns** (retained) | Date utilities | Already in stack; tree-shakeable. |
| **React Query (TanStack Query)** | Server state management | Caching, background refetching, optimistic updates, pagination. |
| **Zustand** | Client state management | Lightweight global store for UI state (sidebar, modals, theme). |

### 2.3 Removed / Replaced

| Technology | Reason |
|---|---|
| Firebase Realtime Database | Replaced by Firestore (better querying, offline support) |
| Deepgram SDK | Not needed in Phase 1; re-add when voice features are scoped |
| Replicate SDK | Not needed in Phase 1; re-add when image generation is scoped |
| OpenAI SDK | Consolidate on Anthropic Claude + DeepSeek for consistency |

---

## 3. Project Structure

```
yapsearch/
├── docs/
│   ├── PRD-home-platform.md
│   └── SPEC-home-platform.md
│
├── src/
│   ├── app/
│   │   ├── layout.tsx                    # Root layout: providers, sidebar, global styles
│   │   ├── page.tsx                      # Home Dashboard (/)
│   │   ├── loading.tsx                   # Global loading skeleton
│   │   ├── error.tsx                     # Global error boundary
│   │   ├── not-found.tsx                 # 404 page
│   │   │
│   │   ├── (auth)/                       # Auth route group (no sidebar)
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   └── layout.tsx
│   │   │
│   │   ├── search/                       # YapSearch module
│   │   │   ├── page.tsx                  # New search
│   │   │   ├── [id]/page.tsx             # Saved session
│   │   │   └── layout.tsx
│   │   │
│   │   ├── studio/                       # Studio module
│   │   │   ├── page.tsx                  # Studio home / recent drafts
│   │   │   ├── new/page.tsx              # Template picker → new document
│   │   │   ├── [id]/page.tsx             # Document editor
│   │   │   └── layout.tsx
│   │   │
│   │   ├── library/                      # Library module
│   │   │   ├── page.tsx                  # All items
│   │   │   ├── [type]/page.tsx           # Filtered by type (research|drafts|media)
│   │   │   └── layout.tsx
│   │   │
│   │   ├── calendar/                     # Calendar module
│   │   │   ├── page.tsx                  # Calendar views
│   │   │   └── layout.tsx
│   │   │
│   │   ├── analytics/                    # Analytics module
│   │   │   ├── page.tsx                  # Overview dashboard
│   │   │   ├── [platform]/page.tsx       # Platform-specific view
│   │   │   └── layout.tsx
│   │   │
│   │   ├── settings/                     # Settings module
│   │   │   ├── page.tsx                  # Account settings
│   │   │   ├── integrations/page.tsx
│   │   │   ├── team/page.tsx
│   │   │   ├── notifications/page.tsx
│   │   │   ├── appearance/page.tsx
│   │   │   └── layout.tsx               # Settings sidebar navigation
│   │   │
│   │   └── api/
│   │       ├── auth/
│   │       │   └── [...nextauth]/route.ts   # (if migrating from Firebase Auth)
│   │       ├── search/
│   │       │   ├── route.ts                 # Tavily search proxy
│   │       │   └── sessions/
│   │       │       ├── route.ts             # CRUD for research sessions
│   │       │       └── [id]/route.ts
│   │       ├── chat/
│   │       │   └── route.ts                 # AI chat (DeepSeek / Claude)
│   │       ├── studio/
│   │       │   ├── documents/
│   │       │   │   ├── route.ts             # CRUD for documents
│   │       │   │   └── [id]/
│   │       │   │       ├── route.ts
│   │       │   │       └── versions/route.ts
│   │       │   └── ai/
│   │       │       ├── complete/route.ts    # Inline completions
│   │       │       └── transform/route.ts   # Text transformations
│   │       ├── library/
│   │       │   ├── route.ts                 # List / search items
│   │       │   └── [id]/route.ts            # Item CRUD
│   │       ├── calendar/
│   │       │   ├── events/
│   │       │   │   ├── route.ts
│   │       │   │   └── [id]/route.ts
│   │       │   └── sync/route.ts            # Platform calendar sync
│   │       ├── analytics/
│   │       │   ├── overview/route.ts
│   │       │   ├── [platform]/route.ts
│   │       │   └── insights/route.ts        # AI-generated insights
│   │       ├── integrations/
│   │       │   ├── connect/route.ts         # OAuth initiation
│   │       │   ├── callback/route.ts        # OAuth callback
│   │       │   └── [platform]/route.ts      # Platform-specific data
│   │       └── notifications/
│   │           └── route.ts
│   │
│   ├── components/
│   │   ├── ui/                              # Design system primitives
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── card.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── avatar.tsx
│   │   │   ├── command.tsx                  # Command palette (cmdk)
│   │   │   └── ...
│   │   │
│   │   ├── layout/                          # App shell components
│   │   │   ├── sidebar.tsx
│   │   │   ├── sidebar-nav-item.tsx
│   │   │   ├── top-bar.tsx
│   │   │   ├── command-palette.tsx
│   │   │   ├── notification-bell.tsx
│   │   │   └── user-menu.tsx
│   │   │
│   │   ├── home/                            # Dashboard widgets
│   │   │   ├── continue-working.tsx
│   │   │   ├── upcoming-events.tsx
│   │   │   ├── quick-actions.tsx
│   │   │   ├── performance-snapshot.tsx
│   │   │   └── ai-insights.tsx
│   │   │
│   │   ├── search/                          # YapSearch components
│   │   │   ├── search-input.tsx
│   │   │   ├── search-results.tsx
│   │   │   ├── result-card.tsx
│   │   │   ├── ai-analysis.tsx
│   │   │   ├── reasoning-viewer.tsx
│   │   │   ├── source-manager.tsx
│   │   │   ├── session-timeline.tsx
│   │   │   └── send-to-studio-button.tsx
│   │   │
│   │   ├── studio/                          # Studio components
│   │   │   ├── editor.tsx                   # Tiptap editor wrapper
│   │   │   ├── toolbar.tsx                  # Formatting toolbar
│   │   │   ├── template-picker.tsx
│   │   │   ├── ai-sidebar.tsx               # AI chat sidebar
│   │   │   ├── version-history.tsx
│   │   │   ├── word-count-bar.tsx
│   │   │   └── collaborator-cursors.tsx     # Phase 4
│   │   │
│   │   ├── library/                         # Library components
│   │   │   ├── item-grid.tsx
│   │   │   ├── item-list.tsx
│   │   │   ├── item-card.tsx
│   │   │   ├── filter-bar.tsx
│   │   │   ├── folder-tree.tsx
│   │   │   └── bulk-actions-bar.tsx
│   │   │
│   │   ├── calendar/                        # Calendar components
│   │   │   ├── month-view.tsx
│   │   │   ├── week-view.tsx
│   │   │   ├── list-view.tsx
│   │   │   ├── event-card.tsx
│   │   │   ├── event-form.tsx
│   │   │   └── calendar-header.tsx
│   │   │
│   │   ├── analytics/                       # Analytics components
│   │   │   ├── kpi-card.tsx
│   │   │   ├── chart-line.tsx
│   │   │   ├── chart-bar.tsx
│   │   │   ├── top-content-table.tsx
│   │   │   ├── audience-demographics.tsx
│   │   │   └── platform-selector.tsx
│   │   │
│   │   └── shared/                          # Cross-module components
│   │       ├── empty-state.tsx
│   │       ├── error-state.tsx
│   │       ├── loading-spinner.tsx
│   │       ├── markdown-renderer.tsx
│   │       ├── file-upload.tsx
│   │       └── platform-icon.tsx
│   │
│   ├── lib/
│   │   ├── db/                              # Firestore data access layer
│   │   │   ├── client.ts                    # Firestore client initialization
│   │   │   ├── documents.ts                 # Document CRUD operations
│   │   │   ├── research-sessions.ts         # Research session CRUD
│   │   │   ├── calendar-events.ts           # Calendar event CRUD
│   │   │   ├── library-items.ts             # Library item CRUD
│   │   │   ├── user-preferences.ts          # User settings CRUD
│   │   │   ├── integrations.ts              # Integration tokens CRUD
│   │   │   └── notifications.ts             # Notification CRUD
│   │   │
│   │   ├── ai/                              # AI service abstractions
│   │   │   ├── client.ts                    # Unified AI client factory
│   │   │   ├── research.ts                  # YapSearch AI orchestration
│   │   │   ├── writing.ts                   # Studio AI (completions, transforms)
│   │   │   ├── insights.ts                  # Analytics AI insights generation
│   │   │   ├── prompts/                     # Prompt templates
│   │   │   │   ├── research-analysis.ts
│   │   │   │   ├── writing-completion.ts
│   │   │   │   ├── writing-transform.ts
│   │   │   │   ├── fact-check.ts
│   │   │   │   └── analytics-insight.ts
│   │   │   └── schemas/                     # Zod schemas for structured AI output
│   │   │       ├── insight.ts
│   │   │       └── fact-check-result.ts
│   │   │
│   │   ├── integrations/                    # Platform adapter layer
│   │   │   ├── types.ts                     # Common interface for all platforms
│   │   │   ├── youtube.ts
│   │   │   ├── spotify.ts
│   │   │   ├── twitter.ts
│   │   │   ├── instagram.ts
│   │   │   ├── tiktok.ts
│   │   │   ├── newsletter/
│   │   │   │   ├── beehiiv.ts
│   │   │   │   ├── convertkit.ts
│   │   │   │   └── substack.ts
│   │   │   └── adapter.ts                   # Factory function returning correct adapter
│   │   │
│   │   ├── auth/                            # Authentication utilities
│   │   │   ├── context.tsx                  # AuthContext provider
│   │   │   ├── hooks.ts                     # useAuth, useRequireAuth
│   │   │   ├── middleware.ts                # API route auth middleware
│   │   │   └── rbac.ts                      # Role-based access control checks
│   │   │
│   │   ├── hooks/                           # Shared React hooks
│   │   │   ├── use-debounce.ts
│   │   │   ├── use-local-storage.ts
│   │   │   ├── use-keyboard-shortcut.ts
│   │   │   ├── use-media-query.ts
│   │   │   └── use-intersection-observer.ts
│   │   │
│   │   ├── stores/                          # Zustand stores
│   │   │   ├── ui-store.ts                  # Sidebar state, modals, theme
│   │   │   ├── command-palette-store.ts
│   │   │   └── notification-store.ts
│   │   │
│   │   ├── utils/                           # Pure utility functions
│   │   │   ├── cn.ts                        # Tailwind class merge (clsx + tailwind-merge)
│   │   │   ├── format-date.ts
│   │   │   ├── format-number.ts
│   │   │   ├── reading-time.ts
│   │   │   ├── slugify.ts
│   │   │   └── constants.ts
│   │   │
│   │   └── validators/                      # Zod schemas for API inputs
│   │       ├── search.ts
│   │       ├── document.ts
│   │       ├── calendar-event.ts
│   │       ├── library-item.ts
│   │       └── user-preferences.ts
│   │
│   └── styles/
│       ├── globals.css                      # Tailwind base + design tokens
│       └── editor.css                       # Tiptap editor styles
│
├── public/
│   ├── icons/                               # Platform icons (SVG)
│   ├── images/                              # Static images
│   └── manifest.json                        # PWA manifest
│
├── tests/
│   ├── unit/                                # Vitest unit tests
│   ├── integration/                         # API route integration tests
│   └── e2e/                                 # Playwright E2E tests
│
├── .env.example                             # Required environment variables
├── .env.local                               # Local overrides (gitignored)
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
└── package.json
```

---

## 4. Data Models

All models are stored in Firestore. Each model includes standard metadata fields.

### 4.1 Base Fields (all collections)

```typescript
interface BaseDocument {
  id: string;                  // Firestore auto-generated
  createdAt: Timestamp;
  updatedAt: Timestamp;
  createdBy: string;           // User ID
  workspaceId: string;         // Workspace ID (for multi-tenancy)
}
```

### 4.2 User

**Collection:** `users`

```typescript
interface User extends BaseDocument {
  email: string;
  displayName: string;
  avatarUrl: string | null;
  timezone: string;                // IANA timezone (e.g., "America/New_York")
  locale: string;                  // BCP 47 (e.g., "en-US")
  plan: "free" | "pro" | "team";
  onboardingCompleted: boolean;
  contentTypes: ContentType[];     // Selected during onboarding
  preferences: UserPreferences;
}

interface UserPreferences {
  theme: "system" | "light" | "dark";
  sidebarDensity: "comfortable" | "compact";
  dashboardWidgets: DashboardWidgetConfig[];
  notificationSettings: NotificationSettings;
  pinnedMetrics: string[];         // Metric IDs for Performance Snapshot
}

type ContentType = "podcast" | "youtube" | "newsletter" | "short_form" | "blog";

interface DashboardWidgetConfig {
  widgetId: string;
  visible: boolean;
  order: number;
}

interface NotificationSettings {
  inApp: Record<NotificationType, boolean>;
  email: Record<NotificationType, boolean>;
  emailDigest: "instant" | "daily" | "weekly";
}

type NotificationType =
  | "calendar_reminder"
  | "collaboration_mention"
  | "analytics_alert"
  | "system_announcement";
```

### 4.3 Workspace

**Collection:** `workspaces`

```typescript
interface Workspace extends BaseDocument {
  name: string;
  ownerId: string;
  members: WorkspaceMember[];
  plan: "free" | "pro" | "team";
  storageUsedBytes: number;
  storageQuotaBytes: number;
}

interface WorkspaceMember {
  userId: string;
  role: "owner" | "admin" | "editor" | "viewer";
  joinedAt: Timestamp;
  invitedBy: string;
}
```

### 4.4 Research Session

**Collection:** `workspaces/{workspaceId}/researchSessions`

```typescript
interface ResearchSession extends BaseDocument {
  title: string;
  status: "active" | "archived";
  turns: ResearchTurn[];
  pinnedSources: Source[];
  dismissedSourceUrls: string[];
  tags: string[];
  folderId: string | null;
}

interface ResearchTurn {
  id: string;
  query: string;
  searchResults: SearchResult[];
  images: SearchImage[];
  tavilyAnswer: string | null;
  aiAnalysis: string;              // Markdown
  aiReasoning: string | null;      // DeepSeek reasoning trace
  model: string;                   // Model used for analysis
  tokenCount: number;
  createdAt: Timestamp;
}

interface SearchResult {
  title: string;
  url: string;
  content: string;
  snippet: string;
  score: number;
  imageUrl: string | null;
  pinned: boolean;
  dismissed: boolean;
  annotation: string | null;       // User annotation
}

interface SearchImage {
  url: string;
  description: string;
}

interface Source {
  title: string;
  url: string;
  snippet: string;
  addedAt: Timestamp;
}
```

### 4.5 Document (Studio)

**Collection:** `workspaces/{workspaceId}/documents`

```typescript
interface Document extends BaseDocument {
  title: string;
  content: string;                 // Tiptap JSON (serialized)
  contentText: string;             // Plain text extraction (for search indexing)
  templateType: TemplateType | null;
  status: "draft" | "review" | "final";
  wordCount: number;
  linkedResearchId: string | null; // Research session this was created from
  tags: string[];
  folderId: string | null;
  collaborators: DocumentCollaborator[];
  lastEditedBy: string;            // User ID
}

type TemplateType =
  | "podcast_script"
  | "youtube_script"
  | "newsletter"
  | "blog_post"
  | "short_form_script"
  | "blank"
  | "custom";

interface DocumentCollaborator {
  userId: string;
  permission: "editor" | "commenter" | "viewer";
  addedAt: Timestamp;
}
```

### 4.6 Document Version

**Subcollection:** `workspaces/{workspaceId}/documents/{documentId}/versions`

```typescript
interface DocumentVersion extends BaseDocument {
  content: string;                 // Tiptap JSON snapshot
  wordCount: number;
  versionNumber: number;           // Auto-incrementing
  type: "auto" | "manual";        // Auto = 5-minute interval, Manual = user-triggered
  label: string | null;           // User-provided label for manual saves
}
```

### 4.7 Calendar Event

**Collection:** `workspaces/{workspaceId}/calendarEvents`

```typescript
interface CalendarEvent extends BaseDocument {
  title: string;
  type: EventType;
  platform: Platform | null;
  scheduledAt: Timestamp;
  endAt: Timestamp | null;         // For time-range events (recording sessions)
  linkedDocumentId: string | null;
  linkedResearchId: string | null;
  status: EventStatus;
  notes: string;
  recurrence: RecurrenceRule | null;
  reminders: Reminder[];
  externalId: string | null;       // ID from synced platform
  externalUrl: string | null;      // URL to platform event
}

type EventType = "publish" | "record" | "edit" | "review" | "live" | "custom";

type Platform =
  | "youtube"
  | "spotify"
  | "apple_podcasts"
  | "twitter"
  | "instagram"
  | "tiktok"
  | "newsletter"
  | "blog"
  | "custom";

type EventStatus = "planned" | "in_progress" | "ready" | "published";

interface RecurrenceRule {
  frequency: "daily" | "weekly" | "biweekly" | "monthly";
  daysOfWeek?: number[];           // 0 = Sunday, 6 = Saturday
  endDate?: Timestamp;
  count?: number;                  // Max occurrences
}

interface Reminder {
  type: "in_app" | "email";
  minutesBefore: number;
}
```

### 4.8 Integration

**Subcollection:** `users/{userId}/integrations`

```typescript
interface Integration extends BaseDocument {
  platform: Platform;
  status: "active" | "error" | "expired";
  accessToken: string;             // Encrypted at rest
  refreshToken: string;            // Encrypted at rest
  tokenExpiresAt: Timestamp;
  scopes: string[];
  externalUserId: string;          // Platform user ID
  externalUsername: string;        // Platform username/channel name
  lastSyncAt: Timestamp | null;
  syncError: string | null;
}
```

### 4.9 Notification

**Collection:** `users/{userId}/notifications`

```typescript
interface Notification extends BaseDocument {
  type: NotificationType;
  title: string;
  body: string;
  read: boolean;
  actionUrl: string | null;        // Deep link within app
  metadata: Record<string, string>;
}
```

### 4.10 Analytics Cache

**Collection:** `workspaces/{workspaceId}/analyticsCache`

```typescript
interface AnalyticsCache extends BaseDocument {
  platform: Platform;
  dateRange: { start: Timestamp; end: Timestamp };
  metrics: Record<string, number>;
  timeSeries: TimeSeriesPoint[];
  topContent: TopContentItem[];
  audience: AudienceData | null;
  fetchedAt: Timestamp;
  ttlSeconds: number;
}

interface TimeSeriesPoint {
  date: string;                    // ISO date string
  values: Record<string, number>;  // metric_name → value
}

interface TopContentItem {
  externalId: string;
  title: string;
  url: string;
  metrics: Record<string, number>;
  publishedAt: Timestamp;
}

interface AudienceData {
  demographics: { label: string; percentage: number }[];
  geography: { country: string; percentage: number }[];
  devices: { device: string; percentage: number }[];
}
```

### 4.11 AI Insight

**Collection:** `workspaces/{workspaceId}/aiInsights`

```typescript
interface AIInsight extends BaseDocument {
  type: "trend_alert" | "content_suggestion" | "scheduling_recommendation" | "audience_insight";
  title: string;
  body: string;                    // Markdown
  actionUrl: string | null;
  relevanceScore: number;          // 0–1, used for ranking
  generatedBy: string;             // Model ID
  expiresAt: Timestamp;            // Auto-delete after this date
  dismissed: boolean;
}
```

### 4.12 Firestore Indexes

```
// Research Sessions
workspaces/{wId}/researchSessions: (createdBy ASC, updatedAt DESC)
workspaces/{wId}/researchSessions: (status ASC, updatedAt DESC)
workspaces/{wId}/researchSessions: (tags ARRAY_CONTAINS, updatedAt DESC)

// Documents
workspaces/{wId}/documents: (createdBy ASC, updatedAt DESC)
workspaces/{wId}/documents: (status ASC, updatedAt DESC)
workspaces/{wId}/documents: (templateType ASC, updatedAt DESC)
workspaces/{wId}/documents: (folderId ASC, updatedAt DESC)

// Calendar Events
workspaces/{wId}/calendarEvents: (scheduledAt ASC)
workspaces/{wId}/calendarEvents: (platform ASC, scheduledAt ASC)
workspaces/{wId}/calendarEvents: (status ASC, scheduledAt ASC)

// Notifications
users/{uId}/notifications: (read ASC, createdAt DESC)

// Analytics Cache
workspaces/{wId}/analyticsCache: (platform ASC, fetchedAt DESC)

// AI Insights
workspaces/{wId}/aiInsights: (dismissed ASC, relevanceScore DESC)
workspaces/{wId}/aiInsights: (expiresAt ASC)
```

---

## 5. API Design

All API routes follow REST conventions. Request/response bodies are JSON. Errors use a consistent format.

### 5.1 Error Format

```typescript
interface APIError {
  error: {
    code: string;           // Machine-readable (e.g., "DOCUMENT_NOT_FOUND")
    message: string;        // Human-readable
    details?: unknown;      // Optional validation errors, etc.
  };
}
```

HTTP status codes: `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`.

### 5.2 Authentication Header

All authenticated routes require:

```
Authorization: Bearer <firebase-id-token>
```

The middleware extracts the user from the token and attaches it to the request context.

### 5.3 Endpoint Reference

#### Research Sessions

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/search/sessions` | List sessions (paginated, filtered) |
| `POST` | `/api/search/sessions` | Create a new session |
| `GET` | `/api/search/sessions/:id` | Get session by ID |
| `PATCH` | `/api/search/sessions/:id` | Update session (rename, archive, add tags) |
| `DELETE` | `/api/search/sessions/:id` | Soft-delete session |
| `POST` | `/api/search` | Execute Tavily search (returns results) |
| `POST` | `/api/chat` | Stream AI analysis (SSE) |

#### Documents

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/studio/documents` | List documents (paginated, filtered) |
| `POST` | `/api/studio/documents` | Create document (from template or research) |
| `GET` | `/api/studio/documents/:id` | Get document by ID |
| `PATCH` | `/api/studio/documents/:id` | Update document (content, title, status, tags) |
| `DELETE` | `/api/studio/documents/:id` | Soft-delete document |
| `GET` | `/api/studio/documents/:id/versions` | List version history |
| `POST` | `/api/studio/documents/:id/versions` | Create manual version snapshot |
| `POST` | `/api/studio/ai/complete` | AI inline completion (SSE) |
| `POST` | `/api/studio/ai/transform` | AI text transformation (SSE) |

#### Calendar

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/calendar/events` | List events (date range filter required) |
| `POST` | `/api/calendar/events` | Create event |
| `GET` | `/api/calendar/events/:id` | Get event by ID |
| `PATCH` | `/api/calendar/events/:id` | Update event |
| `DELETE` | `/api/calendar/events/:id` | Delete event |
| `POST` | `/api/calendar/sync` | Trigger platform sync |

#### Analytics

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/analytics/overview` | Aggregated cross-platform metrics |
| `GET` | `/api/analytics/:platform` | Platform-specific metrics |
| `GET` | `/api/analytics/insights` | AI-generated insights |
| `POST` | `/api/analytics/insights/refresh` | Regenerate insights on-demand |
| `POST` | `/api/analytics/query` | Natural language analytics query (SSE) |

#### Integrations

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/integrations` | List user's connected integrations |
| `POST` | `/api/integrations/connect` | Initiate OAuth flow (returns redirect URL) |
| `GET` | `/api/integrations/callback` | OAuth callback handler |
| `DELETE` | `/api/integrations/:platform` | Disconnect integration |
| `POST` | `/api/integrations/:platform/sync` | Manual sync trigger |

#### Library

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/library` | List all items (paginated, filtered, sorted) |
| `POST` | `/api/library/folders` | Create folder |
| `PATCH` | `/api/library/items/:id/move` | Move item to folder |
| `POST` | `/api/library/items/bulk` | Bulk action (move, tag, delete) |
| `GET` | `/api/library/search` | Full-text search via Algolia |

#### Notifications

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/notifications` | List notifications (paginated) |
| `PATCH` | `/api/notifications/:id/read` | Mark as read |
| `POST` | `/api/notifications/read-all` | Mark all as read |

### 5.4 Pagination

All list endpoints support cursor-based pagination:

```
GET /api/library?limit=20&cursor=abc123&sortBy=updatedAt&sortOrder=desc
```

Response includes:

```json
{
  "data": [...],
  "pagination": {
    "cursor": "def456",
    "hasMore": true
  }
}
```

### 5.5 Rate Limiting

Implemented via Upstash Redis with sliding window:

| Plan | Limit | Window |
|---|---|---|
| Free | 100 requests | 1 minute |
| Pro | 500 requests | 1 minute |
| Team | 2000 requests | 1 minute |

AI endpoints have separate, stricter limits:

| Plan | AI Requests | Window |
|---|---|---|
| Free | 20 | 1 hour |
| Pro | 200 | 1 hour |
| Team | 1000 | 1 hour |

Rate limit headers returned on every response:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1709000000
```

---

## 6. Authentication & Authorization

### 6.1 Auth Flow

```
User → Firebase Auth (Google/GitHub/Email) → ID Token
     → Sent as Bearer token on every API request
     → Middleware verifies token with Firebase Admin SDK
     → Extracts userId, attaches to request context
     → RBAC check: userId + workspaceId → role → allowed actions
```

### 6.2 RBAC Matrix

| Action | Owner | Admin | Editor | Viewer |
|---|---|---|---|---|
| Read workspace data | Y | Y | Y | Y |
| Create/edit documents | Y | Y | Y | N |
| Delete documents | Y | Y | N | N |
| Manage integrations | Y | Y | N | N |
| Manage members | Y | Y | N | N |
| Change workspace settings | Y | Y | N | N |
| Delete workspace | Y | N | N | N |
| Billing | Y | N | N | N |

### 6.3 API Route Middleware Chain

```typescript
// Middleware applied to all /api/* routes (except /api/auth/*)

export async function middleware(request: NextRequest) {
  // 1. Rate limiting (Upstash Redis)
  const rateLimitResult = await rateLimit(request);
  if (!rateLimitResult.success) {
    return NextResponse.json(
      { error: { code: "RATE_LIMITED", message: "Too many requests" } },
      { status: 429, headers: rateLimitHeaders(rateLimitResult) }
    );
  }

  // 2. Auth validation
  const token = request.headers.get("Authorization")?.replace("Bearer ", "");
  if (!token) {
    return NextResponse.json(
      { error: { code: "UNAUTHORIZED", message: "Missing auth token" } },
      { status: 401 }
    );
  }

  const user = await verifyFirebaseToken(token);
  if (!user) {
    return NextResponse.json(
      { error: { code: "UNAUTHORIZED", message: "Invalid auth token" } },
      { status: 401 }
    );
  }

  // 3. Attach user to request headers (for downstream route handlers)
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-user-id", user.uid);
  requestHeaders.set("x-user-email", user.email ?? "");

  return NextResponse.next({ request: { headers: requestHeaders } });
}

export const config = {
  matcher: "/api/((?!auth).*)",
};
```

---

## 7. State Management

### 7.1 Strategy Overview

| State Type | Solution | Example |
|---|---|---|
| **Server state** (remote data) | TanStack Query | Research sessions, documents, calendar events, analytics |
| **Client state** (UI) | Zustand | Sidebar open/closed, active modal, theme |
| **Form state** | React Hook Form + Zod | Settings forms, event creation, document metadata |
| **URL state** | Next.js searchParams | Filters, sort order, active tab, pagination cursor |
| **Editor state** | Tiptap (ProseMirror) | Document content in Studio |

### 7.2 TanStack Query Configuration

```typescript
// lib/query-client.ts

import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,        // 1 minute
      gcTime: 5 * 60 * 1000,       // 5 minutes
      retry: 2,
      refetchOnWindowFocus: true,
    },
    mutations: {
      retry: 0,
    },
  },
});
```

### 7.3 Query Key Convention

```typescript
// All query keys follow a hierarchical structure:
const queryKeys = {
  researchSessions: {
    all: ["research-sessions"] as const,
    list: (filters: SessionFilters) => ["research-sessions", "list", filters] as const,
    detail: (id: string) => ["research-sessions", "detail", id] as const,
  },
  documents: {
    all: ["documents"] as const,
    list: (filters: DocumentFilters) => ["documents", "list", filters] as const,
    detail: (id: string) => ["documents", "detail", id] as const,
    versions: (id: string) => ["documents", "detail", id, "versions"] as const,
  },
  calendarEvents: {
    all: ["calendar-events"] as const,
    range: (start: string, end: string) => ["calendar-events", "range", start, end] as const,
    detail: (id: string) => ["calendar-events", "detail", id] as const,
  },
  analytics: {
    overview: (dateRange: string) => ["analytics", "overview", dateRange] as const,
    platform: (platform: string, dateRange: string) => ["analytics", platform, dateRange] as const,
    insights: ["analytics", "insights"] as const,
  },
  notifications: {
    all: ["notifications"] as const,
    unreadCount: ["notifications", "unread-count"] as const,
  },
};
```

### 7.4 Zustand UI Store

```typescript
// lib/stores/ui-store.ts

import { create } from "zustand";
import { persist } from "zustand/middleware";

interface UIState {
  sidebarOpen: boolean;
  sidebarCollapsed: boolean;       // Collapsed = icons only
  theme: "system" | "light" | "dark";
  commandPaletteOpen: boolean;
  activeModal: string | null;

  toggleSidebar: () => void;
  toggleSidebarCollapsed: () => void;
  setTheme: (theme: UIState["theme"]) => void;
  openCommandPalette: () => void;
  closeCommandPalette: () => void;
  openModal: (modalId: string) => void;
  closeModal: () => void;
}

export const useUIStore = create<UIState>()(
  persist(
    (set) => ({
      sidebarOpen: true,
      sidebarCollapsed: false,
      theme: "system",
      commandPaletteOpen: false,
      activeModal: null,

      toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
      toggleSidebarCollapsed: () => set((s) => ({ sidebarCollapsed: !s.sidebarCollapsed })),
      setTheme: (theme) => set({ theme }),
      openCommandPalette: () => set({ commandPaletteOpen: true }),
      closeCommandPalette: () => set({ commandPaletteOpen: false }),
      openModal: (modalId) => set({ activeModal: modalId }),
      closeModal: () => set({ activeModal: null }),
    }),
    {
      name: "yapthread-ui",
      partialize: (state) => ({
        sidebarCollapsed: state.sidebarCollapsed,
        theme: state.theme,
      }),
    }
  )
);
```

---

## 8. AI Integration Architecture

### 8.1 Model Selection Strategy

| Use Case | Model | Rationale | Max Tokens | Latency Target |
|---|---|---|---|---|
| **Research analysis** | DeepSeek Reasoner | Best reasoning quality for research synthesis | 8,192 | < 3s first token |
| **Deep research** | Claude claude-opus-4-6 | Most capable for complex, multi-source analysis | 8,192 | < 3s first token |
| **Writing completions** | Claude claude-haiku-4-5 | Fast, cheap, good enough for autocomplete | 256 | < 500ms first token |
| **Text transformations** | Claude claude-sonnet-4-6 | Good balance of quality and speed for rewrites | 2,048 | < 1s first token |
| **Fact checking** | Claude claude-sonnet-4-6 + Tavily | Cross-references claims against search results | 4,096 | < 2s first token |
| **Analytics insights** | Claude claude-sonnet-4-6 | Structured output with JSON schema enforcement | 2,048 | N/A (batch job) |
| **NL analytics query** | Claude claude-sonnet-4-6 | Interprets user question → query → response | 4,096 | < 2s first token |

### 8.2 AI Client Factory

```typescript
// lib/ai/client.ts

import Anthropic from "@anthropic-ai/sdk";
import { createOpenAI } from "@ai-sdk/openai";
import { streamText } from "ai";

type AIProvider = "anthropic" | "deepseek";

interface AIConfig {
  provider: AIProvider;
  model: string;
  maxTokens: number;
  temperature?: number;
  systemPrompt?: string;
}

const providers = {
  anthropic: () =>
    new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY }),
  deepseek: () =>
    createOpenAI({
      baseURL: "https://api.deepseek.com",
      apiKey: process.env.DEEPSEEK_API_KEY,
    }),
};

export function createAIStream(config: AIConfig, messages: Message[]) {
  if (config.provider === "anthropic") {
    return streamText({
      model: anthropic(config.model),
      messages,
      maxTokens: config.maxTokens,
      temperature: config.temperature ?? 0.7,
      system: config.systemPrompt,
    });
  }

  if (config.provider === "deepseek") {
    return streamText({
      model: providers.deepseek()(config.model),
      messages,
      maxTokens: config.maxTokens,
      temperature: config.temperature ?? 0.7,
      system: config.systemPrompt,
    });
  }

  throw new Error(`Unknown provider: ${config.provider}`);
}
```

### 8.3 Prompt Management

All prompts are stored in `lib/ai/prompts/` as TypeScript template functions:

```typescript
// lib/ai/prompts/research-analysis.ts

export function buildResearchAnalysisPrompt(params: {
  query: string;
  searchResults: SearchResult[];
  tavilyAnswer: string | null;
  previousTurns: ResearchTurn[];
}): string {
  return `You are a research assistant for content creators.

## Context
The user is researching: "${params.query}"

## Search Results
${params.searchResults
  .filter((r) => !r.dismissed)
  .map((r, i) => `[${i + 1}] ${r.title}\nURL: ${r.url}\n${r.content}`)
  .join("\n\n")}

${params.tavilyAnswer ? `## Quick Answer\n${params.tavilyAnswer}` : ""}

${
  params.previousTurns.length > 0
    ? `## Previous Research in This Session\n${params.previousTurns
        .map((t) => `Q: ${t.query}\nA: ${t.aiAnalysis.slice(0, 500)}...`)
        .join("\n\n")}`
    : ""
}

## Instructions
1. Synthesize the search results into a comprehensive, well-structured analysis.
2. Cite sources using [1], [2], etc. matching the search result numbers.
3. Highlight key facts, statistics, and quotes.
4. Note any contradictions between sources.
5. End with a "Sources" table listing all cited URLs.
6. Write in a style suitable for a content creator who will use this as research material.`;
}
```

### 8.4 Token Budget & Cost Control

```typescript
// lib/ai/budget.ts

interface TokenBudget {
  dailyLimit: number;
  hourlyLimit: number;
  perRequestMax: number;
}

const TOKEN_BUDGETS: Record<string, TokenBudget> = {
  free: { dailyLimit: 50_000, hourlyLimit: 10_000, perRequestMax: 4_096 },
  pro: { dailyLimit: 500_000, hourlyLimit: 100_000, perRequestMax: 8_192 },
  team: { dailyLimit: 2_000_000, hourlyLimit: 500_000, perRequestMax: 8_192 },
};

export async function checkTokenBudget(
  userId: string,
  plan: string,
  estimatedTokens: number
): Promise<{ allowed: boolean; remaining: number }> {
  const budget = TOKEN_BUDGETS[plan];
  const usage = await getTokenUsage(userId); // Redis counter

  if (usage.daily + estimatedTokens > budget.dailyLimit) {
    return { allowed: false, remaining: budget.dailyLimit - usage.daily };
  }
  if (usage.hourly + estimatedTokens > budget.hourlyLimit) {
    return { allowed: false, remaining: budget.hourlyLimit - usage.hourly };
  }

  return { allowed: true, remaining: budget.dailyLimit - usage.daily };
}
```

---

## 9. Real-Time & Collaboration

### 9.1 Real-Time Updates (Phase 1–3)

For features that need real-time updates before full collaboration is implemented:

| Feature | Mechanism | Detail |
|---|---|---|
| **Notifications** | Firestore `onSnapshot` | Client subscribes to `users/{uid}/notifications` with `read == false` filter |
| **Calendar sync status** | Firestore `onSnapshot` | Listen to integration document for `lastSyncAt` changes |
| **Dashboard refresh** | TanStack Query `refetchInterval` | Polling every 60 seconds for performance data |

### 9.2 Collaborative Editing (Phase 4)

```
┌──────────┐    WebSocket    ┌─────────────┐    Persistence    ┌───────────┐
│  Client   │◄──────────────►│ Hocuspocus  │◄────────────────►│ Firestore │
│  (Tiptap  │                │  Server     │                   │           │
│   + Yjs)  │                │             │                   │           │
│           │                │  - Auth     │                   │           │
│           │                │  - Rooms    │                   │           │
│           │                │  - Presence │                   │           │
└──────────┘                 └─────────────┘                   └───────────┘
     │                             │
     │    Awareness Protocol       │
     │  (cursors, selections,      │
     │   user names, colors)       │
     │◄────────────────────────────│
```

**Hocuspocus Configuration:**

```typescript
// server/hocuspocus.ts (separate Node.js process)

import { Server } from "@hocuspocus/server";
import { Database } from "@hocuspocus/extension-database";
import { Logger } from "@hocuspocus/extension-logger";

const server = Server.configure({
  port: 8080,

  async onAuthenticate({ token, documentName }) {
    // Verify Firebase token
    const user = await verifyFirebaseToken(token);
    if (!user) throw new Error("Unauthorized");

    // Check document access
    const [workspaceId, documentId] = documentName.split("/");
    const hasAccess = await checkDocumentAccess(user.uid, workspaceId, documentId);
    if (!hasAccess) throw new Error("Forbidden");

    return { user: { id: user.uid, name: user.displayName } };
  },

  extensions: [
    new Database({
      fetch: async ({ documentName }) => {
        // Load Yjs document from Firestore
        const [workspaceId, documentId] = documentName.split("/");
        const doc = await getDocument(workspaceId, documentId);
        return doc?.yjsState ?? null; // Uint8Array
      },
      store: async ({ documentName, state }) => {
        // Persist Yjs document to Firestore
        const [workspaceId, documentId] = documentName.split("/");
        await updateDocument(workspaceId, documentId, { yjsState: state });
      },
    }),
    new Logger(),
  ],
});

server.listen();
```

---

## 10. Performance Strategy

### 10.1 Code Splitting

Every module is a separate route group, automatically code-split by Next.js App Router:

```typescript
// No manual dynamic imports needed for route-level splitting.
// Next.js automatically splits each route group.

// For heavy components WITHIN a route, use dynamic imports:
import dynamic from "next/dynamic";

const Editor = dynamic(() => import("@/components/studio/editor"), {
  loading: () => <EditorSkeleton />,
  ssr: false, // Tiptap requires browser APIs
});

const MonthView = dynamic(() => import("@/components/calendar/month-view"), {
  loading: () => <CalendarSkeleton />,
});
```

### 10.2 Bundle Budget

CI check via `next-bundle-analyzer` + custom script:

| Chunk | Budget |
|---|---|
| `app/layout` (shell) | < 80KB gzipped |
| `app/page` (home) | < 40KB gzipped |
| `app/search/*` | < 60KB gzipped |
| `app/studio/*` | < 120KB gzipped (Tiptap is heavy) |
| `app/calendar/*` | < 50KB gzipped |
| `app/analytics/*` | < 50KB gzipped |
| **Total initial load** | < 200KB gzipped |

### 10.3 Image Optimization

- All images served via `next/image` with automatic format negotiation (WebP/AVIF).
- Remote image domains allowlisted in `next.config.mjs`.
- Thumbnail generation for Library media items (Cloud Function or Vercel OG).
- Lazy loading for below-fold images.

### 10.4 Caching Strategy

| Layer | What | TTL | Invalidation |
|---|---|---|---|
| **Browser** | Static assets (JS, CSS, fonts) | 1 year (immutable hash) | Deploy |
| **CDN (Vercel)** | Server Component HTML | `s-maxage=60, stale-while-revalidate=300` | Deploy or on-demand revalidation |
| **TanStack Query** | API responses | 60s staleTime | Mutation invalidation |
| **Upstash Redis** | Analytics cache, AI response cache | 15 min – 24 hours (varies) | Manual refresh or TTL expiry |
| **Firestore** | Persistent data | N/A (real-time) | Write operations |
| **Algolia** | Search index | Synced on write | Firestore write triggers |

### 10.5 Prefetching

- Next.js `<Link>` prefetches route data on hover (default behavior).
- Dashboard prefetches the user's most likely next destination (based on usage patterns) via `router.prefetch()`.
- TanStack Query prefetches on hover for list → detail navigation.

---

## 11. Testing Strategy

### 11.1 Test Pyramid

```
          ┌─────────┐
          │  E2E    │  10% — Critical user flows
          │(Playwright)│
         ┌┴─────────┴┐
         │ Integration │  30% — API routes, DB operations
         │  (Vitest)   │
        ┌┴─────────────┴┐
        │    Unit        │  60% — Components, utils, hooks, AI prompts
        │   (Vitest)     │
        └────────────────┘
```

### 11.2 Unit Tests (Vitest + React Testing Library)

**Coverage target:** 80% line coverage for `lib/`, 70% for `components/`.

```typescript
// Example: Testing AI prompt builder
import { describe, it, expect } from "vitest";
import { buildResearchAnalysisPrompt } from "@/lib/ai/prompts/research-analysis";

describe("buildResearchAnalysisPrompt", () => {
  it("includes all non-dismissed search results", () => {
    const prompt = buildResearchAnalysisPrompt({
      query: "AI podcasting tools",
      searchResults: [
        { title: "Tool A", url: "https://a.com", content: "...", dismissed: false },
        { title: "Tool B", url: "https://b.com", content: "...", dismissed: true },
        { title: "Tool C", url: "https://c.com", content: "...", dismissed: false },
      ],
      tavilyAnswer: null,
      previousTurns: [],
    });

    expect(prompt).toContain("Tool A");
    expect(prompt).not.toContain("Tool B"); // Dismissed
    expect(prompt).toContain("Tool C");
  });

  it("includes previous turns for multi-turn research", () => {
    const prompt = buildResearchAnalysisPrompt({
      query: "follow-up question",
      searchResults: [],
      tavilyAnswer: null,
      previousTurns: [
        { query: "original question", aiAnalysis: "Original analysis..." },
      ],
    });

    expect(prompt).toContain("Previous Research");
    expect(prompt).toContain("original question");
  });
});
```

### 11.3 Integration Tests

API route tests using Vitest with mocked Firestore and external APIs:

```typescript
// Example: Testing document creation endpoint
import { describe, it, expect, vi } from "vitest";
import { POST } from "@/app/api/studio/documents/route";

describe("POST /api/studio/documents", () => {
  it("creates a document from a research session", async () => {
    const request = new Request("http://localhost/api/studio/documents", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-user-id": "user-123",
      },
      body: JSON.stringify({
        title: "Episode 47 Script",
        templateType: "podcast_script",
        linkedResearchId: "research-456",
      }),
    });

    const response = await POST(request);
    const data = await response.json();

    expect(response.status).toBe(201);
    expect(data.title).toBe("Episode 47 Script");
    expect(data.linkedResearchId).toBe("research-456");
    expect(data.content).toContain("Cold Open"); // Template structure
  });

  it("returns 400 for invalid input", async () => {
    const request = new Request("http://localhost/api/studio/documents", {
      method: "POST",
      headers: { "Content-Type": "application/json", "x-user-id": "user-123" },
      body: JSON.stringify({ title: "" }), // Empty title
    });

    const response = await POST(request);
    expect(response.status).toBe(400);
  });
});
```

### 11.4 E2E Tests (Playwright)

Critical flows tested end-to-end:

| Test Suite | Flows Covered |
|---|---|
| `auth.spec.ts` | Sign up, sign in, sign out, protected route redirect |
| `search.spec.ts` | Execute search, view results, view analysis, save session, multi-turn |
| `studio.spec.ts` | Create from template, type content, autosave, version history, send from research |
| `library.spec.ts` | Browse items, filter, search, move to folder, bulk delete |
| `calendar.spec.ts` | Create event, drag to reschedule, link draft, view modes |
| `dashboard.spec.ts` | Continue working cards, quick actions, upcoming events |
| `navigation.spec.ts` | Sidebar navigation, command palette, keyboard shortcuts |

### 11.5 CI Pipeline

```yaml
# .github/workflows/ci.yml (simplified)

name: CI
on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run test -- --coverage
      - run: npm run test:integration

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run build
      - run: npm run test:e2e

  bundle-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run build
      - run: node scripts/check-bundle-size.js
```

---

## 12. Infrastructure & Deployment

### 12.1 Environments

| Environment | URL | Branch | Purpose |
|---|---|---|---|
| **Development** | `localhost:3000` | Any | Local development |
| **Preview** | `*.vercel.app` (auto-generated) | PR branches | PR review |
| **Staging** | `staging.yapthread.com` | `staging` | Pre-production testing |
| **Production** | `app.yapthread.com` | `main` | Live users |

### 12.2 Vercel Configuration

```json
// vercel.json
{
  "framework": "nextjs",
  "regions": ["iad1"],
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "X-XSS-Protection", "value": "1; mode=block" },
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
      ]
    }
  ],
  "crons": [
    {
      "path": "/api/analytics/insights/refresh",
      "schedule": "0 6 * * *"
    }
  ]
}
```

### 12.3 Environment Variables

```bash
# .env.example

# Firebase
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
FIREBASE_SERVICE_ACCOUNT_KEY=        # JSON, server-side only

# AI
ANTHROPIC_API_KEY=
DEEPSEEK_API_KEY=
TAVILY_API_KEY=

# Search
ALGOLIA_APP_ID=
ALGOLIA_ADMIN_KEY=                   # Server-side only
NEXT_PUBLIC_ALGOLIA_SEARCH_KEY=      # Public search-only key

# Redis
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=

# Analytics
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=
SENTRY_DSN=
SENTRY_AUTH_TOKEN=                   # For source map upload

# OAuth (Platform Integrations)
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
TWITTER_CLIENT_ID=
TWITTER_CLIENT_SECRET=
INSTAGRAM_CLIENT_ID=
INSTAGRAM_CLIENT_SECRET=
TIKTOK_CLIENT_KEY=
TIKTOK_CLIENT_SECRET=
```

### 12.4 Monitoring & Alerting

| Tool | Purpose | Alert Conditions |
|---|---|---|
| **Sentry** | Error tracking | Error rate > 1% of requests; new unhandled exception |
| **Vercel Analytics** | Web Vitals | LCP > 2.5s, CLS > 0.1, FID > 100ms |
| **Upstash** | Redis health | Memory > 80%, latency > 50ms |
| **Posthog** | Product metrics | DAU drop > 20% day-over-day |
| **Firebase Console** | Auth, Firestore health | Auth errors, Firestore read/write spikes |
| **Vercel Logs** | API errors, latency | p99 latency > 2s, 5xx rate > 0.5% |

---

## 13. Migration Plan

### 13.1 Phase 1 Migration: Current YapSearch → Home Platform

The current codebase lives in `template-2/`. The migration restructures it into the new project structure.

#### Step 1: Scaffold New Structure

```bash
# Create new directory structure alongside existing code
mkdir -p src/app/{search,studio,library,calendar,analytics,settings}
mkdir -p src/app/api/{search,studio,library,calendar,analytics,integrations,notifications}
mkdir -p src/components/{ui,layout,home,search,studio,library,calendar,analytics,shared}
mkdir -p src/lib/{db,ai,integrations,auth,hooks,stores,utils,validators}
mkdir -p tests/{unit,integration,e2e}
```

#### Step 2: Move Existing Code

| Current Location | New Location | Changes |
|---|---|---|
| `template-2/src/app/page.tsx` | `src/app/search/page.tsx` | Extract into components; add session persistence |
| `template-2/src/app/api/chat/route.ts` | `src/app/api/chat/route.ts` | Add auth middleware, token budgeting |
| `template-2/src/app/api/tavily/route.ts` | `src/app/api/search/route.ts` | Add auth middleware, result caching |
| `template-2/src/lib/contexts/AuthContext.tsx` | `src/lib/auth/context.tsx` | Add RBAC support |
| `template-2/src/lib/hooks/useAuth.ts` | `src/lib/auth/hooks.ts` | Add `useRequireAuth` |
| `template-2/src/lib/firebase/*` | `src/lib/db/client.ts` | Add Firestore initialization alongside existing Firebase |
| `template-2/src/components/ImageUpload.tsx` | `src/components/shared/file-upload.tsx` | Generalize for all file types |

#### Step 3: Build App Shell

1. Create root `layout.tsx` with sidebar, top bar, and auth gate.
2. Create home `page.tsx` with dashboard widgets (initially with mock data).
3. Wire up routing between all modules.
4. Implement command palette.

#### Step 4: Database Migration (Realtime DB → Firestore)

```typescript
// scripts/migrate-to-firestore.ts

import { getDatabase } from "firebase-admin/database";
import { getFirestore } from "firebase-admin/firestore";

async function migrate() {
  const rtdb = getDatabase();
  const firestore = getFirestore();

  // 1. Read all existing data from Realtime Database
  const snapshot = await rtdb.ref("/").once("value");
  const data = snapshot.val();

  // 2. Transform and write to Firestore
  // (Implementation depends on current RTDB schema)

  // 3. Verify data integrity
  // Compare document counts, spot-check random records

  // 4. Set up dual-write (feature flag)
  // All writes go to both RTDB and Firestore during transition

  // 5. Switch reads to Firestore (feature flag)

  // 6. Decommission RTDB writes after 2-week observation period
}
```

#### Step 5: Feature Flagging

Use Posthog feature flags to progressively roll out:

```typescript
// lib/feature-flags.ts

export const FLAGS = {
  HOME_DASHBOARD: "home-dashboard",
  SEARCH_SESSIONS: "search-sessions",
  STUDIO_EDITOR: "studio-editor",
  CALENDAR: "calendar",
  ANALYTICS: "analytics",
  COLLABORATION: "collaboration",
} as const;
```

Roll out order:
1. Internal team (100%)
2. Beta users (10% of users who opt in)
3. General availability (100%)

---

## Appendix A: Design Tokens

```css
/* globals.css — Design token layer on top of Tailwind */

:root {
  /* Colors */
  --color-bg-primary: theme('colors.white');
  --color-bg-secondary: theme('colors.gray.50');
  --color-bg-tertiary: theme('colors.gray.100');
  --color-text-primary: theme('colors.gray.900');
  --color-text-secondary: theme('colors.gray.600');
  --color-text-tertiary: theme('colors.gray.400');
  --color-border: theme('colors.gray.200');
  --color-accent: theme('colors.blue.600');
  --color-accent-hover: theme('colors.blue.700');
  --color-success: theme('colors.green.600');
  --color-warning: theme('colors.amber.500');
  --color-error: theme('colors.red.600');

  /* Typography */
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-serif: 'Newsreader', Georgia, serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Spacing */
  --sidebar-width: 260px;
  --sidebar-collapsed-width: 64px;
  --topbar-height: 56px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 250ms ease;
  --transition-slow: 350ms ease;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

  /* Border radius */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 9999px;
}

.dark {
  --color-bg-primary: theme('colors.gray.950');
  --color-bg-secondary: theme('colors.gray.900');
  --color-bg-tertiary: theme('colors.gray.800');
  --color-text-primary: theme('colors.gray.50');
  --color-text-secondary: theme('colors.gray.400');
  --color-text-tertiary: theme('colors.gray.600');
  --color-border: theme('colors.gray.800');
  --color-accent: theme('colors.blue.400');
  --color-accent-hover: theme('colors.blue.300');
}
```

## Appendix B: Keyboard Shortcuts

| Shortcut | Action | Scope |
|---|---|---|
| `Cmd/Ctrl + K` | Open command palette | Global |
| `Cmd/Ctrl + /` | Toggle sidebar | Global |
| `G then H` | Go to Home | Global |
| `G then S` | Go to Search | Global |
| `G then E` | Go to Studio | Global |
| `G then L` | Go to Library | Global |
| `G then C` | Go to Calendar | Global |
| `G then A` | Go to Analytics | Global |
| `Cmd/Ctrl + N` | New (context-aware: draft in Studio, event in Calendar) | Global |
| `Cmd/Ctrl + S` | Save version (Studio) | Studio |
| `Cmd/Ctrl + Enter` | Submit search query | Search |
| `Esc` | Close modal / sidebar / command palette | Global |
| `?` | Show keyboard shortcuts modal | Global |

## Appendix C: Estimated Costs (Monthly, per 1000 DAU)

| Service | Estimated Cost | Notes |
|---|---|---|
| **Vercel** (Pro) | $20/month base + usage | Serverless functions, bandwidth |
| **Firebase Auth** | Free tier (50K MAU) | No cost until significant scale |
| **Firestore** | ~$50–150 | Depends on read/write volume |
| **Upstash Redis** | $10–30 | Rate limiting, caching |
| **Anthropic API** | ~$200–800 | Depends on user AI usage; Haiku is cheap |
| **DeepSeek API** | ~$50–200 | Research analysis |
| **Tavily API** | ~$50–100 | Web search queries |
| **Algolia** | Free tier (10K searches/month) | Upgrade at scale |
| **Posthog** | Free tier (1M events/month) | Upgrade at scale |
| **Sentry** | Free tier (5K errors/month) | Upgrade at scale |
| **Total estimate** | **$380–1,300/month** | Per 1,000 DAU |

---

*End of Technical Specification. This document should be read alongside `PRD-home-platform.md`.*
