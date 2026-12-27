---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch08-identity-threat-detection.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 8, Identity Threat Detection and Response

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Identity systems are primary detection sources.

Identity threat detection and response. Identity attacks range from guessing passwords to stealing
session tokens and manipulating federation trust.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch8-landscape-light.svg`)
- card: ch8
- reveal: main @actions | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, identity response actions, what each one stops and
its side effects, from revoking sessions and tokens to resetting credentials. In short, identity
systems produce some of the most valuable telemetry per gigabyte. The key ideas: as phishing
resistant sign in spreads, adversaries steal what it produces: session cookies and tokens. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 8.3); the answer in Appendix I
- screen: *How to limit the value of stolen tokens? @tokens | Answer: short lifetimes, compliant
  devices, or token binding @lifetimes | More questions in the chapter review @more

A question from the chapter review: how can you limit the value of stolen tokens? Think about it.
Short token lifetimes, at the cost of more sign ins. Requiring compliant devices, so stolen tokens
fail elsewhere. Or token binding and continuous evaluation, where supported. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a phishing attack on store managers @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example detects a phishing kit that captured four managers' sessions,
and revokes them within minutes. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
