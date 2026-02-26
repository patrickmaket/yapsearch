# YapThread Home Platform — Product Requirements Document (PRD)

**Document Version:** 1.0
**Date:** 2026-02-26
**Author:** Engineering / Product
**Status:** Draft — Pending Review

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Vision & Goals](#3-vision--goals)
4. [User Personas](#4-user-personas)
5. [Information Architecture](#5-information-architecture)
6. [Feature Requirements](#6-feature-requirements)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [Analytics & Metrics](#8-analytics--metrics)
9. [Rollout & Phasing](#9-rollout--phasing)
10. [Open Questions & Risks](#10-open-questions--risks)

---

## 1. Executive Summary

YapThread's **Home Platform** is the unified dashboard experience that serves as the central hub for content creators. It consolidates every tool in the YapThread ecosystem — YapSearch (AI research), content creation, media management, scheduling, analytics, and collaboration — into a single, personalized home screen.

Today, YapSearch exists as a standalone research tool at `/`. The Home Platform re-architects the application so that YapSearch becomes one module within a broader creator operating system accessible from `app.yapthread.com`.

### What This Document Covers

- Full product requirements for the Home Platform shell (navigation, layout, routing)
- Integration points for every existing and planned module
- Detailed specs for every new surface: Dashboard, Library, Studio, Calendar, Analytics, Settings
- Data models, API contracts, and state management architecture
- Accessibility, performance, and internationalization requirements

---

## 2. Problem Statement

### 2.1 Creator Pain Points

| Pain Point | Evidence | Impact |
|---|---|---|
| **Tool fragmentation** | Creators use 5–8 separate apps (research, scripting, recording, editing, scheduling, analytics) per piece of content | 40–60% of "creation" time is spent context-switching |
| **Research → Script gap** | Insights gathered in YapSearch must be manually copied into a writing tool | Loss of citations, broken links, duplicated effort |
| **No single source of truth** | Drafts live in Google Docs, notes in Notion, media in local folders | Version confusion, lost assets, collaboration friction |
| **Analytics blindness** | Creators check 3+ platform dashboards (YouTube Studio, Spotify for Podcasters, X Analytics) to understand performance | Delayed feedback loops, missed trends |
| **Scheduling chaos** | Content calendars live in spreadsheets or third-party tools with no connection to drafts | Missed deadlines, uncoordinated multi-platform drops |

### 2.2 Business Rationale

- **Retention:** A home dashboard increases daily return rate; users who see personalized, actionable data on login are 3× more likely to become weekly-active.
- **Expansion revenue:** Each module (Studio, Calendar, Analytics) is a natural upsell surface for premium tiers.
- **Platform moat:** Tight integration between research → creation → publishing → analytics creates switching costs that standalone tools cannot replicate.

---

## 3. Vision & Goals

### 3.1 Product Vision

> *One screen to research, create, publish, and grow — so creators spend their time making, not managing.*

### 3.2 Goals & Success Criteria

| Goal | Metric | Target (6 months post-launch) |
|---|---|---|
| **Increase daily active usage** | DAU / MAU ratio | ≥ 0.35 |
| **Reduce tool-switching** | Avg. external tool opens per session | ≤ 1 (from ~4 baseline) |
| **Accelerate content velocity** | Median time from idea → published draft | –30% vs. current workflow |
| **Drive module adoption** | % of users who use ≥ 2 modules per week | ≥ 50% |
| **Improve retention** | Week-4 retention cohort | ≥ 40% |

### 3.3 Non-Goals (Explicit Exclusions)

- **Video/audio editor:** The platform will not ship a timeline-based NLE. It will integrate with external editors (CapCut, Descript, DaVinci) via export/import.
- **Social media management at scale:** We are not competing with Hootsuite/Sprout Social. The Calendar handles a single creator's schedule, not agency-level multi-brand management.
- **Podcast hosting:** We will integrate with hosting providers (Buzzsprout, RSS.com, Spotify for Podcasters) rather than host audio ourselves.

---

## 4. User Personas

### 4.1 Primary — The Solo Creator ("Alex")

- **Profile:** Full-time YouTuber / podcaster, 50K–500K subscribers, publishes 2–4 pieces per week.
- **Tech comfort:** High — uses Notion, Figma, ChatGPT daily.
- **Core need:** A faster pipeline from "I have an idea" to "it's live and performing."
- **Frustration:** "I spend more time organizing my workflow than actually creating."

### 4.2 Secondary — The Side-Hustle Creator ("Jordan")

- **Profile:** Part-time creator with a full-time job, 1K–50K followers, publishes 1–2× per week.
- **Tech comfort:** Medium — uses basic tools, avoids complex setups.
- **Core need:** Simplicity. Everything in one place with sensible defaults.
- **Frustration:** "By the time I set up my tools for the night, I've lost creative momentum."

### 4.3 Tertiary — The Creator Team ("Sam's Studio")

- **Profile:** Small team (2–5 people) — host, editor, researcher, social manager.
- **Tech comfort:** Mixed — the host is non-technical, the editor is very technical.
- **Core need:** Shared workspace with role-based access.
- **Frustration:** "Our researcher finishes their notes but the host never sees them until recording day."

---

## 5. Information Architecture

### 5.1 Top-Level Navigation (Sidebar)

```
┌──────────────────────────────────┐
│  ◉ YapThread                     │
│                                  │
│  🏠 Home (Dashboard)             │
│  🔍 YapSearch (Research)         │
│  📝 Studio (Create & Edit)       │
│  📁 Library (Assets & Drafts)    │
│  📅 Calendar (Schedule)          │
│  📊 Analytics                    │
│  ⚙️ Settings                     │
│                                  │
│  ── Workspaces ──                │
│  Personal                        │
│  + New Workspace                 │
│                                  │
│  ── Recent ──                    │
│  Research: AI in Podcasting      │
│  Draft: Episode 47 Script        │
│  Draft: Newsletter #12           │
│                                  │
│  👤 Profile & Plan               │
└──────────────────────────────────┘
```

### 5.2 URL Structure

| Route | Module | Description |
|---|---|---|
| `/` | Home | Personalized dashboard |
| `/search` | YapSearch | AI research assistant (current `page.tsx`) |
| `/search/:id` | YapSearch | Saved research session |
| `/studio` | Studio | Content creation hub |
| `/studio/new` | Studio | New document (blank or from template) |
| `/studio/:id` | Studio | Edit a specific document |
| `/library` | Library | All assets, drafts, research, media |
| `/library/research` | Library | Filtered view: research sessions |
| `/library/drafts` | Library | Filtered view: drafts |
| `/library/media` | Library | Filtered view: uploaded media |
| `/calendar` | Calendar | Content calendar |
| `/analytics` | Analytics | Performance dashboard |
| `/analytics/:platform` | Analytics | Platform-specific breakdown |
| `/settings` | Settings | Account, integrations, billing |
| `/settings/integrations` | Settings | Connected services |
| `/settings/team` | Settings | Workspace members & roles |

### 5.3 Navigation Behavior

- Sidebar is **persistent** on viewports ≥ 1024px, **collapsible** on smaller screens.
- Active module is highlighted; sub-routes inherit the parent highlight.
- `Cmd/Ctrl + K` opens a **global command palette** for instant navigation, search, and actions.
- Keyboard shortcuts: `G then H` → Home, `G then S` → Search, `G then C` → Calendar, etc.

---

## 6. Feature Requirements

### 6.1 Home Dashboard

The dashboard is the logged-in landing page. Its purpose is to orient the creator: *What should I work on right now?*

#### 6.1.1 Layout

```
┌─────────────────────────────────────────────────────┐
│  Good morning, Alex               [Quick Search ⌘K] │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─── Continue Working ──────────────────────────┐  │
│  │ 📝 Episode 47 Script  ·  Last edited 2h ago  │  │
│  │ 🔍 AI Tools Research  ·  12 sources found     │  │
│  │ 📝 Newsletter #12     ·  Draft, 800 words     │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─── Upcoming ──────────────────────────────────┐  │
│  │ 📅 Today    Episode 46 goes live (YouTube)    │  │
│  │ 📅 Tomorrow Newsletter #11 scheduled (Beehiiv)│  │
│  │ 📅 Feb 28   Episode 47 recording              │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─── Quick Actions ─────────────────────────────┐  │
│  │ [+ New Research]  [+ New Draft]  [+ Upload]   │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─── Performance Snapshot ──────────────────────┐  │
│  │ ▸ Views this week: 124K (+8%)                 │  │
│  │ ▸ New subscribers: 1,204 (+12%)               │  │
│  │ ▸ Avg. watch time: 8m 42s (−2%)              │  │
│  │ [View full analytics →]                       │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─── AI Insights ───────────────────────────────┐  │
│  │ 💡 "Your AI episodes get 2× more comments.   │  │
│  │    Consider a follow-up to Episode 42."       │  │
│  │ 💡 "Newsletter open rate dropped 5% — try a  │  │
│  │    shorter subject line this week."           │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

#### 6.1.2 "Continue Working" Section

| Requirement | Detail |
|---|---|
| **Data source** | Most recently modified items (drafts, research sessions) across all modules |
| **Display** | Horizontal scrollable cards (≤ 6 visible on desktop) |
| **Card contents** | Icon (type), title, subtitle (word count / source count / last edit time), progress indicator |
| **Interaction** | Click → navigate to item; Right-click / `...` menu → Rename, Archive, Delete |
| **Empty state** | "Start your first research or draft" with CTA buttons |
| **Sort** | Descending by `updatedAt`, pinned items first |

#### 6.1.3 "Upcoming" Section

| Requirement | Detail |
|---|---|
| **Data source** | Calendar events for the next 7 days |
| **Display** | Vertical list, grouped by day |
| **Row contents** | Date chip, event title, platform icon, status badge (Draft / Scheduled / Live) |
| **Interaction** | Click → navigate to calendar event detail or linked draft |
| **Empty state** | "No upcoming events — [Plan your week →]" |

#### 6.1.4 "Quick Actions" Bar

Three primary CTAs, always visible:

1. **+ New Research** → Opens YapSearch with a blank query
2. **+ New Draft** → Opens Studio with template picker modal
3. **+ Upload** → Opens file picker; accepted types: image/*, video/*, audio/*, .pdf, .docx, .md

#### 6.1.5 "Performance Snapshot" Widget

| Requirement | Detail |
|---|---|
| **Data source** | Aggregated analytics from connected platforms (YouTube, Spotify, X, newsletter provider) |
| **Display** | 3–4 KPI cards with sparkline charts (last 7 days) |
| **Metrics** | Configurable — user selects which 3–4 metrics to pin from a list of ~15 |
| **Refresh** | Auto-refresh every 15 minutes; manual refresh button |
| **Auth required** | Each platform requires OAuth connection via Settings > Integrations |
| **Empty state** | "Connect your first platform to see performance data" |

#### 6.1.6 "AI Insights" Widget

| Requirement | Detail |
|---|---|
| **Data source** | Generated by backend job that analyzes user's analytics + content history |
| **Cadence** | Regenerated daily at 06:00 UTC (or on-demand via refresh) |
| **Display** | 1–3 insight cards with light-bulb icon |
| **Insight types** | Trend alert, content suggestion, scheduling recommendation, audience insight |
| **Interaction** | Click → Deep-link to relevant module (e.g., analytics view, new draft pre-filled with suggestion) |
| **Model** | Uses Claude claude-sonnet-4-6 with structured output (JSON schema enforced) |

---

### 6.2 YapSearch Module (Enhanced)

YapSearch already exists. The Home Platform integration adds:

#### 6.2.1 Session Persistence

| Requirement | Detail |
|---|---|
| **Save sessions** | Every research query + results + AI analysis is auto-saved as a "Research Session" |
| **Data model** | See §7 Technical Spec — `ResearchSession` entity |
| **Storage** | Firebase Realtime Database (current) → migrate to Firestore for query flexibility |
| **Naming** | Auto-generated from first query; user can rename |
| **Access** | Via Library (filtered to type: research) or direct URL `/search/:id` |

#### 6.2.2 Send to Studio

- A **"Send to Studio"** button appears on every AI analysis response.
- Clicking it creates a new Studio document pre-populated with:
  - The AI analysis as body content
  - All source URLs as footnotes
  - A metadata link back to the research session
- This is the critical bridge between research and creation.

#### 6.2.3 Multi-Turn Research

- Users can ask follow-up questions within the same session.
- Context window includes all prior queries + responses in the session.
- A "session timeline" sidebar shows the thread of queries.

#### 6.2.4 Source Management

- Users can **pin**, **dismiss**, or **annotate** individual search results.
- Pinned sources carry forward into Studio documents.
- Dismissed sources are excluded from future AI analysis in that session.

---

### 6.3 Studio Module (Content Creation)

The Studio is a rich-text editor purpose-built for content scripting and drafting.

#### 6.3.1 Editor Core

| Requirement | Detail |
|---|---|
| **Engine** | Tiptap (ProseMirror-based) with custom extensions |
| **Formats** | Headings (H1–H3), bold, italic, strikethrough, links, blockquotes, code blocks, ordered/unordered lists, horizontal rules, images, embeds |
| **Markdown support** | Full CommonMark + GFM import/export; typing `# ` auto-converts to H1 |
| **Autosave** | Debounced save every 2 seconds after last keystroke → Firestore |
| **Version history** | Snapshots every 5 minutes while editing; manual "Save version" button; diff viewer |
| **Word count** | Live word/character count in footer bar |
| **Reading time** | Estimated reading time (words ÷ 238) in footer bar |

#### 6.3.2 Templates

| Template | Pre-filled Structure |
|---|---|
| **Podcast Script** | Title, Cold Open, Intro, Segment 1–3, Outro, Show Notes |
| **YouTube Script** | Hook (0–30s), Intro (30s–1m), Body (sections), CTA, End Screen |
| **Newsletter** | Subject Line, Preview Text, Header, Body, CTA, Footer |
| **Blog Post** | Title, Meta Description, Introduction, Body, Conclusion |
| **Short-Form Script** | Hook (0–3s), Body (3–30s), CTA (30–60s) |
| **Blank** | Empty document |

Users can create and save custom templates.

#### 6.3.3 AI Writing Assistant

| Feature | Behavior |
|---|---|
| **Inline completion** | Ghost text appears after a 1.5s pause; Tab to accept, Esc to dismiss |
| **Selection actions** | Highlight text → floating toolbar with: Rewrite, Expand, Shorten, Change Tone, Translate |
| **Chat sidebar** | A slide-out panel where users can converse with AI about the document (context-aware) |
| **Research injection** | `/research` slash command opens a picker to pull in saved research sessions |
| **Fact check** | Highlight a claim → "Verify" button → AI cross-references with web sources |

#### 6.3.4 Collaboration (Phase 2)

| Requirement | Detail |
|---|---|
| **Real-time co-editing** | Yjs CRDT via WebSocket (Hocuspocus provider) |
| **Cursors** | Named, colored cursors for each collaborator |
| **Comments** | Inline threaded comments anchored to text ranges |
| **Permissions** | Owner, Editor, Commenter, Viewer |
| **Presence** | Avatar stack in header showing who's currently viewing/editing |

---

### 6.4 Library Module

The Library is the single repository for all user-generated content.

#### 6.4.1 Item Types

| Type | Source | Icon | Metadata |
|---|---|---|---|
| **Research Session** | YapSearch | 🔍 | Query count, source count, created/updated dates |
| **Draft** | Studio | 📝 | Word count, template type, status (Draft/Review/Final) |
| **Media** | Upload / Import | 🖼️🎵🎬 | File type, dimensions/duration, file size |
| **Template** | Studio | 📋 | Base template, created by |

#### 6.4.2 Views

- **Grid view** (default): Thumbnail cards with title + subtitle
- **List view**: Table rows with sortable columns (Name, Type, Modified, Size, Status)
- **Toggle** persisted in user preferences

#### 6.4.3 Organization

| Feature | Detail |
|---|---|
| **Folders** | User-created folders with drag-and-drop nesting (max 3 levels) |
| **Tags** | Freeform tags with autocomplete from existing tags; color coding |
| **Filters** | By type, tag, date range, status, creator (for team workspaces) |
| **Search** | Full-text search across titles, content, and tags (Firestore + Algolia) |
| **Sorting** | By name, date modified, date created, size |

#### 6.4.4 Bulk Actions

- Multi-select with checkboxes or `Shift + Click`
- Actions: Move to folder, Add tag, Delete, Export, Duplicate

#### 6.4.5 Trash

- Deleted items go to Trash (soft delete) for 30 days before permanent removal.
- Trash view accessible from Library sidebar.
- Restore or permanently delete from Trash.

---

### 6.5 Calendar Module

#### 6.5.1 Calendar Views

| View | Description |
|---|---|
| **Month** | Traditional month grid; events shown as colored pills |
| **Week** | 7-column layout with time slots (for recording sessions, live streams) |
| **List** | Chronological list of upcoming events, infinite scroll |

#### 6.5.2 Content Events

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Event name |
| `type` | enum | Yes | `publish`, `record`, `edit`, `review`, `live`, `custom` |
| `platform` | enum | No | `youtube`, `spotify`, `apple_podcasts`, `twitter`, `instagram`, `tiktok`, `newsletter`, `blog`, `custom` |
| `scheduledAt` | datetime | Yes | When the event occurs |
| `linkedDraft` | ref | No | Link to a Studio document |
| `linkedResearch` | ref | No | Link to a Research Session |
| `status` | enum | Yes | `planned`, `in_progress`, `ready`, `published` |
| `notes` | string | No | Freeform notes |
| `recurrence` | object | No | RRULE-compatible recurrence pattern |

#### 6.5.3 Drag & Drop

- Events can be dragged between dates to reschedule.
- Dragging a Library item onto a calendar date creates a `publish` event linked to that item.

#### 6.5.4 Reminders

- Configurable per-event reminders (email, in-app, push).
- Default reminder: 24 hours before `publish` events, 1 hour before `record`/`live` events.

#### 6.5.5 Platform Sync (Phase 2)

- Two-way sync with YouTube scheduled uploads, Spotify for Podcasters, and newsletter providers.
- OAuth per platform; sync runs every 15 minutes.

---

### 6.6 Analytics Module

#### 6.6.1 Overview Dashboard

```
┌─────────────────────────────────────────────────┐
│  Analytics Overview           [Last 30 days ▾]  │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐       │
│  │ Views │ │ Subs  │ │ Watch │ │ Rev.  │       │
│  │ 524K  │ │ +3.2K │ │ 9m12s │ │ $2.1K │       │
│  │ +12%  │ │ +8%   │ │ −1%   │ │ +15%  │       │
│  └───────┘ └───────┘ └───────┘ └───────┘       │
│                                                 │
│  ┌─ Performance Over Time ───────────────────┐  │
│  │          (Line/Area chart)                │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
│  ┌─ Top Content ─────────────────────────────┐  │
│  │ 1. Episode 45: "AI Tools"    82K views    │  │
│  │ 2. Episode 44: "Workflow"    61K views    │  │
│  │ 3. Newsletter #10            4.2K opens   │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
│  ┌─ Audience ────────────────────────────────┐  │
│  │  Demographics | Geography | Devices       │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
```

#### 6.6.2 Supported Platforms

| Platform | Data Available | Auth Method |
|---|---|---|
| YouTube | Views, watch time, subscribers, revenue, demographics, traffic sources | OAuth 2.0 (YouTube Data API v3 + YouTube Analytics API) |
| Spotify for Podcasters | Streams, listeners, followers, episode performance, demographics | OAuth 2.0 |
| Apple Podcasts | Listeners, followers, episode performance | Apple Podcasts Connect API |
| X (Twitter) | Impressions, engagements, follower growth, post performance | OAuth 2.0 (X API v2) |
| Instagram | Reach, impressions, follower growth, post performance | OAuth 2.0 (Instagram Graph API) |
| TikTok | Views, likes, shares, follower growth | OAuth 2.0 (TikTok API) |
| Newsletter (Beehiiv/ConvertKit/Substack) | Opens, clicks, subscribers, unsubscribes | API key or OAuth |

#### 6.6.3 Cross-Platform Metrics

The Analytics module normalizes data across platforms into unified metrics:

| Unified Metric | YouTube | Spotify | X | Newsletter |
|---|---|---|---|---|
| **Reach** | Views | Streams | Impressions | Emails sent |
| **Engagement** | Watch time | Listen-through rate | Engagements | Opens |
| **Growth** | Subscriber delta | Follower delta | Follower delta | Subscriber delta |
| **Conversion** | CTR (end screens) | — | Link clicks | Click rate |

#### 6.6.4 AI-Powered Insights

- Daily digest of top 3 insights (surfaced on Home Dashboard)
- "Ask about your data" — natural language queries against analytics (e.g., "Which episodes had the best retention in Q1?")
- Anomaly detection — alerts when a metric deviates > 2 standard deviations from trailing 30-day average

---

### 6.7 Settings Module

#### 6.7.1 Account Settings

| Setting | Detail |
|---|---|
| Display name | Text input, max 50 chars |
| Email | Read-only (from auth provider); change via re-auth flow |
| Avatar | Upload or Gravatar |
| Time zone | Dropdown; auto-detected on first load |
| Language | English (default); i18n-ready for future locales |

#### 6.7.2 Integrations

- List of all supported platforms with **Connect** / **Disconnect** buttons.
- Each connected platform shows: status (Active / Error / Expired), last sync time, scopes granted.
- "Refresh" button to manually re-sync data.
- API key input for platforms that don't support OAuth.

#### 6.7.3 Workspace Settings (Team)

| Setting | Detail |
|---|---|
| Workspace name | Text input |
| Members | Invite via email; roles: Owner, Admin, Editor, Viewer |
| Billing | Subscription plan, payment method, invoice history |
| Danger zone | Delete workspace (requires type-to-confirm) |

#### 6.7.4 Notification Preferences

| Channel | Options |
|---|---|
| In-app | Toggle per notification type |
| Email | Toggle per notification type + digest frequency (instant / daily / weekly) |
| Push (mobile, future) | Toggle per notification type |

#### 6.7.5 Appearance

| Setting | Options |
|---|---|
| Theme | System, Light, Dark |
| Sidebar density | Comfortable, Compact |
| Default home widgets | Drag-and-drop widget order; toggle visibility |

---

### 6.8 Global Features

#### 6.8.1 Command Palette (`Cmd/Ctrl + K`)

- Searches across: navigation routes, Library items (title), Calendar events, recent actions.
- Shows 10 results max, grouped by category.
- Keyboard-navigable with arrow keys; Enter to select.
- Recent commands shown on empty state.

#### 6.8.2 Global Search

- Accessed via Command Palette or dedicated search bar.
- Full-text search across all content: research sessions, drafts, media metadata, calendar events.
- Powered by Algolia (or Typesense self-hosted alternative).
- Results page at `/search?q=...` with faceted filters.

#### 6.8.3 Notifications

- Bell icon in top-right corner with unread badge.
- Dropdown panel showing recent notifications.
- Types: Calendar reminders, collaboration mentions, analytics alerts, system announcements.
- Mark as read, mark all as read, notification settings link.

#### 6.8.4 Onboarding

First-time user flow (post-registration):

1. **Welcome screen** — "What kind of content do you create?" (multi-select: Podcast, YouTube, Newsletter, Short-form, Blog)
2. **Connect platforms** — OAuth prompts for relevant platforms based on step 1
3. **Import existing content** — Optional: import drafts from Google Docs, Notion
4. **Tour** — 4-step interactive walkthrough highlighting Home, Search, Studio, Calendar
5. **First action** — Prompt: "Start your first research" or "Create your first draft"

---

## 7. Non-Functional Requirements

### 7.1 Performance

| Metric | Target |
|---|---|
| **Time to Interactive (TTI)** | < 2.0s on 4G (Lighthouse mobile) |
| **First Contentful Paint (FCP)** | < 1.0s |
| **Largest Contentful Paint (LCP)** | < 2.5s |
| **Cumulative Layout Shift (CLS)** | < 0.1 |
| **API response time (p95)** | < 500ms for non-AI endpoints |
| **AI streaming first token** | < 1.5s |
| **Bundle size (initial JS)** | < 200KB gzipped |

### 7.2 Scalability

| Dimension | Target |
|---|---|
| **Concurrent users** | 10,000 (Phase 1); 100,000 (Phase 3) |
| **Documents per user** | Up to 10,000 |
| **Media storage per user** | 5GB (Free), 50GB (Pro), 500GB (Team) |
| **API rate limits** | 100 req/min (Free), 500 req/min (Pro), 2000 req/min (Team) |

### 7.3 Security

| Requirement | Implementation |
|---|---|
| **Authentication** | Firebase Auth (Google, GitHub, email/password); session tokens with 1-hour expiry, refresh tokens |
| **Authorization** | Role-based access control (RBAC) enforced server-side on every API route |
| **Data encryption** | TLS 1.3 in transit; AES-256 at rest (Firestore default) |
| **API keys** | Server-side only; never exposed to client; stored in environment variables / Vercel encrypted secrets |
| **CORS** | Allowlist: `app.yapthread.com`, `localhost:3000` (dev) |
| **CSP** | Strict Content-Security-Policy headers |
| **Input validation** | Zod schemas on all API route inputs |
| **Rate limiting** | Per-user rate limiting via Upstash Redis |
| **Audit log** | All write operations logged with user ID, timestamp, action, and affected resource |

### 7.4 Accessibility

| Requirement | Standard |
|---|---|
| **WCAG compliance** | AA (target AAA for color contrast) |
| **Keyboard navigation** | All interactive elements focusable; logical tab order; skip-to-content link |
| **Screen reader** | Semantic HTML, ARIA labels on all icons and interactive elements, live regions for dynamic content |
| **Reduced motion** | Respect `prefers-reduced-motion`; disable Framer Motion animations |
| **Color** | Never use color as the sole indicator; always pair with icon or text |
| **Font sizing** | Respect system font size; all text in rem units |
| **Focus indicators** | Visible focus rings on all interactive elements (custom styled, not browser default) |

### 7.5 Reliability

| Requirement | Target |
|---|---|
| **Uptime** | 99.9% (monthly) |
| **Error budget** | 43 minutes downtime per month |
| **Disaster recovery** | Daily Firestore backups; RPO < 24h, RTO < 1h |
| **Graceful degradation** | If an external API (Tavily, YouTube) is down, show cached data with "last updated" timestamp |
| **Offline support** | Service worker caches shell + recent data; offline banner; queued writes sync on reconnection |

### 7.6 Internationalization (i18n)

- All user-facing strings extracted to locale files (`/locales/{lang}.json`).
- ICU message format for pluralization and interpolation.
- RTL layout support via CSS logical properties.
- Date/time formatting via `Intl.DateTimeFormat` (respects user locale + timezone setting).
- Phase 1: English only. Phase 2: Spanish, Portuguese, French, German, Japanese.

---

## 8. Analytics & Metrics

### 8.1 Event Taxonomy

All events follow the schema: `{event_name, user_id, timestamp, properties: {...}}`.

| Event | Trigger | Key Properties |
|---|---|---|
| `page_viewed` | Route change | `path`, `referrer`, `module` |
| `search_executed` | YapSearch query submitted | `query_length`, `suggestion_used`, `session_id` |
| `search_result_clicked` | User clicks a search result card | `result_rank`, `source_domain` |
| `analysis_completed` | AI analysis finishes streaming | `model`, `token_count`, `latency_ms` |
| `draft_created` | New Studio document created | `template_type`, `from_research` |
| `draft_edited` | Document modified (debounced 30s) | `word_count_delta`, `session_duration` |
| `send_to_studio` | Research → Studio bridge used | `research_session_id`, `source_count` |
| `calendar_event_created` | New calendar event | `event_type`, `platform`, `has_linked_draft` |
| `integration_connected` | Platform OAuth completed | `platform`, `scopes` |
| `integration_disconnected` | Platform disconnected | `platform` |
| `command_palette_used` | Cmd+K opened | `query`, `result_selected` |
| `ai_assist_used` | Any AI writing feature in Studio | `feature` (complete, rewrite, expand, etc.), `text_length` |

### 8.2 Dashboards

| Dashboard | Audience | Key Charts |
|---|---|---|
| **Product overview** | All team | DAU, WAU, MAU, retention curves, module usage breakdown |
| **Feature adoption** | Product | Funnel: signup → onboarding → first research → first draft → first publish |
| **AI usage** | Engineering | Tokens consumed, latency percentiles, error rates, model breakdown |
| **Revenue** | Leadership | MRR, churn rate, plan distribution, upgrade/downgrade flow |

### 8.3 Analytics Provider

- **Posthog** (self-hosted or cloud) for product analytics + session replay.
- **Sentry** for error tracking and performance monitoring.
- **Vercel Analytics** for Web Vitals.

---

## 9. Rollout & Phasing

### Phase 1 — Foundation (Weeks 1–6)

| Deliverable | Description |
|---|---|
| App shell & routing | Sidebar, layout, route structure, auth gates |
| Home Dashboard (v1) | Continue Working, Quick Actions, empty states |
| YapSearch migration | Move current page.tsx to `/search` route; add session persistence |
| Library (v1) | Grid/list views, basic filtering, search |
| Settings (v1) | Account settings, theme, notification preferences |
| Firestore migration | Move from Realtime Database to Firestore |

### Phase 2 — Creation (Weeks 7–12)

| Deliverable | Description |
|---|---|
| Studio (v1) | Tiptap editor, templates, autosave, version history |
| Send to Studio | YapSearch → Studio bridge |
| Calendar (v1) | Month/week/list views, event CRUD, linked drafts |
| AI Writing Assistant (v1) | Inline completions, selection actions |
| Home Dashboard (v2) | Upcoming section, performance snapshot (1 platform) |

### Phase 3 — Intelligence (Weeks 13–18)

| Deliverable | Description |
|---|---|
| Analytics module (v1) | YouTube + 1 other platform, overview dashboard |
| AI Insights | Daily digest, anomaly detection |
| Multi-turn research | Follow-up queries in YapSearch sessions |
| Source management | Pin, dismiss, annotate sources |
| Command palette | Global Cmd+K |
| Integrations settings | OAuth flows for all supported platforms |

### Phase 4 — Collaboration & Scale (Weeks 19–24)

| Deliverable | Description |
|---|---|
| Workspaces | Multi-user workspaces with RBAC |
| Real-time co-editing | Yjs + Hocuspocus in Studio |
| Comments | Inline threaded comments |
| Analytics (v2) | All platforms, cross-platform metrics, NL queries |
| Calendar sync | Two-way platform sync |
| Mobile responsive | Full responsive pass on all modules |
| Onboarding (v2) | Import from Google Docs / Notion |

---

## 10. Open Questions & Risks

### 10.1 Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| OQ-1 | Should we build our own auth system or continue with Firebase Auth? Firebase limits customization of email templates and MFA flows. | Engineering | Open |
| OQ-2 | What is the monetization split between Free / Pro / Team tiers? Which features are gated? | Product / Business | Open |
| OQ-3 | Do we use Firestore or Postgres (via Supabase/Neon) for structured data? Firestore's query limitations may become a bottleneck for analytics aggregation. | Engineering | Open |
| OQ-4 | Should the Studio editor support real-time collaboration from day 1, or is this strictly Phase 4? | Product | Open |
| OQ-5 | Which AI model should power inline completions in Studio? Latency requirements are stricter than research (< 500ms first token). | Engineering | Open |
| OQ-6 | How do we handle API costs for heavy users? Per-user AI usage caps? Token budgets? | Product / Finance | Open |

### 10.2 Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Scope creep** — "all-in-one" invites infinite feature requests | High | High | Strict phasing; PRD freeze per phase; say no to Phase 5+ features until Phase 4 ships |
| **AI cost overrun** — streaming AI for research + writing + analytics insights is expensive | Medium | High | Token budgets per user per day; model tiering (Haiku for completions, Sonnet for analysis, Opus for deep research); caching frequent queries |
| **Platform API instability** — YouTube/Spotify/X APIs change frequently | Medium | Medium | Abstract all platform integrations behind an adapter layer; automated API health checks; graceful degradation |
| **Performance regression** — Adding modules increases bundle size and load time | Medium | Medium | Code-splitting per module (Next.js dynamic imports); aggressive lazy loading; performance budget CI checks |
| **Data migration** — Moving from Realtime Database to Firestore is non-trivial with live users | Low | High | Run dual-write period; migration script with rollback; feature flag to switch reads |
| **Collaboration complexity** — CRDT-based editing is notoriously difficult to get right | Medium | Medium | Use battle-tested libraries (Yjs + Hocuspocus); defer to Phase 4; extensive testing with simulated concurrent edits |

---

*End of PRD. See the companion document `SPEC-home-platform.md` for the full technical specification.*
