# Engineer Review: Prototype

**Document:** prototype/index.html (measured against prd/prd-v2.md)
**Reviewer:** Skeptical Engineer
**Date:** 2026-12-01

## Buildability verdict
Needs rework. All four P0 screens exist and most v2 copy is right, but the prototype fakes the one thing the PRD calls its biggest engineering dependency, a single shared record linking several orders to one driver trip with a seat counter. Anyone building from this will think that part is solved. It is not.

## Top 3 things that will break
1. **Passenger and driver run on two separate, contradictory data sets, so the seat counter is a demo, not a model.** The passenger's offers come from `DRIVERS` (lines 190-199). The driver's trip comes from `S.d.committed` (lines 224-227). They describe the same driver and car (Yerlan, White Toyota Camry 70, 123 ABZ 01, lines 191 and 642), but the passenger sees him with 1 co-passenger (Aigerim) and the driver sees 2 committed seats (Aigerim plus "Timur", who is also driver d5's name at line 197). When the driver accepts orders in his view (`dAccept`, lines 719-729) and fills the car, Yerlan's offer in the passenger view still shows free seats. When the passenger accepts Yerlan (`acceptOffer`, line 467), nothing changes in the driver view. The "live" order bridge (lines 646-648) is copied once into `S.d.orders` on first open (line 670) and then goes stale: if Dana changes ride type, seats, route or date after that, the driver still sees the old order, including an "Offer sent" badge on an order the passenger view claims was withdrawn (toast at line 462). PRD section 8 says "If it cannot [link orders to one trip], CUJ #3 becomes much larger." The prototype hides exactly that question.

2. **Trip linking ignores route, date and time, and the private-order rule only works one way.** `dBlockReason` (lines 621-626) treats every order in the driver's list as part of one trip "Astana to Kokshetau, Sat 08:00" (line 223). Order o3 is at 08:30 (line 231) and still counts against that trip. The live order is injected regardless of what route or date Dana picked (line 647); set From to Almaty and To to Karaganda and it still lands on the Astana to Kokshetau trip. Separately, private orders block a driver who has passengers (line 623), but nothing blocks a shared order once a private one is accepted (line 624 only checks free seats). Accepting a private order also records it as 1 seat with gender hard-coded "man" (line 725), because the order form never asks for private party size. That branch is unreachable with the default data, since `committed` starts non-empty, so nobody demoing this will notice. A real build needs: a trip entity, a rule for which orders match which trip (time window, route containment), party size on private orders, and a private-trip lock that blocks shared offers.

3. **There is no seat reservation and no stale-offer state, which is where overbooking actually happens.** Passenger offers are computed once at publish time (`buildOffers`, lines 365-381) and never checked again. Accept (line 467) does not re-check free seats. On the driver side, sending an offer (`dSend`, line 712) reserves nothing, so the driver can have offers out on o1 (1 seat) and o4 (2 seats) and more than his 2 free seats. The only check is at `dAccept` (line 721), which flips the order back to "open" with a toast. In a real system that means a passenger who has accepted is told after the fact that there is no seat. Nobody has designed what she sees. The real build needs an atomic seat hold on accept and a passenger-facing "this offer is no longer available" state. The prototype has neither.

## P0 CUJ walkthrough

**CUJ #1, order form (lines 302-363): mostly present, one real bug.**
- Ride type has no default (`type: null`, line 211), and publishing without one shows the error (lines 307, 319, 356). Correct per v2.
- 1, 2, and "Whole back row (3)" are present (lines 325-328). The seats are generic numbers with no position. Nothing stops a driver from putting the "back row" passenger in the front seat, and in a 7-seat Staria (line 197) "back row" means nothing. R15 is about a physical row, and the data model has to say whether seats are positions or counts.
- Broken: the price validation goes stale. `canPublish` (line 340) is computed only at render, and the price input's `oninput` (line 333) calls `updatePerSeat` but never re-renders. Type 0 and the button stays enabled. `publish` (lines 353-363) only checks type, so a 0 tenge order publishes and offers come back at 1,000 tenge (line 376). The `min="1000"` attribute is never enforced.
- Changing type after offers arrive: handled by monkey-patching `publish` (lines 453-465) through `window._origType` globals. It shows a toast but never updates the driver view (see Top 3 #1). `S.p.withdrawnNote` (line 311) is never set to a non-null value anywhere, so that alert is dead code. Changing route, date or price after offers arrive silently rebuilds the same five offers with no withdrawal.
- Privacy disclosure before publish (line 337) is present for shared. It hard-codes "Dana, woman, verified". See dependencies.

**CUJ #2, offer comparison (lines 384-443): present, data is fake in ways that matter.**
- Co-passenger rows (line 430) show first name, gender, Verified badge, district and seat count, with a gender emoji instead of a photo. This matches the v2 privacy rule.
- The "only to passengers with an order on that route and date" rule is not modelled. `buildOffers` returns the same `DRIVERS` for any route or date, and co-passengers show Astana districts even when From is Karaganda (lines 191-198).
- Private offers get a hidden +6,000 tenge markup (line 372: `o.price + d.price + 6000`). v2 removed price suggestions and keeps passenger-proposes-price. This line will be read as "private costs 6,000 more" by anyone demoing it.
- "New driver" state (line 408) matches the PRD. The record mixes an unlabelled lifetime trip count with "cancellations in 90 days" (lines 410-411), which is two different windows side by side. The warning threshold `cancels >= 3` (line 411) is a product policy that nobody decided.
- Pickup order (lines 434-443) is just array order with "You" always last (line 437). Real pickup order needs geocoded pickups and someone who owns the sequence, either the driver or a routing service. The PRD never says which.
- No empty state. If `S.p.offers` is empty, `pOffers` renders a header and nothing else (line 394). There is no "waiting for offers" state or order expiry, and the push at line 362 says 5 drivers offered within 400 ms. Real next-day intercity offers come in over hours.
- Every driver and co-passenger is "Verified" as a literal string (lines 401-402, 431). There is no unverified path, so the PRD's "unverified drivers cannot offer on launch routes" (CUJ #3 edge) is missing.

**CUJ #3, driver offer (lines 617-729): present, but on a fake trip (see Top 3 #1 and #2).**
- Seat counter copy and seat map (lines 643, 687-689) match the PRD wording. "Not enough free seats" and "You already have passengers on this trip" disable the button (lines 623-624, 708). Good.
- Blocked orders still open on tap (line 652, the "disabled" class only lowers opacity), which is acceptable because the button is disabled.
- The private order card says "You have N passengers" but prints `committedSeats` (line 693), which counts seats, not passengers.
- The driver changing car on the day (PRD CUJ #3 edge) does not exist in the driver view. It is only a passenger-side simulation button.
- Gender for accepted passengers is guessed from a hard-coded list of names (line 724). That stands in for a data field the PRD assumes exists.

**CUJ #4, trip card and reports (lines 488-612): present, lifecycle missing.**
- Plate in large type, cash line, co-passenger list, "Updated" stamp and two report buttons are all present (lines 505, 514, 517-530).
- Driver cancel is broken. `simDriverCancel` (lines 572-579) rebuilds offers and then drops `offers[0]` (line 576) whatever offer she had accepted. Accept Bolat (4th card), have him cancel, and Yerlan disappears while Bolat comes back.
- Car change keeps the Verified badge (line 503) on a car that was never checked (lines 565-566). This contradicts v2 must-have 7 and the CUJ #3 edge ("he must update the car in his profile").
- There is no trip state machine: no scheduled, at pickup, in progress, completed or paid. Reports can be filed days before departure ("Someone else got in" on a trip that has not started) and as many times as she likes with no dedupe (line 608). Metric 1 reads report volume as a baseline, and duplicates will inflate it.
- No-penalty cancel appears only after a change (line 495), which matches v2. "Until departure" is copy only. Nothing compares against departure time. There is no ordinary cancel at all, so "cancel after the driver accepts" with no change has no path. The PRD's control-route metric 2 measures exactly that action.
- A co-passenger leaving also unlocks the no-penalty cancel (line 557). The PRD says "joins or leaves," but a leave reduces crowding. Confirm that is intended, because it hands every passenger a free cancel whenever anyone drops.
- Offline is a banner only (line 499, toggle at 571). Sim events still change the list and fire pushes while "offline". Nothing is persisted, so a reload loses the trip card, plate and ID, which is exactly the offline case the PRD cares about. The status bar says "KZ 4G" throughout (line 172).
- After accepting there is no navigation back to the order or offers except by cancelling.

## Where the prototype contradicts v2 decisions
- **"Only your party rides" (line 321)** is the removed "driver cannot add passengers" promise back in another form. v2 deliberately says "the driver agrees to carry only your party," which line 330 does say. The choice card, the most prominent text on the form, makes the stronger claim. Lines 422 and 524 are worded correctly.
- **Private +6,000 tenge (line 372)** brings back a pricing model v2 removed.
- **Verified badge survives an unverified car change (lines 503, 565).**
- **"inDrive takes no commission" (lines 169, 339)** is stated as fact. PRD section 8 lists the driver access fee or subscription in Kazakhstan as an open question. If inDrive charges drivers a fee per order, this line is false on the screen that matters most.
- **Co-passenger visibility scoping** (route and date only) is not modelled (see CUJ #2).
- Cash only, no co-passenger photos or surnames, seat-count limit, the two report actions, and no-penalty cancel on change all match v2. Credit for that.

## Vague spots that hide design decisions
- "Verified" on co-passengers (lines 337, 431). What makes a passenger verified on inDrive? Phone number? ID? The PRD only discusses driver verification. If passenger verification does not exist, this badge needs a new pipeline or it means nothing.
- Gender (lines 192-198, 249, 724). Where does it come from? If inDrive profiles do not store a verified gender, the prototype's name-based guess (line 724) is the real implementation, and it will be wrong.
- "See pickup order" (line 424). Who sets the order, and when does it change?
- "Updated HH:MM" (line 522). Updated from what: polling, websocket or push payload? That decides how stale the list can get before departure.
- Cancellation warning at 3 (line 411). Who owns that threshold?

## Edge cases a real build hits that the prototype skips
- 0 offers, or every driver blocked (`blocked` count shown at lines 390-392 but no empty state).
- Car already full when she accepts (no re-check at line 467).
- Two passengers accepting the last seat at once (no reservation).
- Passenger cancel after driver accepts with no change (no path).
- Driver no-show at departure (no departure-time logic anywhere).
- Driver changes route or departure time (only car change is simulated).
- Passenger changes route, date or price after offers arrive (silent rebuild, no withdrawal).
- Offline reload (no persistence).
- Push notification content (line 551) puts a co-passenger's name, gender and district on the lock screen. That is a small leak, but it is a leak the v2 privacy rule did not consider.

## Code quality that will mislead a builder
- **XSS pattern.** `esc` exists (line 241) but is used inconsistently. Driver name, car, colour and plate go into `innerHTML` unescaped (lines 401-402, 438, 502-505), and `push()` writes title and body as HTML (line 256). That is harmless with constants, but anyone porting this to real profile data copies the bug.
- **Monkey-patched `publish` with `window._origType` and `window._rep` globals (lines 451-465, 593).** It works because the function declaration is hoisted and the inline `onclick` resolves the global at click time. It is fragile and should not be the reference implementation for "withdraw offers on change".
- **Dead and unused code:** `withdrawnNote` (line 311), `S.p.prevOffers` (line 447), `cpRow`'s `isNew` parameter (line 429), and the private-accept branch (line 725), which is unreachable with the default data.
- **Clock mismatch:** status bar fixed at 9:41 (line 172) while "Updated" uses the real time (line 251).
- **Accessibility:**
  - `role="tablist"` has no `role="tab"` or `aria-selected` on its buttons (lines 164-166).
  - Order cards and "See pickup order" are clickable `div`s that a keyboard cannot reach (lines 424, 652).
  - Back buttons and stepper buttons are glyphs with no `aria-label` (lines 386, 680, 697-699).
  - Form labels are not tied to their controls (no `for`/`id`, lines 312-333).
  - The focus ring is removed (`outline: none`, line 55).
  - Push and toast have no `aria-live` (lines 117, 128).
  - Sheets have no `role="dialog"`, focus trap or Escape handling (lines 271-274).
  - The seat map relies on colour, though it has a legend (line 689).
  - Lots of 11-12px text.
- **Mobile layout bug:** at 480px and below the phone switches to `height: auto` (line 42). The push (line 118), sheet backdrop (line 123) and toast (line 128) are `position: absolute` inside that now page-tall container. On a real phone, tapping "See pickup order" on the first offer card opens the sheet at the bottom of the page, off-screen. The push banner stays at the top of the container, out of view once she has scrolled, and the toast lands at the bottom of the page. These need `position: fixed` in the mobile breakpoint. The full `innerHTML` re-render on every stepper tap (lines 697-699) also risks scroll jumps.

## Dependencies the prototype silently assumes
- A trip entity that links multiple orders to one driver departure, with matching rules (PRD section 8, faked here).
- Atomic seat reservation across concurrent accepts.
- A verified gender field on passenger profiles.
- A passenger verification status that can back a "Verified" badge.
- Car re-verification on change, or a rule that a changed car loses the badge.
- Real-time or push-driven sync of co-passenger lists to every linked passenger.
- Support ticket tags `intercity_mismatch` and `intercity_extra_passenger` (line 607) existing in the support tool.
- inDrive's actual driver fee model matching "no commission."

## One question I'd ask the PM in the room
When Yerlan has offers out on three orders and two passengers accept within the same second for his last free seat, what does the one who loses see, and does today's Intercity backend have a single trip record with a seat count that can refuse her atomically? If the answer is "we don't know," the prototype's seat counter is a picture of a feature, not a spec for one.
