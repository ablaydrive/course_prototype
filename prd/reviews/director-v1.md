# Director Review

**Document:** prd/prd-v1.md
**Reviewer:** Director of Product
**Date:** 2026-12-01

## Scope verdict
Needs trimming. Four P0 CUJs looks disciplined on paper, but together they describe a new two-sided marketplace (driver trip posting, seat inventory, verification gate, pickup dispute flow), not an MVP of a fix.

## The strategic story in one sentence
For women in Kazakhstan who ride shared intercity seats on inDrive, show who drives, which car and who else rides before they pay, so the "ride-along" product inDrive promised in 2023 (R17) stops feeling like "we pay like a taxi but ride like a minibus" (R4).

That sentence holds up. What does not hold up is "why now" and "why this size of bet": the PRD itself says the evidence is weak ("only 2 sources discuss shared intercity seats on inDrive directly, both articles"), that inDrive reports 91% positive intercity reviews (R16), and that the problem "may be real but small." A cold reader will finish section 2 convinced the pain is unproven, then reach section 4 and find a new product line.

## Prioritization concerns
- **The P0s are ordered by the product's mechanics, not by the evidence.** P1 Reliability (driver cancellation record, rebooking after no-show) rests on R9, M3, M4 and M5. P0 #4 Pickup check rests on R7 and M6. The better supported pain sits lower. Either justify why a car mismatch outranks a no-show for Dana, or swap them.
- **The cheapest, best-evidenced behavior is P1.** "Book more than one seat, or the whole back row" is the single concrete Kazakhstan shared-seat transaction in the research (R15, 21,000 tenge for the back seat). It is Dana's actual workaround today. It sits at P1, while a one-tap refusal flow with no Kazakh evidence beyond one 2GIS review sits at P0.
- **Sections 6 and 7 disagree with each other.** P0 CUJ #2 says "The app shows a suggested per-seat range for that route next to the field." Section 7 lists "Suggested per-seat price range per route" as a nice-to-have. Which is it? Same pattern with the P2 row "Morocco expansion": that is a market roadmap item, not a user journey, and it should leave the CUJ table.

## Where the problem and the solution do not match
Section 1 problem: "A woman booking a shared intercity seat in Kazakhstan cannot see, before she pays, who else will be in the car." The evidence behind it is mostly passengers who thought they had booked a private ride and got strangers added (R4, R6, R13, "Driver forced me to share ride"), and existing Intercity drivers swapping cars or not showing (R7, R9).

Section 4 solution: "a driver who is going between two cities anyway posts the trip." That is a new BlaBlaCar-style supply model built around Nurlan, whose evidence is a 2017 Russian review (R2), Russian press (M22), and a Kazakh driver who was fined for exactly this activity (M13).

The gap: the people causing Dana's pain are today's Intercity drivers on today's orders. A new seat marketplace next to the existing flow does nothing to stop a driver on a "private" order from adding strangers, and section 8 admits the new flow cannot stop it either: "The pickup check catches car swaps but not an extra passenger picked up mid-route." The confirmation banner "The driver cannot add passengers who are not on this list" is a promise with no enforcement mechanism behind it. The PRD is solving "Dana has no shared-seat product" when the evidence says "Dana cannot tell whether her current ride is shared and the app does not hold drivers to it."

## The question a harder boss will ask
Why are we designing four P0 flows for a supply model that section 8 calls "the single biggest risk" and "needs a legal answer before launch," instead of getting the Article 463 answer first and spending zero design and engineering until we have it?

## What gets cut first
P0 #4, Pickup check and mismatch refusal. P0 #3 already puts the verified photo, plate, color and model on Dana's screen in large type and keeps it offline, which covers most of the value of comparing the car. What #4 adds is a no-charge refusal, a review queue, a "which mismatch" survey, rebooking and a no-show margin that section 8 has not defined. That is an ops and dispute system, not a screen, and it is backed by one Kazakh review (R7). Cut it to a "Report a different car" link into existing support for v1, and promote it once the mismatch rate from internal data justifies it.

## One question I'd ask the PM in the room
If you could only change the existing Intercity order flow (no new driver posting product), would marking an order as shared or private and showing the co-passenger count and plate before the passenger accepts solve R4, R7 and R16, and if not, what specifically requires a separate seat marketplace?
