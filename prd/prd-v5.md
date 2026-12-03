# inDrive Pool: Daily Shared Commute, Islamabad to Rawalpindi: PRD

## Changes from v4
Source: PM decisions of 2026-12-03 on the prototype v10 reviews (`prd/reviews/synthesis-prototype-v10.md`, `prd/reviews/eval-decisions-v10.md`).
- **Dispatch is now the inDrive Bids pattern.** When the pod forms, nearby drivers each send one offer (the pod fare, or a higher pod fare capped at +20% of F). The rider who booked first chooses ("Choose Imran"). Every co-rider reviews the driver, car and co-riders for 2 minutes and can leave free; anyone pushed above their max reconfirms within 60 seconds. One price per driver, offers open 45 seconds. "Pod offered to one driver at a time" and "one counter per pod" are removed. CUJ #3, CUJ #4, the offer rule, the timeout table, must-have 5, the guardrail and the trade-offs are rewritten to match. T minus 8 and T minus 5 are kept and restated for Bids.
- **Women-only copy** is now "Only ID-verified women as co-riders. Your driver is most likely a man." wherever the option is described.
- **Demo scope:** woman driver preference stays P2 and is shown as "Coming later"; trusted-contact live sharing is P1 and off by default; the confirmation code, "Share ride info" and "Call emergency services" stay because they are on inDrive's real arriving screen. "Same pod tomorrow" goes straight to a weekly-saving confirmation. Commute Circle setup is a new P1 CUJ, not in the demo.
- **Run sheet:** the default mixed pod (Ayesha, with Usman and Hira) drives Fair Split, then one women-only flip as the option beat. The driver is Imran. The presenter says "best case" for women-only supply; the no-match screen is for Q&A.
- **Worked example** renamed to the prototype's riders (Ayesha 900, Usman 800, Hira 700). The numbers are unchanged.
- **Real versus mocked:** matching in the prototype is scripted on sample riders, not a real matcher. The table says so.
- **Q-P5 extended** (shares follow bids and ignore distance; rounding to PKR 10 not done now). **Q-P8 added** on the first booker choosing for the pod. Q-P6 and Q-P7 restated for Bids.

---

