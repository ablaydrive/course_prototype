# Senior PM Review: Prototype v10

**Document:** prototype/index-v10.html (live as prototype/index.html), measured against prd/prd-v4.md and research/evidence-pakistan-commute-carpool.md
**Reviewer:** Senior PM (peer)
**Date:** 2026-12-03

## Overall read
This is the most faithful build yet. The pricing in the code is the PRD's formula (lines 813 to 819), and the default sample pod reproduces the PRD worked example to the rupee: PKR 858 with one co-rider, PKR 765 with two, PKR 880 on Sadia's +15% counter, PKR 918 with a "Confirm" step on Imran's +20% counter (PRD lines 238 to 241). Every P0 CUJ runs end to end, and the navigation fixes close the dead ends. Putting Pool inside real app screens works well in one place, the order screen, where Pool sits directly above Economy at PKR 1,200 (lines 1253 to 1256). It works against Pool in two others. The Bids screen makes the pod fare, not her seat, the big number (line 1490). The Bids pattern also quietly changes the product: one rider now picks the driver for three people, which the PRD never specifies. And the map behind every ride screen is central Rio de Janeiro (line 596, comment at line 1181). Fix those three and the demo lands. Separately, the Driver coming screen is the one screen that does not look like inDrive, and it needs a restructure (see its own section).

## CUJ walkthrough: can Ayesha (and Imran) finish it?

Default state: bid PKR 900, women-only off, ID verified, leave 08:30, +7 min (line 842). `match()` returns Usman and Hira, a mixed pod (lines 826, 828, 884 to 889).

- **P0 #1, Book at my price: completes, and the comparison is the best moment in the build.** Pool is a tariff with Economy PKR 1,200 right under it (lines 1254 to 1256). The stepper is bounded at 600 and 1,200 with the PRD's reasons (lines 1291, 1292), the low-bid warning is word for word (line 1293), and the first-time explainer fires once (line 1237). Gap: the number she compares against PKR 1,200 is her *max*, PKR 900, a 25% saving. The 36% she actually gets only shows on the next screen. At the decision point, Pool undersells itself.
- **P0 #2, Match and watch my share drop: completes, and it lands.** "Usman joined. Your seat: PKR 858. If one more joins, your seat drops," then "Hira joined. Your seat: PKR 765 (was PKR 858). Solo: PKR 1,200," plus "Save PKR 435 (36%)" (lines 1378, 1379, 1396). That is the PRD's line exactly. Two problems: riders join 1.6 and 2.6 seconds apart (lines 1364, 1383), so the moment the PRD gives 20 seconds (run sheet, PRD line 358) is over before the presenter finishes a sentence. And the meter caption reads "Your seat · pod of 3 · pod fare PKR 2,040" (line 1396), which puts a number bigger than her solo fare next to her seat.
- **P0 #2 option, women-only: completes.** On, she gets Sana and Hira, same rupees. Unverified, the switch opens a verify sheet that cites the E11 reason (line 1308). With no women available, she gets "We never move you into a mixed pod without asking" and "Allow any co-rider" (lines 1450, 1452), which is CUJ #2's edge case done right. Gap: see the honesty point under Specificity.
- **P0 #3, Driver offer: completes.** Names hidden until accept, "Respond in 0:45", counter chips capped at +20%, auto-confirm versus reconfirm badge, one-counter rule, re-price after a drop (lines 1782, 1817 to 1825, 1856 to 1863). The per-hour line matches the PRD: PKR 2,344 vs 1,851 (line 1779). But the lime hero chip is "+70% vs a solo trip" (line 1778), a fare number, while the per-hour number, the one CUJ #3 is about, is grey 12 px text.
- **P0 #4, Preview and confirm: completes, and it is the strongest screen.** Seat price, cash line, driver card, seat map, co-riders with verification, numbered pickups and drop-offs, early-pickup notice, and "Your co-riders see you as" (lines 1535 to 1552). Even the privacy preview, which the PRD lists as built but not demoed, is in. The one confusion: she already tapped "Accept" on the Bids screen (line 1498), and now she has to tap "Keep my seat". Two commits in a row for one decision.
- **P0 #5, Same pod tomorrow: completes, but it has drifted from the PRD.** The PRD CUJ is one tap, "Same pod tomorrow, 8:30". The build adds a configurator (weekdays, time, co-riders, price) named "Commute Circle" (lines 1721 to 1738), and the outcome is "Same pod, every weekday" (line 1746). That is a different promise and a different metric (PRD metric 3 counts taps on "Same pod tomorrow"). Pick one. The weekly version demos better. If you keep it, update the PRD CUJ, metric 3 and the run sheet.

