---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch17-crisis-management-communication.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 17, Crisis Management and Communication

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: When an incident becomes a crisis.

Crisis management and communication. A crisis structure separates strategic decisions, tactical
coordination and technical work.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch17-landscape-light.svg`)
- card: ch17
- reveal: main @timeline | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the timeline of a ransomware crisis over three days,
from the crisis team convened out of band in the first hour. In short, define in advance when an
incident becomes a crisis, and who forms the crisis team. The key ideas: delegating common decisions
in advance speeds them up, and communication can preserve or destroy trust. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 17.4); the answer in Appendix I
- screen: *When should law enforcement be involved? @law | Answer: early, in every significant crime
  @early | More questions in the chapter review @more

A question from the chapter review: when should law enforcement be involved? Think about it. Early,
in every significant crime, such as ransomware, extortion or data theft: it brings support and
intelligence, with some loss of control over timing. The chapter review has more questions, answered
in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: seventy two hours of a ransomware crisis @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example follows three days of a ransomware crisis, choosing
contingency picking while the warehouse system is restored. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
