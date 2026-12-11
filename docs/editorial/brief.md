# Editorial brief — *Detection and Incident Response Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-12 |
| Approval evidence | Owner's choice in the project thread on 2026-12-12 to have the implementer merge the brief and outline of both remaining security books; indexes approved on 2026-12-11 |
| Version | 0.1 |
| Date | 2026-12-12 |
| Repository | `handbook-detection-response` |
| Catalog slug | `detection-response-handbook` |
| Cross-book key | `DIR` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner approved the scope, the chapter structure (23 chapters in five parts, appendices A–H) and
the writing order of the security trilogy in the project thread on 2026-12-11. On 2026-12-12 the
owner asked for this book to be prepared overnight and chose to let the implementer merge its brief
and outline (Gates 1 and 2) and its chapters on green CI, without stopping at a pilot. The owner
reviews the merged text on `main` and asks for changes.

## 2. Purpose

This is the third book of the security trilogy. The *Security Architecture Handbook* (key `SEC`)
designs the controls; the *Secure Software Delivery Handbook* (key `SSD`) builds and ships the
software that implements them. This book operates them under attack: how an organization detects an
intrusion, investigates and scopes it, contains and recovers from it, manages the crisis, notifies
regulators and customers, and learns from it.

The architecture trilogy gives detection and response a few sections (SA 13.7 and 14.3, EA 15.6):
enough to require them, not to run them. This book runs them, from the security operations operating
model and the telemetry architecture to detection engineering, threat hunting, forensics, playbooks,
crisis management, regulatory notification and exercises.

## 3. Reader and reader promise

**Primary readers:**

- SOC analysts, detection engineers, threat hunters and incident responders and their leads;
- CISOs, security managers and heads of security operations;
- site reliability, platform and cloud engineers who share on-call and recovery with security;
- security architects who design what operations must detect and recover;
- risk, legal, privacy, compliance and communications professionals who join incident response.

Readers know the basics of networks, operating systems, cloud and identity. No specific vendor,
tool or cloud provider is assumed.

**After reading, the reader can:**

1. design a security operations operating model, choose its sourcing and govern it with service
   levels and measures;
2. design a security telemetry architecture that covers the threats that matter at a cost the
   organization can carry;
3. run detection engineering as code, with testing, coverage mapping and alert quality, across
   endpoints, identity, cloud, SaaS, network, email and applications;
4. hunt for threats, use deception and automate response safely, with humans in the loop;
5. prepare for, investigate, contain and recover from incidents, preserve evidence and manage the
   crisis and its communication;
6. meet regulatory notification obligations, learn from incidents and near misses, and run an
   exercise programme that tests the whole capability.

**Reader promise.** *This book teaches how to find attackers early, respond with discipline and
come out stronger, with decisions and evidence that hold up to executives, regulators and courts.*

## 4. Scope

**In scope:**

- detection and response foundations, adversary models and measures;
- the security operations operating model: services, sourcing, teams, staffing and governance;
- cyber threat intelligence and its use in detections and controls;
- incident response readiness: plan, roles, severity, retainers, insurance, legal privilege and
  out-of-band communication;
- security telemetry architecture: sources, schemas, pipelines, cost, SIEM and data lake, retention,
  integrity, audit trails and legal hold;
- detection engineering and detection as code; endpoint, workload, store and point-of-sale, identity,
  cloud, Kubernetes, SaaS, network, DNS, email, application, fraud and AI application detection;
- threat hunting and deception;
- triage, investigation, case management, automation and orchestration, including agentic automation;
- digital forensics, containment, eradication, recovery including identity systems, and incident
  playbooks;
- crisis management and communication, regulatory notification and reporting, post-incident learning,
  exercises and adversary emulation;
- detection and response for and with AI, measurement, maturity and the evolution of the capability.

