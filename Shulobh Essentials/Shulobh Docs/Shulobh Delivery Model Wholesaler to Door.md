# Shulobh Delivery Model: Wholesaler to Door
 
Version 2.0 | This document is the reference for how goods move in Shulobh. Where it differs from earlier drafts, this document wins.
 
## 1. The Decision
 
**Every order is delivered directly from the wholesaler to the buyer's door.** Delivery staff pick up the factory-sealed goods from the wholesaler and carry them to each household or micro-entrepreneur. There are no community collection points, no hubs, no Shulobh warehouses, and no Shulobh-owned delivery fleet.
 
This follows the asset-light idea in the project details: Shulobh uses existing wholesale supply and pays delivery staff from the delivery charge, instead of building its own infrastructure.
 
## 2. What Changed from the Earlier Drafts
 
| Topic | Earlier drafts | Now |
| --- | --- | --- |
| Where households receive goods | Designated community collection points | At their own door |
| Handover | Pickup code and QR at the collection point | Delivery code given to the delivery person at the door |
| Collection point operators | A role in the app | Removed. Replaced by delivery staff |
| Household address | Area and nearest collection point only | A delivery address is required, with strict privacy rules |
| Who is paid for the last mile | Possibly collection point operators | Delivery staff, paid from the delivery charge |
| Delivery cost split | Open question | By unit in household pools, by weight tier in micro-entrepreneur pools (decided) |
| Who buys | Households only | Household pools and separate micro-entrepreneur (B2B) pools |
| Payment timing | Payment secured through a licensed provider before dispatch | Cash on delivery for non-perishable branded goods, 2-hour digital pre-payment for perishables |
| Price protection | A single quotation window | Max Ceiling Price, 24 to 36 hour pledge window, 4-hour sealed bidding, 12-hour binding bids |
| Awarding | Best value, reviewed by an admin | Auto-awarded: 70% price, 20% reliability, 10% distance |
 
The frontend spec, backend spec, and hackathon plan have been updated to match.
 
## 3. End-to-End Flow
 
1. **Buyers pledge.** They choose a quantity within their pool's cap and a delivery address, and see the full cost (Max Ceiling Price, delivery share, platform fee) before confirming. The pledge window is 24 to 36 hours for household pools and 48 hours for B2B pools. The first 100% of the MOQ is Confirmed, and pledges up to 110% join a waitlist with a queue rank.
2. **The Lock-In Cutoff.** Cancellations lock once the pool reaches 90% of the MOQ or enters the final 4 hours. The waitlist automatically fills any earlier dropouts. At the deadline, if the campaign is below target, section 8 applies.
3. **Wholesalers bid.** Verified wholesalers carrying the exact brand and SKU submit sealed bids at or below the ceiling price within 4 hours. They see only their live rank for their own bid.
4. **Shulobh awards the order** automatically within 2 hours, scoring 70% price, 20% wholesaler reliability, and 10% distance. The winning bid is binding for 12 hours, and the winning wholesaler is asked whether it can also fulfill the 10% waitlist buffer at the same price. If the winning bid is lower than the ceiling, every buyer gets the lower price. If every bid is above the ceiling, buyers get a one-tap prompt to accept the revised price or opt out.
5. **Payment is settled by goods type** (section 9). Non-perishable branded goods confirm immediately as cash on delivery. Perishable goods are pre-paid digitally within 2 hours, and unpaid orders release to the waitlist.
6. **The wholesaler prepares the order** and a dispatch note that lists the units for each buyer.
7. **Delivery staff pick up** at the wholesaler the next morning (12 to 24 hours after award), check the quantities against the dispatch note, verify that factory seals are intact and expiry dates are valid, and confirm the pickup in the app.
8. **Delivery staff deliver** to each buyer's door on a planned route.
9. **The buyer confirms** by inspecting the sealed package, paying cash on delivery if due, and giving its 4-digit delivery code. The order is marked delivered with the quantity.
10. **Money is released:** the wholesaler is paid (minus commission) after delivery is confirmed and cash is reconciled, and delivery staff are paid their delivery fees.
 
## 4. Who Does What
 
| Party | Responsibility |
| --- | --- |
| Household | Pledges within the household unit cap, pays cash on delivery (or pre-pays perishables), provides an address, receives the order, confirms with the delivery code |
| Micro-entrepreneur | Buys in B2B pools, can start a B2B pool by committing at least 20% of the supplier MOQ, and pays weight-based commercial delivery |
| Wholesaler | Keeps a reliability deposit, bids in the 4-hour sealed round, prepares the order with a dispatch note listing the units for each buyer, and hands the factory-sealed stock to delivery staff |
| Delivery staff | Pick up from the wholesaler, check quantities, seals and expiry dates, deliver to doors, collect cash on delivery where due, collect the delivery code, report problems |
| Shulobh | Pools demand, enforces unit caps and the waitlist, runs the sealed bidding and auto-award, assigns delivery staff and routes, handles perishable pre-payments through a licensed provider, resolves disputes |
 
