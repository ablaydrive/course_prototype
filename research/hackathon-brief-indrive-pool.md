# Hackathon brief: inDrive Pool (from the team's FigJam board)

Source: FigJam board "Online Group (Design Summit Hackathon)", read 2026-12-03. This is the team's plan and scope, not evidence. Claims in it marked as sources (Express Tribune, ProPakistani, APP, CarSharePK, vCarpool) have not been verified here; `/find-evidence` checks them separately.

## Pitch
"Ride together, pay your share, still at your price." Passengers bid per seat. Up to 3 riders on one corridor form a pod. The driver accepts or counters one combined fare.

## Start narrow
Repeat commutes plus existing inDrive drivers. Pilot one dense corridor, such as Islamabad to Rawalpindi, at peak hours. First switchers: office commuters (repeat routes), students (lower cost), women commuters (verified co-riders, policy-approved women-only pods). Reuse driver supply, verification and bid/order patterns. Intercity seat-sharing reuse must be validated, not assumed.

## Use cases, in priority order
1. Daily commute on a fixed corridor (MVP focus)
2. One-off shared trip to a common destination (airport, event, exam centre)
3. Intercity seat sharing linked to the existing Intercity product (later)

## Scope lock: seven must-haves
1. Share toggle + per-seat bid
2. Corridor matching (~800 m route proximity, ±15 min, max 3 riders, detour cap)
3. Driver pod offer + counter (counter split proportional to bids; each rider reconfirms)
4. Sequenced route (mocked)
5. Co-rider trust layer (names, photos, verified badges, rating)
6. Women-only matching (needs policy check; demo filter is not policy approval)
7. Per-rider payment (mocked)

Stretch: Fair Split meter (price drops visibly as the third rider joins). Screen only: rebook / recurring pod, workplace badges. Not shown: no-show handling. Later: private car owners, en-route pooling, Intercity integration, employer plans.

## Real vs mocked in the demo
Real on sample data: matching, price split, driver earnings uplift. Mocked: route/GPS, payment, push. Screen only: recurring pod, workplace badge.

## Rider flow (as planned)
A to B and departure time, switch on Share ride. Suggested seat price next to solo price. Own seat price. Detour tolerance (e.g. up to 7 min) and preferences such as women-only. Pod with riders on the same corridor within ±15 min. Before confirming: co-riders' first names, photos, verification badges. Fair Split lowers the price as seats fill. Pickups in order, live trip sharing, safety button. Afterwards rate co-riders, "Ride again tomorrow".

## Driver flow (as planned)
Turn on Accept pools. Pod card: combined fare, earnings per km vs solo, number of stops, added time. Accept or counter the total. Counter split across riders by bid; each rider confirms. Stops in order. No-show: 3-minute grace then skip (not demo scope).

## 3-minute demo
Hook (0:20): junior analyst, 14 km weekday commute, monthly cost, carpool WhatsApp group (with permission). Problem (0:20): people already share informally; trust, coordination, payment, matching are the gap. Live (1:30): Share ride, bid, verified pod, driver accepts, third rider joins, Fair Split drops, end on rebook screen. Proof (0:30): pooling potential, savings, driver uplift, interviews; measured results only, hypotheses marked. Ask (0:20): 6-week one-corridor pilot.

## Pilot hypotheses (not results)
Match within 5 min ≥60%. Riders per pod ≥2.2. Saving vs solo 30–45%. Driver earnings per hour +15%. Recurring by week 4 ≥40%. Pilot 6 weeks. First number to get: share of morning-peak trips clustered within ~1 km and 15 min. Safety complaints per 1,000 pooled trips at or below solo baseline; monitor cannibalisation.

## Guardrails
Show co-riders and verification before confirmation. One corridor, peak hours. Detour cap, max 3 riders, upfront ETA, no adding riders mid-trip. Suggested seat price; driver counters total only. Each rider owes only their share. Use existing licensed drivers. Avoid unverified "only/first" claims.

## Open decisions on the board
Data access for anonymised trips. Hackathon length and team. Gender matching policy in Pakistan. Driver acceptance of multi-stop trips and cash from several riders. Whether Intercity seat sharing is live in Pakistan. 5 to 8 problem interviews.

---

# Case study deck: "inDrive Pool for Women in Pakistan" (Google Slides, read 2026-12-03)

Also the team's pitch, not evidence. It sharpens the target user to **women commuters in Pakistan**.

- Title: "Safe, affordable daily carpooling with per-seat bidding."
- Persona: a woman commuting 14 km every weekday who faces high solo ride costs, or unverified WhatsApp carpools where fear of strangers blocks trust.
- Promise: women-only pods with verified co-rider profiles turn a daily cost burden into a safe, predictable shared commute.
- User impact headline: 30–45% lower fares than solo (hypothesis), women-only pods, max 3 verified riders per pod. Live trip sharing, in-app safety button, per-rider cash or digital payment.
- Rider flow, 4 steps: (1) Enter route and bid: Share ride, seat price, detour cap (e.g. 7 min), women-only. (2) Match on corridor: up to 3 riders within ~800 m of the route and ±15 min. (3) Preview and save: co-rider photos and badges before confirming, Fair Split meter lowers the price. (4) Ride and repeat: live trip sharing, pay only your share, "Ride again tomorrow" for a weekly pod.
- Design innovation: per-seat bidding, Fair Split meter (the signature prototype moment), upfront co-rider layer (first names, photos, ratings, badges before anyone commits).
- Business impact: pooled trip pays drivers more than solo, target +15% earnings per hour; attract price-sensitive riders who do not ride solo today; Commute Circles target ≥40% weekly habit by week 4.
- Feasibility: deterministic ~800 m / ±15 min matching for up to 3 riders, no ML; reuse order and bid flow plus Intercity seat-sharing logic (claimed); existing licensed drivers on one corridor.
- Pilot targets (hypotheses): matched within 5 min ≥60%, riders per pod ≥2.2, saving 30–45%, driver earnings/hour +15%, recurring by week 4 ≥40%, safety complaints per 1,000 pooled trips at or below solo baseline.
- Risks: stranger trust (previews, badges, women-only pods, trip sharing); low liquidity (one peak corridor, discounted solo fallback); detours (max 3 pickups, detour cap, upfront ETA per rider); cash disputes (each pays own share). Open: Pakistan policy on gender-based matching; driver acceptance of multi-stop cash trips.
- Ask: approve a 6-week MVP pilot on Islamabad–Rawalpindi with existing drivers. Next: morning-peak clustering data, gender-matching policy. "Interactive rider and driver prototype screens will be added in the next phase."
- Note: the deck says "First carpool model where each rider names their own seat price" and "zero new supply". The board itself warns against unverified "only/first" claims.
