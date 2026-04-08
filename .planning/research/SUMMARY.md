# Project Research Summary

**Project:** Fetchouse V3
**Domain:** Taiwan residential property decision intelligence / proptech SaaS
**Researched:** 2026-04-08
**Confidence:** MEDIUM-HIGH

## Executive Summary

Fetchouse V3 is a paste-a-URL property analysis tool for Taiwan home buyers. The product scrapes listing pages from 591.com.tw, Sinyi, YungChing, and Facebook groups using Playwright, normalizes the data into a canonical schema, scores listings on price fairness, structural risk, and data completeness, and generates AI analysis reports via Claude. No Taiwan platform currently offers cross-source deduplication, composite risk scoring, or structured AI analysis in Chinese -- these are clear competitive openings. The recommended stack is a Turborepo monorepo with Next.js 16 (web), NestJS 11 (API), a separate NestJS worker process running Playwright in Docker, BullMQ on Redis for the parse-normalize-score pipeline, Drizzle ORM on PostgreSQL, and Railway for deployment. This is a solo-dev project, and every architecture decision reflects that constraint.

The primary technical risk is bot detection on Taiwan listing sites -- particularly 591.com.tw which uses Cloudflare-style protection that detects standard Playwright at the TLS fingerprint layer. This must be validated on deployed infrastructure (not localhost) before any other feature work proceeds. The primary product risk is price normalization: Taiwan listings use at least 6 price formats including the wan unit multiplier, per-ping vs total price, and negotiable markers. A normalization bug can produce 100x price errors that flow through scoring and AI analysis unchecked. The parseTWPrice function is the most safety-critical code in the system and must be exhaustively tested before any adapter ships.

The freemium model (Free / Pro NT$199/mo / Report NT$99) targets individual buyers, not businesses, which sidesteps Taiwan's electronic invoice (fa-piao) requirement for V1. Stripe supports TWD as a zero-decimal currency -- the most common integration mistake is treating it like USD and overcharging by 100x. The architecture separates the Playwright worker from the API process for crash isolation, uses sequential BullMQ queues (not Flows) for the linear pipeline, and streams AI analysis via SSE for real-time UX.

## Key Findings

### Recommended Stack

The stack centers on a Turborepo monorepo with three apps (web, api, worker) and shared packages (db, types, scoring, parsers). Next.js 16 with App Router handles the frontend; NestJS 11 runs the API and worker processes; BullMQ on Redis manages the job pipeline. Drizzle ORM was chosen over Prisma for its lighter footprint (no Rust binary), better JSONB support, and monorepo-friendly schema sharing. Railway is recommended over Fly.io for V1 due to managed Postgres/Redis add-ons and simpler deployment.

**Core technologies:**
- **Next.js 16.2.2**: Web frontend + BFF -- App Router mature, Turbopack default, proxy.ts replaces deprecated middleware.ts
- **NestJS 11.1.18**: API server + worker process -- first-class BullMQ module, DI framework ideal for structured solo backend
- **Playwright (via rebrowser-playwright 1.52.0)**: Browser automation -- drop-in replacement that patches CDP automation fingerprints
- **PostgreSQL 16+**: Primary datastore -- JSONB for raw payloads, partial indexes for dedupe queries
- **Redis 7.x + BullMQ 5.73.1**: Job queue backend -- sequential parse > normalize > score pipeline with exponential backoff
- **Drizzle ORM 0.45.2**: Database access -- lighter than Prisma, SQL-like API, shared schema from packages/db
- **Auth.js v5 (next-auth@beta)**: Authentication -- free, runs in Next.js 16 proxy.ts, Drizzle adapter available
- **Stripe 22.0.1**: Payments -- TWD zero-decimal currency supported; Checkout Sessions for both subscription and one-time
- **Claude (Anthropic SDK)**: AI analysis -- structured Chinese-language reports via SSE streaming

### Expected Features

