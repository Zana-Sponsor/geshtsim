# GeshtSim — Project Instructions for Claude

Read this whole file before doing anything. These rules apply to every task in this repository.

## 1. What we are building

GeshtSim is a travel eSIM store for customers in Iraq and the Kurdistan Region.
Customers pick a country and a plan, pay in Iraqi dinars (IQD), and receive an eSIM (QR code + activation code) automatically.

- Primary language: Central Kurdish (Sorani, `ckb`). Second: Arabic (`ar`). Third: English (`en`).
- Kurdish and Arabic are right-to-left. The whole UI must work correctly in RTL.
- Font: Rabar for ckb, ar and en (same as Welambot, section 11.1). Kurdish copy must be natural Sorani, never a literal translation.
- Most customers arrive from TikTok on mobile phones. Mobile-first always.

## 2. Architecture (do not change without asking)

```
Customer -> Cloudflare (DNS, CDN, DDoS) -> OVHcloud VPS
  Coolify manages everything on the VPS (Docker)
    Traefik      reverse proxy + HTTPS (Coolify default)
    web          Next.js app: customer site + API + admin panel
    worker       background worker (BullMQ)
    PostgreSQL   main database
    redis-queue  Redis for BullMQ queues, rate limits, OTP counters (noeviction + AOF persistence)
    redis-cache  Redis for the fast cache: catalog, prices, rankings (allkeys-lru, no persistence)
External services:
  eSIM providers: eSIM Access (primary), eSIMfly (secondary)
  Payments: FIB, Super Qi (QiCard Payment Gateway), bank cards through Nass Payment
  Email: Resend
  Errors: Sentry
  Backups: daily database backup copied off the VPS
Deploy: GitHub -> Coolify auto deploy
```

## 3. Tech stack

- Language: TypeScript everywhere, `strict: true`. No `any` unless justified in a comment.
- Monorepo: pnpm workspaces + Turborepo.
- Web: Next.js (App Router), Tailwind CSS, shadcn/ui.
- Database: PostgreSQL with Drizzle ORM and drizzle-kit migrations.
- Queues: BullMQ on `redis-queue`. Cache on `redis-cache` (section 10).
- Validation: Zod for every external input (HTTP bodies, webhooks, provider responses, env vars).
- Tests: Vitest (unit/integration), Playwright (end-to-end), k6 (load).
- Logging: structured JSON logs (pino). Errors to Sentry.

## 4. Repository structure

```
geshtsim/
  apps/
    web/          Next.js: customer site, API routes, admin panel
    worker/       BullMQ workers and repeatable jobs
  packages/
    db/           Drizzle schema, migrations, queries
    providers/    one adapter per eSIM provider + shared interface
    payments/     one adapter per payment gateway + shared interface
    pricing/      pure pricing functions (no I/O)
    queues/       queue names, job payload schemas, shared config
    config/       env schema (Zod), shared constants
    i18n/         ckb, ar, en messages
```

## 5. Money rules (critical)

- Never store or calculate money with floating point.
- USD amounts are stored as integer cents (or provider minor units if finer; document it).
- IQD amounts are stored as integer dinars.
- Exchange and pricing settings are stored in the database and editable from the admin panel:
  - `PROFIT_PERCENT` (default 31) — our profit rate on top of the cost, for every plan and every provider.
  - `BUY_RATE` (default 1532.65 IQD per USD) — our real cost of one USD. This is what we pay for the USD balance at eSIM Access.
  - Each provider has its own setting for the currency it charges in and, if it charges in USD, its own buy rate (default = `BUY_RATE`). eSIM Access: USD at 1532.65. eSIMfly: its price list is in IQD; confirm from its API docs which currency it actually charges our balance in.
  - `MIN_PROFIT_SMALL` (default 500 IQD) for plans whose cost is under 3000 IQD.
  - `MIN_PROFIT` (default 1000 IQD) for all other plans.
  - `ROUND_TO` (default 250 IQD).
  - Every change to these settings is saved in the audit log and triggers a price recalculation for all products.
- Cost in IQD (one common unit for every provider), stored as an integer rounded up:
  - Provider charges in USD: `costIqd = ceil(costUsd * providerBuyRate)` (eSIM Access: `costUsd * 1532.65`).
  - Provider charges in IQD: `costIqd = the provider's IQD price` (no conversion).
- Selling price formula (implement in `packages/pricing` as a pure function with full tests):
  - `a = roundUp(costIqd * (100 + PROFIT_PERCENT) / 100, ROUND_TO)`  (always round up; use integer math)
  - `b = roundUp(costIqd + minProfit, ROUND_TO)`
  - `sellIqd = max(a, b)`
  - So the profit is never less than 31% of the cost (rounding up to 250 can only add to it), and never less than the minimum profit.
  - Test case: eSIMfly 5344 IQD → a = 7250, b = 6500 → sell 7250 (profit 1906, 35.7%).
  - Test case: eSIM Access $3.87 → costIqd 5932 → a = 8000, b = 7000 → sell 8000 (profit 2068, 34.9%).
  - Test case: eSIM Access $0.46 → costIqd 706 → a = 1000, b = 1250 → sell 1250 (minimum profit wins).
  - Test: for any cost, `(sellIqd - costIqd) * 100 >= costIqd * PROFIT_PERCENT`.
- Prices shown to the customer are locked into a quote at checkout. The quote expires after 15 minutes (editable), so an old price is never held for long. After payment the customer is never charged more.
- Never silently sell at a loss. Fallback rules after payment are in section 6.1.

## 6. Plans and providers

- Every provider adapter implements one shared interface: list packages, order eSIM, get eSIM profile, top up, cancel/refund unused eSIM, get usage, verify and parse webhooks, get balance.
- Never invent provider API fields or endpoints. Build adapters only from the official API documentation. If documentation is missing or unclear, stop and ask me.
- Normalize every plan into one spec:
  - country or region, plan type (fixed or unlimited), data amount, validity days,
  - daily high-speed cap, speed after the cap, IP location, top-up support, network operator.
- Two plans are equivalent only if their specs match. A plan that drops to 384 kbps is NOT equivalent to one that drops to 1 Mbps.
- Each product shown to customers points to its cheapest equivalent plan across providers, refreshed by the price-sync job.
- A top-up must always go to the same provider that issued the eSIM.
- A plan that disappears from a provider is hidden automatically, never deleted.

## 6.1 Automatic cheapest-provider routing (critical)

For every product we sell, the system automatically uses the provider with the lowest cost for the same plan.

Products and equivalent plans:
- A "product" is what the customer sees, for example "Turkey · Unlimited · 3GB/day then 1 Mbps · 3 days".
- Each product is linked to every provider plan that matches its spec exactly (section 6): country, plan type, data amount, validity days, daily cap, speed after the cap, top-up support. Only exact matches are compared.
- Matching is done automatically from the normalized spec. Uncertain matches are not linked automatically; they appear in the admin panel for me to approve or reject.

