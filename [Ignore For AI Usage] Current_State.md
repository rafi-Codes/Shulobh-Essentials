# Phase 1 — Current State Report

- **Framework:** Next.js 16 App Router, React 19, TypeScript 5.7, Tailwind 3.4, npm.
- **Scripts:** `dev`, `build`, `lint`, `test`, `test:e2e`, `icons`; no separate `typecheck` script.
- **Testing:** Vitest, Testing Library, Playwright, ESLint.
- **Routing:** Single catch-all route at `frontend/src/app/[[...slug]]/page.tsx`. It has no `(public)`, `(household)`, `(delivery)`, `(wholesaler)`, `(admin)`, or `(buyer)` route groups.
- **Components:** Role folders under `frontend/src/components`: household, delivery, wholesaler, admin, auth, landing, shared. No `components/ui` or `features/*`.
- **i18n:** NextIntl provider and `bn`/`en` JSON files exist, and Bangla is the default. Most visible screens remain hard-coded in English.
- **Theming:** Both themes exist with CSS variables in `frontend/src/app/globals.css`, but raw hex values and hard-coded visual values remain.
- **Fonts:** Kalpurush is bundled in `frontend/public/fonts/Kalpurush.ttf` and preloaded. Noto Sans Bengali is not bundled.
- **Mock data:** Typed modules under `frontend/src/mock`. Data is limited to 3 products and 4 campaigns; it does not yet include 40 households, 4 complete products, B2B cartons, or 3 wholesalers.
- **Existing screens:** Landing, OTP login, signup, home, campaign detail/join, pledges, orders, savings, profile, delivery app, wholesaler portal, admin, impact/AI mocks, and public information screens all exist.
- **PWA:** Manifest exists; no service worker or Workbox setup was found.
- **Maps/charts:** Leaflet is absent. Recharts is installed, though much of the existing UI uses static SVG/CSS charts.
- **Constraint 1:** No backend, database, real fetch, ML, payment, or SMS implementation was found.
- **Branch:** Created `feat/spec-v2-frontend`. `main` is unchanged.

# Phase 1 — Decisions Made

- Follow v2.0 over the README.
- Treat sealed bidding, award, payment, AI forecasts, clustering, and payment screens as mock-only until Dec 11 noon.
- Use mock ceilings, winning bids, and seeded sources/dates until real data is supplied.
- `Shulobh Essentials/Shulobh Mock Ups/` was not opened or modified.

# Phase 1 — `ASSUMPTION`s Requiring Confirmation

- Platform fee and perishable re-delivery fee amounts.
- Pre-paid perishable cancellation/refund penalty amount.
- Exact household and B2B deadlines within the stated ranges.
- Business and residential B2B weight-tier charges.
- Penalty and staff compensation figures for failed attempts.

# Phase 2 — Gap Analysis

| # | Topic | Gap assessment | Evidence |
|---|---|---|---|
| 1 | Ceiling/winning price | **Confirmed gap** | Campaign cards use a fixed unit price, not ceiling/winning-price states |
| 2 | Payment type | **Confirmed gap** | No COD vs pre-pay delivery badge or perishable payment flow |
| 3 | 110% waitlist | **Confirmed gap** | Progress is target-only; queue rank and waitlist promotion are absent |
| 4 | Lock-In Cutoff | **Confirmed gap** | Cancellation text refers only to the deadline |
| 5 | Pledge windows | **Confirmed gap** | No household 24–36 h / B2B 48 h timing data |
| 6 | Household/B2B pools | **Confirmed gap** | Role and pool switcher are missing |
| 7 | Micro-entrepreneur role | **Confirmed gap** | Household-only account types and 20% start-campaign flow are missing |
| 8 | Sealed bidding | **Confirmed gap** | Broad comparison UI instead of rank-only, expiry, and pickup-window fields |
| 9 | Auto-award | **Confirmed gap** | UI says human approves; 70/20/10 is not consistently implemented |
| 10 | Merge/extend/cancel rules | **Confirmed gap** | Admin contains outdated 5 km and 5% reconfirmation text |
| 11 | Delivery split | **Confirmed gap** | Unit-based household calculation exists; B2B weight tiers and exact sum-prorating are missing |
| 12 | Kalpurush font | **Already compliant** | Bundled and preloaded in `frontend/src/app/layout.tsx` |
| 13 | Five impact metrics | **Confirmed gap** | Landing currently shows four broad counters |
| 14 | DAM/TCB reference | **Confirmed gap** | Retail prices exist but no source or timestamp |
| 15 | Vulnerability survey | **Not applicable in onboarding / confirmed gap elsewhere** | No post-first-delivery survey exists |
| 16 | 4-digit delivery code | **Already compliant, UI can be improved** | The delivery app accepts and displays four digits |
| 17 | Factory-sealed branded units | **Confirmed gap** | Products exist, but exact brand/sealed guarantee is incomplete |
| 18 | Failed deliveries | **Confirmed gap** | Attempt UI exists, but second-attempt dry-goods fee and capped perishable penalty are missing |
| 19 | Delivery pickup/route/COD | **Partially compliant** | Pickup, route, 4-digit code, shortage, and earnings exist; per-SKU seal/expiry checklist and COD-at-stop need completion |
| 20 | Wholesaler portal | **Partially compliant** | Open demand, bids, awards, verification, and statements exist; rank-only feedback, deposits, expiry/pickup fields, and binding rules are incomplete |
| 21 | Buyer extras | **Partially compliant** | Suggestions, notifications, profile deletion, and savings exist partially; waitlist promotion, survey, download, and pending actions need completion |
| 22 | Route groups/README | **Confirmed gap** | README uses `(household)` while v2.0 uses `(buyer)`; logo README path differs from frontend assets |

