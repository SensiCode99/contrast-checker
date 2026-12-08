# 🎨 Contrast Checker

Check the WCAG 2.x contrast ratio between a text color and a background color, with instant AA and AAA pass/fail verdicts.

## What it does

Contrast Checker answers a specific question: is this text readable on
this background, by the standard that accessibility guidelines actually
use? Give it a text color and a background color and it computes the
WCAG 2.x contrast ratio — the same relative-luminance formula behind the
Web Content Accessibility Guidelines — and grades the pair against all
four thresholds: AA and AAA, for normal and for large text.

A live preview renders sample text in your two colors, so you can see the
combination the way a visitor would, next to the numbers that say whether
it passes.

## Features

- **Exact WCAG 2.x math** — relative luminance is computed with the
  standard sRGB linearization and the 0.2126 / 0.7152 / 0.0722 weights,
  and the ratio is reported to two decimals.
- **Four verdict badges**, each with its required threshold printed next
  to it:
  - AA — normal text (needs ≥ 4.5)
  - AA — large text (needs ≥ 3.0)
  - AAA — normal text (needs ≥ 7.0)
  - AAA — large text (needs ≥ 4.5)
- **Two ways to enter each color** — a visual color picker, or a hex
  field. They stay in sync in both directions.
- **Flexible hex input** — accepts `#e7eaf3`, `e7eaf3`, or shorthand like
  `#fff`; invalid input produces a clear error instead of a wrong ratio.
- **Live preview** — a large-text line and a normal-text paragraph in
  your chosen colors on your chosen background.
- Everything updates as you type or pick; there is no submit button.

## How to use

1. Enter the **Text color** — pick it with the color swatch or type a hex
   value.
2. Enter the **Background color** the same way.
3. Read the big ratio in the middle of the page.
4. Check the four badges: aim for at least **AA — normal text** for body
   copy. If a badge says FAIL, darken or lighten one of the colors and
   watch the ratio move.
5. Glance at the preview at the bottom to judge the pair with your own
   eyes as well as by the numbers.

## Example

The tool's own default pair — light text on a near-black background:

- Text: `#e7eaf3`
- Background: `#0b0f17`
- **Ratio: 15.95 : 1** — passes AA and AAA at both text sizes.

A closer call, a mid-violet accent on the same background:

- Text: `#7c5cff`
- Background: `#0b0f17`
- **Ratio: 4.41 : 1** — passes AA for large text (≥ 3.0) but just misses
  AA for normal text (needs 4.5). Fine for a big heading; too weak for
  body copy.

For reference, pure black on pure white scores the maximum, 21.00 : 1.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/contrast-checker/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. The ratio is the WCAG 2.x
formula: each sRGB channel is linearized, combined into relative
luminance, and the ratio is `(L1 + 0.05) / (L2 + 0.05)` with the lighter
color on top.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
