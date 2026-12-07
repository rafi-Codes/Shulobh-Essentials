# Frontend Specification: Shulobh
 
Version 2.0 | Scope: web app (mobile-first PWA) for households, micro-entrepreneurs, delivery staff, wholesalers, and admins
 
This spec is based on the Shulobh project details document and the finalized operational rules in section 18. Anything not stated there is marked as an assumption.
 
## 1. Purpose and Goals
 
Shulobh (সুলভ) lets households and micro-entrepreneurs in the same area combine their demand so they can buy factory-sealed wholesale units (such as 5 L oil bottles, 5 kg rice packs, or B2B supply cartons) at wholesale prices. The frontend has to make that idea feel simple and trustworthy for people who may have low-end phones, slow data, and limited time.
 
Goals:
 
- A household or micro-entrepreneur can join a group purchase in under a minute and always knows the maximum price it will pay, and when the order will arrive at the door.
- Savings are visible everywhere: the Shulobh ceiling or winning price sits next to the verified retail reference price.
- Branded, factory-sealed wholesale units remove manual bulk splitting, weighing errors, and adulteration risks.
- Wholesalers can see locked area demand and compete in 4-hour sealed bidding rounds without friction.
- Delivery staff can pick up intact branded units from the wholesaler and complete door deliveries with 4-digit handover codes.
- The platform can show its impact on food affordability (SDG 2, Target 2.1) with real numbers, kept separate from commercial B2B entrepreneur volume.
- Bangla-first, readable at a glance, and usable on a weak connection.
 
## 2. Users and Roles
 
| Role | What they do |
| --- | --- |
| Household member | Browses household pools in their area, pledges capped quantities, pays cash on delivery for dry goods (or pre-pays for perishables), and confirms delivery with a 4-digit code |
| Micro-entrepreneur | Browses or starts B2B entrepreneur pools (by committing at least 20% of the supplier MOQ), buys wholesale cartons or units for business use, and tracks commercial orders |
| Delivery staff | Picks up factory-sealed units from the wholesaler, checks seal integrity and expiry dates, delivers to doors, collects cash on delivery where applicable, and verifies delivery codes |
| Wholesaler or distributor | Completes verification and a reliability deposit, bids in 4-hour sealed rounds on locked demand, and hands sealed stock to riders |
| Admin | Launches and moderates campaigns, verifies wholesalers and delivery staff, updates DAM and TCB retail benchmarks, resolves disputes, views impact |
 
Roles are enforced by the backend. The frontend only mirrors them for navigation, and switches between Household and Micro-Entrepreneur modes.
 
## 3. Technology Stack
 
| Concern | Choice | Notes |
| --- | --- | --- |
| Framework | Next.js (App Router) + React | Server rendering for fast first load on slow networks |
| Language | TypeScript (strict) | Types generated from the backend OpenAPI spec |
| Styling | Tailwind CSS | Design tokens in the config |
| Components | shadcn/ui (Radix) | Accessible primitives |
| Data fetching | TanStack Query | Caching, retries, polling for live progress and bidding rank |
| Forms | React Hook Form + Zod | Shared validation schemas |
| Client state | Zustand | Small UI and mode state only |
| Maps | Leaflet + OpenStreetMap tiles | Free, no billing setup |
| Charts | Recharts | Impact dashboard and savings |
| Payments | bKash, Nagad, or SSLCommerz SDK | Perishable pre-payments and optional digital settlement of cash on delivery |
| i18n | next-intl | Bangla and English |
| PWA | Service worker with Workbox | Installable, cached app shell |
| Testing | Vitest, React Testing Library, Playwright | Unit, component, end-to-end |
| Monitoring | Sentry | Error tracking without personal data |
 
## 4. Project Structure
 
