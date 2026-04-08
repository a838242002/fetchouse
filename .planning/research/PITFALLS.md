# Pitfalls Research

**Domain:** Taiwan real estate decision intelligence / Playwright scraping / freemium SaaS
**Researched:** 2026-04-08
**Confidence:** MEDIUM-HIGH (training data + Playwright ecosystem knowledge; web access unavailable during research session)

---

## Critical Pitfalls

### Pitfall 1: Playwright Detection by 591.com.tw's Bot Protection Layer

**What goes wrong:**
591.com.tw uses a multi-layer bot detection stack (likely Cloudflare + custom JS challenges). A standard `playwright.chromium.launch()` call will be detected within 1-3 page loads and served either a CAPTCHA, a blank page with 403, or a redirect loop. The worker silently returns empty data or a partial parse, and this looks like a selector bug — not a detection event. The developer wastes days chasing "broken selectors" when the page never loaded real content.

**Why it happens:**
Detection vectors on sites like 591:
- `navigator.webdriver` flag — set to `true` in headless Chromium by default
- Canvas/WebGL fingerprint inconsistency — headless Chrome renders canvas differently than headed; no GPU means WebGL fingerprint differs from real browsers
- TLS fingerprint (JA3/JA4) — Playwright's underlying Chromium emits a distinct TLS handshake pattern that differs from real Chrome; services like Cloudflare fingerprint this at the TCP/TLS layer before any JS runs
- Missing or mismatched browser APIs — `window.chrome`, `navigator.plugins`, `navigator.languages` length, AudioContext fingerprint
- Request header ordering — HTTP/2 header pseudo-fields arrive in a different order from automated clients vs. real browsers
- Timing and mouse movement entropy — zero mouse events, instant navigation, no scroll before clicking

Detection happens at multiple independent layers. Fixing one (e.g., patching `navigator.webdriver`) doesn't help if TLS fingerprint or canvas fingerprint still triggers.

**How to avoid:**
- Use `playwright-extra` with `puppeteer-extra-plugin-stealth` ported to Playwright — patches the most common JS-layer detection vectors
- Launch with a real Chrome binary (`channel: 'chrome'`) rather than bundled Chromium; real Chrome has a matching TLS fingerprint
- Set a realistic `userAgent`, `viewport` (1280x800 or similar, not 1920x1080 default), `locale: 'zh-TW'`, `timezoneId: 'Asia/Taipei'`
- Add realistic delays: `page.waitForTimeout(800 + Math.random() * 1200)` between interactions; scroll before extracting
- For 591 specifically: load the page, wait for the full JS bundle to execute (wait for a known content element, not just `networkidle`), then extract — don't navigate away immediately
- Accept that TLS fingerprint mitigation requires either a real Chrome binary or a proxy service (BrightData, Oxylabs) that handles the TLS layer — there is no pure-Playwright fix for JA3/JA4
- Store a realistic browser context (cookies, localStorage) from a prior session and reuse it across requests; cold sessions are more suspicious

**Warning signs:**
- `page.content()` returns a page with no listing data but a normal-looking HTML skeleton
- Page title is "Just a moment..." or similar Cloudflare challenge text
- Response body contains `cf-ray` headers or `__cf_bm` cookies in requests intercepted via `page.route()`
- Parser returns empty fields but no thrown error — silent failure is the tell
- Parse success rate drops below ~80% during manual test runs

**Phase to address:** Parser foundation phase (Phase 1 / first adapter implementation). Do not ship a 591 adapter without validating detection behavior on a real deployed environment (not just local dev). Local dev often bypasses detection because your IP isn't flagged; Railway/Fly.io IPs may already be in detection lists.

---

### Pitfall 2: DOM Selector Brittleness — Silent Breakage After Site Redesigns

