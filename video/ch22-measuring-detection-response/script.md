---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch22-measuring-detection-response.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 22, Measuring Detection and Response

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Measure outcomes.

Measuring detection and response. Time, coverage and quality measures together describe how
effective detection and response are.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch22-landscape-light.svg`)
- card: ch22
- reveal: main @audience | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, what each audience needs from reporting, from the
board's oversight of risk to the team's daily work. In short, measure how fast threats are detected
and contained, and how much of the threat profile is covered. The key ideas: maturity models help
when used well and become scores to chase when used badly. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 22.3); the answer in Appendix I
- screen: *How should the board get reports? @board | Answer: a few measures tied to key risk
  indicators, quarterly @quarterly | More questions in the chapter review @more

A question from the chapter review: how should detection and response be reported to the board?
Think about it. For most boards, a few measures linked to key risk indicators, every quarter, with
detail on request. A full scorecard suits boards with a dedicated committee. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a one page operations scorecard @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds a scorecard of ten measures in three rows, led by the
time to contain serious incidents. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
