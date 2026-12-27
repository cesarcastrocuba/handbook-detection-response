---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch03-cyber-threat-intelligence.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 3, Cyber Threat Intelligence

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Start from the questions decision makers need answered.

Cyber threat intelligence. Intelligence is a service to decision makers; without requirements, it
collects and reports whatever is available.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: intelligence requirements,
sources and sharing, a threat profile for retail, from intelligence to detections, and measuring its
value. In short, a short list of questions decides what to collect. The key ideas: each source has
strengths and weaknesses, and a living threat profile connects intelligence to the organization.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 3.4); the answer in Appendix I
- screen: *When is automatic blocking of indicators acceptable? @blocking | Answer: for trusted
  sources, with expiry and confidence @trusted | More questions in the chapter review @more

A question from the chapter review: when is automatic blocking of indicators acceptable? Think about
it. For trusted, high confidence sources, with indicators that carry an expiry and a confidence. It
prevents fast but may block shared infrastructure, so moderate confidence gets a review. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: acting on a report of a payment malware campaign @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps a payment malware report to the store ransomware scenario
within four hours, finding seven techniques. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
