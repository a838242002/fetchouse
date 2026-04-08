# Roadmap: Fetchouse

## Overview

Fetchouse delivers a house-buying decision intelligence platform for Taiwan in seven phases. The foundation (infra + auth) ships first to unblock all user-scoped features. The highest-risk work -- URL parsing and price normalization -- comes next to de-risk the core pipeline early. Scoring, deduplication, and price history follow as pure-function modules on top of the canonical schema. The full UI and collection management ship as a vertical slice in Phase 4, turning the backend pipeline into a usable product. AI analysis and monetization layer on top once the data foundation is solid. Observability caps the release.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation & Auth** - Monorepo scaffold, database, job queue, and user authentication
- [ ] **Phase 2: URL Import & Normalization** - Playwright parsers for all sources with canonical schema normalization
- [ ] **Phase 3: Scoring, Dedup & Price History** - Rule-based scoring engine, cross-source deduplication, and price tracking
- [ ] **Phase 4: Collection, Comparison & UI** - Full frontend with save/tag/compare workflows and all page layouts
- [ ] **Phase 5: AI Analysis** - Claude-powered structured analysis reports with SSE streaming
- [ ] **Phase 6: Monetization** - Stripe integration with Free/Pro/Report tiers and freemium gating
- [ ] **Phase 7: Observability & Reliability** - Structured logging, admin tools, rate limiting, and parser regression tests

## Phase Details

### Phase 1: Foundation & Auth
**Goal**: Developer can boot the full monorepo locally and users can register, log in, and hit protected API endpoints
**Depends on**: Nothing (first phase)
**Requirements**: INFRA-01, INFRA-02, INFRA-03, INFRA-04, INFRA-05, AUTH-01, AUTH-02, AUTH-03, AUTH-04
**Success Criteria** (what must be TRUE):
  1. Running `pnpm dev` starts web, api, and worker apps; all three respond to health checks
  2. PostgreSQL and Redis are running via Docker Compose and migrations produce all required tables
  3. Worker process picks up and processes a test BullMQ job from Redis
  4. User can register with email/password, log in, refresh the browser, and remain authenticated
  5. Unauthenticated requests to protected API endpoints return 401
**Plans**: TBD

Plans:
- [ ] 01-01: TBD
- [ ] 01-02: TBD

### Phase 2: URL Import & Normalization
**Goal**: User can paste a listing URL from any supported source and get back a fully normalized listing in canonical schema
**Depends on**: Phase 1
**Requirements**: PARSE-01, PARSE-02, PARSE-03, PARSE-04, PARSE-05, PARSE-06, PARSE-07, PARSE-08, PARSE-09, NORM-01, NORM-02, NORM-03, NORM-04, NORM-05
**Success Criteria** (what must be TRUE):
  1. User pastes a 591.com.tw URL and receives a parsed listing with all expected fields extracted
  2. User pastes Sinyi or YungChing URLs and receives parsed listings via the same flow
  3. User pastes a Facebook housing post URL; if parsing fails, a manual field completion form appears
  4. Prices in any Taiwan format (wan, per-ping, total, with commas) are stored as correct integer TWD values
  5. User sees real-time job status updates (pending/running/success/failed) and can manually enter fields when parsing fails or returns partial data
**Plans**: TBD

Plans:
- [ ] 02-01: TBD
- [ ] 02-02: TBD
- [ ] 02-03: TBD

### Phase 3: Scoring, Dedup & Price History
**Goal**: Every listing receives automated quality and risk assessment, duplicates across platforms are detected, and price changes are tracked over time
**Depends on**: Phase 2
**Requirements**: SCORE-01, SCORE-02, SCORE-03, SCORE-04, SCORE-05, SCORE-06, DEDUP-01, DEDUP-02, DEDUP-03, HIST-01, HIST-02
**Success Criteria** (what must be TRUE):
  1. Every parsed listing displays completeness, price, and risk scores as color-coded gauges (green/yellow/red)
  2. Risk flags (no_price, pre-921, ground floor, top floor, leasehold, no_images, no_contact) are individually listed on the listing detail page
  3. Listings from different sources for the same property are grouped with a match confidence score, and a duplicate alert appears on the listing detail
  4. Re-importing a URL where the price has changed creates a price history record visible on the listing