**What goes wrong:**
591 and Sinyi redesign their listing pages 2-4 times per year. CSS class selectors like `.detail-price` break silently — the parse job succeeds with exit code 0, the listing is saved, but 6 of 12 fields are `null`. Users see an "analysis" generated from half-empty data. The AI still produces confident-sounding output. Nobody notices until a user complains about obviously wrong data.

**Why it happens:**
Developers write selectors against a snapshot of the DOM at time of development. Sites use generated class names (e.g., `_3xKz7`) or BEM classes tied to component libraries that change on deploys. Text-based queries ("find the element containing 總價") are more resilient but slower to write. Developers default to CSS classes because that's the natural Playwright idiom.

**How to avoid:**
- Prefer semantic selectors over class selectors: `page.getByText('總價')`, `page.locator('[data-testid="price"]')`, or XPath based on label-to-value DOM proximity
- Write selectors using relative position to stable anchor text: "find the next sibling of the element containing '總價'" survives class renames
- Add a **field presence assertion** after every parse: if `price` is null AND `address` is null AND `size` is null simultaneously, that's a parse failure, not a legitimate listing — throw rather than silently persist
- Write a **fixture test suite**: save 3-4 raw HTML snapshots per adapter and run parser unit tests against them in CI. This catches selector rot before users hit it
- Add a **parse health metric**: track `null_field_rate` per adapter per day. If it spikes above a threshold (e.g., 20% of fields null), page a health check

**Warning signs:**
- A listing saves successfully but the analysis report reads "insufficient data to analyze"
- Price field is null but address is populated — suggests class-level selector change to just the price section
- Multiple users report the same adapter broken on the same day (correlates with a site deploy)
- CI fixture tests fail after passing for months

**Phase to address:** Parser foundation (write fixture tests from day 1). Health metrics phase (later). The fixture test approach must be built in the first adapter sprint, not retrofitted.

---

### Pitfall 3: Price Normalization Silent Corruption

**What goes wrong:**
Taiwan real estate listings use at least 6 price formats. Incorrect normalization produces a price stored as NT$68,000 (actual: NT$68,000,000). The rule-based scorer then flags it as "well below market" — technically correct — and generates a confident AI analysis recommending purchase. The error is not detectable from the UI. If the user trusts the platform and uses it to inform a real estate decision, the consequences are serious.

**Why it happens:**
The formats that commonly cause corruption:
- `萬` unit assumed inconsistently: `680萬` = NT$6,800,000 but developer multiplies by 10,000 and gets the right number; `6800萬` = NT$68,000,000 but a regex that strips `萬` and multiplies by 10,000 on the raw string gets it wrong if the stripped number is already in units of 10,000
- Per-ping vs. total price conflation: `單價 45萬/坪` vs. `總價 1,280萬` — if size is 28 ping and you store the per-ping price as total, analysis is wildly off
- Price ranges: `680-750萬` — which figure to use? Storing the range string as a number fails parsing; some implementations take the lower bound, some take the upper, some average; none document which
- `面議` (negotiable) stored as `null` vs. `0` vs. a sentinel — if stored as `0`, it scores as "extremely underpriced"
- Comma-formatted numbers: `1,280萬` — the comma must be stripped before parsing; naive `parseInt('1,280萬')` returns `1`

**How to avoid:**
- Implement a dedicated `parseTWPrice(raw: string): { amount: number | null; unit: 'total' | 'per_ping'; isNegotiable: boolean; isRange: boolean; rangeLow?: number; rangeHigh?: number }` function — not an inline regex
- The schema must distinguish `negotiable: true` from `price: null` — they mean different things
- Store price ranges explicitly as `price_low` and `price_high` rather than collapsing to one field
- Write a property-based test suite for `parseTWPrice` with at minimum: `680萬`, `6,800萬`, `1280萬`, `45萬/坪`, `680-750萬`, `面議`, `price on request`, `--`, empty string, `0`
- The price scorer must treat `negotiable: true` as "unscored" — never score a negotiable listing as cheap
- Log raw price string alongside parsed value to the database for the first 6 months — this allows auditing without re-scraping

