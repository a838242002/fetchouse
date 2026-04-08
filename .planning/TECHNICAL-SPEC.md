# Fetchouse — Technical Specification

> Reference document capturing the full technical design from initial planning.
> This is a durable spec — not a living doc. Update deliberately.
> Generated: 2026-04-08

---

## Table of Contents

1. [Monetization Tier Matrix](#monetization-tier-matrix)
2. [Project Structure](#project-structure)
3. [Database Schema](#database-schema)
4. [API Design](#api-design)
5. [Parser Adapter Design](#parser-adapter-design)
6. [Normalization Rules](#normalization-rules)
7. [Dedupe Strategy](#dedupe-strategy)
8. [Scoring Strategy](#scoring-strategy)
9. [AI Analysis Report Design](#ai-analysis-report-design)
10. [Domain Entities](#domain-entities)
11. [Claude Code Task List](#claude-code-task-list)

---

## Monetization Tier Matrix

| Feature | Free | Pro (NT$199/mo) | Report (NT$99/each) |
|---|---|---|---|
| Import listings by URL | 5/mo | Unlimited | — |
| Parse & normalize | Yes | Yes | — |
| Save & tag listings | 3 saved | Unlimited | — |
| Dedupe detection | Basic | Full | — |
| Price score | Partial | Full | — |
| Compare listings | 2 at a time | Unlimited | — |
| AI analysis report | — | — | One-time purchase |
| Price history tracking | — | Yes | — |
| Watchlist alerts | — | Yes | — |
| Export PDF | — | Yes | — |

**Monetization rollout order:**
1. V1: Soft limits, no payment (build audience)
2. V2: Stripe one-time Report purchase
3. V3: Pro subscription

**Paywall placement:** Every listing detail page shows AI analysis section — blurred with upgrade CTA for free users. Maximum conversion surface.

**Monetization wiring:**
```
Import URL (free, limited)
  → Listing detail (free)
    → Score gauges (free)
      → AI Analysis section (BLURRED for free)
        → [Buy Report NT$99] → Stripe → PDF unlocked
        → [Go PRO NT$199/mo] → Stripe → tier = PRO
          → Unlimited imports
          → Unlimited AI analysis
          → Price change email alerts
          → Comparison up to 10
```

---

## Project Structure

```
fetchouse/
├── apps/
│   ├── web/                          # Next.js 14 frontend
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/page.tsx
│   │   │   │   └── register/page.tsx
│   │   │   ├── (app)/
│   │   │   │   ├── dashboard/page.tsx
│   │   │   │   ├── import/page.tsx
│   │   │   │   ├── listings/
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   └── [id]/
│   │   │   │   │       ├── page.tsx
│   │   │   │   │       └── edit/page.tsx
│   │   │   │   ├── compare/page.tsx
│   │   │   │   └── watchlist/page.tsx
│   │   │   └── layout.tsx
│   │   └── components/
│   │       ├── listing-card.tsx
│   │       ├── score-gauges.tsx
│   │       ├── score-badge.tsx
│   │       ├── dupe-alert.tsx
│   │       ├── import-form.tsx
│   │       ├── analysis-report.tsx
│   │       └── paywall-modal.tsx
│   │
│   ├── api/                          # NestJS API (port 3001)
│   │   └── src/
│   │       ├── auth/
│   │       ├── listings/
│   │       │   ├── listings.controller.ts
│   │       │   ├── listings.service.ts
│   │       │   └── normalization.service.ts
│   │       ├── parser/
│   │       │   ├── parser.controller.ts
│   │       │   └── parser.service.ts
│   │       ├── scoring/
│   │       │   └── scoring.service.ts
│   │       ├── dedupe/
│   │       │   └── dedupe.service.ts
│   │       ├── analysis/
│   │       │   └── analysis.service.ts
│   │       ├── payments/
│   │       │   └── payments.controller.ts
│   │       ├── saved-listings/
│   │       ├── notes/
│   │       ├── tags/
│   │       ├── compare/
│   │       └── district-stats/
│   │
│   └── worker/                       # NestJS BullMQ worker
│       └── src/
│           ├── jobs/
│           │   ├── import-listing.processor.ts
│           │   └── generate-analysis.processor.ts
│           ├── adapters/
│           │   ├── adapter.interface.ts
│           │   ├── fiveninenone.adapter.ts   # 591.com.tw
│           │   ├── sinyi.adapter.ts
│           │   ├── yungching.adapter.ts
│           │   └── facebook.adapter.ts
│           ├── adapter.registry.ts
│           ├── normalization.service.ts
│           ├── dedupe.service.ts
│           ├── scoring.service.ts
│           └── fixtures/             # HTML snapshots for regression tests
│
└── packages/
    ├── db/                           # Drizzle ORM + migrations
    │   ├── src/
    │   │   ├── schema/
    │   │   │   ├── users.ts
    │   │   │   ├── listings.ts
    │   │   │   ├── scores.ts
    │   │   │   ├── analysis.ts
    │   │   │   └── jobs.ts
    │   │   └── index.ts
    │   └── migrations/
    ├── shared/                       # Shared TypeScript types + constants
    │   └── src/
    │       ├── types/
    │       │   ├── listing.ts
    │       │   ├── parser.ts
    │       │   └── score.ts
    │       ├── constants/
    │       │   └── district-prices.ts   # Static median price table
    │       └── utils/
    │           └── price.ts
    └── config/
        ├── eslint.config.js
        └── tsconfig.base.json
```

---

## Database Schema

```sql
-- Enums
CREATE TYPE source_platform AS ENUM ('591', 'sinyi', 'yungching', 'facebook', 'manual');
CREATE TYPE parser_job_status AS ENUM ('queued', 'running', 'parsed', 'normalized', 'failed', 'partial');
CREATE TYPE building_type AS ENUM ('apartment', 'house', 'villa', 'commercial', 'land', 'other');
CREATE TYPE user_tier AS ENUM ('free', 'pro');

-- Users
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         TEXT UNIQUE NOT NULL,
  password_hash TEXT,
  plan          user_tier NOT NULL DEFAULT 'free',
  stripe_id     TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Raw source listing (immutable snapshot)
CREATE TABLE raw_source_listings (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id),
  source_url    TEXT NOT NULL,
  platform      source_platform NOT NULL,
  raw_html      TEXT,
  raw_fields    JSONB NOT NULL DEFAULT '{}',
  parser_version VARCHAR(20),
  parsed_at     TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Normalized listing (canonical model)
CREATE TABLE normalized_listings (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  raw_id              UUID NOT NULL REFERENCES raw_source_listings(id),
  user_id             UUID NOT NULL REFERENCES users(id),
  platform            source_platform NOT NULL,
  source_url          TEXT NOT NULL,
  external_id         TEXT,                    -- platform's own listing ID
  title               TEXT,
  address             TEXT,
  district            TEXT,
  city                TEXT NOT NULL DEFAULT '台北市',
  lat                 NUMERIC(9,6),
  lng                 NUMERIC(9,6),
  price_total_twd     BIGINT,                  -- always in TWD total
  price_per_pin_twd   BIGINT,                  -- TWD per 坪
  size_pin            NUMERIC(8,2),
  size_sqm            NUMERIC(8,2),
  floor               SMALLINT,
  total_floors        SMALLINT,
  building_type       building_type,
  age_years           SMALLINT,
  parking_included    BOOLEAN,
  contact_name        TEXT,
  contact_phone       TEXT,
  description         TEXT,
  image_urls          TEXT[],
  is_partial          BOOLEAN NOT NULL DEFAULT FALSE,  -- FB manual entries
  is_active           BOOLEAN NOT NULL DEFAULT TRUE,
  normalized_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Match/dedupe groups
CREATE TABLE listing_match_groups (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  canonical_id    UUID REFERENCES normalized_listings(id),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE listing_match_members (
  group_id        UUID NOT NULL REFERENCES listing_match_groups(id),
  listing_id      UUID NOT NULL REFERENCES normalized_listings(id),
  match_score     NUMERIC(5,4),
  match_signals   JSONB,
  added_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (group_id, listing_id)
);

-- Price history (written on every re-import if price changed)
CREATE TABLE listing_price_history (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  listing_id  UUID NOT NULL REFERENCES normalized_listings(id),
  price_twd   BIGINT NOT NULL,
  recorded_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Parser jobs
CREATE TABLE parser_jobs (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id),
  raw_id        UUID REFERENCES raw_source_listings(id),
  url           TEXT NOT NULL,
  status        parser_job_status NOT NULL DEFAULT 'queued',
  attempt_count SMALLINT NOT NULL DEFAULT 0,
  started_at    TIMESTAMPTZ,
  completed_at  TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Parser failure log
CREATE TABLE parser_failure_logs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id      UUID NOT NULL REFERENCES parser_jobs(id),
  error_type  TEXT NOT NULL,
  error_msg   TEXT,
  stack_trace TEXT,
  raw_html    TEXT,              -- first 50KB of page HTML
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Scores
CREATE TABLE listing_scores (
  id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  listing_id         UUID NOT NULL UNIQUE REFERENCES normalized_listings(id),
  price_score        SMALLINT,    -- 0-100: 100 = very reasonable vs district avg
  completeness_score SMALLINT,    -- 0-100: fields filled
  risk_score         SMALLINT,    -- 0-100: 100 = high risk
  watch_flags        TEXT[],      -- e.g. ["no_contact","old_building","ground_floor"]
  scoring_version    VARCHAR(20),
  scored_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- AI analysis reports
CREATE TABLE listing_analyses (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  listing_id     UUID NOT NULL REFERENCES normalized_listings(id),
  user_id        UUID NOT NULL REFERENCES users(id),
  report_type    TEXT NOT NULL,  -- 'single' | 'compare'
  model_used     TEXT,
  prompt_version VARCHAR(20),
  content_md     TEXT,
  content_json   JSONB,
  pdf_url        TEXT,
  paid           BOOLEAN NOT NULL DEFAULT FALSE,
  stripe_session TEXT,
  generated_at   TIMESTAMPTZ,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- User saved listings
CREATE TABLE user_saved_listings (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  listing_id  UUID NOT NULL REFERENCES normalized_listings(id),
  saved_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(user_id, listing_id)
);

-- User notes
CREATE TABLE user_notes (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  listing_id  UUID NOT NULL REFERENCES normalized_listings(id),
  body        TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Tags
CREATE TABLE listing_tags (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  listing_id  UUID NOT NULL REFERENCES normalized_listings(id),
  tag         VARCHAR(50) NOT NULL,
  UNIQUE(user_id, listing_id, tag)
);

-- Indexes
CREATE INDEX idx_normalized_listings_user         ON normalized_listings(user_id);
CREATE INDEX idx_normalized_listings_city_district ON normalized_listings(city, district);
CREATE INDEX idx_normalized_listings_price         ON normalized_listings(price_total_twd);
CREATE INDEX idx_listing_scores_listing            ON listing_scores(listing_id);
CREATE INDEX idx_parser_jobs_user_status           ON parser_jobs(user_id, status);
CREATE INDEX idx_user_saved_listings_user          ON user_saved_listings(user_id);
```

---

## API Design

```
# Auth
POST   /api/auth/register              { email, password }
POST   /api/auth/login                 { email, password } → { token }
POST   /api/auth/logout
GET    /api/auth/me

# Listings — import
POST   /api/listings/import            { url } → { jobId }
GET    /api/parser/jobs/:id            → { status, listingId? }

# Listings — CRUD
GET    /api/listings                   ?city=&district=&minPrice=&maxPrice=&page=&limit=
GET    /api/listings/:id               → listing + score + match group
PUT    /api/listings/:id               { manual fields } (partial listings)
DELETE /api/listings/:id

# Scores
GET    /api/listings/:id/scores
POST   /api/listings/:id/recompute-scores

# Duplicates
GET    /api/listings/:id/duplicates

# Saved listings
GET    /api/saved
POST   /api/saved/:listingId
DELETE /api/saved/:listingId

# Notes
POST   /api/listings/:id/notes         { body }
PUT    /api/notes/:noteId              { body }
DELETE /api/notes/:noteId

# Tags
POST   /api/listings/:id/tags          { tag }
DELETE /api/listings/:id/tags/:tag

# Compare
POST   /api/compare                    { listingIds: string[] } → comparison matrix

# Analysis
POST   /api/listings/:id/analysis      trigger AI generation (gated)
GET    /api/listings/:id/analysis

# District stats
GET    /api/district-stats             ?city=&district= → { medianPricePerPin, sampleCount }

# Payments
POST   /api/payments/report/:listingId  → Stripe checkout session
POST   /api/payments/subscribe          → Stripe checkout session
POST   /api/webhooks/stripe             (Stripe webhook handler)
```

---

## Parser Adapter Design

```typescript
// packages/shared/src/types/parser.ts

export type SourcePlatform = '591' | 'sinyi' | 'yungching' | 'facebook' | 'manual'

export interface RawExtractedFields {
  title?: string
  price?: number
  priceUnit?: 'wan' | 'total' | 'per_pin'   // 萬 | full TWD | per 坪
  address?: string
  district?: string
  city?: string
  sizePin?: number       // 坪
  sizeSqm?: number       // m²
  floor?: string         // raw string e.g. "3" or "3/12"
  totalFloors?: number
  buildingType?: string
  ageYears?: number
  parkingIncluded?: boolean
  contactName?: string
  contactPhone?: string
  description?: string
  imageUrls?: string[]
  externalId?: string    // listing ID on source platform
  rawHtml?: string       // first 50KB
  isPartial?: boolean    // true for FB manual entries
  extractedAt: Date
}

export interface ParserAdapter {
  name: SourcePlatform
  urlPattern: RegExp
  canHandle(url: string): boolean
  extract(page: Page, url: string): Promise<RawExtractedFields>
}
```

**Adapter registry:**
```typescript
// apps/worker/src/adapter.registry.ts
const ADAPTERS: ParserAdapter[] = [
  new Adapter591(),
  new SinyiAdapter(),
  new YungChingAdapter(),
  new FacebookAdapter(),
]

export function getAdapter(url: string): ParserAdapter {
  const adapter = ADAPTERS.find(a => a.canHandle(url))
  if (!adapter) throw new UnsupportedSourceError(url)
  return adapter
}
```

**URL patterns:**
```typescript
591:       /591\.com\.tw\/home\/house\/detail/
Sinyi:     /sinyi\.com\.tw\/(zh-tw\/)?屋子|house/
YungChing: /yungching\.com\.tw\/sell/
Facebook:  /facebook\.com\/(groups|marketplace)/
```

**Facebook adapter strategy (V1):**
- `canHandle()` returns true for facebook.com URLs
- Playwright tries to load page; most fail due to login wall
- On failure: return `{ isPartial: true, rawHtml: null }`
- Frontend: show manual field completion form
- User fills in fields → saved as `source = 'manual'`, `is_partial = false`

---

## Normalization Rules

```typescript
// Price: always store as integer TWD total
function normalizePriceTwd(raw: RawExtractedFields): number | null {
  if (!raw.price) return null
  switch (raw.priceUnit) {
    case 'wan':    return Math.round(raw.price * 10_000)      // 1280萬 → 12,800,000
    case 'total':  return Math.round(raw.price)               // already TWD
    case 'per_pin':
      if (!raw.sizePin) return null
      return Math.round(raw.price * 10_000 * raw.sizePin)     // 35萬/坪 × size
    default:       return Math.round(raw.price * 10_000)      // assume 萬
  }
}

// Size: always store both 坪 and m²
const PIN_TO_SQM = 3.305785
function normalizeSizePin(raw: RawExtractedFields): number | null {
  if (raw.sizePin) return raw.sizePin
  if (raw.sizeSqm) return raw.sizeSqm / PIN_TO_SQM
  return null
}

// Floor: parse "3/12" or "3" strings
function normalizeFloor(raw: string | undefined): { floor: number | null, totalFloors: number | null } {
  if (!raw) return { floor: null, totalFloors: null }
  const match = raw.match(/^(\d+)\s*\/\s*(\d+)$/)
  if (match) return { floor: parseInt(match[1]), totalFloors: parseInt(match[2]) }
  const single = parseInt(raw)
  return { floor: isNaN(single) ? null : single, totalFloors: null }
}

// Price per 坪
function computePricePerPin(priceTwd: number | null, sizePin: number | null): number | null {
  if (!priceTwd || !sizePin) return null
  return Math.round(priceTwd / sizePin)
}
```

---

## Dedupe Strategy

**Signal matrix:**

| Signal | Weight | Method |
|---|---|---|
| Exact source URL match | Definitive (1.0) | String equality |
| Same platform external_id | Definitive (1.0) | Platform ID match |
| Same normalized phone | 0.90 | Strip +886/0, compare digits |
| Exact address string match | 0.85 | Normalized string equality |
| City + district + size ±5% | 0.70 | Range query + threshold |
| Price ±3% + same district | 0.60 | Range query + threshold |

**Algorithm:**
```typescript
// On each new NormalizedListing insert:
async function assignMatchGroup(listing: NormalizedListing) {
  // 1. Query candidates: same city + district + size within 10%
  const candidates = await db.query(`
    SELECT id FROM normalized_listings
    WHERE city = $1
      AND district = $2
      AND size_pin BETWEEN $3 * 0.9 AND $3 * 1.1
      AND id != $4
    LIMIT 50
  `, [listing.city, listing.district, listing.sizePin, listing.id])

  // 2. Score each candidate
  let bestMatch = { id: null, score: 0 }
  for (const candidate of candidates) {
    const score = computeMatchScore(listing, candidate)
    if (score > bestMatch.score) bestMatch = { id: candidate.id, score }
  }

  // 3. Assign to group or create new
  if (bestMatch.score >= 0.70) {
    const existingGroup = await findGroupForListing(bestMatch.id)
    await addToGroup(existingGroup?.id ?? await createGroup(), listing.id, bestMatch.score)
  } else {
    await createGroup(listing.id)  // singleton group
  }
}
```

---

## Scoring Strategy

**Completeness Score (0-100):**
```typescript
const FIELD_WEIGHTS = {
  price_total_twd: 25,
  address:         20,
  size_pin:        15,
  age_years:       10,
  floor:           10,
  contact_phone:   10,
  image_urls:       5,   // > 0 images
  total_floors:     5,
}
// score = sum of weights for non-null fields
```

**Price Score (0-100, 100 = very reasonable):**
```typescript
// 1. Look up district median from DISTRICT_PRICE_TABLE
// 2. Compute deviation from median
// 3. Map deviation to score:
//    ≤ -20% below median → 90-100 (excellent value)
//    -20% to -5%         → 70-89  (good value)
//    ±5%                 → 50-69  (fair)
//    +5% to +20%         → 25-49  (expensive)
//    > +20% above median → 0-24   (very expensive)
//    no price or no data → null   (unknown)
```

**Risk Score (0-100, 100 = highest risk):**
```typescript
const RISK_FLAGS = [
  { flag: 'no_price',          weight: 30, check: l => !l.price_total_twd },
  { flag: 'no_contact',        weight: 20, check: l => !l.contact_phone },
  { flag: 'price_too_low',     weight: 25, check: l => (l.price_score ?? 100) < 20 },
  { flag: 'building_over_40y', weight: 15, check: l => (l.age_years ?? 0) > 40 },
  { flag: 'pre_921',           weight: 20, check: l => (l.age_years ?? 0) > 25 },  // before 1999 earthquake code
  { flag: 'ground_floor',      weight: 10, check: l => l.floor === 1 },
  { flag: 'top_floor',         weight:  5, check: l => l.floor === l.total_floors },
  { flag: 'no_images',         weight: 10, check: l => (l.image_urls?.length ?? 0) === 0 },
]
// risk_score = Math.min(100, sum of triggered flag weights)
```

**District price table structure:**
```typescript
// packages/shared/src/constants/district-prices.ts
export const DISTRICT_PRICE_TABLE: Record<string, Record<string, number>> = {
  '台北市': {
    '大安區': 1_400_000,   // NT$ per 坪
    '信義區': 1_350_000,
    '中山區': 1_100_000,
    '松山區': 1_050_000,
    '內湖區':   750_000,
    '文山區':   600_000,
    '士林區':   700_000,
    '北投區':   550_000,
    '南港區':   750_000,
    '中正區': 1_100_000,
    '大同區':   750_000,
    '萬華區':   700_000,
  },
  '新北市': {
    '板橋區':   550_000,
    '新莊區':   480_000,
    '中和區':   500_000,
    '永和區':   600_000,
    '三重區':   450_000,
    '新店區':   550_000,
    '土城區':   420_000,
    '蘆洲區':   380_000,
    '樹林區':   320_000,
    '汐止區':   380_000,
    '淡水區':   300_000,
    '三峽區':   260_000,
  }
  // Expand as needed
}
```

---

## AI Analysis Report Design

**Report structure (Traditional Chinese output):**
```
## 物件分析報告

### 基本摘要
[2-3 sentence summary of the listing]

### 價格評估
[Price vs district median, percentile rank, verdict: 合理/偏高/偏低]

### 優點
- [Pro 1]
- [Pro 2]
- [Pro 3]

### 風險與注意事項
- [Risk/flag 1 with explanation]
- [Risk/flag 2]

### 建議行動
[Buy/watch/avoid with concrete next steps]

### 免責聲明
[Standard disclaimer — not financial advice]
```

**Prompt template:**
```typescript
function buildAnalysisPrompt(
  listing: NormalizedListing,
  score: ListingScore,
  districtMedian: number | null
): string {
  return `
你是台灣房地產分析師。請分析以下物件並以繁體中文生成決策支援報告。

物件資料：
- 地址：${listing.address ?? '未提供'}（${listing.district ?? ''}，${listing.city}）
- 總價：${listing.priceTotalTwd ? `NT$${listing.priceTotalTwd.toLocaleString()}（${Math.round(listing.priceTotalTwd / 10000)}萬）` : '未提供'}
- 每坪單價：${listing.pricePerPinTwd ? `NT$${listing.pricePerPinTwd.toLocaleString()}` : '未提供'}
- 坪數：${listing.sizePin ?? '未提供'} 坪
- 樓層：${listing.floor ?? '?'}/${listing.totalFloors ?? '?'}
- 屋齡：${listing.ageYears ?? '未提供'} 年
- 型態：${listing.buildingType ?? '未提供'}
- 停車位：${listing.parkingIncluded == null ? '未提供' : listing.parkingIncluded ? '含' : '不含'}

區域行情：
${districtMedian ? `- ${listing.district}區域中位數單價：NT$${districtMedian.toLocaleString()}/坪` : '- 無區域行情資料'}

評分：
- 完整度：${score.completenessScore}/100
- 價格合理性：${score.priceScore != null ? `${score.priceScore}/100` : '無資料'}
- 風險評分：${score.riskScore}/100
- 風險標記：${score.watchFlags.length > 0 ? score.watchFlags.join('、') : '無'}

物件描述（節錄）：
${listing.description?.slice(0, 800) ?? '無描述'}

請輸出結構化分析報告，包含：基本摘要、價格評估、優點、風險與注意事項、建議行動、免責聲明。
`
}
```

---

## Domain Entities

| Entity | Purpose |
|---|---|
| `RawSourceListing` | Immutable snapshot of parsed page HTML + extracted fields |
| `NormalizedListing` | Canonical listing record in common schema |
| `ListingMatchGroup` | Groups of listings identified as the same property |
| `ListingMatchMember` | Join table: listing ↔ match group with match score |
| `ListingPriceHistory` | Price changes over time per listing |
| `ParserJob` | Tracks parse job lifecycle: queued → running → success/fail |
| `ParserFailureLog` | Error details + HTML snapshot for failed jobs |
| `ListingScore` | Computed scores (price, completeness, risk) + watch flags |
| `ListingAnalysis` | AI-generated analysis report + PDF URL |
| `UserSavedListing` | User's saved listing collection |
| `UserNote` | Free-text notes per listing per user |
| `ListingTag` | User-defined tags per listing |

---

## Claude Code Task List

Each task is sized for ≤ 2 hours solo execution. Execute in order within each phase.

### Phase 1 — Monorepo & Architecture Setup

```
[ ] T1.01  Init pnpm monorepo + Turborepo (turbo.json, pnpm-workspace.yaml)
[ ] T1.02  Scaffold apps/api: NestJS + health endpoint (port 3001)
[ ] T1.03  Scaffold apps/web: Next.js 14 App Router + Tailwind + shadcn/ui
[ ] T1.04  Scaffold apps/worker: NestJS + BullMQ consumer + Playwright install
[ ] T1.05  Create packages/shared with all domain TypeScript interfaces
[ ] T1.06  Create packages/db with Drizzle ORM config + connection
[ ] T1.07  Write all DB migrations (users, listings, jobs, scores, analysis, saved, notes, tags)
[ ] T1.08  Docker Compose: postgres:16 + redis:7 + pgAdmin
[ ] T1.09  Configure Turborepo dev pipeline (pnpm dev starts all apps)
[ ] T1.10  Add .env.example with all required keys documented
```

### Phase 2 — Auth

```
[ ] T2.01  NestJS JWT auth module: register + login + JWT strategy
[ ] T2.02  bcrypt password hashing + user creation service
[ ] T2.03  AuthGuard + CurrentUser decorator
[ ] T2.04  GET /auth/me endpoint
[ ] T2.05  Next.js login page + register page (React Hook Form)
[ ] T2.06  Client-side auth state (zustand or context + localStorage JWT)
```

### Phase 3 — Parser Infrastructure

```
[ ] T3.01  BullMQ ImportListingQueue setup in api
[ ] T3.02  POST /listings/import endpoint: validate URL → enqueue → return jobId
[ ] T3.03  GET /parser/jobs/:id status polling endpoint
[ ] T3.04  Worker: BullMQ consumer for ImportListingQueue
[ ] T3.05  base adapter: Playwright launch, page load, timeout, retry logic
[ ] T3.06  adapter.registry.ts: URL pattern matching + adapter lookup
[ ] T3.07  591 adapter: extract title, price, address, size, floor, age, images
[ ] T3.08  Sinyi adapter: extract equivalent fields (try JSON-LD first)
[ ] T3.09  YungChing adapter: extract equivalent fields (try JSON-LD first)
[ ] T3.10  Facebook adapter: attempt parse, return partial=true on login wall
[ ] T3.11  ParserJob + RawSourceListing persistence in worker
[ ] T3.12  ParserFailureLog: save error + HTML snapshot on failure
[ ] T3.13  Playwright stealth plugin integration in all adapters
```

### Phase 4 — Normalization, Storage & Schema

```
[ ] T4.01  NormalizationService: RawExtractedFields → NormalizedListing
[ ] T4.02  Price normalization: 萬/total/per-ping → integer TWD
[ ] T4.03  Floor parsing: "3/12" → floor: 3, total_floors: 12
[ ] T4.04  Size normalization: m² ↔ 坪 conversion
[ ] T4.05  Wire normalization into worker post-parse
[ ] T4.06  Price history: write ListingPriceHistory on re-import if price changed
[ ] T4.07  Manual listing entry endpoint: PUT /listings/:id for partial fields
```

### Phase 5 — Dedupe & Scoring

```
[ ] T5.01  District price table: 24 Taipei + New Taipei districts with median prices
[ ] T5.02  CompletenessScore: weighted field presence (0-100)
[ ] T5.03  PriceScore: deviation from district median (0-100)
[ ] T5.04  RiskScore: flag-based (no_price, no_contact, old_building, etc.)
[ ] T5.05  ScoringService: computeAllScores(listing) → ListingScore
[ ] T5.06  DedupeService: candidate query + match score + group assignment
[ ] T5.07  Wire scoring → dedupe into worker pipeline (after normalization)
[ ] T5.08  POST /listings/:id/recompute-scores endpoint
[ ] T5.09  GET /district-stats endpoint
```

### Phase 6 — API & Frontend MVP

```
[ ] T6.01  NestJS listings CRUD: GET /listings (filters + pagination)
[ ] T6.02  GET /listings/:id with scores + match group
[ ] T6.03  Saved listings CRUD endpoints
[ ] T6.04  Notes + tags CRUD endpoints
[ ] T6.05  POST /compare: join 2-5 listings into comparison matrix
[ ] T6.06  Next.js import page: URL form + job polling (2s interval) + redirect
[ ] T6.07  Listing detail page: all fields + score gauges + notes/tags + dupe alert
[ ] T6.08  Listings browse page: card grid + city/district/price filters
[ ] T6.09  Compare page: side-by-side table, highlight best/worst per field
[ ] T6.10  Dashboard page: saved listings grid + quick import box
[ ] T6.11  Score badge component: color-coded (green/yellow/red) with tooltip
[ ] T6.12  Duplicate alert banner: "Also listed on [platform] — [price diff]"
[ ] T6.13  Manual field form: for partial (FB) listings
```

### Phase 7 — AI Analysis Report

```
[ ] T7.01  AnalysisService: Claude API (claude-sonnet-4-6) call + parse structured response
[ ] T7.02  Prompt builder: inject listing fields + score + district median
[ ] T7.03  POST /listings/:id/analysis: tier gate + trigger generation
[ ] T7.04  GET /listings/:id/analysis: return result
[ ] T7.05  Analysis display component: Markdown renderer + section headings
[ ] T7.06  Paywall overlay: blur + upgrade CTA for free users
[ ] T7.07  Stripe Checkout: one-time report purchase (NT$99)
[ ] T7.08  Stripe webhook: payment success → trigger analysis generation
[ ] T7.09  Stripe Checkout: Pro subscription (NT$199/mo)
[ ] T7.10  PDF generation: @react-pdf/renderer → upload to R2 → save pdf_url
```

### Phase 8 — Observability & Hardening

```
[ ] T8.01  Pino structured logging in api + worker (with request ID tracing)
[ ] T8.02  BullMQ retry: 3 retries with exponential backoff
[ ] T8.03  Rate limiting: 10 imports/day free, unlimited pro (@nestjs/throttler)
[ ] T8.04  Usage tracking: imports_today counter in Redis
[ ] T8.05  Admin parser health page: success rate per adapter, recent failures
[ ] T8.06  Fixture-based parser regression tests: saved HTML → assert fields
[ ] T8.07  Sentry integration: worker + api, tagged by source platform
[ ] T8.08  Docker production Dockerfiles for all 3 apps (Playwright-ready)
[ ] T8.09  Daily price-check job (PRO): re-parse saved listings, email on change
[ ] T8.10  Deploy guide: Railway or Fly.io step-by-step
```

---

## Frontend Page Map

```
/                     Landing page (value prop, URL import box)
/dashboard            Saved listings grid + quick import CTA
/import               Step-by-step URL import flow
/listings             Browse all imported listings (filters)
/listings/[id]        Full listing detail + scores + analysis
/listings/[id]/edit   Manual field completion (FB / partial)
/compare              Side-by-side comparison (up to 5)
/watchlist            Price tracking + change history
/account              Tier status + billing + usage
/auth/login
/auth/register
/admin/parsers        (internal) Parser health dashboard
```

---

*Generated: 2026-04-08 | Version: 1.0*
