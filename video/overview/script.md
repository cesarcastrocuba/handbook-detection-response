---
book: detection-response-handbook
book_commit: eced387900539de4ccf6586ed71385d2442bab1c
subject:
  kind: overview
language: en
target_seconds: 120
voice: owner-clone
status: approved
---

# Detection and Incident Response Handbook: overview

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned.

## 1. Title

- layout: title
- visual: "Detection and Incident Response Handbook" and the catalog summary, in the book's theme
- source: Introduction, Purpose (second paragraph)

Most organizations do not lack security alerts. They lack a detection and response system in which
alerts mean something, and simple questions go unanswered: would we notice an adversary on our
payment path?

## 2. Purpose

- layout: statement
- visual: four stages appear one by one: prepare, see, end, learn
- source: Introduction, Purpose
- screen: Prepare @prepare | See the adversary @see | End the incident @end | Make the next one
  smaller @smaller

The Detection and Incident Response Handbook shows how to prepare an organization, see an adversary,
and end an incident, then learn, exercise and measure, so that the next incident is smaller.

## 3. Three books, three questions

- layout: diagram
- visual: three columns, security architecture, secure software delivery, detection and response,
  each with its question and time horizon; this book's column is highlighted
- source: Introduction, Detection and Response and the Two Trilogies
- shape: columns
- screen: Security architecture: which controls, where, and why @controls | Secure software
  delivery: build and ship them @build | *Detection and response: detect, contain, recover @detects

It is the third book of a security trilogy. The first decides which controls are needed, and the
second builds and ships software that implements them. This one detects what the controls did not
prevent, and responds when they fail, in minutes to weeks.

## 4. What it covers

- layout: list
- visual: the five parts of the book, each lighting up as it is named
- source: Introduction, Structure of the Handbook (Parts of the handbook table)
- screen: Foundations and readiness @foundations | Telemetry and detection @telemetry | Responding
  to incidents @responding | Regulation, learning and exercises @regulation | Measurement and
  evolution @measured

Five parts. Foundations and readiness: the function, its threats, its plans. Telemetry and
detection engineering, across the whole estate. Responding to incidents, from triage to crisis.
Regulation, learning and exercises. Then artificial intelligence, and how the capability is
measured and evolves.

## 5. Every chapter, the same anatomy

- layout: diagram
- visual: a decision table becomes a worked example, a review checklist and review questions
- source: Introduction, Structure of the Handbook (chapter anatomy)
- shape: flow
- screen: Decision and tradeoffs @decision | Worked example @worked | Review checklist @checklist |
  Review questions @questions
- caption: Each review question names the section that answers it.

Every chapter has the same anatomy: a decision table with its tradeoffs, a worked example with its
costs and a failure scenario, a review checklist, and review questions, each answered in an
appendix.

## 6. One running example

- layout: diagram
- visual: the retailer's security operations, from the baseline to the hybrid model
- source: Introduction, Reference Scenario
- shape: flow
- screen: Nine analysts, business hours @nine | Most alerts false positives @false | Four days to
  contain @four | A hybrid model @hybrid
- caption: About 180 stores, a web shop and an app; an acquisition along the way.

Examples share one retailer. At the start, nine analysts work business hours, most alerts are false
positives, and containing a serious incident takes four days. Over the book, the function becomes a
hybrid model, with a managed provider covering nights.

## 7. Who it is for

- layout: list
- visual: reader profiles appear as tags
- source: Introduction, Audience and Prerequisites
- screen: Operations leads and incident responders @operations | Detection engineers and hunters
  @detection | Security leaders @leaders | Legal, privacy and communications @legal

It is written for security operations leads, incident responders and commanders, detection
engineers and threat hunters. Security leaders use it to staff and measure the function, and legal,
privacy and communications teams to play their part in a crisis.

## 8. Close

- layout: closing
- visual: the handbook's web address and its two sibling books
- source: `book.yaml` (licence, repository); Introduction (the two trilogies)
- screen: Security Architecture Handbook @Architecture | Secure Software Delivery Handbook
  @Delivery

The handbook is free to read online, with two siblings: the Security Architecture and the Secure
Software Delivery Handbooks. This voice was generated with artificial intelligence from my own.