Comparing prices:
- Convert every provider cost to integer IQD with the rules in section 5 (eSIM Access: USD × 1532.65; eSIMfly: its IQD price, or USD × its buy rate if it charges in USD).
- Include any extra provider fees in the cost.
- The cheapest provider wins, and the customer price is calculated from the cheapest cost, so the customer always gets the lower price.
- If two costs are equal or within 1%, prefer the provider with the better health score (success rate, speed, no recent failures), then the admin's preferred provider.
- A provider is skipped if: it is paused by the circuit breaker, its balance is too low, its sales switch is off, or the plan is unavailable.

No delay for the customer (critical):
- The comparison is done in the background, never while the customer waits. No provider API is called when a customer opens a page, starts checkout or pays.
- The price-sync job (default every 5 minutes, adjustable from the admin panel within provider rate limits) fetches both providers' price lists, calculates costIqd, ranks the providers for every product (1st cheapest, 2nd, ...) and saves the ranking and the customer price in PostgreSQL and in `redis-cache`.
- Product pages and checkout read the saved price and ranking from `redis-cache` (fallback PostgreSQL). The quote is locked from that saved data instantly.
- When an event changes availability (provider balance low, circuit breaker opens, sales switch off, plan removed), the ranking for the affected products is recalculated immediately from the saved prices, without waiting for the next sync.

Provider price changes (cheaper or more expensive) — follow the provider at once, profit always kept:
- Goal: when a provider changes a price, our customer price follows within minutes, and the profit rule (section 5) is never broken.
- eSIM Access has no webhook for price changes (its webhooks are only ORDER_STATUS, ESIM_STATUS, DATA_USAGE, VALIDITY_USAGE). So prices are pulled from the API by the price-sync job every 5 minutes. Do the same for eSIMfly unless its official docs offer a price-change webhook or a "changed since" filter; if they do, use it too. Never invent one.
- Every price-sync run reads the current prices from each provider's API and compares them with the last saved cost for every plan. Only changed plans are recalculated, and the cache is updated in the same step, so the new price is live within seconds of being detected.
- Price went down: recalculate the customer price with section 5 and apply it automatically, so the customer gets the lower price.
- Price went up: recalculate and apply automatically, so the profit stays at least `PROFIT_PERCENT`.
- After any change, re-rank the providers for that product (the other provider may now be cheaper) and refresh `redis-cache`.
- Locked quotes are never changed. A customer who already has a quote pays the quoted price.
- Save every change in a `plan_price_history` table: provider, plan, old cost, new cost, currency, old customer price, new customer price, time.
- Safety guard against bad API data:
  - A missing, zero or negative price, or a changed currency, means the plan is treated as unavailable at that provider until the next valid sync. Alert the admin.
  - A change bigger than a threshold (default 30%, editable in the admin panel) is flagged for admin review. If the cost went up, apply the higher price at once (never risk a loss). If the cost went down, keep the old price until the admin approves.
- The admin panel shows a "price changes" list (today, this week) with up/down arrows, and sends a notification for flagged changes.

After payment:
- The worker orders directly from the provider ranked 1st in the locked quote. No separate price check call before ordering (it would slow delivery).
- Price guard inside the order call itself: if the provider's order API lets us send the expected price so the order is rejected when the price changed, always send it. A third-party eSIM Access client shows this option ("price verification, fails if price changed"); confirm the exact field in the official eSIM Access docs before using it, and check eSIMfly's docs for the same. If the order response returns the charged amount, compare it with the expected cost.
- If the order is rejected because the price changed, or the charged amount differs: trigger an immediate price-sync for that provider (do not wait 5 minutes), update the customer prices, then continue with the next step below.
- If that order fails (error, out of stock, low balance, price changed), the worker immediately tries the next provider in the saved ranking with an equivalent plan, as long as profit stays above the minimum. The customer never pays more than the locked quote.
- If no provider can deliver within the profit rule, stop, alert the admin, and follow the refund flow (section 7).
- Top-ups always go to the provider that issued the eSIM, even if another provider is cheaper.

Balances:
- Because orders go to whichever provider is cheaper, both provider balances must stay funded. Alert the admin when a balance drops below a threshold set in the admin panel.

Admin control:
- The admin panel shows for each product: the cost at every provider, the chosen provider, the customer price and the profit.
- The admin can pin a product to one provider (override), or exclude a provider for a product.
- Every routing decision is saved on the order: provider chosen, cost at each provider at that moment, and the reason. This feeds the profit reports.

Tests:
- Pure functions for matching and routing, with tests for: cheaper provider wins, currency conversion (USD at 1532.65 and IQD with no conversion), tie-breaking, unavailable provider skipped, pinned provider respected, different speed-after-cap never matched, fallback to the 2nd provider when the 1st fails, provider price down → customer price down, provider price up → customer price up, change above the threshold flagged, zero or missing price treated as unavailable, locked quote unchanged after a price change, order rejected for price change → immediate re-sync of that provider and fallback.
- An integration test that proves checkout and payment make zero provider API calls.

## 7. Orders, queues and reliability

Order states (a strict state machine; every transition is logged):
`pending_payment -> paid -> queued -> provisioning -> ready`
Failure paths: `-> failed -> refund_pending -> refunded`

Rules:
- Every order has a unique idempotency key. The BullMQ job id equals the order id, so one order can never be processed twice.
- Payment webhooks are verified (signature or server-side confirmation) and de-duplicated. A repeated webhook never creates a second order or a second eSIM.
- Writing the payment and moving the order to `paid` happens in one database transaction.
- The web app never calls an eSIM provider inside a customer request, except for the checkout re-quote. All provisioning happens in the worker.

Queues (separate queues so one problem cannot block another):
- `orders` — provision eSIMs (highest priority)
- `topups` — add data to existing eSIMs
- `emails` — send eSIM details and notifications
- `price-sync` — repeatable job, every 5 minutes (adjustable)
- `provider-webhooks` — process provider status events

Worker rules:
- Concurrency and rate limit are configurable per queue and per provider. Never exceed a provider's documented rate limit.
- Retries: 3 attempts with exponential backoff. Then try the secondary provider with an equivalent plan. Then mark failed, alert the admin, and start the refund flow.
- Failed jobs are kept (never silently dropped) and visible in the admin panel.
- Check provider balance before ordering. Alert the admin (Telegram) when balance is low. When balance is empty, pause the queue instead of failing orders.

## 7.1 Provider rate limiting (critical)

Every call to an eSIM provider goes through one shared rate limiter per provider. No code may call a provider API directly without it.

- One budget per provider, shared by all callers: orders, top-ups, profile queries, usage checks, balance checks and price-sync all use the same limiter, so together they never exceed the provider's limit.
- The limiter is stored in `redis-queue`, so it holds across all worker processes and all servers, not only inside one process.
- Limits are configurable per provider and per endpoint (requests per second and per minute), loaded from config. Start at 50% of the provider's documented limit and raise only after testing.
- If a provider's limit is not documented, stop and ask me. Until then use a safe default of 5 requests per second.
- Handle HTTP 429 (and provider-specific "too many requests" codes): respect the `Retry-After` header if present, otherwise back off exponentially with jitter. A 429 never counts as a failed order attempt.
- Circuit breaker: if a provider keeps failing (timeouts, 5xx, repeated 429), pause calls to it for a short period, alert the admin, and route new orders to the secondary provider with an equivalent plan.
- Every provider call has a timeout (for example 15 seconds). No call may hang forever.
- Reduce calls:
  - Use batch ordering when the provider supports it.
  - Use provider webhooks instead of polling. Poll only as a slow fallback.
  - The catalog comes from `redis-cache`, never from the provider on a customer request.