## Does living inside the real app help or hide Pool?

**Where it helps**
- **Order screen.** The comparison with Economy is native and cost is the best-supported pain (E1, E2, E12). A judge gets the pitch without a word.
- **Home commute cell.** "Saddar, Rawalpindi [Pool] · Your commute from Blue Area · weekdays 08:30" (line 1223) is the right entry for a daily commuter. It is the one place the home screen speaks to the job to be done.
- **Ride flow content.** Plate, code, masked call and "Doesn't match / Don't get in" (lines 1600 to 1608) are the right ingredients. The layout around them is not yet inDrive (next section).

**Where it hides**
- **Bids screen.** The real pattern puts the driver's price in 32 px (line 697, line 1490). For Pool that number is the pod fare: PKR 2,040, or PKR 2,448 on the counter. Her share is in a grey box below (line 1493). A first-time rider who set PKR 900 sees PKR 2,448 first.
- **Home carousel.** Pool is one 76 px card of five with a "NEW" tag (lines 1220, 1230) and no price. Nothing on home says why to tap it.
- **The map.** `assets/map.png` is Rio: Praça Tiradentes, Catedral Metropolitana de São Sebastião, a Petrobras pin. The drawn route is about 1 km of city streets, not a 14 km corridor. A Pakistani judge who glances at the map stops listening.
- **Bids changes the model.** "Choose a driver ... Pick a driver before the button fills" (lines 1477, 1479) is a single-passenger mechanic. In a pod of three, who chooses? If Ayesha picks Imran and Hira picks Sadia, what happens? The PRD's model is that the pod is offered to drivers in turn and each rider reviews the one who accepts (PRD lines 252, 259). The build quietly replaces it, and it also creates an odd choice: why would she accept Imran's +20% counter (share PKR 918, over her max) when Sadia's card next to it says PKR 880, within her max?

## Driver coming screen: restructure it on the real "Driver is arriving" screen
From the PM's visual check, and confirmed in the code: `pComing` (lines 1597 to 1619) is the one ride screen that does not read as inDrive. Every other v10 screen borrows a real frame. This one is a stack of custom cards.

**What is out of the DS today**
- **Big boxed plate** (`.plate.big`, line 215, used at line 1605): a 32 px monospace box with a 2.5 px border. The real screen puts car name, plate and a car image in one row.
- **Centered check card** (`.check`, line 308, lines 1605 to 1608): plate, car, two questions, the code and two buttons centred in one card. The DS uses left-aligned cells.
- **Stacked cards:** driver card, check card, Ammi alert, "In the car with you" card, route card, then safety tiles (lines 1604 to 1615). Six blocks with the same weight, so nothing reads as the status.
- **Safety action tiles** (`.actions`, line 469, lines 1593 to 1595): three equal 76 px tiles that make "Call 15 (Police)" look like "Share ride info". The real screen uses full-width rows, with emergency in red.
- **Two cancel controls:** the underlined grey "Cancel ride" link (line 1616) and "Cancel and leave the pod" inside the mismatch alert (line 1602). There is also a "Safety" map pill (line 1198) that duplicates the tiles. The DS pattern is one "Cancel ride" button, red text on grey.
- **Driver cell:** initial-letter avatar and a grey call circle (`.iconbtn`, line 468, used at line 1604). The real cell has a photo and a lime call squircle.

