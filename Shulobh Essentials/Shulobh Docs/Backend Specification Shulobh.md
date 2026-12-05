# Backend Specification: Shulobh

Version 1.0 | Scope: API, services, and AI components for the web MVP. Database tables are covered in a separate document if needed.

This spec is based on the Shulobh project details document. Anything not stated there is marked as an assumption or listed under Open Questions.

## 1. Purpose and Goals

The backend turns many small household orders into one wholesale purchase and keeps every step fair and traceable. It must:

- Collect pledges from households by delivery area, and close each group purchase at its deadline or target.
- Run a quotation process in which only verified wholesalers compete to supply the pooled demand.
- Calculate what each household pays, including its share of delivery and a minimal platform fee, and show it before commitment.
- Track each order from pledge to door delivery, with handover confirmed by the household's delivery code.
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
| Background jobs | Celery (Redis broker) | Deadlines, notifications, forecasting, payouts |
| Scheduler | Celery Beat | Closing campaigns, reminders, daily forecasts |
| Object storage | S3-compatible (MinIO, Cloudflare R2, or AWS S3) | Product photos, verification documents, problem photos |
| Payments | bKash, Nagad, or SSLCommerz via a licensed gateway | See section 9 |
| SMS | Local Bangladeshi gateway, with a fallback | OTP and order notifications in Bangla |
| ML | scikit-learn, statsmodels or Prophet, H3 or DBSCAN | Forecasting and clustering |
| Testing | pytest, httpx, Testcontainers | Unit, integration, API tests |
| Observability | Sentry, Prometheus, Grafana, structured logs | No personal data in logs |
| Delivery | Docker, GitHub Actions | One image for API and worker |

## 3. Architecture

Start as a modular monolith: one API service, one worker, PostgreSQL, Redis, and object storage. The modules below can be split into services later if needed.

- **API service:** REST endpoints, auth, validation, and permission checks.
- **Worker:** closes campaigns at deadlines, opens and closes quotation windows, sends notifications, runs forecasts, and processes payouts.
- **PostgreSQL with PostGIS:** system of record and geographic queries.
- **Redis:** OTP codes, rate limits, and the job queue.
- **External services:** SMS gateway, payment gateway, and optionally an email service.

## 4. Project Structure