**Plans**: TBD

Plans:
- [ ] 03-01: TBD
- [ ] 03-02: TBD

### Phase 4: Collection, Comparison & UI
**Goal**: Users can manage their saved listings with tags, notes, and status labels, compare listings side-by-side, and navigate a complete, mobile-responsive interface
**Depends on**: Phase 3
**Requirements**: COLL-01, COLL-02, COLL-03, COLL-04, COLL-05, COLL-06, COLL-07, COMP-01, COMP-02, COMP-03, HIST-03, UI-01, UI-02, UI-03, UI-04, UI-05, UI-06, UI-07, UI-08
**Success Criteria** (what must be TRUE):
  1. User can save a listing, add notes, apply freeform tags, set a status label (Saved/Viewing Scheduled/Visited/Offer Made/Rejected/Purchased), and remove listings from their collection
  2. Dashboard shows saved listings with score badges and status labels; user can filter by district, price range, status, and tags
  3. User can select 2-5 listings for side-by-side comparison with best/worst highlighted per metric and score gauges per listing
  4. Listing detail page shows all parsed fields, score gauges, notes, tags, status, duplicate alert, and price change history
  5. All pages are mobile-responsive and usable on iPhone; auth pages (login, register) and landing page with URL import box are functional
**Plans**: TBD
**UI hint**: yes

Plans:
- [ ] 04-01: TBD
- [ ] 04-02: TBD
- [ ] 04-03: TBD

### Phase 5: AI Analysis
**Goal**: Users can generate structured AI-powered analysis reports for any listing, with actionable insights in Traditional Chinese
**Depends on**: Phase 4
**Requirements**: AI-01, AI-02, AI-03, AI-04, AI-05, AI-06
**Success Criteria** (what must be TRUE):
  1. User clicks "Generate Analysis" on a listing and sees a streaming report appear with summary, price assessment, pros, risks, and recommended actions in Traditional Chinese
  2. The AI report uses the listing's three scores and district median data as structured input (no hallucinated comparables)
  3. Free users see a blurred/locked analysis section with an upgrade CTA; Pro users can generate unlimited reports
**Plans**: TBD
**UI hint**: yes

Plans:
- [ ] 05-01: TBD

### Phase 6: Monetization
**Goal**: Users can subscribe to Pro or purchase individual reports via Stripe, with tier-based access controls enforced throughout the app
**Depends on**: Phase 5
**Requirements**: PAY-01, PAY-02, PAY-03, PAY-04, PAY-05, PAY-06, PAY-07
**Success Criteria** (what must be TRUE):
  1. Free tier enforces limits: 5 saved listings, 2 comparisons, no AI reports
  2. User can subscribe to Pro (NT$199/mo) via Stripe Checkout and immediately access unlimited saves, comparisons, and AI reports
  3. User can purchase a single AI report (NT$99) via Stripe Checkout for one specific listing
  4. Stripe webhooks correctly update user tier and unlock purchased reports without manual intervention
**Plans**: TBD
**UI hint**: yes

Plans:
- [ ] 06-01: TBD

### Phase 7: Observability & Reliability
**Goal**: The system is production-ready with structured logging, failure visibility, rate limiting, and parser regression protection
**Depends on**: Phase 6
**Requirements**: OPS-01, OPS-02, OPS-03, OPS-04
**Success Criteria** (what must be TRUE):
  1. API and worker produce structured logs with request ID tracing; parser failures are viewable in an admin dashboard
  2. Import endpoint is rate-limited (10/day free, unlimited Pro)
  3. Parser regression test suite runs against saved HTML fixtures and catches selector breakage before deployment
**Plans**: TBD

Plans:
- [ ] 07-01: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation & Auth | 0/2 | Not started | - |
| 2. URL Import & Normalization | 0/3 | Not started | - |
| 3. Scoring, Dedup & Price History | 0/2 | Not started | - |
| 4. Collection, Comparison & UI | 0/3 | Not started | - |
| 5. AI Analysis | 0/1 | Not started | - |
| 6. Monetization | 0/1 | Not started | - |
| 7. Observability & Reliability | 0/1 | Not started | - |
