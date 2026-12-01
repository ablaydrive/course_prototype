---
target: prototype/index-v3.html
total_score: 21
max_score: 40
na_heuristics: 
p0_count: 1
p1_count: 3
target_identity: "file:/Users/ilia/Projects/course_prototype/prototype/index-v3.html"
target_fingerprint: "sha256:db03aa07a38eecad2ea1ab6af946e43a2904ac02d46cbdf6624ac43864dccb3b"
target_path: /Users/ilia/Projects/course_prototype/prototype/index-v3.html
timestamp: 2026-12-01T16-25-34Z
slug: prototype-index-v3-html
---
# Critique: prototype/index-v3.html
Method: dual-agent (A: design review · B: detector + headless-Chrome evidence). Live overlay injection was skipped because no browser-automation tool with script injection was available.

## Design Health Score: 21/40 (Acceptable)
| # | Heuristic | Score | Key Issue |
|---|---|---|---|
| 1 | Visibility of system status | 2 | The empty push bar covers the status bar. "Driver cancelled" is shown only by a push that disappears after 4.2s. |
| 2 | Match with the real world | 3 | KZ plates, ₸ and cash fit. "Pickup N of N" is made up, and the seat map is a row of squares, not a car. |
| 3 | User control and freedom | 2 | No cancel on a normal trip. No way to decline an offer or withdraw a driver offer. |
| 4 | Consistency and standards | 2 | The legend says "Green" but seats are lime. Cancellation uses the success style. The back row has 3 different names. |
| 5 | Error prevention | 2 | Accepting is one unconfirmed tap. Changing ride type withdraws offers with no warning first. The fare accepts 1 ₸. |
| 6 | Recognition rather than recall | 3 | Each offer card is about 370px tall, with no price shown against hers. |
| 7 | Flexibility and efficiency | 1 | No sort. A ±500 stepper on 36px buttons. |
| 8 | Aesthetic and minimalist design | 2 | 3 or more Verified badges per card. Ride type is explained twice. |
| 9 | Help users recover from errors | 2 | The mismatch state offers only Cancel: no support and no next driver. |
| 10 | Help and documentation | 2 | Nothing says what "Verified" means. |

## Design specificity
The copy is written for this product: KZ plates, ₸, "Offer your fare", cash, the privacy preview. The visuals are a generic template: system font, pill badges, emoji used as icons, and lime as the only brand cue. Nothing visualises "who sits next to me".
Detector: 1 finding (`low-contrast`, .note #6b7280 on #e9ebef, 4.05:1). A manual contrast sweep found 6 more failures: .req 3.91, .btn.danger 3.43, .badge.private 3.95, .badge.ver 2.76, .seat.taken 3.90, .avatar .tick 3.06.

## Priority issues
- [P0] Sheets, toasts and pushes are positioned inside `.phone`, which has height:auto below 480px. The pickup-order sheet renders about 2,000px down the page, and the empty push covers the status bar. Fix: fixed positioning at mobile width, hide the push with visibility. Command: harden, then adapt.
- [P1] Accepting a stranger's car is one unconfirmed tap among 5 identical lime buttons, with no price comparison and no sort. Fix: the card opens a review sheet that holds Accept; show the difference from her price; add a sort. Command: distill, layout.
- [P1] The pickup check and mismatch state are weak: "Do not get in" is amber body copy while the green Verified badge stays, there is no support and no next driver, and a normal trip can't be cancelled. Fix: a "Is this your car?" check, a red "Don't get in" state, "Cancel and find another driver" plus "Call support", and a permanent cancel. Command: clarify, harden.
- [P1] Accessibility: no focus styles, clickable divs, unlinked labels, no dialog role or live regions, a 2.76:1 Verified badge, 36px tap targets. Command: audit, harden.
- [P2] Data errors: "4 other passengers, pickup 3 of 3" (seats counted against rows), "1 cancellations", "1 passengers", "Aigerim , woman". Command: polish.

## Cognitive load
4 failures (high): single focus, chunks of 4 or fewer, 4 or fewer choices, working memory.

## Persona red flags
- Jordan: no way to cancel, "Verified" is never explained, the trip ID chip looks tappable.
- Sam: the driver's order cards and "See pickup order" can't be reached by keyboard, focus is lost on every re-render, pushes are never announced.
- Casey: the 4.2s push, the 12px link sitting 8px above Accept, and the selected ride type is only 1.02:1 against white.

## Questions
- Why isn't the car diagram the main visual of the offer card?
- Why does the riskiest moment get a 12px caption while choosing a price gets five lime buttons?
- What does "Verified" add when everyone has it?
