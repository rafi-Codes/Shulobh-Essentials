# Backend Specification: Shulobh
 
Version 2.0 | Scope: API, services, and AI components for the web MVP. Database tables are covered in a separate document if needed.
 
This spec is based on the Shulobh project details document and the finalized operational rules in the frontend specification (section 18). Anything not stated there is marked as an assumption or listed under Open Questions.
 
## 1. Purpose and Goals
 
The backend turns many small household orders into one wholesale purchase and keeps every step fair and traceable. It must:
 
- Collect pledges from households and micro-entrepreneurs by delivery area, in separate household and B2B pools, and close each group purchase at its deadline or target.
- Protect household pools from hoarding with per-address and per-device unit caps, and keep a 110% waitlist buffer so late cancellations do not collapse an order.
- Run a 4-hour sealed bidding process in which only verified wholesalers compete to supply the locked demand.
- Calculate what each buyer pays against a maximum ceiling price, including its share of delivery and a minimal platform fee, and show it before commitment.
- Track each order from pledge to door delivery, with handover confirmed by the buyer's 4-digit delivery code.
- Charge wholesalers a commission on completed purchases.
- Use AI for demand forecasting and geographic clustering, to improve purchasing and distribution.
- Measure impact for SDG 2 (Target 2.1) with auditable numbers.
 
## 2. Technology Stack
 
| Concern | Choice | Notes |
| --- | --- | --- |
| Language and framework | Python 3.12 + FastAPI | Async API, OpenAPI spec, Pydantic validation; the same language as the AI work |
| ORM and migrations | SQLAlchemy 2.0 + Alembic | Typed models, versioned schema |
| Database | PostgreSQL + PostGIS | PostGIS handles areas, catchments, and distance queries |
| Cache, OTP, rate limits | Redis | Expiring keys and counters |
| Background jobs | Celery (Redis broker) | Deadlines, bidding windows, waitlist promotion, notifications, forecasting, payouts |
| Scheduler | Celery Beat | Closing campaigns, lock-in cutoffs, bidding windows, reminders, daily forecasts |
| Object storage | S3-compatible (MinIO, Cloudflare R2, or AWS S3) | Product photos, verification documents, problem photos |
| Payments | bKash, Nagad, or SSLCommerz via a licensed gateway | Perishable pre-payments and optional digital settlement of cash on delivery; see section 9 |
| SMS | Local Bangladeshi gateway, with a fallback | OTP and order notifications in Bangla |
| ML | scikit-learn, statsmodels or Prophet, H3 or DBSCAN | Forecasting and clustering |
| Testing | pytest, httpx, Testcontainers | Unit, integration, API tests |
| Observability | Sentry, Prometheus, Grafana, structured logs | No personal data in logs |
| Delivery | Docker, GitHub Actions | One image for API and worker |
 
## 3. Architecture
 
Start as a modular monolith: one API service, one worker, PostgreSQL, Redis, and object storage. The modules below can be split into services later if needed.
 
- **API service:** REST endpoints, auth, validation, and permission checks.
- **Worker:** closes campaigns at deadlines, applies lock-in cutoffs, opens and closes the 4-hour bidding windows, promotes waitlisted pledges, sends notifications, runs forecasts, and processes payouts.
- **PostgreSQL with PostGIS:** system of record and geographic queries.
- **Redis:** OTP codes, rate limits, and the job queue.
- **External services:** SMS gateway, payment gateway, and optionally an email service.
 
## 4. Project Structure
 
```
/app
  /core            config, security, dependencies, errors, logging
  /modules
    /auth          phone OTP login, sessions
    /users         households, micro-entrepreneurs, delivery staff, wholesaler users
    /areas         division to ward hierarchy, delivery zones
    /delivery    delivery staff, routes, and zones
    /catalog       products, units, categories, retail reference prices (DAM and TCB)
    /campaigns     group purchases and their lifecycle
    /pledges       household and entrepreneur commitments, waitlist
    /limits        unit caps, address normalization, device checks
    /quotations    wholesaler sealed bids and awarding
    /orders        orders, fulfillment, delivery codes
    /payments      perishable pre-payments, cash on delivery records, refunds, payouts, commissions
    /fees          delivery split and platform fee
    /wholesalers   verification, reliability deposit, performance, subscriptions
    /notifications SMS and in-app
    /forecasting   demand forecasts
    /clustering    geographic grouping
    /impact        SDG 2 metrics
    /admin         verification queues, disputes
    /audit         append-only action log
  /integrations    sms, payments, storage
  /workers         Celery tasks
  /db              models, migrations
  /tests
```
 
