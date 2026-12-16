---
name: storyboard
description: Take a slide deck from the first request to the last slide through gates the user approves - brief, narrative, storyboard, style frames, build, review. Use when the user asks for a deck, slides or a presentation, or wants to rework the story or structure of an existing deck.
---

# Storyboard

A deck is a story told one message at a time. The story is built with the user first, then
its look, then the slides. Each gate below ends on the user's explicit approval, recorded in
`story.md` as `Approved: <date>`. Write that line only after the user says so; a fresh
session resumes from the file alone.

## Steps

1. **Folder.** The deck lives in `decks/<name>/` under the session's working directory:
   `story.md` copied from `story-template.md` (next to this file), the deck source, and `out/`
   for builds. When `story.md` already exists, resume at its first section with an empty
   `Approved:` line.
   Done when `story.md` exists.

2. **Brief.** Settle with the user, in one round of questions with your recommendation for each:
   - audience;
   - goal: what the audience thinks or does after the deck;
   - setting: presented live, or read alone;
   - length, in minutes or slides;
   - medium: HTML by default for a live deck, PPT when the client edits or reuses the deck;
   - brand.

   When the project keeps task files, these answers go in the task's Brief and are approved there; the Brief section of `story.md` links to it, and the task's State links to `story.md`.

   Done when the Brief section is filled and approved.

3. **Narrative**, built with the user in rounds of questions, each with your recommendation.
   Write the arc in a few lines (where the audience starts, the tension, where they end), then
   one numbered line per slide: its message as one full sentence, and how it follows from the
   slide before.
   Done when every slide has a message and the Narrative is approved.

4. **Storyboard.** One table row per slide:
   - message, from the Narrative;
   - visual: what the eye sees;
   - motion: what moves, and what the motion shows;
   - anchor: the recurring element the slide shares with others.
   Done when every row is filled and the Storyboard is approved.

5. **Style frames.** Build 2 or 3 slides at full quality: the opening, the densest, and one
   signature visual. Send them to the user. Record the agreed look in the Style frames section.
   Done when the look is approved. The approved slides stay in the deck.

6. **Build** every remaining slide from its storyboard row.
   Done when the deck holds one slide per row.

7. **Review.** Screenshot every slide. Check each against its row: the message reads at a
   glance, the word count fits the rules, the visual and the motion match. Fix what fails, then
   send the user the deck and a contact sheet of all slides, and note the date and fixes in the
   Review section.
   Done when every row is checked. The user alone accepts the deck.

A change to a slide's message during build or review goes back to the Narrative and the
Storyboard first; clear their `Approved:` lines and get them approved again.

## Slide rules

- One message per slide, written as a sentence in the storyboard. The on-screen title can be shorter.
- Visual over text. A live deck shows 30 words or fewer per slide; the rest goes in speaker notes.
- Motion shows meaning: elements appear in the order of the explanation, a morph shows a transformation, a build shows how something is assembled.
- Every slide takes its place in the narrative: a recurring anchor (an agenda, a diagram built up across slides, a phase tracker) shows the audience where it stands.
- A deck read alone may carry more text per slide.

## Building

Build with the skill for the deck's brand and medium when one is available (a CNS HTML deck:
`cns-brand:html-slides`), and screenshot with its tool. Otherwise build one self-contained
HTML file, and use the `modern-web-guidance` skill, when present, before writing its layout
or motion.
