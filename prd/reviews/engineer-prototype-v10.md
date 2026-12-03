# Engineer Review: Prototype

**Document:** prototype/index-v10.html (live as prototype/index.html), measured against prd/prd-v4.md
**Reviewer:** Skeptical Engineer
**Date:** 2026-12-03

## Buildability verdict
Needs rework. The pricing maths is correct and checks out against every row of the PRD worked example. The control panel still says "Pricing and matching are real" (line 775). Matching is not real. Dispatch follows a different model from the PRD's. The passenger and driver views are still two separate simulations that never share state. Anyone building from this will think three hard problems are solved when the prototype has skipped them.

## What is correct (verified, not trusted)
- `F(n)` (line 818) gives 1,620 and 2,040. `shareOf` (line 819) gives 765 / 680 / 595 for bids 900 / 800 / 700. The +15% counter gives 880 / 782 / 684 at 2,346 and the +20% counter gives 918 / 816 / 714 at 2,448. A drop after a +20% counter re-prices to 1,944 (lines 1569, 1861). All of these match PRD section 6.
- Floor 600, suggested 810 and solo cap 1,200 are enforced by the stepper (lines 1287-1298), and the warning copy for a bid under 810 matches CUJ #1 (line 1293).
- The rule that a pod forms only if the bids cover the fare is in `podValid` (line 882), and the forming screen handles "bids do not cover yet" (line 1380).
- Auto-confirm versus reconfirm is decided the same way in both views: share above the last confirmed amount on the passenger side (line 1523), fare above the sum of bids on the driver side (lines 1825, 1850). Since shares are proportional, the two tests are equivalent.
- The chained 15-minute window is implemented correctly as max minus min (line 876).
- Women-only works as a whole-pod constraint. One co-rider with `wo: true` (Sana) makes the whole pod women-only and requires every member to be an ID-verified woman (lines 862, 877-880).

## Top 3 things that will break
1. **Dispatch is inDrive's parallel bidding, but the PRD specifies sequential pod dispatch, and the prototype never says who in the pod chooses.** PRD CUJ #3 and the timeout table say the pod goes to one driver at a time, with 45 seconds each and one counter per pod. `openOffers` (lines 1461-1468) shows two drivers at the same time: Imran at the pod fare and Sadia at +15% (`pct: 0.15`, line 834). Ayesha alone picks one (`acceptOffer`, line 1512). In a pod of 3 that is a three-person decision, and the prototype has no rule for it. Does the first tap win? Does it need a majority? What do Sana and Hira see when Ayesha picks a driver at +15%? "One counter per pod" also breaks in three ways:
   - Sadia's +15% is already a counter.
   - `simCounter20` (line 1503) lets Imran counter as well, so the pod gets two counters.
   - "Back to driver offers" on the review screen (line 1535) calls `openOffers`, which resets `p.countered = false` (line 1465) and builds fresh offers. Imran can then counter again, and a driver who has already been accepted is silently dropped.

   The two views also disagree on timing. Offers expire in 15 seconds on the passenger side (line 1463), but the same offer gives the driver 45 seconds (line 1763). None of the T-dependent rules exist: the driver offer cut-off at T minus 8, the lock at T minus 5, and "no driver by T minus 8, offered solo". "Ask drivers again" (line 1483) loops forever. A real build needs a pod-level dispatch state machine with one owner of the accept decision. The PRD describes one, and the prototype demos something else.

2. **The passenger and driver views share no state, and the driver view resets every time you switch tabs.** `setRole('driver')` always calls `dInit()` (lines 1115, 1758-1765). It rebuilds the pod from `p.target`, sets the phase back to "offer" and clears any counter. Here is what that means in practice:
   - A driver in the middle of pickups switches to Passenger and back, and he is on a new order.
   - The driver header always says "Imran · White Toyota Corolla · ICT-482" (line 1775), even when Ayesha accepted Sadia.
   - A driver counter in the driver view never puts the passenger into reconfirm, and a passenger accept never moves the driver to "accepted".
   - The driver can tap "Start pickups" (line 1831) as soon as he accepts. The 2-minute rider review he is told about (line 1790) is never modelled on his side, so a rider leaving during review cannot reach him.
   - After a re-price, "Accept" in the reprice phase (lines 1838, 1846) goes straight to "accepted". Under the PRD, the re-priced shares for the 2 remaining riders (1,029 and 915 against the 918 and 816 they confirmed) push both above what they confirmed, so both must reconfirm again within 60 seconds. The driver view skips that second reconfirm.
   - On the passenger side, `reviewDrop` (line 1573) writes "Imran accepted it" without asking the driver. The PRD says the re-priced pod goes back to the driver to accept or decline.

   The v2 review raised this same split, and it is still the core gap. One pod record with one state machine has to drive both screens, or the demo hides every race condition.

