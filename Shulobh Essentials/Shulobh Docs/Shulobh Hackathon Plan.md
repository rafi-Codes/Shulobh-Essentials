# Shulobh Hackathon Plan

Draft 1 | Demo build only. All households, wholesalers, and prices in the demo are invented.

This plan assumes Shulobh is being built for a hackathon or similar competition. The name, deadline, and rules are not known yet, so see Open Questions.

## 1. Goal and Pitch

The goal is a working end-to-end demo of Shulobh's core idea in about five minutes: neighbors pool their small orders, wholesalers compete to supply them, and every household pays a lower unit price and collects at a nearby point.

One-line pitch: **Shulobh turns many small households into one wholesale buyer, so essential food costs less for the families who need it most.**

The story that should set the project apart is its approach to SDG 2 (Zero Hunger, Target 2.1): it makes food more affordable through a commercially sustainable model rather than donations or subsidies, and it measures its impact with four clear numbers.

## 2. Ground Rules

- **Invented data only.** No real households, phone numbers, or wholesalers. Prices in the demo are illustrative and labeled that way on screen.
- **One flow done well.** Build the join, quote, award, and pickup flow completely before adding anything else.
- **Mock what judges will not test.** Payments, SMS, wholesaler verification, forecasting, and clustering can be simulated if we say so.
- **Freeze features early.** Stop adding features before the last 10% of the time and use it for polish and rehearsal.

## 3. Scope: Build, Mock, Skip

| Feature | Plan | Notes |
| --- | --- | --- |
| Household sign-up by phone number, delivery address entry | Build | OTP shown on screen instead of sent by SMS |
| Group purchase list and detail with live progress bar | Build | The first thing judges see |
| Join with quantity, cost breakdown (product, delivery share, platform fee) | Build | Shows the transparency principle |
| Admin button to simulate neighbors joining | Build | Makes the progress bar fill during the demo |
| Wholesaler portal with quotation submission | Build | Two or three seeded wholesalers |
| Awarding the lowest valid quotation | Build | Admin approves in one click |
| Order tracking and door delivery with a delivery code | Build | Short code, the delivery person confirms handover |
| Impact dashboard with the four SDG 2 measures | Build | Computed from the demo data |
| Payments | Mock | A simulated bKash-style screen |
| SMS notifications | Mock | In-app notifications only |
| Wholesaler and delivery staff verification | Mock | A single admin approval screen or a slide |
| Demand forecasting | Mock | A chart from a simple baseline on seeded history |
| Geographic clustering | Mock | A map showing suggested new collection points from seeded pledges |
| Supplier subscriptions, gadgets and other product lines | Skip | Mention on the roadmap slide |

## 4. Demo Tech Stack (Free)

Free tiers change, so confirm current limits before relying on any of them.

| Layer | Choice | Notes |
| --- | --- | --- |
| Frontend | Next.js, run locally or on a free hosting tier | One app with household, collection point, wholesaler, and admin areas |
| Backend | FastAPI (Python) | Same language for the forecast and clustering demos |
| Database | PostgreSQL with PostGIS in Docker, or a free managed tier | Local is safest for the live demo |
| Maps | Leaflet with OpenStreetMap tiles | Free, no billing setup |
| Charts | Recharts | Impact and forecast charts |
| Live progress | Polling every 2 seconds | Simpler than WebSockets |
| Packaging | Docker Compose, one repository | One command starts everything |

Run the live demo on a laptop. Keep a free hosted copy only as a backup link.

## 5. Roles and Timeline

Team size and deadline are not set yet. Roles to assign:

- **Frontend:** household app, delivery staff app, wholesaler portal, impact dashboard.
- **Backend:** campaign lifecycle, pledges, quotations, fees, orders, impact metrics.
- **Data and AI:** seeded history, forecast chart, clustering map.
- **Design and pitch:** slides, demo script, seeded data, backup video.

Phases are shares of the total time available.

| Phase | Share of time | Goal | Done when |
| --- | --- | --- | --- |
| 1. Foundation | First 25% | Repository, Docker Compose, auth, database, seeded areas, products, and households | Everyone can run the app and log in as each role |
| 2. Core flow | Next 40% | Campaigns, pledges, fee preview, quotations, awarding, orders, delivery code | A campaign goes from open to delivered with the correct amounts |
| 3. Impact and AI | Next 20% | Impact dashboard, forecast chart, clustering map | Dashboard numbers match the seeded data |
| 4. Polish and rehearse | Last 15% | Bangla and English text, bug fixes, slides, backup video, five full run-throughs | The demo runs three times in a row without a hitch |

## 6. Demo Data

- 2 areas, 3 delivery staff, and about 40 fake households with fake addresses.
- 4 starter products, for example rice, lentils, cooking oil, and sugar, each with an illustrative retail price clearly marked as invented.
- 3 fake wholesalers with different prices and delivery dates, so the comparison is interesting.
- A seeded history of past campaigns, so the impact dashboard and forecast chart are not empty.
- A reset script that returns the database to this exact state in one command.

## 7. Demo Script (about 5 minutes)

1. **Problem (30 seconds):** a family buying 2 kg of rice pays more per kilo than a shop buying 500 kg, even though neighbors buy the same things.
2. **Household joins:** open the area's rice campaign, see the retail price and the expected price, pick 5 kg, and see the full cost breakdown with no hidden fees.
3. **Demand builds:** use the simulate neighbors button and watch the progress bar fill.
4. **Wholesalers compete:** the deadline passes, three quotations appear, and the lowest valid one is awarded.
5. **Final price:** the household sees its saving against the retail price and the delivery share.
6. **Door delivery: the delivery person collects the goods from the wholesaler, brings them to the household's door, and the household gives its delivery code to confirm** handover.
7. **Impact:** the dashboard shows price reduction, household savings, participation of vulnerable households (aggregated), and volume.
8. **Vision (30 seconds):** the forecast chart and the clustering map, then the business model.

## 8. Pitch Outline

1. Problem: small buyers pay more per unit.
2. Solution in one sentence.
3. Live demo.
4. Business model: commission from wholesalers, a minimal fee and shared delivery cost for households, and optional supplier subscriptions later.
5. SDG 2 alignment and how impact is measured.
6. Asset-light design: goods go directly from the wholesaler to each household's door, with no warehouses or delivery fleet of our own.
7. Roadmap: more areas, gadgets and other products, supplier insights.
8. Team and what we need next.

Have short answers ready for the likely questions: what if a campaign does not fill, how are wholesalers trusted, how do households pay, and who runs a collection point. The backend spec's open questions list these.

## 9. Risks and Fallbacks

| Risk | Fallback |
| --- | --- |
| Progress bar does not move in the live demo | The simulate neighbors button, plus a recorded video |
| Judges ask about real payments | Show the payment decision options and the plan to use a licensed gateway |
| Judges ask what happens if the target is not reached | Have the failure rule decided and on a slide (refund, extend, or partial buy) |
| No reliable Wi-Fi | Everything runs locally in Docker |
| Running out of time | Cut the clustering map, then the forecast chart, then extra polish |
| Live demo crashes | Pre-recorded video and screenshots ready to play |

## 10. Submission Checklist

- Repository with a README that explains how to run the demo.
- A seed and reset script, tested on a clean machine.
- Slide deck and a backup demo video.
- Backup screenshots of every demo step.
- A free hosted link, if the rules ask for one.
- A note on the first slide or in the README that all data is invented.

## 
