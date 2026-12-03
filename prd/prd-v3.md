# inDrive Pool: Daily Shared Commute for Women, Islamabad to Rawalpindi: PRD

> **About this version.** v3 is a new product direction, not an iteration of v2. v1 and v2 were about labelling existing inDrive Intercity orders in Kazakhstan as private or shared. v3 is a hackathon entry for a different market, a different trip type and a different user: a daily within-city commute pool in Pakistan, on one corridor (Islamabad to Rawalpindi), for women commuters, where each rider bids for one seat, up to 3 riders form a pod, and the driver accepts or counters one combined fare. Two lessons carry over from v2: show riders who else is in the car before they commit, and do not promise what the app cannot enforce. Nothing else in v2's scope applies here.

**Owner:** inDrive Pool hackathon team
**Status:** Draft v3 (new direction)
**Last updated:** 2026-12-03

**Sources.** Evidence: `research/evidence-pakistan-commute-carpool.md`, cited below as **P#** (index in section 2). Pakistan driver reviews from `research/evidence-indrive-carpool-rides.md` item 12 are cited as **P18**. Scope: `research/hackathon-brief-indrive-pool.md` (FigJam board and case study deck), cited as **Brief**. The Brief is the team's plan, not evidence. Every number taken from it is a hypothesis. Anything the product needs that the evidence does not support is marked **ASSUMPTION** and has a matching item in section 8.

**Evidence caveat up front.** About 20 sources, all journalist-mediated or app-store listings. No Reddit, no first-hand forum posts, no interviews yet. The main twin-city WhatsApp carpool source (P1) is a single wire story printed twice. Read every claim below with that in mind.

---

## 1. Problem & User

### The problem
A woman commuting daily between Islamabad and Rawalpindi pays solo ride-hailing fares that rose up to 35% in 2026 while her salary did not, and the cheaper option people use today, a WhatsApp carpool in a stranger's car, comes with safety warnings aimed specifically at women (P2, P1).

### The person
**Primary: a woman who commutes every weekday on the Islamabad to Rawalpindi corridor without her own car.** She is an office worker, teacher or student (P4, P7). She takes ride-hailing today or rides with whoever she can find. Her commute costs have jumped: petrol went from Rs253 to Rs415 per litre between February and May 2026 and twin-city fares rose up to 35% (P2). In her words: "Our commute expenses have gone up, but our salaries have not." (P2). She has heard of WhatsApp carpool groups, where "several messages warn women in particular to be cautious about getting into cars with strangers" (P2). Her family may weigh in: "Safety is very important to my parents." (P7).

What she fears most, per the evidence, is the **male driver**, not other women in the back seat: "I never felt comfortable with male captains" (P5), and the federal harassment ombudsperson sent notices to inDrive and Yango over harassment and "frequent diversions from designated routes" (P6). What has made shared commuting feel safe for women in the past is **riding with the same people every day**: RASAI riders on this same corridor described a "sense of safety during the commute" from regular shared rides (P4).

The deck's persona details (junior analyst, 14 km each way, fixed office hours) are the team's composite, not evidence. ASSUMPTION (Q-U1).

**Secondary: an existing inDrive driver in the twin cities.** He is squeezed: "by the end, your fuel costs more than the fare" (P3), and Pakistani inDrive drivers complain that fares do not cover what they pay the platform (P18). One driver misses a removed feature "allowing me to pick up rides along my route, which helped in optimizing my trips" (P18). Whether drivers will accept 2 to 3 pickups for one combined fare, often in cash from several riders, has **no evidence at all**. ASSUMPTION (Q-D1).

### Why it matters to them
The cost hit is daily and recent. Sharing works when it is available: a teacher on this corridor cut monthly costs from Rs10,000 to about Rs7,000 with RASAI, until she found it "available in some specific areas of Islamabad and Rawalpindi only" (P4). An Islamabad engineer went from Rs60,000 to Rs20,000 a month with regular co-riders (P1), though he owns a car and shares driving, which the primary user does not.

