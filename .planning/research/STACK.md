# Stack Research

**Domain:** Playwright scraping + normalization + scoring + AI analysis SaaS (Taiwan real estate)
**Researched:** 2026-04-08
**Confidence:** HIGH (versions verified via npm registry; Next.js 15/16 via official blog; rest from training + npm)

---

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Next.js | 16.2.2 | Web frontend + BFF | Latest stable (Oct 2025). App Router mature. Turbopack default. Node 20.9+ required. |
| NestJS | 11.1.18 | API server + job orchestration | Mature DI framework; first-class BullMQ module; ideal for structured solo backend |
| Playwright | 1.59.1 | Browser automation / page parsing | Only viable option for 591/Sinyi — no APIs exist; handles SPAs, auth walls |
| PostgreSQL | 16+ | Primary datastore | JSONB for raw payloads; proven at scale; pgvector available for future embedding search |
| Redis | 7.x | BullMQ backend + session cache | BullMQ requires Redis; doubles as session store and rate-limit cache |
| BullMQ | 5.73.1 | Job queue (parse→normalize→score) | Redis-native, NestJS module exists, flow/parent-child jobs built in |
| Drizzle ORM | 0.45.2 | Database access layer | Lighter than Prisma, faster queries, SQL-like API, better TS inference, no Rust binary |
| Turborepo | 2.9.5 | Monorepo build orchestration | Task graph caching, pnpm workspace aware, ideal for api+web+worker+packages |
| pnpm | 10.33.0 | Package manager | Workspace support, fast, disk-efficient for monorepo |
| Stripe | 22.0.1 | Payments | NT$ (TWD) supported; handles freemium + one-time report billing |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| rebrowser-playwright | 1.52.0 | Stealth-patched Playwright drop-in | Use instead of `playwright` for all scraping contexts; patches CDP detection |
| playwright-extra + puppeteer-extra-plugin-stealth | 4.3.6 / 2.11.2 | Stealth plugin layer | Alt if rebrowser-playwright misses something; adds navigator fingerprint spoofing |
| drizzle-kit | 0.31.10 | Migration generator + schema push | Generates SQL migrations from schema; `drizzle-kit push` for dev, migrations for prod |
| @auth/drizzle-adapter | 1.11.1 | Auth.js → Drizzle session persistence | Required if using Auth.js v5 for session storage in PostgreSQL |
| next-auth (Auth.js v5 beta) | 5.x beta | Authentication for Next.js | Google/GitHub OAuth + credentials; middleware-based session; free |
| @clerk/nextjs | 7.0.11 | Managed auth alternative | Use if you want zero-auth-code: UI components, MFA, webhooks included. Free tier generous. |
| @nestjs/bullmq | 11.0.4 | BullMQ module for NestJS | Decorators for workers/processors; matches nestjs/core major version |
| @nestjs/config | 4.0.3 | Env config in NestJS | Validates env at startup; use with Zod for schema validation |
| @nestjs/jwt | 11.0.2 | JWT utilities | API-to-worker auth tokens; NestJS-native |
| nestjs-cls | 6.2.0 | Async context (request ID propagation) | Correlate logs across job pipeline steps |
| class-validator + class-transformer | 0.15.1 / 0.5.1 | DTO validation in NestJS | Required for NestJS validation pipe; validate job payloads |
| postgres (postgres.js) | 3.4.9 | Low-level PostgreSQL driver | Drizzle's recommended driver; faster than `pg` for most queries |
| pg | 8.20.0 | PostgreSQL driver (fallback) | Use if pg-specific features needed (LISTEN/NOTIFY) |
| ioredis | 5.10.1 | Redis client | BullMQ default; use for rate limiting and session caching |
| Zod | 4.3.6 | Schema validation | Shared validation in `packages/types`; validate scraper output before DB write |
| @tanstack/react-query | 5.96.2 | Server-state in Next.js client | Optimistic updates for listing save/tag; cache invalidation |
| react-hook-form | 7.72.1 | Form handling | URL paste form; Facebook manual field completion form |
| Tailwind CSS | 4.2.2 | Styling | v4 is CSS-first, no postcss.config needed; faster builds |
| shadcn/ui | 4.2.0 (cli) | Component library | Copy-paste components on top of Tailwind + Radix; no vendor lock-in |
| @anthropic-ai/sdk | 0.85.0 | Claude API client | AI analysis report generation; streaming support |
| Stripe webhook library | (via stripe 22.0.1) | Webhook signature verification | Built into Stripe SDK; use `stripe.webhooks.constructEvent()` |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| turbo | Monorepo task runner | `turbo dev` runs all services; task graph prevents redundant rebuilds |
| drizzle-kit studio | Visual schema browser | `drizzle-kit studio` for dev DB inspection |
| tsx | TypeScript execution | Faster than ts-node for NestJS dev; use with `--watch` |
| vitest | Unit + integration testing | Faster than Jest; native ESM; use for normalizer/scorer logic |
| @playwright/test | E2E test harness | Run scraper tests against real or recorded pages |
| Docker + compose | Worker container | Required for Playwright: Chromium needs system deps not in node_modules |
| mcr.microsoft.com/playwright | Playwright Docker image | Official image with all browser deps; use `v1.59.1-noble` tag |

