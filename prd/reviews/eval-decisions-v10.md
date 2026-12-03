# Eval: Decisions behind prototype v9 and v10, and the v10 council

**Evaluator:** independent eval agent (not a fourth reviewer)
**Date:** 2026-12-03
**Inputs:** prd/prd-v4.md, research/evidence-pakistan-commute-carpool.md, research/hackathon-brief-indrive-pool.md, prototype/ds-audit-v9.md, prototype/index-v10.html, prototype/index-v11.html (local WIP), the three v10 reviews and the synthesis.
**Line numbers** refer to index-v11.html unless marked v10. v11 differs from v10 only in the map, route and title, so v10 review line numbers are off by about 1.

**The yardstick.** The demo is 90 live seconds (PRD run sheet, prd-v4.md lines 352 to 361; brief "3-minute demo", Live 1:30). Judges are inDrive people who know the real app. A change is worth making before the hackathon if a judge will see it in those 90 seconds or will ask about it in Q&A. Everything else is post-hackathon.

**Legend.** Cost: S = under 30 minutes, M = 1 to 3 hours, L = a day or more. Demo = does it change what a judge sees or asks in the 90 seconds.

---

## Part 1. The eight decisions

| # | Decision | Verdict | Reason (evidence) | Cost | Demo |
|---|---|---|---|---|---|
| D1 | inDrive DS tokens and type scale; women-only pink the only off-palette colour; Inter fallback for licensed fonts | **KEEP** | Judges know the app; native look is the point of v9 (ds-audit-v9.md table). Pink is already reduced to tags and avatars, the women-only switch uses the brand track (line 561 overrides the pink switch at 417). Leftovers (amber warning, 6/7/9/13 px paddings, Google Fonts link at line 9 against CLAUDE.md rule 3) are invisible on a projector; if venue wifi fails the page falls back to a system sans, not a broken layout. | S (bundle or drop the font link) | No |
| D2 | Pool as a tariff in the real order screen; Pool card on Home as a second entry | **KEEP** | Pool above Economy PKR 1,200 is the clearest cost moment in the build (lines 1256 to 1259), and cost is the best-supported pain (evidence lines 64 to 67, 76; PRD CUJ #1 line 198). All three reviewers credit it. The Home card is a 2-second pass; the commute cell (line 1226) is the right entry for a repeat commuter (PRD line 203, E1). Do not spend time adding a price to the Home card. | none | Yes |
| D3 | Women-only as a switch row in the order footer, replacing auto-accept, locked behind ID, default off | **KEEP placement, CHANGE copy** | Placement matches PRD CUJ #2 ("visible at booking, not buried", line 295) and E13 (evidence line 59). Default off matches the v4 decision (PRD line 5). The subtitle "Only ID-verified women ride with you" (line 1261) is false the moment Imran arrives; the evidence names the male driver as the main fear (evidence lines 93, 114) and the PRD forbids implying otherwise (line 188, line 494). Side note: the auto-accept row you removed is the PRD's dispatch model (first driver to accept at the pod fare). Losing it is fine; women-only is the better use of the row. | S | Yes |
| D4 | Real parallel Bids screen ("Choose a driver") for pod offers, against the PRD's sequential dispatch | **KEEP the pattern, CHANGE the screen** | The pattern is what inDrive judges recognise, and the PRD's "offered to drivers in turn" (line 258) is a backend rule a judge cannot see. What a judge will see and ask is "who chooses for the pod" (Director, Senior PM). Answer it on screen in one line ("You choose for the pod. Usman and Hira get 2 minutes to review, leaving is free"), make "Your seat" the 32 px number instead of the pod fare (line 1492), rename "Accept" to "Choose Imran" (line 1500), and write the rule into PRD CUJ #3/#4 as a decision with its trade-off. Do not rebuild dispatch. | S to M | Yes |
| D5a | Boarding code | **KEEP** | It is part of the real "Driver is arriving" screen (the PM's own restructure list, synthesis item 3). Not a new safety claim. Per-rider codes are a build question, not a demo one. | none | No |
| D5b | Plate check and "Don't get in" | **KEEP, demote** | Answers route and driver complaints (FOSPAH, evidence line 49). Keep as a secondary "Doesn't match" text button inside the code row (Senior PM layout), not a centred card. Have it ready for Q&A. | inside D8 | No |
| D5c | Ammi live sharing, on by default | **CHANGE: default off** | Best evidence tie in the build ("Safety is very important to my parents", evidence line 60), but P1 (PRD line 204) and sending live location to a contact she never set up is a consent decision nobody made (Engineer). Flip `ammi: true` to false (line 843). | S | Low |
| D5d | Call 15 (Police) | **KEEP, as the native red row** | The real arriving screen has "Call emergency services" (synthesis PM finding, item 9). As a native row it claims nothing Pool-specific. As a 76 px tile next to "Share ride info" it shouts danger. Fix it in D8, do not cut it. | inside D8 | Low |
| D5e | Commute Circle (3-screen weekly setup) | **CHANGE: take setup off the demo path** | PRD CUJ #5 is one tap, screen-only (lines 342 to 348); metric 3 counts that tap. The setup screen invents "We'll confirm your seat at 9 pm" (line 1736), an undecided rule (Q-O4). Recurring co-riders are well evidenced (evidence lines 76, 102, 104; E14 monthly pods), so the closing "Same pod, every weekday" with the monthly saving is a good last frame. Make "Same pod tomorrow" go straight to the done screen; keep setup reachable but unused. | S | Yes (closer) |
| D6a | A woman driver (Sadia) in every offer list | **DROP** | P2 with unknown supply (PRD line 208, Q-D5 line 472); the only supply evidence is "No rides are ever available" (evidence line 38). It answers the PRD's top question (Q-U1, line 445) with sample data and contradicts the prototype's own "Your driver is most likely a man" (line 1345). Replace her with a male driver at the same +15% so the Bids screen still shows two offers. Keep the "Woman driver if available" preference only with a "Coming later" label. | S | Yes |
| D6b | Women-only fills instantly | **KEEP the data, CHANGE the narration** | The evidence says women-only fills less often (evidence line 95). Building a slow fill costs time and demo seconds. Have the presenter say "best case" on the flip, and have the no-pod screen ready for Q&A (lines 1450 to 1455). | none (script) | Yes |
| D6c | Co-riders join 1.6 s and 2.6 s apart | **CHANGE** | The run sheet gives Fair Split 20 seconds (PRD line 358). At 1.6 s the money shot is gone before the presenter finishes the sentence. With `?test=1` the panel and its "Next rider joins" button are hidden (line 1941), so the presenter has no manual control. Set both to about 4.5 s (lines 1366, 1385, 1439). | S | Yes |
| D6d | Offers expire in 15 s | **CHANGE to 45 s** | PRD driver response is 45 s (line 258); the driver view already uses 45 s (Engineer). At 15 s both offers expire while the presenter talks and the screen lands on "No driver took the pod yet". Change lines 1465, 1500, 1510. | S | Yes |
| D7a | Trip "Arrived at Saddar" button | **KEEP** | The presenter needs a forward button with the panel hidden. The footnote already says it is a prototype shortcut (line 1672). The Engineer's "skips remaining stops" is true and irrelevant to a demo. | none | Yes |
| D7b | "Cancel request" pill on Bids | **KEEP** | Native pattern, says "No charge" (line 1444), matches PRD free leave before the seat is final (line 251). | none | No |
| D7c | Back from Pod forming to Order keeps settings | **KEEP** | Removes a dead end; the toast says the rider left the pod (line 1442). No PRD conflict. | none | No |
| D8a | Restructure Driver coming on the real "Driver is arriving" layout | **KEEP** | It is the one screen that does not read as inDrive (Senior PM, PM check). The layout also carries the D5 fixes (code row, native emergency row, single cancel, Ammi as a cell). Seen for about 2 seconds in the demo, so it ranks below the price-story fixes. | M | Medium |
| D8b | Compact, schematic seat scheme | **KEEP** | The seat map sits on Pod forming (`podSeats`, line 1416), the 0:15 to 0:35 money-shot screen, and on review. A smaller flat scheme lets the meter, "Save 36%" and the seats fit above the fold together. Flat blocks, wheel icon for the driver (icon exists, line 791), initials only. | M | Yes |

### Decisions found in the code that the brief did not list

| # | Decision | Verdict | Reason | Cost | Demo |
|---|---|---|---|---|---|
| D9 | Default demo pod is mixed (Usman, Hira), women-only as one flip | **KEEP** | It is the v4 decision (PRD line 5) and the pitch correction "Lead with cost for every commuter" (line 491). The PRD run sheet (lines 355 to 361), which opens on Hina's women-only path, is the document that is wrong. Update the run sheet to the prototype's names and default path. | S (PRD edit) | Yes |
| D10 | Rider meter caption shows "pod fare PKR 2,040" | **CHANGE** | A number larger than solo next to her seat on the money-shot screen (Senior PM). Drop it from the caption. | S | Yes |
| D11 | Driver offer hero chip "+70% vs a solo trip" | **CHANGE to per hour** | CUJ #3 success is "pays more per hour" (PRD line 325); the honest number is PKR 2,344 vs 1,851 per hour, illustrative. +70% is the fare, ignoring 12 extra minutes (Engineer, Senior PM). | S | Yes, if the driver beat is shown |
| D12 | Panel copy "Pricing and matching are real" (line 776) | **CHANGE** | Matching is a first-fit loop over 5 hard-coded riders with no 800 m rule (Engineer). Say "Pricing is real; matching is scripted on sample riders." | S | Q&A only |
| D13 | "Sample data" note disappears with `?test=1` | **CHANGE** | PRD: "Show every pilot number as a hypothesis and every rupee amount as a sample value" (line 496). Add a small "Sample values" tag on the forming meter that survives test mode. The done screen already has one. | S | Yes |
| D14 | "Felt unsafe" opens the "Someone else got in" report | **CHANGE** | Wrong category for a harassment report (Engineer). Off the demo path, but the safety-complaints guardrail (PRD line 172) depends on it. | S | No |

---

## Part 2. Council recommendations (from the synthesis)

| Recommendation | Source | Verdict | Reason | Cost | Demo |
|---|---|---|---|---|---|
| Replace the Rio map | All three | **KEEP, closed in v11** | `map-isb.png`, OSRM road route and OSM credit are in v11 (lines 596, 1164, 1201). Push it. | done | Yes |
| Decide who picks the driver; say it on the Bids screen; write it into the PRD | All three | **KEEP** | See D4. One line of copy plus a PRD decision. Do not demo the PRD's sequential model; it has no visible screen. | S | Yes |
| Pod gets two counters; back from review resets `countered`; 15 s vs 45 s expiry | Engineer | **CHANGE framing** | In a parallel Bids model each driver naming his own price is the native mechanic, not a second counter. Restate the PRD rule as "one price per driver per pod". Fix the back-reset bug (S, off-path). Expiry: see D6d. | S | Partly |
| Remove the woman driver from default offers | Director, Senior PM | **KEEP** | See D6a. | S | Yes |
| Women-only copy names the male driver | All three | **KEEP** | See D3. Change line 1261 and the toast at about line 1305. | S | Yes |
| Women-only fills free and instant; show the no-match state | Director, Senior PM | **CHANGE** | Say it aloud; show the no-pod screen only in Q&A. Five demo seconds on a failure state cost the Fair Split beat. | none | Yes |
| Cut the post-boarding safety layer (Ammi, Call 15, Safety pill, PIN, plate mismatch, "Someone else got in") | Director | **OVERRULE (mostly)** | See Part 3. Default Ammi off, move "Someone else got in" to the Trip screen only, drop the duplicate Safety map pill. Keep code, plate check and emergency as native rows. | inside D8 | Low |
| Label P1/P2 instead of cutting | Senior PM | **KEEP** | Cheaper than cutting and honest. One footnote, not tags on every screen. | S | Low |
| Commute Circle: cut the setup screen (Director) vs keep weekly and update the PRD (Senior PM) | Director, Senior PM | **CHANGE: split the difference** | One tap from "Same pod tomorrow" to "Same pod, every weekday" with the saving. The setup screen stays built, off the path. Do not change PRD CUJ #5 or metric 3 before the hackathon. | S | Yes |
| Demo path: mixed default plus one flip (Director) vs one-click women-only scenario and PRD names (Senior PM) | split | **Director wins** | See D9. A women-only scenario entry is not needed: the flip already exists. Align the PRD run sheet to the prototype, not the other way round; that also removes the Hira/Hina collision. | S | Yes |
| Make "your seat" the big number everywhere | Senior PM | **KEEP** | Bids card and meter caption are on the demo path. The Pool tariff row already shows the bid as the price. | S | Yes |
| Rename "Accept" to "Choose Imran" | Senior PM | **KEEP** | Removes the double commit before "Keep my seat". | S | Yes |
| Passenger and driver views are separate simulations; build one pod state machine | Engineer | **OVERRULE** | Out of scope for a hackathon. Switching to the driver tab resets only the driver; the passenger state survives, so the run sheet works. Fix the visible mismatch only: driver header should use the chosen driver (line 1777 area). | S (header) vs L (state machine) | No |
| Build the real matcher (800 m, matrix, greedy insertion) | Engineer | **OVERRULE** | The brief says real on sample data, mocked route and GPS. Fix the claim (D12) instead of the code. | S vs L | No |
| Driver hero chip per hour | Engineer, Senior PM | **KEEP** | See D11. | S | Yes |
| Driver coming restructure (PM order) | PM, Senior PM | **KEEP** | See D8a. | M | Medium |
| Compact seat scheme | PM | **KEEP** | See D8b. | M | Yes |
| Round shares to PKR 10 | Senior PM, Engineer | **OVERRULE for v11** | It breaks the PKR 765 / 680 / 595 numbers the Engineer verified against the PRD worked example (PRD lines 236 to 241). Add rounding to Q-P5 and have an answer ready. | S (PRD note) | No |
| "Faster to match" to "More likely to form a pod"; one word for PKR 810 | Senior PM | **KEEP** | The order screen is on the path and "faster" is false in a scheduled model (PRD line 257). | S | Low |
| "Mixed pod: 1 man, 1 woman" badge | Senior PM | **KEEP, low** | PRD line 265 reason for showing co-riders. Cheap. | S | Low |
| Status bar 7:58 vs "4 min away" at 08:30 | Senior PM, Engineer | **KEEP, low** | Do it inside D8. | S | Low |
| Monthly saving anchored to Sundus (Solo 24,000 vs Pool 15,300) | Senior PM | **OPTIONAL** | Hook and payoff in the same unit is good, but the presenter can say it. | S | Low |
| Driver sees "Women-only pod" before accepting | Engineer | **PRD question, no prototype change** | Real policy risk (E5, E11), not visible in a mixed-default demo. Add to section 8. | S (PRD) | No |
| Accessibility (role=alert countdown, focus loss, radio arrows, focus trap) and `esc()` context | Engineer | **DEFER** | Correct findings, zero demo effect, constants only. Post-hackathon. | M | No |
| Cancel after the seat is final: say "No charge in this pilot" | Senior PM | **KEEP, low** | One line; Q-D4 stays open. | S | No |

---

## Part 3. Reviewer calls I overrule, and why

1. **Director: "cut the whole post-boarding safety layer".** Wrong premise. The confirmation code, "Share ride info" and "Call emergency services" are on inDrive's real arriving screen (PM's own restructure list). Cutting them makes Pool look less like inDrive, the opposite of v10's purpose. The real problem is presentation: three equal tiles, a centred check card, two cancel controls. D8 fixes that. Cut only what is truly extra: the Safety map pill, "Someone else got in" before boarding, and Ammi on by default.
2. **Engineer: one shared state machine and a real matcher.** Correct for a pilot, wrong for a hackathon (brief: "Real on sample data... Mocked: route/GPS"). The honest fix is one line of copy, not a day of code.
3. **Engineer: "the pod gets two counters".** Only true under the PRD's sequential model. Under the Bids model being demoed, two drivers each naming a price is the product working. Fix the PRD rule, not the screen.
4. **Senior PM and Engineer: round shares to PKR 10 now.** It breaks the PRD-verified numbers the pitch quotes. PRD question, not a v11 change.
5. **Senior PM: one-click women-only scenario and PRD names.** The v4 decision and the PRD's own pitch correction say lead with cost. Change the PRD run sheet to match the prototype.
6. **Senior PM: keep the weekly Commute Circle and rewrite CUJ #5 and metric 3.** Not before the hackathon. Keep the closing screen, skip the setup screen, leave the PRD alone.
7. **Director and Senior PM: show the women-only no-match state in the demo.** Right instinct, wrong venue. It costs Fair Split seconds. Say "best case" aloud and keep the screen for Q&A.

---

## Part 4. The 8 changes that most improve v11 for the demo, in order

1. **Fix the women-only subtitle and toast to name the male driver** (line 1261, toast near 1305): "Only ID-verified women as co-riders. Your driver is most likely a man." Highest credibility risk per minute of work; it sits on the 0:00 to 0:15 screen. **S**
2. **Remove Sadia from default offers**, replace with a male driver at +15%, label "Woman driver if available" as "Coming later" (lines 835, 1335). **S**
3. **Fix demo pacing:** joins about 4.5 s apart (lines 1366, 1385, 1439), offer expiry 45 s (lines 1465, 1500, 1510). Without this the Fair Split beat and the Bids screen fail live in `?test=1`. **S**
4. **Rebuild the Bids offer card around her seat:** "Your seat PKR 765" as the 32 px number, "Pod fare PKR 2,040 · Imran's price" small, the rule line "You choose for the pod; co-riders get 2 minutes to review", and "Choose Imran" instead of "Accept" (lines 1479 to 1500). Then write the rule into PRD CUJ #3/#4. **S to M**
5. **Money-shot screen clean-up:** compact schematic seat map (D8b) plus drop "pod fare" from the meter caption plus a "Sample values" tag that survives `?test=1` (D10, D13). **M**
6. **Closer:** "Same pod tomorrow" goes straight to "Same pod, every weekday" with the monthly saving; setup screen off the path; one "Prototype" footnote instead of three tags (lines 1712, 1725, 1745). Matches the brief's "end on rebook screen". **S**
7. **Restructure Driver coming** on the real arriving layout in the PM's order, with Ammi off by default, code row, native red emergency row, single "Cancel ride", status time aligned to the pickup (D8a, D5c, D5d). **M**
8. **Driver offer hero chip to per hour** (PKR 2,344 vs 1,851, illustrative) instead of "+70%", and fix the panel claim "matching is real" (D11, D12). **S**

Also do, but not ranked: push v11 with the Islamabad map; update the PRD run sheet to the prototype's default mixed path and names (D9).

Not worth doing before the hackathon: shared state machine, real matcher, share rounding, accessibility fixes, bundling the font, Home card price, women-only demo scenario.
