# Outline — *Detection and Incident Response Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-12 |
| Approval evidence | Owner's choice in the project thread on 2026-12-12; indexes approved on 2026-12-11 |
| Version | 0.1 |
| Date | 2026-12-12 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.1.0` |
| Pilot | None: the owner waived Gate 3 for this book on 2026-12-12 |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway* and ends with a *Worked
Example* (with its *Review Checklist*) and *Further Reading*; those elements are not repeated below.
"EA", "SA" and "SwA" refer to the *Enterprise*, *Solutions* and *Software Architecture Handbooks*;
"SEC" and "SSD" to the *Security Architecture* and *Secure Software Delivery Handbooks*. A ⚠ marks a
topic with a counterpart in the architecture trilogy: this book treats it in more depth first and
then links to that section. A → marks an interface with a sibling security book, named in plain text
until that book has a release the cross-book lock can resolve.

The toolkit groups the reading order into front matter, chapters, appendices and references; the
five parts below are an editorial grouping, presented in the introduction.

## Front matter

- **Document Control**
- **Introduction** — Purpose · Scope · Detection and Response and the Two Trilogies · Audience and
  Prerequisites · How to Use This Handbook · Conventions · Reference Scenario
- **The Incident Responder and SOC Lead Roles** — Responsibilities · Working with Security
  Architecture, Delivery, Legal and Communications (RACI) · Competencies and Career Paths ·
  Anti-Patterns

## Part I — Foundations and Readiness

### Chapter 1 — Detection and Response Foundations ⚠ SA 13.7, EA 15.6

1.1 Why Prevention Is Not Enough · 1.2 The Detection and Response Lifecycle · 1.3 Adversary Models ·
1.4 Security Operations and Reliability Operations · 1.5 Measures of Detection and Response · 1.6
Worked Example — The Retailer's Detection and Response Baseline

*Sources:* NIST SP 800-61 Rev. 3 (2025); NIST CSF 2.0; The Practice of Network Security Monitoring
(Bejtlich); Site Reliability Engineering (Beyer and others).

### Chapter 2 — The Security Operations Operating Model ⚠ SA 14.3, EA 20.3

2.1 Functions and Services · 2.2 Sourcing: In-House, Hybrid and Managed · 2.3 From Tiers to
Engineering-Led Teams · 2.4 Staffing, Shifts and Sustainability · 2.5 Governance and Service Levels
· 2.6 Worked Example — Choosing a Hybrid SOC

*Sources:* FIRST CSIRT Services Framework 2.1; SOC-CMM; Team Topologies; ENISA guidance on CSIRT and
SOC capabilities.

### Chapter 3 — Cyber Threat Intelligence ⚠ EA 15.6

3.1 Intelligence Requirements · 3.2 Sources and Sharing · 3.3 A Threat Profile for Retail · 3.4 From
Intelligence to Detections and Controls · 3.5 Measuring Intelligence Value · 3.6 Worked Example —
Acting on a Report of a POS Malware Campaign

*Sources:* STIX and TAXII 2.1; FIRST TLP 2.0; MITRE ATT&CK; ENISA Threat Landscape;
Intelligence-Driven Incident Response (Roberts and Brown).

### Chapter 4 — Incident Response Readiness ⚠ SA 13.7.1, SA 14.3 · → SEC 21 (cyber resilience)

4.1 Policy and Plan · 4.2 Roles and On-Call · 4.3 Severity and Classification · 4.4 Retainers,
Insurance and Legal Privilege · 4.5 Out-of-Band Communication and Tooling · 4.6 Worked Example —
Writing the Incident Response Plan

*Sources:* NIST SP 800-61 Rev. 3; ISO/IEC 27035-1 and -2:2023; CISA incident response playbooks;
ENISA good practice guidance.

## Part II — Telemetry and Detection Engineering

### Chapter 5 — Security Telemetry Architecture ⚠ SA 14.1, SwA 20.1, EA 13.1

5.1 Log Sources and Coverage · 5.2 Normalization and Schemas · 5.3 Pipelines, Routing and Cost · 5.4
SIEM, Data Lake and Federated Search · 5.5 Retention, Integrity, Audit Trails and Legal Hold · 5.6
Worked Example — Halving Ingest Cost Without Losing Coverage

*Sources:* OCSF; NIST SP 800-92 and its revision in progress; CISA logging guidance; Observability
Engineering (Majors, Fong-Jones and Miranda).

### Chapter 6 — Detection Engineering ⚠ SA 15.5, SwA 20.4

6.1 The Detection Lifecycle · 6.2 Detection as Code · 6.3 Testing and Validating Detections · 6.4
Coverage Mapping · 6.5 Alert Quality and Tuning · 6.6 Worked Example — A Detection Backlog Driven by
Threat Profile

*Sources:* Sigma specification; MITRE ATT&CK detection strategies; Palantir Alerting and Detection
Strategy framework; Practical Threat Detection Engineering (Roy and others).

### Chapter 7 — Endpoint and Workload Detection ⚠ SA 14.1 · → SEC 13 (platform security), SSD 18.5

7.1 Endpoint Detection and Response Architecture · 7.2 Behavioural Detections · 7.3 Store and
Point-of-Sale Endpoints · 7.4 Linux and Container Runtime · 7.5 Extended Detection and Correlation ·
7.6 Worked Example — Detecting Memory Scraping on Tills

*Sources:* MITRE ATT&CK Enterprise; vendor-neutral EDR architecture guidance; PCI SSC guidance on
POS security; Falco documentation as labelled example.

### Chapter 8 — Identity Threat Detection and Response ⚠ SA 13.2 · → SEC 6.5 (identity attack surface), SEC 9

8.1 Identity Attack Techniques · 8.2 Directory and Identity Provider Telemetry · 8.3 Session and
Token Abuse · 8.4 Automated Identity Response · 8.5 Abuse of Non-Human Identities · 8.6 Worked
Example — An Adversary-in-the-Middle Phishing Attack on Store Managers

*Sources:* MITRE ATT&CK credential access and lateral movement tactics; CISA and NSA identity
guidance; OpenID Shared Signals Framework (CAEP, RISC).

### Chapter 9 — Cloud and SaaS Detection ⚠ SA 14.1, SwA 20.1 · → SEC 12 (cloud security)

9.1 Control-Plane Telemetry · 9.2 Detecting Cloud Attack Paths · 9.3 Kubernetes Audit and Runtime ·
9.4 SaaS Detection · 9.5 Response Permissions Across Clouds · 9.6 Worked Example — A Leaked Access
Key in a Public Repository

*Sources:* MITRE ATT&CK Cloud and Containers matrices; CIS Kubernetes Benchmark; cloud provider
logging documentation as labelled examples; CSA guidance.

### Chapter 10 — Network, Email and Application Detection ⚠ SA 14.1 · → SEC 11, SEC 17

10.1 Network Security Monitoring · 10.2 DNS and Egress Analytics · 10.3 Email and Business Email
Compromise · 10.4 Application, API and Fraud Detection · 10.5 Abuse of AI Applications · 10.6 Worked
Example — Credential Stuffing Against Customer Accounts

*Sources:* The Practice of Network Security Monitoring; OWASP Automated Threats to Web Applications;
M3AAWG and CISA BEC guidance; OWASP Top 10 for LLM Applications 2025.

### Chapter 11 — Threat Hunting and Deception ⚠ EA 13.1

11.1 Hypothesis-Driven Hunting · 11.2 Data and Tools for Hunting · 11.3 Turning Hunts into
Detections · 11.4 Deception and Canaries · 11.5 Hunting Programme Measures · 11.6 Worked Example —
Hunting for Persistence in the Acquired Estate

*Sources:* MITRE Engage; ThreatHunter Playbook and SANS hunting papers as labelled examples.

## Part III — Responding to Incidents

### Chapter 12 — Triage, Investigation and Case Management ⚠ SA 12.4, SA 14.3, SwA 20.4

12.1 Alert Triage · 12.2 Investigation Methods and Timelines · 12.3 Case Management · 12.4 Scoping
an Incident · 12.5 AI Assistance in Investigation · 12.6 Worked Example — From One Alert to a Scoped
Incident

*Sources:* NIST SP 800-61 Rev. 3; ISO/IEC 27035-2:2023; Incident Response and Computer Forensics
(Luttgens, Pepe and Mandia).

### Chapter 13 — Automation and Orchestration ⚠ SA 14.3

13.1 Orchestration Architecture · 13.2 Automating Enrichment and Response · 13.3 Human-in-the-Loop
and Safety · 13.4 Agentic Automation · 13.5 Testing Playbooks · 13.6 Worked Example — Automating
Phishing Response

*Sources:* OASIS CACAO Security Playbooks 2.0; NIST SP 800-61 Rev. 3; research on human-in-the-loop
automation cited at writing time.

### Chapter 14 — Digital Forensics ⚠ SA 14.3 · → SSD 21.5

14.1 Forensic Readiness · 14.2 Evidence Handling and Chain of Custody · 14.3 Endpoint, Memory and
Cloud Forensics · 14.4 Mobile and Point-of-Sale Forensics · 14.5 Reporting for Legal and Regulatory
Use · 14.6 Worked Example — Preserving Evidence in a Cloud Breach

*Sources:* ISO/IEC 27037:2012, 27041, 27042 and 27043; NIST SP 800-86; NIST SP 800-101 Rev. 1; PCI
Forensic Investigator programme guide.

### Chapter 15 — Containment, Eradication and Recovery ⚠ EA 15.6.3, SA 12.4 · → SEC 21 (cyber recovery)

15.1 Containment Strategies · 15.2 Eradication and Rebuild · 15.3 Recovering Identity Systems · 15.4
Restoring Services Safely · 15.5 Verifying Recovery · 15.6 Worked Example — Restoring Click and
Collect from the Recovery Vault

*Sources:* NIST SP 800-61 Rev. 3; NIST SP 800-184; published
directory forest recovery guidance as labelled examples; ISO
22301:2019.

### Chapter 16 — Incident Playbooks ⚠ EA 15.6.5, SA 14.3 · → SSD 21.5

16.1 Ransomware and Extortion · 16.2 Business Email Compromise and Payment Fraud · 16.3 Payment Card
Data Compromise · 16.4 Insider Threat · 16.5 Supplier and Supply Chain Incidents · 16.6 Worked
Example — A Compromised Dependency in the Storefront

*Sources:* CISA #StopRansomware guide; FBI and IC3 BEC guidance; PCI DSS 4.0.1 Requirement 12.10;
CERT Insider Threat guide; NIST SP 800-161 Rev. 1.

### Chapter 17 — Crisis Management and Communication ⚠ EA 15.6, SA 14.3

17.1 Crisis Structures · 17.2 Executive Decisions Under Pressure · 17.3 Customer, Staff and Media
Communication · 17.4 Law Enforcement and Authorities · 17.5 Coordination with Business Continuity ·
17.6 Worked Example — Seventy-Two Hours of a Ransomware Crisis

*Sources:* ISO 22361:2022; ISO 22301:2019; national cyber crisis guidance cited at writing time.

## Part IV — Regulation, Learning and Exercises

### Chapter 18 — Regulatory Notification and Reporting ⚠ EA 15.5.5, SA 13.7.3 · → SEC 22.2, SSD 21.4

18.1 The Notification Map · 18.2 Assessing Significance and Materiality · 18.3 Evidence and Records
· 18.4 Cross-Border Incidents · 18.5 Notifying Customers and Partners · 18.6 Worked Example — One
Incident, Five Notification Clocks

*Sources:* NIS2 (Directive (EU) 2022/2555) and its implementing regulation; DORA (Regulation (EU)
2022/2554) incident reporting RTS; GDPR Articles 33 and 34; CRA Article 14; SEC Form 8-K Item 1.05;
AI Act Article 73.

### Chapter 19 — Post-Incident Learning ⚠ SA 14.5, SwA 25.2

19.1 Blameless Reviews for Security Incidents · 19.2 Causes and Contributing Factors · 19.3 Tracking
Improvements · 19.4 Sharing Lessons · 19.5 Learning from Near Misses · 19.6 Worked Example — The
Review of the Assistant Prompt-Injection Incident

*Sources:* Etsy and Google SRE postmortem guidance; Behind Human Error (Woods and others); NIST SP
800-61 Rev. 3 lessons learned.

### Chapter 20 — Exercises and Adversary Emulation ⚠ EA 15.6.4, SA 19.6 · → SEC 21.5

20.1 Tabletop Exercises · 20.2 Purple Teaming · 20.3 Breach and Attack Simulation · 20.4 Red Teaming
and Threat-Led Testing · 20.5 The Exercise Programme · 20.6 Worked Example — A Purple-Team Week on
the Payment Path

*Sources:* TIBER-EU framework (2025 update); DORA TLPT RTS; MITRE ATT&CK Evaluations method; CISA
tabletop exercise packages.

## Part V — AI, Measurement and Evolution

### Chapter 21 — Detection and Response in the Age of AI ⚠ EA 22.3, SA 19.5 · → SEC 20, SSD 10

21.1 Attacks Using AI · 21.2 Monitoring AI Applications and Agents · 21.3 Incidents Involving AI
Systems · 21.4 AI in the SOC · 21.5 Governing AI in Response · 21.6 Worked Example — A Deepfake Call
to the Finance Team

*Sources:* MITRE ATLAS; OWASP Top 10 for LLM Applications 2025; AI Act Article 73 and serious
incident guidance; NIST AI 600-1.

### Chapter 22 — Measuring Detection and Response ⚠ EA 15.5

22.1 Time, Coverage and Quality Measures · 22.2 Maturity Models · 22.3 Reporting to Executives ·
22.4 Cost and Value · 22.5 Benchmarking · 22.6 Worked Example — A One-Page SOC Scorecard

*Sources:* SOC-CMM; FIRST CSIRT maturity (SIM3); NIST CSF 2.0 profiles; MITRE ATT&CK coverage
methods.

### Chapter 23 — Evolving the Detection and Response Capability ⚠ EA 20.3, SwA 25.2

23.1 Roadmaps · 23.2 Consolidating Platforms · 23.3 Skills and Careers · 23.4 Joining Security and
Reliability Operations · 23.5 Emerging Directions · 23.6 Worked Example — Moving from a Managed SOC
to a Hybrid Model

*Sources:* NICE Framework (NIST SP 800-181 Rev. 1); ENISA European Cybersecurity Skills Framework;
Site Reliability Engineering; SOC-CMM.

## Back matter

- **Conclusions** — principles of detection and response
- **References** — deduplicated sources by part

## Appendices

| Appendix | Content |
| --- | --- |
| A. Worked Incidents | Six complete incidents with timeline, decisions and lessons; canonical operations facts table |
| B. Playbook and Runbook Templates | Response plan, playbook, runbook, incident report, post-incident review |
| C. Detection Specification and Coverage | Detection schema, ATT&CK coverage template, data sources by technique |
| D. Readiness and Post-Incident Checklists | Readiness, response, closure and forensics |
| E. Regulatory Notification Matrix | Deadlines, recipients and content by regulation and jurisdiction |
| F. Decision Catalog | Generated from the Decision & Trade-off callouts |
| G. Standards, Frameworks and Regulations | Edition, issuer, use and chapter |
| H. Glossary | About 150 terms |

