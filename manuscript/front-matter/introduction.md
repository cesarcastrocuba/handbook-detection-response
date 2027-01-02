← [Document Control](document-control.md) · [Contents](../../README.md) · [The Incident Responder and SOC Lead Roles](incident-responder-soc-lead-roles.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for detecting attacks and responding to incidents: from the operating model, threat intelligence and readiness that prepare an organization, through the telemetry and detection engineering that let it see an adversary, the triage, investigation, forensics, containment and recovery that end an incident, to the crisis management, regulatory notification, learning, exercises and measurement that make the next incident smaller. It explains what each practice means, why it matters, which options and trade-offs exist, and how to recognize whether it works. It is written to be consulted while setting up a security operations function, writing a detection, preparing a playbook, handling an incident at three in the morning or answering a regulator, rather than read once from cover to cover.

Most organizations do not lack security alerts. They lack a detection and response system in which alerts mean something: telemetry that is collected, parsed and searchable where it matters, detections written for the adversaries they actually face and tested against them, analysts who have time to think, playbooks that the people on call have practised, and evidence that shows how quickly threats are found and stopped. Without that system, security operations grows one tool, one rule pack and one incident at a time, and simple questions go unanswered: would we notice an adversary on our payment path, who can isolate a store at night, which authority must we notify within 24 hours, or how long would recovery take if our identity provider were compromised. This handbook gives security operations and incident response teams the practices to answer those questions and to change the answers when they are wrong.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help a security operations lead, incident responder, detection engineer or security leader responsible for detection and response:

<div class="rc2-list-group">

1.  Set up and run a detection and response function with a clear operating model, threat-informed priorities and practised readiness.
2.  Build the telemetry architecture and detection engineering practice that let the organization see the techniques its adversaries use, across endpoints, identities, cloud, SaaS, networks, email and applications.
3.  Hunt for what detections miss and use deception to catch adversaries early.
4.  Triage, investigate, automate, preserve evidence, contain, eradicate and recover from incidents, with playbooks for the incident types that matter most.
5.  Manage crises, communicate and notify authorities and affected people on time and consistently.
6.  Learn from incidents and exercises, adopt AI safely, measure the capability and evolve it over time.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Security operations operating models, sourcing and service levels; cyber threat intelligence and threat profiles; incident response policy, plans, roles, severity, retainers and out-of-band communication. Security telemetry architecture, data tiers and schemas; detection engineering as code, testing and coverage; endpoint, workload, identity, cloud, SaaS, network, email and application detection. Threat hunting and deception. Triage, investigation and case management; automation and orchestration, including agentic automation; digital forensics across endpoints, memory, cloud, mobile and point-of-sale systems; containment, eradication and recovery, including identity recovery and recovery from isolated environments; playbooks for ransomware, business email compromise, payment card compromise, insider threat and supplier incidents. Crisis management and communication; regulatory notification under <span data-source="eu-directive-2022-2555">NIS2</span>, <span data-source="eu-regulation-2016-679">GDPR</span>, the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, <span data-source="eu-regulation-2022-2554">DORA</span> and the <span data-source="eu-regulation-2024-1689">AI Act</span>; post-incident learning; tabletop exercises, purple teaming, breach and attack simulation and red teaming; detection and response for and with AI; measurement and benchmarking; roadmaps, platforms, skills and the joining of security and reliability operations.

**Out of scope.** The design of the organization’s security architecture — identity, network, cloud, data, cryptography and resilience controls — which the *Security Architecture Handbook* covers. The secure development and delivery of software, including product security incident response for shipped products, which the *Secure Software Delivery Handbook* covers. Enterprise portfolio management, the design documents of one solution and the internal structure of one system, which the architecture trilogy covers. Product-specific configuration, offensive tradecraft, certification syllabi, and legal, insurance or audit advice: regulations are described so that responders can recognize their consequences, not interpret them.

<a id="B_sec_detection_and_response__2fa781ee03"></a>

## Detection and Response and the Two Trilogies

This handbook is the third book of a security trilogy that follows an architecture trilogy. The *Enterprise Architecture Handbook* decides which capabilities and technologies the organization needs. The *Solutions Architecture Handbook* designs one solution across several systems. The *Software Architecture Handbook* gives one system its internal structure. Each touches detection and response — the security operations of [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3), the incident and regulatory guidance of [Section 13.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7) and the resilience design of [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) — enough to place it in the architecture but not to practise it. This handbook practises it.

The two sibling security books precede this one. The *Security Architecture Handbook* designs the controls: which identities, boundaries, keys, logs and recovery capabilities the organization needs and why. The *Secure Software Delivery Handbook* builds and ships software that implements those controls and secures the delivery system. This book operates the result under attack: it detects what the controls did not prevent and responds when they fail. It defines the interfaces with both — the telemetry and recovery capabilities that architecture must provide, the context and product incidents that delivery hands to operations — and links to them rather than repeating them.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the security trilogy

|  | Security architecture | Secure software delivery | Detection and incident response (this book) |
|:---|:---|:---|:---|
| Question | Which controls are needed, where do they sit and why? | How is software built and shipped so that it implements them? | How is an attack detected, contained and recovered from? |
| Time horizon | Months to years | Commits, releases and iterations | Minutes to weeks |
| Typical artefacts | Trust boundary models, control mappings, exceptions, roadmaps | Threat models per change, pipeline policies, test results, SBOMs, provenance, advisories | Detection rules, playbooks, incident records, post-incident reviews |
| Primary readers | Security, enterprise and solutions architects | Engineers, product security and platform teams | Security operations and incident responders |



The security trilogy is ordered by stage, not by level. The architecture and AI trilogies descend from the enterprise to the code, one level per book; the security books follow the life of a control instead: it is designed, then built and delivered, then operated while it is detected against and responded to. This book covers the third stage, from the telemetry a system produces to the recovery after an incident; the *Security Architecture Handbook* spans all three levels of architecture.

Where a topic appears in the architecture trilogy, this handbook treats it in more depth, from the operations perspective first, and then points to the section of the companion book that covers it at enterprise, solution or system level. Where a topic belongs to a sibling security book, this handbook describes what operations needs from it and names the sibling book that continues. A cross-reference never stands in for an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are security operations leads, incident responders and incident commanders, detection engineers, threat hunters and intelligence analysts. Security analysts use the handbook to triage and investigate; IT, cloud and site reliability engineers to take part in response; chief information security officers and security managers to sponsor, staff and measure the function; legal, privacy, communications and business continuity professionals to play their part in incidents and crises; and risk, compliance and audit professionals to assess the capability.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| SOC lead or security operations manager | Operating model, service levels, measurement and evolution | The Incident Responder and SOC Lead Roles; Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> and <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> |
| Incident responder or incident commander | Readiness, investigation, containment, recovery and crisis | Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>, <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a> and <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a>–<a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> |
| Security analyst | Triage, investigation and playbooks | Chapters <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a>, <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a> and <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| Detection engineer | Telemetry, detection as code, testing and coverage | Part II |
| Threat hunter or intelligence analyst | Threat profiles, hunting and deception | Chapters <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a> and <a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a> |
| CISO or security manager | Sourcing, budget, executive reporting and roadmap | Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> and <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> |
| Legal, privacy or communications professional | Notification, crisis communication and evidence | Chapters <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> and <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>; <a href="../appendices/appendix-e-regulatory-notification-matrix.md#sec_app_e">Appendix E</a> |
| Risk, compliance or audit professional | Readiness, exercises, notification and measures | Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>, <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> and <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a>; <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> |



Readers are assumed to know the basics of networks, operating systems, identity, cloud and common attack techniques, and to be able to consult the security chapters of the architecture trilogy. No specific vendor, cloud provider or industry is assumed; where a framework or product is named, it is a labelled example. Specialized concepts are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations and readiness | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>–<a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> | What is detection and response, how is the function organized, which threats does it face, and how is it ready? |
| II — Telemetry and detection engineering | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a>–<a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a> | How does the organization collect what it needs and detect and hunt adversaries across its estate? |
| III — Responding to incidents | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a>–<a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> | How are incidents triaged, investigated, automated, evidenced, contained, recovered and managed as crises? |
| IV — Regulation, learning and exercises | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>–<a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> | How are authorities notified, lessons learned and capabilities tested? |
| V — AI, measurement and evolution | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a>–<a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> | How does AI change the work, how is the capability measured, and how does it evolve? |



- **The Incident Responder and SOC Lead Roles** describes how the two leading roles work and how they relate to architecture, delivery, legal, communications and the business.
- **Part I (Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>–<a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>)** covers detection and response foundations, the security operations operating model, cyber threat intelligence and incident response readiness.
- **Part II (Chapters <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a>–<a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a>)** covers security telemetry architecture, detection engineering, endpoint and workload detection, identity threat detection, cloud and SaaS detection, network, email and application detection, and threat hunting and deception.
- **Part III (Chapters <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a>–<a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a>)** covers triage, investigation and case management, automation and orchestration, digital forensics, containment, eradication and recovery, incident playbooks, and crisis management and communication.
- **Part IV (Chapters <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>–<a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a>)** covers regulatory notification and reporting, post-incident learning, and exercises and adversary emulation.
- **Part V (Chapters <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a>–<a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a>)** covers detection and response in the age of AI, measuring detection and response, and evolving the capability.
- **Conclusions** draw the cross-cutting principles together. **Appendices** provide the worked incidents and the canonical facts of the reference scenario, playbook and runbook templates, a detection specification and coverage template, readiness and post-incident checklists, a regulatory notification matrix, a decision catalog, the standards, frameworks and regulations cited, the glossary, and the answers to the review questions. **References** list the sources cited and recommended for further reading.

Every chapter follows the same anatomy: when to use it, a key takeaway, sections made of units that answer what a practice is, what it is for, what it includes and why it is needed, an example from the reference scenario for each section, a common pitfall, a decision and trade-off table, a worked example with its alternatives, costs and a failure scenario, a review checklist, a chapter review and further reading. The chapter review lists the key takeaways and asks five review questions; each question names the section that answers it. Each concept is explained in one primary location and referenced elsewhere.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows are ordered by the handbook’s reading sequence.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what detection and response is and assess where you stand | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> |
| Choose between in-house, hybrid and managed operations | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> |
| Build a threat profile and turn intelligence into detections | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> |
| Write the incident response plan, roles and severity scale | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> |
| Decide which logs to collect, where to keep them and for how long | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> |
| Write, test and retire detections as code | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> |
| Detect attacks on endpoints, servers, tills and containers | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> |
| Detect identity attacks such as session theft and MFA fatigue | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> |
| Detect attacks on cloud accounts and SaaS applications | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> |
| Detect attacks on networks, email and applications | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a> |
| Run threat hunts or deploy honeytokens | <a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> |
| Triage alerts, investigate and run cases | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> |
| Automate enrichment and response safely | <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> |
| Preserve evidence and work with forensic investigators | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> |
| Contain, eradicate and recover, including identity systems | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> |
| Respond to ransomware, payment fraud, card compromise, insiders or suppliers | <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a> |
| Run a crisis team and communicate | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> |
| Decide whom to notify, by when and with what | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> |
| Run a blameless post-incident review | <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> |
| Plan tabletops, purple teams and red teams | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> |
| Defend against AI-enabled attacks and use AI in the SOC | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> |
| Build a scorecard and report to executives | <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> |
| Plan the next years of the capability | <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">Chapter 23</a> |
| Check readiness or close an incident | <a href="../appendices/appendix-d-readiness-and-post-incident-checklists.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Numbers, frameworks and products.** All numeric targets are illustrative and must be calibrated to each organization’s size, sector, threats and constraints. Frameworks, standards, tools and products are named as labelled examples; the handbook does not endorse any vendor.

**Standards and regulation.** Standards are cited with the edition checked when the text was written. Regulations are cited to show their consequences for detection and response, with the version in force at that time. Readers should confirm current requirements with their legal and compliance functions.

**Attack techniques.** Attacks are described at the level needed to detect, emulate and respond to them, usually by reference to <span data-source="mitre-attack">MITRE ATT&CK;</span> techniques. The handbook contains no exploit instructions.

**Severity.** Examples use the four-level severity scale described in <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, shared with site reliability engineering: level 1 is the most severe.

**Cross-references.** References such as “<a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">Section 6.2</a>” or “<a href="../chapters/ch06-detection-engineering.md#tbl-6-1">Table 6.1</a>” point within this handbook and, in the digital editions, are links to that place. References to the architecture trilogy name the companion book and link to the exact section in its published edition. References to the sibling security books name the book and the topic it continues.

**Sources.** Each chapter’s further reading lists the sources it draws on, including public standards, frameworks and guidance from bodies such as NIST, ISO, MITRE, FIRST, CISA, ENISA, OASIS and the European Data Protection Board.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All the handbooks of both trilogies use the same organization, so that examples describe it at different levels and from different perspectives. This handbook uses the fictitious, mid-size omnichannel retailer of the architecture trilogy and focuses on its security operations and incident response. Its assumptions are fixed:

- The retailer sells through about 180 own stores, a web shop and a mobile app with about 7.2 million customer accounts (4.6 million loyalty members), and replenishes its stores from distribution centres. Card data is encrypted at the terminal in its own stores and tokenized at the payment provider. During the period the book describes, it acquires a regional competitor with 40 stores, which move to its store template in waves; it then has about 220 stores.
- It is an important entity under <span data-source="eu-directive-2022-2555">NIS2</span>, as provider of an online marketplace, a controller of customer and employee personal data under the <span data-source="eu-regulation-2016-679">GDPR</span>, and a manufacturer of products with digital elements under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> through its own-brand smart kitchen scales and loyalty app.
- Its estate spans a primary cloud with 42 accounts, a second cloud provider for analytics, managed Kubernetes, a remaining on-premises data centre, a collaboration suite and other major SaaS applications behind a central identity provider, store servers, tills and payment terminals, and distribution centre systems.
- At the baseline, nine analysts work business hours, a managed security service provider covers nights by email, the SIEM ingests about 600 GB a day, 92 percent of about 4,200 daily alerts are false positives, and the median time to contain a significant incident is four days.
- Over the period the book describes, the function becomes a hybrid model of 14 internal staff — detection and response operations, detection engineering and a telemetry platform team — with an MDR provider covering nights under pre-authorized containment, a retainer for forensics and surge, and a rota of six incident commanders shared with site reliability engineering.

The facts published by the *Enterprise Architecture Handbook*, the *Security Architecture Handbook* and the *Secure Software Delivery Handbook* are inherited: the crown jewels, the minimum viable company and its recovery vault, the phishing-resistant authentication of most workforce sign-ins, and the delivery platform of the checkout. Each chapter of this book adds facts of its own, such as the number of detections retired, the time taken to contain an incident at a distribution centre or the deadline met for an early warning. Numbers in examples illustrate the reasoning and are not benchmarks. <a href="../appendices/appendix-a-worked-incidents.md#sec_app_a">Appendix A</a> assembles the worked incidents into one consistent case and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Incident Responder and SOC Lead Roles](incident-responder-soc-lead-roles.md) →
