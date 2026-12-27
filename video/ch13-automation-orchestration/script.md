---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch13-automation-orchestration.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 13, Automation and Orchestration

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Automate the predictable parts.

Automation and orchestration. Orchestration connects the tools of security operations, so that
workflows run across them.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @orchestration | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the orchestration platform: the automation features
of the detection platform, a dedicated orchestration platform, or a general workflow engine. In
short, automate enrichment, evidence collection and well understood containment. The key ideas:
automation repeats mistakes at machine speed, so human approval and safe defaults are designed in.
Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 13.2); the answer in Appendix I
- screen: *What should be automated first? @automated | Answer: enrichment and evidence collection
  @enrichment | More questions in the chapter review @more

A question from the chapter review: what should be automated first? Think about it. Enrichment and
evidence collection, because it is safe and saves analyst time. Low impact containment follows once
detections are validated and precise. Broad containment keeps approval. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: automating phishing response @example | Practice: flashcards, quiz, mind
  map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds an orchestrated playbook that analyzes each reported
email automatically, in a private sandbox. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
