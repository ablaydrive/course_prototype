# Senior PM Review: Prototype

**Document:** prototype/index.html, measured against prd/prd-v2.md
**Reviewer:** Senior PM (peer)
**Date:** 2026-12-01

## Overall read
This prototype is faithful to v2, and that is harder than it sounds. All four P0 CUJs run end to end. Ride type has no default (line 211). The privacy disclosure appears before she publishes (line 337). Drivers are blocked with the exact v2 reasons (lines 621 to 626). The trip card uses the honest phrase "Co-passengers in the app" (line 519), and cancellation copy says "no penalty and no effect on your rating" rather than "free" (lines 491, 496). What holds it back as a test instrument is the offer card. It still makes Dana work out "how many, who, where" from a badge row, a seat fraction and a list lower down. It also uses trust signals the product cannot back ("Only your party rides," "Verified" three times per card), which will inflate stated trust in sessions. And one P0 promise from the v2 changelog, a no-penalty cancel next to the mismatch report, is missing.

## CUJ walkthrough: can Dana (and the driver) finish it?

- **P0 #1, order type: completes.** No default, the publish is blocked with an inline reason (line 319), the back row is a named option (line 327), and the explainer matches v2 word for word (line 330). Gap: Dana travels with a child (persona, R15), and nothing tells her whether the child needs a seat. A test participant with a child will stall here.
- **P0 #2, offer comparison: completes, but the card does not answer her question at a glance.** See the hierarchy section.
- **P0 #3, driver offer: completes for the seeded case only.** The driver already has a trip with 2 committed passengers (lines 223 to 227, 641 to 643), so the first-offer case never comes up. In that case there is no trip yet and the first accepted order presumably creates one. That is the case where driver friction (guardrail 3) shows up, and neither the PRD nor the prototype defines it.
- **P0 #4, trip card and report: completes for change events, breaks at the roadside.** After she reports "Different car or driver" (lines 527 to 530, 605 to 612), nothing changes on the card. There is no cancel and no next step. The no-penalty cancel only appears when `changeNote` is set (lines 495 to 497). The v2 changelog (PRD line 12) promises "a 'Report a different car or driver' action into existing support, plus a no-penalty cancel." This is the M6 moment ("refused and was left at the roadside at night"), and right now the prototype strands her.
- **"What happens if someone else gets in":** handled well on the private trip card (line 524: "No other inDrive passengers. If someone else gets in, report it below."). On the shared offer card the list is headed "Co-passengers booked with Yerlan" (line 417), and nothing says the list covers only in-app bookings. The v2 core promise is "who the app knows will be in the car." Say that before she accepts, not only after.

## CUJs that would be stronger sharper (as tested)
- **Current (tested as):** Dana picks "Seats in a shared car" and 1 seat (lines 322, 327).
  **Sharper test task:** "You are taking your 6-year-old from Astana to Kokshetau on Saturday morning with one suitcase. Book so that no stranger sits next to your child."
  **Why:** It forces the child-seat and back-row decision, which is the R15 behavior and the only paid signal in the research. The current flow lets her pass without making that decision.
- **Current (tested as):** Driver opens an order and sends an offer with the seat counter already populated (lines 641 to 643, 686 to 690).
  **Sharper test task:** "It is Friday night, you have no passengers yet for tomorrow's 08:00 Astana to Kokshetau run. Make offers until your car is full."
  **Why:** It tests trip creation and multi-order filling, where drivers will either adopt the counter or drift back to WhatsApp (R15).

## Specificity gaps (UX copy and claims)
- **Line 321, "Only your party rides."** This is the promise v2 removed. The product cannot stop a roadside cash passenger (PRD section 7, "Declared, not enforced"). Replace with v2's own wording: "The driver agrees to carry only your party."
- **Lines 169 and 339, "inDrive takes no commission."** v2 says inDrive does not collect the fare. Whether drivers pay inDrive an access fee in Kazakhstan is an open question (PRD section 8; R12 shows they do in Pakistan). Do not make a claim Dana does not need and legal has not cleared. Use "Pay the driver in cash at the end of the trip. You pay nothing to inDrive." Or drop the second sentence.
- **Lines 402, 431, 337, "Verified" on drivers and co-passengers.** For drivers, v2 at least points to the existing driver check. For co-passengers, neither the PRD nor the prototype says what was verified (phone number? ID?). Test participants will read it as "ID checked." Define it or remove it from co-passenger rows.
- **Lines 410 to 411, reliability stats on mismatched windows.** Trips are lifetime ("214 intercity trips") and cancellations are 90 days ("1 cancellations in 90 days"; also note the plural bug). Dana cannot compare 214/1 against 86/4. Use the same window and a rate: "98% of trips completed in last 90 days (1 of 52 cancelled)." Also say whether no-shows count. R9, the strongest reliability quote, is a no-show, not a cancellation.
- **Line 411, the amber warning at `cancels >= 3`.** This is an absolute count with no denominator, and the threshold is arbitrary. A busy driver gets flagged and a light one does not. Make it a rate threshold, or drop the warning color until there is data.
- **Line 611, "Report sent. Tag: intercity_extra_passenger, trip IC-48xxxx."** Internal taxonomy is leaking into user copy, and the toast does not say what happens next. Suggest: "Sent to inDrive support with the time and your trip number. Your trip is not cancelled. [Cancel with no penalty]."
- **Line 511, "Your pickup: Yesil district."** On the day of travel she needs a meeting point and a time, not a district. A participant will ask "where do I stand, and when?" Add a pickup point and time on the trip card. Keep the district only for co-passengers.
- **Lines 390 to 393, "2 drivers already carrying other passengers on this trip could not offer."** This exposes matching logic Dana cannot act on, and it may read as "you are missing offers." Remove it, or keep it as an explicit test probe and ask what she thinks it means.
- **Line 422, "agreed to carry only your party."** Fine as v2 wording. Keep it, and make line 321 match it.
- **Trip card, no way to contact the driver (lines 501 to 530).** Today her workaround is the phone call (R16), and in-app contact is P1. Participants will look for a call button within seconds. Decide whether the MVP shows the driver's number, as today, and show that, or the session will be spent on the missing button.