```
/src
  /app
    /(public)         landing, impact page, login, register
    /(buyer)          shared household and micro-entrepreneur app
    /(delivery)       delivery staff app
    /(wholesaler)     wholesaler portal and sealed bidding room
    /(admin)          admin console
  /components
    /ui               shadcn primitives
    /shared           cards, status timeline, price compare, badges, empty states
  /features
    /auth             phone OTP login, role and account-type hooks
    /campaigns        household and B2B pool lists, detail, start-campaign flow
    /pledges          join, waitlist buffer, change, lock-in rules
    /bidding          sealed quotation submission and live rank indicator
    /payments         perishable pre-pay gate and cash on delivery status
    /orders           tracking, delivery codes, dispute reporting
    /delivery         wholesaler pickup checklist, route, handover
    /impact           SDG 2 household metrics and B2B entrepreneur metrics
    /areas            area, GPS pin, and anti-hoarding address verification
  /lib                api client, formatters (taka, Bangla numerals, dates)
  /hooks
  /types
```
 
## 5. Buyer App (Households and Micro-Entrepreneurs)
 
### 5.1 Onboarding
 
1. Enter a mobile number and confirm with an OTP.
2. Choose language (Bangla default).
3. Choose the account type: Household or Micro-Entrepreneur (with an optional business or shop name).
4. Enter the delivery address (area, street or landmark, and a contact number for the delivery person), with an optional map pin. The full address stays masked until a rider is assigned.
5. Optional: household size, used to suggest quantities. No income or vulnerability questions are asked during onboarding (see section 12).
 
### 5.2 Home
 
- A **pool switcher** between Household Essentials and Entrepreneur Bulk Pools.
- A list of **active group purchases** in the user's area, each card showing the product, brand and pack size (for example, a 5 L bottle), the Max Ceiling Price (or the winning price) next to the verified retail price, a progress bar toward the target quantity that includes the 110% waitlist buffer, time left, a payment badge (Pay on Delivery or Pre-Pay Perishable), and a Join button.
- A savings summary: total saved so far and this month.
- Pending actions: perishable payment due, out for delivery today, or the optional one-tap post-delivery survey.
 
### 5.3 Group Purchase Detail
 
- Exact brand name, factory pack size (unit or carton), photo, and the sealed-pack guarantee.
- Live progress: confirmed units against the target MOQ, waitlist buffer slots (100% to 110%), and the countdown to the Lock-In Cutoff.
- Price panel: the verified retail benchmark (with its DAM or TCB source and date), the Max Ceiling Price (the guaranteed upper limit before bidding) or, once available, the winning bid price.
- Cost breakdown shown before commitment: unit price, the buyer's share of delivery (split by unit or weight tier), and the platform fee. No hidden charges.
- Status timeline: collecting pledges, lock-in cutoff, sealed bidding (4 hours), supplier awarded, out for delivery, delivered.
 
### 5.4 Join, Payment, and Start-Campaign Flows
 
1. Choose a quantity with a large stepper. Household pools enforce a per-household cap (for example, 2 units per SKU) so a shopkeeper cannot hoard them. Entrepreneur pools allow higher carton or unit limits.
2. See the total, including delivery share and fee, the Max Ceiling Price, and the expected delivery date and address.
3. Payment and commitment:
   - **Non-perishable branded goods:** no upfront payment. The buyer commits to pay cash on delivery (or by digital wallet at the door) after inspecting the factory seal.
   - **Perishable goods (items that can rot):** the buyer pledges for free, then pays in full digitally within 2 hours after the winning bid is announced. Unpaid perishable orders are released to the waitlist buffer.
