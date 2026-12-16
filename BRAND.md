# ExoTalent brand guide (web summary)

The source of truth is the official **ExoTalent Brand Identity Guidelines** in [`brand/ExoTalent-Brand-Guidelines.pdf`](brand/ExoTalent-Brand-Guidelines.pdf). This file summarises what the website uses.

## Logo

- The mark is built from one circle of radius R. The upper half is the dome, a 0.25R gap separates it from a baseline bar that is 2R wide and 0.3R tall. The whole mark is 2R × 1.55R.
- Web files: `public_html/assets/images/exotalent-mark-black.svg`, `exotalent-mark-white.svg`, and `public_html/favicon.svg`.
- Lockup: mark height = 0.76× the type size, gap = 0.34× the type size, wordmark tracking -2%, set in Outfit Medium.
- Clear space: at least the dome height (R) on every side. Minimum size: icon 16px, horizontal logo 96px.
- The logo is always black or white. Green may live inside the hero's animated dome only as light, never as a flat recolour of the logo. Don't stretch, rotate, recolour, add effects, close the gap or retype the wordmark in another font.

## Colour (standing website palette: white, black, green accent)

Amanuel's direction (15 Dec 2026): white and black lead, and green is only the accent. This replaces the all-green and the Midnight/Cobalt/Saffron trials. Use it until Amanuel says otherwise. It stays close to the guideline's own black/white/green spirit.

Split (60-30-10): about 60% white and Soft Gray, 30% black (hero, footer, text, buttons), 10% green.

| Role | Name | Hex | Use | Contrast |
|---|---|---|---|---|
| Base | White | `#FFFFFF` | Page background, buttons on black | |
| Base | Soft Gray | `#F5F5F5` | Alternate sections, inputs | |
| Dominant | Black | `#0A0A0A` | Text, hero, footer, primary buttons on white | 19.8:1 on white (AAA) |
| Dark card | Dark Gray | `#171717` | Cards on black | |
| Accent | ExoTalent Green | `#19C37D` | The thread's tip and nodes, progress line, the hero sunrise, small dots and hover. Never body text on white | 9.6:1 on black (AAA) |
| Accent text | Deep Green | `#0B7A4B` | Green links or labels on white | 5.4:1 (AA) |
| Secondary text | Gray | `#6B6B6B` | Captions and labels | 5.3:1 on white (AA) |
| Two-tone setup | Mid Gray | `#8A8A8A` on white, `#9A9A9A` on black | First half of two-tone headlines (large text) | |
| Lines | Line Gray | `#E8E8E8` | Borders and rules | |

Rules: buttons are black on white sections and white on black sections (one primary per screen); green appears in small doses only; photos are black and white.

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
- **Hero, "Africa":** a dot map of Africa on black (Natural Earth data), with Ethiopia slightly brighter and the ExoTalent mark standing at Addis Ababa. After the intro the dots appear outward from Addis, the mark's dome rises over its bar, and green sunrise rings pulse from it. Links then reach out one by one to Nairobi, Lagos, Cairo, Johannesburg, Kigali, Accra, Kinshasa, Dakar, Kampala, Casablanca, Dar es Salaam and Luanda, with white pulses travelling along them. A soft wave of light sweeps across the continent every few seconds, and dots near the cursor light up green. Drawn with Canvas 2D (no WebGL), so it is light on phones.
- **The page thread:** one line continues from the hero through every section, drawing itself as you scroll (black, turning green near its end), with a green glowing tip. Each section has a node that lights up and pulses when the thread reaches it. In Services the thread becomes the timeline's spine.
- **Section transitions:** a dark dome rises from the bottom carrying the mark, then sets, when jumping to a far section.
- **Ambient:** smooth scrolling, word-by-word headline reveals, a looping expertise band with green dots, drifting horizon-line patterns and a scroll-progress hairline.
- All motion is turned off for visitors who ask for reduced motion.
