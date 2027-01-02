← [Appendix C — Detection Specification and Coverage](appendix-c-detection-specification-and-coverage.md) · [Contents](../../README.md) · [Appendix E — Regulatory Notification Matrix](appendix-e-regulatory-notification-matrix.md) →

<a id="sec_app_d"></a>

# Appendix D — Readiness and Post-Incident Checklists

This appendix turns the review criteria of the book into checklists that a SOC lead, an incident commander, a detection engineer or an assessor can apply. D.1 to <a href="#sec_d_4">D.4</a> are cross-cutting checklists for the four moments that recur throughout the book: readiness before an incident, the response itself, closure and recovery, and forensic work. D.5 collects the review checklists from the end of each chapter, which assess a practice rather than a moment.

**How to use the checklists.** Apply the readiness checklist once a year, after a significant change to the estate such as an acquisition, and before an exercise, so that the exercise tests what is believed to be ready. Use the response and forensic checklists during incidents as prompts for the incident commander and the technical lead, not as forms to fill in while the incident runs; the scribe records which items were done and when. Apply the closure checklist before an incident is closed. Apply the practice checklists once a year as part of the capability review (<a href="../chapters/ch22-measuring-detection-response.md#sec-maturity-models">Section 22.2</a>). Record each item as met with evidence, not met with a remediation, accepted with a recorded decision, or not applicable with the reason. An item answered “met” without evidence is not met, and evidence that covers only part of the estate is partial: several failure scenarios in this book, from the acquired asset list to the out-of-band tenant, were scope gaps that a “met” answer had hidden.

<a id="sec_d_1"></a>

## D.1 Readiness Checklist

These items check that the organization can detect and respond to a serious incident before one happens (Chapters <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a>, <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>, 5 and 14).

<a id="tbl-d-1"></a>



Table D.1: Readiness checklist

| Item | Evidence | Section |
|:---|:---|:---|
| A short incident response policy gives authority, and a plan of a few pages sets roles and severity | Approved policy and plan, review date | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |
| The severity scale is shared with reliability operations and includes regulatory thresholds | Scale; reliability runbook referencing it | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| A named incident commander is on call at all times, with trained deputies | Rota; training records | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a> |
| Containment actions are pre-authorized by asset class for on-shift analysts and the night provider | Containment authority table | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| Paging reaches the on-call incident commander and is tested monthly, including from the provider | Paging test results | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a> |
| An out-of-band workspace exists with its own identity, hardware keys and a tested sign-in | Quarterly sign-in test | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">4.5</a> |
| Break-glass accounts are sealed, stored at two sites and alert on use | Safe log; alert test | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">4.5</a> |
| A retainer with response times, pre-paid hours and a named contact is in place and on the insurer’s panel | Contract; contact test | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Counsel, insurer, law enforcement and authority contacts are listed per country and verified yearly | Contact list with verification date | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-law-enforcement">17.4</a> |
| Telemetry for crown jewels is parsed, searchable and validated, with daily synthetic events | Coverage report; synthetic event results | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage">5.1</a>, <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a> |
| Retention meets investigation needs: hot, lake and archive tiers per source | Retention table | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-retention-integrity">5.5</a> |
| Responders have read-only investigation and containment roles in every cloud account and SaaS | Role assignments; monthly drill | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-response-permissions">9.5</a> |
| A forensic account or store with retention locks exists per provider, with collection scripts | Account configuration; script tests | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-readiness">14.1</a> |
| Memory and disk collection works on every server class, including legacy and store systems | Collection test per class | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-readiness">14.1</a> |
| Asset inventory includes acquired and unmanaged estates, reconciled with network and identity data | Reconciliation report | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunting-worked-example">11.6</a> |
| Playbooks exist for the top threat classes and have been exercised within a year | Playbook list; exercise records | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-tabletop-exercises">20.1</a> |
| The recovery vault restores minimum viable company systems within their targets, rehearsed after upgrades | Restore test results | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-restoring-services">15.4</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-worked-example">17.6</a> |
| Notification triggers, recipients and templates are mapped for every applicable regime | Notification map | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| Communication templates are approved and contain no statements that facts may contradict | Template review | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-communication">17.3</a> |



