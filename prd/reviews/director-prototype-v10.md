# Director Review: Prototype v10

**Document:** prototype/index-v10.html (live as prototype/index.html), measured against prd/prd-v4.md, research/hackathon-brief-indrive-pool.md and research/evidence-pakistan-commute-carpool.md
**Reviewer:** Director of Product
**Date:** 2026-12-03

## Scope verdict
Sprawl in the second half. The first half (order, pod forming, driver card) is tight and faithful to PRD v4. After the rider taps "Keep my seat", the prototype builds most of the P1 list, one P2, and six things the PRD never mentions. The pitch has 90 live seconds. This prototype has 13 passenger screens and 4 driver screens.

## The bet as the prototype tells it, in one sentence
Any commuter on Blue Area to Saddar picks Pool as a tariff next to Economy, sets a seat price of PKR 900 against a PKR 1,200 solo fare (line 1254 to 1256), watches it drop to PKR 765 as two riders join (line 1378, 1396), and sees every co-rider and the driver before the seat is final (line 1533 to 1552).

That holds up, and it is the v4 story. Credit where it is due:
- The pricing rule is the PRD's formula, not a mock (line 812 to 819, 873 to 883). The default pod is mixed: Ayesha, Usman and Hira, PKR 2,040, Ayesha pays PKR 765 (line 826 to 828, 842). Women-only is off by default (line 842).
- Women-only is a whole-pod rule (line 877 to 880), locked behind ID verification with the evidence-based reason, "men have booked rides under women's accounts" (line 1308), and it never moves a woman into a mixed pod silently (line 1450, 1452).
- No "first", no "zero new supply", no "earlier apps failed on trust" anywhere in the copy. Commission and earnings are labelled illustrative (line 1779, 1807). "Same pod tomorrow" admits it needs a scheduling system (line 1736).

The problems are what came after, and three things the audience will see that the PM has not thought about.

## Prioritization and scope concerns
- **The ride screens are a safety product the PRD says not to demo.** PRD section 6, "Explicitly out of scope for MVP": "Live trip map, off-route alert, trip sharing, safety button: P1." The prototype builds all of it: "Share every trip with Ammi", on by default (line 842, 1334), "Ammi is following this trip live" (line 1610, 1668), "Safe arrival sent to Ammi" (line 1683), "Call 15 (Police)" (line 1594), a Safety pill on the map (line 1198), "Share ride info" (line 1593). On top of that, features that appear in no version of the PRD: a 4-digit boarding PIN (line 836, 1606, 1798), a plate-mismatch "Don't get in" flow (line 1600 to 1608, 1629), "Someone else got in" (line 1595, 1630), masked calling (line 1604), and "Don't drop me off last" (line 1335, 919). The pitch corrections in PRD section 8 say "Do not imply Pool makes the driver safer than on a solo inDrive ride." A police button and a "Don't get in" alert on a pooled ride with strangers tell a judge the opposite: that sharing a car is dangerous enough to need them. Cut them from the demo path or mark every one "P1, not in pilot."
- **The woman driver is P2 in the PRD and in every offer list in the prototype.** PRD CUJ table: "Woman driver ... P2 ... the hardest to supply (E4). Q-D5." The prototype ships two drivers, and one is Sadia, a woman (line 834). She appears on every "Choose a driver" screen (line 1463), and a "Woman driver if available" preference sorts her first (line 1333, 1464). Nobody knows how many women drive for inDrive in the twin cities (Q-D5), and the only Pakistani evidence on women-driver supply is "No rides are ever available" (E4). A demo where half the drivers are women answers the PRD's top open question (Q-U1) with sample data. It also contradicts the prototype's own copy two screens earlier: "Your driver is most likely a man" (line 1343). Remove Sadia from the default data. If the team wants to show the P2, put it behind a simulator button labelled P2.
- **"Same pod tomorrow" grew into a scheduling product.** PRD CUJ #5: "in the demo this is one screen." The prototype has three: rate with per-person Yes or No and "Don't match me with them again" (line 1700 to 1706, both P1), a Commute Circle setup with weekday picker, time, co-rider picker and a new bid (line 1721 to 1737), and a confirmation with a monthly saving (line 1742 to 1753). It also promises "We'll confirm your seat at 9 pm the evening before" (line 1735), a rule nobody has decided. Keep the "Same pod tomorrow, 08:30" button (line 1710) and the done screen. Cut the setup screen.