4. Confirm. A confirmation screen shows the pledge number, whether the pledge is Confirmed or Waitlisted (with the queue rank, for example Waitlist #2), and an option to share the campaign with neighbors.
 
Buyers can edit or cancel a pledge freely until the pool reaches 90% of the MOQ or enters the final 4 hours before the deadline (the Lock-In Cutoff). If the winning bid is lower than the ceiling, everyone automatically pays the lower price. If every bid is above the ceiling, orders do not auto-confirm and buyers get a one-tap prompt to accept the revised price or opt out. After the Lock-In Cutoff, the screen explains the rules clearly.
 
### 5.5 Orders and Delivery
 
- Order list with status chips and a detail page with the full lifecycle timeline.
- A 4-digit delivery code shown on the order once it is out for delivery. Sharing it confirms that the factory-sealed package was received intact and the expiry date was verified.
- Live status and delivery window, with the delivery person's name and a call button.
- A Report a problem button (broken factory seal, expired date, or wrong SKU) with photo upload.
 
### 5.6 Suggest a Product and Start a Campaign
 
Households can request a product they want pooled. When requests in an area reach a threshold (15 households), the system auto-queues a campaign for admin launch. Requests also feed demand signals to AI demand forecasting later.
 
Verified micro-entrepreneurs (small grocers, tea stalls, home kitchens, tailors) can start a B2B pool by committing at least 20% of the supplier MOQ upfront, which opens the remaining 80% for nearby entrepreneurs to co-buy.
 
### 5.7 Notifications
 
In-app notifications plus SMS for the moments that matter: promoted from the waitlist, winning price confirmed, perishable payment due (2-hour window), out for delivery, delivered, and deadline reminders.
 
### 5.8 Profile and Settings
 
Language, area and delivery address, notification choices, data download and account deletion.
 
## 6. Delivery Staff App
 
- **Pickup from the wholesaler:** the pickup checklist lists the factory-sealed units or cartons to collect per brand and SKU. The rider checks off intact seals and expiry dates before leaving the wholesaler (no weighing or repackaging).
- **Route:** today's deliveries in a sensible order, with each address, phone number, package count, and the cash on delivery amount (zero for pre-paid perishables).
- **Handover:** ask the buyer to inspect the sealed package first, collect cash if due, then enter the buyer's 4-digit delivery code and mark it delivered with the quantity.
- **Neighbor or guard handover:** supported if the recipient shares the 4-digit code with an authorized neighbor or building guard.
- **Failed deliveries:** record when no one is home, reschedule, and notify the buyer. Dry goods incur a re-delivery fee for a second attempt, and pre-paid perishables carry no cash loss risk.
- **Issues:** report problems to the admin with photos, including damaged cartons.
- **Earnings:** statement of delivery fees earned, paid from the delivery charge.
 
This app must work on a basic phone: large buttons, few screens, and a code-entry field for the delivery code.
 
## 7. Wholesaler Portal
 
- **Verification and reliability status:** documents uploaded (trade license, NID or BIN), review progress, approved or rejected with reasons, and the refundable reliability deposit balance.
- **Open demand and sealed bidding room:** locked campaigns by area, with the exact brand and SKU and the total unit count. Submit a sealed bid (unit price at or below the campaign's Max Ceiling Price, stock expiry date, and pickup window) within the 4-hour window.
- **Anonymized rank feedback:** a live standing such as "Your bid is currently #2 of 5", without rival prices. Winning bids are binding for 12 hours.
- **Awarded orders:** quantities, the pickup schedule for delivery staff, rider pickup confirmation, and handover with proof.
- **Statements:** completed sales, commission charged, and payouts.
- **Insights (later):** demand forecasts, geographic market insights, and purchasing trend analytics, offered as an optional subscription.
 
## 8. Admin Console
 
- Wholesaler verification queue (including reliability deposit confirmation) and delivery staff verification queue.
- Campaign manager: launch scheduled staple pools, approve B2B pools started by entrepreneurs, manage the 24 to 36 hour pledge windows, and monitor the 4-hour sealed auctions.
- Reference price feed: update and timestamp daily retail reference prices from DAM and TCB market bulletins.
- Disputes and SLA monitor: resolve broken-seal and expiry claims, apply reliability deductions for wholesaler defaults, and monitor the cross-area merge rules.
- Area and product catalog management.
- **Impact dashboard** (section 9).
 
## 9. Impact Dashboard (SDG 2 and Micro-Enterprise Growth)
 
The project is measured by five things, and the dashboard shows each one:
 
1. **Per-unit price reduction** of the winning Shulobh price compared with the timestamped DAM or TCB retail benchmark.
2. **Household expenditure savings**, total and per household, strictly separate from B2B entrepreneur orders.
3. **Participation of financially vulnerable households**, shown only as aggregated counts from the optional, unlinked post-delivery survey and never as individual records.
4. **Volume of essential food** (kg or litres) delivered to households at affordable prices.
5. **Micro-entrepreneurs enabled:** the count of small businesses that unlocked wholesale MOQs and the average margin saved.
 
A simplified public version lives on the landing page, and the full version is in the admin console with filters by area, product, and period. Every figure shows how it is calculated.
 
## 10. Shared Components
 
- **GroupPurchaseCard** with progress bar, 110% waitlist indicator, and countdown.
- **PriceCompare** (retail benchmark against Max Ceiling or winning price, with the saving in taka).
- **CostBreakdown** (unit price, delivery share, platform fee).
- **PaymentTypeBadge** (Cash on Delivery or Pre-Pay Perishable).
- **QuantityStepper** with large targets and role-based minimum and maximum caps.
- **StatusTimeline** used on campaigns and orders (6 stages).
- **OtpInput**, **MapPicker**, **DeliveryCodeDisplay and DeliveryCodeInput**.
- **SavingsBadge**, **EmptyState**, **Skeleton**, **Toast**, **ErrorBoundary**.
 
## 11. Data Fetching and Live Updates
 
- TanStack Query with short stale times for campaign progress and the sealed bidding rank, and longer for catalog data.
- Progress bars update by polling every few seconds on an open campaign page, with Server-Sent Events as a later improvement.
- Mutations such as join, change, and cancel use optimistic updates before the Lock-In Cutoff, with a rollback and a clear message on failure.
- Live capped pools use a lightweight (under 5 KB) online lock request to reserve quantity, which prevents offline overselling.
- Query caches are cleared on logout.
 
## 12. Privacy and Security on the Frontend
 
- HttpOnly, Secure, SameSite cookies for sessions, CSRF protection, a strict Content Security Policy, and auto-logout on shared devices such as delivery staff phones.
- Collect the minimum: a phone number and the delivery address. A device identifier is used only for the anti-hoarding unit-cap check and is kept out of analytics and error reports. The full address is shown only to the assigned delivery person and is hidden once the order is delivered.
- The optional one-question socioeconomic survey appears only after a household's first completed delivery and writes to an anonymized analytics table with no link to user records. Results are used only in aggregate.
- Anti-hoarding checks: address normalization and device checks enforce household unit caps, without exposing personal data in analytics or Sentry logs.
- No personal data in analytics events, URLs, or error reports.
- Review the Personal Data Protection Ordinance 2025 requirements for consent and notice with a Bangladeshi lawyer before launch.
 
## 13. Language, Accessibility, and Low-Literacy Design
 
- Bangla is the default, with English available. Use a font that renders Bangla well, such as Noto Sans Bengali, and test long strings.
- Plain, short sentences and familiar words. Icons and product photos beside every label.
- Numbers and prices formatted in taka, with an option for Bangla numerals.
- Large touch targets (at least 44px), high contrast, and no information carried by color alone.
- Keyboard and screen reader support for the web portals, aiming for WCAG 2.1 AA.
 
## 14. Performance and PWA
 
- Designed for low-end Android phones on 3G and 4G: small JavaScript bundles, lazy-loaded maps and charts, and compressed WebP images.
- Installable PWA with cached shell and static assets and offline catalog browsing. Live pledge actions show a clear connectivity prompt when offline.
- Target Largest Contentful Paint under 3 seconds on a mid-range phone over 4G.
 
## 15. Design Principles
 
- Show the saving first: the retail price and the Shulobh ceiling or winning price side by side.
- Show every cost before commitment, including the Max Ceiling Price, the delivery share, and the platform fee.
- Make the pool type obvious: household essentials and B2B entrepreneur pools look different, so buyers never confuse caps or payment rules.
- No fake countdown timers, no pre-ticked boxes, and no confusing upsells. The audience is financially vulnerable, so honesty is the brand.
- Calm, warm colors and generous spacing, with the same visual language across all four portals.
 
## 16. Testing Strategy
 
- **Unit:** price and fee formatters, validators, quantity rules, ceiling-to-winning price adjustments, unit-split delivery math, Lock-In Cutoff logic, and waitlist auto-promotion.
- **Component:** GroupPurchaseCard, CostBreakdown, PaymentTypeBadge, StatusTimeline, the join flow, and the sealed bid rank display.
- **End-to-end (Playwright):** household cash on delivery flow, perishable 2-hour pre-pay flow, micro-entrepreneur 20% MOQ campaign creation, 4-hour wholesaler sealed bidding, 4-digit delivery code handover, and an admin verifying a wholesaler.
- **Accessibility:** automated axe checks in CI.
- **Low-network tests:** throttled 3G and 4G connection runs of the join flow.
 
## 17. Build Order
 
1. Setup, design tokens, Bangla and English, auth with phone OTP, and role routing (household, entrepreneur, rider, wholesaler, admin).
2. Home feed with household and entrepreneur pool tabs, DAM and TCB price comparison, and campaign detail with the 110% waitlist buffer.
3. Join flow (caps, Lock-In Cutoff, cash on delivery and perishable pre-pay rules) and the micro-entrepreneur Start a Campaign flow.
4. Wholesaler verification, reliability deposit status, and the 4-hour sealed bidding room.
5. Delivery staff pickup checklist (seal and expiry verification) and the 4-digit delivery code handover.
6. Admin campaign launcher, dispute manager, and the dual SDG 2 and B2B impact dashboard.
7. PWA polish, the unlinked post-delivery survey, accessibility pass, and performance tuning.
 
## 18. Finalized Operational Rules (Resolved Decisions)
 
| Area | Finalized rule |
| --- | --- |
| Product format | Pre-packaged, factory-sealed branded wholesale units (for example a 5 L oil bottle, 5 kg or 10 kg sealed rice or atta packs, or B2B cartons). No manual bulk weighing or repackaging. |
| Payment timing | Non-perishable branded goods: cash on delivery (or digital wallet at the door) after verifying the factory seal and sharing the 4-digit delivery code. Perishable goods: full digital pre-payment within 2 hours of the bid award, before dispatch. |
| Price volatility protection | Buyers pledge against a Max Price Ceiling over a 24 to 36 hour window. Wholesalers submit binding bids in a 4-hour sealed auction, backed by a reliability deposit, and winning bids stay binding for 12 hours. |
| Cancellation and waitlist | Free edits and cancellations until 90% of the MOQ or 4 hours before the deadline (Lock-In Cutoff). A 110% waitlist buffer fills dropouts automatically. |
| Shopkeeper exploitation fix | Strict per-address and per-device unit caps on household pools, and separate micro-entrepreneur pools with commercial weight-based delivery pricing. |
| Under-target campaigns | Merge nearby zones only within a 3 km radius and only if the added delivery stays under 30% of buyer savings. Otherwise extend by 24 hours or cancel with zero charge. |
| Award rule | The system auto-awards the winning bid, scored 70% price, 20% wholesaler reliability, and 10% distance. |
| Delivery code meaning | Sharing the 4-digit code confirms that the factory-sealed package was received intact and the expiry date was verified. |
| Retail benchmarks | Anchored to timestamped DAM and TCB daily market reports shown on every product card. |
| Platform | Web app, installable as a PWA. |
 
