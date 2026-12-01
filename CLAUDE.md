# New Shakes: one-page website

Marketing site for **New Shakes**, a furniture company selling modern modular furniture that hangs on walls. The idea comes from Shaker peg rails, but the pieces hang on **French cleats**, not pegs.

## Files

- `index.html`: the whole site. HTML, CSS and JS are all inline. There is no build step and there are no dependencies except Google Fonts.
- `images/shaker-room.jpg`, `images/cleat-sketch.jpg`: cropped from `Flyer_New Shakes Furniture.png` and used on the page.
- `C1.PNG`, `C2.PNG`, `C3.PNG` (Chani app screenshots), `sunlight.png` (sunlighttax.com), `Flyer_New Shakes Furniture.png`: visual references only. The page doesn't load any of them. The screenshots are git-ignored; the flyer is committed.

To preview, open `index.html` in a browser.

## Page structure

1. **Header:** logo, section links, and a "Configure my wall" pill button.
2. **Hero:** "Furniture that *hangs out.*", the cleat sketch, a circular "Lift · Slide · Hang · No new holes" sticker (static: spinning was turned off on request; an animated word-pill version was tried and reverted) (with the cleat logo in its centre).
3. **The idea (`#idea`):** "Then / Now" cards (Shaker room photo vs. New Shakes sketch), with copy adapted from the flyer.
4. **How it hangs (`#how`):** a 3-step explanation of French cleats and an SVG cross-section of the two 45° cleats. The wall cleat's bevel slopes *down toward the wall*.
5. **Configure my wall (`#configure`):** an interactive configurator drawn in blueprint style (see below).
6. **Footer:** logo, tagline, and "© {year} New Shakes Furniture. All rights reserved." (the year updates automatically via JS; 2026 is the fallback).

## Visual style (decided)

- Light, playful, professional. Inspired by **chani.com** (wavy squiggle underlines, monospace caps labels, torn-paper edge) and **sunlighttax.com** (black-outlined pill buttons, generous whitespace).
- Brand color **`#b2d9ff`** (`--blue`): pill buttons, highlights, title block. Backgrounds were lightened on request (2026-12-01): page `#ffffff` (pure white, brightened again on request), idea section `#f6f5f1`, configurator section `#d6ebff` (a lighter tint of the brand blue), blueprint sheets `#f5faff`.
- **Blue is only used in the "Configure my wall" section** (decided 2026-12-01). Everything above it uses greys instead: `--grey #e2e2de` ("Now" tag, step circles, sticker ring) and `--grey-mid #d2d2cd` (headline highlight, logo's wall cleat). The "How it hangs" cleat diagram is drawn in grey ink by overriding the `--bp-*` variables on `.profile`.
- The "Configure my wall" pill buttons in the header and hero are **white** with a black outline (no fill color).
- Accent color **bright yellow `#ffe633`** (`--yellow`), added 2026-12-01 and used sparingly: hero "The idea" pill, sticker centre, "Then" tag, marker under "and practicality", step 2 circle, configurator count badges, Done button, and the "On the wall" row of the title block.
- **Logo:** a vertical cross-section of a French cleat: the wall line on the left, the wall cleat (grey) and the piece cleat (yellow) meeting on matching 45° bevels. Used before the "New Shakes" wordmark in the header and footer, and in the centre of the hero sticker (where the piece cleat is white so it shows against the yellow).
- Fonts: Fraunces (display), DM Sans (body), Space Mono (labels), Architects Daughter (hand-lettered blueprint text).
- The configurator uses a **sketched blueprint** look: navy ink (`--bp-ink: #173f78`) on light-blue grid paper. Drawings get a wobbly hand-drawn look from SVG displacement filters (`#sk1`, `#sk2`) plus a faint offset "ghost" stroke.

## Configurator rules (decided)

- **Wall width:** a slider from 2 to 6 ft in 0.5 ft steps (default 4 ft).
- **Pieces** (the `ITEMS` array in the script; sizes in inches, which are placeholders the owner has accepted for now):

  | id | Name | Width | Hangs below rail |
  |---|---|---|---|
  | files | Hanging file cabinet | 16 | 14 |
  | shelf | Small bookshelf | 24 | 12 |
  | ipad | iPad stand | 11 | 11 |
  | pens | Writing utensil cup | 5 | 10.5 |
  | hook | Headphone hook | 8 | 17.5 |

  Quantity per piece is 0–9. The original brief listed the iPad stand twice by mistake, so there is only **one** iPad stand item.
- **Rail heights** (height of the rail's top above the floor):
  - 1 rail: 5 ft (default)
  - 2 rails: 5 ft and 3 ft
  - 3 rails: 6.5 ft, 4.5 ft and 2.5 ft (the maximum)
- **Packing:** each rail runs the full wall width, with 1″ clear at each end and at least 1.5″ between pieces. The layout uses the fewest rails that fit everything (largest pieces placed first). If everything doesn't fit on 3 rails, it hangs **as many pieces as possible** (it also tries placing the smallest pieces first and keeps whichever layout hangs more).
- **Overflow:** pieces that don't fit appear under the drawing in a "Didn't fit on the wall" box, grouped by type with counts and a total.
- **Done** renders a front-elevation drawing with a height ruler, rail height labels (e.g. `5′-0″`, RAIL A/B/C), the wall-width dimension, and a title block listing the pieces on the wall. A live status line and rail-fill meters update as selections change.

## Conventions

- Keep it a single self-contained `index.html` unless there's a reason to split it.
- Item drawings live in the `DRAW` object. Each draws in inches with its origin at the top-left of the piece, level with the top of the rail. The SVG is scaled ×10 inside the `sketch()` wrapper.
- Copy says "New Shakes", never "Wallzy" (the flyer's older name).

## Possible next steps

- Host the site (GitHub Pages / Netlify).
- Add a "request a quote" step for a configured wall.
- Replace the placeholder piece sizes with real product dimensions.
