---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch21-detection-response-ai.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 21, Detection and Response in the Age of AI

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Assume adversaries use it.

Detection and response in the age of artificial intelligence. It rarely creates new attack
techniques, but it makes existing ones faster, cheaper and more convincing.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch21-landscape-light.svg`)
- card: ch21
- reveal: main @deepfake | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, how to defend against deepfake requests:
verification through another channel for risky requests, detection tools, or awareness training
only. In short, design detection around behavior and trusted channels, not around spotting fakes.
The key ideas: assistants and agents call tools and act with identities, so their own activity needs
monitoring. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 21.4); the answer in Appendix I
- screen: *What role should models play in triage? @triage | Answer: an assistant with citations
  while the analyst decides @assistant | More questions in the chapter review @more

A question from the chapter review: what role should models play in alert triage? Think about it.
For most teams, an assistant with citations while the analyst decides. An agent may close low
severity alerts only where evaluation shows very few wrong clearances. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a deepfake call to the finance team @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example stops a deepfake call to finance, because payments needed a
second approval checked by phone. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
