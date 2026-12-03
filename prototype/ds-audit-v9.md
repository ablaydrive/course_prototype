# v8 vs inDrive design system (Figma DS file), changes made in v9

Source: the team's Figma DS file (Base palette 2.3, Oymyakon 3.44.1 text styles, Button 3.4, Switcher 3.2, Tag 3.1, BottomSheet 3.0, Cell 3.4). Values read from the file's variables on 2026-12-03.

| Area | DS rule | v8 | v9 |
|---|---|---|---|
| Brand colour | Background/Brand #c1f11d | #C1F11D | same, now a token |
| Text | Primary #181818, Secondary #6c6c6c | #111110, #5f5e5a | DS values |
| Surfaces | Background/Primary #fff, Surface/OnWhite #f2f1eb, Background/Secondary #e0ded5 | #fff, #F3F2ED, #E4E2DB | DS values |
| Error | TextAndIcon/Error #fe003b | #c4282e | DS value |
| Fonts | PP Agrandir Bold for H1, H2 and big numbers; Suisse Intl for everything else | Inter only | DS stack; falls back to Inter because both DS fonts are licensed and not bundled |
| Type scale | 12, 14, 16, 17, 20, 24, 32, 40, 72 px | 23 sizes incl. 9.5, 12.5, 13, 13.5, 14.5, 15, 19, 30 | snapped to the DS scale |
| Weights | Book 450, Semibold 600, Bold 700 | 500 to 800 | 450 / 600 / 700, no 800 |
| H1 | 32/36 Agrandir Bold | 30/34 Inter 800 | DS |
| Sheet title (H2) | 24/28 Agrandir Bold | 19 px | DS |
| Button | 56 px, radius 16, label 17/20 Semibold; styles Primary, Secondary, Ghost, Inverse, Error | 52 px (main 60 px), 16 to 18 px labels, weight 700 to 800 | 56 px L, 48 px for small, DS styles |
| Danger button | Error style: red label on Surface/OnWhite | white text on red fill | DS Error style |
| Switcher | 52 x 28, Brand track when on, white thumb, Elevation S | dark track with lime thumb; pink track for women-only | DS switcher for all, including women-only |
| Tag | 24 px, radius 12, 14/16 Book; Surface, Brand, Color (#d6fb94), Inverse | 11 to 12 px, weight 700 to 800, pill | DS tag |
| Selected cell / choice | outline 2 px Primary on white | lime-wash fill with dark outline | outline on white |
| Bottom sheet | radius 28, Elevation L, scrim #00000033 | radius 24, heavy dark scrim | DS |
| Shadows | Elevation S (0 2 8) and L (0 1 32), colour #32394114 | ad hoc | DS |

## Not changed, and why
- Women-only pink (tags, avatars): the DS has no pink token. Kept as the one off-palette colour because it carries meaning. Needs a DS decision.
- Warning, info and success fills: the DS has LightWarning, LightSuccess and Accent tokens, but their values were not exposed in the components read. Info now uses Surface; warning amber stays as in v8 until the values are confirmed.
- Star rating colour, seat map, route strip: no DS component matches these exactly (Raiting 3.2 not inspected). Left as in v8.
- Spacing: the DS uses a 2/4/8/10/16/20/24/28 step scale. v8 paddings of 6, 7, 9, 13, 14 px remain in places.
- The dark presentation stage and the controls panel are outside the phone and are not product UI, so the DS does not apply.