- Priority when the budget is tight: new orders first, then top-ups, then status queries, then price-sync.
- Log every provider call with endpoint, duration, status and remaining budget, and show provider health in the admin panel.
- Before launch, test with k6: 1000 orders arriving at once must finish without a single 429 error reaching a customer.

## 7.2 Abuse protection: nobody can force us to call providers (critical)

Goal: an attacker or bot sending thousands of requests to our site must never cause extra calls to eSIM providers, never get us blocked by a provider, and never overload our server.

Rule 1 — No public endpoint triggers a provider call:
- A provider order is created only by the worker, only for an order that is `paid`, and only after the payment was verified server-side.
- Fake or unverified payment webhooks are rejected, so they can never start provisioning.
- Prices, plans and the checkout quote come from our database / `redis-cache`, never from the provider on a customer request.
- eSIM status and remaining data are served from our database, updated by provider webhooks and a scheduled job. Each eSIM may be refreshed from the provider at most once per 10 minutes, no matter how many times the page is requested.
- Top-up quotes use cached prices. The provider is called only after the top-up is paid.

Rule 2 — Limit every public endpoint (stored in `redis-queue`, shared by all processes):
- Per IP, per phone number and per user account.
- Strict limits on sensitive endpoints: send OTP, login, checkout, order lookup, coupon check, top-up.
- Example defaults (configurable): OTP 3 per 10 minutes per phone; checkout 5 per minute per IP; order lookup 20 per minute per IP.
- Return HTTP 429 with a clear message. Repeated abuse leads to a temporary block.

Rule 3 — Limit unpaid activity:
- Maximum open unpaid orders per phone/IP (for example 3). Unpaid orders and quotes expire automatically (for example after 30 minutes).
- Unpaid orders never enter any provider queue.

Rule 4 — Cloudflare in front:
- Cloudflare proxy on for all public hostnames.
- Cloudflare rate limiting rules and bot protection on checkout, login/OTP and order lookup.
- Cloudflare Turnstile (bot check) on OTP, checkout and order lookup forms, verified server-side.
- The VPS firewall accepts web traffic only from Cloudflare IP ranges, so nobody can bypass Cloudflare and hit the server directly. SSH only with keys, from allowed IPs.

Rule 5 — Protect the server itself:
- Request body size limits and request timeouts on every route.
- Database connection pool limits.
- Queue backpressure: if the orders queue grows abnormally (for example more than 2000 waiting jobs), alert the admin.

Rule 6 — Last line of defense:
- Even if all the above fails, the shared provider rate limiter in section 7.1 still guarantees we never exceed a provider's limit.

Rule 7 — Detection:
- Alert the admin (Telegram) on spikes: requests per minute, 429 responses, failed payments, new unpaid orders.
- Show blocked IPs and abuse events in the admin panel.

Tests: write tests proving that (a) flooding public endpoints produces zero provider calls, (b) an unverified payment webhook creates no provider order, (c) repeated status page loads refresh from the provider at most once per 10 minutes.

## 8. Security

- Secrets only in environment variables, validated with Zod at startup. Never in client code, never in logs, never committed.
- Provider and payment API calls only from the server or worker.
- Verify every webhook. Reject anything unverified.
- Rate limit public endpoints (checkout, login, order lookup).
- Admin panel: authentication + two-factor authentication + role checks on every admin route.
- Never log full activation codes, QR codes, card data or personal data.
- Protect against CSRF, XSS and injection. Use parameterized queries only (Drizzle).

## 9. Database

- All schema changes through drizzle-kit migrations. Never edit a migration that has already been applied.
- Add indexes for every column used in frequent lookups (order status, user, country, provider plan code, created date).
- Use foreign keys and NOT NULL wherever the data must exist.
- Every table has `created_at` and `updated_at`.

## 10. Performance

Two separate Redis instances (critical):
- BullMQ requires `maxmemory-policy noeviction`, otherwise jobs can disappear. A cache needs the opposite (old keys removed when memory is full). So never share one Redis between queues and cache.
- `redis-queue`: BullMQ queues, provider rate limiter, public endpoint rate limits, OTP attempt counters. `maxmemory-policy noeviction`, AOF persistence on, password protected, not exposed outside the Docker network.
- `redis-cache`: cache only. `maxmemory` limit (for example 1 GB), `maxmemory-policy allkeys-lru`, no persistence needed (it can be rebuilt from PostgreSQL). Password protected, not exposed outside the Docker network.
- Each one has its own env variable (`REDIS_QUEUE_URL`, `REDIS_CACHE_URL`).

What goes in `redis-cache`:
- Catalog: countries, regions, global plans, "from X IQD" prices, Popular list, plan cards per country/type/days.
- Provider rankings and customer prices (section 6.1).
- Banners, FAQ, payment partners, globe country list.
- eSIM usage and status snapshots (from webhooks and the status job), with a short time to live.

What never goes in the cache (always read from PostgreSQL):
- Wallet balance, payments, order status changes, locked quotes and anything that moves money.

Cache rules:
- Pattern: read from cache; if missing, read from PostgreSQL, put it in the cache, and return it.
- Every key has a time to live, and is also updated or deleted at once when the data changes (price-sync, admin edits). Never wait only for the time to expire.
- Stampede protection: when a popular key is missing, only one request rebuilds it; the others wait briefly or get the previous value.
- If `redis-cache` is down, the site keeps working from PostgreSQL (slower, but no errors).
- Keys are named with a version prefix (for example `v1:catalog:country:TR`) so a deploy can change the format safely.

Other speed layers:
- Cloudflare caches static files at the edge: JavaScript, CSS, images, flags, fonts, the globe map data.
- The catalog (countries, plans, prices) is served from `redis-cache`, refreshed by `price-sync`.
- Use static generation / caching for pages that do not change per user.
- Optimize images (Next.js Image). Keep JavaScript sent to phones small.
- Target: the site stays fast with 1000 concurrent buyers (verified with k6 before launch).

## 11. Customer features (MVP)

- Country and plan list (Kurdish/Arabic/English, RTL).
- Device compatibility check before purchase (eSIM support).
- Checkout and payment: wallet, FIB, Super Qi, bank card through Nass Payment (section 11.3).
- "My eSIMs" page: QR code, activation code, remaining data, top-up.
- Installation guide for iPhone and Android (section 11.2).
- Full screen and navigation spec: section 11.1.
- WhatsApp support button.
- Clear plan descriptions, for example: "3GB per day at full speed, then unlimited at 1 Mbps". Never call a capped plan "unlimited" without stating the cap.

