# Requirements: Fetchouse

**Defined:** 2026-04-08
**Core Value:** A buyer pastes a listing URL and gets back an instant, structured analysis — with risk flags, price scoring, and AI recommendations — that no single listing platform provides.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Infrastructure

- [ ] **INFRA-01**: Turborepo monorepo boots all apps with `pnpm dev` (web, api, worker)
- [ ] **INFRA-02**: PostgreSQL and Redis run via Docker Compose
- [ ] **INFRA-03**: Database migrations run cleanly and produce all required tables
- [ ] **INFRA-04**: Worker consumes BullMQ jobs from Redis
- [ ] **INFRA-05**: Shared packages (db, types) are importable from all apps

### Authentication

- [ ] **AUTH-01**: User can register with email and password
- [ ] **AUTH-02**: User can log in and receive a JWT session
- [ ] **AUTH-03**: User session persists across browser refresh
- [ ] **AUTH-04**: API endpoints are protected by auth guard

### URL Import & Parsing

- [ ] **PARSE-01**: User can paste a 591.com.tw listing URL and trigger a parse job
- [ ] **PARSE-02**: User can paste a Sinyi Realty listing URL and trigger a parse job
- [ ] **PARSE-03**: User can paste a YungChing Realty listing URL and trigger a parse job
- [ ] **PARSE-04**: User can paste a Facebook housing post URL; if parse fails, shown a manual field form
- [ ] **PARSE-05**: Parser extracts title, price, address, district, city, size, floor, age, building type, images, contact info
- [ ] **PARSE-06**: User sees real-time job status (pending, running, success, failed) via polling
- [ ] **PARSE-07**: Failed parse creates a failure log with error details and HTML snapshot
- [ ] **PARSE-08**: Parser retries up to 3 times with exponential backoff before marking as failed
- [ ] **PARSE-09**: User can manually enter all listing fields when parser fails or returns partial data

### Normalization

- [ ] **NORM-01**: Price is always stored as integer TWD total (handles 萬, total, per-ping formats)
- [ ] **NORM-02**: Size is stored in both 坪 and m² (auto-converted)
- [ ] **NORM-03**: Floor is parsed from strings like "3/12" into floor and total_floors integers
- [ ] **NORM-04**: City and district are extracted and normalized from address strings
- [ ] **NORM-05**: All parsed listings produce a NormalizedListing record in canonical schema

### Scoring

- [ ] **SCORE-01**: Each listing receives a completeness score (0-100) based on filled fields
- [ ] **SCORE-02**: Each listing receives a price score (0-100) based on deviation from district median NT$/坪
- [ ] **SCORE-03**: Each listing receives a risk score (0-100) with individual risk flag breakdown
- [ ] **SCORE-04**: Risk flags include: no_price, no_contact, pre_921 building (pre-1999), pre_1975 building, ground floor, top floor, leasehold (地上權), no_images
- [ ] **SCORE-05**: District median price table covers 12 Taipei districts + 12 New Taipei districts
- [ ] **SCORE-06**: Score gauges are displayed on listing detail page (color-coded green/yellow/red)

### Deduplication

- [ ] **DEDUP-01**: Listings are matched across sources using address, price, size, and contact signals
- [ ] **DEDUP-02**: Matched listings are grouped into a ListingMatchGroup with a match confidence score
- [ ] **DEDUP-03**: Listing detail page shows a duplicate alert when matches exist (e.g. "Also on Sinyi — NT$20萬 cheaper")

### Collection Management

- [ ] **COLL-01**: User can save a listing to their collection
- [ ] **COLL-02**: User can remove a listing from their collection
- [ ] **COLL-03**: User can add free-text notes to any listing
- [ ] **COLL-04**: User can add/remove tags to any listing (freeform string tags)
- [ ] **COLL-05**: User can set a status label per listing (Saved, Viewing Scheduled, Visited, Offer Made, Rejected, Purchased)
- [ ] **COLL-06**: Dashboard shows saved listings with score badges and status labels
- [ ] **COLL-07**: User can filter saved listings by district, price range, status, and tags