Why nobody has solved it, honestly stated:
- **The pitch's story is wrong.** The Brief says earlier carpool apps failed on trust and too few matches. The evidence says Tripda closed in all 13 markets because "our operating costs became too high" (P10), Savaree pivoted and was acquired by Careem (P8), and Careem's carpool ended because Careem left Pakistan in July 2025 (P11). Trust was named as a barrier by founders (P8, P9), but no app is on record as dying of it.
- **New carpool apps get almost no use.** CarSharePK has 7 ratings, vCarpool Pakistan 0, Humsafar none since 2021, MAS Carpool 10 ratings averaging 2.7 (P12). That is a warning about standalone apps, not about a feature inside an app with existing riders and drivers.
- **WhatsApp already matches fast and free.** "Responses are swift, and the arrangement is usually settled in minutes." (P1). inDrive Pool has to beat WhatsApp on safety and on having a licensed driver, not on speed.

---

## 2. Evidence

The proof this problem is real, not a hunch.

### Evidence index
| ID | Source | What it supports |
|---|---|---|
| P1 | APP wire story on WhatsApp carpooling, reprinted by Express Tribune, 6 Oct 2025. One source, not two | Twin-city commute carpooling exists; cost savings; matching is fast; admins as trust layer; call for women's safety guidelines |
| P2 | Dawn, "Petrol pain doubles ride fares", 10 May 2026 | Fuel and fare rises; safety warnings to women; irregular hours make carpooling "tricky" |
| P3 | Express Tribune, "Riding on empty", 10 Aug 2025 | Driver economics |
| P4 | Arab News (Reuters), RASAI, 29 Mar 2019 | Prior carpool product on this corridor: savings, limited coverage, women felt safer with regular rides, about 600 daily riders, cash, small commission |
| P5 | Arab News, VSisters, 8 Sep 2025 | Women's discomfort with male drivers; women pay for women-only rides |
| P6 | Express Tribune, FOSPAH notices to Yango and inDrive, 3 Dec 2025 | Harassment and route-diversion complaints against ride-hailing drivers |
| P7 | Dawn, SheKab, 9 Jan 2017 | Women-only shared commute at about Rs8,000/month; parents' safety concern |
| P8 | Express Tribune, Savaree launch, 18 Apr 2014 | "Fear and suspicion" as barrier; Savaree later pivoted and was acquired |
| P9 | Dawn, vCarpool, 16 Feb 2020 | Trust "more pronounced" for women; commission planned on supply side |
| P10 | Tripda farewell, 2016 | Shutdown for operating costs, global |
| P11 | Dawn 2022 (Careem carpool launch); Geo 2025 (Careem ends Pakistan ride-hailing) | Corporate colleague pools; Careem no longer a competitor |
| P12 | App Store listings: MAS Carpool, CarSharePK, vCarpool Pakistan, Humsafar | Near-zero traction for carpool apps; one woman's positive review |
| P13 | OLX Pakistan carpool category, read 2026-12-03 | 3 listings, all Karachi, none in the twin cities |
| P14 | Brandsynario, 2022 | Facebook groups: Carpool Pakistan 18,000+, "Carpooling For Women Only - Karachi" |
| P15 | inDrive Pakistan intercity page | inDrive markets intercity in Pakistan as "a private car"; per-seat sharing unverified |
| P16 | Dawn, 28 Jan 2026 | inDrive city-to-city rides up fourfold in Pakistan after Careem's exit |
| P17 | Dawn, 28 Jul 2026 (Punjab permits); Senate Islamabad framework coverage | Ride-hailing regulation tightening; no mention of pooling or gender matching |
| P18 | inDrive Pakistan App Store driver reviews (from `evidence-indrive-carpool-rides.md` item 12) | Drivers pay 450 per 24 hours for city-to-city; fares too low; missed "pick up rides along my route" |
| G | "Not found" list in the evidence file | No evidence on payment pain, matching-speed pain, detours, no-shows, driver willingness to pool, gender-matching rules |