**Warning signs:**
- A listing shows a price score of "significantly below market" for a district where every comparable is in the same range
- Price field is exactly 0 or exactly 1 in the database
- Two listings for obviously similar units in the same building show prices differing by 100x
- AI analysis says "this appears to be very attractively priced" for a listing the user flagged as normal

**Phase to address:** Canonical schema design and normalization layer (Phase 1). The `parseTWPrice` function must be written and unit-tested before any adapter returns data. This is load-bearing infrastructure.

---

### Pitfall 4: Deduplication False Positives — Merging Distinct Units

**What goes wrong:**
Two distinct listings — same building, same floor plan, both 30 ping, both listed at 1,280萬 — are merged into one listing by the dedup system. The user only sees one. If they're comparing properties, they've lost a candidate they may have wanted to consider separately. Worse: if one listing has a red flag (different agent, different disclosure) and the other doesn't, the merge hides that signal.

**Why it happens:**
Naive dedup uses a similarity threshold on `(address, price, size)`. Large buildings in Taipei frequently have many units with identical floor plans sold simultaneously at identical prices by different agents. The distinguishing fields — unit number, floor, cardinal direction, specific agent — are either missing, unparsed, or normalized away.

The inverse failure (false negative — failing to dedup) is less dangerous but creates noise. False positives (merging distinct listings) destroy data.

**How to avoid:**
- Dedup should require **source URL match** as a hard confirmation — same URL = same listing, always merge
- For cross-platform dedup (591 listing vs Sinyi listing for the same unit), require at minimum: address + size (within 1 ping tolerance) + price (within 5% tolerance) + floor number — never deduplicate on address alone
- Treat floor and unit number as **blocking fields**: if floor is known and different, never merge regardless of other similarity
- When uncertain (similarity score 0.7-0.9), create a **"possible duplicate" relationship** instead of a hard merge — show it to the user and let them decide
- The dedup algorithm should be conservative by default: prefer false negatives (showing duplicates) over false positives (hiding a listing)
- Store the confidence score of every dedup decision in the database for auditability

**Warning signs:**
- User reports "I saved this from 591 and Sinyi and now I only see one listing"
- Two listings with different agents but identical price/size/address exist in the candidate pool — suggests false negative (both are actually the same unit, dedup missed it) OR two legitimate separate listings
- A listing disappears from a user's saved list after a re-import of a similar URL

**Phase to address:** Deduplication engine (its own phase or sub-phase). Must be designed conservatively. The user-facing "possible duplicate" UI should exist before hard-merge logic does.

---

### Pitfall 5: AI Analysis Hallucinating District Comparables

**What goes wrong:**
The AI analysis report states "comparable units in 大安區 have recently sold for 1,500萬" — a specific, confident claim. The user trusts it. The claim is fabricated: the model has no access to recent transaction data, the static district table has a median but not recent sales, and the prompt didn't forbid the model from inventing specifics. The user may use this to negotiate down from a fair price, annoying the agent and potentially poisoning the deal.

**Why it happens:**
LLMs are trained to be helpful and complete. When asked to analyze a property without being explicitly told "you do not have access to recent transaction data," they will confabulate plausible-sounding comparable sales. Chinese real estate vocabulary — 成交行情, 實價登錄, 附近行情 — primes the model to produce this pattern. Prompts that say "analyze this listing" without constraints get unconstrained output.

