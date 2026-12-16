# ExoTalent brand guide (web summary)

The source of truth is the official **ExoTalent Brand Identity Guidelines** in [`brand/ExoTalent-Brand-Guidelines.pdf`](brand/ExoTalent-Brand-Guidelines.pdf). This file summarises what the website uses.

## Logo

- The mark is built from one circle of radius R. The upper half is the dome, a 0.25R gap separates it from a baseline bar that is 2R wide and 0.3R tall. The whole mark is 2R × 1.55R.
- Web files: `public_html/assets/images/exotalent-mark-black.svg`, `exotalent-mark-white.svg`, and `public_html/favicon.svg`.
- Lockup: mark height = 0.76× the type size, gap = 0.34× the type size, wordmark tracking -2%, set in Outfit Medium.
- Clear space: at least the dome height (R) on every side. Minimum size: icon 16px, horizontal logo 96px.
- The logo is always black or white. Green may live inside the hero's animated dome only as light, never as a flat recolour of the logo. Don't stretch, rotate, recolour, add effects, close the gap or retype the wordmark in another font.

## Colour (standing website palette: soft green whites, deep forest, green accent)

Amanuel's direction (16 Dec 2026): pure white and black felt too stark ("like a hospital"), so the site now uses soft green-tinted whites and a deep forest green in place of black, with a little more green, but not all-green. This replaces the 15 Dec white/black/green-accent palette (and the earlier all-green and Midnight/Cobalt/Saffron trials). Use it until Amanuel says otherwise.

Split (60-30-10): about 60% Paper and Sage, 30% Forest (hero, footer, dark panels, text, buttons), 10% ExoTalent Green.

| Role | Name | Hex | Use |
|---|---|---|---|
| Base | Paper | `#FAFCF7` | Page background, hero (white with green map dots, dark text), header |
| Base | Sage | `#EDF4EC` | Alternate sections (Services, Contact), inputs, light panels |
| Tint | Mint | `#DDF3E6` | Expertise band, soft highlights |
| Cards | White | `#FFFFFF` | Cards on Sage, buttons on dark |
| Dominant | Forest Ink | `#0E2A1E` | Text, primary buttons, thread line |
| Dark surface | Forest | `#0B2318` | Footer, stats strip, Vision panel, business hours |
| Darkest | Night Forest | `#071A11` | Intro and transitions |
| Raised dark | Forest Light | `#143A2A` | Cards and hovers on dark |
| Accent | ExoTalent Green | `#19C37D` | Thread tip and nodes, map lights, underlines, dots, hover |
| Accent text | Deep Green | `#0B7A4B` | Green links or labels on light backgrounds |
| Secondary text | Sage Gray | `#5E6F65` | Captions and labels |
| Two-tone setup | Moss Gray | `#7F9187` on light, `#8FA79A` on dark | First half of two-tone headlines |
| Lines | Sage Line | `#DCE7DA` | Borders and rules |

Rules: buttons are Forest Ink on light sections and white on dark sections (one primary per screen). Green stays an accent: lines, dots, highlights and hover, never large flat areas. Grays are always green-tinted, never neutral.

## Typography

- **Outfit** (500, 400): brand and display, headlines. Display 96/96 -3%, H1 64/68 -3%, H2 40/46 -2%, H3 28/34 -1%.
- **Inter** (400, 500, 600): body and interface. Body L 20/32, body 16/26, UI 14/20. Semibold marks emphasis, never colour.
- **JetBrains Mono** (400): labels, numbers, section markers. 12/16, +6% tracking, caps, e.g. `06 — SECTION LABEL`.
- Headlines are two-tone: a moss-gray setup and a forest-ink payoff.

## Buttons and navigation

- Pill buttons: solid Forest Ink for the main action, outline for the second. One primary action per screen.
- Navigation: Home · Approach · Services · Team · Contact, with "Book a consultation" as the standing call to action.

## Patterns

Built from parts of the mark (dome, gap, baseline), never the mark itself, and always tonal (low contrast):
1. **Sunrise:** large domes on staggered rows, two tones of forest. Used in the footer.
2. **Horizon flow:** a circle split at its horizon, inverted cell by cell, white and pale gray.
3. **Horizon lines:** sparse domes over hairline baselines. Used as a slow-moving background in About and Services.

## Photography

Real learners, trainers and merchants using digital tools in their own communities. Natural light. On the site, photos are shown in black and white and warm to colour on hover.

## Motion (website)

- **Logo intro** (once per visit): the baseline draws, the dome rises over it like a sunrise, the wordmark lands, and a disc opens the page from the dome.
- **Hero, "Africa":** a dark-green dot map of Africa on Paper white (Amanuel, 16 Dec), Ethiopia darkest, tilted back like a 3D landscape: smooth ripples roll out of Addis and lift the dots on each crest, and cities stand on thin network pins linked to Addis with moving data lights (Natural Earth data), with Ethiopia slightly brighter and the ExoTalent mark standing at Addis Ababa. After the intro the dots appear outward from Addis, the mark's dome rises over its bar, and green sunrise rings pulse from it. Links then reach out one by one to Nairobi, Lagos, Cairo, Johannesburg, Kigali, Accra, Kinshasa, Dakar, Kampala, Casablanca, Dar es Salaam and Luanda, with white pulses travelling along them. A soft wave of light sweeps across the continent every few seconds, and dots near the cursor light up green. Drawn with Canvas 2D (no WebGL), so it is light on phones.
- **The page thread:** one line continues from the hero through every section, drawing itself as you scroll (black, turning green near its end), with a green glowing tip. Each section has a node that lights up and pulses when the thread reaches it. In Services the thread becomes the timeline's spine.
- **Section transitions:** a dark dome rises from the bottom carrying the mark, then sets, when jumping to a far section.
- **Ambient:** smooth scrolling, word-by-word headline reveals, a looping expertise band with green dots, drifting horizon-line patterns and a scroll-progress hairline.
- All motion is turned off for visitors who ask for reduced motion.