**Proposed order, real pattern first, Pool blocks mapped in (marked Pool)**
1. **H2 status line:** "Imran is arriving in ~4 min". Sub: "Pickup 08:30 at Blue Area. You are pickup 1 of 3." (Pool: pickup position goes in the sub.)
2. **Car row:** "White Toyota Corolla", plate ICT-482 as an inline DS tag, car image on the right (`assets/car-white.png`).
3. **Confirmation code row:** "Confirmation code" with the existing small lime chips (line 733). Under it, one line: "Check the plate, then show the code." Keep "Doesn't match" as a secondary text button here. The "Don't get in" alert (line 1601) replaces this row when triggered, with no second cancel inside it.
4. **Driver cell:** photo, Imran, ★ 4.9 · 1,240 trips, verified badge, lime call squircle (masked call).
5. **Pool: co-riders cell.** Avatar stack plus "Usman (Jinnah Avenue), Hira (6th Road)" and "Mixed pod" or "Women-only pod". Tap opens the full list and seat map in a sheet, instead of a card on the screen.
6. **Pickup notes field:** "Where exactly are you? (e.g. Gate 2, Jinnah Avenue side)". This is in the real screen and matters more in a pod, because the driver has three pickups.
7. **"Pay to the driver" block (Pool: your share):** "PKR 765 in cash at drop-off · Solo ~~PKR 1,200~~".
8. **"Ride details" icon cells:** pickup order as one cell ("Pickup order: You, Usman, Hira", tap for the numbered route, Pool), Ammi live sharing as one cell ("Ammi is following this trip"), trip ID.
9. **"Share ride info"** row.
10. **"Call emergency services"** row in red (keep 15, Police, as the number).
11. **"Cancel ride"** as the single cancel: red text on a grey button, opening the existing sheet (line 1621). Move "Someone else got in" to the Trip screen only, where it applies.

This also shortens the screen: the route card and the people list move behind two cells, so status, car, code and driver all fit above the fold.

## CUJs that would be stronger sharper (as tested)
- **Current (tested as):** Ayesha taps Pool, leaves the bid at PKR 900, taps "Book shared seat" (lines 842, 1262).
  **Sharper test task:** "It is Sunday night. You go from Blue Area to Saddar at 8:30 tomorrow. Book the way you would actually go, and tell me what you will pay."
  **Why:** It tests whether she picks Pool over Economy from this screen, and whether she reads "max" as the price. That is the whole CUJ #1 hypothesis.
- **Current (tested as):** The presenter toggles women-only and the pod re-matches (line 1421).
  **Sharper test task:** "You only want to share with women. Set that up, then tell me everyone who will be in the car tomorrow."
  **Why:** The right answer includes "a man driving," which is Q-U1. If participants say "only women," the switch copy is overclaiming.
- **Current (tested as):** Driver taps Accept on a pre-built pod (line 1828).
  **Sharper test task:** "You are near Blue Area at 8:10 and a solo ride to Saddar pays PKR 1,200. Is this worth taking?"
  **Why:** CUJ #3 says "in one glance whether a 3-rider pod pays more per hour." Today the glance lands on +70% fare, not +27% per hour.

## Specificity gaps (UX copy and claims)
- **Line 1259, women-only subtitle "Only ID-verified women ride with you."** The driver rides with her. PRD section 4 and the pitch corrections both say the driver is most likely a man. The honest line exists, but only inside the preferences sheet (line 1343). Put it on the switch: "Only ID-verified women in the back with you. Your driver is most likely a man." Same fix for the toast at line 1304.
- **Line 1281, "Above recommended, faster to match."** Matching is scheduled and closes at T minus 15 (PRD line 258). Nothing gets faster. Use "More likely to form a pod." Line 1282 "slower to match" becomes "Less likely to form a pod."
- **Lines 1280, 1290, 1294, "Recommended" and "Suggested" for the same PKR 810.** Pick one. The PRD says "Suggested seat."
- **Line 1276, "From PKR 600 a seat."** PKR 600 is the floor bid, not a price. In the sample pod Hira pays PKR 595, under the "from" price. Use what a pod of 3 typically pays at equal bids: "About PKR 680 a seat in a pod of 3."
- **Line 1254, "up to 3 riders · seat price."** Three including her or three others? Say "You + up to 2 others."
- **Line 1396, "pod fare PKR 2,040" in the rider's meter.** The rider does not need it to decide. Move it to a tap-to-explain line or drop it.
- **Line 1545, "Mixed pod" badge.** The PRD's reason for showing names and photos is that "a woman in a mixed pod can see whether men are in the pod before her seat is final" (PRD line 265). Gender only shows as pink or blue avatar tints (lines 427, 428). Say it: "Mixed pod: 1 man, 1 woman."
- **Line 1621, cancel sheet after the seat is final.** It says what happens to co-riders but not to her. Does she pay anything? No-shows and late cancels are Q-D4. Say "No charge in this pilot" or mark it as an open question.
- **Line 1599, "4 min away" with a pickup at 08:30 while the status bar says 7:58 (line 751).** Either set the status bar to 08:26 on driver-coming screens or show "Arrives 08:26."
- **Line 1775, driver header hard-codes "Imran · White Toyota Corolla."** Fine while Imran is the only driver path, but it will contradict the passenger side if Ayesha picked Sadia.