**How to avoid:**
- The system prompt must explicitly state: "你沒有最新的成交資料。不要引用具體的近期成交案例或報價。只能根據提供的數據（靜態區域中位數表、物件本身資料）進行分析。如果你沒有資料支持某個判斷，請明確說明。"
- Pass the static district median as a structured field in the prompt, not free text: `{"district": "大安區", "median_price_per_ping": 1200000}` — the model should use this number, not invent one
- In the output schema (structured JSON response), include a `confidence` field per claim and a `data_basis` field that must reference only: "district_median", "listing_data", "general_knowledge" — if it tries to reference "recent_sales", the output validator rejects it
- Include a visible disclaimer in every report: "此分析基於靜態區域資料與物件本身資訊，不含最新實價登錄資料"
- Test prompts against adversarial inputs: a listing with no district, a listing with price far above median, a listing with missing size — verify the model hedges correctly

**Warning signs:**
- Report text contains phrases like "近期成交" (recent transactions), "據了解" (reportedly), specific NT$ figures not derived from the district table
- Report reads as highly confident even for listings with many null fields
- Two completely different listings in the same district produce nearly identical "comparable" figures

**Phase to address:** AI analysis feature (its own phase). Structured output validation (Zod schema on the AI response) must be built before the feature ships. The system prompt is a product artifact, not an afterthought.

---

### Pitfall 6: Stripe NT$ Billing + Taiwan 發票 Requirements

**What goes wrong:**
Stripe accepts NT$ but with constraints that cause silent payment failures or compliance problems:
- NT$ is a zero-decimal currency in Stripe's API — `amount: 199` means NT$199, not NT$1.99. Many developers copy examples from USD where `amount: 199` means $1.99 and set `amount: 19900` thinking that's NT$199. This results in charging customers NT$19,900 (about US$630).
- Taiwan business customers expect a 電子發票 (electronic invoice / cloud invoice) — a legal tax document required by Taiwan tax law for B2B transactions. Stripe does not generate 電子發票. If you target business buyers on Pro plans, they will ask for 發票; if you can't provide it, they won't subscribe.
- Taiwan card issuers (Bank of Taiwan, Cathay, Fubon) sometimes block foreign-coded merchants for subscription charges. Stripe's Taiwan merchant code may or may not be recognized by every issuer. Expect 5-10% decline rate on first-time subscription charges from Taiwan Visa/Mastercard.

**How to avoid:**
- Always pass `currency: 'twd'` and treat `amount` as the literal NT$ figure with no decimal adjustment: `amount: 199` = NT$199
- Write a unit test: `assert(stripeAmountForNTD(199) === 199)` — document the zero-decimal behavior explicitly in code comments
- V1 scope: target individual buyers (C2C), not businesses — this sidesteps 發票 requirement. Add 發票 support only when a business segment is validated
- Add a visible "Taiwan cards accepted" note at checkout — reduces support tickets
- Test with a real Taiwan-issued card before launch, not just Stripe test cards
- For subscription retry logic, use Stripe's Smart Retries — Taiwan issuers respond better to retries on different days of the month

**Warning signs:**
- Stripe dashboard shows charges for amounts 100x larger than plan price
- Customer support ticket: "I was charged NT$19,900 for a NT$199 plan"
- Subscription churn spike in month 1 — often indicates card-issuer blocking on renewal
- Business users asking "你們有統一編號嗎？" (Do you have a tax ID?) — they need 發票

**Phase to address:** Monetization phase. NT$ zero-decimal must be caught in the first Stripe integration PR via code review and unit test. The 發票 question should be decided up front (defer to C2C only) and documented in PROJECT.md Out of Scope.

---

### Pitfall 7: Solo Dev Maintenance Gravity Wells

**What goes wrong:**
Certain features consume disproportionate ongoing maintenance relative to their user value. For a solo developer, one maintenance gravity well can block all feature development for weeks. The features most commonly underestimated:

1. **Facebook listing parsing**: Facebook's DOM changes every 2-4 weeks due to A/B tests, login wall changes, and anti-scraping measures. A "best-effort text extraction" parser requires constant attention for zero revenue contribution.
2. **Price history tracking**: Requires a job to re-fetch every saved listing periodically, which means a crawler (not a paste-URL flow), which is scope creep disguised as a feature.
3. **Side-by-side comparison of more than 3 listings**: Responsive layout for 5-column comparison on mobile becomes its own product design problem.
4. **Email notifications**: "Notify me when price drops" requires a job scheduler, templating, unsubscribe flow, bounce handling, and deliverability management.

