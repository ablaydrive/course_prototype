# Review Synthesis: Prototype

**Document reviewed:** prototype/index.html, against prd/prd-v2.md
**PRD version:** v2
**Date:** 2026-12-01
**Reviews:** engineer-prototype-v2.md, director-prototype-v2.md, senior-pm-prototype-v2.md

## Where all three agree

1. **The passenger and driver views use separate, contradictory data.** Driver Yerlan has 1 co-passenger on the passenger side (lines 191-192) and 2 on the driver side (lines 224-227). Accepting on one side never updates the other. This hides the riskiest open question in PRD section 8: linking several orders to one driver trip. All three reviewers.
2. **Private offers carry a hidden +6,000 ₸ markup** (line 372). It pushes test users toward Shared and spoils the main question gate 3 asks. All three.
3. **Copy promises things v2 removed or has not cleared.** "Only your party rides" (line 321) brings back the removed "driver cannot add passengers" promise. "inDrive takes no commission" (lines 169, 339) states as fact something the PRD lists as open. Engineer and Senior PM; the Director flags the same honesty risk.
4. **The private-trip rule only works one way.** A driver with passengers is blocked from private orders. A driver who has already accepted a private passenger is not blocked from shared orders (lines 621-626), which is the R4 complaint the product exists to stop. The private party size is never captured (lines 231, 725). Engineer and Senior PM; the Senior PM notes the gap is in PRD must-have 3 as well.
5. **Driver-cancel bug.** `slice(1)` (line 576) removes the first offer, not the driver she accepted, and `reopen()` (line 581) can offer the cancelled driver again. Engineer and Senior PM.
6. **The scope is right.** Ride type has no default, and the offer card shows type, co-passengers, car and record before she accepts. No dispute flow, geofence or masked calling. All three.

## Where they disagree

- **Per-seat price.** The Director wants it removed everywhere (7 places): it brings back the seat-marketplace framing and the Article 463 exposure. The Senior PM wants more per-person detail on the offer card ("2 others, 1 woman, 1 man"). The PM can show who is in the car without showing a price per seat.
- **What to fix first.** The Engineer wants the data model fixed first: one shared trip state, seats held when an offer is sent, an "offer no longer available" state, and trip lifecycle states. The Director and Senior PM want a tool for stand interviews first: Russian copy, a test mode, and today's card shown next to the v2 card. A clickable test only needs one consistent mock data set, not a real seat-hold model.
- **Extras.** The Director counts instant rebooking (lines 572-579) and the pickup-order sheet as P1 creep. The Senior PM wants to add a no-show event and a child-seat question.

## Each reviewer's top callout

- **Engineer:** The shared trip record is faked, so overbooking, stale offers and a private rule that only works one way are all invisible in the prototype.
- **Director:** Make it a gate-3 interview tool (Russian copy, today's card next to the v2 card for the same driver) and build the "legal says no" variant, so the fallback scope can be judged.
- **Senior PM:** The offer card does not answer "how many, who, where" at a glance, and CUJ #4 leaves her stranded after a report, with no cancel and an internal tag (`intercity_mismatch`, line 611) shown to her.

## Three questions the PM should answer before the next version

1. Is the next version for **user testing at the stands** or an **engineering walkthrough**? That decides between Russian copy with a side-by-side card and a real shared-trip data model.
2. Does the PRD rule extend to "**a driver with a private passenger cannot offer on shared orders**", and is the private party size captured in the order form?
3. Is a **per-seat price shown anywhere**, given the Article 463 risk, or only the total plus the number of co-passengers?

## Fix list before any user session

- Remove the +6,000 ₸ private markup (line 372).
- Make the passenger and driver mock data match (lines 191-192 vs 224-227).
- Change "Only your party rides" to "The driver agrees to carry only your party" (line 321).
- Drop "inDrive takes no commission" (lines 169, 339).
- Fix driver cancel so it removes the accepted driver (lines 576, 581).
- Add a no-penalty cancel after a mismatch report, and hide the internal tag from her (lines 527-530, 605-612).
- Add a 0-offers empty state (line 394) and refresh the publish button's enabled state when the price is 0 (lines 333, 340).
