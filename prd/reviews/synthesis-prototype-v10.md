# Review Synthesis: Prototype v10

**Document reviewed:** prototype/index-v10.html (live as prototype/index.html), against prd/prd-v4.md
**PRD version:** v4
**Date:** 2026-12-03
**Reviews:** engineer-prototype-v10.md, director-prototype-v10.md, senior-pm-prototype-v10.md, plus the PM's own visual check

## Where all three agree

1. **The map was central Rio de Janeiro** (Catedral Metropolitana, Petrobras, Praça Tiradentes) behind "Blue Area, Islamabad" on six screens. All three call it the most visible credibility risk. **Status:** fixed in local v11, which uses an OpenStreetMap picture of Islamabad and Rawalpindi and the real road route (Jinnah Avenue, Faizabad, Murree Road, 16.1 km). Not pushed yet.
2. **Who picks the driver for a pod of 3 is undefined, and the Bids screen changes the dispatch model.** In the PRD the pod goes to one driver at a time and the driver accepts for the whole pod. The prototype shows parallel offers, and Ayesha alone chooses (lines 1461-1517). The Engineer adds two counters per pod (Sadia +15%, Imran +20%), offers that expire at 15 s for the passenger and 45 s for the driver, and "Back" from Check your pod resetting `countered`.
3. **A woman driver (Sadia) is in every offer list,** with a "Woman driver if available" preference (lines 834, 1333, 1463). The PRD has this at P2 with unknown supply (Q-D5). It answers the PRD's top open question with sample data.
4. **The women-only copy overclaims.** The order-screen switch says "Only ID-verified women ride with you" (line 1259), while the driver is most likely a man. The honest line is only in the preferences sheet. The sample data also makes women-only free and instant, but the evidence says women-only services run short of supply.
5. **P1 and P2 features are shown as if they ship:**
   - Ammi live sharing, on by default (line 842)
   - Call 15
   - the 4-digit code
   - the "Don't get in" plate-mismatch flow and its reports
   - the 3-screen Commute Circle in place of the one-tap "Same pod tomorrow"

   The pricing maths is correct throughout. The Engineer checked every number against the PRD worked example (1,620, 2,040, 765/680/595, 2,346, 2,448, 1,944).

## Where they disagree

- **How much to cut.** The Director would cut the ride-screen safety product and the Commute Circle before the demo. The Senior PM would keep the ride flow but label the P1 parts and fix the copy. The Engineer cares less about scope than about the two views sharing one state.
- **What the demo path is.** The Director says demo the default mixed pod, with one women-only flip as the option beat. The Senior PM wants a one-click women-only scenario and names matching the PRD run sheet (Hina, Mariam).
- **Bids screen.** The Senior PM likes Pool inside the real Bids pattern but wants "your seat" as the big number and "Choose Imran" instead of "Accept". The Engineer and Director question the pattern itself, because it implies parallel dispatch.

## Each reviewer's top callout

- **Engineer:** the passenger and driver views are two separate simulations. The driver is always Imran, and he can "Start pickups" before the riders' 2-minute review ends. "Pricing and matching are real" (line 775) is false for matching: it takes the first valid pair from 5 hard-coded riders, with no 800 m rule.
- **Director:** "If I deleted every P1 and P2 feature tonight, would your 90 seconds get weaker?"
- **Senior PM:** make "your seat" the big number everywhere (offer cards, the Pool tariff row, the forming meter), and rebuild Driver coming on the real "Driver is arriving" layout.

## PM's own findings (visual check)

- **Driver coming has a repelling layout** (lines 1597-1619). Restructure it on the DS and the real Ride flow "Driver is arriving" screen, in this order:
  1. H2 status line
  2. car, plate and car image in one row
  3. "Confirmation code" with lime digit chips
  4. driver cell with a call squircle
  5. pickup notes
  6. co-riders cell
  7. your share in cash ("Pay to the driver")
  8. pickup order in "Ride details"
  9. Share ride info, Call emergency services (red), and one "Cancel ride"

  Remove the boxed plate, the centred check card, the safety tiles and the second cancel control. The Senior PM review has the full mapping.
- **The car seat scheme should be more compact and schematic:**
  - a smaller body;
  - flat seat blocks with no gradient windows;
  - the driver marked by the wheel icon;
  - first names or initials only.

## Three questions the PM should answer before v11

1. In a pod of 3, whose tap commits the driver, and which dispatch model is demoed: the PRD's one driver at a time, or the real Bids list?
2. Which P1 and P2 features stay visible in the 90-second demo, and which are labelled "Coming later" or cut (woman driver, Ammi default, Call 15, Commute Circle)?
3. What is the demo path: the default mixed pod with one women-only flip, or a women-only scenario? Should the prototype's names match the run sheet?