# Phase 2 — Cross-Cutting Gaps

- Bangla toggle and dark theme exist, but many strings are hard-coded and Bangla numerals are inconsistently used.
- Touch targets are generally large, but an axe/keyboard audit is not established.
- Light/dark token foundations exist; many component-level hard-coded values remain.
- PWA shell/manifest exist, but there is no service worker, offline catalog cache, or connectivity prompt.
- Shared component inventory is incomplete.
- Address masking exists in demo delivery state but is not consistently enforced by UI components.
- Integer-paisa helpers, exact fee-sum rounding, and Zod/React Hook Form validation are missing.

# Phase 3 — Prioritized Plan

## P0 — 5-Minute Demo Critical

1. Centralize semantic design tokens and language foundation.
   - Modify `frontend/src/app/globals.css`, Tailwind config, providers, and locale JSONs.
   - Add shared typography, locale-number, Bangla-numeral, and money helpers.

2. Create core shared components.
   - GroupPurchaseCard, PaymentTypeBadge, QuantityStepper, CostBreakdown, StatusTimeline, DeliveryCodeDisplay/Input, SavingsBadge, EmptyState, Skeleton, Toast, ErrorBoundary.
   - Replace duplicated inline components only where they serve the demo.

3. Upgrade Home and campaign detail.
   - Add pool switcher, 110% progress, confirmed/waitlisted amounts, ceiling/winning price, payment badge, DAM/TCB source/date, and exact brand/pack/sealed guarantee.

4. Upgrade Join flow.
   - Household/B2B caps, lock-in state, fee breakdown, COD/pre-pay states, and confirmed/waitlisted confirmation.

5. Upgrade order and delivery flows.
   - 4-box code input, active-address masking, failed-attempt UI, pickup checklist, COD amount, seals/expiry check, earnings, and demo handover.

Minimum tests:
- Fee shares sum exactly to delivery total.
- Ceiling-to-winning price calculation.
- Lock-in cutoff logic.
- Waitlist promotion.
- Household/B2B cap enforcement.
- Paisa rounding.

## P1

- Sealed-bidding wholesaler portal with rank-only feedback and deposit/binding-order states.
- Admin award monitor with 70/20/10 weights and 3 km/30% merge simulation.
- Five-metric impact dashboard.
- Micro-entrepreneur onboarding and start-campaign flow.
- Verification, disputes, catalog/reference-price feeds.

## P2

- Suggest-a-Product, notifications, post-delivery survey, PWA cache/offline shell.
- Automated accessibility/performance pass.
- Static forecast, zones, and award insight labels.
- Account deletion/data-download demonstration.

## Deferred Until Dec 11 Noon

- Backend APIs, database schemas, authentication, AI/ML, clustering/forecast computation, real SMS/payment gateway, and live notifications.

# Recommended Next Step

P0 implementation begins on `feat/spec-v2.0-frontend`, with no changes to `main` or the excluded mock-up folder.