### Key quotes from research
- "Our commute expenses have gone up, but our salaries have not." (commuter Hamnah, Dawn, 10 May 2026, P2)
- "Plus, there are safety concerns." (commuter Namrah, P2), and the Dawn subhead "WhatsApp hubs grow as safety fears limit shared rides" (P2)
- "I never felt comfortable with male captains, and the best thing is that their rates are much lower than other apps." (VSisters passenger Aisha Umar, Arab News 2025, P5)
- "I can't get on a Bykea ride because there are no female riders." (P2)
- "I now have regular co-riders who split the cost, offer great company, and even take over the driving at times." (Shan Ali Khan, Islamabad, P1)
- "Unfortunately the service is available in some specific areas of Islamabad and Rawalpindi only." (teacher Sundus Bangash on RASAI, P4)
- "Responses are swift, and the arrangement is usually settled in minutes." (APP narration on WhatsApp groups, P1)
- "I joined the group to find carpool options, but I do not have regular hours, which makes carpooling tricky." (P2)
- "Now when petrol prices go up, we're still negotiating the same old fares. We lose money, not the platform." (driver Asad Iqbal, P3)
- "MAS carpool is blessing for students and office goers specially for females like me." (App Store review, app rated 2.7 from 10 ratings, P12)

### Patterns we saw
- **Cost is the consistent driver.** 6 of about 20 sources give specific figures (P1, P2, P4, P7). Savings reported for shared commutes: 30% (Rs10,000 to Rs7,000, P4), 40% (RASAI, P4), 67% for a car owner who also drives (P1).
- **Safety fear is real, gendered and mostly about drivers.** 6 sources raise safety, 5 about women (P1, P2, P5, P6, P7). The sharpest ones (P5, P6) are about male ride-hailing drivers. None is a first-hand account of an incident inside a carpool.
- **Familiarity, not features, is what made shared rides feel safe.** 4 sources: regular co-riders (P1), RASAI regular pickups (P4), Savaree private rides within one organisation (P8), Careem colleague pools (P11).
- **Women pay for women-only.** SheKab at about Rs8,000/month (P7), VSisters (P5), a women-only Facebook carpool group (P14), and the Bykea quote (P2).
- **Payment and matching speed are not reported pains.** Zero sources describe trouble splitting or collecting fares; RASAI ran on cash agreed in advance (P4). Matching "usually settled in minutes" (P1). Schedule fit (P2) and coverage (P4) are the reported limits (G).
- **Demand for carpool products is small.** RASAI had about 600 daily riders on this corridor in 2019 (P4); carpool apps have single-digit ratings (P12); OLX has no twin-city listings (P13).

### What this tells us
The cost problem is serious, current and widespread across commuters. Among women, it collides with a safety fear that is mostly about who is driving. A pool of verified women co-riders addresses the smaller part of that fear. The parts of the evidence that point to what would make women feel safe are (a) riding with the same people every day (P1, P4) and (b) not depending on an unknown male driver (P5, P6). inDrive Pool cannot change (b) with existing supply, so the honest pitch is: cheaper than solo, safer than a stranger's car from a WhatsApp group, with a licensed inDrive driver whose identity and route are visible to every rider, and a pod that becomes familiar if it repeats. The Brief's framing of the gap as "trust, coordination, payment, matching" (Brief, demo script) is half supported: trust yes, the other three no (G).

---

## 3. Goals & Success Metrics

### Job to be done
When I commute between Islamabad and Rawalpindi every weekday, I want to share a ride with the same few verified women at a price I set, so I can pay much less than a solo ride without getting into a stranger's car.

### Success metrics
All targets are the Brief's pilot hypotheses, not evidence. They are here so reviewers have a number to argue with. Read at the end of a 6-week pilot on one corridor, morning and evening peaks, existing inDrive drivers.

**Before the pilot, one number gates everything:** the share of morning-peak inDrive trips on the corridor whose pickups fall within about 1 km and 15 minutes of at least two other trips (Brief). If that share is small, the pod will not fill. Q-D2.

1. **Primary: saving that riders actually get.** Median fare per pooled rider versus the median solo fare for the same trip at the same hour. Hypothesis: 30% to 45% lower (Brief). The evidence gives two reference points, 30% and 40% (P4), so the lower half of that range is the realistic bet.
2. **Pods that form.** Share of pool requests matched into a pod of 2 or more within 5 minutes, hypothesis 60% or more; average riders per completed pod, hypothesis 2.2 or more (Brief). Report women-only requests separately, because they draw from a smaller pool and will match less often.
3. **Repeat.** Share of week-1 pool riders who take 3 or more pooled rides in week 4, hypothesis 40% or more (Brief). This is the metric the evidence cares most about: familiarity is what made shared rides feel safe (P1, P4).
4. **Driver side.** Driver earnings per hour on pooled trips versus solo trips on the same corridor and hours, hypothesis 15% higher (Brief). If drivers do not earn more, they will not accept pods (P3, P18).