---

## Detailed Recommendations by Domain

### 1. Next.js App Router — Auth and Form Handling

**Auth: Use Auth.js v5 (next-auth@beta) over Clerk for this project.**

Rationale:
- Clerk v7 costs money beyond 10k MAU and introduces a third-party session boundary that complicates Stripe webhook attribution
- Auth.js v5 runs in middleware (`proxy.ts` in Next.js 16), works with Drizzle adapter, free forever
- Auth.js v5 is the renamed version of NextAuth v5; stable enough for production as of 2025

Auth.js v5 gotchas:
- Install as `npm install next-auth@beta` — the `next-auth` v4 stable tag is the OLD version
- `@auth/drizzle-adapter` v1.11.1 handles session persistence; requires 4 tables: `users`, `accounts`, `sessions`, `verification_tokens`
- In Next.js 16, auth middleware lives in `proxy.ts` (not `middleware.ts` — that file is deprecated)
- Use `auth()` from `@/auth` in Server Components for session access; no client-side wrapper needed

**Server Actions vs Route Handlers:**

Use Server Actions for:
- URL paste (triggers job enqueue)
- Save/tag/annotate listing (simple mutations with revalidation)
- Generate AI report (kick off async job, return job ID)
- Stripe checkout session creation

Use Route Handlers (`route.ts`) for:
- Stripe webhook receiver — needs raw body access, not available in Server Actions
- BullMQ job status polling endpoint
- Any endpoint consumed by NestJS (API-to-API)

Next.js 16 caching change that matters: `GET` Route Handlers are NOT cached by default. Explicit `export dynamic = 'force-static'` needed if you want caching.

**Next.js 16 Breaking Change Alert:** `middleware.ts` is deprecated — rename to `proxy.ts`. `params` and `cookies()` are now async. `await cookies()`, `await params` required.

---

### 2. NestJS — Version and BullMQ Integration

**NestJS v11.x** (core: 11.1.18). All `@nestjs/*` packages must match the major version.

BullMQ integration pattern:
```typescript
// app.module.ts
import { BullModule } from '@nestjs/bullmq';

BullModule.forRoot({
  connection: { host: 'redis', port: 6379 },
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 2000 },
    removeOnComplete: { count: 100 },
    removeOnFail: { count: 500 },
  },
})

BullModule.registerQueue({ name: 'parse' })
BullModule.registerQueue({ name: 'normalize' })
BullModule.registerQueue({ name: 'score' })
```

Worker processor pattern:
```typescript
@Processor('parse')
export class ParseProcessor extends WorkerHost {
  async process(job: Job<ParseJobData>) {
    // scrape URL → return raw payload
  }
}
```

Flow pattern for sequential parse→normalize→score pipeline: use `FlowProducer` from bullmq directly (not via NestJS decorator) to create parent-child job trees. Child jobs (normalize, score) only run after parent (parse) completes.

