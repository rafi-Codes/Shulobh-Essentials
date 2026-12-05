# Frontend Specification: Shulobh

Version 1.0 | Scope: web app (mobile-first PWA) for households, delivery staff, wholesalers, and admins

This spec is based on the Shulobh project details document. Anything not stated there is marked as an assumption or listed under Open Questions.

## 1. Purpose and Goals

Shulobh (সুলভ) lets households in the same area combine their demand so they can buy essential food at wholesale prices. The frontend has to make that idea feel simple and trustworthy for people who may have low-end phones, slow data, and limited time.

Goals:

- A household can join a group purchase in under a minute and always knows what it will pay, and when the order will arrive at the door.
- Savings are visible everywhere: the Shulobh price sits next to the usual retail price.
- Wholesalers can see pooled demand by area and submit quotations without friction.
- Delivery staff can pick up from the wholesaler and complete door deliveries quickly and without errors.
- The platform can show its impact on food affordability (SDG 2, Target 2.1) with real numbers.
- Bangla-first, readable at a glance, and usable on a weak connection.

## 2. Users and Roles

| Role | What they do |
| --- | --- |
| Household member | Browses group purchases in their area, pledges quantities, pays, collects orders |
| Delivery staff | Picks up orders from the wholesaler, delivers them to the household's door, confirms delivery, reports problems |
| Wholesaler or distributor | Views pooled demand, submits quotations, fulfills confirmed orders |
| Admin | Verifies wholesalers and collection points, moderates campaigns, resolves disputes, views impact |

Roles are enforced by the backend. The frontend only mirrors them for navigation.

## 3. Technology Stack

| Concern | Choice | Notes |
| --- | --- | --- |
| Framework | Next.js (App Router) + React | Server rendering for fast first load on slow networks |
| Language | TypeScript (strict) | Types generated from the backend OpenAPI spec |
| Styling | Tailwind CSS | Design tokens in the config |
| Components | shadcn/ui (Radix) | Accessible primitives |
| Data fetching | TanStack Query | Caching, retries, polling for live progress |
| Forms | React Hook Form + Zod | Shared validation schemas |
| Client state | Zustand | Small UI state only |
| Maps | Leaflet + OpenStreetMap tiles | Free, no billing setup |
| Charts | Recharts | Impact dashboard and savings |
| i18n | next-intl | Bangla and English |
| PWA | Service worker with Workbox | Installable, light offline support |
| Testing | Vitest, React Testing Library, Playwright | Unit, component, end-to-end |
| Monitoring | Sentry | Error tracking without personal data |

## 4. Project Structure

```
/src
  /app
    /(public)         landing, impact page, login, register
    /(household)      household app
    /(delivery)     delivery staff app
    /(wholesaler)     wholesaler portal
    /(admin)          admin console
  /components
    /ui               shadcn primitives
    /shared           cards, status timeline, price compare, empty states
  /features
    /auth             phone OTP login, session hooks
    /campaigns        group purchase list and detail
    /pledges          join, change, cancel
    /orders           tracking, pickup codes
    /quotations       wholesaler quoting
    /delivery       delivery staff tools
    /impact           savings and SDG metrics
    /areas            area and delivery address entry
  /lib                api client, formatters (taka, units, dates)
  /hooks
  /types
```

## 5. Household App

### 5.1 Onboarding

1. Enter a mobile number and confirm with an OTP.
2. Choose language (Bangla default).
3. Enter the delivery address (area, street or landmark, and a contact number for the delivery person), with an optional map pin. Only the assigned delivery person sees the full address.
4. Optional: household size, used to suggest quantities. Any question about income or vulnerability is optional, explained, and separately consented (see section 12).

### 5.2 Home

- A list of **active group purchases** in the user's area, each card showing the product, the Shulobh price or expected price range, the usual retail price, a progress bar toward the target quantity, time left, and a Join button.
- A savings summary: total saved so far and this month.
- Pending actions: pay now, expect a delivery, rate a purchase.

### 5.3 Group Purchase Detail

