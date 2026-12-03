# Director Review

**Document:** prd/prd-v3.md
**Reviewer:** Director of Product
**Date:** 2026-12-03

## Scope verdict
Needs trimming. Five P0s is within the limit on paper. In practice it is a three-party negotiation engine plus a mocked trip, and the most differentiated feature sits in P1.

## The strategic story in one sentence
For women commuting between Islamabad and Rawalpindi whose fares rose up to 35% in 2026, inDrive Pool turns its existing licensed drivers and bid mechanic into a per-seat shared commute that costs 30 to 40% less than solo and is safer than a stranger's car from a WhatsApp group, which inDrive can launch now because Careem has left and inDrive already owns the supply.

I could write that sentence, so the story exists. But I had to build it myself. "Why us" (existing supply, bidding, licensing under P17) and "why now" (the 2026 fuel spike, Careem's exit, P11 and P16) are spread across sections 1, 2, 6 and 7. Neither is stated anywhere as a claim. A judge scoring business impact reads section 1 and finds "The pitch's story is wrong" before finding a reason inDrive should win. Put the four answers in the first paragraph of section 1.

## Prioritization concerns
- **The P0 list comes from the Brief, not from the problem.** Section 5 opens with "The Brief's seven must-haves map onto five P0 journeys." That is a mapping exercise, not prioritization. Then section 7 admits it: "Respect the scope lock over following the evidence fully." You wrote a PRD whose evidence section argues against its own P0 list. The scope lock is your team's own decision, not a constraint from outside. You are allowed to change it, and the document gives you every reason to.
- **"Ride again tomorrow" is P1, yet it carries your primary trust argument and your key metric.** Section 2: "Familiarity, not features, is what made shared rides feel safe" (4 sources). Section 3, metric 3: "This is the metric the evidence cares most about." Section 7: "the first thing built after the hackathon." So the best-evidenced mechanism, the metric you care most about, and the strongest innovation story for judges (a recurring women's commute pod, not a one-off pool) are all deferred to a screen-only mock. Meanwhile per-rider payment, which section 2 says has "zero sources" for its pain, holds a P0 slot. That ordering is backwards.
- **The counter flow is the most complex P0 and has the least evidence behind it.** CUJ #4 covers a proportional split by bid, reconfirmation by every rider, a drop to 2 with recalculation, a second counter, and a one-round cap "to avoid an endless loop." Every step is a chance for a pod to fall apart, and metric 2 (60% matched within 5 minutes) pays for each of them. No source says riders want to negotiate a shared fare. Cost evidence supports "cheaper," not "bid." The innovation pitch leans on per-seat bidding, and so does the feasibility risk. Decide which one you are optimizing for.

## Where the problem and the solution do not match
The problem in section 1 is cost plus fear of "getting into cars with strangers" (P2). Section 2 then says the fear is "mostly about who is driving" (P5, P6). The solution in section 4 answers it with "know exactly who is in the car, driver included." But showing the driver's photo, car, plate and rating before pickup is what inDrive already does on every solo ride. CUJ #3 presents adding the driver as a change from the Brief. To the rider it is table stakes, not a new safety feature. So against solo inDrive, the only safety addition is verified women co-riders, which section 2 calls "the smaller part of that fear." Against WhatsApp, the gain is the licensed driver. That is a real gain, but the deck does not lead with it. The honest match is this: the solution solves the cost problem fully and the safety problem only against WhatsApp, not against solo inDrive. Section 4 should say that in one sentence, not leave the reader to work it out from section 8.

## The question a harder boss will ask
If riders pay 30 to 45% less and drivers earn 15% more per hour, where does inDrive's margin come from? Rough illustrative arithmetic: 2.2 riders at a 37.5% saving gross about 1.38x a solo fare. If two pickups at up to 7 minutes each add 40% to a roughly 35-minute trip, the driver earns about the same per hour as solo before inDrive takes anything. Your own hypotheses only work together if detours stay small and the commission stays flat. Section 3 has no take-rate or contribution metric, and Q-B4 leaves it open. Business impact is a judging criterion, and right now the PRD cannot answer it.

## What gets cut first
P0 #5, "Ride and pay." Almost all of it is mocked already. Its payment half has no evidence of pain, and section 7 already narrowed it to "pay the driver in cash." Its one evidence-backed element, showing every rider the planned route (P6), fits on the CUJ #3 preview card as a static route line next to "your share." That frees capacity to promote "Ride again tomorrow" to P0, which is where the evidence says it belongs. If the team is squeezed even harder, the next thing to go is the counter. Ship accept or decline on the combined fare and leave the counter for the pilot.

## One question I'd ask the PM in the room
Section 8 says the deciding interview question is whether women will join a pool with a male inDrive driver. If most say no, which do you change first: the user (mixed-gender office commuters on the same corridor) or the supply (women drivers, Q-U2)? And does anything in today's P0 list survive that change?
