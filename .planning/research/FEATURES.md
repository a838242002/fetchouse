# Feature Research

**Domain:** Taiwan residential property decision-support / proptech SaaS
**Researched:** 2026-04-08
**Confidence:** MEDIUM (external search tools unavailable; based on training knowledge of Taiwan proptech ecosystem, 591/Sinyi/YungChing platform behaviors, and global proptech patterns. Flag for validation before roadmap is locked.)

---

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Save a listing | Every listing tool since Zillow 2006 has this; users won't return without a persistent shortlist | LOW | Needs auth; anonymous save-to-localStorage is acceptable MVP fallback |
| Free-text notes per listing | Buyers take notes mentally; they expect to externalize them | LOW | Single textarea, no rich text needed in V1 |
| Status labels per listing | Buyers mentally track "need to visit", "visited", "made offer" — they expect the tool to mirror this | LOW | Fixed enum: Saved / Viewing Scheduled / Visited / Offer Made / Rejected / Purchased |
| Price-per-sqm display | 591 and every Taiwan agent quotes 坪 (ping) pricing; buyers are conditioned to think in NT$/坪 | LOW | Must convert from total price + area; show both 坪 and m² |
| Cross-source deduplication grouping | Once a buyer sees the same listing on 591 and Facebook, they expect the tool to know it's the same property | MEDIUM | Core promise of the product; fuzzy match on address + price + area; confidence score needed |
| Listing detail view with all parsed fields | Users pasted a URL — they expect to see the extracted data back, not just the raw page | LOW | Canonical schema display: address, price, area, age, floor, parking, etc. |
| Side-by-side comparison | Every real estate decision involves comparing options; this is table stakes for decision tools | MEDIUM | Up to 5 listings; column-per-listing layout; highlight best/worst per field |
| Basic search / filter within saved listings | Once a user has 10+ listings, they need to find specific ones | LOW | Filter by status, district, price range, tags — no full-text search needed in V1 |
| Mobile-responsive layout | Taiwan buyers research on mobile heavily; a desktop-only UI loses them | MEDIUM | Next.js responsive; not a native app but must be usable on iPhone |
| Listing age / freshness indicator | Taiwan market moves fast; a listing from 6 months ago is probably gone | LOW | Show import date + "last seen" on re-import; flag listings not re-checked in 30+ days |

---

### Differentiators (Competitive Advantage)

Features that set the product apart. Not expected from a simple bookmark tool, but deliver the core value proposition.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Price score against district median (NT$/坪) | 591/Sinyi show no context for whether a price is fair; buyers are left guessing | MEDIUM | Rule-based: compute listing NT$/坪, compare to static district median table (25 Taipei + NTP districts), return score + delta %. Hardcode medians from interior ministry data; update quarterly |
| Building age risk flag with 921 threshold | Pre-1999 buildings predate 9/21 earthquake code revision; buyers fear structural risk but no platform flags this clearly | LOW | Flag any building completed before 1999-12-31 as "Pre-921 Code" (老屋). Flag pre-1975 as "Pre-modern code" (危老). Show estimated seismic risk tier |
| Composite risk score | No Taiwan platform synthesizes risk factors into a single score buyers can act on | MEDIUM | Weighted combination of: building age, floor position (ground/top), legal status (leasehold), location taboos, completeness gaps. Output: 0–100 score + breakdown |
| Ground floor / top floor flags | Ground floor = flooding + security risk; top floor = roof leak risk. Taiwan buyers widely know this but no platform flags it | LOW | Parse floor data; flag floor=1 and floor=top. Include building total floors context |
| Leasehold vs freehold detection | 地上權 (leasehold) listings look like freehold on 591 but are far less valuable; buyers get burned | LOW | Parse for 地上權 keyword in listing data; flag prominently. HIGH severity risk flag |
| Proximity taboo detection | Taiwan buyers avoid funeral homes (殯儀館), temples (certain types), factories, high-voltage towers. No platform flags these | HIGH | Requires geocoding + POI database. Scope V1 to: flag if listing description mentions taboo keywords; defer geocoding to V2 |
| AI analysis report (structured) | Natural language synthesis of all scores + flags into a readable recommendation is something no Taiwan listing platform offers | HIGH | Claude claude-sonnet-4-6 call with structured prompt: input canonical listing JSON, output sections: summary, price assessment, risk summary, questions to ask the agent, recommended next step. Chinese output |
| Completeness score | Listings with missing data (no floor, no age, no parking info) are a risk signal; no platform tells you what's missing | LOW | Count missing critical fields against canonical schema; output % complete + list of missing fields |
| Price history tracking per listing | Re-imported listings reveal price cuts (減價) which are strong negotiation signals; no platform tracks this for the buyer | MEDIUM | On re-import, compare price to previous import; store history array; show delta + sparkline |
| Duplicate merge UX | When duplicates are detected, surfacing them clearly and letting the user confirm/merge is novel | MEDIUM | Show grouped duplicate card with match confidence; user can merge (keep one canonical record), keep separate, or mark as "definitely same" |
| Tags (user-defined) | Buyers want personal org systems: "near school", "agent responsive", "needs renovation" | LOW | Freeform string tags; autocomplete from user's own tag history |

