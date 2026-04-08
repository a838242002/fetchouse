# Architecture Research

**Domain:** Web scraping + normalization pipeline with AI analysis (Taiwan property intelligence)
**Researched:** 2026-04-08
**Confidence:** HIGH (NestJS/BullMQ/Playwright patterns), MEDIUM (SSE streaming approach), HIGH (PostgreSQL JSONB versioning)

---

## Standard Architecture

### System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Next.js App (web)                                         │  │
│  │  · URL paste form    · Listing detail page                 │  │
│  │  · Job status poll   · AI analysis stream                  │  │
│  │  · Compare view      · React Query + SSE                   │  │
│  └──────────────────────────┬─────────────────────────────────┘  │
└─────────────────────────────┼────────────────────────────────────┘
                              │ HTTPS / SSE
┌─────────────────────────────┼────────────────────────────────────┐
│                        API LAYER                                 │
│  ┌──────────────────────────▼─────────────────────────────────┐  │
│  │  NestJS API (apps/api)                                     │  │
│  │  · /listings (REST)  · /jobs/:id/status (poll)             │  │
│  │  · /listings/:id/analyze (SSE)                             │  │
│  │  · Auth (Clerk/JWT)  · Stripe webhooks                     │  │
│  └──┬─────────────────────────────────────────────────────────┘  │
│     │ BullMQ enqueue                                             │
│  ┌──▼────────────────────────────────────────────────────────┐   │
│  │  BullMQ Queues (Redis)                                    │   │
│  │  · parse-queue       · normalize-queue                    │   │
│  │  · score-queue       · (no ai-queue — on-demand only)     │   │
│  └──┬────────────────────────────────────────────────────────┘   │
└─────┼──────────────────────────────────────────────────────────  ┘
      │ worker pull
┌─────┼──────────────────────────────────────────────────────────  ┐
│                       WORKER LAYER                               │
│  ┌──▼────────────────────────────────────────────────────────┐   │
│  │  NestJS Worker (apps/worker)  — same repo, separate proc  │   │
│  │  · ParseProcessor     (Playwright, ~5-30s per URL)        │   │
│  │  · NormalizeProcessor (pure transform, <100ms)            │   │
│  │  · DedupeProcessor    (DB lookup, ~200ms)                 │   │
│  │  · ScoreProcessor     (sync rule engine, <50ms)           │   │
│  └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────-┘
                              │
┌─────────────────────────────┼────────────────────────────────────┐
│                        DATA LAYER                                │
│  ┌──────────────┐  ┌────────▼──────┐  ┌────────────────────┐    │
│  │  PostgreSQL  │  │  Redis        │  │  (Future) S3/R2    │    │
│  │  · listings  │  │  · BullMQ     │  │  · screenshots     │    │
│  │  · raw_jobs  │  │  · job cache  │  │    (skip in V1)    │    │
│  │  · users     │  │  · rate limit │  │                    │    │
│  └──────────────┘  └───────────────┘  └────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Implementation |
|-----------|----------------|----------------|
| Next.js web | URL paste UI, listing display, compare, AI report rendering | App Router, React Query, SSE reader |
| NestJS API | HTTP endpoints, auth, enqueue jobs, serve job status, proxy SSE for AI | NestJS modules, Guard, Controller |
| NestJS Worker | Pull jobs from BullMQ, execute parse/normalize/dedupe/score | BullMQ `@Processor`, separate process |
| BullMQ (Redis) | Job queue, retry, backoff, chained job flows | Redis-backed, managed via `@nestjs/bullmq` |
| PostgreSQL | Canonical listings store, raw_payload JSONB, user data | Drizzle ORM, pgvector (future) |
| Redis (session) | BullMQ transport, rate limiting, optional job-status cache | Upstash or Railway Redis |

---

## Question-by-Question Analysis

### 1. Parser Worker Isolation

**Decision: Separate process, same monorepo (`apps/worker`), same Railway service initially.**

The Playwright worker MUST run in a separate Node.js process from the NestJS API. Playwright manages a Chromium subprocess. If that browser crashes or runs out of memory (each Playwright page ~50–150MB), it will take down the API process with it in a single-process setup.

**Recommended structure:**
- `apps/api` — NestJS HTTP server, no Playwright import anywhere
- `apps/worker` — NestJS application in worker mode, imports Playwright, registers BullMQ processors