**Must have (table stakes):**
- Save listings with status labels, notes, and user-defined tags
- Price-per-ping display with district median comparison
- Cross-source deduplication grouping (591 + Sinyi same property)
- Listing detail view with all parsed fields + completeness score
- Side-by-side comparison (up to 5 listings)
- Mobile-responsive layout
- Basic search/filter within saved listings

**Should have (differentiators):**
- Price score against district median (NT$/ping) -- the core "is this price fair?" answer
- Building age risk flag with 921 earthquake code threshold (pre-1999)
- Composite risk score (age + floor + leasehold + completeness)
- AI analysis report (structured Chinese, per listing) -- the "wow" moment
- Leasehold (di-shang-quan) detection and prominent flagging
- Price history tracking on re-import
- Duplicate merge UX with confidence scores

**Defer (v2+):**
- Proximity taboo detection via geocoding (HIGH complexity; V1 uses keyword scan only)
- Multi-user / shared workspace
- Mobile native app
- Live price feed integration
- Email notifications / price alerts
- Rental listings module

### Architecture Approach

The system is a three-layer architecture: client (Next.js), API (NestJS HTTP), and worker (NestJS + Playwright, separate process). The worker MUST be a separate process from the API because Playwright manages a Chromium subprocess that can crash or OOM. Communication between API and worker is exclusively through BullMQ queues in Redis -- no shared in-process state. The pipeline is strictly linear (parse > normalize+dedupe > score) using sequential queue producers, not BullMQ Flows, to keep complexity low. AI analysis runs on-demand via SSE streaming from a NestJS endpoint, not through the job queue. Data isolation is per-user via user_id FK filtering at the application layer, not PostgreSQL RLS.

**Major components:**
1. **Next.js web** (apps/web) -- URL paste UI, listing display, comparison view, AI report streaming via EventSource
2. **NestJS API** (apps/api) -- REST endpoints, auth guards, job enqueue, SSE proxy for Claude streaming, Stripe webhooks
3. **NestJS Worker** (apps/worker) -- BullMQ processors for parse (Playwright), normalize (transform + dedupe), and score (rule engine)
4. **Shared packages** -- packages/db (Drizzle schema), packages/types (canonical interfaces), packages/scoring (pure function engine), packages/parsers (adapter contracts)

### Critical Pitfalls

1. **Playwright detection by 591's bot protection** -- Use rebrowser-playwright with real Chrome binary (channel: 'chrome'), realistic viewport/locale/timezone, and session cookie reuse. Must validate on deployed Railway IP, not localhost. TLS fingerprint (JA3/JA4) has no pure-Playwright fix; may need proxy service.
2. **Price normalization silent corruption** -- Taiwan's wan unit, per-ping vs total price, negotiable markers, and comma formatting create 100x error risk. Build a dedicated parseTWPrice function with property-based tests covering 10+ formats. Store raw price string alongside parsed value for audit.
3. **DOM selector brittleness** -- 591/Sinyi redesign 2-4 times/year. Prefer semantic selectors (getByText) over CSS classes. Build fixture test suite with saved HTML snapshots from day 1. Add field-presence assertions that throw on simultaneous null fields.
4. **Deduplication false positives** -- Same building, same floor plan, same price = different units incorrectly merged. Require source URL match for hard merge; use floor number as blocking field; show "possible duplicate" UI for uncertain matches (0.7-0.9 confidence) instead of auto-merging.
5. **AI hallucinating district comparables** -- System prompt must explicitly forbid citing recent transactions. Pass district median as structured data. Validate AI output against a Zod schema that rejects uncited comparable figures. Include visible disclaimer on every report.
6. **Stripe NT$ zero-decimal overcharge** -- amount: 199 means NT$199, not NT$1.99. Unit test this. Target individual buyers only in V1 to avoid Taiwan electronic invoice (fa-piao) obligation.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation -- Schema, Parser, Pipeline
**Rationale:** Every downstream feature depends on the canonical schema and a working parse pipeline. The parser is the highest-risk component (bot detection, selector brittleness, price normalization). Validating it first de-risks the entire project.
**Delivers:** Drizzle schema + migrations, 591 parser adapter with fixture tests, parseTWPrice with exhaustive unit tests, BullMQ pipeline (parse > normalize > score), worker process in Docker.
**Addresses:** URL import, canonical schema normalization, completeness score, basic listing detail view.
**Avoids:** Pitfalls 1 (detection), 2 (selector brittleness), 3 (price corruption). Must validate on deployed Railway environment before proceeding.