Each module has a router, a service layer for business rules, a repository for database access, and Pydantic schemas. Routers never touch the database directly.
 
## 5. Authentication and Roles
 
- Households, micro-entrepreneurs, and delivery staff sign in with a mobile number and an OTP. Wholesalers and admins use a password plus an OTP.
- OTPs are random, hashed, short-lived, attempt-limited, and rate-limited per number and per IP to prevent SMS abuse and cost.
- Sessions are server-issued, stored in an HttpOnly, Secure cookie, and revocable. Shared devices used by delivery staff get a short inactivity timeout.
- Roles: `household`, `micro_entrepreneur`, `delivery_staff`, `wholesaler`, `admin`. Each endpoint declares its role and any resource check, such as delivery staff seeing only their assigned deliveries.
- Household unit caps are enforced by normalized address or GPS pin and device ID, not by phone OTP alone.
 
## 6. Campaign Lifecycle
 
A campaign is one group purchase of one exact brand and pack size in one area or set of delivery zones. It is either a household pool or a micro-entrepreneur (B2B) pool. It moves through these states:
 
1. **Draft:** created by an admin, auto-drafted when Suggest a Product requests in an area reach a threshold (15 households), or started by a verified micro-entrepreneur who commits at least 20% of the supplier MOQ (B2B pool).
2. **Collecting:** buyers pledge against a Max Ceiling Price. Open for 24 to 36 hours (household pools) or 48 hours (B2B pools). The first 100% of the MOQ is Confirmed, and pledges up to 110% enter the waitlist buffer in queue order.
3. **Locked:** cancellations lock once the pool reaches 90% of the MOQ or enters the final 4 hours before pledge close, and the waitlist auto-fills any dropouts. At pledge close, if the minimum quantity was not reached, the campaign follows the below-target rules in the Delivery Model, section 8, and moves to **Failed** if they do not rescue it.
4. **Bidding:** verified wholesalers carrying the exact brand and SKU submit sealed bids at or below the ceiling price within a 4-hour window.
5. **Awarded:** the system auto-awards one bid within 2 hours, and the final unit price and delivery cost are fixed.
6. **Confirmed:** non-perishable branded goods confirm immediately as cash on delivery. Perishable goods require full digital payment within 2 hours (section 9), and unpaid orders release to the waitlist.
7. **In transit:** delivery staff pick up the goods from the wholesaler the next morning, verify factory seals and expiry dates, and carry them directly to the buyers' doors.
8. **Out for delivery:** each buyer receives its order at the door and confirms it with a 4-digit delivery code.
9. **Completed:** orders are delivered, commission is computed, and payouts are scheduled.
10. **Cancelled or Failed:** refunds issued where needed.
 
Timing for household pools: pledge window 24 to 36 hours (B2B pools 48 hours), lock-in cutoff 4 hours before pledge close, sealed bidding 4 hours, award and pre-pay gate 2 hours, and pickup and delivery the next morning (12 to 24 hours). Winning bids are binding for 12 hours.
 
State changes go through one function that validates the transition, writes an audit entry, and triggers notifications. Invalid transitions are rejected. This is the most important part of the backend to test.
 
## 7. Pricing, Fees, and Commission
 
- **Product price:** the winning bid's unit price times the buyer's quantity. Buyers pledge against a Max Ceiling Price. If the winning bid is lower, every buyer gets the lower price. If every bid is above the ceiling, orders do not auto-confirm and buyers get a one-tap prompt to accept the revised price or opt out.
- **Delivery share:** the campaign's delivery cost, divided among the buyers that placed orders in that campaign. In household pools the split is by unit, so a household buying more pays more. In micro-entrepreneur pools delivery is priced by weight tier, so commercial freight is never charged to households (decided). Delivery staff are paid from this charge.
- **Platform fee:** a minimal fixed or percentage fee per order, set by admin and kept low.
- **Wholesaler commission:** a percentage of the completed sale value, charged to the wholesaler, and kept as low as possible.
- **Re-delivery fee:** charged to the buyer for a second delivery attempt on dry goods (see the Delivery Model).
- Every figure is stored with the inputs that produced it. The household sees the full breakdown before confirming, and the amounts never change after confirmation, except through an audited admin correction.
- Use integer amounts (paisa) for money and a single rounding rule. Test the fee calculations with property tests so that the shares always add up to the total.
 
## 8. Quotation Process
 