**Why it happens:**
These features are easy to prototype and demo, which makes them feel done. The maintenance tail (schema migrations when Facebook changes, re-fetch jobs, deliverability monitoring) is invisible at demo time.

**How to avoid:**
- Facebook: V1 should be manual field completion form only — don't implement DOM parsing. Document this decision. Revisit only after validating that Facebook is a significant traffic source.
- Price history: Track history only on explicit re-import by the user (paste the same URL again) — not via automated re-fetch. This gives history data without requiring a crawler.
- Comparison: Build 3-listing comparison only; add 4th and 5th as Pro feature only after validating demand
- Email notifications: Defer entirely to V2. Use in-app notification (database record) in V1.

**Warning signs:**
- You're spending more than 2 hours/week on Facebook parser maintenance
- A feature requires a new background job that isn't the existing Playwright parse queue
- A feature requires vendor integration (email provider, SMS) before core product is validated

**Phase to address:** Architecture decisions phase (before any feature is built). These decisions belong in PROJECT.md Out of Scope with explicit rationale, not discovered post-build.

---

### Pitfall 8: Legal and TOS Exposure

**What goes wrong:**
591.com.tw's Terms of Service prohibit automated scraping. Sinyi similarly restricts automated access. If the platform becomes successful enough to be noticed, a cease-and-desist is possible. More concretely: Taiwan's Personal Data Protection Act (個人資料保護法, PDPA) applies if listings contain personal information — specifically, agent phone numbers and contact names scraped from listing pages.

**Why it happens:**
- The URL-paste model feels legally different from crawling (user initiates each request, not an automated crawler) — but this distinction may not survive legal scrutiny
- Developers store every field they can parse, including agent contact info, without considering whether storing contact data of natural persons triggers PDPA obligations

**How to avoid:**
- URL-paste-only model is the correct framing — document that the user is directing the browser action, not an automated system. This is the same model as Pocket, Instapaper, and similar "save a URL" tools. Maintain this framing in product copy.
- Do not store agent names, agent phone numbers, or agent email addresses. Parse them for display during the session if needed, but do not persist to the database. The platform's value is in the listing data (price, size, location), not the contact info.
- Add a `robots.txt`-check step to the parser: if the target domain's `robots.txt` disallows your user-agent, log it and display a warning to the user rather than scraping anyway
- Include a Terms of Service for Fetchouse that explains data usage, and a Privacy Policy. These are required to sign up for Stripe and are legally expected under Taiwan's PDPA.
- Rate limit: even in URL-paste mode, add a minimum 3-second delay between any two parse requests per user — this keeps the behavioral profile closer to a human user browsing.

**Warning signs:**
- Agent contact fields appear in the database schema — remove them
- Parse rate from a single IP exceeds 10 requests/hour — even if from different users, the IP looks like a crawler
- A legal notice or C&D arrives — escalation path must exist (a Taiwan-registered lawyer contact)