## Information hierarchy on the offer card (lines 398 to 428)
Current order, top to bottom: emoji avatar, name, Verified badge, car, plate, price (right) / ride-type badge, trips, cancellations, "X of Y seats free after you" / co-passenger list / "See pickup order" link / Accept.

What is wrong for Dana's decision:
1. **The ride-type badge (line 407) carries no information.** Every offer has the type she chose. It takes the first slot in the stats row.
2. **"Verified" is constant.** Under PRD CUJ #3, unverified drivers cannot offer on launch routes, so all cards show it, three times each (avatar tick at line 401, name badge at line 402, every co-passenger row at line 431). It does not help her choose, and it adds weight that reads as reassurance.
3. **"How many people will be in the car" is never stated.** She has to count list rows, or read "2 of 4 seats free after you" (line 413), which describes the driver's capacity, not her company.
4. **"Where" is behind a small text link (line 424, a `div` with onclick, not a button), and "You" is always the last pickup (line 437)** whatever the geography, so the pickup order is mock rather than informative.
5. **Driver photo is an emoji (lines 191 to 198, 401).** The R7 test ("would you recognize the man who arrives?") cannot be run with an emoji.

Suggested card, top to bottom:
- Line 1 (largest): **"In the car with you: 2 others (1 woman, 1 man). You are pickup 3 of 3."** For private: **"Private: no other inDrive passengers."**
- Line 2: co-passenger rows (name, gender, district, seats), headed "Booked in the app."
- Line 3: driver photo (real placeholder photo), name, car and color, plate.
- Line 4: reliability as one rate on one window.
- Right column: price, plus the difference from her proposal ("+500 ₸ over your price"). Lines 372 and 376 already create counter-offers, but the card never says so.
- Put "All drivers here are photo and car verified" once above the list (line 394) and drop the per-card badges.