<a id="sec_d_2"></a>

## D.2 Response Checklist

These prompts help the incident commander and the technical lead keep the essentials in view during an incident (Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a>, <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> and <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a>).

<a id="tbl-d-2"></a>



Table D.2: Response checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The incident is declared, with severity, category and attributes, and the declaration time recorded | Case record | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| Roles are assigned: incident commander, technical lead, scribe, communications, legal | Case record | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a> |
| Communication moves to the out-of-band channel if identity or collaboration systems may be compromised | Channel log | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">4.5</a> |
| Initial evidence is preserved before containment changes it, or the decision not to is recorded | Evidence register | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| The scope is assessed across hosts, accounts, cloud, SaaS, suppliers and data, by technique as well as indicator | Scope record | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-scoping-incident">12.4</a> |
| Containment is coordinated, not piecemeal, unless harm requires immediate action | Decision log | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-worked-example">12.6</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| Identity containment covers sessions, refresh tokens, keys and service principals, not only passwords | Revocation verification | <a href="../chapters/ch08-identity-threat-detection.md#sec-automated-identity-response">8.4</a> |
| Business owners are consulted before containment of revenue-critical systems | Decision log | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| The crisis team is convened when the trigger is met | Crisis log | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-structures">17.1</a> |
| A fact sheet of record is versioned and every statement and notification cites its version | Fact sheet versions | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-records">18.3</a> |
| Notification clocks are started at awareness and tracked with deadlines | Notification tracker | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| The retainer, insurer and counsel are engaged as the plan requires | Contact log | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Responder hours and handovers are managed; nobody works beyond the agreed limit | Rota | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-staffing">2.4</a> |
| Decisions are logged with who took them, when and on what information | Decision log | <a href="../chapters/ch17-crisis-management-communication.md#sec-executive-decisions">17.2</a> |



<a id="sec_d_3"></a>

## D.3 Closure and Recovery Checklist

