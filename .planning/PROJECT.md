# Fetchouse

## What This Is

Fetchouse is a house-buying decision intelligence platform for Taiwan. It helps buyers collect listings from multiple sources (591, Sinyi, YungChing, Facebook), deduplicate them across platforms, score each listing on price reasonability, completeness, and risk, and generate AI-assisted analysis reports — all from a simple URL paste flow. It is not a listing aggregator; it is a decision-support tool.

## Core Value

A buyer pastes a listing URL and gets back an instant, structured analysis they can act on — with risk flags, price scoring, and AI recommendations — that no single listing platform provides.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can import a listing by pasting a URL (591, Sinyi, YungChing, Facebook)
- [ ] Listings are parsed and normalized into a canonical schema
- [ ] Duplicate listings across platforms are detected and grouped
- [ ] Each listing receives a rule-based price score, completeness score, and risk score
- [ ] User can save, tag, and annotate listings
- [ ] User can compare up to 5 listings side-by-side
- [ ] User can generate an AI-assisted analysis report per listing
- [ ] Free/Pro/Report monetization tiers with Stripe
- [ ] Price history is tracked across re-imports

### Out of Scope

- Full-site crawling / scheduled scraping — V1 is URL-paste only, no batch imports
- Official API integrations — none exist for these platforms
- Mobile native app — web-first
- Real-time collaboration / multi-user workspaces — solo buyer use case
- Rental listings (rent) — focus on buy transactions in V1

## Context

- Target market: Taiwan residential property buyers (Taipei, New Taipei primary)
- Key platforms: 591.com.tw, Sinyi Realty, YungChing Realty, Facebook housing groups
- Parser strategy: Playwright-based single-page extraction per URL; no crawlers
- Facebook listings: partial parse + manual field completion form in V1
- Pricing data: rule-based scoring against hardcoded district median table (25 Taipei + New Taipei districts); no live data feed
- Monetization: freemium (5 saved / 1 compare free), Pro NT$199/mo, Report NT$99 one-time
- Solo developer: all architecture decisions optimize for solo-dev shipping speed

## Constraints

- **Tech Stack**: Next.js (web) · NestJS (API + worker) · Playwright (parser) · PostgreSQL · Redis + BullMQ · Turborepo monorepo
- **Ingestion**: URL-paste only — no crawlers, no scheduled scraping
- **Facebook**: manual field completion as primary V1 path; text extraction as best-effort
- **Pricing reference**: static district table V1; no live market data API
- **Deployment**: single developer, Railway or Fly.io recommended

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Playwright worker for parsing | No official APIs; need real page rendering | — Pending |
| Monorepo (Turborepo + pnpm) | Shared types/db package across api + worker + web | — Pending |
| BullMQ for job queue | Redis-native, Nest-friendly, retry/backoff built-in | — Pending |
| Drizzle ORM (over Prisma) | Lighter, faster migrations, better TypeScript inference | — Pending |
| Static district price table | No live data source available; rule-based is sufficient for V1 | — Pending |
| Stripe for payments | Simplest path to NT$ billing for Taiwan users | — Pending |
| Claude claude-sonnet-4-6 for analysis | Best quality/cost ratio for structured Chinese text generation | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-08 after initialization*
