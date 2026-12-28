---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch07-endpoint-workload-detection.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 7, Endpoint and Workload Detection

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Sensors wherever adversary code can run.

Endpoint and workload detection. Endpoint platforms combine a sensor on each device with a central
service that stores telemetry, runs detections and allows remote response.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from the endpoint
platform to stores, servers, containers and mobile devices. In short, deploy sensors on every class
of device that can run adversary code. The key ideas: custom detections for the threat profile give
most of the value, and store devices are numerous and exposed. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 7.3); the answer in Appendix I
- screen: *How to detect on fixed function store devices? @store | Answer: a full sensor, allow
  listing with logging, or network monitoring @sensor | More questions in the chapter review @more

A question from the chapter review: what are the options for detection on fixed function store
devices? Think about it. A full sensor, where the vendor certifies it and the device has resources.
Allow listing with logging, for constrained devices with stable software. Or monitoring from the
network. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: detecting memory scraping on tills @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example adds a certified light sensor and allow listing to the tills,
with targeted detections for memory scraping. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response
Handbook.