## 5. Delivery Staff
 
- **Who they are:** independent riders or delivery workers, verified by Shulobh (identity check and references) before they receive work.
- **How they are paid:** from the delivery charge that households pay, not from the platform fee. Pay is a base fee per stop plus a small supplement for stops in farther distance bands (decided), so far-away deliveries are not refused. A failed attempt is still paid. The exact amounts are still to be set from local delivery rates.
- **What they use:** the delivery staff app on a basic phone, showing the pickup checklist, the route, each address and phone number, the cash on delivery amount, and a field for the delivery code.
- **Quality:** ratings from households, on-time rate, first-attempt delivery rate, and complaints. Repeated problems lead to review or removal.
 
## 6. Delivery Charge and Fees
 
- **Delivery charge:** the total delivery cost of a campaign is split among its buyers. In household pools the split is **by unit**, so a household buying more pays more. In micro-entrepreneur pools delivery is priced by weight tier (commercial weight-based fees), so heavy commercial orders never raise household fees.
- **Platform fee:** a minimal fee per order, kept low.
- **Wholesaler commission:** the main revenue, charged as a percentage of the completed sale value, kept as low as possible.
- Every household sees the full breakdown before confirming, and the amounts do not change afterward.
 
**Worked example, household pool (illustrative numbers only):**
 
| Household | Units | Share of total | Delivery share |
| --- | --- | --- | --- |
| A | 1 unit | 5% | 15 taka |
| B | 2 units | 10% | 30 taka |
| C | 2 units | 10% | 30 taka |
| D | 1 unit | 5% | 15 taka |
| 14 other households | 14 units | 70% | 210 taka |
| **Total** | **20 units** | **100%** | **300 taka** |
 
Here the route costs 300 taka, so each household pays 15 taka per unit of delivery. The shares always add up exactly to the total.
 
**Why the pools are separate:** if a neighborhood shop took 15 of the 20 oil jars (about 70 kg), the trip would need a commercial pickup van (about 1,200 taka) instead of a bike, and the household delivery share would rise from 15 to 60 taka per unit. The shop would also use up the pool's MOQ and distort the SDG impact numbers. Household pools therefore have strict per-address and per-device unit caps (for example, 2 units per SKU), and shops buy in separate B2B pools.
 
**Price example:** buyers pledge against a Max Ceiling Price, for example "pay at most 860 taka, retail is 925 taka". If the winning bid is 845 taka, every buyer pays 845 taka.
 
## 7. Pickup, Handover, and Proof
 
- **No packing or labeling:** the pilot sells only factory-sealed branded units (bottles, packets, 5 kg or 10 kg packs, and B2B cartons), so the delivery person counts the units against the buyer's order list and hands them over (decided). There is no weighing or bulk repackaging. If loose bulk goods are added later, the wholesaler packs each buyer's portion and includes the cost in the quoted unit price, so it counts in the award score.
- **Pickup check:** delivery staff compare what they receive with the dispatch note and verify that factory seals are intact and expiry dates are valid. Any shortage or defect is recorded in the app and creates a problem report at once.
- **Door handover:** the buyer inspects the sealed package first, pays cash on delivery if due, and reads out its 4-digit delivery code. The delivery person enters it and the app marks the order delivered. Sharing the code confirms that the factory-sealed package was received intact and the expiry date was verified. This protects both sides: the buyer cannot be marked as served without receiving the goods, and the delivery person has proof. If the recipient is away, an authorized neighbor or building guard can hand over the code on the buyer's behalf.
- **Failed delivery:** if no one is home, the delivery person records the attempt, the buyer is notified by SMS, and the next attempt is scheduled. Up to 3 attempts are allowed (decided). Delivery staff are paid for each attempt (decided). For dry goods, a second attempt carries a re-delivery fee paid by the buyer, and pre-paid perishables carry no cash loss risk. After the third failed attempt, the order is cancelled, and a buyer who pre-paid is refunded minus a small penalty (amount still to be set). The goods go back to the wholesaler or into a later campaign (proposed). Suggested safeguards for a financially vulnerable audience: free rescheduling in advance, no penalty for emergencies the buyer reports, and a penalty capped at the cost of one delivery share.
- **Problems at the door:** a broken factory seal, an expired date, a wrong SKU, or a short quantity can be reported with a photo before the code is given.
- **Perishable goods:** items that can rot are pre-paid in full digitally within 2 hours of the bid award, before dispatch, and unpaid orders release to the waitlist buffer (decided). Non-perishable branded goods are paid cash on delivery.
 
