---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch06-detection-engineering.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 6, Detection Engineering

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Run detections as code.

Detection engineering. A detection has a lifecycle from need to retirement, and managing it
explicitly is what makes detection engineering.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch6-landscape-light.svg`)
- card: ch6
- reveal: main @vendor | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how to use vendor default detections: enable them
all, enable them selectively after review, or use them only as reference. In short, run detections
as code, with review, tests and automated deployment. The key ideas: a detection never seen firing
on its target is a hope, not a control, so validation must continue. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 6.3); the answer in Appendix I
- screen: *What does continuous validation add? @validation | Answer: measured coverage over time
  @coverage | More questions in the chapter review @more

A question from the chapter review: what does continuous automated validation add to unit tests and
emulation at creation? Think about it. Unit tests miss telemetry and pipeline failures, and
emulation at creation confirms a detection only once. Continuous validation measures coverage over
time, so decay is noticed. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a backlog driven by the threat profile @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example turns every priority technique into a backlog item, ranked by
how many scenarios it affects. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
