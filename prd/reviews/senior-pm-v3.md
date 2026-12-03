# Senior PM Review

**Document:** prd/prd-v3.md
**Reviewer:** Senior PM (peer)
**Date:** 2026-12-03

## Overall read
This is the most honest hackathon PRD I have read in a while. It corrects the team's own pitch with evidence (the Tripda story, the "trust, coordination, payment, matching" framing), it moves the driver into the trust layer because that is where women say the fear is, and section 8's "Pitch corrections" will save the team from getting caught out on stage. What holds it back is that the doc argues one thesis and prioritises another: sections 2 and 7 say familiarity (the recurring pod) is the best-evidenced trust mechanism and payment is not a reported pain, yet "Ride and pay" is P0 and "Ride again tomorrow" is P1. And for a 3-minute demo, nowhere does the doc say what the judges will actually see in the 90 live seconds. Fix the priority order, write the run sheet, and this is ready to circulate.

## CUJs that would be stronger sharper
- **Current (P0 Match, line 129):** "As that commuter, I want to be grouped with up to 2 riders on my corridor at about my time, with an option for women-only co-riders, so a pod actually forms"
  **Sharper:** "As a teacher leaving Blue Area at 8:30 on a weekday, I want inDrive to find one or two other women whose pickups add no more than 7 minutes to my trip, within 5 minutes of tapping Find my pod, so I am not stuck choosing between a solo fare I cannot afford and a stranger's car from a WhatsApp group."
  **Why:** "So a pod actually forms" is the system's outcome, not hers. The rewrite uses numbers the PRD already commits to (7-minute tolerance, 5-minute match metric) and names the alternative she is escaping (P2).

- **Current (P0 Ride and pay, line 132):** "...and pay only my own share, so I know when I am picked up and nobody argues about money"
  **Sharper:** "As a rider in a confirmed pod, I want to see my own pickup time and the planned route, and see the car on that route as we drive, so I notice at once if the driver leaves it."
  **Why:** "Nobody argues about money" invokes a pain your own section 2 says is not in the evidence (G, Q-U5). Route diversion is in the evidence (P6). Lead with the evidenced outcome; payment becomes a line inside the CUJ, not its reason to exist.

- **Current (P0 Driver offer, line 131):** "...accept or counter the total, so a pooled trip pays me more than a solo one"
  **Sharper:** "As an inDrive driver waiting near Blue Area at morning peak, when a pod card appears, I want to see in one glance whether three pickups with 9 added minutes pay more per hour than my usual solo run to Saddar, so I can accept or counter before another driver takes it."
  **Why:** The decision he makes is per hour versus solo, under time pressure. That is what metric 4 measures and what P3 ("your fuel costs more than the fare") says he cares about.

- **Current (P1 Repeat, line 133):** "As a rider whose pod worked, I want to tap 'Ride again tomorrow' and keep the same co-riders..."
  **Sharper:** "As a rider getting out at Saddar after a pod that went well, I want to tap 'Same pod tomorrow, 8:30' and have the same two women and, if possible, the same driver held for me without bidding again, so by Friday I am riding with people I know, not strangers."
  **Why:** It names the moment (end of trip) and the outcome the evidence supports (familiarity felt safe, P1, P4). It also forces a product decision the current CUJ skips: does the repeat pod reuse yesterday's agreed fare, or does everyone bid again?

- **Current (P1 Safety in ride, line 135):** "As a rider, I want live trip sharing with a family member and an in-ride safety button"
  **Sharper:** "As a student whose parents worry about her commute, I want to send them a live link to my pooled trip when I get in, so they can see where I am without calling me every ten minutes."
  **Why:** It has no "so" clause today. P7 ("Safety is very important to my parents") gives you the exact person to write it for.

## Specificity gaps
- **Fair Split has no rule (lines 134, 238).** Each rider names her own seat price, and the driver's total is split by bids. So why would her price drop when a third rider joins? Either the driver's combined fare is fixed and split (then per-seat bidding is cosmetic), or the total is the sum of bids (then nothing drops). This is the deck's "signature demo moment" and a judge will ask. Write the formula, for example: "Combined fare = max(sum of bids, driver's ask). When a third rider joins, the driver's ask for the pod rises by less than her bid, and the difference is returned to the first two riders in proportion to their bids."
- **"Solo: Rs X" and "Suggested seat price: Rs Y" (line 163).** For a demo on sample data, pick the numbers now. A Blue Area to Saddar solo fare and a seat price at the low end of 30 to 45% off (as section 3 itself recommends) makes the screen and the pitch agree.
- **Q-P3 does not exist (line 153).** The suggested-price rule points to Q-P3, but section 8 only has Q-P1 and Q-P2. Add Q-P3 ("How is the suggested seat price calculated, and from what fare data?") or the "every ASSUMPTION maps to a question" promise on line 269 breaks.
- **800 m or 1 km?** Line 99 and go/no-go 1 use "about 1 km and 15 minutes"; matching rule (line 173) and must-have 2 use 800 m. The Brief has the same split. Pick one and use it everywhere, or say the clustering check deliberately uses a looser radius than the match rule.
- **"Verified" badge (lines 130, 184).** Verified what: phone number, national ID, selfie match, employer? It is mocked, but it is the core of the trust promise. Say what the label claims, and mark the method as an ASSUMPTION, so nobody on stage implies a check that does not exist.
- **"Within a few minutes" (lines 181, 198).** Section 3 already says 5 minutes for a match. Use 5 minutes in CUJ #2's success line, and give the driver-acceptance timeout a number too (for example, 3 minutes, then offer solo).
- **"She bids far below the suggestion" (line 166).** How far? Set a threshold (for example, more than 30% below) so the warning has a trigger the prototype can implement.
- **Off-route state (line 207).** The rider sees the car off the line, then what? Showing deviation with no action is anxiety, not safety. Name the threshold (for example, 500 m off route for more than 1 minute) and the single action she gets, even if it is just "Share trip with family" in the demo.
- **"6 of about 20 sources give specific figures (P1, P2, P4, P7)" (line 79).** Four IDs for six sources. Either list the six or say "4 source IDs, 6 articles."

