# Director Review: Prototype

**Document:** prototype/index.html, measured against prd/prd-v2.md
**Reviewer:** Director of Product
**Date:** 2026-12-01

## Scope verdict
Mostly tight. All four P0 CUJs are present. Nothing from the P1/P2 graveyard was built: no dispute queue, no geofence, no masked calling, no Morocco, no driver-posted seats. The problem is framing, not features. The prototype carries per-seat pricing and a driver-side "trip with seat inventory" that make the v2 bet look like the v1 marketplace again.

## The bet as the prototype tells it, in one sentence
Dana picks Private or Shared before she publishes (line 319 to 330, no default, publish blocked at line 356), and every offer shows the ride type, who the app knows is in the car, the plate, and the driver's record (line 398 to 428) before she taps Accept.

That holds up. It is the v2 bet, and the first screen leads with it. Credit where it is due: the required choice with no default, the explanation line (line 330), and the privacy disclosure before publishing (line 337) are exactly what section 6 specifies.

## Prioritization and scope concerns
- **Per-seat pricing is back, and the PRD explicitly removed it.** The v2 changelog says "Suggested per-seat price range removed", and section 7 says "Prices stay comparable only by total, not per seat." The prototype computes and shows a per-seat price in seven places: the order form (line 308, 346), the offer header (line 389), every offer card (line 404, "/ seat"), the trip card (line 513), the driver's order list (line 654) and the driver's offer screen (line 700). This is not cosmetic. M13 is a driver fined for a per-seat paid ride. A screen that prints "4,500 ₸ / seat" next to a verified driver badge is the exact framing gate 1 is asking legal about. Remove every per-seat line before anyone outside the team sees this.
- **The driver view reads like a seat marketplace.** "Your trip Astana to Kokshetau, Sat 08:00" sits at the top of the driver's screen with a seat map (line 641 to 643), and orders are listed against it with per-seat prices (line 654). The section 3 CUJ copy "Add to your trip" is right, but the persistent trip card with seat inventory presents as built something section 8 lists as an unresolved engineering dependency: "whether current Intercity can link several accepted orders to one driver trip." A VP will look at this and see the P2 product. Make the driver screen start from the order, as today, and show the seat counter only inside the offer step (line 685 to 690 already does this well).
- **Small P1 creep, plus one built nice-to-have.** "Driver cancels" puts her straight back on a fresh offer list (line 572 to 579), and "Find another driver" appears after a no-penalty cancel (line 492). Section 6 only says "her order is reopened to other drivers." Showing new offers instantly is the P1 Reliability CUJ ("offered other drivers on my route at once"). The pickup-order sheet (line 434 to 443) is a section 7 nice-to-have. Both are cheap and harmless, but label the rebooking as P1 in the demo so nobody assumes it is committed.

## Where the prototype and the PRD do not match
- **The private-ride pricing is invented.** Private offers are priced at `o.price + d.price + 6000` (line 372). Her 9,000 ₸ private order gets counters of 14,500 to 16,000 ₸. No evidence in the PRD supports a 6,000 ₸ private premium, and section 8 lists shared versus private pricing as an open research question. In an interview this will drive the answer: people will choose Shared because the mock made Private expensive, and we will read that as a preference.
- **The two views contradict each other.** On the passenger side Yerlan (Camry, 123 ABZ 01) has one co-passenger, Aigerim (line 191 to 192). On the driver side the same car and plate have Aigerim plus "Timur" (line 224 to 226), and Timur is also the name of a different driver (line 197). Dana's order flows into the driver list (line 646 to 648), but a driver accepting her does nothing on the passenger side. Anyone who toggles roles in a demo will catch this in thirty seconds, and the whole pitch is "the app tells you the truth about who is in the car."
- **The driver photo is an emoji.** Section 4 makes "verified driver photo" the answer to R7 ("a different driver arrives in a different car"). Line 191 to 198 and line 401 use emoji avatars. You cannot test whether a photo plus plate builds trust with a cartoon. Use real-looking stock photos.
- **Missing P0 edges, minor:** an unverified driver is never shown being blocked from offering (CUJ #3 edge), and the driver-side car change (CUJ #3 edge) exists only as a passenger-side simulation (line 562 to 570). The route picker offers Almaty and Karaganda (line 180) while the banner says "Kazakhstan launch routes only" (line 169). Limit it to the two candidate routes.

## The question a harder boss will ask
Gate 1 says that if legal rules against shared seats, "only the private label and driver/car display go ahead." Where is that version in the prototype, and is it still worth building?

## What gets cut first
If the demo has to shrink, cut the event simulator's "Co-passenger leaves" and "Go offline" buttons (line 532 to 536) and the pickup-order sheet. Keep "Co-passenger joins", "Driver changes car" and the two report buttons. Those carry the R4 and R7 story. The rest is edge-case polish that pulls attention away from the offer card, which is where the decision gets made.

## Would it convince leadership or win at an Astana stand?
Leadership: close. The flow is coherent and the scope is disciplined. A skeptical exec will poke the "/ seat" prices first (legal), then the role toggle inconsistency (credibility), then ask for the private-only fallback (gate 1).

Astana stand: not yet. The prototype is in English (line 2, all copy). Gate 3 is one week of interviews with Kazakh passengers. Dana's quotes in the research are in Russian. An English prototype at a taxi stand tests reading comprehension, not the product. It also has no "today" baseline, so you cannot see whether the label changes anyone's choice, and that is the exact question gate 3 asks.

## Demo-readiness and the single change
Demo-ready for an internal walkthrough after two fixes: remove all per-seat prices and reconcile the passenger and driver mock data. Not ready for gate 3.

The single change that most improves the decision: **turn it into a gate 3 instrument.** That means Russian copy, plus a toggle that shows today's Intercity offer card (price, driver, car, no ride type, no co-passengers) next to the v2 card for the same driver. Gate 3's stop condition is "if most passengers say they already know the ride type." Only a side-by-side lets the interviewer watch whether the label changes what she taps. Without it, the prototype shows the feature. It does not test the bet.

## One question I'd ask the PM in the room
If you showed a woman at the Astana stand today's offer card and this one for the same driver at the same price, what would she have to do differently for you to call gate 3 a pass, and does this prototype let you observe it?