**Phase to address:** Parser foundation phase and legal/compliance review before public launch. The "don't persist personal data" rule must be enforced at the schema level, not as a convention.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Hardcoded district median table as a TypeScript const | Zero infrastructure, no admin UI needed | Table goes stale; updating requires a code deploy | V1 only; must be extracted to DB before user-editable or if medians are found to be wrong |
| CSS class selectors in Playwright adapters | Fast to write | Break silently on site redesigns | Never — use semantic/text-based selectors from day 1 |
| Single BullMQ queue for all parse jobs | Simple setup | High-priority user-initiated parses queue behind retry storms | Acceptable in V1; add priority queue if user-facing latency becomes visible |
| Facebook as manual-form-only | Avoids DOM parsing maintenance | Users with Facebook listings have worse UX | Acceptable in V1; reassess after user interviews |
| Static Zod schema for AI output | Validates structure | Model output format may shift with model updates | Acceptable; pin model version and add model version to schema version tracking |
| No email notifications | Zero infrastructure | Users don't return without prompts | Acceptable in V1 if in-app state shows "new analysis ready" |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|-----------------|
| Stripe NT$ | `amount: 19900` thinking it means NT$199 (100x overcharge) | `currency: 'twd'` is zero-decimal: `amount: 199` = NT$199 |
| Playwright on Railway/Fly.io | Works locally, detected on cloud IPs | Test anti-detection on the actual deployment platform before launch; cloud IPs are pre-flagged |
| BullMQ + NestJS | Job processor crashes silently if the NestJS module isn't in the right lifecycle hook | Register BullMQ processor in `onModuleInit`, not constructor; add global uncaught rejection handler |
| Drizzle migrations | Running `drizzle-kit push` in production without reviewing the diff | Always `drizzle-kit generate` + review SQL + apply with `migrate()` in a controlled deploy step |
| Claude API (Anthropic) | No retry on 529 (overloaded) responses | Implement exponential backoff with jitter; treat 529 as retryable, not fatal |
| 591.com.tw | Trusting `networkidle` as "page is ready" | 591 uses lazy-loaded content; wait for a specific content selector, not network idle |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Playwright browser instance per request | Parse queue backs up; memory spikes on concurrent requests | Use a browser pool (single browser, multiple contexts); reuse browser across jobs | At 5+ concurrent parse requests |
| Storing full page HTML in database | Storage costs grow linearly with listings; query times increase | Store only parsed fields + raw price string; never store full HTML | At ~10,000 listings |
| N+1 queries on listing list view | Dashboard loads slowly with many saved listings | Eager-load tags, scores, and dupe-group in one query; use Drizzle's `with` joins | At 50+ saved listings per user |
| Running dedup on every import synchronously | Parse job blocks on full-collection scan | Dedup runs as a separate async job after parse completes; use blocking-key index on address hash | At 200+ listings per user |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Storing agent phone numbers from listings | PDPA violation; personal data of a third party without consent | Schema-level enforcement: no `agent_phone` column exists |
| Exposing raw Playwright errors to client | Reveals infrastructure details (browser version, IP, proxy config) | Catch all parser errors in the job worker; return a typed `ParseError` with code only |
| No rate limiting on the parse endpoint | A user can trigger unlimited Playwright jobs, exhausting server resources | BullMQ concurrency limit + per-user job rate limit (max 5 active jobs per user) |
| Stripe webhook without signature verification | Replay attacks; fake payment events | Always verify `stripe.webhooks.constructEvent()` with the webhook secret |
| Trusting user-supplied URL without validation | SSRF: a user pastes `http://localhost:6379/` or an internal IP | Allowlist URL patterns to known domains (591.com.tw, sinyi.com.tw, yungching.com.tw) before dispatching to Playwright |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Showing "analysis loading..." with no timeout | User thinks the app is broken if parse takes >30s | Show progress steps: "Fetching page → Parsing data → Generating analysis" with per-step timeouts |
| Displaying null fields as empty strings | User sees a listing with blank price, blank size — assumes the tool is broken | Show "Not available" for null fields with a tooltip explaining why (e.g., "This field was not found on the source page") |
| No explanation of the price score | User sees "score: 72/100" with no interpretation | Pair score with a one-sentence explanation: "Listed 8% below the 大安區 median of 1,100萬" |
| Dedup merge with no indication | User saved a listing from 591 and Sinyi; only one appears — they think a listing was deleted | Show "This listing was matched to your existing 591 listing" with a link to both sources |
| Freemium limit hit mid-flow | User imports their 6th listing, it processes fully, then they're told they can't save it | Check freemium limit before dispatching the parse job, not after |