**Dead letter queue:** BullMQ does not have a native DLQ. Pattern: use a dedicated `failed-jobs` queue. In `onFailed` worker event, push to `failed-jobs` queue with job data + error. Alternatively set `removeOnFail: false` and use BullMQ's built-in failed job list with a separate `FailedJobsWorker` that alerts/logs.

---

### 3. Drizzle vs Prisma — Use Drizzle

**Recommendation: Drizzle ORM v0.45.2 + drizzle-kit v0.31.10.**

| Criterion | Drizzle | Prisma |
|-----------|---------|--------|
| Bundle size | ~40KB, no binary | 25MB+ Rust query engine |
| Query performance | Thin SQL wrapper, ~same as raw driver | Client Proxy adds ~1-2ms overhead |
| TypeScript inference | Excellent, inferred from schema | Good but relies on generated types |
| Migration UX | SQL files generated; `drizzle-kit push` for dev | `prisma migrate dev` (more magic) |
| JSONB support | First-class with operators | Possible but verbose |
| Edge runtime | Yes (with neon/postgres.js) | Client Proxy required (more setup) |
| Monorepo shared schema | Simple: export schema from `packages/db` | Prisma schema not easily split |
| Learning curve | Higher (SQL knowledge assumed) | Lower (query builder abstraction) |

Drizzle gotcha: `drizzle-kit push` does schema drift detection but does not generate migration files — use `drizzle-kit generate` + `drizzle-kit migrate` for production. Keep migration files in `packages/db/migrations/`.

JSONB indexing for `raw_payload`:
```sql
-- GIN index for containment queries
CREATE INDEX idx_listings_raw_gin ON listings USING GIN (raw_payload);

-- Expression index for specific field access
CREATE INDEX idx_listings_price ON listings ((raw_payload->>'price')::numeric);
```

Connection pooling: use **postgres.js** (not `pg`) as the Drizzle driver. postgres.js has a built-in pool with configurable `max` connections. For production, add **PgBouncer** as a sidecar if connection count becomes a problem (>50 concurrent). Railway provides managed PostgreSQL with PgBouncer option; Fly.io requires self-managed.

---

### 4. Playwright in Docker Worker

**Use `rebrowser-playwright` v1.52.0** as a drop-in replacement for `playwright`. It patches the Chrome DevTools Protocol (CDP) to remove automation fingerprints that Cloudflare and modern bot detection reads.

```dockerfile
FROM mcr.microsoft.com/playwright:v1.59.1-noble

WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile

COPY . .
RUN pnpm build

CMD ["node", "dist/worker.js"]
```

**Browser choice: Chromium (not Firefox) for Taiwan sites.**
- 591.com.tw, Sinyi, and YungChing are all built for Chrome; they use Chrome-specific CSS and JS
- Firefox fingerprint is more detectable on Taiwan CDNs (many use Cloudflare with browser JS challenges)
- Firefox is ~30% smaller Docker image but worse compatibility

**Anti-detection checklist:**
1. `rebrowser-playwright` — patches CDP automation signals
2. Set `--disable-blink-features=AutomationControlled` launch arg
3. Set realistic `userAgent` matching current Chrome stable on macOS/Windows
4. Set `viewport` to 1920x1080 (not default 1280x720 which is a bot signal)
5. Set `locale: 'zh-TW'` and `timezoneId: 'Asia/Taipei'`
6. Use `slowMo: 50-200ms` randomization between actions
7. Set `args: ['--no-sandbox', '--disable-setuid-sandbox']` for Docker
8. Facebook is the hardest — expect manual field completion to be the V1 path

**Memory management for long-running workers:**
- Launch browser once per worker process (not per job) — reuse across jobs
- Create a new `BrowserContext` per job (isolates cookies/session), close after
- Set `--max-old-space-size=512` for Node.js process
- Add `PLAYWRIGHT_BROWSERS_PATH=/ms-playwright` in Dockerfile to pre-cache browser
- Set `page.setDefaultTimeout(30000)` — don't let pages hang indefinitely
- Add `browser.on('disconnected', () => process.exit(1))` to force container restart if Chromium crashes
- Target memory: 1.5–2GB RAM for the worker container

---

### 5. Redis + BullMQ Job Pipeline

**Parse → Normalize → Score pipeline design:**

