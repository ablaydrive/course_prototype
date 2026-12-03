# Review Synthesis

**Document reviewed:** prd/prd-v3.md
**PRD version:** v3
**Date:** 2026-12-03

Note: the evidence file `research/evidence-pakistan-commute-carpool.md` was rewritten for the women-commuter focus after v3 was drafted and while these reviews ran. v4 must use the new version (stronger women-safety evidence, male driver as the main gap, fake women's accounts, women-only services running short of supply, "first" claim false).

## Where all three agree

1. **The P0 list follows the team's brief, not the evidence.** All three: the PRD says the same-people recurring pod is the best-evidenced trust mechanism, then leaves "Ride again tomorrow" at P1 while per-rider payment, which no source reports as a pain, holds a P0 slot. Director and Senior PM both recommend promoting the recurring pod to P0 (screen-only in the demo) and folding route visibility into the preview. Engineer adds that a real recurring pod is a scheduling system, not a button, so "screen only" must stay honest.
2. **The pricing model is undefined, and it is the demo's signature moment.** Engineer: per-seat bids, a combined driver fare and a Fair Split that lowers the price contradict each other; nobody can write the share formula; splitting by bid rewards lowballing. Senior PM: a judge will ask why anyone's price drops when a third rider joins. Director: counter plus reconfirm is the most complex P0 with the least evidence, and each step is a chance for the pod to collapse.
3. **The safety story overclaims against solo inDrive.** Director: driver photo, car, plate and rating are already on every solo inDrive ride, so the only new safety layer is verified women co-riders, which section 2 calls the smaller fear. Engineer: women-only pods need verified gender; self-declared gender breaks the promise. The new evidence confirms both (male driver is the main gap; men booking under women's accounts).

## Where they disagree

- **Keep or cut the driver counter.** Director would drop the counter next and keep accept or decline on the combined fare. Senior PM keeps per-seat bidding as the inDrive mechanic but wants the drop-out cost of each counter stated as a trade-off. Engineer does not reject it but needs one counter round, a timeout per state and a formula. The PM has to choose: inDrive's negotiation identity versus pod survival.
- **How far v4 should depart from the team's scope lock.** Director treats the scope lock as the team's own decision, freely changeable. Senior PM wants the swap (payment out, recurring pod in) made explicitly in section 7. Engineer focuses on what a 6-week pilot would need (identity verification, multi-payer orders, routing, ops), which goes well beyond a hackathon PRD.

## Each reviewer's top callout

- **Engineer:** write the pricing formula: what number changes on rider one's screen when rider three joins, and what combined fare the driver sees before and after.
- **Director:** if women will not ride with a male inDrive driver, does the team change the user or the supply, and does any current P0 survive?
- **Senior PM:** promote the recurring pod to P0, rebuild "Ride and pay" around route visibility, and add a timed table of the 90 live demo seconds.

## Three questions the PM should answer before the next version

1. What is the exact pricing rule (combined fare, each rider's share, what Fair Split changes), and does it survive a lowball bidder?
2. Is a male inDrive driver acceptable to women commuters and their families in a women-only pod, and what does the product do if not (women drivers, mixed-gender office commuters, or both)?
3. How is a woman rider's gender verified for women-only matching, and what is "Verified" on a co-rider badge actually checking?
