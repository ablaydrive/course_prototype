# inDrive Intercity: Shared or Private, Shown Before You Accept: PRD

## Changelog (v2)

**Applied from review synthesis:**
- **MVP pivoted from a new seat marketplace to labelling existing Intercity orders.** The passenger chooses Private or Shared (with seat count) when she creates her Intercity order, and before accepting a driver she sees ride type, co-passenger count, pickup areas, verified driver and car, and the driver's trip record. The driver-posted seat marketplace (v1 CUJ #2) moves to P2, gated on legal. Director argued this; Engineer's "second marketplace" scope finding supports it. Senior PM's view (keep the marketplace, sharpen it) was weighed and not taken: the complaints in the evidence happen on today's Intercity orders with today's drivers (R4, R7, R9, R13, R16), and some users think adding passengers is how inDrive works (R1, R8), which is a labelling problem. The marketplace's supply persona rests on a 2017 Russian review (R2), Russian press (M22) and a driver who was fined for the activity (M13). R14, the one request for a driver-posts-route mode, is snippet-only and is kept as support for the P2 item.
- **Go/no-go gates added at the top of section 8**: Article 463 legal opinion, complaint baseline with a stop threshold, one week of interviews at Astana stands. All three reviewers; structure from Senior PM.
- **Payment model defined.** Passenger pays the driver directly, in cash, at the end of the trip. inDrive does not collect, hold or take commission on the fare. "Not charged" and "free cancellation" wording replaced with what the product controls: no cancellation penalty and no effect on her rating. Engineer top callout.
- **"The driver cannot add passengers" promise removed.** Replaced with what the product can show and do: it shows only passengers booked in the app, blocks a driver from offering more seats than his car has free, blocks private offers from drivers already carrying other in-app passengers on that trip, and gives the passenger a one-tap report if someone else gets in. Engineer and Director.
- **Co-passenger privacy tightened.** Co-passengers appear as first name, gender and a "Verified" badge, with pickup district only. No photos, no surnames, no exact addresses. Shown only to passengers who receive that driver's offer on that route, not to anyone searching. Engineer and Senior PM.
- **Multi-seat and whole-back-row booking promoted to P0** as a seat-count choice in the order form (R15). Director and Senior PM.
- **Pickup check with refusal flow cut** to a "Report a different car or driver" action into existing support, plus a no-penalty cancel. The dispute queue, geofence and rebooking are P1. Director. Driver reliability record (completed trips, cancellations) moved onto the P0 offer card because no-show evidence (R9, M3, M4, M5) is stronger than mismatch evidence (R7, M6). Director.
- **Section 3 rewritten**: time windows, same-order-type comparison, launch versus control routes, placeholder targets, a guardrail on private Intercity orders and driver earnings, baselines listed as open questions. Senior PM and Engineer. Metric 2 (pre-booking calls) dropped as unmeasurable. Engineer and Senior PM.
- **Evidence added**: R1 and R8 (users believe pooling is intended), R14 (route-sharing request, P2), R18 (Algeria per-seat post, open question), M11 (last-minute supply, P2 risk), M3 (passenger asks for cancellation penalties), M12 in-ride phone use stated as out of scope. Senior PM.
- **Suggested per-seat price range removed.** The MVP keeps inDrive's passenger-proposes-price mechanic, so no route price model is needed. This also resolves Senior PM's fixed-price versus bidding trade-off. Director flagged the section 6 and 7 contradiction.
- **Morocco removed from the CUJ table** and kept as out of scope. Director.
- **Sharper CUJ wording** naming the situation and the workaround replaced. Senior PM.

**Rejected:**
- **Senior PM: keep the seat marketplace as the MVP.** Rejected for the reasons above. Kept as P2, behind the legal gate.
- **Senior PM: sharpen the pickup refusal CUJ to "refuse and see the next trip."** Rejected for MVP. One Kazakh review (R7) does not justify a dispute system with an abuse vector (Engineer). Revisit if the report rate from CUJ #4 shows mismatch is frequent.
- **Engineer: GPS geofence on "Arrived" and masked calling as P0.** Not needed once the refusal flow and no-show adjudication leave P0. Masked calling and in-app chat stay P1.
- **Senior PM: show photos to booked passengers only.** Superseded by a stricter rule (no co-passenger photos at all). A face is not needed to answer "how many, who, where" (R16), and it is the part most useful to a stalker.