### Comparison

- [ ] **COMP-01**: User can select 2-5 listings for side-by-side comparison
- [ ] **COMP-02**: Comparison table shows all key fields with best/worst highlighted per metric
- [ ] **COMP-03**: Comparison includes score gauges per listing

### AI Analysis

- [ ] **AI-01**: User can generate an AI analysis report for a single listing
- [ ] **AI-02**: Report includes: summary, price assessment, pros, risks, recommended actions (all in Traditional Chinese)
- [ ] **AI-03**: Report uses listing data + all three scores + district median as structured input
- [ ] **AI-04**: Free users see a blurred/locked analysis section with upgrade CTA
- [ ] **AI-05**: Pro users can generate reports unlimited
- [ ] **AI-06**: Free users can purchase a single report via Stripe (NT$99)

### Monetization

- [ ] **PAY-01**: Stripe integration supports NT$ (TWD zero-decimal currency)
- [ ] **PAY-02**: Free tier: 5 saved listings, 2 comparisons at a time, no AI reports
- [ ] **PAY-03**: Pro tier (NT$199/mo): unlimited saved, unlimited comparisons, unlimited AI reports
- [ ] **PAY-04**: Report tier (NT$99 one-time): unlocks single AI report for one listing
- [ ] **PAY-05**: User can subscribe to Pro via Stripe Checkout
- [ ] **PAY-06**: User can purchase a report via Stripe Payment Intent / Checkout
- [ ] **PAY-07**: Stripe webhooks update user tier and unlock purchased reports

### Price History

- [ ] **HIST-01**: Re-importing a previously imported URL detects the existing listing
- [ ] **HIST-02**: If price changed on re-import, a new ListingPriceHistory record is created
- [ ] **HIST-03**: Listing detail page shows price change history (date + price + delta)

### Frontend

- [ ] **UI-01**: Landing page with value proposition and URL import box
- [ ] **UI-02**: Import flow: paste URL → show progress → redirect to listing detail
- [ ] **UI-03**: Listing detail page: all fields, score gauges, notes, tags, status, dupe alert, AI report section
- [ ] **UI-04**: Listings browse page: card grid with score badges, filters
- [ ] **UI-05**: Compare page: side-by-side column layout
- [ ] **UI-06**: Dashboard: saved listings overview with quick import
- [ ] **UI-07**: Mobile-responsive layout (usable on iPhone)
- [ ] **UI-08**: Auth pages: login, register

### Observability & Reliability

- [ ] **OPS-01**: Structured logging in api and worker (with request ID tracing)
- [ ] **OPS-02**: Parser failure logs viewable in admin dashboard
- [ ] **OPS-03**: Rate limiting on import endpoint (10/day free, unlimited pro)
- [ ] **OPS-04**: Parser regression tests against saved HTML fixtures

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Enhanced Risk Intelligence

- **RISK-V2-01**: Proximity taboo detection via geocoding + POI database (殯儀館, factories, high-voltage towers)
- **RISK-V2-02**: Flooding zone detection based on government open data

### Notifications

- **NOTF-01**: Daily price-check job re-parses saved listings for Pro users
- **NOTF-02**: Email notification when saved listing price changes

### Export & Sharing

- **SHARE-01**: Export listing analysis to PDF
- **SHARE-02**: Generate shareable read-only link for a listing report (30-day expiry)

### Collection Organization

