# ExoTalent brand guide (web summary)

The source of truth is the official **ExoTalent Brand Identity Guidelines** in [`brand/ExoTalent-Brand-Guidelines.pdf`](brand/ExoTalent-Brand-Guidelines.pdf). This file summarises what the website uses.

## Logo

- The mark is built from one circle of radius R. The upper half is the dome, a 0.25R gap separates it from a baseline bar that is 2R wide and 0.3R tall. The whole mark is 2R × 1.55R.
- Web files: `public_html/assets/images/exotalent-mark-black.svg`, `exotalent-mark-white.svg`, and `public_html/favicon.svg`.
- Lockup: mark height = 0.76× the type size, gap = 0.34× the type size, wordmark tracking -2%, set in Outfit Medium.
- Clear space: at least the dome height (R) on every side. Minimum size: icon 16px, horizontal logo 96px.
- The logo is always Ink/black or white, never in Emerald or Mint. Don't stretch, rotate, recolour, add effects, close the gap or retype the wordmark in another font.

## Colour (standing website palette: green and white)

Amanuel asked for a green and white combination (15 Dec 2026), replacing the earlier Midnight/Cobalt/Saffron palette. Use this until Amanuel says otherwise. Logo, fonts, buttons and patterns still follow the guideline.

It follows the **60-30-10 rule**: about 60% white and Sage, 30% Forest (dark sections, text), 10% Mint (the accent that draws the eye).

| Role | Name | Hex | Use | Contrast |
|---|---|---|---|---|
| Base (60%) | White | `#FFFFFF` | Page background | |
| Base (60%) | Sage | `#F2F7F4` | Alternate sections, inputs | |
| Dominant (30%) | Forest | `#0B3D2E` | Hero, footer, dark cards | White on Forest 12.2:1 (AAA) |
| Text | Ink | `#10241C` | Body and headings on light | 16.3:1 on white (AAA) |
| Action | Emerald | `#0F7A55` | Primary pill buttons, links, active states (hover `#0B6646`) | White on Emerald 5.3:1 (AA) |
| Accent (10%) | Mint | `#3DDC97` | The thread, progress line, highlights, expertise band, accents on Forest | Mint on Forest 6.9:1 (AA). Never as text on white |
| Accent tint | Mint Soft | `#E3F8EE` | Rare highlight backgrounds | |
| Secondary text | Moss Gray | `#55685F` | Captions, labels | 6.0:1 on white (AA) |
| Two-tone setup | Fern Gray | `#7E9189` on light, `#9DB8AD` on Forest | The gray first half of two-tone headlines (large text only) | 3.3:1 / 5.8:1 |
| Lines | Leaf Line | `#DCE7E1` | Borders and rules | |

Rules: one Emerald primary action per screen; Mint is the spark, used sparingly and never for body text; keep long reading on white or Sage. Photos are shown in a soft green-tinted monochrome that warms on hover.

## Typography

- **Outfit** (500, 400): brand and display, headlines. Display 96/96 -3%, H1 64/68 -3%, H2 40/46 -2%, H3 28/34 -1%.
- **Inter** (400, 500, 600): body and interface. Body L 20/32, body 16/26, UI 14/20. Semibold marks emphasis, never colour.
- **JetBrains Mono** (400): labels, numbers, section markers. 12/16, +6% tracking, caps, e.g. `06 — SECTION LABEL`.
- Headlines are two-tone: a gray setup and a black payoff.

## Buttons and navigation

- Pill buttons: solid black for the main action, outline for the second. One primary action per screen.
- Navigation: Home · Approach · Services · Team · Contact, with "Book a consultation" as the standing call to action.

## Patterns

Built from parts of the mark (dome, gap, baseline), never the mark itself, and always tonal (low contrast):
1. **Sunrise:** large domes on staggered rows, two tones of black. Used in the footer.
2. **Horizon flow:** a circle split at its horizon, inverted cell by cell, white and pale gray.
3. **Horizon lines:** sparse domes over hairline baselines. Used as a slow-moving background in About and Services.

## Photography

Real learners, trainers and merchants using digital tools in their own communities. Natural light. On the site, photos are shown in black and white and warm to colour on hover.

## Motion (website)

- **Logo intro** (once per visit): the baseline draws, the dome rises over it like a sunrise, the wordmark lands, and a disc opens the page from the dome.
- **3D hero, "the thread":** hundreds of luminous emerald-to-mint strands gather into one bright thread at the lower left and fan out to the right, with pale mint pulses travelling along a few of them and fine dust drifting along. The strands lean toward the cursor and draw together into one line as you scroll.
- **The page thread:** one line continues from the hero through every section, drawing itself as you scroll (Emerald to Mint), with a glowing tip. Each section has a node that lights up and pulses when the thread reaches it. In Services the thread becomes the timeline's spine.
- **Section transitions:** a dark dome rises from the bottom carrying the mark, then sets, when jumping to a far section.
- **Ambient:** smooth scrolling, word-by-word headline reveals, a looping Mint expertise band, drifting horizon-line patterns and a scroll-progress hairline.
- All motion is turned off for visitors who ask for reduced motion.