---

### Anti-Features (Deliberately Avoid in V1)

Features that seem like natural additions but create scope, legal, or UX problems.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Full-site crawler / batch import | "I want to import all listings in Daan district" feels powerful | Scraping at scale violates 591/Sinyi ToS, risks IP blocks and legal exposure; also conflicts with the product identity (decision tool, not aggregator) | Stay URL-paste only; let users self-select listings worth analyzing |
| Live market price feed | Price-per-sqm comparison needs data; buyers want "real-time" | No official API exists; scraping at scale is fragile and legally risky; static district medians are sufficient for scoring | Update static table from interior ministry open data quarterly; be transparent about data age |
| Agent / seller contact flow | "Connect me to the agent" feels like a natural next step | Turns product into a lead-gen marketplace; legal exposure; agents will game the platform | Show agent contact info already in listing; redirect to source URL for contact |
| Mortgage calculator | Buyers calculate affordability; this seems like a useful companion | Every bank website and 591 already has one; adds development cost with zero differentiation | Link to established calculator (e.g., land bank mortgage calc) |
| Multi-user / team workspace | "My spouse and I are looking together" is a real use case | Real-time sync, conflict resolution, notification system — multiplies complexity 3x; sole-dev cannot ship this in V1 | Export to PDF / share-by-link as read-only report instead |
| AI chat / conversational interface | Feels modern and impressive | Open-ended conversation is expensive to constrain; buyers ask off-topic questions; structured report is faster and more actionable | Structured AI report with fixed sections; feels complete without open-ended chat |
| Automated price alerts | "Notify me when price drops" is a common ask | Requires polling/scheduling infrastructure + email delivery system; the platform is URL-paste-only not a live monitor | Price history on re-import achieves same value; user re-pastes URL to check |
| Rental listings | Buyers sometimes rent before buying; might want both | Completely different schema, pricing logic, risk factors, and user journey; doubles domain complexity | Scope to purchase transactions only in V1; add rental as distinct V2 module |
| Agent ratings / reviews | Social proof on agents feels useful | UGC moderation, defamation exposure, agent complaints, gaming incentives — this is a multi-year product problem | Out of scope; not part of the decision-support thesis |
| Map-based listing browser | Pretty and expected on Zillow/Redfin | Fetchouse doesn't have a listing inventory to browse; it analyzes listings the user brings. Map browsing implies crawler data | On listing detail view, embed a map showing the address location only — not a browse surface |

---

## Feature Dependencies

```
[URL Import / Parser]
    └──requires──> [Canonical Schema]
                       ├──requires──> [Listing Detail View]
                       ├──requires──> [Price Score]        ──requires──> [District Median Table]
                       ├──requires──> [Risk Score]         ──requires──> [Building Age Flag]
                       ├──requires──> [Completeness Score]
                       └──requires──> [Deduplication]

[Save Listing]
    └──requires──> [Auth / User Account]
                       └──requires──> [Listing Collection]

[Tags]            ──enhances──> [Save Listing]
[Status Labels]   ──enhances──> [Save Listing]
[Notes]           ──enhances──> [Save Listing]

[Comparison View]
    └──requires──> [Save Listing] (need ≥2 saved listings to compare)

[AI Analysis Report]
    └──requires──> [Canonical Schema]
    └──requires──> [Price Score]
    └──requires──> [Risk Score]
    └──requires──> [Completeness Score]
    └──enhances──> [Comparison View] (report per listing in comparison)

[Price History]
    └──requires──> [Re-import] (second URL-paste of same listing)
    └──requires──> [Canonical Schema] (to diff fields across imports)

[Duplicate Detection / Merge]
    └──requires──> [Canonical Schema] (matching requires normalized fields)
    └──enhances──> [Save Listing] (merge UI lives in collection)

[Monetization Gates]
    └──requires──> [Auth / User Account]
    └──requires──> [Stripe Integration]
    └──gates──> [Save Listing] (free tier: 5 max)
    └──gates──> [Comparison View] (free tier: 1 compare)
    └──gates──> [AI Analysis Report] (per-report purchase or Pro)
```

