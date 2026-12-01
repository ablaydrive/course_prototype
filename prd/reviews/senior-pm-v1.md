# Senior PM Review

**Document:** prd/prd-v1.md
**Reviewer:** Senior PM (peer)
**Date:** 2026-12-01

## Overall read
This is an unusually honest draft. Every claim carries a citation, the weak evidence base is stated up front (section 2, "What this tells us"), and the out-of-scope list explains each cut. The P0 flows in section 6 are concrete enough to prototype. What holds it back: section 3 has no numbers and no decision attached to them, section 7 skips the two trade-offs that will cause the most argument in review (co-passenger privacy and fixed price versus inDrive's bidding model), and the legal risk in section 8 is described as "the single biggest risk" but has no gate. Fix those three and this is ready to circulate.

## CUJs that would be stronger sharper
- **Current:** "As Dana, I want to search my route and date and see each trip's free seats, per-seat price, pickup points and already-booked co-passengers before I book"
  **Sharper:** "As Dana, the evening before I take my child from Astana to Kokshetau, I want to see how many people are already booked, who they are and where each gets on, so I can book a seat without phoning the driver to ask."
  **Why:** The current version is a field list. The sharper one names the situation and the workaround it replaces (the phone call, R16), which is what success metric 2 measures.
- **Current:** "As Nurlan, I want to post a trip I am taking anyway with departure time, number of free seats and a price per seat"
  **Sharper:** "As Nurlan, when I already know I am driving to Kostanay on Saturday, I want to post my free seats in under a minute and see a per-seat price that covers my share of fuel, so I can fill the car without a day of WhatsApp calls."
  **Why:** His two stated jobs are cost recovery and no coordination overhead (R2, M22, M12). The current CUJ describes a form, not his outcome. Note it still cannot answer his biggest fear (the fine, M13); say that explicitly in the description column rather than leave it implied.
- **Current:** "As Dana, I want to compare the arriving car and driver with the app and refuse a mismatch with one tap, without paying"
  **Sharper:** "As Dana, standing at the pickup point with my bag, when a car pulls up whose plate does not match my booking, I want to refuse it with one tap and see the next trip on my route, so I am not stuck at the roadside or pressured into the wrong car."
  **Why:** The outcome that matters is "not stranded" (M6 was left at the roadside at night). The current CUJ ends at the tap.
- **Current (P1):** "As Dana, I want to book more than one seat, or the whole back row, in one booking"
  **Suggestion:** The evidence for this (R15, 21,000 tenge for the back seat) is the only passenger willingness-to-pay signal in the research. Consider promoting it to P0, or say in section 7 why the one behavior people already pay for is deferred.

## Specificity gaps
- "Driver photo and car (model, color, plate) are verified" (section 7, must-have 3). Verified how, and by whom? Is this inDrive's existing driver document check, a new check, or a selfie match at posting time? The answer decides how much supply the gate removes (open question in section 8) and whether it catches the R7 swap at all. Name the mechanism.
- "The app shows a suggested per-seat range for that route" (CUJ #2). Suggested from what? With no internal data and one price point in the evidence (R15), say where the range comes from at launch or move it to section 8.
- "Nurlan publishes in under a minute" (CUJ #2, success). Good that it is a number, but nothing in the evidence supports one minute. Label it a target, not a finding.
- "every change is pushed to booked passengers" (must-have 1). Push notification, SMS, in-app only? If Dana is offline (CUJ #3 already covers offline), does she learn about a new co-passenger before pickup? Specify channel and timing.
- "window set by policy (window TBD, section 8)" and "margin TBD, section 8" (CUJ #3, #4). Fine to leave open, but propose a starting value (for example, free cancel if the co-passenger list changes within 2 hours of departure) so reviewers react to a number instead of a blank.
- "Driver cancels: she is notified at once and shown other trips." This is the R9 and M3 pain. "Shown other trips" is a list; the P1 CUJ promises "get rebooked." Pick one for MVP and state it.
- "Seat in a shared car" entry point (CUJ #1). How does it sit next to today's Intercity order flow, where the passenger proposes a price? A sentence on navigation and naming would prevent a long design debate.

## Evidence that should have made it in
- R14: "I'd like an option or a service to be added which allows the driver to share a location that he/she is heading to." This is a user describing your solution unprompted (driver posts route, passengers join). It is snippet-only, but it is the closest thing to a direct feature request in the research and belongs in section 2.
- R18: inDrive's Algeria X post says passengers "pay only for their" seat. inDrive may already run a per-seat model in another market. That is either prior art to learn from or a contradiction to resolve, and it should be in section 8 as an internal question ("what did per-seat look like in Algeria and how did it perform?").
- R1 replies: "индрайвер и позиционирует себя ни как такси, а как сервис попуток" and R8: "идея этого сервиса же заключалась в том, что везут попутно". Some users believe adding passengers is the intended behavior. That reframes the problem from "drivers misbehave" to "the product never told anyone whether a ride is private or shared," which is exactly what your fixed seat count and private-versus-seat split fix. Use it in section 1 to sharpen "why nobody has solved it."
- M11: "many people create a ride in the last moment." Supply on BlaBlaCar India is last-minute. Your JTBD says "today or this week," and Dana's persona assumes planned family visits. If drivers post late, Dana sees an empty list the evening before. Add this to supply viability risk.
- M3: the parent stranded the day before asks for fines on cancelling drivers. Relevant to your P1 reliability CUJ and to the cancellation policy question; it is first-hand evidence for driver-side penalties, not only rebooking.
- M12: the driver on the phone the whole trip ("Безопасность – 0") is cited in section 1 as a pain, but no requirement or out-of-scope line addresses it. Either say it is out of scope or say why the product does not touch in-ride behavior.

## The section that needs more
**Section 3, Goals & Success Metrics.** It does the least work relative to its importance. Three specific additions:
1. **A target, even as a placeholder tied to a baseline.** For example: "Complaints about unannounced passengers or driver/car mismatch per 1,000 trips at least 50% below the current Intercity baseline on launch routes, measured over the first 8 weeks." The number can change once section 8 data arrives, but a number gives reviewers something to argue with.
2. **Fix the comparison in metric 1.** Comparing shared-seat trips to all current Intercity trips mixes private and shared rides. Compare against current Intercity trips that carried more than one passenger booking on the same routes, or state why the broader baseline is acceptable.
3. **Make metric 2 measurable.** "Share who call the driver before booking" only works if the call goes through the app. If calls happen on personal phones, you cannot see them. Either route calls through the app (your must-have 5 implies this) and say so, or swap the metric for "share of bookings with no pre-booking chat or call."
4. **Add a guardrail.** You name cannibalisation of private Intercity in section 8 but do not measure it. Add "private Intercity orders and driver earnings per trip on launch routes do not fall more than X%."

## The trade-off the PRD glossed over
Section 7 is honest about what it lists (certainty over supply, free over revenue). Two harder trade-offs are missing:

- **Co-passenger visibility versus Dana's own privacy.** The product shows first name and photo of everyone booked to every searcher (CUJ #1). Dana is also a co-passenger to someone else. A woman travelling alone is now visible by name and face to any stranger searching the route, before anyone is verified as a passenger. The PRD treats transparency as pure upside. Write the real trade-off: "We show co-passenger first name and photo to people who have booked, and only count and gender-neutral seat info to searchers," or "We show photos to searchers and accept that some women will not book because of it." Either is defensible; silence is not.
- **Driver-set fixed price versus inDrive's passenger-bids model.** The PRD frames this as "driver-set over platform-set," but the real alternative at inDrive is the passenger proposing a price. Dropping that for seats is a departure from the core product mechanic and from the R15 case, where the conflict was precisely about who sets seat prices on a route. Say why fixed driver pricing beats bidding here (comparability across trips on one list, no negotiation per seat) and what you lose.

A third point belongs in section 7, not only section 8: **you chose Kazakhstan, the one market in the evidence where your supply is a fineable offence (M13).** "Kazakhstan only" is presented as the evidence-rich choice. It is also the legally riskiest. Write it as a trade-off: "We start where the evidence is strongest and accept that a negative legal answer stops the launch."

## One change that would most elevate this PRD
Add a short "Go/no-go before build" block at the top of section 8 with three gates and a stop condition: (1) legal opinion on Article 463 for per-seat cost-sharing rides booked through inDrive, launch blocked if paid seats by unregistered private drivers are fineable with no workable framing; (2) the internal baseline for complaints about unannounced passengers and driver/car mismatch per 1,000 Kazakhstan Intercity trips, project paused if it is below a threshold you name; (3) one week of interviews at Astana intercity stands confirming that the phone call about co-passengers (R16) happens in practice. Right now the PRD says the evidence is weak, the problem may be small, and the supply may be illegal, then specifies the build anyway. Gating the build on those three answers turns that honesty into a plan a senior leader can sign.