**Guardrails:**
- Safety complaints per 1,000 pooled trips at or below the solo baseline for the same corridor (Brief). Any harassment complaint on a pooled trip is reviewed individually, given P6.
- Cannibalisation: track how many pool riders were solo inDrive riders on the same route before the pilot. Pool is meant to attract riders who do not ride solo today (Brief, hypothesis).

---

## 4. Solution Overview

On her usual Islamabad to Rawalpindi commute, the rider switches on "Share ride," sees a suggested seat price next to the solo price, and names her own seat price. If she wants, she asks for women-only co-riders. inDrive groups her with up to two other riders going the same way at about the same time, and before she commits she sees who they are (first name, photo, verified badge, rating) and who the driver is (verified photo, car, plate, rating). A nearby inDrive driver sees the pod as one combined fare with the stops and the added time, and accepts or counters the total; if he counters, each rider sees her new share and confirms or drops out. During the ride every rider sees the pickup order and the planned route. She pays only her own share. If the same pod works, she can ride with them again tomorrow.

The core promise: **pay a fraction of a solo ride, and know exactly who is in the car, driver included, before you say yes.**

What we will not claim: that verified co-riders make women safe from the driver (they do not, P5, P6), that this is the first per-seat bidding carpool (unverified, and the Brief's own guardrails warn against "only/first" claims), or that earlier apps failed on trust (contradicted, P8, P10, P11).

---

## 5. Key CUJs (Critical User Journeys)

The Brief's seven must-haves map onto five P0 journeys. Must-have numbers in brackets.

| Priority | Category | CUJ | Description |
|---|---|---|---|
| P0 | Request | As a woman commuting from Islamabad to Rawalpindi at 8:30, I want to switch on Share ride and name my own seat price next to the solo price, so I pay less than a solo ride on my terms [1] | Cost is the best-supported pain (P1, P2, P4). Bidding per seat keeps inDrive's price mechanic. |
| P0 | Match | As that commuter, I want to be grouped with up to 2 riders on my corridor at about my time, with an option for women-only co-riders, so a pod actually forms [2, 6] | Women-only demand is supported (P5, P7, P14, P2); matching parameters, detour cap and gender-matching policy are ASSUMPTIONS (Q-P1, Q-D3). |
| P0 | Preview | As that commuter, before I confirm, I want to see my co-riders' first names, photos, verified badges and ratings, and the driver's verified photo, car, plate and rating, so I know who will be in the car [5] | Answers "cars with strangers" (P2). Changed from the Brief: the driver is added to the trust layer because the evidence says the fear is mostly about him (P5, P6). |
| P0 | Driver offer | As an inDrive driver, I want to see a pod as one combined fare with stops and added time, and accept or counter the total, so a pooled trip pays me more than a solo one [3] | Driver willingness to pool has no evidence (G). ASSUMPTION (Q-D1). Counter split by bid, each rider reconfirms. |
| P0 | Ride and pay | As a rider in a confirmed pod, I want to see the pickup order and planned route, and pay only my own share, so I know when I am picked up and nobody argues about money [4, 7] | Route visibility answers "diversions from designated routes" (P6). Payment pain is not in the evidence (G); kept as must-have 7, simplified (section 7). Both mocked. |
| P1 | Repeat | As a rider whose pod worked, I want to tap "Ride again tomorrow" and keep the same co-riders and, if possible, the same driver, so my commute becomes a known group | Best-evidenced trust mechanism (P1, P4, P8, P11). Screen-only in the hackathon per scope lock; first P1 to build after. |
| P1 | Fair Split | As a rider, I want to watch my price drop as the third rider joins, so I see why pooling is worth it | Stretch in the Brief. Shows the cost promise (P2, P4). |
| P1 | Safety in ride | As a rider, I want live trip sharing with a family member and an in-ride safety button | In the Brief's rider flow and deck, not in the seven must-haves. Parents' concern (P7) and driver harassment complaints (P6) support it. |
| P1 | Rate co-riders | As a rider, I want to rate my co-riders and driver after the trip, so the next pod is better | Feeds the rating shown in the preview. No direct evidence. |
| P2 | Workplace badge | As a commuter, I want a badge showing I work at a known employer, so co-riders trust me faster | Screen-only per scope lock. Colleague pools have precedent (P8, P11). |
| P2 | One-off shared trip | As a rider, I want to pool a one-off trip to the airport, an exam centre or an event | Brief use case 2. No evidence. |
| P2 | Flexible hours | As a commuter without regular hours, I want a wider time window or same-day matching | Irregular hours make carpooling "tricky" (P2). Brief's ±15 minutes will not serve her. |

P0 = must have for MVP. P1 = next release. P2 = someday.

---

## 6. MVP Scope

This section expands the P0 CUJs into product detail for the hackathon prototype and the pilot.

### Real versus mocked in the hackathon prototype
| Part | In the demo | Notes |
|---|---|---|
| Matching (corridor, time window, max 3, women-only filter) | **Real**, on sample data | Deterministic rules, no ML (Brief). Sample riders are made up; label them so on screen. |
| Seat price suggestion, combined fare, counter split, Fair Split | **Real**, on sample data | The suggested price rule is the team's, not evidence-based (Q-P3). |
| Driver earnings uplift versus solo | **Real**, on sample data | A calculation from sample fares, not a result. Show it labelled "illustrative". |
| Route, GPS, pickup sequence, ETA | **Mocked** | Static map and fixed times. |
| Payment | **Mocked** | Shows the amount and method only. |
| Push notifications | **Mocked** | In-app banners. |
| Verification badges, ratings | **Mocked** | No real verification. Badges are labels on sample profiles. |
| Women-only matching | **Real filter, not approved policy** | The demo filter is not policy approval (Brief). |
| Ride again tomorrow, workplace badge | **Screen only** | Per scope lock. |

### P0 CUJ #1: Share ride and name my seat price
**What the user expects:** She opens inDrive, enters pickup (Blue Area, Islamabad) and drop-off (Saddar, Rawalpindi), and departure time 8:30. A "Share ride" switch sits under the destination. When she turns it on, the screen shows two prices side by side: "Solo: Rs X" and "Suggested seat price: Rs Y," with a line underneath: "You ride with up to 2 others going your way. You pay only for your seat." She can accept the suggestion or type her own seat price, as she would with a normal inDrive bid. Below the price: "Women-only co-riders" toggle and "I can wait up to [7] min extra for pickups" (detour tolerance, ASSUMPTION, Q-D3). She taps "Find my pod."

**Edge behavior:**
- She bids far below the suggestion: allowed, with a plain warning: "Pods at this price may take longer to form or not form."
- She is outside the pilot corridor or time window: Share ride is greyed out with "Pool runs Islamabad to Rawalpindi, weekday peaks only." No hidden failure.
- She has never used Pool before: one-screen explainer, once.

**What success looks like:** She sees in one glance that a shared seat costs clearly less than solo, and she still set the price herself.

### P0 CUJ #2: Get matched into a pod on my corridor
**What the user expects:** After "Find my pod," she sees a waiting screen: "Looking for riders on your route, 8:15 to 8:45." When a match forms, she sees "Pod found: you + 1 rider" or "+ 2 riders," with pickup order. The match rule in the demo: pickups within about 800 m of the driving route, departure within 15 minutes of hers, max 3 riders, total added time within each rider's tolerance (all from the Brief, all ASSUMPTIONS until clustering data arrives, Q-D2). If she chose women-only, only women are matched with her.

**Edge behavior:**
- No match within the window: she is offered two choices, keep waiting or take a solo ride at the solo price. The Brief proposes a "discounted solo fallback"; who pays for that discount is unresolved (Q-B2), so the demo shows plain solo.
- Only one other rider found: a pod of 2 is valid. The price shown is for 2.
- Women-only request with no women available: she is told plainly and offered "Wait longer" or "Allow any co-rider." Never silently matched with a man.
- A rider cancels before confirmation: the pod re-forms; remaining riders see the updated pod and price before they confirm.

**What success looks like:** Within a few minutes she sees a pod with a pickup time she can live with.

### P0 CUJ #3: Preview the pod, driver included, before confirming
**What the user expects:** The pod card shows each co-rider: first name, photo, "Verified" badge, rating, pickup area (neighbourhood, not exact address), and whether they chose women-only. Once a driver accepts (CUJ #4), the card adds the driver: verified photo, name, car model, colour, plate, rating and number of completed trips. Her share of the fare is at the top in large type. Two buttons: "Confirm my seat" and "Leave pod." Nothing is final until she confirms (Brief guardrail: show co-riders and verification before confirmation).

**Edge behavior:**
- She leaves the pod: no penalty before confirmation. The others see "A rider left" and their new shares.
- A co-rider has no rating yet: "New to Pool" shown plainly, not hidden.
- Privacy: co-riders never see her phone number, surname or exact address. Her own card shows her what others will see before she requests. Whether photos are needed at all is open (v2 removed co-passenger photos for privacy; the Brief requires them). Q-U3.

**What success looks like:** She confirms without messaging anyone first, because the card answers "who is in this car" for both the back seat and the driver's seat.

### P0 CUJ #4: Driver sees the pod and accepts or counters one fare
**What the user expects:** A driver with "Accept pools" on sees a pod card: number of riders, combined fare, stops in order, added time versus a direct trip, and earnings per km versus a typical solo trip on this route. He taps "Accept" or "Counter" and enters a new total. If he counters, each rider's share rises in proportion to her original bid (Brief rule), and each rider sees "Driver asked Rs Z total. Your share: Rs W. Confirm or leave." The pod is on when every remaining rider confirms.

**Edge behavior:**
- One rider leaves after a counter: the pod drops to 2, shares are recalculated, and the driver sees the new total and can accept, counter once more, or decline. Cap counters at one round per pod in the demo to avoid an endless loop (team rule, not evidence).
- No driver accepts within a few minutes: riders are told and offered solo.
- Driver tries to add a rider mid-trip: not possible (Brief guardrail: no adding riders mid-trip).

**What success looks like:** The driver sees in one card that this trip pays more per hour than a solo ride, and accepts.

### P0 CUJ #5: Ride in sequence and pay my own share
**What the user expects:** After confirmation, each rider sees the pickup order with her own pickup time, the planned route on a map, the driver's car and plate, and her share. During the trip the map shows where the car is against the planned route. At drop-off she sees "Pay Rs W to the driver" with cash as default; digital payment appears as an option in the mock.

**Edge behavior:**
- Driver goes off the planned route: in the pilot, riders would see the car off the line on the map. In the demo this is a mocked state on one screen. Showing it matters because route diversion is a named complaint (P6).
- A co-rider does not show up: not in demo scope (Brief). The driver waits, then the pod continues. No-show rules are deferred (out of scope below, Q-D4).
- Cash with three riders: each pays only her own share; the driver sees each amount. Whether drivers accept cash from several riders is unknown (Q-D1).

**What success looks like:** She knew her pickup time, the car took the route she saw, and she paid exactly what the app said.

### Explicitly out of scope for MVP
- **No-show handling** (grace period, skip, penalty): not shown in the demo, per scope lock. No evidence on no-shows in Pakistani commute pools (G).
- **Private car owners offering seats:** later. The WhatsApp model (P1) is car owners; inDrive Pool uses existing licensed drivers to stay inside the ride-hailing rules that are tightening (P17).
- **En-route pooling** (adding riders to a trip in progress): later, and against the Brief's own guardrail.
- **Intercity integration and reuse of Intercity seat-sharing logic:** later. inDrive markets Pakistan intercity as "a private car" (P15); seat-sharing reuse is unverified. ASSUMPTION (Q-B3).
- **Employer plans:** later. Corporate pools have precedent (P11) but need a sales motion.
- **Women drivers:** not in scope because the supply does not exist in inDrive's current base as far as we know. It is the strongest answer to the fear in P5 and is listed as Q-U2.
- **Other corridors and off-peak hours.**

---

## 7. Requirements & Trade-offs

### Must-haves
The Brief's seven, with what the evidence says about each.

1. **Share toggle and per-seat bid.** Supported by cost evidence (P1, P2, P4). Keep as is.
2. **Corridor matching** (about 800 m route proximity, ±15 minutes, max 3 riders, detour cap). Keep. Parameters are ASSUMPTIONS (Q-D2, Q-D3). Note: matching speed is not a reported pain (P1), so this is necessary plumbing, not the selling point.
3. **Driver pod offer and counter** (counter split proportional to bids, each rider reconfirms). Keep. Driver acceptance is an ASSUMPTION (Q-D1). One counter round per pod in the demo.
4. **Sequenced route (mocked).** Keep, and **change its purpose**: show the planned route to every rider, not only to the driver, because route diversion is one of the complaints in P6.
5. **Co-rider trust layer** (names, photos, verified badges, rating). Keep, and **change it**: add the driver to the same preview with equal prominence. The evidence says women's fear is mostly about male drivers (P5, P6); a layer that verifies only co-riders answers the smaller fear and the pitch should not imply otherwise.
6. **Women-only matching.** Keep. Demand is supported (P5, P7, P14, P2). Legality and inDrive policy for gender-based matching in Pakistan are unknown (P17 found nothing). ASSUMPTION (Q-P1). The demo filter is not policy approval.
7. **Per-rider payment (mocked).** Keep, and **narrow it**: show each rider's share and let her pay the driver in cash by default. No source reports payment as a problem (G), and RASAI ran on cash (P4). A digital split-payment flow solves a problem nobody reported. "Cash disputes" in the deck's risk list is an ASSUMPTION (Q-D1).

### Nice-to-haves
1. **Fair Split meter** (stretch): price visibly drops as the third rider joins. The deck's signature demo moment. Real math on sample data.
2. **Ride again tomorrow** (screen only): one screen showing the same pod offered for tomorrow. The PRD's view is that this should be the first thing built after the hackathon, because familiarity is the best-evidenced trust mechanism (P1, P4, P8, P11).
3. **Live trip sharing and safety button** (screen only if time allows): supported by P6 and P7, not in the seven.
4. **Workplace badge** (screen only).

### Trade-offs we are making
- **Respect the scope lock over following the evidence fully.** The evidence points hardest at recurring pods (P1, P4) and at driver-side safety (P5, P6). The scope lock makes recurring pods screen-only and does not include driver safety features. We stay inside the lock for the hackathon and say plainly in the pitch that recurring pods are the next build.
- **Existing male drivers over women drivers.** We use inDrive's existing licensed drivers so the pilot needs no new supply (Brief) and stays inside ride-hailing rules (P17). We accept that this leaves the main fear women describe (P5) only partly addressed, by showing the driver's identity and route.
- **Women-only filter over gender-neutral pods with more matches.** Women-only shrinks the matching pool and will lower the match rate (metric 2). We take that because women-only demand has the most evidence of willingness to pay (P5, P7).
- **Fixed-hour commuters over flexible ones.** ±15 minutes serves office and school schedules. Commuters without regular hours (P2) are not served by the MVP.
- **Cash first over digital payment.** Simpler, matches how RASAI worked (P4), and avoids building money handling for a pain that is not in the evidence. We accept no refunds and no money at stake for no-shows.
- **One corridor over coverage.** RASAI's riders complained it only covered "some specific areas" (P4). One corridor repeats that limitation on purpose, to test whether pods fill before expanding.

---

## 8. Risks & Open Questions

### Go/no-go before a pilot
1. **Clustering data.** Share of morning-peak trips on the corridor within about 1 km and 15 minutes of at least two others (Brief). Stop if pods would rarely reach 2 riders.
2. **Policy.** Written answer from inDrive Pakistan legal and policy on gender-based matching and on pooled rides under the Islamabad framework and Punjab permits (P17). Stop the women-only filter, not the product, if the answer is no.
3. **Interviews.** The 5 to 8 problem interviews on the board, plus a look inside one or two twin-city WhatsApp carpool groups with permission (Brief, evidence file recommendation). The question that decides the pitch: would a woman join a pool with a male inDrive driver if her co-riders were verified women? If most say no, the target user or the supply model has to change.

### What could kill this
- **User trust or adoption:** The product's trust layer verifies co-riders, but women say their fear is the male driver (P5, P6), and inDrive itself has drawn harassment notices (P6). If women will not get into a pooled inDrive car with a male driver, verified co-riders do not matter. This is the biggest risk and the deck does not name it.
- **Feasibility of liquidity:** RASAI had about 600 daily riders on this corridor (P4), carpool apps get single-digit ratings (P12), and there are zero twin-city carpool listings on OLX (P13). Add women-only and a ±15 minute window, and pods may not fill at peak. The clustering number decides this.
- **Driver acceptance:** No evidence that Pakistani drivers will take 2 to 3 pickups for one fare or collect cash from several riders (G). Drivers already say fares do not cover costs (P3, P18). If the combined fare is not clearly better per hour, they will decline pods.
- **Business or cost:** Tripda died of operating costs (P10). A pooled fare split three ways, with a counter that raises it and a possible discounted solo fallback, may leave little commission. Willingness to pay is "less than solo," which is the premise, not extra revenue (evidence file). Cannibalisation of solo rides is unmeasured.
- **Competition from free:** WhatsApp groups match "in minutes" at no cost (P1). Pool must win on the licensed driver and visible identities, not on speed or price alone.
- **Regulation:** Ride-hailing rules are tightening in Islamabad and Punjab (P17). None mention pooling. A pooled product may need explicit approval.

### Open questions
Each ASSUMPTION in this PRD maps to one item below.

**Policy and legal**
- **Q-P1:** Is gender-based matching allowed in Pakistan and acceptable under inDrive policy? (Must-have 6.) No source found (P17).
- **Q-P2:** Do the Islamabad framework and Punjab permits cover pooled rides with several paying riders? (P17.)

**Driver side**
- **Q-D1:** Will inDrive drivers in the twin cities accept 2 to 3 pickups for one combined fare, and accept cash from several riders? Would they rather counter or decline? (Must-haves 3 and 7.) No evidence (G).
- **Q-D2:** What share of peak trips on the corridor cluster within about 800 m to 1 km and 15 minutes? Are 800 m and ±15 minutes the right defaults? (Must-have 2.)
- **Q-D3:** Is a 7-minute detour tolerance what riders accept, and what added time per pickup do drivers accept? No evidence on detours or lateness in shared commutes (G).
- **Q-D4:** What happens when a rider does not show? Deferred, but needed before any real pilot.

**Business and data**
- **Q-B1:** Baselines for the corridor: solo fare by hour, solo trip volume, safety complaints per 1,000 trips. Needed for metrics 1 and 4 and the safety guardrail.
- **Q-B2:** Who pays for a "discounted solo fallback" when no pod forms?
- **Q-B3:** Is any Intercity seat-sharing logic live in Pakistan that Pool could reuse? inDrive's page says private car (P15); one unverified snippet says per-seat (P15). The deck's "reuse Intercity seat-sharing logic" and "zero new supply" are unverified.
- **Q-B4:** What commission, if any, is viable on a pooled fare? RASAI took "a small commission" (P4); vCarpool planned supply-side commission (P9).
- **Q-B5:** Does RASAI still operate on this corridor? Not confirmed (evidence file).

**User research**
- **Q-U1:** Who exactly is the first rider: office worker, teacher or student; distance; fixed or variable hours? The 14 km analyst persona is the team's composite.
- **Q-U2:** Would women join a pool with a male driver if co-riders are verified women? Would they pay more for a woman driver? (P5.)
- **Q-U3:** Do co-rider photos help women decide, or expose them? v2 dropped co-passenger photos for privacy; this PRD keeps them because the Brief requires them.
- **Q-U4:** Does a recurring pod, not a per-trip match, change whether women join? Evidence suggests yes (P1, P4), but no interview has tested it.
- **Q-U5:** How are fares split in WhatsApp groups today, and does that ever cause friction? Payment pain is assumed by the Brief, not found (G).
- **Q-U6:** How often does a WhatsApp carpool fall through? Matching reliability is assumed by the Brief, not found (G).

### Pitch corrections for the 3-minute demo
- Replace "trust, coordination, payment, matching are the gap" with "cost is rising and women do not want to get into strangers' cars" (P2, P5).
- Do not say earlier apps failed on trust and too few matches (P8, P10, P11).
- Do not say "first carpool model where each rider names their own seat price" or "zero new supply."
- Treat Express Tribune and APP as one source (P1).
- Show every pilot number as a hypothesis, and say the 30% to 45% saving has two outside reference points, 30% and 40% (P4).