These items check that an incident is really over before it is closed (Chapters <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> and <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">19</a>).

<a id="tbl-d-3"></a>



Table D.3: Closure and recovery checklist

| Item | Evidence | Section |
|:---|:---|:---|
| All known access paths are removed: accounts, keys, tools, persistence, entry vulnerability | Eradication record | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">15.2</a> |
| A sweep for persistence across the estate, by technique, found nothing further | Sweep results | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">15.2</a> |
| Restored systems were rebuilt from trusted sources and verified before reconnection | Rebuild and verification records | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-restoring-services">15.4</a> |
| Queues, replays and integrations were drained and dry-run before services reconnected | Recovery runbook record | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-recovery-worked-example">15.6</a> |
| Heightened monitoring runs for the agreed period, with hunts at one week and one month for L1 and L2 | Monitoring and hunt records | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-verifying-recovery">15.5</a> |
| Detections for the techniques used exist or are in the backlog | Detection backlog items | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| All notifications, including final reports, are complete | Notification tracker | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| The incident report is written, with open questions stated | Report | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |
| A post-incident review is scheduled or held, with a facilitator | Review record | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Actions have owners, due dates and verification methods, in owners’ backlogs | Action tracker | <a href="../chapters/ch19-post-incident-learning.md#sec-tracking-improvements">19.3</a> |
| Evidence retention and legal hold are set for the case | Evidence register | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a>, <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-retention-integrity">5.5</a> |
| Time measures are recorded with the definitions of the measure register | Measures | <a href="../chapters/ch22-measuring-detection-response.md#sec-time-coverage-quality">22.1</a> |



<a id="sec_d_4"></a>

## D.4 Forensics Checklist

These items check that evidence is collected, handled and reported so that it can support decisions, notifications and, if needed, legal proceedings (<a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a>).

<a id="tbl-d-4"></a>



Table D.4: Forensics checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Collection follows the order of volatility: memory and live state before disks and logs | Collection log | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Every item is hashed at collection and the hash verified on each transfer | Evidence register | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Chain of custody records who held each item, when and why | Custody records | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Evidence is stored in a retention-locked store reached through out-of-band accounts | Store configuration | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-readiness">14.1</a>, <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Cloud instances are protected from termination and snapshotted before isolation or rebuild | Preservation script log | <a href="../chapters/ch14-digital-forensics.md#sec-endpoint-memory-cloud-forensics">14.3</a> |
| SaaS and identity logs are exported before their retention expires | Export records | <a href="../chapters/ch14-digital-forensics.md#sec-endpoint-memory-cloud-forensics">14.3</a> |
| Payment card environments follow the PFI process and the acquirer’s notice requirements | PFI engagement; acquirer notice | <a href="../chapters/ch14-digital-forensics.md#sec-mobile-pos-forensics">14.4</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-card-data">16.3</a> |
| Employee devices and personal data are handled within the legal and works council framework | Legal approval | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-readiness">14.1</a> |
| Analysis notes separate observed fact from interpretation, with sources | Analysis notes | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |
| The report states methods, tools and limitations, and is reviewed by a second analyst | Report; QA record | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |
| Privileged material is marked and handled as counsel directs | Privilege marking | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a>, <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |



<a id="sec_d_5"></a>

## D.5 Practice Checklists by Chapter

The following checklists repeat the review checklist at the end of each chapter, for use in capability reviews.

<a id="sec_d_5_1"></a>

### D.5.1 Chapter 1: Detection and Response Foundations

- □ Detection and response are funded and planned as a capability that assumes prevention will fail.
- □ Priority risk scenarios define where detection and response must be strongest.
- □ The lifecycle, aligned with <span data-source="nist-sp-800-61r3">NIST SP 800-61</span> Rev. 3 or ISO/IEC 27035, has owners for every activity.
- □ Preparation — telemetry, access, authority, retainers, exercises — is assessed before tooling purchases.
- □ Detection priorities are based on how attackers operate, mapped to <span data-source="mitre-attack">ATT&CK;</span> and to business abuse patterns.
- □ Most detection engineering effort targets behaviour rather than easily changed indicators.
- □ Security and reliability incidents share one declaration process, severity scale and timeline.
- □ On-call arrangements for security responders are sustainable and measured.
- □ Time measures are reported as percentiles by severity, with source of discovery for each incident.
- □ Coverage is measured as parsed, searchable and validated telemetry and detections, not connections.

<a id="sec_d_5_2"></a>

### D.5.2 Chapter 2: The Security Operations Operating Model

- □ A service catalogue lists each security operations service with its owner, customers, hours and service levels.
- □ The constituency and the authority to act in each part of it are written down and approved.
- □ Each service has a deliberate sourcing decision: in-house, provider or both.
- □ Provider contracts define pre-authorized actions by asset class, data access, content ownership and exit.
- □ Teams that triage alerts have the authority and time to change the detections that produce them.
- □ Team types and interaction modes are explicit for operations, platform, engineering and specialists.
- □ Staffing accounts for round-the-clock coverage, training, absence and protected improvement time.
- □ On-call for responders is sustainable, shared with reliability tooling and reviewed after each call-out.
- □ One set of service levels, paired with quality measures, applies to internal teams and providers.
- □ Night-time escalation is tested regularly and exercised jointly with providers.

<a id="sec_d_5_3"></a>

### D.5.3 Chapter 3: Cyber Threat Intelligence

- □ A short list of priority intelligence requirements has named owners and a review date.
- □ Each stakeholder group has an agreed intelligence product, format and channel.
- □ Internal sources — incidents, fraud cases, blocked attacks — are analysed together as intelligence.
- □ External feeds are evaluated against requirements and measured for true and false positives.
- □ The organization shares as well as receives intelligence, under a policy approved by legal and <span data-source="tlp-2-0">TLP 2.0</span> labels.
- □ Every indicator has a source, a confidence and an expiry.
- □ A threat profile of adversary classes and priority techniques is mapped to risk scenarios and crown jewels.
- □ Actionable intelligence is routed to a detection request, hunt, control change or vulnerability alert.
- □ Automatic blocking excludes shared infrastructure and the organization’s own dependencies.
- □ Intelligence value is reported as impact and timeliness, not volume.

<a id="sec_d_5_4"></a>

### D.5.4 Chapter 4: Incident Response Readiness

- □ A short incident response policy, approved at executive level, delegates authority for declaration and containment.
- □ The plan is short, uses checklists and decision tables, and is available out of band and on paper.
- □ Playbooks exist for the priority scenarios, and runbooks for common containment tasks.
- □ The plan is integrated with business continuity, impact tolerances and crisis management.
- □ A rota of trained incident commanders, with secondaries, covers every hour.
- □ Roles beyond security — legal, privacy, communications, HR, business owners — are named with deputies.
- □ One severity scale is shared with reliability operations and includes notification threshold checks.
- □ Retainer, insurer and counsel are aligned, and the engagement sequence is written and tested.
- □ Out-of-band communication and emergency access are independent of corporate identity and tested quarterly.
- □ Evidence collection before containment is defined per system class, and the scribe keeps a decision log.

<a id="sec_d_5_5"></a>

### D.5.5 Chapter 5: Security Telemetry Architecture

- □ Telemetry requirements are derived from priority techniques, crown jewels and investigation questions.
- □ Identity, cloud control plane and application security events are collected, not only network and endpoint data.
- □ Coverage is measured as parsed, searchable and validated, with daily synthetic events per source type.
- □ Telemetry needs are checked before new SaaS services and suppliers are adopted.
- □ A common schema is applied consistently, with parsers in version control and tested.
- □ A shared pipeline routes data by value to SIEM, data lake and archive tiers.
- □ Every detection declares its data sources, and routing changes are checked against them.
- □ Source silence and volume drops raise alerts.
- □ Retention reflects investigation needs, legal obligations and privacy, with legal hold tested in every tier.
- □ Critical telemetry is stored outside the reach of production administrators, with immutable retention.

<a id="sec_d_5_6"></a>

### D.5.6 Chapter 6: Detection Engineering

- □ One backlog holds all detection requirements, prioritized by the threat profile and scenarios.
- □ Every detection has an owner and ADS-style documentation including blind spots and response.
- □ Detections live in version control, with peer review and automated deployment; console edits are reverted.
- □ Exclusions are narrow, justified, reviewed and given an expiry date.
- □ New detections run in monitoring mode or against historical data before alerting.
- □ Coverage is claimed only after end-to-end validation by emulation, and re-validated continuously.
- □ Coverage is mapped to priority techniques, scenarios and business abuse patterns with quality levels.
- □ Alert dispositions distinguish true, benign true and false positives, and precision is measured per detection.
- □ Weak signals feed risk-based alerting rather than individual alerts.
- □ Alert volume is managed as a capacity budget, with analysts and engineers reviewing noisy detections weekly.

<a id="sec_d_5_7"></a>

### D.5.7 Chapter 7: Endpoint and Workload Detection

- □ EDR coverage is measured against independent inventories by device class, including servers, cloud and stores.
- □ Sensor health is monitored per device, including reduced functionality modes and tamper attempts.
- □ Remote response actions are restricted by role and match the pre-authorized actions of each party.
- □ Custom behavioural detections cover execution, credential access, persistence, lateral movement and ransomware precursors.
- □ High-confidence precursor detections trigger automatic containment with documented exceptions.
- □ Store devices have tailored controls: certified sensors, allow-listing or network monitoring.
- □ Tills without <span data-source="pci-p2pe">P2PE</span> are identified, with detections for memory access and unexpected connections until migration.
- □ Linux hosts and containers have security sensors in standard images, and Kubernetes audit logs are collected.
- □ Runtime detections use expected behaviour supplied by delivery teams, and findings flow back to them.
- □ Signals are correlated across endpoint, identity, email and cloud, and response playbooks act across domains in the right order.
- □ Agents on endpoints have a baseline, and an agent started by a package manager or install script raises an alert.
- □ Commands run from the Run dialog or a terminal with download tools, and scripts started by the Windows shell, raise an alert.
- □ Logs of virtualization management servers and hypervisors reach the SIEM, with detections for remote shell, group changes and mass power-off.

<a id="sec_d_5_8"></a>

### D.5.8 Chapter 8: Identity Threat Detection and Response

- □ Accounts still using phishable authentication are known and prioritized for detection.
- □ Interactive, non-interactive and service principal sign-ins are collected and enriched with network owner type.
- □ Changes to privileged roles, federation, conditional access and application credentials alert in near real time.
- □ Help desk resets and method registrations are correlated with identity events and tickets.
- □ Token replay and anomalous session behaviour, including mailbox rules, are detected.
- □ Token protection, compliant device requirements or continuous access evaluation limit stolen tokens’ value.
- □ Identity response playbooks remove every foothold in order and verify that sessions have ended.
- □ Automated identity response has rate limits, exclusions for break-glass accounts and approval for privileged users.
- □ Every privileged non-human identity has an owner, a documented purpose and a behavioural baseline.
- □ Leaked secrets are revoked immediately and their recent use investigated.
- □ New joiners’ first weeks are watched for remote-control tools, anonymizing networks and forwarded laptops.

<a id="sec_d_5_9"></a>

### D.5.9 Chapter 9: Cloud and SaaS Detection

- □ Control plane logs from every account and provider flow to a protected log archive and the security data platforms.
- □ Attempts to disable or alter cloud logging are prevented where possible and alerted always.
- □ Data access logging is enabled for all stores holding personal, payment or restricted data, in every provider.
- □ Detections cover each stage of the cloud attack path, from credential use to exfiltration and resource abuse.
- □ High-impact actions with no legitimate use are blocked by organization policies.
- □ Workload identities are narrow, and their use outside expected operations is detected.
- □ Runtime, cluster audit and cloud events are correlated through Kubernetes-to-cloud entity resolution.
- □ Audit logs from SaaS platforms holding sensitive data, including integration activity, are collected and used.
- □ Investigation, containment and forensic roles exist in every account, provider and major SaaS platform.
- □ A parity report shows telemetry, detection and response gaps across providers, and drills test response monthly.

<a id="sec_d_5_10"></a>

### D.5.10 Chapter 10: Network, Email and Application Detection

- □ Network telemetry is collected where it adds information: unmanaged devices, zone boundaries, east-west traffic.
- □ Segmentation violations, beaconing and suspicious TLS fingerprints are detected.
- □ DNS is logged with client identity, protective DNS is enabled, and rare domains are flagged.
- □ Denied egress from crown jewel segments raises high-priority alerts.
- □ Phishing campaigns are removed from all mailboxes within minutes and recipients who clicked are checked.
- □ BEC detection combines mailbox rules, lookalike domains and payment change requests, with finance reporting to security.
- □ Application sign-in, account change and high-risk transaction events are collected from every channel.
- □ Security and fraud teams share telemetry, joint detections, cases and playbooks for account takeover and bots.
- □ Every authentication endpoint — web, app, partner and API — has the same bot protection and telemetry.
- □ AI applications log tool calls and retrieval, and detections cover injection, data leakage and cost abuse.
- □ Customers’ agents are distinguished from bots, and orders record whether an agent placed them.
- □ Queries to valuable models are analysed per group of accounts.

<a id="sec_d_5_11"></a>

### D.5.11 Chapter 11: Threat Hunting and Deception

- □ Hunting capacity is planned, with a dedicated hunter or team and protected time.
- □ Hunts start from hypotheses grounded in intelligence, coverage gaps and environmental changes.
- □ Hunt scope is built from independent inventories, not only from an asset database.
- □ Hunters have months of history, query platforms, notebooks and endpoint live query.
- □ Every hunt is documented with hypothesis, scope, data, outcome and follow-up.
- □ Hunt findings become detections, risk contributors, telemetry fixes or hardening tickets.
- □ Honeytokens and decoys sit on the attack paths of the threat profile and are invisible to legitimate users.
- □ Decoys are registered, excluded from scanners, alert at high priority and are tested monthly.
- □ Deception touching employees has been reviewed with legal, HR and employee representatives where required.
- □ Hunting is measured by outcomes, coverage and efficiency, not by the number of hunts.

<a id="sec_d_5_12"></a>

### D.5.12 Chapter 12: Triage, Investigation and Case Management

- □ Analysts and providers share standard triage questions, including what happened before and after on each entity.
- □ Alerts are enriched automatically and ordered by severity, entity criticality and precision.
- □ A sample of closed alerts is reviewed weekly, and alerts later linked to incidents are always reviewed.
- □ Investigations record competing hypotheses and build the timeline in the case as they proceed.
- □ Supporting queries and evidence are saved to the case and placed under legal hold when needed.
- □ One case system holds alerts, timelines, evidence, decisions and tasks, with restricted access for confidential cases.
- □ Case workflow requires notification assessment, containment confirmation and a post-incident review before closure.
- □ Scoping covers entry point, systems, identities, data, time, persistence and tools, traced across the whole estate.
- □ Scope statements separate confirmed, possible and ruled-out findings.
- □ AI assistants cite evidence, are labelled in cases and cannot close cases or act on content they read.

<a id="sec_d_5_13"></a>

### D.5.13 Chapter 13: Automation and Orchestration

- □ An orchestration layer connects detection, response, case and communication tools through maintained integrations.
- □ Playbooks are defined as code, reviewed, versioned and linked to the detections that trigger them.
- □ Automation identities have least privilege, prefer federation, and their actions are monitored by detections.
- □ Automation priorities come from case data, starting with enrichment and evidence collection.
- □ Every automated containment action verifies its effect and records the result in the case.
- □ Each playbook has an autonomy level set by detection confidence and action impact.
- □ Rate limits, approval thresholds and a kill switch protect against mass automated errors.
- □ Break-glass accounts, identity infrastructure and payment systems are excluded from automated action.
- □ AI agents have dedicated read-only identities, restricted egress and evaluation against the organization’s own alerts.
- □ Playbooks are tested end to end in a lab, simulated monthly in production and their decisions reviewed.

<a id="sec_d_5_14"></a>

### D.5.14 Chapter 14: Digital Forensics

- □ A forensic readiness plan names the questions each likely incident must answer and the evidence that answers them.
- □ Each crown jewel has known evidence sources, retention periods and tested collection procedures.
- □ Memory and volatile state are captured before containment actions that would destroy them.
- □ Evidence is hashed at collection, kept in an isolated store with retention locks and tracked in a chain of custody.
- □ Cloud collection is scripted, uses dedicated forensic roles and writes to a forensic account.
- □ Container and SaaS evidence depends on telemetry configured in advance, and its gaps are known.
- □ Mobile collection follows agreed rules for managed and personal devices.
- □ Payment card incidents follow card brand rules, preserve evidence and involve legal counsel from the start.
- □ Forensic reports separate facts, interpretation and uncertainty, and say what could not be determined.
- □ Findings are peer reviewed before external use, and retainer and accredited investigators are contracted in advance.

<a id="sec_d_5_15"></a>

### D.5.15 Chapter 15: Containment, Eradication and Recovery

- □ Playbooks give default containment options per incident category and asset class, with delegated authority.
- □ Identity containment covers every credential type: passwords, sessions, refresh tokens, keys and grants.
- □ Containment timing weighs ongoing harm against adversary awareness, and the reasoning is recorded.
- □ Eradication follows scoping by indicator and technique, and systems where the adversary held privilege are rebuilt.
- □ Persistence sweeps cover identity, cloud and network configuration, not only files.
- □ Identity recovery procedures cover account, privileged and infrastructure levels and are rehearsed yearly.
- □ Recovery follows business priorities and dependencies, from restore points verified clean.
- □ An isolated recovery environment can run critical services while the main environment is untrusted.
- □ Restored outbound integrations stay disabled until data is reconciled and queues are checked.
- □ Recovery criteria, heightened monitoring and post-recovery hunts are completed before the incident is closed.
- □ Systems exposed before an emergency patch are searched, and secrets that the process could read are replaced.

<a id="sec_d_5_16"></a>

### D.5.16 Chapter 16: Incident Playbooks

- □ Playbooks exist for the incident types the threat profile makes likely, each with a short first page.
- □ The ransomware playbook starts at precursors and protects backups first.
- □ The ransom decision, sanctions checks and authority are agreed with the board in advance.
- □ Named people can call the bank’s fraud line at any hour, and the numbers are tested quarterly.
- □ Every supplier bank change is verified by call-back and reported to security.
- □ The card data playbook preserves evidence, meets the acquirer’s deadlines and involves legal counsel at once.
- □ Payment page scripts, content security policy reports and synthetic checks detect skimming.
- □ Insider cases are opened only through a case group with human resources, legal counsel and data protection.
- □ Supplier access can be revoked in one action, and SBOM queries cover all software including acquired estates.
- □ Each playbook is linked to its detections and automation, exercised yearly and updated after every use.
- □ Fake shops and cloned apps have a playbook with contacts at payment providers, platforms, app stores and hosts.

<a id="sec_d_5_17"></a>

### D.5.17 Chapter 17: Crisis Management and Communication

- □ Crisis criteria are linked to the shared severity scale, and level 1 incidents convene the crisis team.
- □ Crisis roles have named holders, two deputies each and one-page role cards.
- □ The crisis team can meet and communicate through out-of-band facilities it has used in an exercise.
- □ A fixed crisis rhythm, situation report format and tamper-evident decision log are used.
- □ Decision papers with options and criteria exist for the most likely crisis decisions.
- □ Fatigue plans and deputies allow leadership to continue over several days.
- □ Approved statement templates exist for the main scenarios and avoid claims evidence cannot yet support.
- □ Staff hear first, through channels that work without corporate systems.
- □ Authorities, CSIRTs and cybercrime units are listed per country, with contacts verified yearly.
- □ Continuity plans cover cyber scenarios where systems are unavailable everywhere, and are exercised jointly.

<a id="sec_d_5_18"></a>

### D.5.18 Chapter 18: Regulatory Notification and Reporting

- □ A notification map lists every regime, trigger, threshold, clock, recipient, owner and template, including contracts and insurance.
- □ Regimes that do not apply are recorded with the reason.
- □ The organization’s interpretation of <span data-source="eu-directive-2022-2555">NIS2</span> significance and <span data-source="eu-regulation-2016-679">GDPR</span> risk is agreed with counsel in advance.
- □ One reporting decision tree, jointly owned by security operations and the data protection officer, routes incidents to regimes.
- □ The moment of awareness for each regime is recorded in the case with its reasoning.
- □ Every notification is drafted from a single, versioned fact sheet of record.
- □ Decisions not to notify are documented with the facts known at the time.
- □ The lead supervisory authority, NIS2 jurisdictions and authority portals are known and access is tested.
- □ Customer notifications are specific, in plain language, without credential-asking links and in every needed language.
- □ Customer service is briefed and staffed before mass notifications are sent.

<a id="sec_d_5_19"></a>

### D.5.19 Chapter 19: Post-Incident Learning

- □ All level 1 and level 2 incidents receive a facilitated blameless review within a few weeks of closure.
- □ A sample of smaller incidents and near misses is reviewed in a lighter format.
- □ Reviews start from a prepared timeline drawn from the case and the decision log.
- □ Analysis examines prevention, detection and response technique by technique, with evidence for each factor.
- □ Human actions are the starting point of analysis, and “what went well” is always recorded.
- □ A small number of specific, owned, time-bound actions are agreed with the teams that will do them.
- □ Actions are tracked in owners’ backlogs, overdue items are reported, and completion is verified by test.
- □ Summaries name roles, not people, and are shared with engineering teams and leadership.
- □ Near misses are captured with a simple report and exercise findings are tracked like incident findings.
- □ Contributing factors are tagged and analysed for trends each quarter.

<a id="sec_d_5_20"></a>

### D.5.20 Chapter 20: Exercises and Adversary Emulation

- □ Executive, operational and technical tabletops run on a schedule, with scenarios drawn from the threat profile.
- □ Scenarios include incomplete information, missing people and conflicting pressures.
- □ The MDR provider, business owners and key suppliers take part in operational exercises.
- □ Purple team exercises plan several variations per technique and classify outcomes consistently.
- □ Every purple team test case becomes an automated lab test or simulation scenario.
- □ Breach and attack simulation runs regularly in production zones and is not mistaken for proof of coverage.
- □ Red team engagements follow a threat-led structure with rules of engagement and a control group.
- □ Replay and purple teaming follow every red team engagement.
- □ Target lists are enforced by tooling, and the MDR provider and on-call commander are told of every hands-on test.
- □ Exercise findings are tracked with incident actions and closed only after re-test.

<a id="sec_d_5_21"></a>

### D.5.21 Chapter 21: Detection and Response in the Age of AI

- □ The threat profile reflects AI-enhanced phishing, deepfakes and faster exploitation.
- □ Requests involving money, access or confidential data are verified through known channels, whatever their form.
- □ Service desk identity checks do not rely on voice or video alone.
- □ AI applications log prompts, retrieved content, tool calls and outputs, with privacy safeguards, into the telemetry pipeline.
- □ Detections cover indirect injection in retrieved content and policy-violating outputs.
- □ AI agents have dedicated least-privilege identities, baselines and rate limits.
- □ Every AI feature has a kill switch the incident commander may use, and <span data-source="eu-regulation-2024-1689">AI Act</span> classification is recorded.
- □ AI incidents are recorded once, in the incident process, and feed the AI management system where one exists.
- □ Exercises include a synthetic voice or video request and an AI agent manipulated through injected content.
- □ Forensic readiness names AI evidence sources (prompts, retrieval, tool calls, model and prompt versions, memory) and their retention.
- □ AI tools in the SOC are evaluated on the organization’s own data, with false clearances reported separately.
- □ AI output in the SOC is advisory, cited, labelled and sampled in quality review.
- □ A policy for AI in security operations, AI literacy training and vendor assessment are in place.
- □ For browsing agents, actions are compared with the user’s task.
- □ When a local agent is compromised, its permissions in connected services are withdrawn at the same time as the device is isolated, and its memory is not reused.
- □ Threat hunting covers the traces of agentic offensive frameworks: bursts of varied steps, scripts revised within minutes and servers calling model services.
- □ Skills, extensions and tool servers are inventoried with versions, and agents that read untrusted text hold no release secrets.

<a id="sec_d_5_22"></a>

### D.5.22 Chapter 22: Measuring Detection and Response

- □ Time, coverage, quality and health measures are defined in a register with owners, queries and gaming notes.
- □ Time measures are reported as medians and percentiles by severity, with start and stop events tied to case states.
- □ Coverage is measured against the threat profile and qualified by coverage quality levels.
- □ Internal detection share and escalation quality are tracked alongside precision.
- □ Maturity models are used to set risk-based target profiles, with external calibration.
- □ Executives receive a one-page scorecard with stable measures, pre-agreed thresholds, trends and a short narrative.
- □ Board reporting links detection and response measures to key risk indicators and risk scenarios.
- □ A cost model by service relates spending to outcome measures and expected loss reduction.
- □ Investment cases name the outcome measures they will move and are tracked on the scorecard.
- □ Benchmarks use agreed definitions, and definition changes are disclosed with old and new values.

<a id="sec_d_5_23"></a>

### D.5.23 Chapter 23: Evolving the Detection and Response Capability

- □ The roadmap is derived from the threat profile, scorecard trends, maturity gaps, recurring incident factors and business change.
- □ Each roadmap initiative names the outcome measures it should move, and progress is judged by them.
- □ The roadmap is reviewed quarterly and revised yearly, with evidence for each change.
- □ A tool inventory with costs, used capabilities and coverage supports consolidation decisions.
- □ Detection content and playbooks are kept as code in portable formats with tests.
- □ Telemetry is held first in the organization’s own accounts in an open schema.
- □ Contracts with platforms and providers secure data and content ownership and tested exports.
- □ Roles map to a skills framework, with career paths, training budgets and protected learning time.
- □ Security and reliability operations share severity, incident roles, telemetry and reviews, with defined boundaries.
- □ Emerging approaches are adopted through pilots evaluated on the organization’s own data.

---

← [Appendix C — Detection Specification and Coverage](appendix-c-detection-specification-and-coverage.md) · [Contents](../../README.md) · [Appendix E — Regulatory Notification Matrix](appendix-e-regulatory-notification-matrix.md) →
