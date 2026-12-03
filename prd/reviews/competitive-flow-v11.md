# Flow check against competitors: Prototype v11

**Date:** 2026-12-03
**Scope:** The rider flow in prototype/index-v11.html (order, pod forming, choose driver, review, driver coming, trip, rate, same pod tomorrow), compared with public descriptions of similar products. Desk research only, no app teardown.

## Where v11 matches the market

| Step in v11 | Closest precedent | Verdict |
|---|---|---|
| Pod of up to 3, one seat each, fixed destination | UberX Share: up to two co-riders, one seat, no edits to destination or stops [1] | Matches |
| Max added time setting (7 min) | UberX Share is designed to add no more than 8 min on average [1] | Matches, and v11 is stricter because the rider sets it |
| Rider sets a max price, drivers accept or counter, rider picks by price, rating, ETA and car | inDrive core flow [4] | Matches the home product |
| Drivers cannot raise the price after accepting | inDrive [4] | Matches (counter capped at +20%, then fixed) |
| "Same pod tomorrow" | BlaBlaCar Daily is built for repeat commutes with request and confirm [3]; Uber lets riders reserve up to 90 days ahead [6] | Matches the pattern |
| Woman driver shown as "Coming later" | Uber's women-driver option warns of limited supply, longer waits and no guaranteed match [6]; Careem's women drivers in Pakistan did not serve only women [2] | v11 is now consistent with the market's caution |

## Where v11 differs, and whether that is a problem

1. **Price is not known until the pod forms.** UberX Share prices are upfront, and in some markets the discount applies even with no match [1]. In v11 the seat drops as riders join, and only "your max" is fixed. That is inDrive-native and defensible, but the order screen should say plainly: "You never pay more than your max."
2. **The first rider picks the driver for everyone.** No precedent found. Uber assigns the driver; inDrive's choice is one rider choosing for one trip [4]. This is the most novel step in the flow and the one most likely to confuse co-riders. The 2-minute free exit in the review is the safeguard. Keep it visible on the co-rider side.
3. **Co-riders are shown by first name and verification before the seat is final.** Uber Share does not do this. It is a differentiator for the women-safety evidence, and also the main privacy surface. The privacy line is already on screen.
4. **Women-only means women co-riders, not a woman driver.** Uber's feature is the opposite: it is about the driver, and it sets rider gender from the first name [6]. VSisters in Pakistan is women drivers for women riders [2]. v11 is a third model. The new copy ("Your driver is most likely a man") is the honest version. Make sure it is the first thing a woman reads after switching it on.
5. **No pickup wait rule.** Uber's driver waits 2 minutes, then can cancel and charge a fee [1]. A pod with three pickups needs this more than a solo ride, and v11 has none. **Gap:** add one line on Driver coming ("Imran waits 2 min at each pickup") and a no-show rule in the PRD.
6. **Pickup is at each rider's location.** Lyft Shared Saver asks riders to walk a few blocks to a shared point to cut detours [5]. Worth a PRD open question for the Faizabad stretch, not a v11 change.

## Market risk the PRD should name

Swvl and Airlift, both commute pooling services, shut down in Pakistan in 2022, citing the funding downturn [7]. That was bus capacity, not car pods, but it is the local evidence that commute pooling is hard to make pay. It belongs in the PRD risks section next to driver supply.

## Changes suggested for v11 (small)

1. Order screen: "You never pay more than your max" under the stepper.
2. Driver coming: "Imran waits 2 min at each pickup."
3. Keep the free exit visible to co-riders, since the first rider picks the driver.

## Sources

1. Uber, UberX Share: https://www.uber.com/ro/en/ride/uberx-share/
2. Arab News on VSisters, Pakistan's first women-only ride-hailing: https://www.arabnews.pk/node/2614510/pakistan ; Dawn on Careem's women drivers: https://www.dawn.com/news/1301038
3. BlaBlaCar on BlaBlaLines (now Daily): https://newsroom.blablacar.com/news/blablacar-launches-blablalines-a-carpooling-app-for-commuting ; EPFL deck on the booking flow: https://www.epfl.ch/campus/mobility/wp-content/uploads/2026/06/Prsentation-app-EN.pdf
4. Express Tribune on inDrive bidding in Pakistan: https://tribune.com.pk/story/2639787/how-bidding-works-for-passengers-and-drivers-in-pakistan ; inDrive help: https://indrive.com/help/passengers/how-fares-are-calculated
5. Lyft, Introducing Shared Saver: https://www.lyft.com/blog/posts/introducing-shared-saver
6. Uber, Women's safety and Women Preferences: https://www.uber.com/ie/en/safety/womens-safety/
7. Dawn on Airlift's shutdown: https://www.dawn.com/news/1699317 ; Profit on Swvl's exit: https://profit.pakistantoday.com.pk/2022/11/24/mobility-startup-swvl-shuts-operations-in-pakistan-its-second-biggest-market/