- **ORG-01**: Collection folders / boards for grouping listings
- **ORG-02**: Batch re-import all saved listings to check freshness

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Full-site crawling / batch import | V1 is URL-paste only; scraping at scale violates TOS and risks legal exposure |
| Official API integrations | No official APIs exist for 591, Sinyi, or YungChing |
| Live market price feed | No reliable source; static district table is sufficient for V1 scoring |
| Mobile native app | Web-first; responsive layout covers mobile use case |
| Multi-user / team workspace | Solo buyer use case; adds 3x complexity |
| Agent/seller contact flow | Turns product into lead-gen marketplace; legal exposure |
| Mortgage calculator | Every bank and 591 already has one; zero differentiation |
| AI chat / conversational interface | Structured report is faster and more actionable than open-ended chat |
| Rental listings | Different schema, pricing logic, and user journey; doubles domain complexity |
| Agent ratings / reviews | UGC moderation, defamation risk, gaming incentives |
| Map-based listing browser | Fetchouse analyzes listings users bring, not a listing inventory to browse |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01 | Phase 1 | Pending |
| INFRA-02 | Phase 1 | Pending |
| INFRA-03 | Phase 1 | Pending |
| INFRA-04 | Phase 1 | Pending |
| INFRA-05 | Phase 1 | Pending |
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| PARSE-01 | Phase 2 | Pending |
| PARSE-02 | Phase 2 | Pending |
| PARSE-03 | Phase 2 | Pending |
| PARSE-04 | Phase 2 | Pending |
| PARSE-05 | Phase 2 | Pending |
| PARSE-06 | Phase 2 | Pending |
| PARSE-07 | Phase 2 | Pending |
| PARSE-08 | Phase 2 | Pending |
| PARSE-09 | Phase 2 | Pending |
| NORM-01 | Phase 2 | Pending |
| NORM-02 | Phase 2 | Pending |
| NORM-03 | Phase 2 | Pending |
| NORM-04 | Phase 2 | Pending |
| NORM-05 | Phase 2 | Pending |
| SCORE-01 | Phase 3 | Pending |
| SCORE-02 | Phase 3 | Pending |
| SCORE-03 | Phase 3 | Pending |
| SCORE-04 | Phase 3 | Pending |
| SCORE-05 | Phase 3 | Pending |
| SCORE-06 | Phase 3 | Pending |
| DEDUP-01 | Phase 3 | Pending |
| DEDUP-02 | Phase 3 | Pending |
| DEDUP-03 | Phase 3 | Pending |
| COLL-01 | Phase 4 | Pending |
| COLL-02 | Phase 4 | Pending |
| COLL-03 | Phase 4 | Pending |
| COLL-04 | Phase 4 | Pending |
| COLL-05 | Phase 4 | Pending |
| COLL-06 | Phase 4 | Pending |
| COLL-07 | Phase 4 | Pending |
| COMP-01 | Phase 4 | Pending |
| COMP-02 | Phase 4 | Pending |
| COMP-03 | Phase 4 | Pending |
| AI-01 | Phase 5 | Pending |
| AI-02 | Phase 5 | Pending |
| AI-03 | Phase 5 | Pending |
| AI-04 | Phase 5 | Pending |
| AI-05 | Phase 5 | Pending |
| AI-06 | Phase 5 | Pending |
| PAY-01 | Phase 6 | Pending |
| PAY-02 | Phase 6 | Pending |
| PAY-03 | Phase 6 | Pending |
| PAY-04 | Phase 6 | Pending |
| PAY-05 | Phase 6 | Pending |
| PAY-06 | Phase 6 | Pending |
| PAY-07 | Phase 6 | Pending |
| HIST-01 | Phase 3 | Pending |
| HIST-02 | Phase 3 | Pending |
| HIST-03 | Phase 4 | Pending |
| UI-01 | Phase 4 | Pending |
| UI-02 | Phase 4 | Pending |
| UI-03 | Phase 4 | Pending |
| UI-04 | Phase 4 | Pending |
| UI-05 | Phase 4 | Pending |
| UI-06 | Phase 4 | Pending |
| UI-07 | Phase 4 | Pending |
| UI-08 | Phase 4 | Pending |
| OPS-01 | Phase 7 | Pending |
| OPS-02 | Phase 7 | Pending |
| OPS-03 | Phase 7 | Pending |
| OPS-04 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 62 total
- Mapped to phases: 62
- Unmapped: 0

---
*Requirements defined: 2026-04-08*
*Last updated: 2026-04-08 after initial definition*