- Product name and photo, unit (kg, litre, dozen), and what is known about quality and brand.
- Live progress: households joined, quantity pledged, target, and deadline countdown.
- Price panel: current expected price, retail comparison, and, once available, the winning quotation.
- Cost breakdown shown before commitment: product cost, the household's share of delivery, and the platform fee. No hidden charges.
- Status timeline: collecting pledges, quotations open, supplier chosen, payment, out for delivery, delivered.

### 5.4 Join Flow

1. Choose a quantity with a large stepper (small quantities allowed, such as 1 kg).
2. See the total, including delivery share and fee, and the expected delivery date and address.
3. Confirm. Depending on the payment decision (see Open Questions), the user either pays now or is told when payment will be requested.
4. A confirmation screen with a pledge number and an option to share the campaign with neighbors.

Users can change or cancel a pledge until the deadline. After the deadline, the screen explains the rules clearly.

### 5.5 Orders and Delivery

- Order list with status chips and a detail page with the timeline.
- A delivery code shown on the order once it is out for delivery. The household gives it to the delivery person to confirm handover.
- Live status and delivery window, with the delivery person's name and a call button.
- A Report a problem button (wrong item, damaged, missing) with photo upload.

### 5.6 Suggest a Product

Households can request a product they want pooled. Requests feed demand signals to admins and, later, to AI demand forecasting.

### 5.7 Notifications

In-app notifications plus SMS for the moments that matter: campaign filled, price confirmed, payment due, out for delivery, deadline reminders.

### 5.8 Profile and Settings

Language, area and delivery address, notification choices, data download and account deletion.

## 6. Delivery Staff App

- **Pickup from the wholesaler: the day's pickup list with the quantities for each household order, checked against what the wholesaler hands over**.
- **R**oute: today's deliveries in a sensible order, with each address, phone number, and order contents.
- **Handover:** ask for the household's delivery code, show what is being handed over, and mark it delivered with the quantity.
- **Failed deliveries: record when no one is home, reschedule, and notify the household**.
- **Issues:** report problems to the admin with photos.
- **Earnings:** statement of delivery fees earned, paid from the delivery charge.

This app must work on a basic phone: large buttons, few screens, and a code-entry field for the delivery code.

## 7. Wholesaler Portal

- **Verification status:** documents uploaded, review progress, approved or rejected with reasons.
- **Open demand:** campaigns by area with product, total pledged quantity, deadline, and delivery areas.
- **Submit a quotation:** unit price, minimum and maximum quantity, delivery date, quotation validity, and notes on quality or brand. A running comparison with the retail benchmark helps wholesalers see how competitive they are.
- **Awarded orders:** quantities, the pickup schedule for delivery staff, and handover confirmation with proof.
- **Statements:** completed sales, commission charged, and payouts.
- **Insights (later):** demand forecasts, geographic market insights, and purchasing trend analytics, offered as an optional subscription.

## 8. Admin Console

- Wholesaler and delivery staff verification queues.
- Campaign management: create, edit, extend, cancel, and moderate.
- Quotation review and award, if awards are not automatic.
- Disputes and problem reports.
- Area and product catalog management.
- **Impact dashboard** (section 9).

## 9. Impact Dashboard (SDG 2)

The project is measured by four things, and the dashboard shows each one:

1. **Per-unit price reduction** compared with a reference retail price.
2. **Household expenditure savings**, total and per household.
3. **Participation of financially vulnerable households**, shown only as aggregated counts and never as individual records.
4. **Volume of essential food** purchased at affordable prices.

A simplified public version lives on the landing page, and the full version is in the admin console with filters by area, product, and period. Every figure shows how it is calculated.

## 10. Shared Components

- **GroupPurchaseCard** with progress bar and countdown.
- **PriceCompare** (Shulobh price against retail, with the saving in taka).
- **CostBreakdown** (product, delivery share, platform fee).
- **QuantityStepper** with large targets.
- **StatusTimeline** used on campaigns and orders.
- **OtpInput**, **MapPicker**, **DeliveryCodeDisplay and DeliveryCodeInput**.
- **SavingsBadge**, **EmptyState**, **Skeleton**, **Toast**, **ErrorBoundary**.

## 11. Data Fetching and Live Updates

- TanStack Query with short stale times for campaign progress and longer for catalog data.
- Progress bars update by polling every few seconds on an open campaign page, with Server-Sent Events as a later improvement.
- Mutations such as join, change, and cancel use optimistic updates, with a rollback and a clear message on failure.
- Query caches are cleared on logout.