```
/app
  /core            config, security, dependencies, errors, logging
  /modules
    /auth          phone OTP login, sessions
    /users         households, operators, wholesaler users
    /areas         division to ward hierarchy, delivery zones
    /delivery    delivery staff, routes, and zones
    /catalog       products, units, categories, retail reference prices
    /campaigns     group purchases and their lifecycle
    /pledges       household commitments
    /quotations    wholesaler quotes and awarding
    /orders        orders, fulfillment, delivery codes
    /payments      charges, refunds, payouts, commissions
    /fees          delivery split and platform fee
    /wholesalers   verification, performance, subscriptions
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

- Households and operators sign in with a mobile number and an OTP. Wholesalers and admins use a password plus an OTP.
- OTPs are random, hashed, short-lived, attempt-limited, and rate-limited per number and per IP to prevent SMS abuse and cost.
- Sessions are server-issued, stored in an HttpOnly, Secure cookie, and revocable. Shared devices used by delivery staff get a short inactivity timeout.
- Roles: `household`, `delivery_staff`, `wholesaler`, `admin`. Each endpoint declares its role and any resource check, such as delivery staff seeing only their assigned deliveries.

## 6. Campaign Lifecycle

A campaign is one group purchase of one product in one area or set of delivery zones. It moves through these states:

1. **Draft:** created by an admin, or suggested by demand signals.
2. **Collecting:** households pledge quantities. Open until the deadline or until the maximum quantity is reached.
3. **Closed:** pledging stops. If the minimum quantity was not reached, the campaign moves to **Failed** and follows the failure rule (see Open Questions).
4. **Quoting:** verified wholesalers submit quotations for the pooled quantity within a fixed window.
5. **Awarded:** one quotation is chosen, and the final unit price and delivery cost are fixed.
6. **Confirmed:** payments are captured according to the payment decision (section 9).
7. **In transit:** delivery staff pick up the goods from the wholesaler and carry them directly to the households' doors.
8. **Out for delivery: each household receives its order at the door and confirms it with a delivery cod**e.
9. **Completed:** orders are delivered, commission is computed, and payouts are scheduled.
10. **Cancelled or Failed:** refunds issued where needed.

State changes go through one function that validates the transition, writes an audit entry, and triggers notifications. Invalid transitions are rejected. This is the most important part of the backend to test.

## 7. Pricing, Fees, and Commission

- **Product price:** the awarded quotation's unit price times the household's quantity.
- **Delivery share:** the quotation's delivery cost, divided among the households that placed orders in that campaign. The split is by quantity, so a household buying more pays more (decided). Delivery staff are paid from this charge.
- **Platform fee:** a minimal fixed or percentage fee per order, set by admin and kept low.
- **Wholesaler commission:** a percentage of the completed sale value, charged to the wholesaler, and kept as low as possible.
- Every figure is stored with the inputs that produced it. The household sees the full breakdown before confirming, and the amounts never change after confirmation, except through an audited admin correction.
- Use integer amounts (paisa) for money and a single rounding rule. Test the fee calculations with property tests so that the shares always add up to the total.

## 8. Quotation Process

- Only wholesalers with `verified` status can quote. Verification checks business registration, trade license, tax identification, address, and references through an admin review.
- A quotation contains: unit price, minimum and maximum quantity, delivery date and cost, quotation validity, and quality or brand notes.
- Rules the backend enforces: the quotation window is open, the quantity range fits the pooled demand, the validity covers the delivery date, and the wholesaler has no active penalty.
- **Awarding:** the best value for money wins, scored on total cost to households, delivery time, and the wholesaler's performance score (decided). An admin can review before the award takes effect during the MVP.
- Quotations are sealed. Wholesalers see only broad bands of how their price compares (for example, among the cheaper, middle, or costlier quotes), never exact counts or other wholesalers' prices (decided).
- The wholesaler's performance score uses on-time delivery, quantity accuracy, and quality complaints, and feeds future awards.

## 9. Payments

The backend supports two modes so the final decision can be made without a rewrite: **pay at pledge** and **pay at confirmation or pickup**.

- Use a licensed payment gateway for bKash, Nagad, cards, or bank payments. Do not hold customer funds directly.
- Check with a Bangladeshi lawyer and the gateway whether holding funds between pledge and delivery requires specific licenses or approvals.
- Every payment call uses an idempotency key, and gateway webhooks are verified and processed once.
- Refunds are automatic when a campaign fails or is cancelled, and manual through admin for disputes.
- Commission is computed when a campaign completes and shown on the wholesaler's statement. Payouts to wholesalers happen after the households confirm delivery.
- Cash at pickup, if allowed, is recorded by the operator and reconciled by admin.

## 10. Geography and Clustering

- **Areas:** a hierarchy from division down to ward or village, stored with PostGIS boundaries.
- **Delivery zones: each zone has a delivery staff roster, delivery windows, and a daily capacity**.
- **Household location:** door delivery needs a delivery address. Keep it separate from other data, show it only to the assigned delivery person, and use only the area or a coarse grid cell, never the exact address, for analytics and clustering.
- **Clustering:** the clustering module groups pledges and pledge intent into nearby cells (H3 hexagons or DBSCAN) to suggest where a new campaign or delivery zone would reach enough households. It outputs suggestions for admins. It does not auto-create anything.
- **Delivery planning:** campaigns that share an area can be batched so delivery staff serve several households per trip, and a below-target campaign can be merged with a nearby region.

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
| Campaigns | `GET /campaigns?area=`, `GET /campaigns/{id}`, `POST /campaigns` (admin) |
| Pledges | `POST /campaigns/{id}/pledges`, `PATCH /pledges/{id}`, `DELETE /pledges/{id}` |
| Cost preview | `POST /campaigns/{id}/quote-preview` |
| Orders | `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/problem` |
| Payments | `POST /orders/{id}/pay`, `POST /payments/webhook/{gateway}` |
| Quotations | `GET /wholesaler/campaigns`, `POST /campaigns/{id}/quotations`, `PATCH /quotations/{id}` |
| Fulfillment | `POST /orders/{id}/dispatch`, `POST /``deliveries/pickup, POST /deliveries/{id}/confirm` |
| Deliveries | `GET /``deliveries/today, POST /deliveries/{id}/failed` |
| Admin | `GET /admin/verifications`, `POST /admin/verifications/{id}/approve`, `POST /admin/campaigns/{id}/award` |
| Suggestions | `POST /product-requests` |
| Impact | `GET /impact/summary`, `GET /admin/impact` |
| Forecasts | `GET /admin/forecasts`, `GET /wholesaler/insights` (subscription) |

Conventions: cursor pagination, a consistent error format (`code`, `message`, `details`), idempotency keys on pledge and payment creation, and explicit response schemas so internal fields never leak.

## 13. Trust, Fraud, and Quality

- **Pledge abuse:** limit pledge size per household, require payment or a deposit for large pledges, and track no-shows. Repeat no-shows lose pledging privileges until reviewed.
- **Wholesaler default or quality failure:** performance score, optional performance deposit, penalties, and suspension. Complaints with photos feed the score.
- **Handover safety:** each order has a delivery code. The delivery person confirms the exact quantity and the household confirms receipt with the code.
- **Pickup integrity: delivery staff check the quantities they take from the wholesaler against the dispatch note, and shortages create automatic problem reports. Delivery staff are verified and rated**.
- **Duplicate accounts:** one phone number per household account, and rate limits on account creation.

## 14. Impact Metrics (SDG 2)

The four measures from the project details are computed by the impact module from stored data, with every formula documented:

1. **Per-unit price reduction:** the retail reference price minus the final Shulobh unit price, in taka and as a percentage.
2. **Household savings:** the sum of the price reduction times quantity, minus the delivery share and the platform fee, so savings are not overstated.
3. **Participation of financially vulnerable households:** counted only from voluntary, consented declarations and reported in aggregate. Never expose individual declarations.
4. **Volume purchased affordably:** total quantity of essential food by product and period.

The retail reference price source (market survey, a government price series, or user-reported prices) is an open decision, and the metric must show its source and date.

## 15. Privacy and Security

- The Personal Data Protection Ordinance 2025 applies to personal data such as phone numbers and locations. Collect the minimum, record consent, and provide data download and deletion. Confirm obligations with a Bangladeshi lawyer.
- Voluntary questions that could reveal financial vulnerability are treated as sensitive: separate consent, encrypted storage, aggregate-only reporting, and access limited to a few admin roles.
- TLS everywhere, encryption at rest, secrets in a secrets manager, least-privilege database roles, and rate limiting on OTP, login, pledge, and payment endpoints.
- Parameterized queries only, input validation with Pydantic, and dependency scanning in CI.
- Append-only audit log for state changes, price awards, refunds, and admin actions.
- Data location: decide whether to host in Bangladesh. The guidance in the Vytal specs suggests hosting inside the country, but Shulobh holds less sensitive data, so this is an open decision.

## 16. Notifications

- Bangla-first SMS and in-app templates for: OTP, pledge confirmed, campaign filled, quotation chosen with final price, payment due, order dispatched, out for delivery, delivery attempt failed, delivered, and refund issued.
- Preferences let users choose SMS or in-app only. Critical messages (payments and pickups) are always sent.
- Message costs are tracked per campaign so SMS spend does not erode the savings.

## 17. Error Handling and Observability

- Consistent error format that never exposes stack traces. Retries with backoff and circuit breakers around the SMS and payment gateways.
- Failed jobs go to a dead-letter queue with alerts.
- Metrics: campaigns by state, fill rate, quotes per campaign, price reduction achieved, on-time delivery, first-attempt delivery rate, SMS delivery rate, and payment failures.
- Logs carry request IDs and no phone numbers or addresses.

## 18. Testing Strategy

- **State machine tests** for every valid and invalid campaign transition.
- **Fee tests:** property-based tests that delivery shares sum exactly to the delivery cost, and that money never goes negative or loses a paisa.
- **Concurrency tests:** many households pledging at the deadline, and the maximum quantity being reached mid-request.
- **Payment tests:** idempotent charges, webhook replays, and refunds.
- **Permission tests:** delivery staff see only their assigned deliveries, and wholesalers see only their own quotations.
- **Forecast tests:** compare against baselines on held-out history.
- **Load tests** on campaign list and pledge endpoints before launch.

## 19. Deployment

- Docker images built in GitHub Actions, with development, staging, and production environments.
- Start with a single VPS or container host, managed PostgreSQL with PostGIS, and Redis. Add scale only when needed.
- Zero-downtime deploys with backward-compatible migrations, encrypted backups, and tested restores.
- Free tiers are fine for demos with fake data.

## 20. Build Order

1. Skeleton, config, database with PostGIS, CI, and phone OTP auth.
2. Areas, delivery zones, and the product catalog.
3. Campaigns, pledges, and the lifecycle state machine with notifications.
4. Fee calculation and the cost preview.
5. Wholesaler verification and the quotation and awarding flow.
6. Orders, fulfillment, delivery codes, and door delivery.
7. Payments, refunds, and commission statements.
8. Impact metrics and the admin dashboard data.
9. Clustering suggestions and demand forecasting.
10. Hardening: rate limits, load tests, security review, and observability.
11. Later: supplier subscriptions, new product categories such as gadgets, and mobile apps.

## 21. Open Questions

- Payment (decided in part): the platform collects payment from every order first and releases it to the chosen wholesaler afterward. Still open: payment methods, exact timing, and whether collecting and passing on customer money needs a license.
- Campaigns below target: the platform looks for the nearest region with a similar order and merges the two, which may raise delivery charges slightly. Still to choose: raise delivery for the affected orders, or keep normal delivery and have Shulobh absorb the difference or pick a closer wholesaler to cut it. Also open: what happens when no nearby region exists.
- Delivery cost is split by quantity (decided).
- Quotations are sealed: wholesalers do not see each other's prices, but get an overview of how their price compares (for example, cheaper or costlier than a number of others). The wholesaler with the best value for money wins the orders, judged on more than price alone (decided).
- Delivery: orders go to the household's door, brought by delivery staff who are paid from the delivery charge. Households pay a delivery charge plus a minimal platform fee per order (decided). Community collection points are dropped: delivery goes directly from the wholesaler to the household's door (decided).
- Retail reference price comes from checking news reports and current market prices (decided). Each figure records its source and date.
- The vulnerability question is optional and answered only by choice (decided). Data stays with Shulobh, protected by encryption, access limits, and aggregate-only reporting.
- Which wholesalers and which first products and areas launch the pilot? (decided accordingly)