## Evidence that should have made it in
- **"sharing a cab with other women meant the cost was divided." (Ayesha Khan, SheKab rider, Dawn 2017).** This is the closest first-person quote to your exact product: women, shared, cost. And SheKab was a **monthly subscription** at about Rs8,000 that was still listed in 2024. That is the only evidence of willingness to pay for a *recurring* women-only shared commute, which is direct support for promoting the repeat pod and for a weekly-pod price as a later business model (Q-B4).
- **"Admins often play a vital role in managing trust, setting rules, and removing problematic members." (APP, P1).** The WhatsApp workaround already has a trust layer: a human who can remove people. Your product has no equivalent. A "Never match me with this rider again" action after the trip (fold it into the P1 Rate CUJ) is the in-app version, and it costs almost nothing to show on one screen.
- **"some users want community-created safety guidelines, especially to support women participants" (APP, P1).** It is in your evidence index summary but never used. It supports a short pod code of conduct on the preview screen, which is cheap and directly answers a stated ask.
- **Many professionals find WhatsApp carpools "more reliable than waiting for cabs or struggling with overbooked ride-hailing apps during rush hours" (APP, P1).** This is a supply argument you are not making: at peak, ride-hailing runs short of cars, and a pod moves three riders with one car. That gives inDrive a reason to want Pool beyond rider savings, and it softens the cannibalisation guardrail.
- **inDrive Pakistan already says ride-hailing offers "access to safer mobility choices for women" (Dawn, 10 May 2026).** The company has made this claim in public. Put it in section 1 or the pitch: Pool is a way to back up a claim inDrive already makes, under FOSPAH scrutiny (P6). That is the framing an inDrive judge will respond to.
- **Sundus Bangash, a teacher on this exact corridor, Rs10,000 to about Rs7,000 a month (P4).** You cite it, but the demo hook still uses the composite "junior analyst, 14 km." Open the pitch with the real teacher and the real numbers. It is the strongest 20 seconds you have, and it is evidence, not a persona.

## The section that needs more
**Section 6, specifically the demo.** Section 6 is careful about what is real versus mocked, but it never says what the judges see. The Brief gives you 1:30 live: Share ride, bid, verified pod, driver accepts, third rider joins, Fair Split drops, rebook screen. The PRD has five P0 CUJs with counters, re-forming pods, cash at drop-off and off-route states, which will not fit in 90 seconds. Add a short "Demo run sheet" subsection:

| Time | Screen | CUJ | What the judge should take away |
|---|---|---|---|
| 0:00 to 0:20 | Share ride on, solo Rs [n] vs seat Rs [n], women-only on | #1 | She sets her price, and it is clearly less |
| 0:20 to 0:40 | Pod found, 2 women, then driver card with plate and rating | #2, #3 | She sees everyone in the car, driver included |
| 0:40 to 1:00 | Driver view: pod card, per-hour vs solo, Accept | #4 | The driver earns more, so supply shows up |
| 1:00 to 1:15 | Third rider joins, Fair Split drops her share | Fair Split | Pooling pays off |
| 1:15 to 1:30 | Planned route, then "Same pod tomorrow" | #5, Repeat | It becomes a known group |

Fill in the sample names and fares so the vibe-coder builds exactly this path. Then everything in section 6 not in the run sheet (counter loop, cancellation re-form, off-route state) is labelled "built, not demoed," and the team knows where to spend the last hours.

## The trade-off the PRD glossed over
Section 7 is better than most: "Existing male drivers over women drivers" is uncomfortable and honestly stated. Two lines are still written for comfort.

**1. "Respect the scope lock over following the evidence fully."** The scope lock is the team's own plan, written before the research came back. This line makes it sound like an external constraint. The real choice is: "We are making payment a P0 journey, which no source reports as a pain, and the recurring pod a P1 screen, which is the best-evidenced trust mechanism. We are doing this because ___." If there is no good reason to fill the blank, swap them: make "Ride again tomorrow" a P0 screen (it is already the closing shot of the Brief's demo) and reduce payment to one line inside CUJ #5 ("Pay Rs W to the driver, cash"). That costs nothing in build time, since both are mocked.

**2. Per-seat bidding is kept "as is" (line 229) with no trade-off at all.** Bidding is inDrive's identity, but with three riders it creates a counter round where any one rider can drop and collapse the pod (line 197 already caps counters to stop the loop). The precedents that worked on this corridor ran on fares agreed in advance (RASAI, P4) or a fixed monthly price (SheKab, P7). Nothing in the evidence says riders want to bid for a shared seat. Write it out: "Per-seat bidding over a fixed seat price. We keep bidding because it is inDrive's core mechanic and the pitch's differentiator. We accept that every counter is a chance for a rider to leave, which will lower pod completion (metric 2). If pods fall apart at the counter step in the pilot, a fixed suggested seat price is the fallback."

## One change that would most elevate this PRD
Make the priority order match the evidence and the demo. In section 5, move "Repeat / Ride again tomorrow" from P1 to P0 (screen only, as now), rewrite the P0 "Ride and pay" CUJ around route visibility rather than "nobody argues about money," and replace the first trade-off in section 7 with the explicit swap described above. Today a reader finishes section 2 convinced that familiarity and driver visibility are the story, then finds the P0 list led by the Brief's original features. Once the P0 list says what section 2 says, a senior reader can see that the evidence drives the product, which is the main strength of this doc.
