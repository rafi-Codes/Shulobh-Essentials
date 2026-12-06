# Shulobh Hackathon Plan
 
Draft 2 | Demo build only. All households, wholesalers, and prices in the demo are invented.
 
 
## 1. Goal and Pitch
 
The goal is a working end-to-end demo of Shulobh's core idea in about five minutes: neighbors pool their small orders against a maximum ceiling price, wholesalers compete in a sealed 4-hour round to supply them, and every household pays a lower unit price and receives the order at its door.
 
One-line pitch: **Shulobh turns many small households into one wholesale buyer, so essential food costs less for the families who need it most.**
 
The story that should set the project apart is its approach to SDG 2 (Zero Hunger, Target 2.1): it makes food more affordable through a commercially sustainable model rather than donations or subsidies, and it measures its impact with five clear numbers.
 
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
| Join with quantity, cost breakdown (Max Ceiling Price, delivery share, platform fee) | Build | Shows the transparency principle |
| Household pool unit caps and separate micro-entrepreneur (B2B) pools | Build | Shows how shopkeeper hoarding is prevented |
| 110% waitlist buffer and Lock-In Cutoff | Build | Waitlist auto-promotion on a cancellation |
| Admin button to simulate neighbors joining | Build | Makes the progress bar fill during the demo |
| Wholesaler portal with 4-hour sealed bidding and live rank | Build | Two or three seeded wholesalers |
| Auto-awarding the best-scored valid bid | Build | Scored 70% price, 20% reliability, 10% distance |
| Order tracking and door delivery with a delivery code | Build | 4-digit code, the delivery person confirms handover, cash on delivery recorded for dry goods |
| Impact dashboard with the five impact measures | Build | Computed from the demo data |
| Perishable pre-payment (2-hour window) | Mock | A simulated bKash-style screen |
| DAM and TCB retail reference prices | Mock | Seeded, dated figures on each product card |
| SMS notifications | Mock | In-app notifications only |
| Wholesaler and delivery staff verification | Mock | A single admin approval screen or a slide |
| Demand forecasting | Mock | A chart from a simple baseline on seeded history |
| Geographic clustering | Mock | A map showing suggested new delivery zones from seeded pledges |
| Supplier subscriptions, gadgets and other product lines | Skip | Mention on the roadmap slide |
 
## 4. Demo Tech Stack (Free)
 
Free tiers change, so confirm current limits before relying on any of them.
 
| Layer | Choice | Notes |
| --- | --- | --- |
| Frontend | Next.js, run locally or on a free hosting tier | One app with buyer (household and micro-entrepreneur), delivery staff, wholesaler, and admin areas |
| Backend | FastAPI (Python) | Same language for the forecast and clustering demos |
| Database | PostgreSQL with PostGIS in Docker, or a free managed tier | Local is safest for the live demo |
| Maps | Leaflet with OpenStreetMap tiles | Free, no billing setup |
| Charts | Recharts | Impact and forecast charts |
| Live progress | Polling every 2 seconds | Simpler than WebSockets |
| Packaging | Docker Compose, one repository | One command starts everything |
 
Run the live demo on a laptop. Keep a free hosted copy only as a backup link.
 
## 5. Roles and Timeline
 
Three-person team. Roles:
 
- **Frontend:** household app, delivery staff app, wholesaler portal, impact dashboard.
- **Backend:** campaign lifecycle, pledges with caps and waitlist, sealed bidding and auto-award, fees and the ceiling price rule, orders, impact metrics.
- **Data and AI:** seeded history, forecast chart, clustering map.
- **Design and pitch:** slides, demo script, seeded data, backup video.
 
Phases are shares of the total time available.
 