## 11.1 Customer screens and navigation (critical)

Design rules:
- Simple and clean. Not crowded. Lots of white space, one main brand color, large tap targets (at least 44 px), full RTL for ckb and ar.
- Balanced and professional across the whole app (critical): speed, smoothness, touch feedback, colors, typography, layout and text must feel like one consistent product. Nothing complicated.
  - Font: Rabar for all three languages (ckb, ar and en), the same font files we use in Welambot. Self-host them (woff2, subset to the characters we need), preload the main weight, use `font-display: swap`. Confirm the font license allows web and app use, and check that Latin letters and numbers look right in English; if a glyph is missing, ask me before adding a fallback font.
  - Typography: a small type scale (about 5 sizes, for example 12, 14, 16, 20, 24 px) and only 2 weights (regular and bold). Same line heights everywhere.
  - Colors: one brand color and neutral grays for the whole app. Status colors (for example green, yellow, red, gray) are used only in three places: the status badge on eSIM cards (My eSIMs), the status of each payment in Payment history, and the green "top-up available" label on limited plan cards. Nowhere else. All colors are design tokens in one theme file; never write a color directly in a component. Text contrast meets WCAG AA.
  - Layout: one spacing scale (multiples of 4 px), one corner radius for cards and one for buttons, the same card style everywhere.
  - Cards: every card in the app (countries, regions, global, package cards, My eSIMs, details sheets, payment history, settings and others) has the same soft, light shadow underneath. One shadow token in the theme file, used by the shared card component; never a different shadow per screen. Keep it subtle and fast on mid-range phones.
  - Components: one shared set (built on shadcn/ui and styled once): button, card, badge, bottom sheet, tabs, input, list row. Every screen reuses them; no one-off styles.
  - Text: short and clear. Use the same word for the same thing everywhere (keep a glossary in the i18n package for ckb, ar and en).
  - Speed targets on a mid-range Android phone over 4G: LCP under 2.5 s, INP under 200 ms, CLS under 0.1. Check them before each release.
- Professional quality like the leading international eSIM stores, but our own original design, text and images. Never copy a competitor's design, text, logos or images.
- Mobile first. The same pages work on desktop.
- Navigation (after login):
  - Mobile: bottom navigation bar with 4 buttons: Home, My eSIMs, Support, Settings.
  - Desktop: the same 4 items in a sidebar instead of the bottom bar.
  - In RTL the order and the sidebar side are mirrored.
- Text direction everywhere follows the selected language: right-to-left for ckb and ar, left-to-right for en. Use logical CSS properties (start/end, not left/right) so every screen mirrors correctly. Mixed text (numbers, codes, Latin names inside Kurdish or Arabic) must display in the correct order.
- Flags: self-hosted SVG flags from an open-source set with a permissive license (for example `flag-icons`, MIT). Do not use emoji flags (they do not show on Windows).
- Speeds are shown exactly as the provider states them, in Mbps or kbps (megabits per second). Never write megabytes per second: 1 Mbps is not 1 MB/s. Kurdish label: "مێگابیت لە چرکەیەکدا".
- Every screen has loading, empty and error states, and works on slow mobile internet.

Motion and touch feedback (critical, the app must feel smooth and responsive):
- Every button and card reacts immediately when pressed (within 100 ms): a soft press effect (slight shrink, about 0.97, and a color change), then it returns smoothly. Remove the browser's default grey tap highlight and use our own pressed state.
- Buttons that start an action show a small spinner inside the button and cannot be pressed twice.
- Short vibration on important actions (Buy, payment success, copy) where the browser supports it (most Android browsers; iPhone Safari does not). The future Flutter app uses native haptics.
- One motion style for the whole app, so opening, going back and switching feel the same everywhere:
  - Opening a page: slides in from the side, 200 to 250 ms, ease-out. Going back: the same movement in reverse. Mirrored in RTL.
  - Switching bottom-nav tabs and category tabs: a quick fade, about 150 ms.
  - Bottom sheets (plan details, filters): slide up with a soft spring, close by swiping down or tapping outside.
  - Use one library for all of this (for example `motion`, formerly Framer Motion) with shared settings in one file; do not mix animation styles.
- Fast: animate only transform and opacity, keep 60 fps on mid-range Android phones, and never block taps while an animation runs.
- Pages open instantly: prefetch the likely next pages, show skeleton placeholders instead of empty screens, and keep the previous data visible while new data loads.
- Respect the user's "reduce motion" setting: use simple fades instead of slides.

### A. Landing page (before login)
- Header: logo, language switch (ckb, ar, en), "Log in / Sign up" button.
- Sidebar with the main links (Home, Destinations, How it works, Installation guide, Help, Log in), on both mobile and desktop. On mobile it opens as a drawer from the menu button.
- Hero: short headline, search box, and an interactive 3D globe that shows the countries we sell (see "Interactive globe" below).
- Available destinations with flag, name and "from X IQD" (lowest customer price in that country).
- Search (by country name in ckb, ar and en, including common spellings, for example Turkey / Türkiye / تورکیا / تركيا) and filters: Limited or Unlimited, number of days, data amount, price range, sort by price or popularity.
- "How it works" in 3 steps: choose a plan, pay, install.
- Device compatibility checker, short FAQ, WhatsApp support, and footer with legal pages and social links.
- Payment partners strip with the logos of our payment methods and partner banks (section 11.3).
- Visitors can browse all countries, plans and prices without logging in. When they press Buy, they go to the login / sign-up page, and after login they return to the same plan at checkout.

### A.1 Interactive globe
- Library: `react-globe.gl` (React bindings for `globe.gl`, MIT license, built on three.js / WebGL). Use the official docs and examples only.
- It looks like a world map wrapped on a rotating globe: blue oceans, every country drawn with clear borders.
- Country shapes: Natural Earth countries GeoJSON (public domain), simplified (110m), self-hosted. Use the polygons layer.
- Countries we sell are colored in the brand color; other countries are light grey. The list comes from the same cached catalog data as the rest of the site, so it updates automatically when a country is added or removed.
- On every country we sell, show its flag and name directly on the map, placed at the center of that country (use the HTML elements or labels layer).
  - Labels only show on the side of the globe that faces the user.
  - Where countries are small and close together (for example in Europe), avoid overlapping: show only the flag, and show the name on hover, tap or zoom. On small mobile screens show flags only and the name on tap.
  - Admin can mark popular countries whose labels always show first.
- Hover (desktop) or tap (mobile): small card with flag, name and "from X IQD".
- Click on a country or its label: open that country's page (section C) with Limited / Unlimited, days, plan cards, prices and the Buy button. Buy goes to login / sign-up if the visitor is not logged in, then back to the same plan at checkout.
- Slow auto-rotation, which stops while the user drags; zoom limited.
- Performance (critical, the globe must not slow the page):
  - Load it with a dynamic import, client side only, after the main content, and only when it scrolls into view.
  - Reserve its space so the page does not jump while it loads. The rest of the page works before the globe appears.
  - Limit the pixel ratio, and stop rendering when the globe is off screen or the tab is hidden.
  - Show a still image of the globe instead when WebGL is not available, on low-end devices, or when the user prefers reduced motion.
