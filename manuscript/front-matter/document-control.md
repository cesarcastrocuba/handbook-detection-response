[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Detection and Incident Response Handbook |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.13.0 |
| Status | Released |
| Date | December 2026 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Incident Responder and SOC Lead Roles, Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>–<a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-incidents.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture trilogy — *Enterprise Architecture Handbook*, *Solutions Architecture Handbook* and *Software Architecture Handbook* — and the sibling security books, *Security Architecture Handbook* and *Secure Software Delivery Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least annually, and whenever a referenced standard, framework or regulation publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.4.0 | December 2026 | Figures and sources edition: 30 new figures in the book’s transparent style, at least one in every chapter, such as the uses of threat intelligence (<a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>), risk-based alerting (<a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>), automated identity response (<a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>), rebuild or clean (<a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a>) and payment card compromise handling (<a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>), for 123 figures in all, with figure numbers within each chapter following the new order; Further Reading adds 16 sources, among them the 2025 SIEM and SOAR guidance, *Summiting the Pyramid*, MITRE D3FEND, the EU Blueprint for cyber crisis management, ENISA’s NIS2 technical implementation guidance and books on SOC operations, investigation and memory forensics; <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists the new standards and guides; toolkit 0.44.0: on a phone, the table of contents opens on the left |
| 1.13.0 | December 2026 | New subjects and market examples: <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> adds agentic offensive frameworks, with the frameworks named in public alerts, and published incidents with skills, prompts and tool servers, with the way in and the control that would have stopped each. <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> adds paste-and-run lures (ClickFix) and attacks on the virtualization layer; <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> adds fraudulent remote workers. Chapters <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a>, <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a>, <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> and <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> add dated tables of market examples, each with an explanation: telemetry and response platforms, rule formats, native cloud logs and detection services, and forensic tools. Products are named only in these tables, as examples and not recommendations. The checklists, glossary and references follow. |
| 1.12.0 | December 2026 | On the web, Reference Cards listed right after the Overview in Study this book, with a box on the Overview, a link to each chapter’s card from the study pages, an index and a full-screen button under each card (toolkit 0.51.0) |
| 1.11.0 | December 2026 | Current attacks edition: nine new units on AI agents on endpoints (<a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_6">7.2.6</a>), exploited runtimes and kernel flaws (<a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_4_6">7.4.6</a>), customers’ agents in the traffic (<a href="../chapters/ch10-network-email-application-detection.md#sec_10_4_6">10.4.6</a>), model extraction (<a href="../chapters/ch10-network-email-application-detection.md#sec_10_5_6">10.5.6</a>), systems exposed before the patch (<a href="../chapters/ch15-containment-eradication-recovery.md#sec_15_2_6">15.2.6</a>), fake shops and cloned apps (<a href="../chapters/ch16-incident-playbooks.md#sec_16_2_6">16.2.6</a>), reported cases of attacks run by agents (<a href="../chapters/ch21-detection-response-ai.md#sec_21_1_6">21.1.6</a>), agents that browse (<a href="../chapters/ch21-detection-response-ai.md#sec_21_2_6">21.2.6</a>) and incidents with agents on user devices (<a href="../chapters/ch21-detection-response-ai.md#sec_21_3_6">21.3.6</a>); Sections <a href="../chapters/ch21-detection-response-ai.md#sec_21_1_3">21.1.3</a> and <a href="../chapters/ch21-detection-response-ai.md#sec_21_1_4">21.1.4</a> add the figures of 2026; new sources, checklist items and glossary terms |
| 1.10.0 | December 2026 | Links to the AI trilogy: <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> opens with a paragraph on the three AI handbooks, and its Further Reading lists the sections of the *Enterprise AI Governance Handbook*, the *AI Systems Architecture Handbook* and the *AI Software Engineering Handbook* that develop its subject. |
| 1.9.0 | December 2026 | Reference cards gathered on one Reference Cards page at the end of the book (on the web, under Study this book), no longer inside the Introduction and each chapter, and without the boxes that repeated the chapter’s text (toolkit 0.50.0) |
| 1.8.0 | December 2026 | Learning inside the book: <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>, Answers to the Review Questions (one short answer per review question, each restating the section it cites); a “Practice this chapter” box after each chapter’s Review Questions (with a QR code in the PDF, Word and EPUB editions); a “Study this book” section with an overview, practice by chapter (flashcards, quiz, mind map with its own control bar, guided tour and per-chapter downloads), reading paths by role, a final exam and the book’s flashcards as Anki and CSV downloads. No chapter text changes. |
| 1.7.0 | December 2026 | Reference cards redrawn: every card stands upright in every edition and is followed by its boxes as text (What it is, Key Takeaways and When to Use This Chapter; for the book card, the Objectives and where to start), and a box that does not fit moves whole to the next page; in Word the card is drawn with native shapes and text boxes laid out as in the PDF, so every word can be searched and edited; the book card prints at the full text width (toolkit 0.48.0) |
| 1.6.2 | December 2026 | Corrections: risk numbers follow the OWASP Top 10 for LLM Applications 2026 (<a href="../chapters/ch10-network-email-application-detection.md#sec-ai-application-abuse">10.5</a>); four hours as a store’s offline limit and two hours as the impact tolerance (<a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a>); the hybrid SOC of <a href="../chapters/ch23-evolving-capability.md#sec-evolving-worked-example">Section 23.6</a> agrees with <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">Section 2.6</a>; the shopping assistant answered product questions from launch (<a href="../chapters/ch19-post-incident-learning.md#sec-learning-worked-example">19.6</a>) |
| 1.6.1 | December 2026 | Web reference cards sit on the page colour: the light card no longer draws a white background of its own; PDF and Word are unchanged (toolkit 0.46.0) |
| 1.6.0 | December 2026 | Reference cards: the Introduction opens the book with a card of its parts and chapters, and every chapter has a card after “When to Use This Chapter” (one of nine shapes chosen from what the chapter holds, such as its worked example, review checklist, options compared, main table, sections as steps, levels or the cycle of its Key Takeaway), each quoting the chapter word for word; in the PDF and Word editions each card has a page of its own (toolkit 0.45.0) |
| 1.5.0 | December 2026 | Tables edition: 46 new comparison tables, two per chapter, set side by side the measures, sourcing models, intelligence levels, log sources, response actions, hunt types, forensic order, reporting clocks, exercise methods and AI incidents each chapter describes (tables grow from 138 to 184); toolkit 0.44.1 |
| 1.3.0 | December 2026 | Chapter review edition: every chapter closes with Key Takeaways and five Review Questions, each naming the section that answers it, before Further Reading, which moves one number on; <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> adds *AI Engineering* to its further reading (standard profile 1.2.0, toolkit 0.43.0) |
| 1.2.0 | December 2026 | AI edition: AI risks are covered in the chapters outside <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> where they apply, and the AI frameworks are brought up to date (OWASP Top 10 for LLM Applications 2026 and for Agentic Applications 2026, ETSI EN 304 223 and the preliminary draft of NIST IR 8596) |
| 1.1.0 | December 2026 | Links edition: each worked example links to its worked case on the companion DocForge case site, and the references to the sibling security books link to the section they mean |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>–<a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-incidents.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario of the architecture trilogy |



Section and chapter numbers in this history follow the current numbering, so each reference leads to the content it describes.

<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval; the reviewer must not be the author.

- **Minor corrections** — typographical errors, broken references, formatting — are integrated directly.
- **Substantive changes**, including the maintainer’s own, are published as proposals open for comments and independently reviewed before approval.
- **Contributions** from analysts, detection engineers, incident responders and other practitioners are welcome as proposals with a short rationale and supporting sources. Contributions are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure; a major version changes the structure or the reference scenario. Statements that depend on an external standard, framework or regulation name it and its version, so that they can be rechecked when it changes. Detection and response guidance and regulation move quickly: the text reflects the editions in force in December 2026, including NIST SP 800-61 Revision 3, NIST CSF 2.0, ISO/IEC 27035-1 and -2:2023, ISO/IEC 27037:2012, ISO 22361:2022, MITRE ATT&CK;, STIX and TAXII 2.1, FIRST TLP 2.0, PCI DSS v4.0.1, the NIS2 Directive and Implementing Regulation (EU) 2024/2690, the GDPR, DORA, the Cyber Resilience Act, whose reporting obligations apply from September 2026, and the AI Act; for AI, the OWASP Top 10 for LLM Applications 2026, the OWASP Top 10 for Agentic Applications 2026, ETSI EN 304 223 and the preliminary draft of NIST IR 8596.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0): it may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference, not legal, regulatory, audit, insurance or contractual advice. It describes defensive practice; attack techniques appear only to the level needed to detect, emulate and respond to them. Numeric targets and examples are illustrative. Standards, frameworks and product names cited are the property of their respective owners and appear only as labelled examples. MITRE ATT&CK; and ATLAS are registered trademarks of The MITRE Corporation; ISO and IEC standards are the property of their publishers; PCI DSS is a trademark of PCI Security Standards Council, LLC; OWASP is a registered trademark of the OWASP Foundation.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
