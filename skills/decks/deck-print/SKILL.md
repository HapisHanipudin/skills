---
name: deck-print
description: Build a printable HTML slide deck, 1280×720, one slide per PDF page, with speaker notes that never print. Use when the deliverable is a PDF, a handout, a class submission, or "cetak slidnya". Not for a decision meeting (deck-pitch) and not when the main use is reading on a phone (deck-stage).
---

# Deck print

Slides that survive the print dialog. One file, 1280×720, one slide per page.
Screen mode still presents. Notes exist for the speaker and disappear on paper.

Follow **Facts** and **Output** in the `deck` skill. Do not reuse the 1920
stage shell here. The geometry is different on purpose.

## Geometry

The runtime handles the frame, the scale, and the page. Color lives in tokens
at the top of the CSS (`--paper`, `--ink`, `--muted`, `--accent`, `--font`).
Do not put a second palette inside the print rules.

- Each slide is a `section` of 1280×720 CSS pixels on screen.
- Screen present mode scales it into the viewport: `scale(fitWidth / 1280)`,
  `transform-origin: 0 0`, one slide visible.
- Print:

```css
@page { size: 13.333in 7.5in; margin: 0; }
@media print {
  .chrome, .notes, .notes-panel { display: none !important; }
  .slide {
    width: 13.333in;
    height: 7.5in;
    break-after: page;
    box-shadow: none;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
}
```

- Do not use `background-clip: text` on anything that must print. PDF engines
  draw a hairline through clipped text. Use the solid accent instead.
- Before print, clear any screen-only scale transform so the page is the
  slide. Restore it after.

## Notes

Notes sit outside the slide, in an element that is `display: none` both on the
slide and in `@media print`. On screen, `N` or opening the file with `?notes`
shows them in a panel under the current slide. The panel is not part of the
1280×720 frame, so it cannot leak into the PDF.

## Keys

No modifier, and not while a control is focused: Right / PageDown / Space
next, Left / PageUp previous, Home, End, `N` notes. Hash `#3` opens slide 3.

## Outlines

Drop a slide the source does not support.

**Lesson or study.** The outcome. The one idea. One worked example taken from
the source, not a fresh invention. The mistake people make. A check question
whose answer is in the source.

**Instructions** (a class, a final project, a procedure). What they will make.
The constraint. The steps. What done looks like. Where to ask. A step that is
not in the source is `[TBD]`, not a reasonable guess.

A decision, a price, or a go/no-go does not belong here. That is `deck-pitch`.
If they need both a PDF and a decision meeting, make the pitch on the stage
shell and say so, unless they insisted on paper.

## Theme

Same default as the other deck skills when no brand is given: warm paper
`#f2eee6`, ink `#1a1815`, one accent. A supplied brand maps onto those roles.
Flat surfaces. Type on the slide is large because the page is the poster, but
a paragraph is still a paragraph, not a caption at 12px.

## Done

Print preview shows one slide per page, no notes, no chrome, no cut-off edge.
Screen mode still advances with the arrows, and `?notes` shows notes under the
slide only. Then the gap list.
