# Website-UI-Redesign
Harvest &amp; Co. —Website UI redesign project: usability evaluation, style guide, and high-fidelity responsive mockups for a farm-to-door grocery app.
# Website UI Redesign — Harvest & Co.

A full UI redesign of **Harvest & Co.**, a fictional farm-to-door organic
grocery box subscription service. The existing site suffered from common
legacy usability problems (no cart feedback, inconsistent buttons, buried
delivery info). This project redesigns it from heuristic evaluation through
high-fidelity, responsive mockups.

## Contents
- [`heuristic-evaluation/heuristic-evaluation.md`](heuristic-evaluation/heuristic-evaluation.md) — Nielsen's 10 heuristics applied to the existing site, with severity ratings
- [`mood-board/mood-board.png`](mood-board/mood-board.png) — color palette, type samples, imagery direction, signature element
- [`style-guide/style-guide.png`](style-guide/style-guide.png) + [`style-guide.md`](style-guide/style-guide.md) — full design token system (color, type scale, buttons, spacing, iconography)
- [`mockups/`](mockups/) — high-fidelity desktop + mobile mockups (PNG + SVG source)

## Design Concept
Rather than a generic e-commerce look, the identity is grounded in real
**farmers-market crate labels**: a deep forest green + harvest gold palette,
a high-contrast serif for headings, monospace price tags styled like produce
stencils, and a recurring **hand-stamped circular badge** motif (dashed ring,
rotated off-axis) used for "Organic," "New," and "Sale" tags across every
screen — the one visual signature that ties the whole site together.

## From Evaluation to Redesign
Every mockup decision traces back to a specific heuristic-evaluation finding:

| Finding (existing site) | Fix (redesign) |
|---|---|
| No cart feedback after adding items | Persistent cart bar in header, always visible with live item count + total |
| No way to edit cart without starting over | Cart bar is tappable/clickable from every screen |
| 3 inconsistent button styles | Style guide defines exactly 4 button states, each tied to one purpose |
| 6+ competing CTAs above the fold | Hero has a single primary CTA ("Build My Box") |
| Delivery day buried in account settings | (Documented as a checkout-flow fix; see heuristic eval #6) |

## Mockup Preview

**Desktop**
| Home | Shop |
|---|---|
| ![Desktop Home](mockups/desktop-home.png) | ![Desktop Shop](mockups/desktop-shop.png) |

**Mobile**
| Home | Shop |
|---|---|
| ![Mobile Home](mockups/mobile-home.png) | ![Mobile Shop](mockups/mobile-shop.png) |

Note the responsive changes: the desktop shop page uses a persistent sidebar
filter and a 4-column product grid; mobile swaps the sidebar for filter chips
(triggering a drawer) and drops to a 2-column grid, with all tap targets
sized for touch.

## Tools Used
Mockups generated as high-fidelity SVG/PNG (grayscale-free, real palette and
type treatment) to represent the fidelity level typical of Figma/Adobe XD at
this stage. See `style-guide.md` for the actual recommended production fonts
(Fraunces / Work Sans / IBM Plex Mono) — rendered previews use close system
fallbacks.

## Expected Outcome
This project demonstrates visual hierarchy, layout, and responsive design
practice: taking a heuristic evaluation's findings and turning them into a
consistent, high-fidelity design system applied across both desktop and
mobile breakpoints.
<img width="2400" height="3120" alt="style-guide" src="https://github.com/user-attachments/assets/934b2d4c-a5d9-4fca-ab18-d1bd0b6f2c71" />
<img width="2400" height="3120" alt="style-guide" src="https://github.com/user-attachments/assets/0df1e4d2-1f86-48be-baf0-ab6d56a4cc1f" />
<img width="225" height="150" alt="mood-board" src="https://github.com/user-attachments/assets/e9cf345d-e484-4b6b-bdb0-221ab2fa4256" />
<img width="2400" height="1600" alt="mood-board" src="https://github.com/user-attachments/assets/af3a5e26-eb71-4a7a-8df5-827690a282d2" />
<img width="43" height="150" alt="mobile-shop" src="https://github.com/user-attachments/assets/26e6383c-fd83-4687-9601-915197b09f9c" />
<img width="39" height="150" alt="mobile-home" src="https://github.com/user-attachments/assets/18c681b7-d298-46dd-b9e5-1ffbe83339e9" />
<img width="180" height="150" alt="desktop-shop" src="https://github.com/user-attachments/assets/e964a179-9c3f-4c7f-a670-dcff230c17ce" />
<img width="151" height="150" alt="desktop-home" src="https://github.com/user-attachments/assets/4284a3c9-489a-492e-bc17-4327a7b1276f" />
<img width="780" height="2700" alt="mobile-shop" src="https://github.com/user-attachments/assets/f051a74f-3b04-471b-809f-b24f6bd00abb" />
<img width="780" height="3000" alt="mobile-home" src="https://github.com/user-attachments/assets/005d36b9-a21a-4027-b481-0403937d2cd8" />

<img width="2160" height="1800" alt="desktop-shop" src="https://github.com/user-attachments/assets/205ddc73-388c-453c-a80d-b419118dcc1f" />
<img width="2160" height="2145" alt="desktop-home" src="https://github.com/user-attachments/assets/981bec8f-074d-4077-a913-d396c9d5544b" />
