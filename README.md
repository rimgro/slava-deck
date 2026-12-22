# SLAVA

14 slides, 1920×1080. Open `index.html` offline or use `SLAVA-minimal.pdf`.

## Navigation

- Next: right arrow, Space, Enter or click the right half.
- Previous: left arrow, Backspace or click the left half.
- Home / End: first / last slide.
- Slide 1 advances manually until the fourth click, then flies into the title.
  Slides 4, 7–9 and 11 play automatically in stages.
  Use the arrow keys to step through them. Slide 8 flows into slide 9.

## Build

Edit `src/slides`, `src/base.css` or `src/deck.js`, then run `node build.mjs`.
The HTML embeds the local font and illustrations. To export all slides, print
to PDF in Chromium using CSS page size, background graphics and no margins.