### Dependency Notes

- **Parser requires canonical schema:** Every downstream feature (scoring, comparison, AI report, dedup) reads from the canonical schema. Parser must produce a fully normalized record before any other feature can function. This makes Phase 1 the entire foundation.
- **Risk score requires building age flag:** The composite risk score cannot be meaningful without the age field. If the parser can't extract age (common on Facebook listings), the completeness score captures this gap and risk score is marked partial.
- **AI report requires all three scores:** The AI prompt is most valuable when it has price delta, risk breakdown, and completeness flags as structured inputs. Ship scoring before the report generation feature.
- **Price history requires re-import:** This is a passive feature — it activates the second time a user pastes a URL they've pasted before. Deduplication logic (hash on normalized URL or address+price) is shared infrastructure with duplicate detection.
- **Comparison requires saved listings:** A user can't compare until they've saved at least 2 listings. Comparison is gated on collection being functional.

---

## MVP Definition

### Launch With (V1)

Minimum viable product — what's needed to validate the core thesis: "paste a URL, get actionable analysis."

- [x] URL paste + Playwright extraction — without this, nothing works
- [x] Canonical schema normalization — foundation for all features
- [x] Listing detail view with parsed fields + completeness score — immediate value on paste
- [x] Price score vs district median (NT$/坪) — core "is this price fair?" answer
- [x] Building age risk flag (pre-1999 / pre-1975 thresholds) — highest-stakes Taiwan-specific risk
- [x] Ground floor / top floor / leasehold flags — fast wins, low complexity, meaningful risk signals
- [x] Composite risk score — synthesizes flags into one number
- [x] Save listing + Auth — required for any return usage
- [x] Status labels, notes, tags — makes the tool a real workflow tool, not just a one-shot analyzer
- [x] Cross-source duplicate detection — core differentiator, surfaces on collection view
- [x] Side-by-side comparison (up to 5) — table stakes for decision tools
- [x] AI analysis report (per listing) — the "wow" moment that justifies Pro/Report pricing
- [x] Price history on re-import — passive feature, high value, low incremental cost
- [x] Free/Pro/Report monetization tiers with Stripe — required to validate willingness to pay

### Add After Validation (V1.x)

Features to add once core is working and users are active.