## 8. Campaigns Below Target
 
These rules are agreed. The numbers are starting values to tune with pilot data.
 
1. **Merge with a nearby zone** that has a similar open campaign for the same product, only within a 3 km radius and only if the added delivery stays under 30% of buyer savings.
2. **Split delivery across the whole merged pool,** not only across the buyers of the smaller zone, using the same unit-based rule. This avoids singling out some households.
3. **Keep the ceiling:** the merged campaign keeps its Max Ceiling Price. If every bid is above the ceiling, orders do not auto-confirm and buyers get a one-tap prompt to accept the revised price or opt out.
4. **Otherwise extend once** by 24 hours and notify buyers.
5. **Cancel if it still fails:** if there is no zone to merge with, or the total is still below the wholesaler's minimum, the campaign is cancelled with zero charge, and buyers can carry their pledge into the next campaign.
 
## 9. Payments
 
- **Non-perishable branded goods:** cash on delivery (or digital wallet at the doorstep) after the buyer verifies the factory seal and shares the 4-digit delivery code. There is no upfront payment, so no customer funds are held. Delivery staff record the cash collected in the app, and admin reconciles it before the wholesaler is paid.
- **Perishable goods:** full digital pre-payment within 2 hours of the bid award, before dispatch.
- Under Bangladesh's Payment and Settlement Systems Act 2024, running a payment service without a Bangladesh Bank license is not allowed, and legal guidance for online businesses says to collect payments only through a licensed bank, payment operator, payment service provider, or mobile financial service. Pre-payments for goods not yet in stock may also need an approved escrow arrangement.
- **Proposed flow for pre-payments:** buyers pay through a licensed gateway (bKash, Nagad, SSLCommerz, card, or bank), the money is held by the provider, and it is released to the wholesaler and to delivery staff after delivery is confirmed. Shulobh's platform fee and commission are settled through the same provider.
- **Decision deferred:** the choice of payment provider and approvals will be made later (decided). It must be settled before any real pre-payment is taken, including in a pilot. The hackathon demo uses a mock payment screen.
- Cash on delivery adds cash handling and reconciliation risk for delivery staff, so each collection is recorded in the app and reconciled by admin.
 
## 10. Address Privacy
 
- Collect the delivery address only to deliver the order.
- Keep the full address masked until a rider is assigned, then show the full address and phone number only to the assigned delivery person, and only while the order is active.
- Hide the address from delivery staff after delivery, and keep it out of logs, analytics, and error reports.
- Use only the area, or a coarse grid cell, for clustering and forecasting.
- Normalized addresses and GPS pins, and a device identifier, are used only to enforce household unit caps, and are kept out of logs, analytics, and error reports.
- Be accurate in the privacy notice: describe the protections (encryption, access limits, aggregate-only reporting) rather than promising that a leak is impossible.
 
## 11. Metrics to Track
 
- First-attempt delivery rate and on-time rate.
- Delivery cost per unit and per order.
- Shortage and damage rate at pickup and at the door.
- Campaign fill rate, waitlist promotion rate, merge rate, and cancellation rate.
- Perishable payment completion within 2 hours, and cash on delivery reconciliation accuracy.
- Household savings versus the retail reference price (from timestamped DAM and TCB daily market reports, with source and date).
 
## 12. Open Questions
 
- Delivery staff pay is a base fee per stop plus a distance-band supplement (decided). Still open: the actual taka amounts and band sizes, to be set from local delivery rates.
- Packing: none in the pilot, since only pre-packaged goods are sold (decided).
- Failed deliveries: up to 3 attempts, delivery staff are paid for each, dry goods carry a re-delivery fee for a second attempt, and a buyer who pre-paid pays a penalty after the final failed attempt (decided). Still open: the re-delivery fee and the penalty amount.
- Are delivery staff employees, independent contractors, or partners from an existing delivery service? (we will choose accordingly)
- Below-target limits: a 3 km merge radius, added delivery under 30% of buyer savings, and a 24-hour extension (decided as starting values to tune with pilot data).
- Payment providers and approvals: decision deferred until after the pilot scales (decided), but needed before any real perishable pre-payment.
- Pilot products: factory-sealed branded units such as cooking oil, rice or atta packs, and spice packets (decided). Pilot areas are still to be chosen.
 