- The same countries are always listed below the globe as normal links, for search engines and accessibility.

### B. Home (after login)
From top to bottom:
1. Search box.
2. Banner set from the admin panel (section 12.17). Several banners slide automatically.
3. Category tabs, in this order: Popular, Regions, Global, Countries. Popular is selected by default.
4. When a category is chosen, its list is shown:
   - Popular: the countries the admin marks as popular, in the admin's order. If none are marked, the best-selling countries of the last 30 days.
   - Regions (for example Europe, Middle East, Asia): name, number of countries covered, "from X IQD".
   - Global: the global plans.
   - Countries: all countries, flag, country name, "from X IQD", alphabetical in the current language.
- The landing page uses the same 4 category tabs.
- The landing page and Home use the same catalog components and the same cached data (section 10).

### C. Country (or region) page
1. Header: flag, country name, back button.
2. Two buttons: Limited and Unlimited (translated in each language). If a type has no plans, hide its button and open the other one.
3. After choosing a type: all package cards of that country and type, in one column, sorted by number of days (shortest first), then by data amount. No separate row of day buttons.
   - The number of days is written outside the card, as a small heading above it, for example "3 days" ("3 ڕۆژ"). Packages with the same number of days are grouped under one heading.
4. Plan card:
   - First row: the package name on one side and the price on the other side of the same row, for example "7,250 د.ع". Direction follows the language.
     - Limited plans: the name is the data amount, for example "10 GB".
     - Unlimited plans: the name is "Unlimited" (translated). There is always only one unlimited card per number of days in a country or region.
   - Limited plans only: under the "X GB" name, a small green label with an icon (for example a refresh icon) that says the plan can be topped up: ckb "پڕدەکرێتەوە", ar "قابل للتعبئة", en "Top-up available". Show it only when the provider says top-up is supported for that plan; otherwise show nothing.
   - No other text on the card. The daily amount and the speed after it ("3 GB per day at full speed, then 1 Mbps") are shown in the Package details sheet, not on the card.
   - Under the price: "Package details" as an underlined text link (not a filled button). The "Package details" action on the eSIM cards in My eSIMs uses the same component and label. It opens the plan details bottom sheet (before purchase):
     - Same layout as the package details sheet in My eSIMs: all details in one card, as rows in one column (see the layout rule there).
     - For unlimited plans this sheet (before purchase only) must always show the daily full-speed amount and the speed after it, exactly as the provider states them, for example "3 GB per day at full speed, then 1 Mbps". This line is not shown after purchase.
     - Which sections and fields it contains: do not decide this yourself. Research the plan details shown before purchase by the leading international eSIM stores (section 13), propose the list to me, and build it only after I approve. Show only data our providers supply; never invent.
     - At the bottom of the sheet, fixed while the sheet scrolls: flag and country, number of days, plan type (Limited or Unlimited), data, price in IQD, and the Buy button.
   - The Buy button exists only inside this sheet. There is no Buy button or buy bar outside it, on the plan card or on the page. Tapping the plan card itself does nothing; the customer opens "Package details" to buy.
5. Buy opens checkout: summary, an "Add promo code" button, payment from wallet or payment gateway, with the locked quote (section 5).

### D. My eSIMs (second button)

Rule: every value comes from the provider's data or our order record; never invent a value. If the provider does not supply a field, hide it. The content follows the leading international eSIM stores (see "Research like the international sites" in section 13); the visual design is our own.

Filter buttons at the top (4, by order state):
- All.
- Completed: the eSIM was delivered to the customer.
- Processing: paid, the eSIM is being prepared (order states paid, queued, provisioning).
- Refunded: refunded orders, and orders with a refund in progress (labelled "Refund in progress").

eSIM card (one per purchased eSIM). Tapping the card itself does nothing; all actions are buttons:
- Flag, country or region name, plan name, and a short usage summary.
- Status badge, with its own color: Inactive, Active, Finished (all data used), Expired.
  - Map these from the provider's official statuses. For eSIM Access the documented statuses are Provisioning, New, Onboard, In Use, Canceled, Expired, Suspended, Archived: New and Onboard → Inactive; In Use → Active; Expired → Expired; Finished when the provider reports the data as used up; Provisioning → shown only under Processing; Canceled → Refunded; Suspended → show Inactive and alert the admin. Confirm the full list and the "used up" value in the official docs, and do the same mapping for eSIMfly.
- Buttons:
  - "Install" (shown until the eSIM is installed) → installation screen (section 11.2).
  - "Package details" → the package details sheet below. Shown as the same underlined text link as on the plan cards (section C), not a filled button.
- "Add data" and "Extend plan": build them only if the provider's official API supports top-up or renewal for that eSIM. If it does not, do not build them and do not show them.
- Top-up process after purchase (the button name, where it appears, the screens and steps, what the customer sees before and after paying, and the messages): do not decide this yourself. Research how the leading international eSIM stores handle top-up of an eSIM that is already bought (section 13), propose the full flow to me, and build it only after I approve. The fixed rules in section 12.12 (same provider, pricing rules, payment methods, queue) always apply.