3. **"Matching is real" is false. The matcher is a first-fit loop over 5 hard-coded riders, scored only from Ayesha's side.** PRD section 6 ("Real versus mocked") promises about 20 sample riders, a corridor polyline, the 800 m rule, a stop-to-stop travel-time matrix, each member's own detour limit, and greedy insertion. The code has:
   - 5 riders (lines 825-831) on a one-dimensional list of minutes along the corridor (line 823). There are no coordinates and no 800 m check.
   - A fixed `addMe` per rider (line 824) that does not depend on who else is in the pod, so detours just add up.
   - A detour check against Ayesha's limit only (line 881). Co-riders have no tolerance field.
   - `match()` (lines 884-889) returns the first valid pair in array order. It does not choose the pod that adds the least time.
   - Every pickup placed before every drop-off (line 926), which only works because the sample data happens to allow it.
   - Ayesha always the first pickup, because Blue Area is minute 0, and `board()` sets `stop = 1` on that assumption (line 1625).

   The women-only flag is worked out again from the current members every time (line 862), not stored on the pod. That means the PRD rule "if that member leaves, the constraint is not relaxed" cannot be implemented with this data model. When the member who asked for women-only leaves, the badge flips to "Mixed pod" (line 1408). "Riders going your way" uses a ±15 minute window around Ayesha's time, not the chained window (line 893), so it overstates supply. Either change the copy to "pricing is real, matching is scripted on sample riders" or build the matcher the PRD describes. As it stands, the demo claims something the code does not do.

## P0 CUJ walkthrough

**CUJ #1, book (lines 1249-1298): present and mostly correct.**
- The bid range, the suggested 810, the low-bid line and the explainer shown once (line 1237) all match.
- "Outside corridor or peak hours: greyed out" is missing. The route is hard-coded.
- The women-only switch is shown on the order screen to every rider (line 1259), and Ayesha's gender is hard-coded to "w" (line 859). The PRD shows it "for women riders". Hiding it from men means knowing every rider's gender, which contradicts "verified gender is required only for riders who use women-only". There is no male passenger path in the prototype, so nobody has seen this problem.
- The order-screen switch opens the verify sheet when Ayesha is not verified (line 1301). The same switch in Preferences is simply disabled (line 1332), so the two entry points behave differently.

**CUJ #2, match and Fair Split (lines 1358-1443): pricing correct, matching scripted (see Top 3 #3).**
- The share-drop lines match the PRD copy (lines 1378-1380).
- `formingDrop` (lines 1424-1439) always removes the last co-rider to join. `simSwitchWO` (line 1313) re-runs matching from scratch and drops current co-riders without telling them. Under the PRD, a woman who switches women-only off does not relax it for someone who switched it on, so a re-match would not happen this way.
- `noSupply` is sticky (lines 871, 1440). After "Allow up to 10 min", any later booking from Order still sees only Bilal until a jump resets it.

**CUJ #3, driver (lines 1758-1919): counter maths correct, lifecycle fake (see Top 3 #1, #2).**
- The headline the driver sees is "+70% vs a solo trip" (line 1778, lime highlight). The number that matters is +27% per hour (line 1779), because the pod takes 12 more minutes. The PRD success line is "pays more per hour". The most prominent number is the misleading one.
- The trip distance is 16 km plus 1.5 km per extra rider (line 1771), but the home screen says 14 km (line 1223).
- The "Trip done" screen hard-codes "Saddar and Committee Chowk" (line 1804) whatever the pod is.
- "Cash collected" adds up rounded shares, but commission is taken from the unrounded fare (line 1805). See hidden complexity on rounding.