**Out of scope** (covered by sibling books and cross-referenced after this book's own treatment):

- the design of preventive controls and of cyber recovery architecture — *Security Architecture
  Handbook*;
- secure development, the software supply chain and product vulnerability disclosure — *Secure
  Software Delivery Handbook*;
- observability and reliability engineering in general — *Software Architecture Handbook* and
  *Solutions Architecture Handbook*; enterprise risk and business continuity governance —
  *Enterprise Architecture Handbook*;
- product manuals, query languages of specific tools and certification syllabi.

## 5. Editorial stance

- **Vendor-neutral.** Products, tools and services appear only as labelled examples; detection logic
  is shown in a neutral notation or in an open format such as Sigma.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision
  trade-off.
- **Deeper, not repeated.** A topic the architecture trilogy or the sibling security books already
  cover is treated here in more depth from the operations perspective first; a linked note then
  points to the section of the other book. A cross-reference never stands alone.
- **Public sources first.** This domain relies mainly on public guidance (NIST, ISO/IEC, MITRE,
  FIRST, ENISA, CISA and national authorities), cited with the edition checked at writing time.
- **Evidence over assertion.** No invented sources, measurements or validation claims; no attack
  instructions beyond what defenders need to understand and detect a technique.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is
in [`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations and readiness | 1–4 | Why detect and respond, how is security operations organized, and how does an organization prepare? |
| II — Telemetry and detection engineering | 5–11 | Which data is collected, and how are attacks detected and hunted across the estate? |
| III — Responding to incidents | 12–17 | How are incidents triaged, investigated, contained, recovered from and managed as crises? |
| IV — Regulation, learning and exercises | 18–20 | How are notifications met, lessons learned and the capability tested? |
| V — AI, measurement and evolution | 21–23 | How does AI change the work, and how is the capability measured and evolved? |

The target, the same as for the other security books, is 6,500–7,500 words per chapter (never under
6,200), 7 H2 sections per chapter (five content sections, a worked example and further reading), 4–5
units per section of 250–330 words each, 6–8 tables of at most five columns and about 15 callouts.
Every unit follows *Definition · Purpose · Why it is needed · What it includes*, with an *Example*
on the reference scenario; every section closes with a *Common Pitfall* and a *Decision &
Trade-off*; every worked example has *Context and constraints · Alternatives considered · Outcome ·
Costs and measures · Failure scenario* and a *Review Checklist*.

Figures are written as structure-only Graphviz sources in `assets/diagrams/src/` and rendered by
the shared renderer that HandbookForge provides once it is released.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the architecture trilogy and of the sibling
security books, unnamed in the books. This book zooms in on operations: the security operations
centre, the stores and distribution centres, the cloud platforms and the customer service assistant.
It inherits the published facts: six important business services with impact tolerances (online
ordering 4 h, store sales 2 h with offline tills, EA 15.6), the generative AI customer service
assistant (EA 22), the cyber recovery vault and minimum viable company of the *Security Architecture
Handbook* (SEC 21), and its eight board risk indicators (SEC 23).

New operations facts are fixed in a canonical table in Appendix A before each chapter uses them.

## 8. Sources

The owner's reference library covers network security monitoring, extended detection and response,
observability and site reliability engineering; most sources for this book are public standards and
guidance (NIST SP 800-61 Rev. 3, ISO/IEC 27035, 27037 and 27043, NIST SP 800-86, MITRE ATT&CK,
D3FEND and Engage, Sigma, OCSF, STIX and TAXII 2.1, FIRST TLP 2.0 and the CSIRT Services Framework,
TIBER-EU) and regulations (NIS2, DORA, GDPR Articles 33 and 34, the AI Act, the Cyber Resilience Act,
SEC Form 8-K Item 1.05). They are recorded per chapter in [`outline.md`](outline.md). Only current
editions are cited, each edition is checked before citation, and every source requires a rights check
before any quotation or figure is reused.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-11 | Scope, indexes and writing order of the three security books approved. | Owner's message in the project thread, 2026-12-11 |
| 2026-12-12 | The implementer merges the brief and outline (Gates 1 and 2) and each chapter, front-matter, back-matter and appendix pull request once its CI is green, without a pilot gate or a separate approval per pull request. The owner reviews the book on `main` and asks for changes. Releases and catalog changes still need the owner's explicit approval. | Owner's choice on a decision card in the project thread, 2026-12-12 ("Sí, fusiona y sigue") |