## 12. Privacy and Security on the Frontend

- HttpOnly, Secure, SameSite cookies for sessions, CSRF protection, a strict Content Security Policy, and auto-logout on shared devices such as delivery staff phones.
- Collect the minimum: a phone number and the delivery address. The full address is shown only to the assigned delivery person and is hidden once the order is delivered.
- Questions that could identify a household as financially vulnerable are optional, explained in plain Bangla, and covered by a separate consent. Results are used only in aggregate.
- No personal data in analytics events, URLs, or error reports.
- Review the Personal Data Protection Ordinance 2025 requirements for consent and notice with a Bangladeshi lawyer before launch.

## 13. Language, Accessibility, and Low-Literacy Design

- Bangla is the default, with English available. Use a font that renders Bangla well, such as Noto Sans Bengali, and test long strings.
- Plain, short sentences and familiar words. Icons and product photos beside every label.
- Numbers and prices formatted in taka, with an option for Bangla numerals.
- Large touch targets (at least 44px), high contrast, and no information carried by color alone.
- Keyboard and screen reader support for the web portals, aiming for WCAG 2.1 AA.

## 14. Performance and PWA

- Designed for low-end Android phones on 3G and 4G: small JavaScript bundles, lazy-loaded maps and charts, and compressed images.
- Installable PWA with cached shell and static assets. The app shows a clear offline notice and keeps pledges in a queue only when it can sync safely.
- Target Largest Contentful Paint under 3 seconds on a mid-range phone over 4G.

## 15. Design Principles

- Show the saving first: the retail price and the Shulobh price side by side.
- Show every cost before commitment, including the delivery share and platform fee.
- No countdown pressure tricks, no pre-ticked boxes, and no confusing upsells. The audience is financially vulnerable, so honesty is the brand.
- Calm, warm colors and generous spacing, with the same visual language across all four portals.

## 16. Testing Strategy

- **Unit:** price and fee formatters, validators, and quantity rules.
- **Component:** GroupPurchaseCard, CostBreakdown, StatusTimeline, and the join flow.
- **End-to-end (Playwright):** register, join a campaign, pay, receive the delivery with a delivery code, a wholesaler submits a quotation, and an admin verifies a wholesaler.
- **Accessibility:** automated axe checks in CI.
- **Low-network tests:** throttled connection runs of the join flow.

## 17. Build Order

1. Setup, design tokens, Bangla and English, auth with phone OTP, and role layouts.
2. Household home, campaign list, and campaign detail with live progress.
3. Join flow, cost breakdown, and order tracking with pickup codes.
4. Delivery staff app.
5. Wholesaler portal with verification and quotations.
6. Admin console and verification queues.
7. Impact dashboard and public impact page.
8. PWA polish, accessibility pass, and performance tuning.

## 18. Open Questions

- **Payment** (decided in part): the platform collects payment from every order first and releases it to the chosen wholesaler afterward. Still open: payment methods, exact timing, and whether collecting and passing on customer money needs a license.
- **Campaigns below target: the platform looks for the nearest region with a similar order and merges the two, which may raise delivery charges slightly. Still to choose: raise delivery for the affected orders, or keep normal delivery and have Shulobh absorb the difference or pick a closer wholesaler to cut it. Also open: what happens when no nearby region exists.**
- **Delivery cost** is split by quantity (decided).
- **Quotation**s are sealed: wholesalers do not see each other's prices, but get an overview of how their price compares (for example, cheaper or costlier than a number of others). The wholesaler with the best value for money wins the orders, judged on more than price alone (decided).
- **Delivery: orders go to the household's door, brought by delivery staff who are paid from the delivery charge. Households pay a delivery charge plus a minimal platform fee per order (decided). Community collection points are dropped: delivery goes directly from the wholesaler to the household's door (decided).**
- **The vulnerability question is optional and answered only by choice (decided). Data stays with Shulobh, protected by encryption, access limits, and aggregate-only reporting.**
- **Retail** reference price comes from checking news reports and current market prices (decided). Each figure records its source and date.
- **Platform choice:** Is the first version web only, or also a mobile app? (web app)