**Same Railway service vs separate service:**

For a solo dev in V1, deploy both as separate Railway services pointing to the same repo. The worker service runs `pnpm --filter=worker start`. This gives process isolation (crashes don't affect the API), independent memory limits (set worker to 1GB, API to 512MB), and independent restarts — all with zero additional infrastructure cost.

Only split into a fully separate repo/deployment if Playwright memory pressure becomes a recurring incident (typically >50 concurrent parse jobs, which V1 won't reach given URL-paste-only ingestion).

**Tradeoff table:**

| Approach | Memory isolation | Crash isolation | Solo-dev complexity | Recommended |
|----------|-----------------|-----------------|---------------------|-------------|
| Same process | No | No | Low | No |
| Same repo, separate process | Yes | Yes | Low | Yes (V1) |
| Separate repo, separate service | Yes | Yes | High | No (V1) |

**Solo-dev note:** Keep both apps in the Turborepo monorepo. Share the `packages/db` and `packages/types` packages. The worker imports Playwright; the API never does.

---

### 2. Job Pipeline Design

**Decision: Chained separate jobs (BullMQ Flow), not a single monolithic job.**

BullMQ's `FlowProducer` (flows API) chains jobs with parent-child dependencies. A parent job (`parse`) produces a result; child jobs (`normalize`, `score`) run when the parent completes successfully. This provides:

- Per-step retry with independent backoff
- Partial failure recovery (parse succeeded, normalize failed → only re-run normalize)
- Visibility per step in the job status endpoint

**Recommended pipeline:**

```
[user pastes URL]
       ↓
  API enqueues FlowProducer:
    ┌─ parse-job (parent)
    └─ normalize-job (child, runs after parse)
         └─ score-job (child, runs after normalize)
              └─ (dedupe runs INSIDE normalize-job, not a separate queue step)
```

**Why dedupe is not a separate queue step:** Dedupe is a DB lookup (<200ms) that feeds directly into the normalize result (sets `canonical_listing_id` FK). Putting it in a separate queue job adds Redis round-trip overhead with no benefit. It runs synchronously inside the normalize processor.

**Partial failure handling:**

| Scenario | Behavior |
|----------|----------|
| Parse fails | Job marked `failed`, child jobs don't run, user sees "parse failed" |
| Normalize fails | Parse result preserved in `raw_payload` JSONB; normalize-job retries independently |
| Score fails | Listing exists but score is null; ScoreProcessor retries; UI shows "scoring pending" |
| AI analysis fails | Stateless — user retries from UI; no queue involvement |

**Job status storage:** Store job state in the `raw_jobs` table (job_id, status, step, error, created_at). The API polls BullMQ's `Job.getState()` and syncs to the DB. The frontend polls `GET /jobs/:jobId/status` at 2s intervals until terminal state.

**Code shape for the flow:**

```typescript
// apps/api/src/listings/listings.service.ts
await this.flowProducer.add({
  name: 'normalize',
  queueName: 'normalize-queue',
  children: [{
    name: 'parse',
    queueName: 'parse-queue',
    data: { url, userId, jobId },
    opts: { attempts: 3, backoff: { type: 'exponential', delay: 5000 } },
  }],
  data: { jobId },
  opts: { attempts: 3, backoff: { type: 'fixed', delay: 2000 } },
});
```

Score job is then enqueued by the normalize processor on success (not via Flow, to simplify dependency graph):

```typescript
// apps/worker/src/normalize/normalize.processor.ts
async process(job: Job<NormalizeJobData>) {
  const normalized = await this.normalizer.run(job.data.rawPayload);
  const deduped = await this.dedupeService.findOrCreate(normalized);
  await this.listingRepo.upsert(deduped);
  await this.scoreQueue.add('score', { listingId: deduped.id });
}
```

---

### 3. Dedupe Engine Architecture

**Decision: Run inside the NormalizeProcessor, synchronous DB lookup, fingerprint-based.**

**Fingerprint strategy:**

Compute a canonical fingerprint from normalized fields that are stable across platforms:
- `city` + `district` + `floor` + `total_floors` + `size_ping` (rounded to 0.5) + `listing_price` (rounded to nearest 10k)

Store as a computed column or application-level hash. On normalize, query:

```sql
SELECT id FROM listings
WHERE user_id = $1
  AND city = $2 AND district = $3
  AND ABS(size_ping - $4) < 0.5
  AND ABS(listing_price - $5) < 50000
  AND status != 'archived'
LIMIT 5;
```

If candidates exist, apply a secondary fuzzy match (address Levenshtein distance or token overlap). If similarity > 0.85, treat as duplicate — link to canonical listing via `canonical_listing_id FK`.

**Index needed:**

```sql
CREATE INDEX idx_listings_dedupe
ON listings (user_id, city, district, size_ping, listing_price)
WHERE status != 'archived';
```

**Multi-platform grouping:** Each raw import creates a `listing_sources` row (platform, source_url, raw_payload). Multiple sources can point to the same canonical `listing_id`. The UI shows "also found on: 591, Sinyi" by joining `listing_sources`.

**Why not Redis for candidate lookup:** At solo-dev scale (hundreds of listings per user), a Postgres partial index outperforms Redis for this pattern and requires zero extra infrastructure. Redis-based dedupe bloom filters are appropriate at millions of listings.

---

### 4. Scoring Engine

**Decision: Run synchronously inside ScoreProcessor (a BullMQ job), not blocking the normalize pipeline.**

The score engine is CPU-bound but fast (<50ms). It does not need a network call or DB write beyond updating the listing row. The separation into a BullMQ job (rather than inline in normalize) serves two purposes:

1. Score can be re-run independently when the district price table is updated
2. Score failures don't orphan normalized listings

**Score job design:**

```typescript
@Processor('score-queue')
export class ScoreProcessor {
  async process(job: Job<{ listingId: string }>) {
    const listing = await this.db.query.listings.findFirst({
      where: eq(listings.id, job.data.listingId),
    });
    const scores = this.scoreEngine.compute(listing); // sync, no I/O
    await this.db.update(listings)
      .set({ price_score: scores.price, completeness_score: scores.completeness,
             risk_score: scores.risk, scored_at: new Date() })
      .where(eq(listings.id, listing.id));
  }
}
```

**Rule engine structure:** Keep scoring rules as a plain TypeScript object map keyed by rule name. No DSL, no external rules engine. Simpler to debug, version in git, and extend.

```typescript
// packages/scoring/src/rules/price-rules.ts
export const priceRules: ScoringRule[] = [
  { id: 'price_vs_district_median', weight: 40, fn: (l, ctx) => { ... } },
  { id: 'price_per_ping_sanity',    weight: 30, fn: (l, ctx) => { ... } },
  { id: 'price_drop_velocity',      weight: 30, fn: (l, ctx) => { ... } },
];
```

---

### 5. AI Analysis — On-Demand via SSE Streaming

**Decision: SSE streaming from NestJS API endpoint, triggered by user action. No queue.**

**Latency reality:** Claude API streaming starts returning tokens in ~500ms–2s. Full response for a listing analysis (Chinese, ~500 tokens) completes in 5–12s. SSE streaming shows progress in real-time — vastly better UX than 12s of spinner.

**Architecture:**

```
User clicks "Generate Report"
        ↓
POST /listings/:id/analyze
        ↓ (returns 200 immediately, upgrades to SSE)
NestJS opens SSE response stream
        ↓
Calls Claude API with streaming=true
        ↓
Pipes claude token stream → SSE event stream → browser
        ↓
Frontend receives tokens via EventSource, renders incrementally
        ↓
On [DONE] event: save final report to DB, close SSE
```

**Why not polling or background job:**

| Approach | UX | Complexity | Solo-dev cost |
|----------|-----|------------|---------------|
| Background job + poll | 12s delay before first token, N polling HTTP calls | Medium | Medium |
| WebSocket | Real-time but requires stateful connection management | High | High |
| SSE streaming (recommended) | Tokens appear within ~1s, native browser support | Low | Low |

**NestJS SSE implementation:**

```typescript
// apps/api/src/listings/listings.controller.ts
@Sse(':id/analyze')
async analyze(@Param('id') id: string, @Req() req: Request): Observable<MessageEvent> {
  return new Observable((subscriber) => {
    this.claudeService.streamAnalysis(id).then(async (stream) => {
      let fullText = '';
      for await (const chunk of stream) {
        const text = chunk.delta?.text ?? '';
        fullText += text;
        subscriber.next({ data: { text } });
      }
      await this.listingRepo.saveReport(id, fullText);
      subscriber.next({ data: { done: true } });
      subscriber.complete();
    });
  });
}
```

**Frontend (React Query + EventSource):**

```typescript
// Prefer React Query's custom query with EventSource over SWR
// SWR does not have first-class SSE support
function useAnalysisStream(listingId: string) {
  const [tokens, setTokens] = useState('');
  const startStream = useCallback(() => {
    const es = new EventSource(`/api/listings/${listingId}/analyze`);
    es.onmessage = (e) => {
      const data = JSON.parse(e.data);
      if (data.done) { es.close(); return; }
      setTokens(prev => prev + data.text);
    };
  }, [listingId]);
  return { tokens, startStream };
}
```

**Rate limiting:** Gate the `/analyze` endpoint with a Redis-backed rate limiter (e.g. `@nestjs/throttler` with Redis store). Free tier: 1 report/day. Pro tier: 10 reports/day. This protects Claude API costs.

---

### 6. Schema Versioning for `raw_payload` JSONB

**Decision: Version field inside JSONB + re-normalization via a BullMQ job.**

**Schema versioning pattern:**

Every raw_payload stored in the DB includes a `_parser_version` field:

```json
{
  "_parser_version": "591-v2",
  "_captured_at": "2026-04-08T10:00:00Z",
  "title": "...",
  "price": "..."
}
```

When the 591 parser changes (site update), bump the version string to `591-v3` and write a new normalizer transform for that version.

**Re-normalization flow:**

1. Developer bumps parser version, deploys new normalizer transform
2. Run a one-off BullMQ job: query all listings where `raw_payload->>'_parser_version' = '591-v2'`
3. Enqueue each into normalize-queue with `{ forceRenormalize: true }`
4. NormalizeProcessor detects flag, uses v2 → canonical transform, updates listing fields

**Drizzle schema:**

```typescript
// packages/db/src/schema/listing-sources.ts
export const listingSources = pgTable('listing_sources', {
  id:             uuid('id').defaultRandom().primaryKey(),
  listing_id:     uuid('listing_id').references(() => listings.id),
  platform:       text('platform').notNull(), // '591' | 'sinyi' | 'yungching' | 'facebook'
  source_url:     text('source_url').notNull(),
  raw_payload:    jsonb('raw_payload').notNull(),
  parser_version: text('parser_version').notNull(), // '591-v2'
  captured_at:    timestamp('captured_at').defaultNow(),
  normalized_at:  timestamp('normalized_at'),
});
```

**Why store raw_payload per source (not per listing):** If a listing appears on 591 and Sinyi, you have two raw_payloads. You can re-normalize either independently. This is the correct model.

**Migration strategy:** Use Drizzle's `sql` escape hatch for JSONB column migrations. Don't try to migrate JSONB schema in place — the versioning strategy makes that unnecessary.

---

### 7. Multi-Tenant Data Isolation

**Decision: Shared table with `user_id` FK. Dedupe is per-user only (no cross-user dedupe).**

**Rationale:**

Cross-user dedupe (detecting that two different buyers saved the same listing) raises significant privacy concerns and adds complexity with no V1 user benefit. The deduplication value is within a single buyer's collection (same listing appearing on 591 and Sinyi).

**Table structure:**

```sql
-- Canonical listings table
CREATE TABLE listings (
  id            UUID PRIMARY KEY,
  user_id       UUID NOT NULL REFERENCES users(id),
  canonical_url TEXT,                    -- most authoritative source URL
  city          TEXT NOT NULL,
  district      TEXT NOT NULL,
  -- ... normalized fields ...
  price_score   INT,
  risk_score    INT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- All queries MUST include user_id in WHERE clause
-- Row-level security enforced at API layer (not DB RLS, for simplicity)
```

**RLS vs application-layer isolation:**

For V1 solo dev: enforce `user_id` filtering at the NestJS service layer, not PostgreSQL RLS. RLS adds cognitive overhead and complicates Drizzle queries. At V1 scale with single-tenant-like usage (a few hundred users), application-layer isolation is sufficient and easier to audit.

Add a Drizzle query helper that always injects `user_id`:

```typescript
// packages/db/src/helpers/user-scoped.ts
export function userScoped(userId: string) {
  return (query: any) => query.where(eq(listings.user_id, userId));
}
```

**When to add RLS:** If the platform grows to handle sensitive financial data for many users and you add team/sharing features. That's a post-V1 concern.

---

### 8. Frontend Data Fetching

**Decision: React Query for all async state. Server Components for static/initial data. SSE via native EventSource.**

**Per use case:**

| Use Case | Solution | Rationale |
|----------|----------|-----------|
| Listing detail page initial load | Next.js Server Component with `fetch` | Zero client JS for initial render, good SEO |
| Job status polling | React Query `useQuery` with `refetchInterval` | Built-in polling, stale-while-revalidate, stops on terminal state |
| Listing list (saved listings) | React Query `useQuery` | Needs client-side filtering, tagging, invalidation |
| AI analysis streaming | Native `EventSource` + local state | SSE is not a React Query use case; custom hook wraps EventSource |
| Score updates after scoring completes | React Query `invalidateQueries` | Triggered by job status reaching 'scored' terminal state |

**Why React Query over SWR:**

- First-class support for query invalidation across related queries
- `useInfiniteQuery` for listing pagination is cleaner than SWR equivalent
- Better TypeScript inference with explicit `queryFn` types
- More active ecosystem and maintenance as of 2025
- SWR is fine but React Query is the stronger choice for an app with complex interdependent query state

**Job status polling pattern:**

```typescript
function useJobStatus(jobId: string) {
  return useQuery({
    queryKey: ['job', jobId],
    queryFn: () => api.getJobStatus(jobId),
    refetchInterval: (query) => {
      const status = query.state.data?.status;
      // Stop polling on terminal states
      if (['completed', 'failed', 'cancelled'].includes(status ?? '')) return false;
      return 2000; // poll every 2s
    },
    staleTime: 0,
  });
}
```

**Server Component + React Query hybrid:**

```typescript
// app/listings/[id]/page.tsx (Server Component)
export default async function ListingPage({ params }) {
  const listing = await db.query.listings.findFirst({ where: eq(listings.id, params.id) });
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <ListingDetail initialData={listing} />
    </HydrationBoundary>
  );
}
```

---

## Recommended Project Structure

```
fetchouse-v3/
├── apps/
│   ├── api/                    # NestJS HTTP API — no Playwright
│   │   └── src/
│   │       ├── listings/       # CRUD, job enqueue, SSE analyze endpoint
│   │       ├── jobs/           # Job status controller
│   │       ├── auth/           # Clerk JWT guard
│   │       ├── stripe/         # Webhook handler
│   │       └── main.ts
│   ├── worker/                 # NestJS worker — Playwright lives here
│   │   └── src/
│   │       ├── parse/          # ParseProcessor + platform adapters
│   │       │   ├── adapters/   # 591Adapter, SinyiAdapter, etc.
│   │       │   └── parse.processor.ts
│   │       ├── normalize/      # NormalizeProcessor + DedupeService
│   │       ├── score/          # ScoreProcessor
│   │       └── main.ts
│   └── web/                    # Next.js App Router
│       └── src/
│           ├── app/
│           │   ├── listings/   # Server + client components
│           │   └── compare/    # Compare page
│           ├── hooks/          # useJobStatus, useAnalysisStream
│           └── lib/            # React Query client setup
├── packages/
│   ├── db/                     # Drizzle schema + migrations + query helpers
│   ├── types/                  # Shared TypeScript interfaces (ListingCanonical, etc.)
│   ├── scoring/                # Pure scoring engine (no DB, no I/O)
│   └── parsers/                # Parser interfaces + platform adapter contracts
└── turbo.json
```

### Structure Rationale

- **`apps/worker` separation:** Playwright + BullMQ processors isolated from HTTP layer. Worker crashes cannot cascade to API.
- **`packages/scoring`:** Pure function scoring engine with no side effects. Can be unit tested without a DB. Shared between worker (score processor) and API (preview score calculation).
- **`packages/db`:** Single source of truth for schema. Both API and worker import from here — no schema drift.
- **`apps/api` no Playwright:** Enforced at the package.json dependency level. `api/package.json` never lists `playwright` as a dependency.

---

## Data Flow

### Import Flow (URL Paste)

```
User pastes URL
    ↓
POST /listings/import { url }
    ↓
API validates URL platform (591, sinyi, yungching, facebook)
API creates pending raw_job row
API enqueues BullMQ FlowProducer (parse → normalize → score)
API returns { jobId } immediately (202 Accepted)
    ↓
Frontend polls GET /jobs/:jobId/status at 2s intervals
    ↓
Worker ParseProcessor:
    Playwright launches, navigates to URL (~5-30s)
    Extracts raw_payload JSON
    Saves to listing_sources.raw_payload
    Marks parse step complete
    ↓
Worker NormalizeProcessor (triggered by BullMQ flow):
    Transforms raw_payload → canonical ListingFields
    Runs DedupeService (DB fingerprint lookup)
    Creates or updates listings row
    Marks normalize step complete
    ↓
Worker ScoreProcessor (enqueued by NormalizeProcessor):
    Loads listing + district price table
    Computes price_score, completeness_score, risk_score
    Updates listings row with scores
    Marks score step complete
    ↓
Frontend polls job status → sees 'completed'
React Query invalidates ['listing', id] → fetches fresh listing with scores
UI renders listing card with scores
```

### AI Analysis Flow

```
User clicks "Generate Report" on listing detail page
    ↓
POST /listings/:id/analyze (triggers SSE upgrade)
    ↓
NestJS: check user entitlement (free limit / pro tier)
NestJS: build analysis prompt from listing canonical fields
NestJS: call Claude API with stream: true
    ↓
SSE stream: tokens pipe from Claude → NestJS → browser
    ↓
Frontend EventSource receives tokens
React state: append tokens to report text (incremental render)
    ↓
Claude sends [DONE], NestJS saves final report text to DB
SSE stream closes
Frontend updates from EventSource done event
```

---

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0–100 users | Single Railway service pair (API + Worker). One Redis instance. Free tier Postgres on Railway. No changes needed. |
| 100–1k users | Add worker concurrency (2–3 Playwright pages in parallel). Add Redis TTL-based job result cache. Monitor Playwright memory; set `maxSingle BrowserContext` limits. |
| 1k–10k users | Split worker into parse-worker (high memory) and normalize/score-worker (low memory, higher concurrency). Add Postgres read replica for listing list queries. Consider pgBouncer. |
| 10k+ users | Evaluate serverless Chromium (Browserless.io) for parse step. Add CDN layer for listing assets. Horizontal worker scaling with separate parse and analysis queues. |

### Scaling Priorities

1. **First bottleneck — Playwright memory:** Each concurrent browser page uses 50–150MB. At >5 concurrent parses, worker OOMs. Fix: set BullMQ concurrency to 2–3, increase Railway worker memory limit before adding more concurrency.
2. **Second bottleneck — Claude API rate limits:** Anthropic's API has per-minute token limits. Fix: queue AI requests at peak, add user-level daily limits early.
3. **Third bottleneck — Postgres listing queries:** Full-table scans on `listings` with user_id + district filters. Fix: partial indexes on `(user_id, city, district)` added at schema creation time.

---

## Build Order (Solo Dev Recommendation)

Build in this order to always have a working demo at each step:

1. **DB schema + Drizzle migrations** — `packages/db`. Define all tables. Easier to define right once than refactor later.
2. **Parser adapters in isolation** — `packages/parsers`. Write 591 adapter, test with Playwright directly (no queue). Get real data flowing before wiring the queue.
3. **Worker + BullMQ** — Wire one processor (parse) end-to-end. Confirm job enqueue → process → DB write works.
4. **Normalize + Dedupe** — Add NormalizeProcessor with DedupeService. Wire flow: parse → normalize.
5. **Scoring engine** — `packages/scoring`. Pure functions, easy to test. Wire ScoreProcessor.
6. **NestJS API** — Expose `/listings/import`, `/jobs/:id/status`. Wire to BullMQ.
7. **Next.js web — core flow** — URL paste → job status poll → listing display with scores.
8. **AI analysis SSE** — Add Claude streaming endpoint + frontend EventSource hook.
9. **Auth + Stripe** — Add last; don't let payments complexity block the core value demo.

---

## Anti-Patterns

### Anti-Pattern 1: Single Monolithic Parse Job

**What people do:** Put parse + normalize + score in one long-running BullMQ job.
**Why it's wrong:** If normalize fails after a 30s Playwright parse, you re-run the entire parse (another 30s, another Chromium instance). Partial failures have no granularity. Retries are expensive and brutal.
**Do this instead:** Chained BullMQ flow with separate jobs per stage. Parse result is persisted before normalize starts.

### Anti-Pattern 2: Importing Playwright in the API Process

**What people do:** Run Playwright inside the NestJS API service for "simplicity."
**Why it's wrong:** Playwright manages a Chromium subprocess. Any crash, OOM, or uncaught exception in a browser page can bring down the HTTP API. The API serves paying users; the parser is a background task.
**Do this instead:** `apps/worker` is the only app with Playwright in its dependencies. Enforced at package.json level.

### Anti-Pattern 3: Polling for AI Analysis

**What people do:** POST to start analysis, get a job ID, poll every 2s for completion, render the full text at once.
**Why it's wrong:** 12s of blank spinner is terrible UX for a premium "intelligence" product. Users abandon.
**Do this instead:** SSE streaming from a single long-lived HTTP endpoint. Tokens appear within ~1s. Report feels fast even if the full generation takes 12s.

### Anti-Pattern 4: Cross-User Dedupe

**What people do:** Deduplicate listings globally across all users to "improve accuracy."
**Why it's wrong:** Leaks implicit information about what other users are tracking. Complicates privacy model. V1 value proposition is per-buyer organization, not crowd data.
**Do this instead:** Dedupe strictly within `user_id` scope. Cross-platform grouping (591 + Sinyi same property) is the primary dedupe value and is achievable per-user.

### Anti-Pattern 5: Storing Parser Logic in a Database Rules Table

**What people do:** Make parser selectors/rules configurable via DB to "avoid deploys."
**Why it's wrong:** Parser rules are deeply coupled to platform DOM structure, which changes unpredictably. Debugging a broken rule in a DB row is far harder than a TypeScript file with proper types and test coverage.
**Do this instead:** Parser adapters as TypeScript files, versioned in git, tested with fixture HTML snapshots. Deploy is cheap on Railway; rule flexibility in DB is not worth the debugging cost.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| 591.com.tw / Sinyi / YungChing | Playwright single-page extraction per URL | No API. User-agent rotation needed. Playwright stealth recommended. |
| Facebook housing groups | Playwright best-effort + manual form fallback | Login state required; store session cookie in Railway volume |
| Claude API (Anthropic) | HTTP streaming via Anthropic SDK, SSE proxied to client | Use `claude-sonnet-4-6`. Store API key in Railway env. |
| Stripe | Webhook handler in NestJS; validate signature | Use Stripe CLI for local testing |
| Clerk (auth) | JWT validation in NestJS Guard; Clerk SDK in Next.js | Provides user_id that anchors all data isolation |
| Railway Redis | BullMQ transport + rate limiting | Use `ioredis` for BullMQ; same Redis for `@nestjs/throttler` |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| `apps/api` ↔ `apps/worker` | BullMQ queues in Redis (async) | API never calls worker directly. No shared in-process state. |
| `apps/worker` ↔ `packages/db` | Direct Drizzle queries | Worker reads/writes listings, listing_sources, raw_jobs |
| `apps/api` ↔ `packages/db` | Direct Drizzle queries | API reads listings for HTTP responses |
| `apps/web` ↔ `apps/api` | HTTP REST + SSE | No direct DB access from Next.js (API is the gateway) |
| `apps/worker` ↔ `packages/scoring` | Function import | ScoreProcessor imports scoring engine directly — no HTTP |

---

## Sources

- BullMQ Flows documentation (flows/parent-child jobs): https://docs.bullmq.io/guide/flows
- BullMQ concurrency and rate limiting: https://docs.bullmq.io/guide/workers/concurrency
- Playwright process model (Chromium subprocess management): https://playwright.dev/docs/intro
- NestJS BullMQ integration (@nestjs/bullmq): https://docs.nestjs.com/techniques/queues
- NestJS SSE (Server-Sent Events): https://docs.nestjs.com/techniques/server-sent-events
- React Query refetchInterval pattern: https://tanstack.com/query/latest/docs/framework/react/reference/useQuery
- Anthropic streaming API: https://docs.anthropic.com/en/api/messages-streaming
- Drizzle JSONB columns: https://orm.drizzle.team/docs/column-types/pg#jsonb

---

*Architecture research for: Fetchouse — Taiwan property decision intelligence platform*
*Researched: 2026-04-08*
*Solo-dev constraints applied throughout. Optimizes for Railway deployment, monorepo simplicity, and crash isolation without microservice overhead.*
