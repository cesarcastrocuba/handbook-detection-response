---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch10-network-email-application-detection.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 10, Network, Email and Application Detection

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Where the network sees what others cannot.

Network, email and application detection. Almost every intrusion needs to talk outward, so name
lookups and egress traffic are among the most reliable places to detect it.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch10-landscape-light.svg`)
- card: ch10
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: network telemetry where it adds
information, such as unmanaged devices and zone boundaries, and beaconing detected. In short, use
network telemetry where it sees what other sources cannot. The key ideas: email is the main channel
for phishing and payment fraud, and application abuse needs security and fraud teams together. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 10.4); the answer in Appendix I
- screen: *How should security and fraud divide abuse? @fraud | Answer: shared cases and joint
  playbooks when attacks overlap often @joint | More questions in the chapter review @more

A question from the chapter review: how should security and fraud teams divide application abuse?
Think about it. Separate teams miss attacks that span both. Shared data with separate cases helps
with moderate overlap. With frequent account takeover, use shared cases and joint playbooks. The
chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: credential stuffing against customer accounts @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example detects credential stuffing by joining sign in failures with
bot scores, and responds in a targeted way. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