### Phase 2: Scoring Engine + Risk Flags
**Rationale:** Scoring is the core value proposition ("is this price fair?"). It depends on the canonical schema from Phase 1 but is a pure-function module that can be built and tested independently.
**Delivers:** Price score vs district median, building age risk flags (921 threshold), ground/top floor flags, leasehold detection, composite risk score.
**Addresses:** All scoring features from FEATURES.md. Static district median table (hardcoded TypeScript const, acceptable tech debt for V1).
**Avoids:** Pitfall 5 (AI hallucination) -- scoring provides the structured data that constrains the AI prompt later.

### Phase 3: User Collection + Auth
**Rationale:** Save/tag/compare features require auth and user-scoped data. Auth is a dependency for monetization but should not block parser/scoring validation.
**Delivers:** Auth.js v5 integration, save listing, status labels, notes, tags, search/filter, deduplication with "possible duplicate" UI, side-by-side comparison.
**Addresses:** All collection management features. Deduplication engine with conservative merge logic.
**Avoids:** Pitfall 4 (dedup false positives) -- "possible duplicate" UI ships before hard-merge logic.

### Phase 4: AI Analysis
**Rationale:** AI report requires all three scores as structured input. SSE streaming is a distinct integration pattern that should be built after the core data pipeline is stable.
**Delivers:** Claude SSE streaming endpoint, structured Chinese analysis report, report storage, rate limiting per tier.
**Addresses:** AI analysis report feature (the "wow" moment).
**Avoids:** Pitfall 5 (hallucination) -- system prompt constraints, Zod output validation, visible disclaimer.

### Phase 5: Monetization + Launch Prep
**Rationale:** Payments are the last gate before launch. Don't let Stripe complexity block core value validation. Legal/compliance review happens here.
**Delivers:** Stripe Checkout Sessions (Pro subscription + one-time Report), freemium gating (5 saves free, 1 compare/day free), webhook handler, privacy policy, terms of service.
**Addresses:** Monetization tiers, freemium limits. SSRF URL allowlist. No agent personal data in schema.
**Avoids:** Pitfall 6 (NT$ overcharge), Pitfall 8 (legal/PDPA exposure).

### Phase 6: Additional Parsers + Polish
**Rationale:** Sinyi and YungChing adapters follow the same pattern as 591 but require their own fixture tests and selector work. Facebook is manual-form-only.
**Delivers:** Sinyi adapter, YungChing adapter, Facebook manual field completion form, price history on re-import, mobile responsive polish.
**Addresses:** Multi-source support, price history tracking.
**Avoids:** Pitfall 7 (maintenance gravity wells) -- Facebook is manual-form only, no DOM parsing.

### Phase Ordering Rationale

- **Schema and parser first** because every other feature reads from the canonical schema. A broken parser means broken scores, broken AI reports, and broken dedup.
- **Scoring before auth** because scoring can be validated without user accounts (paste URL, see scores). This lets the developer demo core value earlier.
- **Auth before AI** because the AI endpoint needs user-tier gating for rate limiting.
- **Monetization last** because Stripe integration should not block core product validation. The developer can use the product themselves and with beta testers before payments exist.
- **Additional parsers last** because the 591 adapter alone is sufficient for MVP validation. Each additional adapter is incremental, not foundational.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1 (Parser):** Anti-detection effectiveness of rebrowser-playwright on Railway IPs is unverified. May need proxy service research (BrightData/Oxylabs). 591's specific protection stack needs live testing.
- **Phase 4 (AI Analysis):** Claude prompt engineering for constrained Chinese real estate output needs iteration. Structured output validation (Zod on AI response) is an emerging pattern that may need experimentation.
- **Phase 5 (Monetization):** Taiwan card issuer decline rates on foreign-coded Stripe merchants need real-world validation.

