---
name: deck-pitch
description: Build a decision-first pitch as one HTML deck. Opens on the decisions, separates what works from what was not tested, and prices only from a named source and date. Use for a proposal, a client meeting, a go/no-go, or "berapa biayanya". Uses the present-and-read stage shell. Not for a class handout or a PDF (deck-print) and not for onboarding with no decision (deck-stage).
---

# Deck pitch

A meeting deck. The first content slide is the decision, not the vision.
Implement the stage shell in `deck-stage` (1920×1080 present mode, reflowed
read mode, notes off the slide, the same keys). Do not invent a second viewer.
Follow **Facts** in the `deck` skill.

A sentence is enough to draft. A source (notes, a transcript, a quote, a
screenshot) is the only place numbers come from.

## Spine

Omit a slide the source cannot fill. Never add a slide to make the deck feel
complete. Eight is enough. Fourteen is a lot.

1. **Cover.** Who the meeting is with, the date, and one sentence: what this
   meeting decides. Not a manifesto. Not a logo wall.
2. **Decisions.** This is the first content slide. Each item is a question the
   room can answer, plus what a yes commits them to. Number them.
3. **How it works.** One path, three steps, and only if a decision depends on
   the mechanism. Cut it if the room already understands.
4. **Proof.** What was actually run, with the date on the slide. A sample face,
   voice, screen, or metric is marked **contoh** on the slide.
5. **Status.** Two columns. Already works. Not tested, or blocked. Do not write
   "almost" or blend the columns.
6. **Money.** Monthly and one-time in separate rows. Every price names its
   source and the date it was checked, on the slide. A fee that was mentioned
   but not agreed is absent, not estimated. A tool used only while building
   sits apart from the running total.
7. **What you need from them.** Concrete things: a recording, a login, a
   choice from the decision slide. Not "alignment" or "support".
8. **Schedule.** Dates from the source. A date that is not fixed is `[TBD]`,
   including on the cover if that is the meeting date.

## How to write it

- Slides use the name the room should read. Notes use the name the speaker
  says out loud, if those differ. Notes are a script, short, and they never
  appear inside the frame.
- One claim a slide. The title is the claim ("Status per 16 December"), not
  the category ("Status").
- A reference, a competitor, or a tool is included only when the source
  brought it up, or the user did.
- Costs that come from a vendor page say which page and the day it was read.
  If you cannot check, the cell is `[TBD]`, not last year's memory.
- Do not open with the architecture. Architecture is allowed after the
  decisions, and only the part a decision turns on.
- Chapter footer (where you are in the story) is fine. A progress metaphor,
  a countdown, or a fake testimonial is not.

## From almost nothing

"Pitch the laundry app to the lecturer tomorrow" still produces this spine.
Decisions, price, and date that nobody supplied are `[TBD]` on the slide.
Ask one round for the gaps that block a decision. Do not wait to deliver.

## Done

Present mode opens on the cover and the next slide is the decisions. Read
mode at 375px reflows; it is not a shrunk 1920 canvas. Notes are hidden until
`N`. The gap list names every `[TBD]`, every contoh, and any price you refused
to guess.
