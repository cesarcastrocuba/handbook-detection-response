---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch05-security-telemetry-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 5, Security Telemetry Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Telemetry as a product with requirements.

Security telemetry architecture. The first question is which data is needed, answered from the
threat profile and the crown jewels.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: halving the cost of ingesting
logs without losing detection coverage. In short, treat telemetry as a product with requirements.
The key ideas: normalizing to a schema makes detections work across sources, and a pipeline that
reduces and routes data is one of the best investments. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 5.2); the answer in Appendix I
- screen: *Where should normalization happen? @normalization | Answer: at ingest for real time
  detections; at query time for cheap bulk data @ingest | More questions in the chapter review @more

A question from the chapter review: where should normalization happen? Think about it. At ingest for
valuable sources used by real time detections, with parsers to maintain. At query time for large,
rarely used volumes in cheap storage. Many mix both by tier. The chapter review has more questions,
answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: halving ingest cost without losing coverage @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps every detection to the fields it uses, then aggregates,
routes and tiers the rest of the data. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