## Where the prototype and the PRD do not match
- **Who chooses the driver for a pod of three?** The prototype puts Pool on inDrive's real Bids screen: "Choose a driver ... Pick a driver before the button fills" (line 1477 to 1479), with Imran at the pod fare and Sadia at +15% (line 833 to 834, 1463). That is the passenger choosing among drivers. The PRD is the reverse: "pod offered to drivers in turn" with a 45-second response each (section 6 timeouts), and the driver accepts or counters for the whole pod (CUJ #3). On this screen Ayesha picks a driver, and nothing says what Usman and Hira saw, or what happens if Hira would have picked Sadia. A judge from inDrive knows the Bids screen better than the team does. That judge will ask this inside 30 seconds. Either retitle the screen as "Drivers who took your pod" with one offer that the pod gets, or state on screen that the first rider to accept picks for the pod, and add that rule to the PRD.
- **The map is Rio de Janeiro.** Line 1181 says it outright: "Route follows streets on the map picture: Rua Visconde do Rio Branco, Praca Tiradentes, Rua da Carioca." assets/map.png shows the Catedral Metropolitana de São Sebastião and the Arcos da Lapa. It sits behind "Blue Area, Islamabad" on six screens (line 1164 to 1173, 1193). inDrive runs a large Brazil business. Someone at that table will read the street names. For a pitch whose credibility rests on "one real corridor", this is the single most damaging visual. Replace it with a twin-cities map or a street-name-free tile before anyone sees it.
- **The sample data makes women-only free and instant, and the evidence says it is neither.** Flip "Switch women-only" on the forming screen (line 1313 to 1320) and Usman is swapped for Sana in under three seconds at the same PKR 765, because the sample has exactly enough verified women at the right time (line 827 to 828). The evidence is the opposite: women-only "fills less often (E4, E27)", SheKab has not scaled on this corridor (E14), and women-only plus ID-verified plus a 15-minute window "shrinks the pool further" (PRD section 8). The prototype has an honest "No ID-verified women are going your way" state (line 1449 to 1453), but it sits behind a simulator button. If the women-only beat is demoed, say out loud that this is the best case, or show the no-match state once.
- **The male-driver honesty is buried.** The only line that says the driver is still a man is in the Preferences sheet (line 1343), which is not on the demo path. The toggle on the order screen, which is on the path, reads "Only ID-verified women ride with you" (line 1259). Read literally, that is false the moment Imran pulls up. Change it to "Only ID-verified women as co-riders. Your driver is most likely a man." This is the exact overclaim the evidence file warns about ("women-only co-riders in an inDrive car with a male driver answers only part of it").
- **Minor:** the PRD run sheet follows "Hina" with "Sana and Mariam". The prototype's rider is Ayesha, with Usman and Hira, or Sana and Hira (line 826 to 828, 859). "Hira" and "Hina" in the same pitch will trip the presenter. The "Sample data" note (line 775) disappears with ?test=1 (line 71), so the "Save PKR 435 (36%)" meter (line 1396) and the PKR 8,700 monthly saving (line 1748) would show unlabelled. PRD: "Show every rupee amount as a sample value."

## The question a harder boss will ask
Your demo shows a woman driver in every offer list. How many women drive for inDrive in Islamabad and Rawalpindi today, and what does this product look like, and who is it for, when that number is close to zero?

## What gets cut first
Cut the whole post-boarding safety layer: Ammi, Call 15, the Safety pill, PIN, plate mismatch, "Someone else got in" (line 1591 to 1608, 1198, 1334, 1610, 1668, 1683). It is the most build, it is all P1 or unscoped, and it actively works against the v4 pitch, which is cost for every commuter with women-only as an option. Losing it costs the cost story nothing. The Commute Circle setup screen (line 1721 to 1737) goes second.

What to add, all cheap:
1. Replace the Rio map.
2. Fix the toggle copy on line 1259 so the male driver is visible on the demo path.
3. Resolve "who picks the driver" on the Bids screen, one line of copy at minimum.
4. Drop Sadia from the default offers.
5. Keep a "Sample values" tag on the meter and the monthly saving that survives ?test=1.

## Does it tell the right story for the pitch and the pilot ask?
For the first 45 seconds, yes, and better than the PRD's own run sheet. The prototype defaults to a mixed pod, which is the v4 decision. The PRD run sheet still opens the live path on women-only, against its own correction "Lead with cost for every commuter." Demo the default path: Pool next to Economy at PKR 900 against PKR 1,200, Usman and Hira join, the seat drops to PKR 765, then one flip of women-only swaps Usman for Sana. That single flip is the best five seconds in the prototype. It shows the option without making the product about it.

After that, the story drifts back to the v3 women's-safety product: a female persona, Ammi tracking by default, a police button, a woman driver. The pilot ask is "6 weeks, one corridor, existing drivers." The judges need to leave believing that pods fill and drivers earn more. The driver card already makes that case (line 1776 to 1779, PKR 2,344 an hour against PKR 1,851, illustrative). Spend the saved seconds there, not in the trip screen.

## One question I'd ask the PM in the room
If I deleted every P1 and P2 feature from this prototype tonight, would your 90 seconds get weaker? If yes, your P0 list is wrong. If no, why are they on the screens the judges will see?
