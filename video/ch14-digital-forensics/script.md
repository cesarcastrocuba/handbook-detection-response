---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch14-digital-forensics.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 14, Digital Forensics

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Make sure the evidence exists before you need it.

Digital forensics. Forensic readiness, the ability to collect credible evidence quickly and at
reasonable cost, is mostly decided before the incident.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch14-landscape-light.svg`)
- card: ch14
- reveal: main @volatile | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the most volatile source first: the order of
collection for on premises and cloud systems. In short, decide which questions forensics must
answer, and keep the evidence for them. The key ideas: evidence is useful only if its integrity can
be shown, and endpoints, servers and cloud each have their own pitfalls. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 14.1); the answer in Appendix I
- screen: *How should forensic capability be sourced? @forensic | Answer: internal collection, plus
  a retainer for analysis @internal | More questions in the chapter review @more

A question from the chapter review: how should forensic capability be sourced? Think about it. Most
mid sized organizations collect internally and use a retainer for analysis, so evidence is preserved
fast and depth is bought when needed. Full internal capability suits large ones. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: preserving evidence in a cloud breach @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example preserves evidence before containing a cloud breach, but
revokes the role's active sessions first. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
