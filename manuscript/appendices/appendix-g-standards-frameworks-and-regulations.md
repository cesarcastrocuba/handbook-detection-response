← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Regulations

This appendix brings together, in one place, the frameworks, standards, specifications and regulations used in the book. Each entry gives the issuer and the edition the book relies on, what the reference is for in detection and response work, and the chapters that use it. Full citations are in the References.

**How to read the catalogue.** The entries are grouped by topic, in the order of the parts of the book. *Frameworks* give a method or a structure for organizing work; *standards* are formal documents from a standards body or an industry council; *specifications* define formats and protocols; *knowledge bases* describe adversary behaviour; *regulations* are law. <a href="appendix-e-regulatory-notification-matrix.md#sec_app_e">Appendix E</a> summarizes the notification obligations of the regulations in more detail.

**Editions.** Editions are those current in December 2026, when this edition of the handbook was written. Knowledge bases such as ATT&CK; are updated several times a year, standards are revised and regulations gain implementing acts and guidance; check the current edition before relying on a specific clause.

<a id="sec_g_1"></a>

## G.1 Incident Management and Security Operations

<a id="tbl-g-1"></a>



Table G.1: Incident management and security operations

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| Incident Response Recommendations (SP 800-61) | NIST, Revision 3 (2025) | Lifecycle aligned with the CSF 2.0 functions | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> |
| Cybersecurity Framework | NIST, CSF 2.0 (2024) | Governance and reporting structure for detect, respond and recover | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> |
| ISO/IEC 27035 | ISO/IEC, Parts 1 and 2 (2023) | Incident management principles, planning and preparation | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> |
| CSIRT Services Framework | FIRST, version 2.1 | Catalogue of services for defining what the SOC provides | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> |
| SOC-CMM | Rob van Os, current version | Capability and maturity self-assessment for security operations | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> |
| SIM3 | Open CSIRT Foundation | Maturity model for incident management teams | <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> |
| Federal incident and vulnerability response playbooks | CISA (2021) | Structure for incident playbooks | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| Guidance on setting up CSIRT and SOC | ENISA (2020) | Organizational options for security operations | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> |



<a id="sec_g_2"></a>

## G.2 Threat Intelligence and Adversary Knowledge

<a id="tbl-g-2"></a>



Table G.2: Threat intelligence and adversary knowledge

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| ATT&CK; | MITRE, current version | Common language for techniques, detection planning and coverage | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a>, <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a> |
| ATLAS | MITRE, current version | Adversary techniques against AI systems | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| Engage | MITRE, current version | Planning deception and adversary engagement | <a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a> |
| STIX and TAXII | OASIS, version 2.1 (2021) | Representing and exchanging threat intelligence | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a> |
| Traffic Light Protocol | FIRST, version 2.0 (2022) | Labelling how widely shared information may travel | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a>, <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">19</a> |
| Diamond Model and kill chain | Caltagirone and others (2013); Hutchins and others (2011) | Structuring intrusion analysis | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a>, <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a> |
| ENISA Threat Landscape | ENISA, annual | Sector-relevant threat trends | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a> |
| Summiting the Pyramid | MITRE Center for Threat-Informed Defense (2023) | Scoring how hard a detection is for an adversary to evade | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a> |



<a id="sec_g_3"></a>

## G.3 Telemetry and Detection Engineering

<a id="tbl-g-3"></a>



Table G.3: Telemetry and detection engineering

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| Log management (SP 800-92) | NIST, 2006; Revision 1 draft (2023) | Planning log collection and management | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> |
| Best practices for event logging and threat detection | Australian Signals Directorate with partners including CISA (2024) | Priority log sources and practices | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> |
| OCSF | Open Cybersecurity Schema Framework project, current version | Normalizing security events across sources | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> |
| Sigma | SigmaHQ, specification version 2.0 (2024) | Vendor-neutral detection rule format | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a> |
| Alerting and Detection Strategy framework | Palantir (2017) | Documenting detections | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a>, <a href="appendix-c-detection-specification-and-coverage.md#sec_app_c">Appendix C</a> |
| Application container security (SP 800-190) | NIST (2017) | Container runtime threats and controls | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a> |
| Kubernetes auditing | Kubernetes project, current documentation | Cluster audit telemetry | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| Digital Identity Guidelines (SP 800-63-4) | NIST (2025) | Authenticator assurance and session management | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a> |
| Shared Signals Framework, CAEP and RISC | OpenID Foundation, current versions | Exchanging session and risk events for identity response | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a> |
| WebAuthn and CTAP | W3C and FIDO Alliance, current versions | Phishing-resistant authentication | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a> |
| Security Guidance | Cloud Security Alliance, version 5 (2024) | Cloud security operations practices | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| CIS Kubernetes Benchmark | Center for Internet Security, current versions | Cluster configuration baselines | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| OWASP Automated Threats, API Security Top 10, Top 10 for LLM Applications | OWASP Foundation (current; 2023; 2026) | Application, API and AI abuse classes | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| OWASP Top 10 for Agentic Applications | OWASP Foundation, 2026 edition (December 2025) | Risks of AI agents that plan, use tools and keep memory | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| Point-to-Point Encryption Standard | PCI Security Standards Council, current version | Reducing card data exposure in stores | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a> |
| Implementing SIEM and SOAR Platforms | ASD’s ACSC, CISA and partners (2025) | Executive and practitioner guidance for SIEM and SOAR | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a>, <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a> |
| D3FEND | MITRE, current | Countermeasure knowledge graph linked to ATT&CK; techniques | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a>, <a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a> |