Phases with standard patterns (skip research-phase):
- **Phase 2 (Scoring):** Pure TypeScript rule engine with static data. Well-understood pattern, no external dependencies.
- **Phase 3 (Auth + Collection):** Auth.js v5 + CRUD + React Query. Standard Next.js/NestJS patterns with extensive documentation.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Versions verified via npm registry; Next.js 16 and NestJS 11 docs confirmed. rebrowser-playwright existence confirmed but anti-detection effectiveness is MEDIUM. |
| Features | MEDIUM | Based on training knowledge of Taiwan proptech ecosystem. Competitor feature analysis unverified against live platforms. Scoring model weights are initial estimates needing tuning. |
| Architecture | HIGH | NestJS + BullMQ + Playwright patterns well-documented. SSE streaming for AI is standard. Solo-dev constraints applied throughout. |
| Pitfalls | MEDIUM-HIGH | Detection vectors, price formats, and dedup edge cases are well-understood. 591's specific protection stack unverified via live testing. Stripe TWD zero-decimal behavior confirmed in docs. |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- **591 bot detection on cloud IPs:** Must be validated on Railway deployment before committing to the parser approach. Fallback: proxy service integration adds cost and complexity.
- **rebrowser-playwright version gap:** rebrowser-playwright is at v1.52.0 while Playwright is at v1.59.1. Some recent Playwright APIs may not work. Need to verify which APIs are needed.
- **District median data source:** Research assumes interior ministry open data exists for district-level price medians. The actual data source, format, and update frequency need validation.
- **Competitor feature verification:** 591, Sinyi, and YungChing feature analysis is based on training data (late 2024). Live platforms should be checked before locking the roadmap.
- **Taiwan card issuer behavior with Stripe:** 5-10% decline rate estimate is anecdotal. Real-world testing with a Taiwan-issued card is required pre-launch.
- **Auth.js v5 stability:** Labeled as "beta" on npm. Community adoption is broad but edge cases in Next.js 16 proxy.ts integration are possible.

## Sources

### Primary (HIGH confidence)
- npm registry (live queries 2026-04-08) -- all package version numbers
- Next.js 15/16 blog posts (nextjs.org/blog) -- breaking changes, proxy.ts, caching behavior
- BullMQ documentation (docs.bullmq.io) -- flows, concurrency, retry patterns
- NestJS documentation (docs.nestjs.com) -- BullMQ integration, SSE endpoints
- Stripe zero-decimal currency documentation -- TWD confirmed as zero-decimal
- Playwright documentation (playwright.dev) -- process model, Docker images

### Secondary (MEDIUM confidence)
- Taiwan building code history (1974 Building Act, 1999 post-921 revision) -- well-documented in public discourse
- Taiwan PDPA general obligations -- public law, specific enforcement patterns less certain
- Cloudflare bot detection vectors -- community-documented, 591-specific stack unverified
- Taiwan real estate listing price formats -- domain knowledge from platform conventions
- Railway vs Fly.io deployment tradeoffs -- training knowledge, pricing may have changed

### Tertiary (LOW confidence)
- rebrowser-playwright anti-detection effectiveness on Taiwan sites -- unverified via live testing
- Taiwan card issuer decline rates on Stripe subscriptions -- anecdotal estimates
- 591/Sinyi/YungChing current feature sets -- training data from late 2024, may have changed

---
*Research completed: 2026-04-08*
*Ready for roadmap: yes*