| Phase | Share of time | Goal | Done when |
| --- | --- | --- | --- |
| 1. Foundation | First 25% | Repository, Docker Compose, auth, database, seeded areas, products, and households | Everyone can run the app and log in as each role |
| 2. Core flow | Next 40% | Campaigns, pledges with waitlist, fee preview, sealed bidding, auto-awarding, orders, delivery code | A campaign goes from open to delivered with the correct amounts |
| 3. Impact and AI | Next 20% | Impact dashboard, forecast chart, clustering map | Dashboard numbers match the seeded data |
| 4. Polish and rehearse | Last 15% | Bangla and English text, bug fixes, slides, backup video, five full run-throughs | The demo runs three times in a row without a hitch |
 
## 6. Demo Data
 
- 2 areas, 3 delivery staff, and about 40 fake households with fake addresses.
- 4 starter factory-sealed products, for example a 5 L cooking oil bottle, a 5 kg rice pack, a spice packet, and one perishable item to show the pre-pay flow, each with an illustrative retail price clearly marked as invented, plus one B2B carton.
- 3 fake wholesalers with different prices and reliability scores, so the sealed bidding is interesting.
- A seeded history of past campaigns, so the impact dashboard and forecast chart are not empty.
- A reset script that returns the database to this exact state in one command.
 
## 7. Demo Script (about 5 minutes)
 
1. **Problem (30 seconds):** a family buying 2 kg of rice pays more per kilo than a shop buying 500 kg, even though neighbors buy the same things.
2. **Household joins:** open the area's household pool, see the verified retail price and the Max Ceiling Price, pick a quantity within the cap, and see the full cost breakdown with no hidden fees.
3. **Demand builds:** use the simulate neighbors button and watch the progress bar fill past 100% into the waitlist buffer. Cancel one pledge before the Lock-In Cutoff and watch the first waitlisted buyer get promoted.
4. **Wholesalers compete:** the pledges lock, three sealed bids arrive in the 4-hour round with only a live rank shown, and the system auto-awards the best score (70% price, 20% reliability, 10% distance).
5. **Final price:** the winning bid is below the ceiling, so every household pays the lower price, and sees its saving against the retail price and the delivery share.
6. **Door delivery:** the delivery person collects the sealed goods from the wholesaler, checks seals and expiry dates, brings them to the household's door, and the household inspects the package, pays cash on delivery, and gives its 4-digit delivery code to confirm handover.
7. **Impact:** the dashboard shows price reduction, household savings, participation of vulnerable households (aggregated), volume, and micro-entrepreneurs enabled.
8. **Vision (30 seconds):** the forecast chart and the clustering map, then the business model.
 
## 8. Pitch Outline
 
1. Problem: small buyers pay more per unit.
2. Solution in one sentence.
3. Live demo.
4. Business model: commission from wholesalers, a minimal fee and shared delivery cost for households and micro-entrepreneurs, and optional supplier subscriptions later.
5. SDG 2 alignment and how impact is measured.
6. Asset-light design: goods go directly from the wholesaler to each household's door, with no warehouses or delivery fleet of our own.
7. Roadmap: more areas, gadgets and other products, supplier insights.
8. Team and what we need next.
 
Have short answers ready for the likely questions: what if a campaign does not fill, how are wholesalers trusted, how do households pay, and how do you stop shopkeepers from hoarding household pools. The backend spec's open questions list these.
 
## 9. Risks and Fallbacks
 
| Risk | Fallback |
| --- | --- |
| Progress bar does not move in the live demo | The simulate neighbors button, plus a recorded video |
| Judges ask about real payments | Show cash on delivery for dry goods, 2-hour pre-payment for perishables, and the plan to use a licensed gateway |
| Judges ask what happens if the target is not reached | Show the below-target rules on a slide (merge within 3 km if added delivery stays under 30% of savings, otherwise extend 24 hours or cancel with zero charge) |
| Judges ask about price swings in staples | Show the Max Ceiling Price, 24 to 36 hour pledge window, 4-hour sealed bids, 12-hour binding bids, and the reliability deposit |
| Judges ask about shopkeepers hoarding household pools | Show the per-address and per-device unit caps and the separate B2B pools |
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
 
