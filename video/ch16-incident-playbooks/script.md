---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: chapter
  source: manuscript/chapters/ch16-incident-playbooks.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: chapter 16, Incident Playbooks

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Short playbooks for likely incidents.

Incident playbooks. Modern ransomware groups steal data before encrypting it and extort victims
twice, which makes ransomware the most disruptive threat.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: ransomware and extortion,
business email compromise, payment card data, insider threat, and supplier incidents. In short,
short playbooks focused on decisions, for the incidents the threat profile makes likely. The key
ideas: verifying payment changes is the key control against email fraud.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 16.2); the answer in Appendix I
- screen: *How should supplier bank detail changes be verified? @bank | Answer: a call back to a
  known number for every change @call | More questions in the chapter review @more

A question from the chapter review: how should changes to a supplier's bank details be verified?
Think about it. By a call back to a known number for every change, the default for all
organizations: it stops most fraud for a small delay. Large supplier bases can add a verified
portal. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a compromised dependency in the storefront @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example rolls back a malicious dependency in the storefront, and runs
the supply chain playbook in parallel. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Detection and Incident Response Handbook.