## Scope: P1 and P2 shown as if they ship
The build demos several things the PRD puts later. Each one is defensible alone. Together they blur what the MVP is, and one of them works against the PRD's honesty line.
- **"Woman driver if available" (line 1333) and Sadia as one of two drivers (line 834), sorted first when on (line 1464).** The PRD has this as P2, with women-driver supply unknown (Q-D5). With 1 of 2 offers from a woman, the demo tells judges a supply story the team cannot back, right after the copy says "your driver is most likely a man." Make both sample drivers men, or keep Sadia and label the preference "Coming later."
- **"Share every trip with Ammi," on by default (line 842, line 1334).** P1 (live trip sharing). It is the best evidence tie in the build ("Safety is very important to my parents," E14), so keep it, but default it off. Live location sent by default to a contact she never set up is a privacy decision the PRD has not made.
- **"Don't drop me off last" (line 1335), the 4-digit code (lines 1605, 1606), "Call 15 (Police)" (line 1594).** None is in the PRD. Either add them to section 6 or tag them in the prototype panel.

## Evidence that should have made it in
- **E12, Sundus Bangash: "Rs10,000 to about Rs7,000" a month.** The PRD opens the demo with her. The closing screen shows "Estimated saving a month PKR 8,700" (line 1748), a number with no anchor. Close the loop with her framing: "Mornings this month: Solo PKR 24,000, Pool PKR 15,300." The hook and the payoff then use the same unit.
- **E1: "I now have regular co-riders who split the cost."** That is the sentence "Same pod tomorrow" exists for. Line 1709 asks "Ride with Usman and Hira again tomorrow at 08:30?" Add the why in a few words: "Regular co-riders, the same faces every morning."
- **E2: "warn women in particular to be cautious about getting into cars with strangers."** The "Who is in the car" card answers this, but nothing on the order or forming screens says the rider sees everyone before her seat is final until she reaches review. Explainer step 3 (line 1243) says it once. Repeat it as the fnote under "Book shared seat" (line 1264), which today repeats the cash line.
- **E4: "No rides are ever available."** This is the risk for women-only, and the no-pod screen handles it honestly (line 1449). It is listed as built, not demoed. Consider showing it for 5 seconds. Judges trust a team that shows its failure state.

## The section that needs more
**The Bids screen (lines 1461 to 1517).** Most of the other screens follow the PRD closely. This screen borrows a pattern and inherits its assumptions. Specifically:
1. **Decide the pod choice model and write it into the PRD.** Option A, PRD as written: the pod goes to drivers in turn, the first to accept or counter wins, and every rider lands on "Check your pod" with "Imran accepted your pod." Option B: any rider may pick, first pick wins for the pod, and the others get the 2-minute review. A is simpler and matches CUJ #3. B is closer to inDrive. Either way, the screen must say whose choice it is.
2. **Make the share the hero.** Card top line: "Your seat PKR 765" in 32 px. Under it, small: "Pod fare PKR 2,040 · Imran's price." For counters: "Your seat PKR 918, PKR 18 over your max."
3. **Rename "Accept" to "Choose Imran"** (line 1498), so "Keep my seat" on the next screen reads as the single commit.
4. **Lengthen the offer window.** 15 seconds (line 1463) expires both offers mid-sentence, and the presenter lands on "No driver took the pod yet." Use 45 seconds, as in the PRD, or pause the fill when `?test=1` is set.

## The trade-off the prototype glossed over
**Native look versus Pool's own model.** Placing Pool inside real screens is the right call for a hackathon, and it earned the order-screen moment. But each borrowed screen carries a rule from solo rides: one passenger, one price, one choice. The build accepted those rules without saying so. Write the trade-off down, in the PRD section 7 style: "We reuse the Bids screen so Pool feels like inDrive. We accept that its single-passenger choice does not fit a pod, and we resolve it by [first driver to accept wins / first rider to choose decides]. The big number on every reused screen is the rider's seat, not the fare."

**A second one, carried over from v2: reassurance versus honesty.** v2 over-claimed "Only your party rides." v10 has the same shape on a smaller scale: "Only ID-verified women ride with you" (line 1259) and a woman driver in half the sample offers (line 834). The PRD made the honest call. The prototype should match it word for word.

