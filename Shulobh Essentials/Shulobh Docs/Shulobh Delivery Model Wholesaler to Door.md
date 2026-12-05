# Shulobh Delivery Model: Wholesaler to Door

Version 1.0 | This document is the reference for how goods move in Shulobh. Where it differs from earlier drafts, this document wins.

## 1. The Decision

**Every order is delivered directly from the wholesaler to the household's door.** Delivery staff pick up the goods from the wholesaler and carry them to each household. There are no community collection points, no hubs, no Shulobh warehouses, and no Shulobh-owned delivery fleet.

This follows the asset-light idea in the project details: Shulobh uses existing wholesale supply and pays delivery staff from the delivery charge, instead of building its own infrastructure.

## 2. What Changed from the Earlier Drafts

| Topic | Earlier drafts | Now |
| --- | --- | --- |
| Where households receive goods | Designated community collection points | At their own door |
| Handover | Pickup code and QR at the collection point | Delivery code given to the delivery person at the door |
| Collection point operators | A role in the app | Removed. Replaced by delivery staff |
| Household address | Area and nearest collection point only | A delivery address is required, with strict privacy rules |
| Who is paid for the last mile | Possibly collection point operators | Delivery staff, paid from the delivery charge |
| Delivery cost split | Open question | By quantity (decided) |

The frontend spec, backend spec, and hackathon plan have been updated to match.

## 3. End-to-End Flow

1. **Households pledge.** They enter a quantity and a delivery address, and see the full cost (product, delivery share, platform fee) before confirming.
2. **The campaign closes** at its deadline or target quantity. If it is below target, section 8 applies.
3. **Wholesalers quote.** Verified wholesalers submit sealed quotations for the pooled quantity. They see only a broad comparison band for their own price.
4. **Shulobh awards the order** to the wholesaler offering the best value for money, judged on total cost to households, delivery time, and past performance.
5. **Payment is secured** through a licensed payment provider (section 9) before the wholesaler is asked to dispatch.
6. **The wholesaler prepares the order** and a dispatch note that lists the units for each household.
7. **Delivery staff pick up** at the wholesaler, check the quantities against the dispatch note, and confirm the pickup in the app.
8. **Delivery staff deliver** to each household's door on a planned route.
9. **The household confirms** by giving its delivery code. The order is marked delivered with the quantity.
10. **Money is released:** the wholesaler is paid (minus commission), and delivery staff are paid their delivery fees.

## 4. Who Does What

| Party | Responsibility |
| --- | --- |
| Household | Pledges, pays, provides an address, receives the order, confirms with the delivery code |
| Wholesaler | Quotes, prepares the order with a dispatch note listing the units for each household, and hands it over to delivery staff |
| Delivery staff | Pick up from the wholesaler, check quantities, deliver to doors, collect the delivery code, report problems |
| Shulobh | Pools demand, runs the quotation process, assigns delivery staff and routes, holds payment through a licensed provider, resolves disputes |

## 5. Delivery Staff

- **Who they are:** independent riders or delivery workers, verified by Shulobh (identity check and references) before they receive work.
- **How they are paid:** from the delivery charge that households pay, not from the platform fee. Pay is a base fee per stop plus a small supplement for stops in farther distance bands (decided), so far-away deliveries are not refused. A failed attempt is still paid. The exact amounts are still to be set from local delivery rates.
- **What they use:** the delivery staff app on a basic phone, showing the pickup list, the route, each address and phone number, and a field for the delivery code.
- **Quality:** ratings from households, on-time rate, first-attempt delivery rate, and complaints. Repeated problems lead to review or removal.

## 6. Delivery Charge and Fees

- **Delivery charge:** the total delivery cost of a campaign is split among its households **by quantity**, so a household buying more pays more.
- **Platform fee:** a minimal fee per order, kept low.
- **Wholesaler commission:** the main revenue, charged as a percentage of the completed sale value, kept as low as possible.
- Every household sees the full breakdown before confirming, and the amounts do not change afterward.

**Worked example (illustrative numbers only):**

| Household | Quantity | Share of total | Delivery share |
| --- | --- | --- | --- |
| A | 5 kg | 10% | 50 taka |
| B | 10 kg | 20% | 100 taka |
| C | 15 kg | 30% | 150 taka |
| D | 20 kg | 40% | 200 taka |
| **Total** | **50 kg** | **100%** | **500 taka** |

Here the delivery cost is 500 taka, so each household pays 10 taka per kilo of delivery. The shares always add up exactly to the total.

## 7. Pickup, Handover, and Proof