**CUJ #4, preview and confirm (lines 1521-1580): the strongest screen.**
- The driver card, co-riders, seat map, numbered route, cash line, 2-minute window, 60-second reconfirm and "your co-riders see you as" are all present. Timers re-arm correctly after a tab switch (lines 1209-1214, 1528-1531).
- Co-rider rows show initials, not photos (line 999), although the PRD's badges section requires a photo. The `PRIVACY` line says "You see first names and verification only" (line 866), but the same row shows rating and pickup neighbourhood (line 1000). The copy understates what is shown.

**CUJ #5, same pod tomorrow (lines 1686-1753): expanded beyond the PRD.**
- The PRD asks for one tap to book tomorrow at 8:30. The prototype builds a weekly "Commute Circle" with weekday chips, a co-rider picker, a seat-price stepper and an invented policy, "We'll confirm your seat at 9 pm the evening before" (line 1735). It is labelled Prototype, which helps. It still shows judges a recurring subscription the PRD calls a scheduling system it has not designed (Q-O4).

## Where the prototype goes past or contradicts PRD v4
- **P1 and P2 features shown as working:** "Share every trip with Ammi" switched **on by default** (line 842), "Woman driver if available" (P2, line 1333), "Don't drop me off last" (not in the PRD, line 1335), "Call 15 (Police)" (P1 safety button, line 1594), "Don't match me with them again" (P1, line 1704), and ratings (P1). The PRD lists live trip sharing and the safety button as out of MVP scope. Turning live location sharing with a contact on by default is also a consent decision nobody made.
- **The driver sees "Women-only pod" before accepting** (line 1777). The PRD says the driver sees no names or exact addresses until he accepts, but it does not say whether he sees the pod's gender make-up. Showing it lets a driver choose all-women pods on purpose. Given E5 and E11, that needs an explicit decision, not a default.
- **Cancel after the seat is final** (lines 1616-1624) has no penalty rule and claims "co-riders have been told" and "re-priced". The PRD only defines free leaving before the seat is final. After that it is Q-D4.

## Vague spots that hide design decisions
- "Choose a driver" (line 1477). Who in the pod chooses, and what do the others see? This is the dispatch model, not a UI detail.
- "Imran is on the way · 4 min away" (line 1599) shown against a pickup at 08:30, with the status bar frozen at 7:58 (line 751). In a scheduled model, when is the driver dispatched? Is he held idle from accept (T minus 15 to T minus 8) until T, and can he take other trips meanwhile? The PRD does not say, and the prototype hides it.
- "Ask the rider for their 4-digit code" (line 1798) uses one constant `PIN = "4826"` (line 836) for every rider. Per-rider codes, and what happens when the wrong person gives a valid code, are undesigned.
- "We'll confirm your seat at 9 pm" (line 1735). Who set 9 pm, and what happens to a rider who does not answer?
- "Pod re-priced", passenger side (line 1569) versus driver side (line 1861). Which rider drops when "a rider doesn't reconfirm"? Both views always drop the last co-rider. Under proportional shares every rider is pushed above their bid at once, so the real question is what happens when two of three time out.