**A third, for the PRD, surfaced by the driver's cash list (line 1812).** Ayesha rides the full 42 minutes and pays PKR 765. Hira gets in at 6th Road and pays PKR 595. Usman rides Jinnah Avenue to Committee Chowk and pays PKR 680. Proportional-to-bid shares ignore distance, so the rider who rides furthest pays most here. A judge looking at that list will ask about it. Add it to Q-P5 next to the lowball trade-off, and have an answer ready.

## Moments that make the demo land
1. **Order screen, Pool above Economy PKR 1,200** (lines 1253 to 1256). Ten seconds, no explanation needed.
2. **"Hira joined. Your seat: PKR 765 (was PKR 858)" plus "Save 36%"** (lines 1378, 1396). The money shot. Slow it down so it can be seen.
3. **"Check your pod" with "Your co-riders see you as"** (lines 1535, 1550). It shows the product respects her before it asks for trust.
4. **"Don't get in." after a plate mismatch** (line 1601). It fixes the v2 roadside gap. Built, not demoed, but have it ready for Q&A.
5. **"Same pod, every weekday" with the monthly saving** (lines 1746 to 1748). Good closer. Remove three "Prototype" tags from it (lines 1708, 1723, 1746). One footnote is enough. Three tags on the last screen undercut the ending.

## Bugs and polish that will derail a demo
- **Rio map** (line 596, `assets/map.png`; comment at line 1181). Replace with an Islamabad to Rawalpindi map or a neutral, unlabelled street texture.
- **Join timing** (lines 1364, 1383): 1.6 s and 2.6 s. Use about 5 s, or make "Next rider joins" a presenter-visible control in `?test=1`.
- **Offer expiry 15 s** (line 1463). See above.
- **Names do not match the PRD run sheet.** The PRD demos Hina, Sana and Mariam (PRD lines 235, 353). The build uses Ayesha, Usman, Sana and Hira (lines 826 to 830, 859). "Hira" and "Hina" in the same pitch will cause a stumble. Align one to the other.
- **No one-click women-only scenario.** The run sheet follows the women-only path, but the scenario list (line 1077) starts mixed. Add a "Demo: women-only" entry or a `?wo=1` parameter.
- **"Going your way" count includes Sana** when women-only is off (line 1407, `goingYourWay` at lines 890 to 897), though Sana's own women-only choice rules her out of a mixed pod. The strip says 4 riders and only 2 can join. Apply `podValid` to the count.
- **Cash amounts PKR 765, 680, 595** (line 1812). Three riders paying odd amounts in cash means making change at the kerb. Round shares to the nearest PKR 10 and note it in the pricing rule.

## The 3 to 5 changes that would make this most useful
1. **Fix what breaks the illusion of the real app.** Replace the Rio map (line 596), set the status time to match the pickup (line 751), and rebuild Driver coming (lines 1597 to 1619) on the real "Driver is arriving" pattern, in the order given above.
2. **Make "your seat" the big number on every borrowed surface.** Offer cards (lines 1490 to 1493), the Pool tariff row ("About PKR 680 a seat in a pod of 3," line 1276), and the forming meter caption without the pod fare (line 1396).
3. **Decide who picks the driver in a pod**, make the Bids screen say it, rename "Accept" to "Choose Imran" (line 1498), and write the rule into PRD CUJ #3 and #4.
4. **Match the PRD's honesty and scope.** Change the women-only subtitle and toast (lines 1259, 1304) to name the male driver. Make both sample drivers men, or label the woman-driver preference "Coming later" (lines 834, 1333). Default Ammi off (line 842). Make per hour the driver's hero chip (line 1778).
5. **Make the 90 seconds controllable.** Slower joins (lines 1364, 1383), 45-second offers (line 1463), names aligned with the run sheet, a women-only scenario entry, and one "Prototype" footnote instead of three tags on the closing screens.

## One change that would most elevate this prototype
Rebuild the offer card top line (lines 1490 to 1493) around her number: **"Your seat PKR 765"** in the 32 px slot, with **"Pod fare PKR 2,040 · Imran's price"** small beneath it, and for counters **"Your seat PKR 918, PKR 18 over your max. You confirm it next."** The order screen sets up the PKR 1,200 comparison, and pod forming pays it off with PKR 765. The Bids screen is the one place where a bigger number than the solo fare appears in her biggest type, right before she commits. Fix that, and the price story reads the same way from Home to "Same pod, every weekday."