- **No packing or labeling: the pilot sells only pre-packaged goods in standard units (bottles and packets), so the delivery person counts the units against the household's order list and hands them over (decided). If bulk goods such as loose rice are added later, the wholesaler packs each household's portion and includes the cost in the quoted unit price, so it counts in the best-value comparis**on.
- **Pickup check:** delivery staff compare what they receive with the dispatch note. Any shortage is recorded in the app and creates a problem report at once.
- **Door handover:** the household reads out its delivery code, the delivery person enters it, and the app marks the order delivered. This protects both sides: the household cannot be marked as served without receiving the goods, and the delivery person has proof.
- **Failed delivery:** if no one is home, the delivery person records the attempt, the household is notified by SMS, and the next attempt is scheduled. Up to 3 attempts are allowed (decided). Shulobh bears the cost of failed attempts and still pays delivery staff for each one (decided). After the third failed attempt, the order is cancelled and the household is refunded minus a small penalty (amount still to be set). The goods go back to the wholesaler or into a later campaign (proposed). Suggested safeguards for a financially vulnerable audience: free rescheduling in advance, no penalty for emergencies the household reports, and a penalty capped at the cost of one delivery share.
- **Problems at the door:** wrong item, damaged item, or short quantity can be reported with a photo before the code is given.
- **Perishable goods:** the pilot covers everyday packaged groceries such as cooking oil, chili powder, and similar basics (decided). Perishables need faster, cooler handling and are left for later.

## 8. Campaigns Below Target

These rules are agreed. The numbers are starting values to tune with pilot data.

1. **Extend once** by a short period (24 hours) and notify households.
2. **Merge with the nearest region** that has a similar open campaign for the same product, within about 5 km between area centers (a starting value to tune).
3. **Requote the merged volume.** The larger quantity usually earns a better price, and wholesalers can price the longer route.
4. **Split delivery by quantity across the whole merged pool,** not only across the households of the smaller region. This keeps the decided rule and avoids singling out some households.
5. **Show the new total** to every household in the merged campaign. If the total rises by more than a tolerance set by admin (starting value: 5%), households must reconfirm, and anyone who declines gets a full refund.
6. **Absorb a little, never a lot:** Shulobh may cover a small part of the extra delivery cost, up to a monthly cap (starting value: no more than 10% of that month's platform fee and commission income, and no more than 3% of a single campaign's value), only to keep a campaign alive.
7. **Cancel if it still fails:** if there is no region to merge with, or the total is still below the wholesaler's minimum, the campaign is cancelled with a full refund, and households can carry their pledge into the next campaign.

## 9. Payments and Delivery (Proposed)

- The platform wants to collect payments from all orders first and pay the wholesaler afterward.
- Under Bangladesh's Payment and Settlement Systems Act 2024, running a payment service without a Bangladesh Bank license is not allowed, and legal guidance for online businesses says to collect payments only through a licensed bank, payment operator, payment service provider, or mobile financial service. Advance payments for goods not yet in stock may also need an approved escrow arrangement.
- **Proposed flow:** households pay through a licensed gateway (bKash, Nagad, card, or bank), the money is held in escrow by the provider, and it is released to the wholesaler and to delivery staff after delivery is confirmed. Shulobh's platform fee and commission are settled through the same provider.
- **Decision deferred: the choice of payment provider and approvals will be made later (decided). It must be settled before any real payment is taken, including in a pilot. The hackathon demo uses a mock payment screen**.
- Cash on delivery is an alternative for the first pilot, but it adds cash handling and reconciliation risk for delivery staff.

## 10. Address Privacy

- Collect the delivery address only to deliver the order.
- Show the full address and phone number only to the assigned delivery person, and only while the order is active.
- Hide the address from delivery staff after delivery, and keep it out of logs, analytics, and error reports.
- Use only the area, or a coarse grid cell, for clustering and forecasting.
- Be accurate in the privacy notice: describe the protections (encryption, access limits, aggregate-only reporting) rather than promising that a leak is impossible.

## 11. Metrics to Track

- First-attempt delivery rate and on-time rate.
- Delivery cost per kilo and per order.
- Shortage and damage rate at pickup and at the door.
- Campaign fill rate, merge rate, and cancellation rate.
- Household savings versus the retail reference price (from news and current market prices, with source and date).

## 12. Open Questions

- Delivery staff pay is a base fee per stop plus a distance-band supplement (decided). Still open: the actual taka amounts and band sizes, to be set from local delivery rates.
- Packing: none in the pilot, since only pre-packaged goods are sold (decided).
- Failed deliveries: up to 3 attempts, Shulobh bears the cost of failed attempts, and the household pays a penalty after the final failed attempt (decided). Still open: the penalty amount.
- Are delivery staff employees, independent contractors, or partners from an existing delivery service? (we will choose accordingly)
- Below-target limits: about 5 km merge distance, 5% price-rise tolerance, and an absorb cap of 10% of monthly platform income and 3% of a campaign's value (decided as starting values to tune with pilot data).
- Payment providers and approvals: decision deferred until after the pilot scales (decided), but needed before any real payment.
- Pilot products: everyday packaged groceries such as cooking oil, chili powder, and similar basics (decided). Pilot areas are still to be chosen.