---

## "Looks Done But Isn't" Checklist

- [ ] **Parser:** Returns success status — verify that all 8+ core fields (price, size, address, floor, age, type, district, total_floors) are non-null before declaring parse successful
- [ ] **Price normalization:** Handles `面議` — verify it's stored as `negotiable: true`, not `price: 0` or `price: null`
- [ ] **Dedup:** Groups listings — verify that two listings for the same URL produce one record, not two
- [ ] **AI analysis:** Generates a report — verify the report does not contain specific comparable sale figures the system prompt did not provide
- [ ] **Stripe:** Charges NT$199 — verify in Stripe dashboard that the amount is `199` (not `19900`) for the NT$199 plan
- [ ] **Freemium gating:** Allows 5 free saves — verify that the 6th save is blocked at job dispatch time, not post-parse
- [ ] **Facebook flow:** Shows manual form — verify that the parser does not attempt DOM extraction on facebook.com and silently return empty data

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Selector breakage on 591 after redesign | LOW (if fixture tests exist) | Update selectors against new HTML snapshot; run fixture tests; deploy. 1-2 hours. |
| Selector breakage discovered by user (no tests) | MEDIUM | Build fixture from live page; write test; fix selector; deploy. 4-8 hours plus user trust damage. |
| Price normalization bug causing wrong stored prices | HIGH | Write migration to re-parse raw price strings (if stored) or mark affected listings as requiring re-import; notify affected users. 1-2 days. |
| Dedup false positive (merged distinct listings) | MEDIUM | Introduce "unmerge" admin tool; notify affected users; re-import both listings. Schema must support soft-merge reversal from day 1. |
| Stripe overcharge (NT$ decimal bug) | HIGH | Full refund via Stripe dashboard; correct code; notify affected users; potential reputation damage. |
| AI hallucinated comparables reported by user | LOW-MEDIUM | Strengthen system prompt; add output validator; no data is corrupted, but trust damage requires addressing. |

---

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Playwright detection | Phase 1: Parser foundation | Manual test against 591 on deployed environment (not localhost); parse success rate >90% |
| Selector brittleness | Phase 1: Parser foundation | Fixture tests for all adapters pass in CI |
| Price normalization | Phase 1: Canonical schema | Unit tests for `parseTWPrice` cover all 10+ input formats |
| Dedup false positives | Phase 2: Deduplication engine | Test with known same-building-different-unit scenario; confirm no merge |
| AI hallucination | Phase 3: AI analysis | Adversarial prompt tests; output validator rejects uncited comparables |
| Stripe NT$ decimal | Phase 4: Monetization | Unit test `stripeAmountForNTD(199) === 199`; Stripe dashboard verification |
| Solo dev gravity wells | Phase 0: Architecture decisions | Facebook and email notifications in Out of Scope; documented in PROJECT.md |
| Legal/PDPA | Phase 1 + Pre-launch | No `agent_phone` column in schema; SSRF allowlist in URL validator; Privacy Policy published |

---

## Sources

- Playwright documentation and community knowledge (training data, confidence: HIGH for JS-layer detection vectors)
- Cloudflare bot detection behavior: well-documented in scraping community (confidence: MEDIUM — specific 591.com.tw protection layer unverified via live testing)
- Taiwan PDPA (個人資料保護法): public law (confidence: HIGH for general obligations; specific enforcement patterns: MEDIUM)
- Stripe zero-decimal currency documentation: NT$ is listed as zero-decimal in Stripe docs (confidence: HIGH)
- Taiwan real estate listing formats: domain knowledge from listing platform conventions (confidence: HIGH)
- LLM hallucination patterns in constrained domains: well-established behavior (confidence: HIGH)

---
*Pitfalls research for: Taiwan real estate decision intelligence SaaS (Fetchouse)*
*Researched: 2026-04-08*
