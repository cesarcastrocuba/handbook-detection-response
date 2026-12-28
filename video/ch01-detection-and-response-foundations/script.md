---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch01-detection-and-response-foundations.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 1, Detection and Response Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Assume prevention will fail.

Detection and response foundations. Prevention is essential, but intrusions still happen, so
detection, response and recovery decide how much damage they cause.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch1-landscape-light.svg`)
- card: ch1
- reveal: main @investment | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, where the next investment goes for a major risk:
more prevention, better detection, or better response and recovery. In short, a capability that
assumes prevention will fail. The key ideas: the lifecycle starts long before an incident and
continues after it closes, and priorities rest on adversary behavior, not indicators. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 1.4); the answer in Appendix I
- screen: *How should security and reliability incidents relate? @reliability | Answer: a shared
  process with security escalation, where production is shared @shared | More questions in the
  chapter review @more

A question from the chapter review: how should security and reliability incident management relate?
Think about it. Fully separate processes suit very different teams with strict confidentiality, but
duplicate effort. A shared process with security escalation gives one declaration and one timeline,
if handovers are clear. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the retailer's detection and response baseline @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example checks telemetry and detections for nineteen crown jewels
against the retailer's priority scenarios. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