Option A (Recommended for V1): **Sequential queues with explicit producers**
```
Job submitted → parse queue → ParseProcessor
  → on complete: adds job to normalize queue with raw_payload
  → NormalizeProcessor
  → on complete: adds job to score queue with canonical data
  → ScoreProcessor
  → on complete: updates listing in DB, marks as ready
```

Option B: **BullMQ Flows** (parent-child)
- FlowProducer creates a tree: parent=score, children=[normalize[parse]]
- More complex setup; children run first; not worth the added complexity for 3-step linear pipeline

**Stick with Option A.** The V1 pipeline is strictly linear — Flows add complexity without benefit until you need parallelism (e.g., fetch price history + scrape page simultaneously).

**Retry pattern:**
```typescript
defaultJobOptions: {
  attempts: 3,
  backoff: { type: 'exponential', delay: 2000 }, // 2s, 4s, 8s
  removeOnComplete: { count: 100, age: 86400 },   // keep 100 successes, max 24h
  removeOnFail: { count: 500 },                    // keep 500 failures for inspection
}
```

**Dead letter queue (manual):**
```typescript
worker.on('failed', async (job, err) => {
  if (job.attemptsMade >= job.opts.attempts) {
    await failedQueue.add('dead-letter', {
      originalQueue: job.queueName,
      jobData: job.data,
      error: err.message,
      failedAt: new Date().toISOString(),
    });
  }
});
```

**Job ID strategy:** Use `listing_id + timestamp` as job ID to enable deduplication. BullMQ deduplicates by job ID — if user re-submits same URL within TTL, skip re-parse.

---

### 6. Stripe in Taiwan

**TWD (New Taiwan Dollar / NTD) is supported by Stripe.** Currency code: `twd`. Stripe Taiwan is available; merchants need a Taiwan-registered business or use Stripe Atlas.

**Pricing model mapping:**

| Product | Stripe Pattern | Recommendation |
|---------|----------------|----------------|
| Pro NT$199/mo subscription | `price` with `recurring.interval: month` + `Payment Intent` | Subscription with `billing_cycle_anchor` |
| Report NT$99 one-time | `payment_intent` or `checkout.session` with `mode: 'payment'` | Checkout Session (simplest) |
| Free tier | No Stripe object | Feature-flag in DB |

**Checkout Sessions vs Payment Intents:**
- Use **Checkout Sessions** for both tiers — hosted payment page handles 3DS, card saving, receipt email
- Checkout Session with `mode: 'subscription'` for Pro
- Checkout Session with `mode: 'payment'` for Report one-time
- Do NOT use Payment Intents directly in V1 — you'd rebuild Checkout UI from scratch

**Key implementation notes:**
- Create Checkout Session in a Server Action (server-side only, never expose secret key to client)
- Webhook receiver must be a **Route Handler** (`app/api/stripe/webhook/route.ts`), not a Server Action — needs raw body
- Use `stripe.webhooks.constructEvent(rawBody, sig, secret)` — `rawBody` requires `request.arrayBuffer()` in Next.js 15+
- Fulfill subscription upgrades in `checkout.session.completed` webhook event
- TWD does not support decimal amounts — always pass integers (199 = NT$199, not 19900 cents)
- Test with `stripe listen --forward-to localhost:3000/api/stripe/webhook` during dev

**Gotcha:** Stripe's minimum charge in TWD is NT$10. Pro plan at NT$199/mo is fine. Report at NT$99 is fine.

---

### 7. Deployment: Railway vs Fly.io

**Recommendation: Railway for V1.**

| Criterion | Railway | Fly.io |
|-----------|---------|--------|
| Playwright/Chromium | Works with custom Dockerfile | Works with custom Dockerfile |
| Memory per service | Configurable; up to 32GB | Configurable; shared/dedicated |
| DX for solo dev | Excellent — git push deploys, managed Postgres + Redis add-ons | Good — requires `fly.toml` config per service |
| Managed Postgres | Yes, Railway Postgres (v16) | Fly Postgres (self-managed) |
| Managed Redis | Yes, Railway Redis | Upstash Redis recommended |
| Monorepo support | Needs per-service config | Needs per-service fly.toml |
| Pricing model | Usage-based ($0.000463/vCPU-minute) | Machine-based (per-second billing) |
| Min viable worker memory | 2GB RAM recommended for Playwright | 2GB+ RAM (shared-cpu-2x or performance-1x) |
| Cold start | No cold starts (persistent containers) | No cold starts (persistent machines) |
| Taiwan latency | SIN region (Singapore, closest to Taiwan) | NRT region (Tokyo) or SIN |