## Evidence that should have made it in
- **R15: "за весь задний диван для комфорта супруги и багажа"** [the whole back seat, for his wife's comfort and luggage]. The back-row option exists, but the offer card never confirms what she gets: "Back row is yours; Aigerim sits in front." In Timur's 7-seat Staria (line 197), "whole back row (3)" is ambiguous. For R15 the point was who sits next to her, and the card should say that.
- **M6: "the person present was not the same driver mentioned in the app"** and the reviewer was left at the roadside. That is the case for a cancel button inside the mismatch report flow, see CUJ #4 above.
- **R9: "Заказали межгород с Алматы на Балхаш не приехал."** [We ordered intercity Almaty to Balkhash, he didn't show up.] There is no departure-time state in the simulator (lines 532 to 536). Add "Departure time passed, driver not here" so you can see what Dana expects to happen. That feeds the P1 reliability CUJ with real reactions instead of guesses.
- **R1 and R8 (some users think pooling is how inDrive works).** That makes the shared/private labels the riskiest copy in the product. The prototype is in English, and in Astana participants will read "Private car" and "Seats in a shared car" through the words they already use (попутка, межгород, весь салон). Test the labels in Russian, with one alternative each.

## The section that needs more
**The driver side (lines 614 to 729).** The passenger flow is rich. The driver flow is one pre-seeded happy path. Specifically:
- **Mock data contradicts itself across views.** In the passenger view Yerlan (White Camry, 123 ABZ 01) carries only Aigerim (line 192). In the driver view the same driver and car carry Aigerim and a passenger named Timur (lines 224 to 227), and Timur is also another driver's name (line 197). Dana's order appears twice in the driver list: the static `o1` (line 229) and the live one (lines 646 to 648). Anyone switching tabs during a session will notice.
- **Private orders have no party size** (line 231, `seats: 0`; line 725 records an accepted private order as one man, one seat). The driver cannot tell whether a private order is 1 person or 4 people with luggage.
- **A missing rule that also affects the PRD.** `dBlockReason` (lines 621 to 626) blocks private orders when the driver has passengers. It does not block shared orders when the driver already carries a private passenger. PRD must-have 3 has the same hole. A driver who accepted a private order could add a shared passenger, which is exactly the R4 complaint the product exists to prevent. Add the rule to both places: "While carrying a private order, the driver cannot offer on other orders for that trip."
- **Trip creation is invisible.** "Your trip" is pre-seeded (line 641). Show the first-offer state.

## The trade-off the prototype glossed over
**Reassurance versus honesty.** The PRD made the hard call: declare what the app knows, make the rest reportable. The prototype mostly honors it ("Co-passengers in the app," "Check the plate before you get in," "If someone else gets in, report it below"). But in a few places it buys comfort with claims the product cannot back: "Only your party rides" (line 321), "inDrive takes no commission" (line 339), and constant Verified badges (lines 401, 402, 431). In a user test, that inflates exactly the signal you are trying to measure, whether transparency changes her choice (gate 3). Write the trade-off into the test plan: "We show only what the app knows, and we expect some participants to find that less reassuring than a promise. That reaction is a finding, not a bug." Then strip the three over-claims so you are testing v2 rather than v1's promises.

A second trade-off to test, not resolve: **gender display** is an open question in the PRD (section 8). The prototype hard-codes it (lines 430, 337). Add a URL toggle (`?gender=off`) so half the sessions see co-passengers without gender, and the open question gets data.

## Bugs that will derail a session
- **Line 576, `S.p.offers.slice(1)`** removes the first offer after "Driver cancels," not the driver she accepted. If she accepted Marat, Marat is still offered, and Yerlan disappears.
- **Line 581, `reopen()`** rebuilds offers from the original `DRIVERS`. After she cancels because Madina joined, the same driver is offered again with his old co-passenger list. That is the stale data the trip card warns about.
- **Line 372, private offers are `her price + 6,000 ₸`** for every driver. With the default 9,000 ₸ carried over from shared, every private offer is 15,000 ₸ or more, and her proposal appears to be ignored. Keep counter-offers within a few hundred tenge of her number, or prompt for a private-car price when she switches type.
- **After "Driver cancels"** the only explanation is a 4.2-second push (lines 259, 573). Put a banner on the offers screen: "Marat cancelled. Here are other offers on your order."
- **Line 340:** "Find a driver" is enabled with no ride type, and the error appears at the top of the form (line 319), out of view on a small phone.

## The 3 to 5 changes that would make this most useful for user testing
1. **Rebuild the offer card around her question.** Use the one-line headline "In the car with you: 2 others (1 woman, 1 man). You are pickup 3 of 3." Add a real photo in place of the emoji, one reliability rate on one window (including no-shows), one "all drivers verified" line above the list, and "+X ₸ over your price." Remove the redundant ride-type badge (line 407).
2. **Close the roadside gap in CUJ #4.** After a mismatch or extra-passenger report, show "Cancel with no penalty and no effect on your rating" and a plain "what happens next" line. Replace the internal tag in the toast (line 611). Add a pickup point and time (line 511), and decide what contact she has with the driver.
3. **Strip the over-claims to v2 wording.** Change line 321 to "The driver agrees to carry only your party." Drop "inDrive takes no commission" (lines 169, 339). Define co-passenger "Verified" or remove it (line 431).
4. **Make it a test instrument, not a demo.** Add a `?test=1` mode that hides the prototype banner (line 169), the simulator panels (lines 532, 706) and the role tabs, so the facilitator triggers events. Translate the copy to Russian with one alternative label for Private/Shared (R1, R8). Add a `?gender=off` toggle. Add the "departure passed, driver not here" event (R9).
5. **Fix the data and driver-side holes before any driver session.** Reconcile Yerlan's passengers across views (lines 192, 224 to 227), remove the duplicate Dana (line 229), fix `slice(1)` (line 576) and `reopen()` (line 581), add party size and child seats on order types, add the "no shared offers while carrying private" rule (lines 621 to 626 and PRD must-have 3), and add a first-offer, no-trip-yet driver state.

## One change that would most elevate this prototype
Replace the stats row and co-passenger header on the offer card (lines 406 to 420) with one headline line answering R16 directly: **"In the car with you: [N] others ([x] women, [y] men), booked in the app. You are pickup [k] of [n]."** For private offers: **"Private: no other inDrive passengers."** Then run the first five sessions with one question: "Would you still phone this driver before accepting?" If the answer is no, CUJ #2 works. If it is yes, the follow-up ("what would you ask him?") tells you what the card is missing. That is the gate 3 question, and right now the card's layout makes the answer muddier than it needs to be.