## Hidden complexity
- **Rounding cash.** Each share is rounded on its own (line 819), so the shares can add up to a rupee or so more or less than F. Nobody hands over Rs595 or Rs765 in exact change on a morning commute. A real build needs a rounding rule (Rs10 or Rs50 steps), a largest-remainder split so the shares add up to F, and an owner for the rounding gap (driver or rider). The commission on cash (Q-B3) then applies to whichever total wins.
- **The women-only state belongs to the pod, not the member list.** It has to survive members leaving (PRD CUJ #2), carry over into "Same pod tomorrow", and be enforced when gaps are filled. The current derived flag (line 862) cannot do any of that.
- **Per-rider detour needs the matrix.** `addMe` and `addDrv` (lines 824-830) are fixed per rider. In reality, the time a rider adds depends on who else is in the pod and the order of stops. That is the routing service the PRD lists under Q-O2.
- **A three-way reconfirm.** All riders must reconfirm within 60 seconds, each drop triggers a re-price, and a re-price triggers a second reconfirm. That is a cascade with its own timers per rider. The prototype models one rider (Ayesha) on one side and skips the second round on the driver side.

## Edge cases a real build hits that the prototype skips
- Two drivers accepted at once by different pod members (parallel offers, no pod lock).
- The driver goes back to "offer" after a tab switch while the passenger is already on "Driver coming".
- A co-rider leaves after the seat is final.
- A re-priced share reaches the solo fare on the driver side. Only the passenger side checks it (line 1571); `dDrop` (line 1856) does not.
- A rider who is not the first pickup (`board` hard-codes `stop = 1`, line 1625).
- A drop-off before another rider's pickup (line 926 assumes every pickup comes first).
- "Arrived at Saddar" can be tapped at any point in the trip (line 1670) and skips the remaining stops.
- `ensurePod` silently resets the bid, leave time and detour to defaults when no match exists (line 1877), so a jump can quietly change what the user set.

## Demo credibility
- **The map is downtown Rio de Janeiro.** `assets/map.png` shows Rua Visconde do Rio Branco, Praça Tiradentes, Petrobras and the Catedral Metropolitana de São Sebastião, and the code comment admits it (line 1181). A 14 km Islamabad to Rawalpindi route is drawn as a 300 px line across about 1.5 km of central Rio. Any judge from Pakistan who reads the street names will notice. Replace it with a neutral tile or a twin-cities screenshot, or blur the labels.
- The status bar is frozen at 7:58 while matching closes at 08:15 and the pickup is at 08:30. No clock advances, so none of the T-relative timeouts can be shown.

## Code quality that will mislead a builder
- **Escaping in the wrong context.** `esc()` does HTML escaping, but its output is placed inside JavaScript strings inside `onclick` attributes (lines 1274, 1617, 1633). The browser turns `&#39;` back into `'` before the JavaScript runs, so a name like "D'Souza" breaks the handler. That is harmless with constants, but it is an injection pattern once real profile data arrives. `push()` still writes its title and body as HTML (line 1035).
- **Globals:** `window._rep` (line 1631) carries report state between handlers. This was flagged in v2 and is still here.
- **Wrong report form:** "Felt unsafe" on the rating screen opens `report('extra')` (line 1698). That is the "Someone else got in / how many people are in the car" sheet (line 1630). A harassment report lands in the wrong category, which also corrupts the safety complaints guardrail.
- **Accessibility:**
  - The reconfirm banner is `role="alert"` (line 1540) and holds a countdown that the 250 ms interval rewrites (lines 1019-1028). Screen readers may announce the alert again every second for 60 seconds.
  - On map screens, `render()` moves the back button out of `<main>` into `#mapui` (lines 1137-1138). The focus-restore code only looks inside the screen (line 1121), so keyboard focus is lost on every re-render after pressing back.
  - Offer expiry is shown only by the Accept button filling (line 1498). No text countdown and no announcement, so offers disappear silently for screen-reader users.
  - The tariffs `role="radio"` group (line 1253) has no arrow-key handling.
  - The focus trap counts `tabindex="-1"` headings as tab stops (line 1068).
- **Mobile:** at 480 px and below `.screen` is `overflow: visible` (line 149), so the scroll listener that turns the status bar white (lines 1935-1938) never fires.
- **External dependency:** Google Fonts (lines 7-9). It falls back cleanly offline, but CLAUDE.md asks for no dependencies.

## Dependencies the prototype silently assumes
- A pod entity with one state machine shared by every rider and the driver, including a pod-level women-only flag.
- A rule for who accepts a driver on behalf of the pod.
- A scheduled-dispatch model: when a driver is held, released and paid for waiting.
- A routing or travel-time service for detour per member and stop order.
- Verified gender on every account, if the women-only switch is hidden from men.
- Per-rider pickup codes.
- A cash rounding rule and commission collection from cash (Q-B3).
- Consent and a contact-setup flow for default live location sharing ("Ammi").
- A licensed or neutral map for Islamabad and Rawalpindi.

## One question I'd ask the PM in the room
In a pod of three, when two drivers respond and Ayesha taps one while Sana is still reading the other, whose tap commits the pod, and is that the parallel-offer screen you are demoing or the one-driver-at-a-time dispatch your PRD specifies? Until that is one answer, the driver counter, the 60-second reconfirm and the "one counter per pod" rule have no owner.