**Railway wins for V1** because: managed Postgres + Redis add-ons remove ops burden; git-push-to-deploy; no `fly.toml` complexity; pricing is predictable for low-traffic solo project.

**Fly.io wins if:** you need Tokyo region for lower Taiwan latency, or you hit Railway's egress pricing at scale.

**Worker service Dockerfile note:** the Playwright official Docker image (`mcr.microsoft.com/playwright:v1.59.1-noble`) is ~1.8GB. Railway and Fly.io both support large images — just be patient on first deploy. Set `PLAYWRIGHT_BROWSERS_PATH` to a cached volume to avoid re-downloading browsers on each deploy.

**Recommended Railway service layout:**
- `web` — Next.js app
- `api` — NestJS API
- `worker` — NestJS + Playwright (custom Dockerfile from playwright image)
- `postgres` — Railway managed PostgreSQL
- `redis` — Railway managed Redis

---

## Installation

```bash
# Monorepo root
pnpm add -D turbo typescript @types/node

# packages/db
pnpm add drizzle-orm postgres
pnpm add -D drizzle-kit

# apps/web (Next.js)
pnpm add next react react-dom next-auth@beta @auth/drizzle-adapter
pnpm add @tanstack/react-query react-hook-form zod @hookform/resolvers
pnpm add tailwindcss @tailwindcss/vite
pnpm add stripe @anthropic-ai/sdk

# apps/api (NestJS)
pnpm add @nestjs/common @nestjs/core @nestjs/platform-fastify
pnpm add @nestjs/bullmq bullmq ioredis
pnpm add @nestjs/config @nestjs/jwt
pnpm add class-validator class-transformer
pnpm add nestjs-cls
pnpm add stripe

# apps/worker (NestJS + Playwright)
pnpm add rebrowser-playwright
pnpm add playwright-extra puppeteer-extra-plugin-stealth
pnpm add @nestjs/bullmq bullmq
```

---

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Auth.js v5 (next-auth@beta) | Clerk v7 | When you want zero-auth-code and don't mind vendor dependency + cost at scale |
| Auth.js v5 | Custom JWT | Never for V1 — too much to build and secure correctly |
| Drizzle ORM | Prisma | When team prefers higher-level abstraction and slower query performance is acceptable |
| rebrowser-playwright | playwright-extra + stealth plugin | When rebrowser-playwright breaks on a site update; stealth plugin is more configurable |
| Chromium | Firefox | Never for Taiwan sites — compatibility is worse |
| Sequential queue pipeline | BullMQ Flows | When you need parallel sub-tasks (e.g., fetch price history concurrently with page scrape) |
| Railway | Fly.io | When Tokyo region latency matters or Railway pricing becomes uncompetitive at scale |
| Checkout Sessions | Payment Intents | When you need fully custom payment UI (not needed for V1) |
| postgres.js | pg (node-postgres) | When you need LISTEN/NOTIFY or pg-specific extensions |
| Tailwind CSS v4 | Tailwind CSS v3 | When existing codebase already uses v3 (v4 has config file format change) |

