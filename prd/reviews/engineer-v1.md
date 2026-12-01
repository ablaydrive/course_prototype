# Engineer Review

**Document:** prd/prd-v1.md
**Reviewer:** Skeptical Engineer
**Date:** 2026-12-01

## Buildability verdict
Needs rework. The UX is specified well, but the money flow, the enforcement model behind the core promise, and the build scope are missing.

## Top 3 things that will break
1. **The money flow does not exist on the page, and half the P0 edge cases depend on it.** CUJ #3 shows a "total price," CUJ #3 and #4 say she "is not charged" on mismatch or no-show and can "cancel free of charge," and section 7 says "Free at launch." Nowhere does the PRD say whether Dana pays in cash to the driver at pickup or pays in-app. If it is cash, "not charged" and "free cancellation" mean nothing and there is no cost to a no-show on either side. If it is in-app, you need card authorization holds at booking, capture at "This is my car," partial refunds when one of three seats cancels, payouts to private drivers, and a payment provider integration in Kazakhstan. That second path also makes inDrive the party that collected money for a paid intercity seat, which is the exact act M13 shows being fined under Article 463. "Free at launch" also does not make payments free: someone pays processing fees with zero commission to cover them. This decision changes the backend, the legal answer, and the timeline, and it is not on the page.

2. **The headline promise is a UI banner, not a system guarantee.** CUJ #3 shows "The driver cannot add passengers who are not on this list." Software can only stop in-app overbooking. It cannot stop Nurlan from taking a cash passenger from the roadside, which is how R4, R6 and R10 happen today. Section 8 admits this ("The pickup check catches car swaps but not an extra passenger picked up mid-route"), yet the banner ships in P0 as a flat statement. Verification has the same gap: section 7 verifies photo and car "before a driver can post a trip," but R7 is a different person driving a verified account. A one-time check at onboarding does nothing about substitution on the day. The only day-of control is Dana visually comparing a photo to a face in the dark (M6), triggered when the driver taps "Arrived," which is self-reported with no stated geofence. In production this produces a confident promise, a support queue of "the app said no extra passengers," and no data to adjudicate any of it.

3. **This is a second marketplace, not a tab.** Current Intercity, as the PRD's own open questions imply, is an order flow where shared and private orders already exist. The PRD designs driver-posted scheduled inventory with passenger search, which is the BlaBlaCar model. That needs: a trip and seat inventory service with transactional reservation (two passengers tapping "Book" on the last seat, multi-seat bookings in P1, a seat held while payment is pending), a trip state machine with at least eight states and driver edits that cascade notifications and free-cancel rights to every booked passenger, a route and date search index with pickup-point geocoding, and route matching rules (does an Astana to Shchuchinsk trip show for Astana to Kokshetau, since one is on the way to the other?). None of this is acknowledged. The PRD has no timeline or team size, so I cannot say it is wrong, but four P0s on top of a new inventory model is a quarter of work, not a sprint.

## Vague spots that hide design decisions
- "Driver photo and car (model, color, plate) are verified." Verified by whom and how? Document upload with manual review, plate OCR, registry lookup, liveness selfie? Once at signup or per trip? Section 8 asks how many drivers are verified today, which suggests nobody knows if the verification pipeline exists for this driver type.
- "The trip is flagged for review." Review by whom, with what SLA, and what is the outcome for the driver? This is a human ops queue with a policy behind it. It is also an abuse vector: "This is not my car" is a free, unverifiable cancel button for a passenger who changed her mind, and the PRD gives no way to tell the two apart.
- "The app shows a suggested per-seat range for that route." Computed from what? Section 8 says there is one per-seat data point (R15). A route-level price model with no training data is either a hard-coded table per route or a guess derived from private-order fares, and each has different consequences for undercutting (R5).
- "She can tap 'I can't find the car' to call through the app." This is masked calling (VoIP or a telco number-masking provider). It is in a P0 edge case, while in-app messaging is only P1. Pick one; masked calling is the heavier integration.
- "Treated as a driver no-show" after "a set margin." No-show by what signal? If "Arrived" is a driver tap, the driver can tap it from 2 km away. You need GPS geofencing at the pickup point, which requires pickup points stored as coordinates, not text.
- "Every change is pushed to booked passengers." Push only, or SMS fallback? Intercity departures happen at bus stations and on highways with weak signal; a push that lands after departure is not a notification.
- "The confirmation, plate and driver photo stay available offline." Fine, but then the co-passenger list she sees offline can be stale, which undercuts the whole "you know who is in the car" promise. Decide which data is authoritative when offline.
- "Share of passengers who ... call the driver before booking." Calls happen off-app on personal phones. You cannot measure this metric unless the only call channel is the masked in-app one, which is not in scope as such.

## Hidden complexity
- **Showing co-passenger first name and photo to anyone who searches a route.** That is a public, searchable list of which woman travels where and when, published before anyone books. It is a stalking vector against Dana herself, needs a consent step, and touches Kazakhstan personal data rules. The PRD treats it as a display field.
- **Seat count edit rules.** "Allowed only upward to the car's limit" requires knowing the car's seat count from verified data, plus notification and free-cancel logic on every edit. Departure time edits add time-window policy that section 8 has not decided.
- **Driver onboarding for a new driver type.** Nurlan is a private owner, not a professional driver. Does he go through the existing Intercity driver registration, document checks and access fee? If yes, the fee and legal status are the same ones R12 and M13 say drive him away. If no, it is a new onboarding flow.
- **Rebooking on cancel (P1) and "show other trips" (P0).** Fine as a list. Automatic rebooking with payment transfer is a separate project.
- **Support taxonomy for success metric 1.** Complaints per 1,000 trips for "unannounced extra passengers" and "driver/car mismatch" require support tickets tagged with those reasons today. If the tags do not exist, there is no baseline and no way to read the metric for months.
- **Two flows, one supply.** Private Intercity stays alongside (must-have 6). The same driver can hold a private order and a posted seat trip for overlapping times. Nothing in the PRD prevents double-commitment across the two systems.

## Dependencies this PRD silently assumes
- A payment provider and payout path in Kazakhstan for private drivers, or an explicit decision to stay cash-only.
- A driver and vehicle verification pipeline (document review, likely a manual ops team) that covers private car owners.
- A legal opinion on Article 463 (M13) before launch. Section 8 names it as the biggest risk but nothing in the plan is gated on it. It needs to be a go or no-go gate, not an open question.
- Masked calling or in-app chat infrastructure.
- A human review and dispute team for mismatch flags and no-show claims, with policy for driver penalties.
- Support ticket tagging that can produce the metric 1 baseline.
- The existing Intercity driver access fee or subscription model in Kazakhstan, which the seat product either inherits or must bypass (R12 is the Pakistan analogue).
- Push notification delivery reliable enough to carry a "your car changed" message before departure.

## One question I'd ask the PM in the room
When Dana taps "This is not my car" or the driver does not show, what exactly happens to her money: has she paid in-app, paid nothing yet, or does she pay the driver in cash, and if inDrive holds the money, who confirmed with legal that collecting payment for a per-seat ride by a private driver is allowed after M13?
