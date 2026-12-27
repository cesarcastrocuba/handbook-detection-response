---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch12-triage-investigation-case-management.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 12, Triage, Investigation and Case Management

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Consistent triage, explicit hypotheses.

Triage, investigation and case management. Triage decides whether, how urgently and by whom each
alert is investigated.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: from one alert at night on a
distribution center server to a scoped incident. In short, make triage consistent, investigate with
hypotheses and a shared timeline. The key ideas: investigation explains how the adversary got in and
whether they are still present, and cases keep every decision and piece of evidence. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 12.1); the answer in Appendix I
- screen: *How should alerts be ordered for triage? @alerts | Answer: dynamic priority by severity,
  entity and precision @dynamic | More questions in the chapter review @more

A question from the chapter review: how should alerts be ordered for triage? Think about it. Arrival
order lets critical alerts wait. Static severity ignores how important the entity is. Dynamic
priority by severity, entity and precision orders best, with good enrichment. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: from one alert to a scoped incident @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example follows a credential alert to a second server minutes later,
and scopes the incident from there. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
