# Retenara site: design rules

The source of truth for how this site looks. Change this file before changing the look.

## Direction
Clinical luxury. A nurse-led partner a clinic owner can trust with their patient list. Bordeaux on cream, a serif that speaks, a sans that informs, and space used on purpose. The brand comes from Kae, real numbers and typographic precision, not decoration.

## Color (roles are fixed)
| Token | Hex | Role |
|---|---|---|
| cream | #F6EFEA | Page ground |
| panel | #EFE3DE | The one highlighted column, photo grounds |
| paper | #FBF7F4 | The sample audit sheet only |
| ink | #4A2328 | Text, buttons, the booking section ground |
| wine | #7A3B42 | One accent per screen: the key number, step numerals, focus ring |
| blush | #C9A9A6 | "Before" bars in charts |
| muted | #6E5358 | Secondary text (6.1:1 on cream, passes AA) |

Never: orange, black, pure white, gradients, glass, drop shadows.

## Type
Two families, self-hosted, subset to Latin (125 KB total):
- **Newsreader** (variable, optical sizes): h1, h2, all big numbers, FAQ questions, step titles. Weight 400 only.
- **Geist** (variable): body, labels, buttons, table text. Weights 400 and 500 (600 in the cadence labels).

One fluid scale (Utopia, 360px to 1440px, ratio 1.2 to 1.333). Use only these steps:
`--step--1` labels and captions, `--step-0` body, `--step-1` lede, `--step-2` FAQ and step titles, `--step-3` inputs and table totals, `--step-4` h2 and sheet figures, `--step-5` h1 and hero numbers.

Rules: numbers are lining and tabular. Curly quotes and apostrophes. "GLP-1" never breaks across lines. Headlines balance, body text is pretty-wrapped, body measure 60ch max. No all-caps labels, no tracked eyebrows, no italic, no one-word color or weight swaps in headlines.

## Space
One fluid scale: `--space-2xs` to `--space-4xl`. Sections use `--space-3xl` top and bottom. Nothing off-scale.

## Layout
12-column grid, max 1360px, gutter `--space-m`. Headings and their lede sit side by side (cols 1 to 7 and 8 to 12) so no quadrant is empty. Structure comes from 1px rules, not boxes.

## Components
- Cards only where you interact or where the thing is an object: the calculator inputs (underline fields), FAQ, the booking calendar, the sample audit sheet.
- Buttons: 3px radius, ink, hover to wine. Secondary actions are underlined text links. No arrows.
- Section numbers only where the content is a real sequence (the three steps).

## Motion
One moment: the cadence line draws itself when it scrolls into view. Nothing else animates, nothing loops, no counters, no hover lifts. Respects reduced motion.

## Banned (the slop list)
Eyebrow labels with rules, "01 / 02" section numbering, "US · AU" meta strings, ghost numerals, glass or pill nav, dark-mode toggle, count-up stats, floating or bouncing buttons, rotating quotes, fake video players, icon-plus-title feature triplets, cards inside cards, uniform section padding, em dashes.

## Photography
Real people only. Kae's portraits are cut out onto the panel color. The hero is a placeholder until Kae's shoot (window light, plain cream wall, burgundy or neutral scrubs, three setups). A photo is never captioned as someone it isn't.

## Performance budget
Lighthouse 100 across performance, accessibility, best practices and SEO, on mobile and desktop. AVIF first, then WebP, then JPEG. Hero image has `fetchpriority="high"`. Fonts preloaded. The Cal.com embed loads only when the booking section is near. Long cache for fonts and images (`_headers`).
