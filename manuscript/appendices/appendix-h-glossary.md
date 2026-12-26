← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

The glossary is **<a href="#tbl-h-1">Table H.1</a>**. Terms are listed alphabetically; the last column points to the section that defines or discusses each term. Terms that belong to the enterprise, solution or system level, such as capability, value stream, solution building block or bounded context, are defined in the glossaries of the *Enterprise Architecture Handbook* (<a href="#sec_app_h">Appendix H</a>), the *Solutions Architecture Handbook* (Appendix K) and the *Software Architecture Handbook*. Terms of security architecture and secure software delivery are defined in the sibling security books.

Where a framework, standard or regulation is named, the definition gives its role in this book, not a full summary; the edition used is listed in <a href="appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> and the References.

<a id="tbl-h-1"></a>



Table H.1: Glossary of terms and acronyms

| Term | Meaning | Defined in |
|:---|:---|:---|
| Acquired estate | The systems, accounts and sites of an acquired company before they are brought onto the acquirer’s standards, a recurring blind spot for detection and response. | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunting-worked-example">11.6</a> |
| Acquirer (card) | The bank that processes card payments for a merchant and must be notified of a suspected card data compromise. | <a href="../chapters/ch16-incident-playbooks.md#sec_16_3_3">16.3.3</a> |
| Adversary emulation | Executing an adversary’s documented techniques, in sequence and with intent, to test whether defences prevent, detect and respond to them. | <a href="../chapters/ch06-detection-engineering.md#sec_6_3_2">6.3.2</a> |
| Adversary-in-the-middle (AiTM) phishing | Phishing that proxies a real sign-in page to steal the session token issued after multi-factor authentication. | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-worked-example">8.6</a> |
| Agentic offensive framework | Software that connects a language model to attack tools and lets agents plan, run and adjust the steps of an intrusion. | <a href="../chapters/ch21-detection-response-ai.md#sec_21_1_7">21.1.7</a> |
| Alert | A notification raised by a detection that something may require analyst attention. | <a href="../chapters/ch06-detection-engineering.md#sec_6_5_1">6.5.1</a> |
| Alert fatigue | Loss of attention and accuracy among analysts exposed to a high volume of low-value alerts. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_4_4">1.4.4</a> |
| Allow list (detection) | A maintained list of known-good entities excluded from a detection, with an owner and an expiry. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_2_4">10.2.4</a> |
| Anomaly detection | Detection of deviations from a learned baseline of normal behaviour, rather than of a known pattern. | <a href="../chapters/ch06-detection-engineering.md#sec_6_1_3">6.1.3</a> |
| ATLAS | MITRE’s knowledge base of adversary techniques against AI systems. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_5_1">10.5.1</a> |
| ATT&CK; | MITRE’s knowledge base of adversary tactics and techniques, used to describe threats, plan detections and measure coverage. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_3_3">1.3.3</a> |
| Attack surface | The set of exposed systems, identities and interfaces through which an attacker can act. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec_5_1_4">5.1.4</a> |
| Autonomy level | The degree to which an automated playbook may act on its own, from enrichment to autonomous containment. | <a href="../chapters/ch13-automation-orchestration.md#sec_13_3_5">13.3.5</a> |
| Backlog (detection) | The prioritized list of detections to build or improve, fed by the threat profile, incidents, hunts and exercises. | <a href="../chapters/ch06-detection-engineering.md#sec_6_1_2">6.1.2</a> |
| Baseline (behaviour) | The normal pattern of an entity’s activity against which anomalies are measured. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a> |
| Beaconing | Regular outbound connections from implanted malware to its command-and-control infrastructure. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-worked-example">5.6</a> |
| Blameless review | A review that examines how the system made an action reasonable at the time, rather than who is at fault. | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Bot management | Detection and mitigation of automated traffic, such as credential stuffing and scraping, at the web edge. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_4_1">10.4.1</a> |
| Breach and attack simulation (BAS) | Automated, repeated execution of safe attack simulations to check that controls and detections keep working. | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-breach-attack-simulation">20.3</a> |
| Business email compromise (BEC) | Fraud in which an attacker uses or imitates a business email account to have money or data sent to them. | <a href="../chapters/ch10-network-email-application-detection.md#sec-email-bec">10.3</a> |
| Call-back | Verification of a request by calling the requester on a number already on record, not one given in the request. | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-worked-example">8.6</a> |
| Canary (deployment) | A release to a small share of traffic first, whose signals can stop the rollout. | <a href="../chapters/ch06-detection-engineering.md#sec_6_7">6.7</a> |
| Canary token | A decoy credential, file or record that raises an alert when used. | <a href="../chapters/ch08-identity-threat-detection.md#sec_8_5_4">8.5.4</a> |
| Case | The record of an investigation in case management, holding the alerts, evidence, decisions and actions. | <a href="../chapters/ch12-triage-investigation-case-management.md#sec_12_3_2">12.3.2</a> |
| Case management | The system and practice of recording, assigning and tracking investigations and incidents. | <a href="../chapters/ch12-triage-investigation-case-management.md#sec_12_3_1">12.3.1</a> |
| Chain of custody | The record of who collected, held and transferred an item of evidence, and when. | <a href="../chapters/ch14-digital-forensics.md#sec_14_2_4">14.2.4</a> |
| Clean room (recovery) | An isolated environment in which systems are rebuilt and verified before they return to production. | <a href="../chapters/ch15-containment-eradication-recovery.md#sec_15_3_5">15.3.5</a> |
| ClickFix | A paste-and-run lure: a web page that persuades the user to copy a command and run it in the Run dialog or a terminal. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_7">7.2.7</a> |
| Containment | Actions that stop an incident from spreading or causing further harm while keeping evidence and business options. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_5_2">9.5.2</a> |
| Content security policy (CSP) | A browser mechanism that restricts the scripts and connections a page may use; its violation reports are a detection signal. | <a href="../chapters/ch16-incident-playbooks.md#sec_16_3_5">16.3.5</a> |
| Contributing factor | A condition that made an incident possible or worse, identified in a review instead of a single root cause. | <a href="../chapters/ch19-post-incident-learning.md#sec-causes-contributing-factors">19.2</a> |
| Coverage (detection) | The share of relevant techniques or scenarios for which a validated detection exists. | <a href="../chapters/ch06-detection-engineering.md#sec_6_4_3">6.4.3</a> |
| Credential stuffing | Automated sign-in attempts with credentials leaked from other services. | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-worked-example">10.6</a> |
| Crisis management team | The executive team that manages the business consequences of a severe incident, separate from technical response. | <a href="../chapters/ch17-crisis-management-communication.md#sec_17_1_2">17.1.2</a> |
| Crown jewel | An asset whose compromise would cause the greatest harm to the organization. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_5_2">1.5.2</a> |
| CSIRT | Computer security incident response team: a team that responds to incidents; also a national body that receives notifications under NIS2. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_1_2">2.1.2</a> |
| Cyber Resilience Act (CRA) | EU Regulation 2024/2847, which requires manufacturers to report actively exploited vulnerabilities and severe incidents in products with digital elements. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_1_1">18.1.1</a> |
| Cyber threat intelligence (CTI) | Analysed information about adversaries, their intent, capability and techniques, produced to support decisions. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_1_1">2.1.1</a> |
| Data lake (security) | Low-cost storage of security telemetry for long retention, hunting and investigation, queried less often than the SIEM. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-platforms">5.4</a> |
| Deception | Planting decoys, such as honeytokens or fake systems, that legitimate users never touch, so that any use signals an intruder. | <a href="../chapters/ch11-threat-hunting-deception.md#sec_11_4_1">11.4.1</a> |
| Decision paper | A short, pre-drafted brief for a recurring crisis decision, listing options, criteria and owners. | <a href="../chapters/ch17-crisis-management-communication.md#sec_17_2_5">17.2.5</a> |
| Deconfliction | Checking whether observed activity is an authorized test before treating it as an attack. | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec_20_5_3">20.5.3</a> |
| Deepfake | Synthetic audio, video or images that impersonate a real person. | <a href="../chapters/ch21-detection-response-ai.md#sec_21_1_2">21.1.2</a> |
| Detection as code | Managing detections as versioned, reviewed, tested and automatically deployed code. | <a href="../chapters/ch06-detection-engineering.md#sec_6_2_1">6.2.1</a> |
| Detection engineering | The discipline of designing, building, testing, deploying and maintaining detections as a product. | <a href="../chapters/ch11-threat-hunting-deception.md#sec_11_3_5">11.3.5</a> |
| Detection specification | The documented design of a detection: purpose, technique, data, logic, triage, response and tests. | <a href="../chapters/ch06-detection-engineering.md#sec_6_1_4">6.1.4</a> |
| Diamond model | An intrusion analysis model relating adversary, capability, infrastructure and victim. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_3_3">3.3.3</a> |
| Digital forensics | The identification, preservation, collection, analysis and reporting of digital evidence. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_5_3">9.5.3</a> |
| DMARC | Domain-based Message Authentication, Reporting and Conformance: an email standard that lets a domain owner publish how to treat spoofed mail. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_3_1">10.3.1</a> |
| DORA | EU Regulation 2022/2554 on digital operational resilience for financial entities; not applicable to the reference retailer. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_1_1">18.1.1</a> |
| Dwell time | The time from an intruder’s first access to their discovery. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_1_5">1.1.5</a> |
| Early warning (NIS2) | The first notification of a significant incident to the CSIRT or authority, due within 24 hours of awareness. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_1_4">3.1.4</a> |
| ECSF | European Cybersecurity Skills Framework: ENISA’s profiles of cybersecurity roles, used for role mapping and career paths. | <a href="../chapters/ch23-evolving-capability.md#sec_23_7">23.7</a> |
| EDR | Endpoint detection and response: agent-based telemetry, detection and response actions on endpoints and servers. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-edr-architecture">7.1</a> |
| Egress control | Restricting and monitoring outbound connections from systems to approved destinations. | <a href="../chapters/ch10-network-email-application-detection.md#sec-dns-egress-analytics">10.2</a> |
| Enrichment | Adding context, such as asset owner, user role or threat intelligence, to an alert or event. | <a href="../chapters/ch12-triage-investigation-case-management.md#sec_12_1_3">12.1.3</a> |
| Eradication | Removing the adversary’s access, persistence and tools from the environment. | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">15.2</a> |
| Escalation | Passing an alert or incident to a higher level of expertise or authority. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_2_3">9.2.3</a> |
| Evidence register | The list of evidence items in an investigation, with their source, hash, location and custody. | <a href="../chapters/ch14-digital-forensics.md#sec_14_2_5">14.2.5</a> |
| Exercise | A planned activity, such as a tabletop or simulation, that tests people, plans and tools against a scenario. | <a href="../chapters/ch19-post-incident-learning.md#sec_19_5_3">19.5.3</a> |
| Exfiltration | Unauthorized transfer of data out of the organization. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_2_5">9.2.5</a> |
| Fact sheet of record | The single, versioned statement of established facts about an incident that all notifications and statements cite. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_3_1">18.3.1</a> |
| Fake shop | A site that imitates a brand or invents one to collect payments or data without delivering. | <a href="../chapters/ch16-incident-playbooks.md#sec_16_2_6">16.2.6</a> |
| False clearance | An automated or human verdict that closes a malicious alert as benign. | <a href="../chapters/ch13-automation-orchestration.md#sec_13_4_5">13.4.5</a> |
| False positive | An alert raised on benign activity. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a> |
| Flow logs | Records of network connections, without content, used to reconstruct communication in investigation. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_1_1">9.1.1</a> |
| Gift card fraud | Abuse of gift card issuance, balance checks or refunds to extract value, a retail business abuse pattern. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_3_1">3.3.1</a> |
| Hash (evidence) | A cryptographic digest recorded at collection to show that evidence has not changed. | <a href="../chapters/ch14-digital-forensics.md#sec_14_2_3">14.2.3</a> |
| Honeytoken | A decoy credential, key or record whose use raises an alert. | <a href="../chapters/ch11-threat-hunting-deception.md#sec_11_4_2">11.4.2</a> |
| Hot, warm and cold storage | Tiers of telemetry storage trading query speed against cost and retention. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_5_3">4.5.3</a> |
| Hunt hypothesis | A testable statement that a specific adversary behaviour may be present, which a threat hunt sets out to confirm or refute. | <a href="../chapters/ch11-threat-hunting-deception.md#sec_11_1_2">11.1.2</a> |
| Hybrid SOC | A security operations model that combines an in-house team with a managed provider for some hours or services. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_2_4">2.2.4</a> |
| Hypervisor | The software layer that runs virtual machines; its compromise exposes every machine on the host. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_4_7">7.4.7</a> |
| Identity threat detection and response (ITDR) | Detection and response focused on attacks against identity systems, sessions and credentials. | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-worked-example">8.6</a> |
| IMDS | Instance metadata service: the cloud endpoint that provides credentials to workloads, a common target of server-side request forgery. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_2_1">9.2.1</a> |
| Immutable storage | Storage in which objects cannot be changed or deleted until a retention period ends. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec_5_5_2">5.5.2</a> |
| Impossible travel | Sign-ins from locations too far apart for the time between them, a signal of credential misuse. | <a href="../chapters/ch08-identity-threat-detection.md#sec_8_2_4">8.2.4</a> |
| Incident | An event that actually or potentially jeopardizes the confidentiality, integrity or availability of systems or data and requires response. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_4_3">1.4.3</a> |
| Incident commander | The person who leads the response to an incident, coordinating work and decisions rather than doing the technical analysis. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_2_1">4.2.1</a> |
| Incident report | The written account of an incident’s facts, impact, response and lessons. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_1_1">18.1.1</a> |
| Incident response plan | The document that sets out roles, severity levels, escalation, authority and communication for responding to incidents. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_1_2">4.1.2</a> |
| Indicator of compromise (IOC) | An observable artefact, such as a hash, domain or address, associated with malicious activity. | <a href="../chapters/ch16-incident-playbooks.md#sec_16_3_1">16.3.1</a> |
| Indirect prompt injection | Instructions planted in content that an AI system retrieves, which the model then follows. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_5_3">10.5.3</a> |
| Insider threat | Harm caused, deliberately or negligently, by a person with legitimate access. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_3_5">1.3.5</a> |
| Intelligence requirement | A question that decision-makers need intelligence to answer; priority intelligence requirements guide collection. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-requirements">3.1</a> |
| Isolation (host) | Cutting a host’s network connections, except to the response tooling, to stop an intrusion while keeping evidence. | <a href="../chapters/ch15-containment-eradication-recovery.md#sec_15_1_2">15.1.2</a> |
| Jump server | A hardened host through which administrators reach managed systems. | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-worked-example">17.6</a> |
| Just-in-time (JIT) elevation | Granting privileged access only when needed, for a limited time, with approval and logging. | <a href="../chapters/ch09-cloud-saas-detection.md#sec_9_2_3">9.2.3</a> |
| Kill chain | A model of an intrusion as a sequence of stages, used to place detections at several points. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_3_2">1.3.2</a> |
| Kill switch (AI feature) | A tested means of disabling an AI feature, or one of its capabilities, quickly during an incident. | <a href="../chapters/ch13-automation-orchestration.md#sec_13_3_3">13.3.3</a> |
| Laptop farm | A place where helpers keep company laptops issued to fraudulent remote workers, who control them remotely. | <a href="../chapters/ch08-identity-threat-detection.md#sec_8_1_6">8.1.6</a> |
| Lateral movement | Moving from one compromised system or account to others. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_4">7.2.4</a> |
| Legal hold | An instruction to preserve data relevant to a legal matter, suspending normal deletion. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-retention-integrity">5.5</a> |
| Lessons learned | Findings from an incident or exercise that are turned into owned, tracked actions. | <a href="../chapters/ch19-post-incident-learning.md#sec-sharing-lessons">19.4</a> |
| Living off the land | Using legitimate tools and features already present in the environment to avoid detection. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_1">7.2.1</a> |
| Log source | A system or service that produces telemetry ingested by the security platform. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage">5.1</a> |
| Managed detection and response (MDR) | A service in which a provider monitors, investigates and responds to threats on the customer’s tools or its own. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_2_3">2.2.3</a> |
| Mean time to contain | The average time from detection to containment; percentiles by severity are more informative. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_4_5">1.4.5</a> |
| Memory acquisition | Capturing the contents of a system’s memory for forensic analysis before shutdown or isolation changes it. | <a href="../chapters/ch14-digital-forensics.md#sec_14_3_2">14.3.2</a> |
| Memory scraping | Malware that reads payment card data from the memory of point-of-sale processes. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_3_4">7.3.4</a> |
| MFA fatigue | Repeated multi-factor push requests sent until a user approves one. | <a href="../chapters/ch17-crisis-management-communication.md#sec_17_2_4">17.2.4</a> |
| Minimum viable company | The smallest set of systems and data needed to keep the business operating, restored first after a destructive attack. | <a href="../chapters/ch17-crisis-management-communication.md#sec_17_5_3">17.5.3</a> |
| Model extraction | Reconstructing the abilities or decision rules of a model from its answers, often by training another model on them. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_5_6">10.5.6</a> |
| MSSP | Managed security service provider: a provider that operates security monitoring and devices for customers. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_2_2">2.2.2</a> |
| NDR | Network detection and response: detection based on network traffic and flow analysis. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization">5.2</a> |
| Near miss | An event that could have become an incident but did not, recorded for learning. | <a href="../chapters/ch19-post-incident-learning.md#sec-near-misses">19.5</a> |
| NIS2 | EU Directive 2022/2555 on a high common level of cybersecurity, including incident notification for essential and important entities. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_2_1">18.2.1</a> |
| Normalization | Mapping events from different sources to a common schema so that detections and queries work across them. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization">5.2</a> |
| Notification clock | A legal or contractual deadline for notifying an authority, partner or person, starting from a defined trigger. | <a href="../chapters/ch18-regulatory-notification.md#sec_18_1_3">18.1.3</a> |
| OCSF | Open Cybersecurity Schema Framework: an open schema for normalizing security events. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization">5.2</a> |
| On-call | A rota of people who can be paged to respond outside normal hours. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_4_3">2.4.3</a> |
| Out-of-band communication | Communication channels independent of the possibly compromised corporate systems, prepared for incidents. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_5_1">4.5.1</a> |
| Packet capture | Recording full network packets for analysis; costly, so usually targeted. | <a href="../chapters/ch10-network-email-application-detection.md#sec_10_1_2">10.1.2</a> |
| Paging | Alerting a person on call by a channel that demands acknowledgement, such as phone or a paging application. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_4_3">2.4.3</a> |
| Parsing | Extracting fields from raw events so that they can be searched and used by detections. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec_5_2_1">5.2.1</a> |
| Payment card industry forensic investigator (PFI) | An investigator approved by the PCI Security Standards Council to investigate payment card compromises. | <a href="../chapters/ch14-digital-forensics.md#sec_14_7">14.7</a> |
| Persistence | Mechanisms an adversary uses to keep access across reboots and credential changes. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_3">7.2.3</a> |
| Phishing-resistant authentication | Authentication, such as FIDO2 passkeys, that cannot be relayed by a phishing site. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_1_5">1.1.5</a> |
| Playbook | A documented response to a class of incident, setting out decisions, roles and steps. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_1_3">4.1.3</a> |
| Point of sale (POS) | The till and its supporting systems in a store. | <a href="../chapters/ch14-digital-forensics.md#sec_14_4_3">14.4.3</a> |
| Post-incident review | A structured, blameless analysis of an incident to understand contributing factors and agree actions. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_2_5">1.2.5</a> |
| Precision (detection) | The share of a detection’s alerts that are true positives. | <a href="../chapters/ch06-detection-engineering.md#sec_6_5_1">6.5.1</a> |
| Preservation | Protecting evidence from change or loss, for example by snapshot, legal hold or retention lock. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_5_4">4.5.4</a> |
| Purple team | Red and blue teams working together, technique by technique, to improve detection and response. | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-purple-teaming">20.2</a> |
| Pyramid of pain | A model ranking indicators by how costly it is for an adversary to change them, from hashes to techniques. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_3_4">1.3.4</a> |
| Ransomware | Malware or an operation that encrypts or steals data to extort payment. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_5">7.2.5</a> |
| Readiness (forensic) | Preparation that ensures the evidence needed for an investigation will exist and can be collected. | <a href="../chapters/ch14-digital-forensics.md#sec_14_1_1">14.1.1</a> |
| Recovery | Restoring systems and services to normal, verified operation after an incident. | <a href="../chapters/ch08-identity-threat-detection.md#sec_8_1_5">8.1.5</a> |
| Recovery vault | An isolated, immutable store of backups that an attacker in the production environment cannot alter or delete. | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-recovery-worked-example">15.6</a> |
| Red team | An authorized team that emulates a real adversary end to end, usually without the defenders’ knowledge. | <a href="../chapters/ch19-post-incident-learning.md#sec_19_5_3">19.5.3</a> |
| Retainer (incident response) | A contract with an external incident response provider for guaranteed response times and pre-paid hours. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_4_1">4.4.1</a> |
| Retention | How long telemetry or evidence is kept, by tier and source. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_4_5">2.4.5</a> |
| Root cause | A misleading single-cause framing of an incident; reviews look for contributing factors instead. | <a href="../chapters/ch15-containment-eradication-recovery.md#sec_15_2_5">15.2.5</a> |
| Runbook | Step-by-step technical instructions for one task, such as isolating a host, used within playbooks. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_1_3">4.1.3</a> |
| Scorecard | A short set of measures, with targets and narrative, reported to executives on detection and response. | <a href="../chapters/ch22-measuring-detection-response.md#sec_22_3_2">22.3.2</a> |
| Sector sharing community | A trusted group of organizations in one sector that share threat information, such as an ISAC. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_2_5">3.2.5</a> |
| Security data pipeline | The components that collect, filter, transform and route telemetry to its destinations. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-pipelines">5.3</a> |
| Service account | A non-human account used by an application or automation, often over-privileged and rarely monitored. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_2_3">2.2.3</a> |
| Service level (SOC) | A committed target for security operations, such as time to triage critical alerts. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_5_2">2.5.2</a> |
| Session token theft | Stealing an authenticated session cookie or token to bypass sign-in and multi-factor authentication. | <a href="../chapters/ch08-identity-threat-detection.md#sec-session-token-abuse">8.3</a> |
| Severity | The level assigned to an incident from its impact and urgency, which sets who is involved and how fast. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_3_1">4.3.1</a> |
| Shared Signals Framework | OpenID specifications for exchanging security events, such as session revocation, between identity providers and applications. | <a href="../chapters/ch08-identity-threat-detection.md#sec_8_3_5">8.3.5</a> |
| SIEM | Security information and event management: the platform that collects, correlates and alerts on security telemetry. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-platforms">5.4</a> |
| Sigma | An open, vendor-neutral format for writing detection rules over log data. | <a href="../chapters/ch06-detection-engineering.md#sec_6_2_2">6.2.2</a> |
| Snapshot | A point-in-time copy of a disk or volume, used to preserve cloud workload evidence. | <a href="../chapters/ch04-incident-response-readiness.md#sec_4_5_3">4.5.3</a> |
| SOAR | Security orchestration, automation and response: tooling that runs playbooks across security and IT systems. | <a href="../chapters/ch13-automation-orchestration.md#sec_13_1_1">13.1.1</a> |
| SOC | Security operations centre: the function that monitors, detects, investigates and responds to security events. | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-functions-services">2.1</a> |
| SOC-CMM | A capability and maturity model for security operations centres, used for self-assessment. | <a href="../chapters/ch02-security-operations-operating-model.md#sec_2_1_2">2.1.2</a> |
| Software bill of materials (SBOM) | A list of the components in a piece of software, used during incidents to find what is affected. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_4_5">7.4.5</a> |
| SSRF | Server-side request forgery: making a server send requests to destinations the attacker chooses, such as a metadata service. | <a href="../chapters/ch14-digital-forensics.md#sec-forensics-worked-example">14.6</a> |
| STIX and TAXII | OASIS standards for representing threat intelligence (STIX) and exchanging it (TAXII). | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_2_4">3.2.4</a> |
| Supply chain compromise | An attack through a supplier, service provider or software dependency. | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-supplier">16.5</a> |
| Synthetic event | A known, harmless event generated on purpose to check that telemetry flows and detections fire. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a> |
| Tabletop exercise | A discussion-based exercise in which participants talk through their response to a scenario. | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-tabletop-exercises">20.1</a> |
| Takedown | The removal of a fraudulent site, app, advertisement or account by the party that hosts or sells it. | <a href="../chapters/ch16-incident-playbooks.md#sec_16_2_6">16.2.6</a> |
| Telemetry | Logs, events and other signals that systems produce and that detection and investigation use. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_4_2">1.4.2</a> |
| Threat hunting | A proactive, hypothesis-driven search for adversary activity that detections have not found. | <a href="../chapters/ch11-threat-hunting-deception.md#sec_11_1_1">11.1.1</a> |
| Threat profile | The organization’s prioritized set of relevant adversaries, threat classes and techniques. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile">3.3</a> |
| TIBER-EU | The European framework for threat-intelligence-based ethical red teaming. | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-red-teaming">20.4</a> |
| Timeline | The ordered reconstruction of events in an incident, from first access to recovery. | <a href="../chapters/ch12-triage-investigation-case-management.md#sec_12_2_2">12.2.2</a> |
| TLP | Traffic Light Protocol: FIRST’s labels for how widely shared information may be passed on. | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec_3_2_4">3.2.4</a> |
| Tokenization | Replacing payment card numbers with tokens so that systems outside the payment provider never hold card data. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_1_5">1.1.5</a> |
| Triage | The first assessment of an alert to decide whether it is benign, needs investigation or is an incident. | <a href="../chapters/ch12-triage-investigation-case-management.md#sec_12_1_1">12.1.1</a> |
| True positive | An alert raised on activity that is actually malicious or matches the detection’s intent. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec_1_5_3">1.5.3</a> |
| Tuning | Adjusting a detection’s logic, thresholds or exclusions to improve its precision without losing recall. | <a href="../chapters/ch06-detection-engineering.md#sec_6_5_2">6.5.2</a> |
| UEBA | User and entity behaviour analytics: detection based on baselines of user and entity behaviour. | <a href="../chapters/ch05-security-telemetry-architecture.md#sec_5_4_1">5.4.1</a> |
| Use case (detection) | A described scenario that a detection or group of detections addresses. | <a href="../chapters/ch06-detection-engineering.md#sec_6_4_2">6.4.2</a> |
| Validation (detection) | Testing that a detection fires on the behaviour it targets, for example by emulation. | <a href="../chapters/ch06-detection-engineering.md#sec_6_3_3">6.3.3</a> |
| Web shell | A script planted on a web server that gives an attacker remote command execution. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec_7_2_3">7.2.3</a> |
| Worked example | The end-of-chapter account of the reference retailer applying the chapter’s practices, including what went wrong. | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a> |
| XDR | Extended detection and response: a platform that combines telemetry and response across endpoint, identity, email, cloud and network. | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-xdr-correlation">7.5</a> |

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