Package details (bottom sheet):
- Opens from the bottom with the app's smooth motion (section 11.1), has a drag handle, closes by swiping down or tapping outside, and can be pulled up to full height.
- Layout: one single column. Below the top card, all details are inside one card, as rows one under the other, with a thin line between rows. Each row: an icon and the label on one side, and the value on the other side of the same line. The direction follows the language: in ckb and ar (right-to-left) the label is on the right and the value on the left; in en (left-to-right) the label is on the left and the value on the right. Numbers, codes and Latin names inside a right-to-left row keep their own left-to-right order (for example "5 GB", ICCID, "Turk Telecom"). No side-by-side grid of cards. Long values (for example a list of countries) open in the same row when tapped.
- Top card (always first): flag, country or region name, plan name, and a usage bar with text in the form "5 GB of 10 GB". Unlimited plans also show GB in the same form (for example "1.2 GB of 3 GB" for the daily full-speed amount). Use exactly what the provider reports (daily usage if the provider gives it, otherwise total usage); never calculate or guess usage. No status badge here (status color appears only on the eSIM card).
- Which other sections and fields it contains below the top card: do not decide this yourself and do not guess. Research the package / eSIM details screens of the leading international eSIM stores first (section 13), propose the list to me, and build it only after I approve. Show only the fields our providers actually supply.
- Payment and order information (order number, payment method, receipt) is not shown here; it is in Settings → Payment history.
- At the bottom of the sheet: the "Buy again" button (same country, type, data and days at today's price; if no longer sold, show the closest alternatives), the "Add data" / "Extend plan" buttons if available, and a small "Get help on WhatsApp" link with the order number already written in the message.

Data and speed:
- Usage and status come from our database and cache, filled by provider webhooks and the scheduled status job. Opening this section never calls a provider directly (section 7.2). A manual refresh puts a job in the queue and is limited to once every few minutes per eSIM.

### E. Settings (fourth button)
- Profile: photo, name, phone number, email.
- Change name.
- Profile photo: upload, change or remove. JPEG, PNG or WebP only, maximum 5 MB, file type checked from the content (not the file name), resized to 512 px, location and other metadata removed, stored with backups.
- Add or change phone number or email, each verified with an OTP sent to the new number or email.
- Password: set a password (first time), change it, or remove it, following the rules in section 12.1.
- Wallet: balance and history, add money (section 12.12).
- Payment history: every payment the customer made (eSIM purchases, top-ups, wallet top-ups), each with its details and receipt. Payment details use the same layout as the package details sheet (one card, label and value on the same row). Which fields and sections it shows: research the purchase / payment history screens of the leading international eSIM stores first (section 13), propose the list to me, and build it only after I approve.
- Language (ckb, ar, en) and notification choices (low data, expiry, offers; offers only if the customer opts in).
- Active sessions with "log out on other devices".
- Help: opens the Support section (section G).
- Privacy policy, terms of service, refund policy (section 12.8).
- Log out.
- Delete account:
  - Confirmed with an OTP, with a clear warning first.
  - If the wallet has a balance, show it and tell the customer to contact support for a refund before deleting.
  - Personal data is deleted. Orders, payments and wallet records are kept without personal details, as needed for accounting.
  - Installed eSIMs keep working on the phone until they expire, but can no longer be managed in the account.

### F. Notifications
- A bell icon in the header (mobile and desktop) with the number of unread notifications. It opens the notifications page.
- List, newest first, unread ones highlighted, "mark all as read". Tapping a notification opens the related screen (the eSIM card, the order, the wallet, or the offer).
- Notification types:
  - Payment received and order confirmed.
  - eSIM ready, with the "How to install" button.
  - eSIM installed / activated.
  - Low data (for example 20% left, or when the provider's low-data webhook arrives).
  - Plan ends soon (1 day before) and plan expired, with "Add data" or "Buy again".
  - Top-up done, refund or wallet credit.
  - Security: new login, password changed, phone or email changed.
  - Offers and announcements sent by the admin (only to customers who agreed to receive offers).
- Every notification is saved in a `notifications` table (customer, type, title, text, link, read time, created time), in the customer's language.
- Notifications are created from events through the outbox and queues (section 12.16). One event creates one notification only, never duplicates.
- The same notification is also sent by WhatsApp (Wevlix) and/or email (Resend) according to the customer's choices in Settings. Security notices are always sent.
- The API is ready for push notifications in the future mobile app.

### G. Support (third button)
- Search box for questions.
- Frequently asked questions, grouped: before buying, installation, using the eSIM, payment, refunds. Each question opens and closes smoothly (accordion).
- Links to the installation guide (section 11.2) and the device compatibility checker.
- A large WhatsApp button "Ask us on WhatsApp" that opens a chat with our support number. The message is pre-filled with the customer's account number (and the order number if opened from an eSIM). Never put passwords, codes or card details in the message.
- Support working hours, shown in the customer's language.
- The questions, answers, WhatsApp number and working hours are managed from the admin panel (section 12.19), in ckb, ar and en.

## 11.2 Installation guide and customer guidance

- After payment, and on every "How to install" button, show the right method for the customer's device first:
  - iPhone (iOS 17.4 or newer): a one-tap install button using Apple's official eSIM setup link. Confirm the exact link format from Apple's documentation before building it.
  - Android: buttons to copy the SM-DP+ address and the activation code, with step-by-step instructions.
  - Desktop or another phone: the QR code to scan.
  - Always show all methods below the recommended one (QR code, manual codes with copy buttons).
- Step-by-step guides with pictures for iPhone and Android (Samsung, Google Pixel, Xiaomi, and a general Android path), in ckb, ar and en.
- Short tips shown clearly:
  - Install before travelling, while connected to Wi-Fi.
  - On arrival, turn on the eSIM line and data roaming for it, and choose it for mobile data.
  - Do not delete the eSIM from the phone; it usually cannot be installed again.
- Admin can add a short video link per device type.
- A help page with the same guides and an FAQ, linked from the landing page, Settings and every eSIM card.
- Track in analytics (section 12.11) when a customer opens the guide and when the eSIM becomes installed, to find where customers get stuck.

## 11.3 Payments and payment partners

Payment methods at checkout (and for adding money to the wallet):
- Wallet balance (when it is enough for the order).
- FIB.
- Super Qi (through the QiCard Payment Gateway, "Pay with Super Qi"): on mobile a button opens the Super Qi app directly; on desktop a QR code to scan with the Super Qi app.
- Bank card (credit or debit) through Nass Payment.

Rules (critical):
- Each gateway is an adapter behind one shared `PaymentProvider` interface: create payment, verify webhook/callback signature, get payment status, refund (if supported). Build each adapter only from its official documentation.
- An order is marked paid only after our server confirms the payment with the gateway (verified webhook or a status query to the gateway's API). Never trust the customer's return/redirect URL alone.
- Card details never touch our servers. Use Nass Payment's hosted payment page (redirect). Do not use any direct card API.
- Every payment is idempotent: one payment can mark one order paid (or credit the wallet) only once.
- Amounts are integer IQD.
- A payment that is pending when the quote expires (section 5) is still checked. If it is confirmed later, the order is processed at the paid price when the profit rule allows it; otherwise the amount goes to the customer's wallet and the admin is alerted.
- The admin panel can turn each payment method on or off and set its display order. Every change goes to the audit log.

Checkout screen:
- Order summary (flag, country, days, plan type, data, price), then the payment methods as large buttons with their logos.
- An "Add promo code" button opens a field. The code is checked on the server (section 12.2). If valid, show the discount as its own line and the new total; if not, show a clear short reason (expired, used up, minimum amount not reached). The customer can remove the code. The discount is part of the locked quote.

Payment partners:
- The landing page, the checkout page and the footer show a "Payment partners" strip with the logos of our payment methods and partner banks.
- Managed from the admin panel: logo, name, optional link, display order, on/off.
- Use only official logo files received from each partner, and only after the partnership is agreed.

## 12. Admin features (MVP)

- Orders list with status, cost, sell price and profit.
- Daily and monthly profit.
- Provider balances and low-balance alerts.
- Pricing settings (PROFIT_PERCENT, BUY_RATE, minimum profit, rounding).
- Enable/disable countries and plans.
- Unlimited plans: only one active unlimited product per country (or region) per number of days. The admin chooses which one (for example 3 GB per day, then 1 Mbps). The admin panel blocks enabling a second one for the same country and number of days, and shows a clear message.
- Refund unused eSIMs.
- Failed jobs view with retry.

## 12.1 Customer accounts, sign-up and login

- Sign-up and login use the same flow: the customer enters a phone number or email, receives a code, and enters it. If no account exists yet, it is created automatically after the code is verified.
- Customers can also log in with phone number or email + password, once they have set a password (see Passwords below). The one-time code login always stays available.
- Two methods, both already available to us:
  - Phone number + one-time code (OTP) sent by WhatsApp through Wevlix. This is the main method.
  - Email + one-time code sent through Resend. This is the second method, and the fallback if WhatsApp delivery fails.
- Each sender (Wevlix, Resend) is an adapter behind one shared `OtpSender` interface, so a channel can be swapped or added (for example SMS later) without touching login logic.
- Build the Wevlix adapter only from its official API documentation. If anything is unclear, stop and ask me.
- OTP codes: 6 digits, expire after 5 minutes, single use, stored hashed, maximum 5 wrong attempts then the code is invalidated, rate limited (section 7.2).
- OTP sending is done through the `emails`/notifications queue with its own rate limit, so a flood of login requests cannot overload Wevlix or Resend.
- A phone number and an email can be linked to the same customer account.
- No guest checkout. A customer must log in or sign up before paying. Sign-up is a single one-time code, so it takes seconds, and every eSIM is always linked to an account.
- Sessions: secure, httpOnly cookies on the web. Token-based auth for the future mobile app.

Passwords (optional for the customer):
- A customer sets a password in Settings after logging in with a one-time code. Accounts without a password log in with codes only.
- Hash with Argon2id on the server. Never store, log, email or send a password in plain text.
- Length 8 to 128 characters. Reject the most common passwords using a local list (never send the password to any outside service).
- Wrong password: rate limited per account and per IP (section 7.2). After 5 wrong attempts the password login is locked for 15 minutes; the customer can still log in with a one-time code.
- Login error messages never reveal whether an account exists.
- Forgot password: reset with a one-time code sent to the customer's phone (WhatsApp) or email.
- Change password: requires the current password or a fresh one-time code. After a change, log out all other sessions and send the customer a WhatsApp/email notice.

## 12.2 Promo codes

Customers enter a promo code at checkout. Admins create, publish and manage codes from the admin panel.

Admin can set for each code:
- Code text, internal name and description.
- Type: percentage or fixed IQD amount.
- Start and end date/time.
- Total usage limit and per-customer limit.
- Minimum order amount.
- Allowed countries, plans and providers (or all).
- First order only (yes/no).
- Applies to: new eSIM purchases, top-ups, wallet top-ups, or a combination.
- Optional owner (for example a TikTok influencer) for tracking.
- Status: draft, active (published), paused, expired. Only active codes work.
- Optional public banner on the site to announce the code (ckb, ar, en text).

Rules:
- Validation happens server-side at checkout and again when the order is paid.
- A code can never make the final price lower than cost + MIN_PROFIT_SMALL. The pricing package enforces this, with tests.
- Usage is recorded per order. Rate limit code checks (section 7.2) so codes cannot be guessed by brute force.
- Admin panel shows per code: uses, revenue, discount given, profit, and customers who used it.

## 12.3 Customer notifications

- Send eSIM details after purchase (email and/or WhatsApp).
- Notify when remaining data is low (for example 20%) and before the plan expires, with a top-up link.
- All messages in the customer's language (ckb, ar, en).
- Admin can resend eSIM details to a customer from the admin panel.

## 12.4 Daily reconciliation

- Every night a job compares three sources: verified payments, orders in our database, and eSIMs reported by each provider.
- Any mismatch (paid but no eSIM, eSIM without payment, amount differences) creates an alert and appears in the admin panel.
- Also compare our recorded provider spending with the provider balance change.

## 12.5 Admin audit log

- Every admin action is logged: who, when, what changed, old value, new value.
- Especially: price settings, plan enable/disable, refunds, coupon changes, manual order actions.
- The audit log cannot be edited or deleted from the admin panel.

## 12.6 API for the future mobile app

- Build the backend as a versioned JSON API (`/api/v1/...`) that the web app and the future Flutter app both use.
- Request and response shapes are defined with Zod and documented (OpenAPI).
- Never break `v1`. Breaking changes go to `v2`.

## 12.7 Environments and operations

- Two environments on Coolify: `staging` and `production`, with separate databases, Redis instances and secrets. Changes go to staging first.
- Health check endpoint for web and worker (database, both Redis instances and queue status) used by Coolify and the uptime monitor.
- Graceful shutdown: on deploy or restart, the worker finishes or safely returns its current jobs to the queue. No job is lost during a deploy.
- Uptime monitoring with alerts to Telegram.
- Backups: daily database backup copied off the VPS. Test a full restore at least once a month and document the steps.
- Times are stored in UTC and shown to customers and admins in Asia/Baghdad time.

## 12.8 Legal pages and trust

- Terms of service, refund policy (no refund after installation; refund allowed for unused, uninstalled eSIMs), and privacy policy, in ckb, ar and en.
- Every order has a receipt (order number, plan, price, date) visible to the customer.
- Collect only the personal data we need. Define how long data is kept.

## 12.9 Code quality and maintenance

- Pin dependency versions. Update them regularly and review security advisories.
- A README for setup and a RUNBOOK for operations: deploy, rollback, restore backup, rotate secrets, handle a provider outage.
- Clear commit messages. Never commit secrets or `.env` files.

## 12.10 Sales switch (maintenance mode)

- A global switch in the admin panel to stop all new sales instantly, for example during a provider outage.
- Separate switches to stop sales per country, per plan and per provider, and a separate switch for top-ups.
- Optional schedule (start and end time) for planned maintenance.
- When sales are stopped: the site still works, plans stay visible, checkout is blocked server-side (not only hidden in the UI), and a clear message is shown in ckb, ar and en.
- Orders already paid continue to be processed normally.
- Every switch change is written to the audit log.

## 12.11 Analytics and customer source

- Self-hosted, privacy-friendly website analytics on our own VPS, deployed with Coolify (Umami, using its own PostgreSQL database). No third-party tracking scripts that sell data.
- Track where each customer came from (TikTok, Instagram, Facebook, direct) using UTM links and the referrer. Store the source on the customer and on each order.
- Track the funnel: visit -> plan viewed -> checkout started -> paid -> eSIM installed.
- The admin panel shows: visitors, conversion rate, sales by source, top countries and top plans.

## 12.12 Customer wallet and top-ups

The customer has a wallet balance in IQD in their account.

- The customer can add money to the wallet with FIB, Super Qi or a bank card (section 11.3).
- The customer can pay from the wallet to: buy a new eSIM plan, add data to an existing eSIM (top-up), or renew a plan.
- Refunds for unused eSIMs can go to the wallet (default) or back to the original payment method (admin decides).
- Admins can add or remove balance manually, with a required reason, written to the audit log.

Wallet rules (critical):
- The wallet is an append-only ledger: every change is a ledger entry (credit or debit, amount, reason, related order/payment, admin if manual). The balance is the sum of entries. Entries are never edited or deleted; mistakes are fixed with a new correcting entry.
- The balance can never go below zero. Debits use a database transaction with row locking so two purchases at the same time cannot spend the same money twice.
- Every wallet credit from a payment is idempotent: one payment can never be credited twice.
- Integer IQD only.
- Note: holding customer money may have legal or payment-provider requirements in Iraq. Ask me before launch; I will confirm with the payment provider.

Top-up and renewal flow:
- Top-up plans come only from the provider that issued the eSIM, with the same pricing rules (section 5).
- The customer pays from the wallet or with any payment method (section 11.3), and the worker applies the top-up through the `topups` queue.
- The screens and steps the customer sees follow the research rule in section 11.1 D (top-up process).

## 12.13 Reports: sales and profit

- Admin dashboard: revenue, cost, profit and number of orders, by day, week and month.
- Filters: country, plan, provider, promo code, customer source, staff member.
- Wallet report: total customer balances, money added, money spent, refunds.
- Export any report to Excel (.xlsx) and CSV for accounting.
- All amounts come from recorded order data (cost and price saved at the time of sale), never recalculated from current prices.

## 12.14 Staff accounts and permissions

- The owner can create staff accounts and give each one permissions per section.
- Permissions are granular, for example: view orders, manage orders, refunds, view customers, manage wallet, view prices and profit, change pricing settings, manage promo codes, sales switch, view reports, export reports, manage plans, manage staff.
- Ready-made roles (Owner, Admin, Support, Finance, Marketing) that the owner can adjust, plus custom roles.
- Example: Support can see orders and resend eSIM details but cannot see cost, profit or change prices.
- Every permission is checked on the server for every request, not only hidden in the UI.
- Staff login requires two-factor authentication. Owner can disable a staff account instantly.
- All staff actions go to the audit log.

## 12.15 eSIM and device details in the admin panel

For every eSIM, the admin panel shows on one page:
- Buyer: name, phone, email, account, order history.
- Plan: country, data, validity, daily cap, speed after cap, provider, cost, price, promo code used.
- eSIM: ICCID, status (not installed, installed, active, expired), install date, activation date, remaining data, top-ups.
- Device: the provider sends the device and installation details through its API (profile query and/or webhooks).
  - Save these details in our database in an `esim_devices` table linked to the eSIM: every field the provider returns (for example device model, EID, IMEI if provided, install time, activation time, status), plus `source = provider`, the provider name and `received_at`.
  - Keep history: when the provider reports a change (for example the eSIM is installed on a different device), add a new row; never overwrite the old one.
  - Update the data when the provider's install/activation webhook arrives, and refresh it with the scheduled status job (respecting the rate limits in section 7.1).
  - Map fields strictly from the provider's official API documentation. Store the raw provider payload too (JSON column) so no detail is lost. Never invent fields the provider does not send.
  - We may also save what the customer's own browser or app reports at purchase (device type, operating system) with `source = customer_device`, shown separately.
- The admin panel shows the device details next to the plan and the buyer, with a clear label of where each detail came from.
- Device data is personal data: only staff with the "view customers" permission can see it, and it is never written to logs.

## 12.16 Reliable events (transactional outbox)

- Important events (payment verified, order paid, wallet credited, refund approved) are written to an `outbox` table in the same database transaction as the change itself.
- A small dispatcher job reads the outbox and puts the events into the BullMQ queues, marking each one as sent.
- If the server stops at any moment, no event is lost: unsent events are picked up again after restart.
- Every consumer is idempotent, so an event delivered twice has no double effect.

## 12.17 Home banners

- The admin panel manages the banners on the Home page and the landing page.
- Each banner has: image for mobile and image for desktop, title and text in ckb, ar and en, link (a country, a plan, a promo code, or an external page), start and end date, display order, and an on/off switch.
- Images are optimized (WebP, correct sizes) and have alt text.
- Banner changes are written to the audit log.

## 12.18 Announcements

- The admin can send an announcement as an in-app notification, and optionally by WhatsApp and email.
- Target: all customers, or a group (by language, by country they bought, by customer source).
- Marketing messages go only to customers who agreed to receive offers. Messages are sent through the queue with rate limits.
- Can be scheduled for a date and time. Every announcement is written to the audit log.

## 12.19 Support settings and FAQ

- Admin adds, edits, orders and hides questions and answers, in ckb, ar and en, grouped by category.
- Admin sets the WhatsApp support number and the working hours.
- Admin marks popular countries and their order for the Popular tab.
- Changes go to the audit log.

## 13. How you (Claude) must work

1. Plan first. Before writing code for a phase, write a short plan (files, schema, risks) and wait for my approval.
2. Work in small steps. One feature at a time, small focused commits.
3. Before saying a step is done, run: type check, lint, and tests. All must pass. Show me the results.
4. Write tests for pricing, the order state machine, idempotency, webhook handling and provider adapters.
5. Never touch files unrelated to the current task.
6. No fake data, mocks or placeholders in production code paths. Mocks only inside tests.
7. If something is unknown (API details, rate limits, payment flow), stop and ask. Do not guess.
8. At the end of each step, list clearly: what was done, what was tested, and what is still unverified.
9. Research like the international sites: when this file says a screen's content should follow the international eSIM stores, do not decide the content yourself. First search the web and look at how the leading stores do it (for example Airalo, Holafly, Saily, Nomad, Ubigi): which sections and fields they show, in what order, and what they call them. Write me a short summary with links to your sources, propose the list for GeshtSim, and wait for my approval before building. Copy only the structure and type of information, never their design, text, logos or images.

## 14. Phases

1. Monorepo setup, env schema, Docker files for Coolify, CI (type check, lint, tests).
2. Database schema and migrations.
3. Pricing package with full tests.
4. Provider adapters: eSIM Access first, then eSIMfly (from official docs only).
5. Queues and worker: orders, emails, price-sync, provider-webhooks.
6. Payment adapters (FIB, Super Qi, Nass Payment), checkout with quote locking, outbox, wallet ledger, promo codes, notifications.
7. Customer site (RTL, i18n, mobile-first, sections 11.1 to 11.3): landing page, login/sign-up, Home, country pages, checkout, My eSIMs, Support, Settings, notifications, wallet, top-ups, installation guide, motion and touch feedback.
8. Admin panel: orders, eSIM and device details, staff and permissions, sales switch, promo codes, banners, payment methods and partners, announcements, reports and exports, audit log.
8.5. Self-hosted analytics (Umami on Coolify) and customer source tracking.
9. Tests end-to-end, load test with 1000 concurrent users, security review.
10. Production deploy on Coolify, backups, monitoring, alerts.

## 15. Open questions (ask me before building these parts)

- Official API docs and merchant accounts for FIB, Super Qi (QiCard Payment Gateway) and Nass Payment: sandbox and production URLs, authentication, webhook/callback signature, refunds.
- Payment partner logos: official logo files and written permission from each partner.
- eSIM Access and eSIMfly official API docs, rate limits, and webhook signature method.
- The currency eSIMfly actually charges in.
- Exact device compatibility list source.
- Wevlix official API documentation: how to send a WhatsApp OTP, message templates, rate limits, delivery status.
- The exact device and installation fields each eSIM provider returns (from their API docs).
- Legal and payment-provider requirements for holding customer wallet balances in Iraq.
- Apple's official one-tap eSIM install link format, and whether each provider's activation data works with it.