- Only wholesalers with `verified` status can quote. Verification checks business registration, trade license, NID or BIN, address, and references through an admin review, and the wholesaler keeps a refundable reliability deposit.
- A quotation (sealed bid) contains: unit price for the exact brand and pack size (at or below the campaign's Max Ceiling Price), stock expiry date, pickup window, and quality notes. Delivery is not part of the bid; its cost comes from the delivery plan (section 10).
- Rules the backend enforces: the 4-hour bidding window is open, the price is at or below the ceiling, the wholesaler carries the exact brand and SKU, the stock can cover the pooled demand, and the wholesaler has no active penalty or suspension.
- **Awarding:** the system auto-awards the winning bid, scored 70% price, 20% wholesaler reliability score, and 10% distance (decided). Winning bids are binding for 12 hours. The winning wholesaler is also asked whether it can fulfill the extra 10% waitlist buffer at the same unit price. If yes, waitlisted buyers are fulfilled. If no, the remaining waitlisted pledges expire with no penalty and get priority notification for the next cycle.
- Quotations are sealed. Wholesalers see only their live rank (for example, "#2 of 5"), never other wholesalers' prices (decided).
- The wholesaler's performance score uses on-time delivery, quantity accuracy, and quality complaints, and feeds future awards through the reliability weight.
- Backing out after winning an award deducts a penalty from the reliability deposit and suspends bidding for 7 days.
 
## 9. Payments
 
The backend supports two payment paths, chosen by goods type: **cash on delivery** for non-perishable branded goods and **digital pre-payment** for perishable goods.
 
- **Non-perishable branded goods:** no upfront payment. The buyer pays cash (or by digital wallet at the door) after inspecting the factory seal, and the delivery code confirms receipt.
- **Perishable goods:** the buyer pledges for free, then pays in full digitally within 2 hours after the winning bid is announced. Unpaid perishable orders are released to the waitlist buffer.
- Use a licensed payment gateway for bKash, Nagad, cards, or bank payments. Do not hold customer funds directly.
- Check with a Bangladeshi lawyer and the gateway whether holding perishable pre-payments between award and delivery requires specific licenses or approvals.
- Every payment call uses an idempotency key, and gateway webhooks are verified and processed once.
- Refunds of pre-paid perishable orders are automatic when a campaign fails or is cancelled, and manual through admin for disputes.
- Commission is computed when a campaign completes and shown on the wholesaler's statement. Payouts to wholesalers happen after delivery is confirmed and any cash collected is reconciled.
- Cash collected on delivery is recorded by the delivery person in the app and reconciled by admin.
 
## 10. Geography and Clustering
 
- **Areas:** a hierarchy from division down to ward or village, stored with PostGIS boundaries.
- **Delivery zones:** each zone has a delivery staff roster, delivery windows, and a daily capacity.
- **Household location:** door delivery needs a delivery address. Keep it separate from other data, keep it masked until a rider is assigned, show it only to the assigned delivery person, and use only the area or a coarse grid cell, never the exact address, for analytics and clustering. Normalized addresses and GPS pins are used only for unit-cap checks.
- **Clustering:** the clustering module groups pledges and pledge intent into nearby cells (H3 hexagons or DBSCAN) to suggest where a new campaign or delivery zone would reach enough households. It outputs suggestions for admins. It does not auto-create anything.
- **Delivery planning:** campaigns that share an area can be batched so delivery staff serve several households per trip, and a below-target campaign can be merged with a nearby zone within 3 km if the added delivery stays under 30% of buyer savings.
 
## 11. Demand Forecasting
 
- **Data:** past pledges and orders, product requests, area size, and calendar effects such as Ramadan, Eid, harvest seasons, and holidays.
- **First version:** simple baselines (moving averages and seasonal naive), then Prophet or gradient boosting once there is enough history. A model has to beat the baseline on held-out data before it is used.
- **Outputs:** expected demand per product and area for the coming weeks, used by admins to start campaigns earlier, and later by suppliers as the optional subscription feature.
- **Honesty about limits:** forecasts start weak with little data. They are shown with a range and a confidence note, and they never block a campaign.
 
## 12. API Design
 
REST with JSON under `/api/v1`. The OpenAPI spec generates the frontend client.
 
| Area | Endpoints (examples) |
| --- | --- |
| Auth | `POST /auth/otp/send`, `POST /auth/otp/verify`, `POST /auth/logout` |
| Profile | `GET/PATCH /me`, `PATCH /me/area` |
| Areas | `GET /areas`, `GET /areas/{id}/delivery-zones` |
| Campaigns | `GET /campaigns?area=&pool=`, `GET /campaigns/{id}`, `POST /campaigns` (admin, or a verified micro-entrepreneur for a B2B pool) |
| Pledges | `POST /campaigns/{id}/pledges` (returns Confirmed or Waitlisted), `PATCH /pledges/{id}`, `DELETE /pledges/{id}` |
| Cost preview | `POST /campaigns/{id}/quote-preview` |
| Orders | `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/problem` |
| Payments | `POST /orders/{id}/pay` (perishable pre-payment), `POST /orders/{id}/cod` (cash collected), `POST /payments/webhook/{gateway}` |
| Quotations | `GET /wholesaler/campaigns`, `POST /campaigns/{id}/quotations`, `PATCH /quotations/{id}`, `GET /quotations/{id}/rank` |
| Fulfillment | `POST /orders/{id}/dispatch`, `POST /deliveries/pickup`, `POST /deliveries/{id}/confirm` |
| Deliveries | `GET /deliveries/today`, `POST /deliveries/{id}/failed` |
| Admin | `GET /admin/verifications`, `POST /admin/verifications/{id}/approve`, `POST /admin/campaigns/{id}/launch`, `POST /admin/reference-prices` |
| Suggestions | `POST /product-requests` |
| Impact | `GET /impact/summary`, `GET /admin/impact` |
| Forecasts | `GET /admin/forecasts`, `GET /wholesaler/insights` (subscription) |
 
Conventions: cursor pagination, a consistent error format (`code`, `message`, `details`), idempotency keys on pledge and payment creation, and explicit response schemas so internal fields never leak.
 
## 13. Trust, Fraud, and Quality
 
- **Pledge abuse:** limit pledge size per address and device on household pools (for example, 2 units per SKU), keep micro-entrepreneurs in separate B2B pools that require a 20% MOQ commitment to start, and track no-shows. Repeat no-shows lose pledging privileges until reviewed.
- **Wholesaler default or quality failure:** reliability deposit and score, a penalty and a 7-day bidding suspension after backing out of an award, and suspension for repeated failures. Complaints with photos feed the score.
- **Handover safety:** each order has a 4-digit delivery code. Sharing it confirms that the factory-sealed package was received intact and the expiry date was verified. The delivery person confirms the exact quantity and the buyer confirms receipt with the code.
- **Pickup integrity:** delivery staff check the quantities they take from the wholesaler against the dispatch note and verify intact factory seals and expiry dates, and shortages create automatic problem reports. Delivery staff are verified and rated.
- **Duplicate accounts:** one phone number per account, rate limits on account creation, and address and device checks so one household cannot hold several accounts.
 
## 14. Impact Metrics (SDG 2)
 
The five measures from the project details and the finalized rules are computed by the impact module from stored data, with every formula documented:
 
1. **Per-unit price reduction:** the retail reference price minus the final Shulobh unit price, in taka and as a percentage.
2. **Household savings:** the sum of the price reduction times quantity, minus the delivery share and the platform fee, so savings are not overstated. B2B entrepreneur orders are excluded.
3. **Participation of financially vulnerable households:** counted only from the optional, unlinked post-delivery survey and reported in aggregate. Never expose individual answers.
4. **Volume purchased affordably:** total quantity of essential food delivered to households by product and period.
5. **Micro-entrepreneurs enabled:** the count of small businesses that unlocked wholesale MOQs through B2B pools and the average margin saved.
 
The retail reference price comes from timestamped DAM and TCB daily market reports, and the metric must show its source and date.
 
## 15. Privacy and Security
 
- The Personal Data Protection Ordinance 2025 applies to personal data such as phone numbers and locations. Collect the minimum, record consent, and provide data download and deletion. Confirm obligations with a Bangladeshi lawyer.
- The optional one-question vulnerability survey is treated as sensitive: it is shown only after a household's first completed delivery, written to an anonymized analytics table with no foreign key to user records, stored encrypted, reported in aggregate only, and visible to a few admin roles.
- Device identifiers and normalized addresses used for unit caps are kept out of analytics and logs.
- TLS everywhere, encryption at rest, secrets in a secrets manager, least-privilege database roles, and rate limiting on OTP, login, pledge, and payment endpoints.
- Parameterized queries only, input validation with Pydantic, and dependency scanning in CI.
- Append-only audit log for state changes, price awards, refunds, and admin actions.
- Data location: decide whether to host inside Bangladesh. Shulobh holds less sensitive data than many products, but this is still an open decision to check with a Bangladeshi lawyer.
 
## 16. Notifications
 
- Bangla-first SMS and in-app templates for: OTP, pledge confirmed, promoted from the waitlist, campaign filled, winning price confirmed, perishable payment due (2-hour window), order dispatched, out for delivery, delivery attempt failed, delivered, and refund issued.
- Preferences let users choose SMS or in-app only. Critical messages (payments and pickups) are always sent.
- Message costs are tracked per campaign so SMS spend does not erode the savings.
 
## 17. Error Handling and Observability
 
- Consistent error format that never exposes stack traces. Retries with backoff and circuit breakers around the SMS and payment gateways.
- Failed jobs go to a dead-letter queue with alerts.
- Metrics: campaigns by state, fill rate, waitlist promotions, bids per campaign, price reduction achieved, on-time delivery, first-attempt delivery rate, SMS delivery rate, and payment failures.
- Logs carry request IDs and no phone numbers or addresses.
 
## 18. Testing Strategy
 
- **State machine tests** for every valid and invalid campaign transition, including lock-in cutoff timing.
- **Waitlist tests:** the 110% buffer, queue order, auto-promotion on cancellation, and expiry of unfulfilled waitlist pledges.
- **Fee tests:** property-based tests that delivery shares (by unit and by weight tier) sum exactly to the delivery cost, that a lower winning bid always passes the lower price to every buyer, and that money never goes negative or loses a paisa.
- **Concurrency tests:** many households pledging at the deadline, and the maximum quantity being reached mid-request.
- **Payment tests:** idempotent charges, webhook replays, refunds, the 2-hour perishable pre-pay release, and cash on delivery reconciliation.
- **Anti-hoarding tests:** unit caps by normalized address and device across several accounts.
- **Permission tests:** delivery staff see only their assigned deliveries, and wholesalers see only their own bids and rank.
- **Forecast tests:** compare against baselines on held-out history.
- **Load tests** on campaign list and pledge endpoints before launch.
 
## 19. Deployment
 
- Docker images built in GitHub Actions, with development, staging, and production environments.
- Start with a single VPS or container host, managed PostgreSQL with PostGIS, and Redis. Add scale only when needed.
- Zero-downtime deploys with backward-compatible migrations, encrypted backups, and tested restores.
- Free tiers are fine for demos with fake data.
 
## 20. Build Order
 
1. Skeleton, config, database with PostGIS, CI, and phone OTP auth.
2. Areas, delivery zones, and the product catalog with DAM and TCB reference prices.
3. Campaigns, pledges with caps, waitlist and lock-in, and the lifecycle state machine with notifications.
4. Fee calculation, the ceiling price rule, and the cost preview.
5. Wholesaler verification, reliability deposit, sealed bidding, and auto-awarding.
6. Orders, fulfillment, delivery codes, and door delivery.
7. Payments (perishable pre-payment and cash on delivery reconciliation), refunds, and commission statements.
8. Impact metrics and the admin dashboard data.
9. Clustering suggestions and demand forecasting.
10. Hardening: rate limits, load tests, security review, and observability.
11. Later: supplier subscriptions, new product categories such as gadgets, and mobile apps.
 
## 21. Open Questions
 
- Payment (decided): non-perishable branded goods are paid cash on delivery (or digital wallet at the door), and perishable goods are pre-paid digitally within 2 hours of the award. Still open: the payment provider and whether holding perishable pre-payments needs a license.
- Campaigns below target (decided): merge nearby zones only within 3 km and only if the added delivery stays under 30% of buyer savings. Otherwise extend by 24 hours or cancel with zero charge. See the Delivery Model, section 8.
- Delivery cost is split by unit in household pools and priced by weight tier in micro-entrepreneur pools (decided).
- Quotations are sealed: wholesalers do not see each other's prices, but see their live rank. The system auto-awards the winning bid, scored 70% price, 20% reliability, and 10% distance (decided).
- Delivery: orders go to the household's door, brought by delivery staff who are paid from the delivery charge. Households pay a delivery charge plus a minimal platform fee per order (decided). Community collection points are dropped: delivery goes directly from the wholesaler to the household's door (decided).
- Retail reference price comes from timestamped DAM and TCB daily market reports (decided). Each figure records its source and date.
- The vulnerability question is optional, shown only after a household's first completed delivery, and stored unlinked from user records (decided). Data stays with Shulobh, protected by encryption, access limits, and aggregate-only reporting.
- Pilot products are decided (factory-sealed branded units such as cooking oil, rice or atta packs, and spice packets). Which wholesalers and which pilot areas launch first is still open.
 