<a id="sec_g_4"></a>

## G.4 Investigation, Forensics and Recovery

<a id="tbl-g-4"></a>



Table G.4: Investigation, forensics and recovery

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| ISO/IEC 27037, 27041, 27042, 27043 | ISO/IEC (2012, 2015) | Evidence identification, collection, analysis and investigation processes | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> |
| Integrating forensic techniques into incident response (SP 800-86) | NIST (2006) | Forensic process in incident response | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> |
| Mobile device forensics (SP 800-101) | NIST, Revision 1 (2014) | Mobile acquisition and analysis | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> |
| Evidence collection and archiving (RFC 3227) | IETF (2002) | Order of volatility and evidence handling | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> |
| Cloud forensic science challenges (NIST IR 8006) | NIST (2020) | Limits of forensics in cloud environments | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> |
| PCI Forensic Investigator Program Guide | PCI Security Standards Council | Card data compromise investigations | <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| CACAO Security Playbooks | OASIS, version 2.0 (2023) | Machine-readable playbook format | <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a> |
| Guide for cybersecurity event recovery (SP 800-184) | NIST (2016) | Recovery planning and execution | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> |
| ISO 22301 | ISO (2019) | Business continuity management | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> |



<a id="sec_g_5"></a>

## G.5 Crisis, Notification and Learning

<a id="tbl-g-5"></a>



Table G.5: Crisis, notification and learning

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| ISO 22361 | ISO (2022) | Crisis management structures and guidelines | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> |
| NIS2 Directive (EU) 2022/2555 | European Union (2022), with national transpositions | Incident notification for essential and important entities | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a>, <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| Implementing Regulation (EU) 2024/2690 | European Commission (2024) | Significance criteria for certain digital entities | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| GDPR (EU) 2016/679, Articles 33 and 34 | European Union (2016) | Personal data breach notification | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| Guidelines 9/2022 on breach notification | European Data Protection Board, version 2.0 (2023) | Interpreting breach notification | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| Cyber Resilience Act (EU) 2024/2847, Article 14 | European Union (2024) | Reporting exploited vulnerabilities and severe incidents in products | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| DORA (EU) 2022/2554 | European Union (2022) | Major ICT incident reporting and threat-led testing for financial entities | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> |
| AI Act (EU) 2024/1689, Articles 4 and 73 | European Union (2024) | AI literacy and serious incident reporting | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| PCI DSS | PCI Security Standards Council, version 4.0.1 (2024) | Incident response requirements for merchants | <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| SEC cybersecurity disclosure rule | US Securities and Exchange Commission (2023) | Material incident disclosure for registrants | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |
| OFAC ransomware advisory | US Department of the Treasury (updated 2021) | Sanctions risk of ransom payments | <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| CAST Handbook | Leveson (2019) | Systems-based incident analysis | <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">19</a> |
| EU Blueprint for cyber crisis management | Council Recommendation C/2025/3445 (2025) | EU coordination of large-scale cyber crises | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> |
| NIS2 Technical Implementation Guidance | ENISA (2025) | Guidance and evidence examples for the NIS2 implementing regulation | <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> |



<a id="sec_g_6"></a>

## G.6 Exercises, AI, Measurement and Skills

<a id="tbl-g-6"></a>



Table G.6: Exercises, AI, measurement and skills

| Reference | Issuer and edition | Use in detection and response | See |
|:---|:---|:---|:---|
| TIBER-EU | European Central Bank, updated 2025 | Structure for threat-led red teaming | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> |
| CISA Tabletop Exercise Packages | CISA, online | Scenarios for tabletop exercises | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> |
| Atomic Red Team and Adversary Emulation Library | Red Canary; Center for Threat-Informed Defense, current versions (labelled examples) | Test cases for detection validation and emulation | <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> |
| AI Risk Management Framework, Generative AI Profile | NIST (2024) | Risks of generative AI in products and in the SOC | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| Cyber AI Profile (NIST IR 8596) | NIST, preliminary draft (2025) | CSF 2.0 outcomes for AI-enabled defence and thwarting AI-enabled attacks | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| ISO/IEC 42001 | ISO/IEC, 2023 edition | AI management system, including handling of AI incidents | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| ETSI EN 304 223 | ETSI, V2.1.1 (2025) | Baseline security requirements for AI systems, including monitoring of behaviour | <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |
| European Cybersecurity Skills Framework | ENISA (2022) | Role profiles and career paths | <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> |
| NICE Framework (SP 800-181) | NIST, Revision 1 (2020) | Work roles and competencies | <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> |
| Agentic AI: Threats and Mitigations | OWASP GenAI Security Project (2025) | Threats to AI agents and their mitigations | <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