---

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `playwright` (official package) for scraping | Does not patch CDP automation fingerprints; 591/Sinyi will detect and block | `rebrowser-playwright` v1.52.0 |
| `middleware.ts` in Next.js 16 | Deprecated in favor of `proxy.ts`; will show warnings and removed in future | `proxy.ts` |
| Prisma in monorepo | Rust binary must be present at deploy; complicates multi-platform Docker builds; 25MB+ size | Drizzle ORM |
| `@nestjs/bull` (legacy) | Uses Bull v3, not BullMQ v5; stale, no active development | `@nestjs/bullmq` |
| `next-auth` v4 stable | The v4 stable npm tag is the old version; no App Router middleware support | `next-auth@beta` (Auth.js v5) |
| BullMQ Flows for V1 pipeline | Adds significant complexity; parent-child job setup brittle for 3-step linear pipeline | Sequential queues with explicit producers |
| Firebase Auth | Adds Google dependency; overkill for this scale; no Drizzle adapter | Auth.js v5 |
| Sequelize / TypeORM | Old ORMs with poor TypeScript inference; active bugs with modern PG features | Drizzle ORM |
| Vercel for deployment | Playwright worker requires persistent container; Vercel functions have 10s timeout and no browser | Railway or Fly.io |
| `page.waitForTimeout()` for Playwright delays | Playwright ESLint rules flag this; causes flaky tests | `page.waitForSelector()` or explicit network idle |

---

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| next@16.2.2 | react@19.x, react-dom@19.x | React 19 required for App Router in Next.js 16 |
| next@16.2.2 | Node.js 20.9+ | Node 18 dropped in Next.js 16 |
| @nestjs/bullmq@11.0.4 | bullmq@5.x, @nestjs/core@11.x | Must match NestJS major version |
| drizzle-orm@0.45.2 | drizzle-kit@0.31.10 | Keep in sync; breaking drift between these causes migration failures |
| rebrowser-playwright@1.52.0 | Playwright API 1.52.x | Not 1.59.x API compatible — some recent Playwright APIs may not work |
| next-auth@beta (v5) | @auth/drizzle-adapter@1.11.1 | Use adapter from `@auth/*` scope, not `next-auth/adapters` |
| tailwindcss@4.x | PostCSS 8+ | v4 uses CSS `@import` instead of `postcss.config.js` — no postcss plugin needed |
| stripe@22.0.1 | Node.js 18+ | Stripe v22 dropped Node 16; fine with Node 20+ |
| Zod@4.x | react-hook-form@7.x + @hookform/resolvers | Use `@hookform/resolvers/zod` — verify resolver is Zod v4 compatible |

---

## Stack Patterns by Variant

**For the shared `packages/db` package (Drizzle schema shared across api + worker):**
- Export schema, drizzle client, and all type inferences from `packages/db/src/index.ts`
- Never import `packages/db` in Next.js server components directly — go through NestJS API to avoid two DB connection pools
- Exception: Next.js Server Actions that do simple reads (listing detail page) may import `packages/db` directly

**For the worker service:**
- Do NOT run a full NestJS HTTP server — use `NestFactory.createApplicationContext()` (no HTTP listener)
- Register only `BullModule`, `ConfigModule`, and processor modules
- Browser instance lifecycle: init once in `onModuleInit`, gracefully close in `onModuleDestroy`

**For Stripe webhook handling in Next.js 16:**
- Route Handler must read raw body: `const rawBody = await req.arrayBuffer()`
- Do NOT use `bodyParser` middleware — it will corrupt the raw bytes
- Register webhook route with `export const runtime = 'nodejs'` (not edge)

**For auth in Next.js 16:**
- Put session guard in `proxy.ts` (not `middleware.ts`)
- Use `auth()` from `@/auth` in Server Components
- Use `useSession()` from `next-auth/react` in Client Components

---

## Sources

- Next.js 15 blog post (nextjs.org/blog/next-15) — breaking changes, caching changes, server actions security, Turbopack stable — HIGH confidence
- Next.js 16 blog post (nextjs.org/blog/next-16) — `proxy.ts`, Cache Components, Node 20.9+ requirement, React 19.2 — HIGH confidence
- npm registry (live queries) — all version numbers verified 2026-04-08 — HIGH confidence
- Training knowledge (Aug 2025 cutoff) — BullMQ patterns, Playwright anti-detection, Railway vs Fly.io tradeoffs, Stripe Taiwan — MEDIUM confidence (flag for validation)
- `rebrowser-playwright` npm description — confirmed "drop-in replacement for playwright patched with rebrowser-patches" — HIGH confidence on existence, MEDIUM on anti-detection effectiveness

---

*Stack research for: Fetchouse V3 — Taiwan house-buying decision intelligence platform*
*Researched: 2026-04-08*
