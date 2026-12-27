---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch02-security-operations-operating-model.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 2, The Security Operations Operating Model

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Named services, deliberately sourced.

The security operations operating model. Security operations is a portfolio of services, and you
must know the work before deciding who does it.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch2-landscape-light.svg`)
- card: ch2
- reveal: main @managed | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how managed security services and managed detection
and response differ, in depth of analysis and in authority to act. In short, design operations as
named services with owners, each sourced deliberately. The key ideas: tiered queues are giving way
to teams led by engineering, and nights and weekends need sustainable cover. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 2.4); the answer in Appendix I
- screen: *How to cover nights and weekends sustainably? @nights | Answer: shifts, follow the sun,
  or provider nights with internal on call @shifts | More questions in the chapter review @more

A question from the chapter review: how can nights and weekends be covered sustainably? Think about
it. Rotating internal shifts suit a large team with high night volume, at a risk of fatigue.
Regional teams following the sun avoid night work. Provider nights with an internal on call suit low
volume. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: choosing a hybrid operations center @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example replaces a notification service with managed detection and
response working on the retailer's own platforms. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