- [ ] Proximity taboo detection (geocoding + POI) — add when geocoding infrastructure is in place; high Taiwan-specific value but HIGH complexity
- [ ] Export to PDF / share-by-link (read-only) — add when users ask "how do I share this with my spouse/agent"
- [ ] Collection folders / boards — add when users have 20+ listings and need org beyond tags
- [ ] Batch re-check prompt (re-import all listings) — add when users have large collections and want freshness check
- [ ] District comparison summary (aggregate stats across user's saved listings) — add when collection size makes this meaningful

### Future Consideration (V2+)

Features to defer until product-market fit is established.

- [ ] Mobile native app — after web usage patterns are understood
- [ ] Live price feed integration — if/when Taiwan government open data API matures
- [ ] Multi-user / shared workspace — after validating solo buyer PMF
- [ ] Rental listings module — separate product effort after purchase module is stable
- [ ] Agent comparison / rating — separate product thesis; defer indefinitely
- [ ] Floor-plan analysis via image AI — interesting but requires different tech stack component

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| URL paste + parser | HIGH | HIGH | P1 |
| Canonical schema | HIGH | MEDIUM | P1 |
| Price score vs district median | HIGH | LOW | P1 |
| Building age risk flag (921 threshold) | HIGH | LOW | P1 |
| Leasehold detection | HIGH | LOW | P1 |
| Ground / top floor flag | HIGH | LOW | P1 |
| Completeness score | HIGH | LOW | P1 |
| Save listing + auth | HIGH | MEDIUM | P1 |
| Status labels + notes + tags | HIGH | LOW | P1 |
| Duplicate detection (fuzzy match) | HIGH | MEDIUM | P1 |
| Comparison view (≤5 listings) | HIGH | MEDIUM | P1 |
| AI analysis report | HIGH | MEDIUM | P1 |
| Price history on re-import | MEDIUM | LOW | P1 |
| Monetization tiers + Stripe | HIGH | MEDIUM | P1 |
| Proximity taboo detection (geocoding) | HIGH | HIGH | P2 |
| PDF export / share link | MEDIUM | MEDIUM | P2 |
| Collection folders | MEDIUM | LOW | P2 |
| Mobile-optimized layout | MEDIUM | MEDIUM | P2 |
| District aggregate dashboard | LOW | MEDIUM | P3 |
| Mortgage calc integration | LOW | LOW | P3 |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

---

## Competitor Feature Analysis

Note: Based on training knowledge of 591, Sinyi, YungChing as of late 2024. External web access unavailable to verify current state. Treat as MEDIUM confidence; validate against live platforms before roadmap is locked.

| Feature | 591.com.tw | Sinyi (信義房屋) | YungChing (永慶房屋) | Fetchouse Approach |
|---------|------------|-----------------|---------------------|-------------------|
| Listing search + filter | Yes (extensive) | Yes (agent-curated) | Yes (agent-curated) | N/A — not a listing database |
| Price per 坪 display | Yes | Yes | Yes | Yes + scored vs district median |
| Building age display | Sometimes (varies by listing) | Sometimes | Sometimes | Always + risk-flagged |
| Saved listings / favorites | Yes (basic) | Yes (basic) | Yes (basic) | Yes + status tracking + notes + tags |
| Side-by-side comparison | No | No | No | Yes (up to 5) |
| Price history | No (buyer-facing) | No | No | Yes (on re-import) |
| Cross-platform deduplication | N/A (single platform) | N/A | N/A | Yes (core feature) |
| Risk scoring | No | No | No | Yes (composite score) |
| AI report / analysis | No | No | No | Yes (Claude claude-sonnet-4-6, structured Chinese) |
| 921 earthquake code flag | No | No | No | Yes |
| Leasehold (地上權) flag | Buried in description | Buried in description | Buried in description | Prominent risk flag |
| Ground / top floor flag | No | No | No | Yes |
| Proximity taboo detection | No | No | No | V1.x (text-based); V2 (geocoding) |
| Facebook listing support | No | No | No | Yes (manual field completion) |
| Monetization model | Free (ad-supported) | Free (lead-gen to agents) | Free (lead-gen to agents) | Freemium + Pro NT$199/mo + Report NT$99 |

### What Competitors Do Well (Don't Reinvent)

- **591**: Breadth of inventory, detailed filter system, map browsing. Best-in-class for discovery.
- **Sinyi/YungChing**: Agent relationship management, in-person viewing scheduling, mortgage introductions.

### What Competitors Don't Do (Our Opportunity)

- No platform synthesizes risk factors into an actionable score.
- No platform does cross-platform deduplication.
- No platform gives buyers an AI-generated structured analysis in Chinese.
- No platform tracks price history from the buyer's perspective.
- No platform flags 921 seismic code status, leasehold, floor position risks in a unified way.
- No platform supports Facebook group listings (a significant informal market).

---

## Taiwan-Specific Feature Notes

### Building Age Concerns (老屋 / 危老)

- **921 earthquake (1999-09-21)**: Taiwan updated its seismic building code after the 921 earthquake. Buildings completed before 1999 predate the updated code. This is the most commonly cited age threshold by Taiwan buyers and agents.
- **Pre-1975 buildings**: Pre-date the original 1974 building code; considered highest structural risk category (危老).
- **老屋 (old house)**: Colloquially refers to buildings 30+ years old. Many Taiwan buyers set 30-year as their personal cutoff.
- **Recommended flags**: Pre-1975 (HIGH risk), 1975–1998 (MEDIUM risk, pre-921), 1999–2009 (LOW-MEDIUM, early new code), post-2010 (standard).
- **Confidence**: HIGH — this is well-documented in Taiwan real estate discourse.

### Leasehold (地上權)

- 地上權 properties appear on 591 and can superficially resemble freehold listings. Buyers unfamiliar with the distinction can make 7-figure mistakes.
- Leasehold land is government-owned; buyer only owns the building, not the land. Typical lease terms: 50–70 years. Banks often won't mortgage these, or apply heavy discounts.
- Price should be 30–50% lower than equivalent freehold; if it's not, the listing is either mispriced or the buyer is uninformed.
- **Flag logic**: Search for "地上權" in listing title, description, tags. Flag as CRITICAL risk if detected.
- **Confidence**: HIGH.

### Taiwan-Specific Taboos (風水 / Cultural Avoidance)

Buyers in Taiwan (including non-superstitious buyers acting on resale value concerns) avoid:
- Funeral homes / parlors (殯儀館, 葬儀社)
- T-intersection end-of-road position (沖煞 — road pointing directly at building)
- Properties adjacent to large temples with funeral functions
- High-voltage transmission towers (健康 + 風水)
- Factories / industrial zones (noise, smell, health)
- Flood-prone zones (淹水區) — publicly mapped by Water Resources Agency

V1 approach: text scan of listing description for keywords. V2: geocoding + POI query against government open data.
- **Confidence**: HIGH for cultural patterns; MEDIUM for V1 text-scan effectiveness (listings often don't mention these).

### Common Taiwan Listing Fraud / Suspicious Patterns

- **Area inflation**: Listed area includes balconies, parking, or public space not accurately reflected in actual living space. Per-坪 price looks lower than it is.
- **Fake listings as lead magnets**: Listings with photos too good for the price; agent uses them to capture leads and then says "that one sold, but we have others."
- **Price and re-list cycling**: Seller lists high, delists, re-lists at same price to appear "new". Price history tracking exposes this.
- **Missing key data**: No floor, no age, no building name. High correlation with agent laziness or deliberate obfuscation.
- **Completeness score addresses**: missing fields, which surfaces these patterns without requiring fraud-detection framing.

### 591 / Sinyi / YungChing Parser Considerations

- **591.com.tw**: Most structured; listing IDs are numeric and stable. Address, price, area, floor, age, parking, management fee usually parseable from structured fields. Building name sometimes omitted.
- **Sinyi (信義房屋)**: Agent-curated listings; often more complete but more variable layout. URL structure is stable.
- **YungChing (永慶房屋)**: Similar to Sinyi; structured listing pages with dedicated fields.
- **Facebook housing groups**: Highly unstructured; text extraction is partial; manual field completion form in V1 is the right call.

---

## Scoring Model Detail (Price + Risk + Completeness)

### Price Score

Inputs: total price (NT$), area (坪), district
Algorithm:
1. Compute listing NT$/坪
2. Look up district median from static table
3. Compute delta %: `(listing_price_per_ping - median) / median * 100`
4. Map to score: >+20% = Expensive (1–3), ±10% = Fair (4–6), -20% = Good Value (7–9), <-30% = flag for inspection (could be leasehold or issue)

Output: score 1–10 + label + delta % + "district median: NT$X/坪"

### Risk Score

Inputs: building age, floor position, leasehold detected, completeness %, taboo keywords found
Weights (suggested V1):
- Pre-1975 building: -30 points
- 1975–1998 building (pre-921): -20 points
- Leasehold detected: -40 points (CRITICAL)
- Ground floor: -10 points
- Top floor: -8 points
- Taboo keyword found: -15 points
- Completeness <60%: -10 points

Output: 0–100 score (100 = lowest risk) + flag list with severity

### Completeness Score

Required fields: price, area (坪), district/address, floor, building floors total, building age/year built, parking, management fee, listing photos present, agent contact info

Score: (present fields / total required fields) * 100

Output: % complete + "Missing: [field list]"

---

## Monetization Feature Gating

Freemium design principles for proptech: gate on volume and premium outputs, not basic usability. A user who can't save anything or see any analysis will not convert.

| Feature | Free | Pro (NT$199/mo) | Report (NT$99/report) |
|---------|------|-----------------|----------------------|
| URL import + parse | Yes (unlimited) | Yes | Yes |
| View price / risk / completeness scores | Yes (unlimited) | Yes | Yes |
| Save listings | Max 5 | Unlimited | Unlimited |
| Tags + notes + status | Yes (on saved) | Yes | Yes |
| Side-by-side comparison | 1 per day | Unlimited | — |
| AI analysis report | — | Included (unlimited) | One report per purchase |
| Price history | First 2 imports | Unlimited | — |
| Duplicate detection | Yes | Yes | Yes |
| Export / share | — | Yes | Yes (for that report) |

Gate rationale:
- **Save limit (5)**: Forces upgrade decision around 1–2 weeks of active use; doesn't block value discovery.
- **Comparison (1/day free)**: Comparison is a high-value feature that demonstrates Pro value; one free use per day lets users experience it before paying.
- **AI report gated hardest**: Highest cost feature (LLM call); gated to drive either subscription or per-report purchase. Per-report at NT$99 lets non-subscribers get one report for a listing they're seriously considering.

---

## Sources

- Training knowledge of 591.com.tw, Sinyi, YungChing platform feature sets (as of late 2024 — validate against live platforms)
- Training knowledge of Taiwan building code history: 1974 Building Act, 1999 post-921 seismic code revision
- Training knowledge of Taiwan real estate buyer behavior, 地上權 market dynamics
- Taiwan Water Resources Agency flood zone data (公開資料) — government open data for V2 taboo detection
- Global proptech feature patterns: Zillow, Redfin, Zoopla, PropertyGuru (Southeast Asia analog) — table stakes derived from these
- PROJECT.md: Fetchouse requirements, tech constraints, monetization model

---
*Feature research for: Taiwan residential property decision-support (Fetchouse)*
*Researched: 2026-04-08*