**Moved to open questions:**
- Whether today's Intercity order data already marks orders shared or private, and links several orders to one driver trip. The MVP depends on both.
- Whether in-app card payment exists for Kazakhstan Intercity today; if it does, whether to disable it for shared orders until legal clears it.
- How inDrive's Algeria per-seat model (R18) works and performed.
- Whether showing co-passenger gender helps or harms; no evidence either way.
- Notification channel when the passenger is offline (push only or SMS fallback).
- Starting values for the no-show margin and the driver penalty policy.

---

**Owner:** Intercity PM
**Status:** Draft v2
**Last updated:** 2026-12-01

**Sources:** `research/evidence-intercity-carpool-market.md` (cited as **M#**), `research/evidence-indrive-carpool-rides.md` (cited as **R#**), `research/personas-intercity-carpool.md`. Internal inDrive data was not available; every internal number this PRD needs is listed in section 8.

---

## 1. Problem & User

### The problem
A woman ordering an intercity ride on inDrive in Kazakhstan cannot tell, before she accepts a driver, whether the ride will be private or shared, how many other people will be in the car, where they get on, or whether the driver and car that arrive will match the app.

### The person
**Primary: Dana**, a mother in the Astana region who travels to a nearby regional city (Kokshetau, Shchuchinsk) alone or with a child, a trip of a few hours (R15, M12). She already uses inDrive Intercity, intercity taxi stands, or the train. What she cares about most is "the people in the car" (R16). Today she phones the driver to ask how many fellow passengers there will be and where they are picked up (R16). When she can afford it, she buys the whole back seat to avoid strangers and fit luggage (R15). When she cannot get certainty, she takes the train: "Безопаснее ехать на поезде" [safer to take the train] (M12). How often she travels is an ASSUMPTION.

**Secondary: the existing Intercity driver** who takes inDrive Intercity orders in Kazakhstan today. Some drivers fill the car with several passengers (R5, R17), some coordinate routes and prices in closed WhatsApp chats (R15, one party's claim), and drivers in another market say intercity fares barely cover fuel or the access fee (R2, R12). For him the MVP must add as little friction as possible to making an offer.

**Later (P2): Nurlan**, a private car owner who drives between cities anyway and wants passengers to cover fuel (R2, M22). He is the supply for a driver-posted seat product, which is deferred because the per-seat paid ride he would offer is fineable under Article 463 (M13).

### Why it matters to them
The trip goes wrong with no warning: strangers added to a ride she thought was private ("we pay like a taxi but ride like a minibus," R4; R13), a different driver in a different car (R7), a driver who never shows up (R9). The root is that nobody tells her what kind of ride she is getting. inDrive's own intercity page calls the service "a private car" (R18), inDrive said in 2023 it would focus on shared ride-alongs in Kazakhstan (R17), and users disagree among themselves: some say inDrive "позиционирует себя ни как такси, а как сервис попуток" [positions itself not as a taxi but as a ride-along service] (R1), others that "идея этого сервиса" was to take you along the way (R8). The product never states whether a given ride is private or shared, so the driver and the passenger each assume their own version.

---

## 2. Evidence

### Key quotes from research
- "Больше всего волнуются не за дорогу, а за людей в салоне: как поведёт себя водитель, кто окажется рядом." [People worry most not about the road but about the people in the car.] (NewTimes.kz, 2026, R16). Journalist text, not first-hand.
- "Во время звонка спросите, сколько будет попутчиков и где их подберут." [During the call, ask how many fellow passengers there will be and where they will be picked up.] (R16)
- "не предупреждают о том что возьмут попутчиков ... Как за такси едем как в маршрутке." [they don't warn you they'll pick up fellow passengers ... we pay like a taxi but ride like a minibus] (2GIS, inDrive Karaganda, R4)
- "Но как бы индрайвер и позиционирует себя ни как такси, а как сервис попуток." [But inDriver positions itself not as a taxi but as a ride-along service.] (Mamlife forum reply, R1)
- "Проблема на междугороднем такси: приезжает другой водитель на другом авто" [The problem with intercity taxi: a different driver arrives in a different car] (2GIS, inDrive Astana, R7)
- "Заказали межгород с Алматы на Балхаш не приехал." [We ordered intercity Almaty to Balkhash, he didn't show up.] (2GIS, inDrive Almaty, R9)
- "За весь задний диван ... он предложил 21 000 теңге ... оставив переднее кресло для еще одного пассажира за 8 000 теңге" [For the whole back seat he offered 21,000 tenge, leaving the front seat for another passenger at 8,000 tenge] (Kursiv, 16.10.2026, R15)
- Driver fined 41,286 tenge after a passenger "оплатил стоимость проезда в сумме 5000 тенге" [paid 5,000 tenge for the trip] (NUR.KZ, 21.08.2025, M13)

### Patterns we saw
- **Unannounced extra passengers is the most repeated inDrive complaint:** 6 of 19 sources (R1, R4, R6, R10, R13, replies in R1). At most one (R13) is clearly intercity.
- **Expectations are unclear, not just broken:** users argue about whether adding passengers is allowed (R1, R8). inDrive describes Intercity as private on one page (R18) and as ride-alongs elsewhere (R17).
- **Intercity reliability on inDrive KZ:** driver/car substitution (R7) and no-show (R9). On open carpool marketplaces, cancellations and no-shows are the most repeated failure (M3, M4, M5), ahead of car mismatch (M6).
- **The one paid behavior on record is buying more seats:** the whole back seat for 21,000 tenge (R15).
- **Driver side is economics and legality:** fares below fuel or access fee (R2, R12), undercutting by pooling drivers (R5, tentative), fines for paid per-seat carriage (M13, M18).

### What this tells us
The pain with the most direct support is uncertainty on existing Intercity orders: private or shared, how many, who, and whether the driver and car are the promised ones. It is acute when it happens and rare in public sources. inDrive reports 91% positive intercity reviews (R16, company data, unverified), so the problem may be small. Only 2 sources discuss shared intercity seats on inDrive directly, both articles (R15, R16). This version bets on the cheapest fix that addresses the evidence (stating and showing ride type on current orders) and gates the build on legal and baseline answers (section 8).

---

## 3. Goals & Success Metrics

### Job to be done
When I need to get to a nearby city, I want to know before I accept a driver whether the ride is private or shared, how many others ride and where they get on, and which driver and car will come, so I can travel without surprises in the car.

### Success metrics
**Design:** launch on 2 to 4 Kazakhstan routes (candidates Astana to Kokshetau and Astana to Shchuchinsk, R15, M12; final choice from route volume data, section 8), with comparable routes without the feature as control. Read at 8 weeks after launch. Every comparison is within the same order type: shared against shared, private against private. Targets are placeholders until baselines arrive (section 8); they exist so reviewers have a number to argue with.

1. **Primary: surprise rate.** Support tickets about unannounced extra passengers or driver/car mismatch per 1,000 completed trips, launch routes versus control routes, shared and private orders measured separately, over the 8-week window. Placeholder target: 50% lower than control. Use support tickets only for this comparison; the new in-app report (CUJ #4) does not exist on control routes and would inflate launch-route counts. Report-button volume is tracked separately as a new baseline from day one.
2. **Secondary: post-acceptance cancellations.** Share of accepted shared orders cancelled by the passenger after acceptance, launch versus control, same 8 weeks. A drop means fewer surprises after she commits. Placeholder target: 20% lower than control.
3. **Secondary: reliability.** Driver no-show and driver cancellation rate on accepted orders, launch versus control, same order type, same 8 weeks. Placeholder target: lower than control, any amount. Tests whether showing the driver's record on the offer card steers passengers to reliable drivers.

**Guardrails (launch versus control routes, 8 weeks):**
- Private Intercity orders created and completed do not fall more than 5% (placeholder). Protects the passengers who pay to avoid strangers (R15) and the revenue base.
- Driver earnings per completed trip do not fall more than 5% (placeholder) (R2, R12).
- Driver offer rate on shared orders does not fall more than 10% (placeholder). If drivers stop offering on shared orders because they now have to declare co-passengers, the passenger gets transparency and no ride.

---

## 4. Solution Overview

Inside the existing inDrive Intercity order flow, the passenger states what kind of ride she wants: a private car, or one or more seats in a shared car, including the whole back row. She still proposes her price, as in today's flow. Drivers who make an offer on a shared order see how many seats in their car are already committed to other inDrive passengers on that trip and cannot offer more seats than are free; drivers already carrying other inDrive passengers on that trip cannot offer on a private order. Each offer card shows the passenger the ride type, the co-passengers already booked with that driver (first name, gender, verified badge, pickup district, seat count), the verified driver photo, car model, color and plate, and the driver's completed trips and cancellations. After she accepts, she gets a trip card that updates if the co-passenger list changes, lets her cancel with no penalty when it does, and has one-tap reports for "different car or driver" and "someone else got in." She pays the driver in cash at the end of the trip; inDrive does not collect the fare.

The core promise: before you accept, you see what kind of ride it is and who the app knows will be in the car. The product does not claim to stop off-app passengers; it makes them reportable.

---

## 5. Key CUJs (Critical User Journeys)

| Priority | Category | CUJ | Description |
|---|---|---|---|
| P0 | Order type | As Dana, when I create an Intercity order to Kokshetau for tomorrow, I want to choose a private car or a number of seats in a shared car, including the whole back row, so the driver knows what I agreed to and I do not have to phone to say it | Ride type is unstated today (R1, R4, R8, R18). Back-row purchase is the one paid behavior on record (R15). |
| P0 | Offer comparison | As Dana, before I accept a driver's offer, I want to see the ride type, how many co-passengers are already booked with him and where they get on, his verified photo and car with plate, and his completed trips and cancellations, so I can choose without phoning him | Replaces the phone call (R16). Shows driver/car (R7) and reliability (R9, M3, M5). |
| P0 | Driver offer | As an Intercity driver, when I offer on an order, I want the app to show me my seats already committed on this trip and stop me from offering seats I do not have, so I can fill the car without disputes at pickup | Removes in-app overbooking and private-order conflicts (R4, R13). |
| P0 | Trip card and report | As Dana, after I accept, I want a trip card with the plate, driver photo and current co-passenger list, told to me if it changes, with a no-penalty cancel on change and one-tap reports for a different car or an extra passenger, so a surprise has a way out and a record | Answers R4, R7, M6 with what the product can do: show, notify, record. |
| P1 | Reliability follow-up | As Dana, if my driver cancels or does not show, I want to be offered other drivers on my route at once, and I want drivers who no-show to face a consequence | R9, M3 (passenger asks for penalties on cancelling drivers), M4. |
| P1 | In-app contact | As Dana, I want to call or message the driver through the app without sharing my number | Moving off-app opens fraud (M24) and call rerouting (M7). |
| P1 | Pickup check | As Dana, at pickup I want to confirm the car matches and refuse one that does not, with the next driver offered | Promote only if CUJ #4 report rate shows mismatch is frequent (R7, M6). Needs geofence and review ops (Engineer). |
| P2 | Driver-posted seats | As Nurlan, when I already know I am driving to Kostanay on Saturday, I want to post my free seats so passengers can book them | R14 (one request, snippet-only), R2, M22. Blocked by Article 463 (M13). Supply may be last-minute (M11). |
| P2 | Seat-mate preference | As Dana, I want to filter for shared rides where co-passengers are women or families | NOT in the evidence (personas, ASSUMPTION). |
| P2 | Ratings | As a passenger, I want to rate co-passengers as well as the driver | Untested; R7 notes no way to rate drivers. |

---

## 6. MVP Scope

All four P0 CUJs can be shown in a single-file HTML prototype with mocked data: a passenger view (order form, offer list, trip card) and a driver view (incoming orders, offer screen with seat counter).

### P0 CUJ #1: Passenger chooses private or shared seats when creating the order
**What the user expects:** Dana opens Intercity, enters From (Astana), To (Kokshetau), date and time, and her proposed price, as today. A new required choice sits above the price: "Private car" or "Seats in a shared car." If she picks shared, she picks 1, 2 or "Whole back row (3 seats)." Under the choice, one line explains it: "Private: the driver agrees to carry only your party. Shared: other inDrive passengers may ride; you will see how many before you accept." Her proposed price is for her whole booking, as today.

**Edge behavior:**
- She does not choose: the order cannot be published. No default, because a default recreates the ambiguity (R1, R8).
- Whole back row with a child: counts as 3 seats; the driver sees "Back row, 3 seats" so he does not offer the remaining back seat to someone else.
- She changes type after offers arrive: existing offers are withdrawn and drivers are notified.

**What success looks like:** Every launch-route order carries a stated ride type, and the driver sees it before offering.

### P0 CUJ #2: Passenger compares offers with ride type, co-passengers, driver and car
**What the user expects:** Offers arrive as today. Each offer card shows: ride type badge (Private or Shared), seats free out of seats in the car after her booking, co-passengers already booked with this driver on this trip, each as first name, gender, "Verified" badge, pickup district and seat count (for example "Aigerim, woman, verified, Almaty district, 1 seat"), the driver's verified photo, car model, color and plate, completed intercity trips and cancellations in the last 90 days, and the offered price. Tapping the card shows the pickup order by district.

**Edge behavior:**
- No co-passengers yet on a shared offer: "No other passengers booked yet. You will be notified if anyone joins."
- Co-passengers never show photo, surname, phone or exact address. Dana's own details appear to others the same way, and the order form tells her so before she publishes.
- Co-passenger information appears only on offers sent to a passenger with an order on that route and date, never in an open search.
- Driver with no record yet: "New driver, no completed intercity trips," shown plainly, not hidden.

**What success looks like:** Dana accepts without phoning the driver, because the card answers "how many and where" (R16).

### P0 CUJ #3: Driver offers on an order with committed seats tracked
**What the user expects:** The driver sees incoming orders marked Private or Shared with seat count. When he makes an offer on a shared order, the app asks "Add to your trip Astana to Kokshetau, Sat 08:00?" and shows a seat counter: "Car: 4 passenger seats. Committed: 2. Free: 2." He enters his price as today. After acceptance the counter updates on all his linked orders.

**Edge behavior:**
- Order needs more seats than he has free: the offer button is disabled with "Not enough free seats."
- Private order while he has other accepted passengers on that trip: offer disabled with "You already have passengers on this trip."
- He wants to change car on the day: he must update the car in his profile, and every accepted passenger is notified (CUJ #4).
- His photo or car is not verified under inDrive's existing driver check: he cannot offer on launch-route orders (verification mechanism, section 7).

**What success looks like:** No accepted offer on a launch route exceeds the car's free seats, and no private order is accepted by a driver carrying other in-app passengers.

### P0 CUJ #4: Trip card, change notifications and one-tap reports
**What the user expects:** After she accepts, Dana sees a trip card: driver photo with "Verified," car model, color and plate in large type, departure time, her pickup point, ride type, seat count, agreed price with "Pay the driver in cash at the end of the trip," and the current co-passenger list. If someone joins or leaves, or the driver changes car, she gets a push and the card updates. Two report actions sit at the bottom: "Different car or driver" and "Someone else got in."

**Edge behavior:**
- Co-passenger list or car changes after she accepted: she can cancel with no penalty and no effect on her rating until departure.
- Driver cancels: she is notified at once and her order is reopened to other drivers.
- She taps a report: one question (which mismatch, or how many extra people), timestamp and trip ID go to existing support with a tag. No refund or dispute logic in the MVP, because no money passes through inDrive.
- She is offline: the trip card, plate and driver photo stay available; the card shows "Last updated [time]" so she knows the co-passenger list may be stale (Engineer).

**What success looks like:** On the day of travel she knows the plate and how many in-app passengers ride, and any surprise produces a tagged report that feeds metric 1.

### Explicitly out of scope for MVP
- **Driver-posted seat marketplace:** P2, blocked by the Article 463 answer (M13) and weakly evidenced on supply (R2, M22).
- **In-app payment, commission or holding fares:** cash to driver keeps inDrive from collecting money for a paid seat (M13); fee willingness looks low (M19, M23).
- **Pickup refusal flow, GPS geofence, dispute queue:** P1, pending report-rate data.
- **Co-passenger photos:** privacy (Engineer, Senior PM).
- **Women-only or family-only filter:** no evidence (personas, Persona gaps).
- **Driver behavior during the ride**, such as phone use (M12): not addressed by this product.
- **Markets other than Kazakhstan:** Morocco and Pakistan pains are not on inDrive (M summary) and legality differs (M13, M18).

---

## 7. Requirements & Trade-offs

### Must-haves
1. Every Intercity order on launch routes carries a passenger-chosen ride type: Private, or Shared with 1, 2 or 3 (back row) seats.
2. Offer cards show ride type, in-app co-passengers (first name, gender, verified badge, pickup district, seats), verified driver photo, car model, color, plate, and completed trips and cancellations.
3. Drivers cannot offer more seats than their car has free on that trip, and cannot offer on private orders while carrying other in-app passengers on that trip.
4. Payment: passenger pays the driver in cash at the end of the trip. inDrive does not collect, hold or take a commission on the fare.
5. Trip card notifies on co-passenger or car change and allows no-penalty cancellation on change.
6. One-tap reports ("different car or driver," "someone else got in") tagged into existing support.
7. Driver verification reuses inDrive's existing Intercity driver and vehicle check. Whether that check covers photo, plate and car, and how often it is repeated, is an open question (section 8). No new verification pipeline in the MVP.

### Nice-to-haves
1. Pickup order shown by district on the offer detail.
2. "Last updated" stamp on the offline trip card.

### Trade-offs we are making
- **Label existing orders over a new seat marketplace.** We give up the driver-posts-route product that one user asked for (R14) and that BlaBlaCar shows can scale (M19, M21). In return we address the drivers and orders where the complaints happen (R4, R7, R9, R13), avoid a new inventory and search system (Engineer), and do not create the per-seat paid supply that M13 shows being fined.
- **Transparency over co-passenger privacy, partly.** We show first name, gender and pickup district, not photos or addresses. A woman traveling alone is still visible as "woman, Almaty district" to passengers on her route. We accept that because the count and who is the core question (R16), and limit exposure to people with an order on the same route and date. Gender display is a judgement call with no evidence (section 8).
- **Declared, not enforced.** The app cannot stop a driver from taking a cash passenger off the roadside (R4, R6, R10). We say what the app knows and make the rest reportable. The risk: drivers who ignore the label make the label look like a broken promise.
- **Passenger-proposed price kept.** No per-seat price model and no fixed driver price. Prices stay comparable only by total, not per seat. We lose the clean per-seat list of a marketplace and keep inDrive's core mechanic.
- **Cash only.** No in-app collection means no refunds, and no-penalty cancellation means only "no rating effect." Passengers and drivers have no money at stake for a no-show. Chosen because it keeps inDrive out of fare collection while the legal question is open.
- **Kazakhstan only, the legally riskiest market in the evidence.** We start where the inDrive evidence is strongest (R4, R7, R9, R15, R16) and where inDrive said it would focus (R17), and accept that a negative legal answer stops the launch.

---

## 8. Risks & Open Questions

### Go/no-go before build
No design or engineering beyond the prototype until all three gates pass.
1. **Legal (Article 463, M13).** A written legal opinion on whether inDrive labelling and showing shared seats on existing Intercity orders in Kazakhstan, with cash paid to the driver and nothing collected by inDrive, increases legal exposure for drivers or inDrive compared with today. **Stop condition:** if shared seats by unregistered drivers are fineable and no framing (cost-sharing, price cap, registered drivers only) is workable, the shared option does not launch; only the private label and driver/car display go ahead.
2. **Baseline.** Current support tickets about unannounced extra passengers, driver/car mismatch and no-shows per 1,000 Kazakhstan Intercity trips, split shared and private. **Stop condition:** a threshold the PM sets once the number is known; if the combined rate is below it, pause the project. If tickets are not tagged this way, add the tags and wait 4 weeks for a baseline.
3. **Interviews.** One week at Astana intercity stands and with recent Intercity passengers, confirming that passengers phone drivers about co-passengers (R16) and that a shared/private label plus a co-passenger count would change their choice. **Stop condition:** if most passengers say they already know the ride type, the problem is smaller than the evidence suggests.

### What could kill this
- **Feasibility / legal:** Gate 1. Explicitly labelling rides as shared seats may draw attention to paid carriage by unregistered drivers (M13, M14).
- **User trust:** If drivers keep adding off-app passengers (R4, R6, R10) or swapping cars (R7), the label becomes a promise the passenger sees broken. The report button records it; consequences for drivers are not yet defined.
- **Driver adoption:** Drivers may stop offering on shared orders rather than declare co-passengers, or move coordination further into WhatsApp (R15). Guardrail 3 watches this.
- **Size of the problem:** inDrive reports 91% positive intercity reviews and 99.9% incident-free trips (R16, company data, unverified). Gate 2 tests this.
- **Engineering dependency:** the MVP assumes the order system can link several accepted orders to one driver trip with a seat counter. If it cannot, CUJ #3 becomes much larger.

### Open questions
**Internal data needed:**
- Share of Kazakhstan Intercity orders today that are shared versus private, by route, and whether the order data marks this at all.
- Whether current Intercity can link several accepted orders to one driver trip.
- Support tickets per 1,000 trips for unannounced passengers, car/driver mismatch and no-shows, split shared and private (gate 2, metric 1 baseline).
- Post-acceptance cancellation rate on shared orders (metric 2 baseline).
- Driver no-show and cancellation rates by order type (metric 3 baseline).
- Private order volume and driver earnings per trip on candidate routes (guardrail baselines).
- Top routes by volume in Kazakhstan, and comparable control routes.
- What the existing Intercity driver check verifies (photo, plate, car model and color), how often, and what share of active Kazakhstan Intercity drivers pass it.
- Whether in-app card payment exists for Kazakhstan Intercity; if so, whether it is disabled for shared orders until gate 1.
- Current driver access fee or subscription economics in Kazakhstan (R12 is the Pakistan analogue).
- How inDrive's Algeria per-seat model works and how it performed (R18).

**Legal and policy:**
- Article 463 opinion (gate 1).
- Consequences for drivers with repeated "someone else got in" or "different car" reports.
- No-show margin after departure time (starting proposal for review: 15 minutes, not from evidence).
- Push only, or SMS fallback, for change notifications to passengers with weak signal at stations and on highways (Engineer).

**User research needed:**
- Does showing co-passenger gender help women decide, or expose them? No evidence either way.
- Do women traveling alone want a women-only filter, or is the co-passenger list enough?
- What does Dana expect to pay for a shared seat versus a private car on Astana to Kokshetau? One data point (8,000 tenge front seat, 21,000 tenge back row, R15).
- Do route-level WhatsApp driver chats (R15) undercut or block this on key routes?
- For P2: would private car owners post seats, how often, and how far ahead? Supply may be last-minute (M11); frequency is an ASSUMPTION for every persona.