## Changelog (v4, kept for history)
**Applied from review synthesis:**
- **PM decision (not from a reviewer):** inDrive Pool is a general commute pool for every rider on the corridor, not a women-only product. Mixed pods are the default. Women-only pods are an option a woman rider can switch on, a P0 within the Match journey. Verified gender is required only for riders who use or are matched into women-only pods. Product name is "inDrive Pool" ("for Women" dropped). Metrics now report the overall pool plus a women-only segment cut. The women-safety evidence is kept to justify and size the option, and the honest male-driver framing applies to it.
- **All three reviewers:** P0 list rebuilt around the evidence. "Ride again tomorrow" is now P0 (screen-only in the demo, with a plain note that a real version is a scheduling system, per the Engineer). Per-rider payment is no longer its own P0; the preview and trip screens show each rider's share and "Pay the driver in cash" (mocked). Route, pickup order and drop-off order moved onto the preview card (Director, Senior PM).
- **Engineer, Senior PM, Director:** pricing written as a formula (section 6, "The pricing rule"), with a rupee worked example for 2 and 3 riders, a driver counter and a lowball bidder. Fair Split now follows from the formula instead of contradicting the bid.
- **Engineer, Director:** driver counter limited to one round, capped at +20% of the pod fare, with an auto-confirm rule and a timeout for every waiting state. The drop-out cost is stated as a trade-off in section 7 (also Senior PM). *(v5: replaced by the Bids rule.)*
- **Director:** section 4 now says plainly what Pool adds against WhatsApp carpools and against solo inDrive, and, for the women-only option, that the driver is still most likely a man. "Why us" and "why now" open section 1. A business line (commission and contribution against a solo trip) added to sections 3 and 7.
- **Engineer:** women-only matching requires verified gender, and the badges are defined (section 6). Women-only is a constraint on the whole pod, not a filter on one rider.
- **Engineer:** booking model fixed as scheduled departure, with matching closing 15 minutes before departure; the match metric is restated to fit. The time window is chained (every rider in a pod within 15 minutes of every other). Drop-offs and drop-off order added. 800 m is the matching rule and 1 km is the clustering screen, with the reason. Confirm order fixed: the driver is shown before a rider's seat is final. The privacy promise is restated to say it ends when the car arrives at the pickups. A precomputed, labelled sample dataset is specified for the demo.
- **Engineer, Senior PM:** missing Q-P3 added. "Rs X / Rs Y" placeholders replaced with sample numbers, labelled sample. The "counter once more" contradiction removed.
- **Senior PM:** the demo hook now uses the real teacher on this corridor (E12) instead of the team's composite analyst. A timed table for the 90 live seconds added, with everything else labelled "built, not demoed." CUJs rewritten around the user's moment and outcome. "Don't match me with them again" (from WhatsApp admins who remove members, E1) and a short pod code of conduct (E1) added as P1. The live trip sharing CUJ is rewritten for the parent who worries (E14).
- **Director's top question** is now the first open question in section 8, reframed for the women-only option, with an answer to which P0s survive each choice.
- **Evidence:** all IDs re-mapped to the rewritten `research/evidence-pakistan-commute-carpool.md` (cited as E#). Claims that relied on the old file and are not in the new one were removed: RASAI's "about 600 daily riders" and "40%" saving, the inDrive fourfold intercity growth figure, and the driver quote "your fuel costs more than the fare."
- **Claims removed:** every "first" and "zero new supply" claim. Per-seat pricing already exists (E25), and women-only shared commuting has run on this corridor since 2015 (E14).

**Rejected:**
- **Director: drop the driver counter and ship accept or decline only.** Rejected in favour of the PM's one-round rule. Bidding and countering is inDrive's core mechanic. The cost to pod survival is reduced by auto-confirming every rider whose share stays at or under her bid. The drop-out risk is measured as a guardrail with a named fallback (fixed seat price).
- **Senior PM: "matched within 5 minutes of tapping Find my pod" in the Match CUJ.** Rejected because the PRD now uses scheduled booking. Matching closes 15 minutes before departure, so a 5-minute promise from the tap would not mean anything.
- **Senior PM: sample Fair Split formula "max(sum of bids, driver's ask)".** Rejected in favour of the PM's formula, which ties the pod fare to the solo fare and makes each share fall as riders join.
- **Senior PM: off-route threshold (500 m for 1 minute) and alert in the P0 ride screen.** Not applied in P0. The live map is mocked, and an alert would promise detection the demo cannot do (Engineer's point). Live trip sharing with an off-route state stays P1; the threshold is an open question.
- **Senior PM: two quotes suggested for the pitch** (inDrive Pakistan saying ride-hailing offers "access to safer mobility choices for women," and WhatsApp carpools being "more reliable than... overbooked ride-hailing apps"). Not used, because neither is in the current evidence file. The first is in section 8 to verify.
- **Engineer: full 6-week pilot build plan in this PRD** (production state machine, routing service, billing). Not written here, because this is a hackathon PRD. The demo state and timeout table is in section 6. The pilot build estimate and owners are open questions.

**Moved to open questions:**
- Whether a male driver is acceptable to women who choose women-only, and whether the team changes the supply or narrows the option (Director). Q-U1.
- How rider identity and gender are verified, and whether inDrive Pakistan already runs a national ID check on riders (Engineer, Senior PM). Q-V1, Q-V2.
- inDrive's commission rate on a pooled fare and how it is collected from cash (Director, Engineer). Q-B3.
- Every pricing parameter: suggested seat price, 0.35 step, 0.5S floor, +20% counter cap, timeouts (Engineer). Q-P3 to Q-P7.
- A property of the PM's pricing rule found while writing the worked example: with shares strictly proportional to bids, every rider pays the same fraction of her bid, so the cap binds for all riders or for none. The "spread the excess to the others" clause therefore never triggers. Kept as a guarantee; whether to switch to a capped equal split is Q-P5.
- Data access for corridor trips, with an owner and a date (Engineer). Q-D2.
- Who reviews harassment complaints, and the pilot build estimate (Engineer). Q-O1, Q-O2.
- Why SheKab has not scaled, and why women-only services ran short of supply (evidence file). Q-U8.
- Whether women in mixed pods feel safe with male co-riders (raised by the PM decision; the evidence names male passengers as a fear, E8). Q-U2.

---

**Owner:** inDrive Pool hackathon team
**Status:** Draft v5
**Last updated:** 2026-12-03

**Sources.** Evidence: `research/evidence-pakistan-commute-carpool.md`, cited as **E#** (index in section 2). Pakistan inDrive driver reviews from `research/evidence-indrive-carpool-rides.md` item 12 are cited as **E19**. Scope: `research/hackathon-brief-indrive-pool.md` (FigJam board and case study deck), cited as **Brief**. The Brief is the team's plan, not evidence; every number taken from it is a hypothesis. Anything the product needs that the evidence does not support is marked **ASSUMPTION** and has a matching item in section 8. Rupee amounts in sections 6 and 7 are **sample values** chosen for the demo, not measured fares. References to inDrive's existing app screens (the Bids list, the "Driver is arriving" screen) describe the current product, not user evidence.

**Evidence caveat.** Every commuter quote came through a journalist or researcher. No Reddit, no first-hand forum posts, no interviews yet. Several items are snippet-only (marked in the index). The evidence file was researched with extra weight on women commuters, so women-safety evidence is strong and evidence about male commuters' needs beyond cost is thin. Evidence for payment pain, matching pain, detours and driver willingness to pool is zero.

---

## 1. Problem & User

**Why inDrive, why now.** Why now: petrol went from Rs253 to Rs415 a litre between February and May 2026 and twin-city ride fares rose up to 35% (E2), Careem ended ride-hailing in Pakistan in July 2025 (E22), and the federal harassment ombudsperson has put inDrive on notice over passenger safety (E5). Why inDrive: it already has licensed drivers and a bid-your-price mechanic in the twin cities, and ride-hailing rules are tightening around licensed platforms (E26), which a WhatsApp group is not.

### The problem
A daily commuter between Islamabad and Rawalpindi cannot keep paying solo ride-hailing fares that rose up to 35% this year while pay did not, and the cheaper shared option, a WhatsApp carpool, means getting into a stranger's car, with warnings aimed "to women in particular" (E2).

### The person
**Primary: a commuter who travels the Islamabad to Rawalpindi corridor every weekday without a car of their own.** Office workers, teachers and students on fixed hours (E1, E12, E14). Cost is the best-supported pain across all of them:
- "Our commute expenses have gone up, but our salaries have not." (E2). Peak fares "surged to as high as Rs1,800" (E2).
- "Local carpooling for daily office routes within Islamabad and Rawalpindi is equally popular." One Islamabad commuter went from Rs60,000 to Rs20,000 a month with "regular co-riders who split the cost" (E1), though he owns a car and shares the driving.
- The clearest real example on this corridor: teacher Sundus Bangash cut her monthly commute from Rs10,000 to about Rs7,000 by sharing rides with RASAI, until she found it "available in some specific areas of Islamabad and Rawalpindi only" (E12).
- What they do today: ride solo and absorb the cost, or join a WhatsApp carpool group, where "the arrangement is usually settled in minutes" (E1).

**Key segment: women commuters on the same corridor.** Cost hits them the same way ("I barely make Rs1600 teaching a day to be spending that on commute," a Karachi teacher, E9), and on top of it sits a fear of men:
- "I never felt comfortable with male captains" (E3). The ombudsperson's notices to inDrive and Yango cite unwanted sexual advances, verbal harassment and "frequent diversions from designated routes" (E5). 63% of twin-city women commuters said they suffered most from male passengers (E8); 90% of women in a Lahore audit report harassment on buses (E10).
- Families have a say. "Safety is very important to my parents." (E14). 70% of men in a Lahore brief would discourage female relatives from public wagons, but accept "a safe women's-only space" (E17).
- They already pay for women-only options: SheKab's monthly shared cab on this corridor at about Rs8,000 a month (E14), VSisters (E3).
- This is why women-only pods exist as an option. Without it, a pooled product is unlikely to attract many women: in a Lahore experiment, women valued women-only transport as much as an 81% discount on mixed transport (E13).

**What made sharing feel safe for everyone:** riding with the same people. "I now have regular co-riders" (E1); RASAI riders, particularly women, described a "sense of safety during the commute" from regular shared rides (E12).

The deck's persona details (junior analyst, 14 km each way) are the team's composite, not evidence. Q-U3.

**Secondary: an existing inDrive driver in the twin cities.** "Now when petrol prices go up, we're still negotiating the same old fares. We lose money, not the platform." (E18). One Pakistani driver misses a removed feature "allowing me to pick up rides along my route" (E19). Whether drivers will take 2 to 3 pickups for one combined fare, paid in cash by several riders, has **no evidence**. ASSUMPTION, Q-D1.

### Why it matters to them
It happens twice every weekday, and the cost rose this year while pay did not (E2). For women the constraint changes behaviour, not just comfort: women-only transport moved job applications as much as an 81% price cut (E13), and women "abandon their education and avoid jobs" because of unsafe transport (E16).

Why nobody has solved it, honestly stated:
- **Shared commute services in Pakistan left on economics, not trust.** Tripda shut because "our operating costs became too high" (E22); Swvl and Airlift closed citing the economy; Careem left Pakistan (E22). None is documented as failing on trust or too few matches.
- **Standalone carpool apps get almost no use.** CarSharePK 7 ratings, vCarpool Pakistan 0, Humsafar none since 2021, MAS Carpool 10 ratings at 2.7 (E23).
- **Women-only services run short of supply.** "No rides are ever available" (VSisters review, E4); twin-city women-only buses were withdrawn for lack of riders (E27, snippet-only). SheKab has run women-only shared commutes on this corridor since 2015 and has not scaled; we do not know why (Q-U8).
- **WhatsApp already matches fast and free** (E1). Pool has to win on identity, a licensed driver and a fixed fare, not on speed.

---

## 2. Evidence

The proof this problem is real, not a hunch.

### Evidence index
| ID | Source | What it supports |
|---|---|---|
| E1 | APP wire story on WhatsApp carpooling, reprinted by Express Tribune, 6 Oct 2025. One source, not two | Twin-city commute carpooling; savings; matching "in minutes"; admins remove problematic members; call for safety guidelines for women |
| E2 | Dawn, "Petrol pain doubles ride fares", 10 May 2026 | Fuel Rs253 to Rs415; fares up to 35%; peak fares to Rs1,800; warnings to women about strangers' cars; Bykea quote; irregular hours |
| E3 | Arab News, VSisters, 8 Sep 2025 | Discomfort with male captains; families told when riding with a woman driver |
| E4 | VSisters App Store reviews (PK) | "No rides are ever available"; fare high; "safe and welcoming space for women" |
| E5 | Express Tribune, FOSPAH notices to Yango and inDrive, 3 Dec 2025 | Harassment and route-diversion complaints against ride-hailing drivers |
| E6 | Express Tribune, Lahore arrest of ride-hailing driver, 5 Apr 2026 | Driver allegedly harassed and slapped a woman passenger |
| E7 | Express Tribune, Punjab harassment complaints, 31 May 2026 | About 100,000 women's harassment complaints in 2025 |
| E8 | Express Tribune, twin-cities "Gender spaces" study, 20 Oct 2017 | Half of women uncomfortable on public transport; 63% male passengers, 13.3% drivers as "problem creators" |
| E9 | Dawn, 9 Jun 2022 (Swvl, Karachi) | Commute cost equal to a teacher's daily pay; harassment on minibuses |
| E10 | Lahore Women's Safety Audit, 903 women (snippet-only) | 90% harassed on buses, 82% at stops |
| E11 | ARY News, female cab driver, 19 Sep 2026 | "some men book rides using accounts registered under women's names" |
| E12 | Arab News (Reuters), RASAI, 29 Mar 2019 | Teacher on this corridor Rs10,000 to about Rs7,000; limited coverage; regular rides felt safer; cash fares agreed in advance; small commission |
| E13 | Lahore randomised experiment (ADB working paper 2022; IZA DP 17883, 2025; 81% figure snippet-only) | Women-only worth as much as an 81% discount; "safety and social acceptability, rather than simply cost, are key constraints" |
| E14 | Dawn, SheKab, 9 Jan 2017 | Women-only monthly shared commute in the twin cities, about Rs8,000; "sharing a cab with other women meant the cost was divided"; parents' concern |
| E15 | Dawn, Karachi Pink Bus, 28 Mar 2024 | Women prefer the women-only bus; about 1,800 to 2,700 riders a day |
| E16 | Express Tribune, SheDrives, 9 Sep 2024 | Women "abandon their education and avoid jobs"; help button to Safe Cities |
| E17 | GLM-LIC policy brief 24, Lahore, 2018 (snippet-only) | 70% of men would discourage female relatives from public wagons; accept "a safe women's-only space" |
| E18 | Express Tribune, "Riding on empty", 10 Aug 2025 | Driver economics |
| E19 | inDrive Pakistan App Store driver reviews (`evidence-indrive-carpool-rides.md` item 12) | Fares too low; missed "pick up rides along my route" |
| E20 | Express Tribune, Savaree launch, 18 Apr 2014 | "fear and suspicion" as a barrier to carpooling |
| E21 | Dawn, vCarpool, 16 Feb 2020 | Trust issue "even more pronounced when it comes to women" |
| E22 | Tripda farewell 2016; Profit on Swvl 2022 and Dawn on Airlift 2022 (snippet-level); Geo on Careem 2025 | Shared mobility exits for costs and economy; Careem out of Pakistan ride-hailing |
| E23 | App Store listings: MAS Carpool, CarSharePK, vCarpool Pakistan, Humsafar | Near-zero traction; one woman's positive review |
| E24 | OLX Pakistan carpool category; Brandsynario on Facebook groups, 2022 | 3 OLX listings, all Karachi; Carpool Pakistan 18,000+ members; "Carpooling For Women Only - Karachi" |
| E25 | inDrive global City to City blog; Zimride 2012; Kazakhstan intercity seat pricing; inDrive Pakistan intercity page | Per-seat passenger pricing already exists; Pakistan intercity marketed as "a private car" |
| E26 | Islamabad ride-hailing framework (Jan 2026); Dawn on Punjab permits, 28 Jul 2026 | Rules tightening; nothing on pooling or gender matching; women-only precedent, no prohibition found |
| E27 | Islamabad women-only buses, Hyderabad pink buses, IGC 2017 (all snippet-only) | Women-only schemes withdrawn for lack of riders or serving few women |
| G | "Not found" in the evidence file | No evidence on payment pain, matching-speed pain, detours, no-shows, driver willingness to pool, or families' view of a woman sharing a car with people she does not know |

### Key quotes from research
- "Our commute expenses have gone up, but our salaries have not." (commuter Hamnah, Dawn, 10 May 2026, E2)
- "I now have regular co-riders who split the cost" (Shan Ali Khan, Islamabad, APP, E1)
- "Unfortunately the service is available in some specific areas of Islamabad and Rawalpindi only." (teacher Sundus Bangash on RASAI, E12)
- "Admins often play a vital role in managing trust, setting rules, and removing problematic members." (APP on WhatsApp carpool groups, E1)
- "I never felt comfortable with male captains, and the best thing is that their rates are much lower than other apps." (VSisters passenger Aisha Umar, Arab News 2025, E3)
- "some men book rides using accounts registered under women's names." (Amber Ehsan, Lahore female cab driver, ARY News 2026, E11)
- "sharing a cab with other women meant the cost was divided." (Ayesha Khan, SheKab rider, Dawn 2017, E14)
- "Safety is very important to my parents." (Masooma Zehra, NUST student, Dawn 2017, E14)
- "No rides are ever available + fare is high" (VSisters App Store review, 2025, E4)
- "I do not have regular hours, which makes carpooling tricky" (WhatsApp group member, Dawn 2026, E2)

### Patterns we saw
- **Cost is the common pain.** Every commuter source with figures ties rising fares to flat pay or names a saving from sharing (E1, E2, E9, E12, E14). This is what a general pool answers.
- **For women, the fear is men, not other women.** Of about 14 women-safety sources, every one that names a source of fear names men: drivers (E3, E5, E6, E8) or male passengers (E8, E9). None describes fear of other women.
- **Women-only beats price for women.** 4 independent signals: the Lahore experiment (E13), families accepting "a safe women's-only space" (E17), women paying for SheKab and VSisters (E14, E3), and women preferring the Pink Bus (E15).
- **Women-only services struggle on supply.** VSisters "no rides are ever available" (E4) and three withdrawn or small women-only bus schemes (E27).
- **Identity can be faked.** Men book under women's accounts (E11). A self-declared gender field cannot carry a women-only promise.
- **Familiarity made sharing feel safe.** Regular co-riders (E1), RASAI's regular rides (E12), SheKab's monthly pods (E14), and WhatsApp admins who remove people (E1).
- **Payment and matching speed are not reported pains.** Zero sources complain about splitting fares or cash; RASAI ran on cash agreed in advance (E12); WhatsApp matches "in minutes" (E1). Schedule fit (E2) and area coverage (E12) are the limits people mention (G).
- **Nobody asks to set their own price.** The pull is for safe and affordable (evidence file, willingness to pay). Per-seat bidding is the team's mechanic, not a user request.

### What this tells us
The cost problem is current and common to everyone commuting on this corridor (E1, E2, E12), so the product is a general commute pool. For women, cost collides with a strong, well-documented fear of men (E5 to E10) that changes whether they travel at all (E13, E16), and women value women-only far more than a discount (E13). So a general pool without a women-only option would likely leave women out, and the option is part of the MVP. Two limits apply to that option: women-only services have repeatedly run short of supply (E4, E27), and a women-only pod in an inDrive car still has a man in the driver's seat, which is where ride-hailing fear points (E3, E5, E6). Familiarity, the same people every day, is the trust mechanism that works for every rider (E1, E12).

---

## 3. Goals & Success Metrics

### Job to be done
When I commute between Islamabad and Rawalpindi every weekday, I want to share the car with the same few known co-riders at a price I agreed to in advance, so I pay much less than a solo ride without getting into a stranger's car.

### Success metrics
All targets are the Brief's pilot hypotheses, not evidence. Read at the end of a 6-week pilot on one corridor, weekday morning and evening peaks, existing inDrive drivers.

**Gate before the pilot:** the share of morning-peak inDrive trips on the corridor whose pickups fall within 1 km and 15 minutes of at least two other trips (Brief). The clustering screen uses 1 km on purpose, as a generous upper bound on historical trip points: if trips do not cluster even at 1 km, stop. If they pass, re-run at 800 m, the radius the product actually matches on (section 6). Q-D2.

**Overall pool:**
1. **Saving riders actually get.** Median rider share versus the median solo fare S for the same trip at the same hour. Hypothesis 30% to 45% lower (Brief). The pricing rule gives 32.5% in a pod of 2 and about 43% in a pod of 3 at equal bids, so the realised saving mostly tracks pod size. Outside reference: 30% for the teacher on this corridor (E12).
2. **Pods that fill.** Share of pool bookings that are in a driver-confirmed pod of 2 or more by 5 minutes before departure. Hypothesis 60% or more, restated from the Brief's "matched within 5 minutes," which does not fit a scheduled booking. Average riders per confirmed pod, hypothesis 2.2 or more (Brief).
3. **Repeat.** Share of week-1 pool riders who take 3 or more pooled rides in week 4, hypothesis 40% or more (Brief). Also the share of completed pods where at least two riders tap "Same pod tomorrow." The evidence cares most about this one (E1, E12, E14).
4. **Driver earnings per hour** on pooled trips versus solo trips on the same corridor and hours, hypothesis +15% (Brief). If drivers do not earn more, they will not take pods (E18, E19).
5. **inDrive contribution per pod versus the solo trips it replaces.** No target until the commission rate is known (Q-B3). With the same commission rate, a pod of n riders earns inDrive more than the solo trips it replaces only if fewer than 1 + 0.35 × (n - 1) of its riders would otherwise have ridden solo (section 7).

**Women-only segment cut:**
6. **Uptake:** share of women pool riders who switch on women-only. No target; this tells us how much of the value is the option.
7. **Women-only fill rate:** metric 2 for women-only pods alone, reported beside the overall number. Expect it to be lower; women-only services have run short of supply before (E4, E27).
8. **Women's repeat:** metric 3 for women riders, split by women-only and mixed pods.

**Guardrails:**
- Safety complaints per 1,000 pooled trips at or below the solo baseline on the same corridor (Brief), reported for mixed and women-only pods separately. Every harassment complaint on a pooled trip is reviewed individually (E5). Who reviews it is Q-O1.
- **Zero men in women-only pods.** Any confirmed case pauses women-only matching until the verification gap is closed (E11).
- **Mark-up drop-out.** Share of pods where the chosen driver's price is above the riders' combined bids that then lose a rider. If high, switch to a fixed seat price (section 7).
- **Co-rider exits after the choice.** Share of co-riders who leave in the 2-minute review after the first booker chooses a driver. If high, the first booker's choice is not working for the pod (Q-P8).
- **Cannibalisation.** Share of pool riders who were solo inDrive riders on the same route before the pilot. Feeds metric 5.

---

## 4. Solution Overview

The night before or the morning of, a commuter books the usual 8:30 trip from Blue Area to Saddar with "Share ride" on. She sees the solo price and a suggested seat price and sets the most she will pay for her seat. If she is a woman with a verified ID, she can switch on women-only, which reads "Only ID-verified women as co-riders. Your driver is most likely a man." Before matching closes she watches her pod form, and her share drops as each co-rider joins. Nearby inDrive drivers see the pod as one combined fare and each sends an offer: the pod fare, or a higher pod fare up to 20% more. The rider who booked first sees each offer as her own seat price and chooses the driver. Before any seat is final, every rider sees everyone in the car, the driver included, the route, the pickup and drop-off order, and exactly what to hand the driver in cash, and any co-rider can leave for free. After a good ride, one tap books the same pod for tomorrow.

The core promise: **pay a fraction of a solo fare, ride with the same people each day, and know who is in the car and what you will pay before you say yes.**

**What this adds, stated plainly:**
- **Against a WhatsApp carpool:** every co-rider has an inDrive account with name, photo and rating, the driver is a licensed inDrive driver, the trip is tracked, and the fare is fixed before pickup. Women-only pods add an ID check on every rider.
- **Against solo inDrive:** a lower fare. On safety, nothing new for a mixed pod; driver photo, car, plate and rating are already on every solo ride, and a mixed pod adds strangers in the back seat. For the women-only option, the only new safety layer is verified women co-riders.
- **What the women-only option does not change:** the driver is still most likely a man, and the evidence says the driver is the bigger fear in ride-hailing (E3, E5, E6). Pool does not claim to make women safe from the driver. The option's own wording says so ("Only ID-verified women as co-riders. Your driver is most likely a man."), the driver stays on the preview card so she decides with full information, and "Prefer a woman driver when available" is P2, shown in the demo as "Coming later."

What we will not claim: that this is the first per-seat carpool (false, E25), that women-only shared commuting is new on this corridor (SheKab, E14), that it needs zero new supply (unverified), or that earlier apps failed on trust (contradicted, E22).

---

## 5. Key CUJs (Critical User Journeys)

| Priority | Category | CUJ | Description |
|---|---|---|---|
| P0 | Book | As a commuter who leaves Blue Area at 8:30 every weekday, I want to switch on Share ride, see the solo fare next to a suggested seat price, and set the most I will pay for my seat, so I know before I book that a shared seat costs clearly less than solo | Cost is the best-supported pain (E1, E2, E12). Bid bounded between half the solo fare and the solo fare. |
| P0 | Match and Fair Split | As that commuter, I want to be grouped with one or two riders whose pickups add no more than 7 minutes to my trip, and watch my share drop as each one joins, so pooling visibly pays off before I commit | Mixed pods by default. The drop in share follows from the pricing rule (section 6). Matching parameters are ASSUMPTIONS (Q-D2, Q-D3). |
| P0 | Match: women-only option | As a woman commuter, I want to switch on "Only ID-verified women as co-riders. Your driver is most likely a man.", so the only people in the back seat with me are women whose identity inDrive has checked | Women value women-only as much as an 81% discount (E13); families accept "a safe women's-only space" (E17). Requires ID-verified gender (E11). Fills less often (E4, E27). Option within the Match journey, expanded in CUJ #2. |
| P0 | Driver offers and choice | As an inDrive driver waiting near Blue Area at morning peak, I want to see in one glance whether a 3-rider pod to Saddar pays more per hour than my usual solo run and send one offer, at the pod fare or up to 20% higher, so I take pods that are worth it. As the rider who booked first, I want to see each offer as my own seat price and choose the driver | Driver willingness has no evidence (G). ASSUMPTION, Q-D1. Uses inDrive's existing Bids pattern. One price per driver, capped at +20% of F. Who chooses is Q-P8. |
| P0 | Preview and confirm | As a rider whose pod has a chosen driver, I want to see my co-riders, the driver, the car, the route, the pickup and drop-off order, and my share with "pay the driver in cash" before my seat is final, and leave for free if I do not like it, so I know exactly who is in the car and what I will pay | Answers "cars with strangers" (E2) and route diversions (E5). Co-riders did not pick the driver, so the free exit matters. Payment is one line; no source reports payment pain (G). |
| P0 | Ride again tomorrow | As a rider getting out at Saddar after a pod that went well, I want to tap "Same pod tomorrow, 8:30" and be matched first with the same co-riders at the seat price I set today, so by Friday I ride with people I know | Best-evidenced trust mechanism (E1, E12); SheKab's monthly pods show people pay for recurring sharing (E14). Screen-only in the demo, ending on a weekly-saving confirmation; a real version is a scheduling system. |
| P1 | Trusted contact sharing | As a student whose parents worry about her commute, I want to choose a family contact and turn on live sharing of my pooled trip with them, so they can see where I am without calling me every ten minutes | Parents' concern (E14, E17). Off by default; the rider turns it on and picks the contact. Includes an off-route state; threshold is Q-O3. inDrive's existing "Share ride info" and "Call emergency services" rows stay on the arriving screen as they are today. |
| P1 | Weekly pod setup (Commute Circle) | As a rider who already rides with the same pod, I want to set the weekdays, the co-riders and my seat price once, so I do not rebook every evening | Recurring pods are well evidenced (E1, E12, E14). Needs the scheduling rules in Q-O4. Built in the prototype, not on the demo path. |
| P1 | Don't match me again | As a rider, I want to tap "Don't match me with them again" after a trip, privately, so I never share a car with someone who made me uncomfortable | The in-app version of WhatsApp admins "removing problematic members" (E1). Matters most in mixed pods (E8). |
| P1 | Rate the pod | As a rider, I want to rate my co-riders and driver after the trip, so the ratings on the next preview card mean something | Feeds the preview card. No direct evidence. |
| P1 | Pod code of conduct | As a rider, I want to see three short pod rules on the preview card (no extra stops, no asking for phone numbers, report anything) before I confirm, so everyone in the car knows what is expected | Users asked for "community-created safety guidelines, especially to support women participants" (E1). |
| P2 | Woman driver | As a woman rider in a women-only pod, I want to tick "Prefer a woman driver when available", so I can remove the man from the car when supply allows | The strongest answer to the main fear (E3), and the hardest to supply (E4). Q-D5. Shown in the demo as "Coming later." |
| P2 | Digital split payment | As a rider, I want to pay my share in the app instead of cash | No source reports cash as a problem (G, E12). Later. |
| P2 | Workplace badge | As a commuter, I want a badge showing my employer, so co-riders trust me faster | Screen-only per Brief. No direct evidence in the current file. |
| P2 | One-off shared trip | As a rider, I want to pool a one-off trip to an exam centre or the airport | Brief use case 2. No evidence. |
| P2 | Flexible hours | As a commuter without regular hours, I want same-day matching with a wider window | Irregular hours make carpooling "tricky" (E2). The scheduled model does not serve this commuter. |

P0 = must have for MVP. P1 = next release. P2 = someday. The women-only option is a P0 inside the Match journey, so section 6 expands five P0 journeys.

---

## 6. MVP Scope

This section expands the P0 CUJs into product detail for the hackathon prototype and the pilot.

### The pricing rule
All parameters are ASSUMPTIONS with a matching question (Q-P3 to Q-P6).

- **S** is the solo fare the app quotes for the corridor trip at that time (inDrive's recommended solo price).
- **Pod fare F(n) = S × (1 + 0.35 × (n - 1))** for n riders, n = 1 to 3. A pod of 2 costs 1.35S, a pod of 3 costs 1.70S. This is the combined fare the drivers see.
- **Bid b_i** is the most rider i will pay for the seat, between 0.5S and S.
- **Suggested seat price = 0.675S**, the equal share in a pod of 2. At that price, two riders exactly cover F(2). Q-P3.
- **Each share = F × b_i / Σb**, never above the rider's bid without the rider confirming. F is the pod fare at the chosen driver's price.
- **Fair Split follows from F/n falling:** S, 0.675S, 0.567S. At equal bids each share drops about 32% with 2 riders and 43% with 3, inside the 30% to 45% hypothesis.
- **A pod forms only when Σb ≥ F(n).** Because shares are strictly proportional to bids, every rider pays the same fraction F/Σb of their bid. So either every share is at or under its bid, or every share is above. The "spread the excess across the others pro rata, driver's fare unchanged" clause is kept as a guarantee, but under this rule it never triggers. Whether to move to a capped equal split, where it would, is Q-P5.

**Worked example, Islamabad (Blue Area) to Rawalpindi (Saddar), 8:30 weekday. All values are sample values.** S = Rs1,200 (Dawn reports peak fares up to Rs1,800, E2). Suggested seat price Rs810. Floor Rs600. The sample pod is the demo's default mixed pod. With women-only on, the demo pod is Sana (bid Rs800) and Hira, and every number below is the same.

| | Ayesha (rider 1, booked first) | Usman (rider 2) | Hira (rider 3) | Pod fare the driver sees |
|---|---|---|---|---|
| Bid | Rs900 | Rs800 | Rs700 | |
| Pod of 2 (Σb = Rs1,700) | **Rs858** | Rs762 | not yet | **Rs1,620** |
| Hira joins, pod of 3 (Σb = Rs2,400) | **Rs765** | Rs680 | Rs595 | **Rs2,040** |
| Ayesha chooses an offer at +15% (Rs2,346) | Rs880, within bid | Rs782, within bid | Rs684, within bid | Rs2,346 |
| Ayesha chooses an offer at +20% instead (Rs2,448) | Rs918, confirmed by her choice | Rs816, must reconfirm | Rs714, must reconfirm | Rs2,448 |

**What changes on Ayesha's screen when Hira joins:** her share drops from Rs858 to Rs765, a line reads "Hira joined. Your seat: Rs765 (was Rs858). Solo: Rs1,200," and her saving against solo goes from 29% to 36%. The pod fare goes from Rs1,620 to Rs2,040.

**The lowball trade-off, said out loud.** Hira bid Rs200 less than Ayesha and pays Rs170 less for the same corridor. Proportional shares reward lower bids. The 0.5S floor limits how low a rider can bid; it does not limit how low a share can land (Rs595 here, under the Rs600 floor), because the higher bidders carry more of the fare. Lowballing also has a cost to the pod: a low bid lowers Σb, which makes a pod less likely to cover F and more likely to need reconfirmation when the chosen driver priced above F. We accept this to keep "you set your price." If it feels unfair in testing, the alternative is a capped equal split (Q-P5).

### The driver offer rule and the order of events
This follows inDrive's existing Bids pattern, where a rider sees several driver offers and picks one.
- **When matching closes, the pod goes to nearby drivers** with "Accept pools" on, as one card with the combined pod fare F.
- **Each driver sends one offer:** accept F, or name a higher pod fare, capped at +20% of F. One price per driver per pod; he cannot change it or counter again. **Each offer stays open 45 seconds.**
- **The rider who booked first chooses.** She sees the offers as a list. Each shows her own seat at that driver's price as the big number, with the pod fare small beside it, and a line: "You choose for the pod. Your co-riders get 2 minutes to review; leaving is free." She taps "Choose Imran." Other offers lapse when she chooses.
- **Shares rescale to the chosen price** by the same formula. If the chosen pod fare is at or under Σb, every share stays at or under its bid and nobody needs to reconfirm on price. If it is above Σb, every share is above its bid: the first booker saw her new seat before she tapped, so her choice is her confirmation; **every co-rider must reconfirm within 60 seconds.** Because shares are proportional, it is always all riders or none.
- **Every co-rider then gets a 2-minute review** with the driver, the car and the co-riders. Leaving in that window is free. A seat is final when the window closes.
- **A rider drops** (leaves, or does not reconfirm): the pod **re-prices for the rest** at F(n - 1) × (1 + the chosen driver's mark-up %) and goes back to the same driver to accept or decline, with no new price. Anyone whose share rises above what they last confirmed must reconfirm again (60 seconds). Nobody pays more than they last agreed to without tapping. If fewer than 2 riders remain, the pod **reopens for offers** if it is before T minus 8, or the remaining rider is offered solo at S.
- If a re-priced share would reach the solo fare, the screen says so and offers solo at S instead.
- **The driver is always shown before a seat is final.**

**Timeouts for every waiting state** (ASSUMPTION, Q-P7). T is the pod's departure time, the earliest requested time among its riders.

| State | Limit | What happens at expiry |
|---|---|---|
| Booking and pod forming | Open until T minus 15 minutes | Matching closes; pods of 2 or 3 are shown to nearby drivers for offers |
| Each driver offer | 45 seconds | The offer disappears from the first booker's list; new offers can keep arriving |
| First booker chooses a driver | By T minus 8 | No driver chosen: every rider is told and offered solo at S. T minus 8 leaves room for the 2-minute review and a 60-second reconfirm before the lock |
| Co-rider review after the driver is chosen | 2 minutes | Silence keeps the seat (the share is within the bid) |
| Reconfirm when a share rises above the rider's max | 60 seconds | Silence drops the rider; pod re-prices or reopens |
| Chosen driver re-accepts a re-priced pod | 45 seconds | Decline or silence: pod reopens for offers if before T minus 8, otherwise solo at S |
| Pod locked | By T minus 5 | Anything unresolved is offered solo at S |

### Badges and what every rider sees
- **Every rider in every pod** sees each co-rider's first name, photo, rating (or "New to Pool"), pickup neighbourhood, and verification level. First name and photo mean a woman in a mixed pod can see whether men are in the pod before her seat is final, and leave for free.
- **"Phone verified"**: the inDrive account has a confirmed phone number. ASSUMPTION that every inDrive rider account in Pakistan has this (Q-V1).
- **"ID verified"**: inDrive has matched the rider's name, photo and gender to a national ID (CNIC) check. Optional for mixed pods. **Required** for any rider who switches on women-only or is matched into a women-only pod, because men book under women's accounts (E11) and a self-declared field would break the promise on day one. Whether inDrive already runs CNIC checks on riders in Pakistan, and at what cost, is unknown. ASSUMPTION, Q-V1. Shared accounts are a further gap (Q-V2).

### Real versus mocked in the hackathon prototype
| Part | In the demo | Notes |
|---|---|---|
| Pricing: S, suggested seat price, F(n), shares, Fair Split, driver price rescale | **Real**, on sample fares | The formula above. S = Rs1,200 is a sample value. |
| Matching | **Scripted sample data, not a real matcher** | 5 hard-coded sample riders (Usman, Sana, Hira, Bilal, plus Ayesha). The pod is picked from that list. The 800 m rule, travel-time matrix, per-rider detour limits and greedy insertion in CUJ #2 are the pilot spec and are not built. On-screen copy says "Pricing is real; matching is scripted on sample riders." |
| Driver offers (Bids list) | **Scripted** | Two sample male drivers: Imran at the pod fare and a second driver at +15%. The first booker chooses. Offers count down from 45 seconds. |
| Driver earnings per hour vs solo, inDrive commission | **Real calculation, illustrative inputs** | Trip times are sample values, so the uplift is an input dressed as an output. Label it "illustrative." |
| Timeouts | **Real timers, shortened where needed** | Shown as countdowns so the demo can run. |
| Route, GPS, pickup and drop-off ETAs | **Mocked** | Static map of Islamabad and Rawalpindi, times from sample values. |
| Payment | **Mocked** | One line: "Pay Rs765 to the driver in cash." |
| Verification badges, ratings | **Mocked** | Labels on sample profiles. No real ID check. |
| Women-only matching | **Scripted filter, not approved policy** | Not policy approval (Brief). Fills instantly on sample data; the presenter calls this "best case." |
| Driver is arriving: confirmation code, "Share ride info", "Call emergency services" | **Mocked, on inDrive's existing layout** | These rows already exist on inDrive's arriving screen. They are not new Pool safety claims. |
| Trusted-contact live sharing | **Mocked, off by default** | P1. The rider turns it on and picks the contact. |
| Woman driver preference | **Shown as "Coming later"** | P2. No woman driver appears in the sample offers. |
| Same pod tomorrow, push notifications | **Screen only / mocked** | One tap to a weekly-saving confirmation; in-app banners. Commute Circle setup is built but off the demo path (P1). |

### P0 CUJ #1: Book a shared seat at my price
**What the user expects:** The rider enters pickup (Blue Area), drop-off (Saddar) and departure 8:30 tomorrow, and switches on "Share ride." Two prices side by side: "Solo: Rs1,200" and "Suggested seat: Rs810" (sample values). Under them: "You ride with up to 2 others going your way. You pay only for your seat, in cash." The rider keeps Rs810 or types a maximum between Rs600 and Rs1,200. Below: "I can add up to 7 min for pickups" (ASSUMPTION, Q-D3) and, for women riders, the women-only switch, "Only ID-verified women as co-riders. Your driver is most likely a man." (CUJ #2). Tap "Book shared seat."

**Edge behavior:**
- Bid under Rs810: allowed, with a plain line: "At this price you need a co-rider who bids more than you to form a pod of 2."
- Bid outside Rs600 to Rs1,200: the field stops at the limit and says why.
- Outside the corridor or peak hours: Share ride is greyed out with "Pool runs Islamabad to Rawalpindi, weekday peaks only."
- First time: a one-screen explainer, once.

**What success looks like:** In one glance the rider sees a shared seat costs clearly less than solo, and they set the most they will pay.

### P0 CUJ #2: Get matched and watch my share drop, with the women-only option
**What the user expects:** After booking the rider sees "Your pod for 8:30. Matching closes at 8:15." As riders are matched, provisional co-riders appear with the details listed under "Badges and what every rider sees," and the share updates by the pricing rule: "You + 1 rider: Rs858. If one more joins, your seat drops." When the third joins: "Your seat: Rs765 (was Rs858)." At 8:15 the pod is sent to drivers for offers.

**The women-only option.** A woman rider sees the switch at booking, labelled "Only ID-verified women as co-riders. Your driver is most likely a man." If her ID is verified, she switches it on and is matched only with ID-verified women; the pod card is labelled "Women-only pod." If she is not ID verified, the switch is locked with "Verify your ID to ride in women-only pods," and she can still book a mixed pod. If she leaves it off, she may be matched with men, and she sees who they are before her seat is final. The option is visible at booking, not buried in settings, because women value it above a discount (E13).

**The match rule** for the pilot (all ASSUMPTIONS until corridor data arrives, Q-D2, Q-D3). The prototype does not run this rule; its matching is scripted on sample riders (see "Real versus mocked").
- Pickups and drop-offs within 800 m of the corridor route.
- Chained time window: every rider's requested departure within 15 minutes of every other rider's. The pod departs at the earliest requested time, and a rider picked up earlier than asked sees "Pickup 8:21, 9 minutes before your time."
- Max 3 riders. Each rider's added time against their own direct trip within their tolerance (default 7 minutes), from the travel-time matrix.
- Pickups in order along the corridor from the Islamabad end; drop-offs in order along the corridor toward Saddar.
- Mixed pods are the default. Women-only is a constraint on the whole pod: if any member chose women-only, every member must be an ID-verified woman, including women who did not switch it on themselves. If that member leaves, the constraint is not relaxed for people already in the pod.
- Greedy insertion: a new rider joins the pod where they add the least time, if every member's limits still hold.

**Edge behavior:**
- Only the rider at matching close: offered solo at Rs1,200. The Brief's "discounted solo fallback" is not shown, because who pays for the discount is unresolved (Q-B2).
- Pod of 2 is valid, priced at F(2).
- Women-only with no women available: she is told plainly and offered "Allow any co-rider" or solo. Never moved into a mixed pod silently.
- A provisional co-rider leaves before close: the share goes back up and the line says why ("A rider left. Your seat: Rs858").
- Bids too low to cover F: that pod is not formed; the matcher tries other combinations.

**What success looks like:** By 8:15 the rider sees a pod of one or two others and a seat price lower than the bid. A woman who chose women-only sees only verified women.

### P0 CUJ #3: Drivers send offers and the first booker chooses
**What the user expects, driver side:** A driver with "Accept pools" on sees a pod card: "3 riders, Rs2,040," stops in order (3 pickups, 3 drop-offs), "+12 min vs direct," and "About Rs2,340 per hour vs Rs1,850 solo (illustrative)." He has 45 seconds to send "Offer Rs2,040," raise the pod fare with a slider up to Rs2,448 (+20%) and send that, or skip. He sees the fare only as a total and sees no names or exact addresses until he is chosen. He sends one price; he cannot change it for this pod.

**What the user expects, first booker side:** Ayesha, who booked first, sees "Choose a driver" with each offer as a card: "Your seat Rs765" in large type, "Pod fare Rs2,040 · Imran's price" small, and the driver's photo, car, rating and arrival time. A second card reads "Your seat Rs880" for a driver at +15%. Above the list: "You choose for the pod. Your co-riders get 2 minutes to review; leaving is free." She taps "Choose Imran."

**Edge behavior:**
- She chooses an offer at or under the riders' combined bids: nobody reconfirms on price; co-riders get the 2-minute review.
- She chooses an offer above it: her card showed her new seat before she tapped; every co-rider must reconfirm within 60 seconds.
- A rider drops after the choice: the chosen driver sees the re-priced pod (for example, 2 riders at Rs1,944 after a +20% offer) and can accept or decline, not change his price.
- An offer is not chosen within 45 seconds: it disappears; new offers can still arrive.
- No driver chosen by T minus 8: every rider is told and offered solo.
- Adding a rider after a driver is chosen: not possible (Brief guardrail).

**What success looks like:** The driver sees in one card that this pod pays more per hour than a solo run and sends an offer. The first booker picks a driver in one tap, knowing her own seat price at each offer.

### P0 CUJ #4: Preview the pod, driver included, and confirm
**What the user expects:** When the first booker chooses a driver, every rider's screen shows one card (the first booker sees it too, and can still leave in the window):
- **The share** in large type: "Rs765. Pay the driver in cash at drop-off." Solo price shown small beside it.
- **The driver:** verified photo, first name, car model and colour, plate, rating, completed trips, and "Chosen by Ayesha" for co-riders.
- **Co-riders:** first name, photo, verification level, rating, pickup neighbourhood; "Women-only pod" label where it applies.
- **The route:** a static map of the planned route with numbered pickups and drop-offs, and the rider's own pickup and drop-off times.
- A 2-minute countdown, "Keep my seat" and "Leave pod."

**Edge behavior:**
- Rider leaves: no penalty. The others see "A rider left" and their re-priced shares; anyone pushed above what they last confirmed must reconfirm.
- The chosen price pushed a co-rider's share above the bid: Usman sees "Ayesha chose Imran at Rs2,448. Your seat: Rs816 (your max was Rs800)" with "Confirm Rs816" and a 60-second countdown.
- **Privacy:** before the car arrives, co-riders see only first name, photo, verification level and pickup neighbourhood; never phone number, surname or exact address. Once the ride starts, co-riders see where each person gets in and out. The app does not show exact pins to co-riders, but the neighbourhood-only promise ends at the pickup. Each rider's own card previews what others see. Whether photos help or expose is Q-U4.

**After the seat is final, "Driver is arriving"** uses inDrive's existing layout: status line, car and plate, confirmation code, driver with a call button, co-riders, "Pay to the driver" with the rider's share in cash, pickup order, then "Share ride info," "Call emergency services" and one "Cancel ride." These rows already exist in inDrive today; Pool adds only the co-riders and the share. Trusted-contact live sharing is P1 and off by default.

**What success looks like:** The rider keeps the seat without messaging anyone, because the card answers who is in the car, which way it goes, and what it costs.

### P0 CUJ #5: Same pod tomorrow
**What the user expects:** At drop-off, after the cash line, the rider sees "Ride with Usman and Hira again tomorrow at 8:30?" One tap books the same seat price (editable) and goes straight to a confirmation: "Same pod tomorrow, 8:30. Ride this pod every weekday and save about Rs2,175 a week against solo" (sample values: 5 × (Rs1,200 minus Rs765)). Tomorrow the matcher tries to put the same riders together first, then fills gaps by the usual rule. If the others also tapped, the rider sees "Your pod: Usman, Hira" the night before. The driver is not guaranteed.

**Edge behavior:**
- One co-rider does not rebook: the pod is filled by the usual rule and re-priced; the rider sees who is new before matching closes. A women-only pod stays women-only.
- The rider wants to stop: one tap, no penalty.
- Setting up a weekly pod (days, co-riders, seat price) is the P1 Commute Circle journey and is not in the demo.
- **Honest scope:** in the demo this is one tap and one confirmation screen. A real version is a scheduling system: holding riders a day ahead, partial pods, whether bids carry over, and whether a driver can be reserved in a marketplace that dispatches on demand (Q-O4).

**What success looks like:** On Friday the rider is in the car with the same people as on Monday.

### Demo run sheet (the 90 live seconds)
Hook before the live part: "Sundus Bangash teaches and commutes between Islamabad and Rawalpindi. Sharing rides cut her monthly cost from Rs10,000 to about Rs7,000, until she found the service only ran in some areas" (E12). The live path follows Ayesha, a sample rider, in the default mixed pod with Usman and Hira. Imran is the driver.

| Time | Screen | CUJ | What the judge takes away |
|---|---|---|---|
| 0:00 to 0:15 | Order: Blue Area to Saddar, 8:30, Pool tariff, Solo Rs1,200 vs suggested Rs810, Ayesha bids Rs900, women-only left off | #1 | Any commuter sets a price clearly below solo |
| 0:15 to 0:35 | Pod forming: Usman joins, seat Rs858; Hira joins, seat drops to Rs765 | #2 | Fair Split: pooling pays off, by a rule anyone can check |
| 0:35 to 0:45 | Option beat: back to Order, switch on women-only, "Only ID-verified women as co-riders. Your driver is most likely a man." Pod re-forms with Sana and Hira at Rs765. Presenter says "best case." Switch off again; the mixed pod returns | #2 option | Women can choose women-only, with an honest line about the driver |
| 0:45 to 1:00 | Choose a driver: "Your seat Rs765" from Imran at the pod fare, "Your seat Rs880" from a second driver at +15%; Ayesha taps "Choose Imran." Presenter: on Imran's side this pod pays about Rs2,340 an hour vs Rs1,850 solo (illustrative) | #3 | inDrive's own Bids pattern, and the driver earns more, so supply can show up |
| 1:00 to 1:15 | Review card: driver, car, Usman and Hira, route with numbered stops, "Rs765, cash," Keep my seat; then Driver is arriving | #4 | Everyone in the car is visible, driver included, before it is final; co-riders can leave free |
| 1:15 to 1:30 | Drop-off: "Same pod tomorrow, 8:30" with Usman and Hira, then the weekly-saving confirmation | #5 | It becomes a known group, and the saving adds up |

**Built, not demoed:** the driver offer view, a choice above the combined bids and co-rider reconfirm, rider leaving and re-pricing, no-driver fallback to solo, women-only with no match (ready for Q&A), low-bid warning, unverified rider blocked from women-only, privacy preview of the rider's own card, Commute Circle setup (P1), trusted-contact sharing (P1, off by default), woman driver preference ("Coming later").

### Explicitly out of scope for MVP
- **No-show handling:** not in the demo (Brief). No evidence on no-shows (G). Needed before a pilot (Q-D4).
- **Trusted-contact live sharing, live trip map, off-route alert:** P1. The planned route is on the preview card; detecting deviation is not promised. The existing "Share ride info" and "Call emergency services" rows stay as inDrive ships them today.
- **Weekly pod setup (Commute Circle):** P1. The demo uses one tap to "Same pod tomorrow."
- **Digital payment:** P2. Cash only, as RASAI ran (E12).
- **Private car owners offering seats:** later. Pool uses licensed drivers to stay inside tightening rules (E26).
- **Adding riders after a driver is chosen, en-route pooling:** against the Brief's guardrail.
- **Intercity integration:** later. inDrive markets Pakistan intercity as "a private car" (E25); reuse is unverified (Q-B4).
- **Women drivers as a matching option:** P2, shown as "Coming later." Supply in inDrive's twin-city base is unknown (Q-D5).
- **Other corridors, off-peak hours, irregular schedules.**

---

## 7. Requirements & Trade-offs

### Must-haves
1. **Share toggle and per-seat bid** between 0.5S and S, with the suggested seat price 0.675S and the solo price beside it.
2. **The pricing rule** (F(n), proportional shares, pod forms only when bids cover F), with Fair Split shown live as riders join.
3. **Scheduled corridor matching:** 800 m from the route for pickups and drop-offs, chained 15-minute window, max 3, detour cap, pickup and drop-off order along the corridor, matching closes at T minus 15. Mixed pods by default. (Scripted on sample riders in the prototype.)
4. **Women-only option** for ID-verified women, as a whole-pod constraint, worded "Only ID-verified women as co-riders. Your driver is most likely a man." (CNIC check assumed, Q-V1). Policy check pending (Q-P1); the demo filter is not approval.
5. **Driver offers on the Bids pattern:** each nearby driver sends one price (F, or up to +20% of F), open 45 seconds; the first booker chooses; shares rescale; co-riders get a 2-minute free review and reconfirm within 60 seconds if pushed above their max; a timeout on every waiting state.
6. **Preview card shown before a seat is final:** co-riders, driver, car, planned route, pickup and drop-off order, the share and "pay the driver in cash."
7. **Same pod tomorrow** (screen-only in the demo, ending on a weekly-saving confirmation).

This changes the Brief's scope lock: per-rider payment is no longer a must-have, and the recurring pod is.

### Nice-to-haves
1. Trusted-contact live sharing, off by default, with an off-route state (P1).
2. Weekly pod setup, Commute Circle (P1).
3. "Don't match me with them again" (P1).
4. Ratings after the trip (P1).
5. Pod code of conduct on the preview card (P1).
6. Woman driver preference, shown as "Coming later" (P2).
7. Workplace badge (P2, screen only).

### Business check (illustrative)
Commission rate ASSUMPTION: 10% on F and on S (Q-B3). Trip times are sample values from the demo matrix: 35 minutes direct, +7 for a pod of 2, +12 for a pod of 3.

| | Fare | inDrive at 10% | Driver | Minutes | Driver per hour | inDrive per rider |
|---|---|---|---|---|---|---|
| Solo | Rs1,200 | Rs120 | Rs1,080 | 35 | Rs1,851 | Rs120 |
| Pod of 2 | Rs1,620 | Rs162 | Rs1,458 | 42 | Rs2,083 (+12.5%) | Rs81 |
| Pod of 3 | Rs2,040 | Rs204 | Rs1,836 | 47 | Rs2,344 (+27%) | Rs68 |

What this says:
- **Drivers:** a pod of 3 clears the +15% hypothesis with room; a pod of 2 clears it only if pickups add about 6 minutes or less. Pods of 2 are where driver acceptance is at risk, and women-only pods are the most likely to stop at 2.
- **inDrive:** a pod earns more per car trip than one solo trip, but less per rider. If all three riders would otherwise have ridden solo, inDrive earns Rs204 instead of Rs360. With the same commission rate on both, a pod beats the solo trips it replaces only if fewer than 1.35 (pod of 2) or 1.7 (pod of 3) of its riders came from solo. Pool pays off for inDrive only if most pool riders are new to ride-hailing on this route. That is the Brief's hypothesis and is unmeasured.
- Not counted: ID checks, safety review staff, and any solo fallback discount (Q-B2, Q-O1, Q-V1). Tripda died of operating costs (E22).

### Trade-offs we are making
- **General pool with a women-only option over a women-only product.** A general pool draws from every commuter on the corridor, which gives pods the best chance to fill, and cost is the pain everyone shares (E1, E2, E12). We accept that mixed pods put strangers, including men, in the back seat with women who did not switch the option on (E8), and that a mixed pool alone is unlikely to attract many women (E13). The option, the preview before confirm and free leaving are how we answer that.
- **Recurring pod as a P0 over per-rider payment as a P0.** Familiarity is the best-evidenced trust mechanism (E1, E12, E14); payment pain has zero sources (G). Both are mocked, so the swap costs no build time. We accept that "Same pod tomorrow" is a screen, not the scheduling system it needs to be.
- **Per-seat bidding with parallel driver offers over a fixed seat price.** Riders naming a price and drivers answering with their own is inDrive's mechanic, and the Bids list is a screen judges and riders already know. Nobody in the evidence asks to set their own price, and the shared commutes that worked ran on fares agreed in advance (E12) or a monthly price (E14). We keep one price per driver, capped at +20%. **The cost: when the first booker picks an offer above the riders' combined bids, every co-rider must reconfirm within 60 seconds, and any one who does not respond drops, re-prices the rest and may collapse the pod.** That lowers metric 2. If the mark-up drop-out guardrail is high in the pilot, the fallback is a fixed seat price with drivers accepting or skipping only.
- **The first booker chooses for the pod over a vote or a system pick.** One tap keeps it to inDrive's existing Bids screen and avoids a three-way decision against 45-second offers. We accept that co-riders do not pick their driver: they may get a pricier or less-preferred driver than they would have chosen, and their only answer is to leave in the 2-minute window. The free exit and the 60-second reconfirm are what make this acceptable; whether it holds up is Q-P8.
- **Proportional shares over equal shares.** It keeps "you set your price," and it means a lower bidder pays less for the same seat. The floor limits the bid, not the share.
- **Existing, mostly male drivers over women drivers.** No new supply is needed for a pilot, and drivers are licensed (E26). For women who choose women-only, the main fear they describe, the male driver (E3, E5, E6), is not removed. The option's wording says so, we show him on the preview so the choice is informed, and we test acceptability first (Q-U1).
- **Verified gender for women-only over self-declared.** Men book under women's accounts (E11). We accept fewer eligible riders for the option and a verification build the team does not own. Mixed pods do not require it, so the general pool is not blocked on it.
- **Scheduled booking over on-demand.** Batch matching at T minus 15 fills pods better for fixed-hour commuters. Commuters without regular hours (E2) are not served.
- **Cash over digital.** Matches RASAI (E12) and avoids building money handling for a pain nobody reported. No money at stake for no-shows.
- **One corridor over coverage.** RASAI's riders complained about "some specific areas" (E12). One corridor repeats that on purpose, to see whether pods fill before expanding.

---

## 8. Risks & Open Questions

### Go/no-go before a pilot
1. **Clustering data (Q-D2).** Share of morning-peak trips within 1 km and 15 minutes of at least two others; if it passes, re-run at 800 m. This decides the whole product.
2. **Interviews (Q-U1, Q-U2).** 5 to 8 commuters on the corridor, at least half women, with one family member each where possible (evidence file recommendation). The questions that decide the women-only option: would she, and her family, accept a women-only pod with a male inDrive driver? Would she ride in a mixed pod at all?
3. **Verification (Q-V1).** Can inDrive verify rider gender against a national ID in Pakistan? If not, the general pool can still ship, but the women-only option cannot.
4. **Policy (Q-P1, Q-P2).** Written answer on pooled multi-payer rides and on gender-based matching, at both ends of the corridor.

### What could kill this
- **Feasibility of liquidity:** if corridor trips do not cluster, pods will not reach 2 riders at peak. Women-only pods are worse: women-only services have repeatedly run short of rides or riders (E4, E27), SheKab has not scaled on this same corridor (E14), and women-only plus ID-verified plus a 15-minute window shrinks the pool further. The demo's instant women-only fill is a best case on sample data, not a forecast.
- **User trust or adoption:** commuters may not choose a pooled car over a free WhatsApp group (E1) or over solo. Women may avoid mixed pods (E8, E13), and women who choose women-only may still refuse a male driver, or their families may (E3, E5, E17). No source covers families' view of a woman sharing a car with people she does not know (G).
- **Verification:** without a real ID check, one man booking under a woman's account (E11) inside a women-only pod would be a safety incident under a regulator already watching inDrive (E5).
- **Driver acceptance:** no evidence that drivers will take 2 to 3 pickups and cash from several riders (G). Pods of 2 barely beat solo per hour in the sample maths.
- **Business or cost:** pooled riders earn inDrive less per rider than solo riders. If most pool riders come from solo inDrive, Pool shrinks revenue. Every shared commute service that left Pakistan cited costs or the economy (E22).
- **Competition:** WhatsApp is free and fast (E1); SheKab and VSisters already offer women-only (E14, E3).
- **Regulation:** ride-hailing rules are tightening in Islamabad and Punjab and say nothing about pooling or gender matching (E26).

### Open questions
Each ASSUMPTION in this PRD maps to one item below.

**User research**
- **Q-U1 (top question):** If women who want women-only, or their families, will not accept a male inDrive driver, does the team change the **supply** (women drivers) or the **user** of the option (accept that women-only serves fewer women and lead with cost for everyone)? Our current answer: the general pool and all five P0 journeys survive either way, because cost is the main pain for every commuter. If supply changes, "Prefer a woman driver" moves from P2 to P0 and the women-only option becomes the strongest part of the pitch. If not, the women-only option stays but the pitch must not lead with women's safety. Unanswered until interviews.
- **Q-U2:** Will women ride in mixed pods with male co-riders at all, and how do families view a woman sharing a car with people she does not know (E8, G)?
- **Q-U3:** Who exactly is the first rider: office worker, teacher or student; distance; fixed hours? The deck's analyst is a composite. What do male commuters need beyond cost? The evidence is thin there.
- **Q-U4:** Do co-rider photos help riders decide, or expose them?
- **Q-U5:** Does a recurring pod, not a per-trip match, change whether people join? Supported (E1, E12, E14), not tested.
- **Q-U6:** How are fares split in WhatsApp groups and SheKab today; is there friction (G)?
- **Q-U7:** Do riders want to bid, or would they rather see a fixed seat price? Nobody in the evidence asks to set their own price.
- **Q-U8:** Why has SheKab not scaled, is it still running, and why did VSisters run short of rides (E4, E14)?

**Policy and pricing**
- **Q-P1:** Is gender-based matching allowed in Pakistan and under inDrive policy? Precedent exists, no ruling found (E26).
- **Q-P2:** Do the Islamabad framework and Punjab permits cover pooled rides with several paying riders (E26)?
- **Q-P3:** Is 0.675S the right suggested seat price, and from what fare data is S taken by hour?
- **Q-P4:** Is 0.35S per added rider the right step for drivers and riders?
- **Q-P5:** Is the 0.5S floor right, and should shares stay proportional to bids or move to a capped equal split, where the "spread the excess" guarantee would apply? Two further problems with proportional shares: **(a) shares follow bids and ignore distance**, so a rider who travels the whole corridor and bids low can pay less than a co-rider who gets out halfway; nothing in the rule corrects for it. **(b) Rounding:** shares such as Rs765, Rs680 and Rs595 are awkward to hand over in cash. Rounding to PKR 10 (with a rule so shares still add up to F, and an owner for the gap) is not done now, because it breaks the worked example the pitch quotes. Answer ready for Q&A; decide before a pilot.
- **Q-P6:** Is +20% the right cap on a driver's offer, and is one price per driver enough for drivers?
- **Q-P7:** Are the timeouts (T minus 15 close, 45-second offers, first booker chooses by T minus 8, 2-minute review, 60-second reconfirm, 45-second re-accept, T minus 5 lock) workable at peak?
- **Q-P8:** Is the first booker the right person to choose the driver for the pod? What happens if she does not choose before T minus 8 while offers are waiting: does the choice pass to the next rider in booking order, or does the system pick the lowest offer? How often do co-riders leave after her choice (guardrail in section 3)?

**Verification**
- **Q-V1:** Does every inDrive rider account in Pakistan have a confirmed phone number, and does inDrive run CNIC (NADRA) checks on riders? If not, what vendor, cost, legal and privacy review does an ID check need?
- **Q-V2:** How do we stop an ID-verified woman's account being used by a man (E11)? A selfie check at booking is one option; untested.

**Driver side**
- **Q-D1:** Will twin-city drivers accept 2 to 3 pickups for one fare and cash from several riders (G)?
- **Q-D2:** What share of peak trips cluster at 1 km and at 800 m within 15 minutes? Who owns access to anonymised trip data, and by what date (Brief open decision)?
- **Q-D3:** Is 7 minutes the detour riders accept, and what added time do drivers accept (G)?
- **Q-D4:** No-show rules: grace period, skip, and who absorbs the lost share.
- **Q-D5:** How many women drivers does inDrive have in the twin cities?

**Business and data**
- **Q-B1:** Corridor baselines: solo fare by hour, trip volume, trip time, safety complaints per 1,000 trips.
- **Q-B2:** Who pays for a "discounted solo fallback" when no pod forms?
- **Q-B3:** What commission does inDrive take on a pooled fare (10% assumed here), and how is it collected when each rider pays cash?
- **Q-B4:** Is any Intercity seat-sharing logic live in Pakistan to reuse? The Pakistan page says "a private car" (E25).
- **Q-B5:** Does RASAI still operate on this corridor (E12)?
- **Q-B6:** Would a weekly or monthly pod price, like SheKab's (E14), work better than daily bids?
- **Q-B7:** Has inDrive Pakistan publicly said ride-hailing offers "safer mobility choices for women"? A reviewer cited Dawn, 10 May 2026, but it is not in the evidence file. Verify before using it in the pitch.

**Operations and build**
- **Q-O1:** Who reviews harassment complaints on pooled trips, how fast, and with what authority to suspend?
- **Q-O2:** What does a pilot cost to build in the production rider app, driver app, dispatch and pricing, and who in inDrive Pakistan owns it? The 6 weeks are run time, not build time.
- **Q-O3:** What counts as off-route (distance, duration), and what does the rider get to do about it?
- **Q-O4:** How would "Same pod tomorrow" and the weekly Commute Circle work for real: day-ahead holds, partial pods, carried-over bids, driver reservation, and when a rider's seat is confirmed the evening before?

### Pitch corrections for the 3-minute demo
- Product name is "inDrive Pool." Lead with cost for every commuter; present women-only as an option with its own evidence (E13).
- Open with the real teacher on this corridor (E12), not the composite analyst.
- Replace "trust, coordination, payment, matching are the gap" with "fares are up 35% and the cheap option is a stranger's car" (E2).
- Do not say "first carpool model where each rider names their own seat price" (false, E25), "zero new supply," or that women-only pods are new (E14).
- Do not say earlier apps failed on trust (E22).
- Do not imply Pool makes the driver safer than on a solo inDrive ride. Say what it adds: a lower fare, a fixed price, a familiar pod, and verified women co-riders for those who choose it.
- On the women-only flip, say "best case": women-only services have run short of supply before (E4, E27). Keep the no-match screen for Q&A.
- Do not say matching is real. Say "pricing is real; matching is scripted on sample riders."
- Show every pilot number as a hypothesis and every rupee amount as a sample value.
