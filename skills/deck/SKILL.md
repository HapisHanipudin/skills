---
name: deck
description: Turn a sentence or a source (notes, a doc, a transcript, a spreadsheet, images) into a browser deck, with no repo and no host required. Chooses a decision pitch (deck-pitch), a present-and-read deck (deck-stage), or a printable slide deck (deck-print). Use when someone says "buat deck", "make slides", "presentasi dari catatan ini", or hands over material and wants it presented.
---

# Deck

Make a deck a person can open by double-clicking one HTML file. No framework, no
repo, no host, no deploy. If a project has its own rules for where files go,
follow those for placement only. This skill still decides the deck.

Three kinds exist. Pick one and follow that skill. Do not mix their shells.

| Kind | Skill | Pick it when |
| --- | --- | --- |
| Decision pitch | `deck-pitch` | The room must decide, approve, or hear a price. A proposal, a go/no-go, a client meeting. |
| Present and read | `deck-stage` | Onboarding, a briefing, a status, a report, a lesson they will also open on a phone. |
| Printable slides | `deck-print` | They asked for PDF, print, a handout, or one slide per page to submit. |

A decision plus a long report is a pitch. Evidence stays only where it supports
a decision. "Slides" with no other signal: briefing if it is people, roles, or
a timeline; otherwise a short report on the stage shell. Teaching they must
hand in on paper is `deck-print`.

## Input

A sentence is enough. A source is better. Both can arrive together.

From a sentence, take the audience, the point, and the occasion. Do not
interview. Ask one round only for facts that would otherwise be invented
(a price, a date, a name, a metric, a headcount). Deliver the deck in the
same turn, with those gaps still visible.

From a source (notes, a doc, a transcript, a sheet, images):

- The source is the only facts. Do not upgrade a number, a title, or a date.
- Keep the source's date next to a figure when the source has one.
- If the source contradicts itself, show both and say so. Do not pick a winner.
- Cut anything that does not serve the spine. A deck is not a paste of the source.

## Facts

These hold for every kind of deck.

1. Never invent a number, price, date, name, quote, customer, or tool. Write
   `[TBD]` on the slide where the fact would have been. Do not hide the gap in
   speaker notes.
2. A mock, a sample face, a sample voice, or a sample metric is labeled
   **contoh** on the slide, in the deck's language.
3. Write the deck in the language of the request and the source. Do not
   translate unless asked.
4. Lead with the point. No hero, no feature grid, no testimonials, no "how it
   works" unless the mechanism is the point.
5. No emoji. No gradient text. No glow. An icon only when it distinguishes an
   item a word would not.
6. Speaker notes are spoken. They never sit inside the slide frame, and they
   never print. Slides use the name the room should read. Notes may use the
   name the speaker actually says.
7. Body text is at least 16px in real page pixels. Tap targets are at least
   44px. The page itself does not scroll sideways.
8. Default look, when no brand is given: warm paper `#f2eee6`, ink `#1a1815`,
   one accent, a near-black chrome. A brand the user supplies replaces these
   roles. Do not bring another client's palette, logo, or names along.

## Output

- One HTML file. Images and video, if any, live in a folder with the same name
  next to it (`briefing.html` and `briefing/cover.png`).
- Say the filename, which kind you picked, and the keys. Stage and pitch:
  arrows move, `L` toggles read mode, `N` toggles notes. Print: arrows move,
  `N` or `?notes` shows notes, and the browser print dialog is the PDF.
- List every `[TBD]` in one short gap list. Do not add a lecture.

## What this skill will not do

- Deploy, pick a URL, or assume a `public/` directory.
- Produce PowerPoint, Keynote, or Google Slides.
- Fill a template with plausible fiction so the deck looks finished.
