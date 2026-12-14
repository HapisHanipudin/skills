---
name: deck-stage
description: Build a present-and-read HTML deck on a 1920×1080 stage with a real read mode for phones. Use for onboarding, a briefing, a status, a report, or a lesson someone will present and also open from a chat on a phone. Not for a decision pitch (deck-pitch) and not when the deliverable is a PDF (deck-print).
---

# Deck stage

A deck with two modes in one file. Present mode is a 16:9 stage. Read mode is a
document a person can actually read at 375px wide. Scaling the 1920 canvas down
until the type is 8px is not read mode.

Follow **Facts** and **Output** in the `deck` skill. This file is the shell and
the two outlines that use it: briefing and report.

## Shell

```html
<body class="present">
  <a class="skip-link" href="#deck">Skip to slides</a>
  <header class="bar-wrap">
    <nav class="bar" aria-label="Deck">
      <button type="button" class="pn-only" id="prevBtn">Previous</button>
      <span class="count pn-only" id="count" aria-live="polite">1 / N</span>
      <button type="button" class="pn-only" id="nextBtn">Next</button>
      <span class="deck-title">Short name</span>
      <span class="sp"></span>
      <button type="button" id="tocBtn" aria-expanded="false" aria-controls="tocPanel">Contents</button>
      <button type="button" class="pn-only" id="notesBtn" aria-pressed="false">Notes</button>
      <button type="button" id="modeBtn">Read mode</button>
      <button type="button" class="pn-only" id="fsBtn">Full screen</button>
    </nav>
  </header>
  <aside class="toc-panel" id="tocPanel" aria-label="Slides">
    <ol class="toc-list" id="tocList"></ol>
  </aside>
  <main class="deck" id="deck">
    <div class="item" data-title="Cover: what this is">
      <div class="frame">
        <section class="slide" aria-label="Slide 1: Cover"></section>
      </div>
      <aside class="notes">Spoken notes. Not visible on the slide.</aside>
    </div>
  </main>
  <aside class="drawer" hidden>
    <h2 id="drawerH"></h2>
    <p id="drawerP"></p>
  </aside>
</body>
```

Label the chrome in the deck's language. Keep the ids.

### Present mode

- `body.present`. One `.item.on`. The rest `display: none`.
- The slide is a `section.slide` of exactly 1920×1080, `transform-origin: 0 0`.
- Fit the frame to the deck box (viewport minus the 64px bar, and minus the
  notes drawer when notes are open), preserving 16:9:

  `w = min(boxWidth, boxHeight * 16/9)`, then `scale(w / 1920)`.

- The frame is the only shadow. Slides themselves are flat.
- Hash `#3` opens slide 3. Update the hash when the slide changes.

### Read mode

- `body.list`. Default when `matchMedia("(max-width: 899px)")` matches, and
  whenever they toggle it.
- Do not scale the canvas. Cancel the transform, set the slide to
  `position: relative; width: auto; height: auto`, and stack every item.
- Every multi-column layout has a `body.list` override to one column.
- Titles come down (about 32–40px). Body copy stays 16–18px. No sideways scroll.
- Hide present-only chrome (`.pn-only`): previous, next, count, notes button,
  full screen. Contents and the mode toggle stay.
- Under each item, a `<details class="notes-box">` whose text is copied from
  `.notes`. The `.notes` element itself stays `display: none`.

### Notes, keys, motion

- Notes never render inside `.slide`. In present mode they live in the drawer
  (`body.with-notes`). `N` toggles, Escape closes contents first, then notes.
- Keys, only with no modifier, and not while a button, link, input, textarea,
  or summary is focused: Right / PageDown / Space next, Left / PageUp previous,
  Home, End, `N` notes, `F` full screen, `L` toggle mode. Arrows apply only in
  present mode.
- A horizontal swipe past 48px changes slide in present mode.
- Entrance motion only inside
  `@media (prefers-reduced-motion: no-preference)`. Nothing loops unless they
  asked, and even then it stops under reduced motion.
- `lang` on `<html>`. Skip link. `:focus-visible`. Each slide's accessible name
  is `Slide N: title`. Buttons act, links navigate. Meaningful images have alt.

### Theme

Tokens, not one-off hex in components: paper, ink, muted, line, one accent,
and a dark chrome (`--vbg`, `--vbar`, `--vink`). Light slides by default. Map a
supplied brand onto these roles. Two or three colors plus the accent is the
ceiling.

## Briefing outline

Use for onboarding, a handoff, or "explain this to the new people." Drop a
slide the source does not support. Do not add a section break unless the deck
is longer than about ten slides.

1. Cover. What this is, who it is for, how long the session is.
2. The point in one sentence, then who is in the room. Counts only from the source.
3. What the thing is. Dates, place, and draft status if the date is not fixed.
4. Roles and the deliverable of each role. Not a personality list.
5. Timeline. Real dates. `[TBD]` on a date that is still a draft.
6. How the work happens and the kit (the folder, the tool, the template).
7. Links that resolve. No link you cannot point at.
8. Do and don't, only from rules the source actually states.
9. The next few days, or the single action before they leave.
10. Who to ask, then close on that action.

## Report outline

Use for a status, a study, or findings. The first content slide is the answer.

1. The conclusion, or the one number that matters, with its source and date.
2. Scope. What was in, what was out, where the figures came from.
3. Evidence. One claim a slide. A table when they need the exact value. A bar
   chart starts at zero and names its unit.
4. What the source does not say, and any contradiction, side by side.
5. What the reader should do with it. If there is nothing to do, stop at the finding.

## Done

Open the file at 375px in read mode and at a desktop in present mode. Read
mode shows every slide in order with type you can read. Present mode shows one
slide, notes off until `N`. Then the gap list.
