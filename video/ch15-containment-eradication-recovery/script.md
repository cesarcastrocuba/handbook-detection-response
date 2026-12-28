---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch15-containment-eradication-recovery.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 15, Containment, Eradication and Recovery

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Weigh the harm of waiting against the cost of acting.

Containment, eradication and recovery. Containment limits damage while a lasting fix is prepared,
from disabling one account to disconnecting every site.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from choosing
containment to eradication, identity recovery and restoring services. In short, weigh the harm of
waiting against the cost of acting and of alerting the adversary. The key ideas: incomplete
eradication is the main reason adversaries return, and identity systems are recovered first. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 15.2); the answer in Appendix I
- screen: *Rebuild from trusted sources, or clean in place? @rebuilt | Answer: rebuild when the
  adversary had privilege @privilege | More questions in the chapter review @more

A question from the chapter review: when must compromised systems be rebuilt, and when can they be
cleaned in place? Think about it. Rebuild from trusted sources when the adversary had privilege.
Clean in place only for commodity malware without escalation, confirmed removed, accepting some
residual doubt. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: restoring click and collect from the vault @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example restores click and collect from the recovery vault into a
clean room, while stores serve collections by hand. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
