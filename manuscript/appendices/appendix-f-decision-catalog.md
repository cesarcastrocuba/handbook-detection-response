← [Appendix E — Regulatory Notification Matrix](appendix-e-regulatory-notification-matrix.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring detection and response decisions from the Decision & Trade-off callouts of each chapter, with the options the chapter compares. It is meant as a starting point for a decision record: find the decision, read the options and the conditions in the section listed, and record the choice with its context, consequences and review date. The section each entry points to gives the conditions for choosing each option and its consequences.

**Using the catalogue.** Most detection and response decisions recur: what to build and what to buy, which telemetry to keep hot and for how long, how far automation may act without a person, who may isolate which assets, when to notify a regulator while facts are incomplete, how to measure the capability. Treating them as recurring decisions with known options shortens debates and makes the choice explicit, and many of them are better taken calmly in preparation than under pressure in an incident. Where the organization has already decided, record the decision once, with its scope and review date, in the response plan, the detection repository or the playbook where it applies, and cite it instead of reopening it. The worked example of each chapter (<a href="appendix-a-worked-incidents.md#tbl-a-1">Table A.1</a>) shows one of these decisions taken for the reference retailer, with the alternatives considered and what went wrong. Enterprise-level decisions are catalogued in the *Enterprise Architecture Handbook*’s <a href="#sec_app_f">Appendix F</a> and solution-level decisions in the *Solutions Architecture Handbook*’s Appendix J; security architecture and secure delivery decisions are catalogued in the sibling security books.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Detection and Response Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the next unit of security investment goes for a major risk scenario. | More prevention; Better detection; Better response and recovery | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-prevention-not-enough">1.1</a> |
| Choose the reference model for the detection and response lifecycle. | Linear incident phases; <span data-source="nist-sp-800-61r3">NIST SP 800-61</span> Rev. 3 aligned with <span data-source="nist-csf-2">CSF 2.0</span>; ISO/IEC 27035 | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-lifecycle">1.2</a> |
| Choose the primary basis for detection priorities. | Indicator feeds; <span data-source="mitre-attack">ATT&CK;</span> techniques, broadly; Priority scenarios mapped to techniques | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-adversary-models">1.3</a> |
| Choose how security and reliability incident management relate. | Fully separate processes; Shared process with security escalation; Merged operations team | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-secops-reliability">1.4</a> |
| Choose the headline measure for detection and response. | Mean time to detect and respond; Percentile times by severity plus source of discovery; Business impact against tolerances | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-measures">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: The Security Operations Operating Model

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the scope of the security operations service catalogue. | Narrow: monitoring and incident handling; Balanced: core services plus engineering; Broad: full framework coverage | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-functions-services">2.1</a> |
| Choose how to source round-the-clock detection and response. | In-house 24x7; Hybrid with MDR; Fully managed | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-sourcing">2.2</a> |
| Choose a team structure for security operations. | Tiered queues; Engineering-led teams by threat area; Federated: central platform, domain teams | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-team-structures">2.3</a> |
| Choose how to cover nights and weekends. | Internal rotating shifts; Follow-the-sun regional teams; Provider nights with internal on-call | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-staffing">2.4</a> |
| Decide how service levels apply across internal teams and providers. | Separate levels per party; One set of levels per service; Outcome levels only | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-governance">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Cyber Threat Intelligence

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how intelligence requirements are set. | Analyst-defined topics; Stakeholder PIRs; Scenario-driven requirements | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-requirements">3.1</a> |
| Choose the main sources of external intelligence. | Open sources and communities; Commercial intelligence service; Both, measured against PIRs | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-sources-sharing">3.2</a> |
| Choose the unit of the threat profile. | Named threat groups; Adversary classes with techniques; Scenarios only | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile">3.3</a> |
| Decide how indicators from external intelligence are used. | Detection only; Automatic blocking for high-confidence sources; Reviewed blocking | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-to-detections">3.4</a> |
| Decide how to judge the intelligence function’s value. | Output measures; Impact with traceability; Stakeholder satisfaction | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-measuring">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Incident Response Readiness

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who holds authority for disruptive containment actions. | Executive approval for each action; Delegated to incident commander by asset class; Pre-authorized automation for defined cases | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |
| Choose who serves as incident commander for security incidents. | Security staff only; Mixed pool with reliability and IT; External commander from retainer firm | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a> |
| Decide how security and reliability incidents are classified. | Separate scales; One scale with security attributes; One scale, separate confidential track | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| Choose how external incident response capacity is arranged. | No retainer; rely on insurer’s panel; Retainer aligned with insurer’s panel; Retainer plus internal forensic capability | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Choose the out-of-band communication arrangement. | Phone bridge and contact lists only; Separate collaboration tenant with independent identity; Retainer firm’s platform | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Security Telemetry Architecture

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how telemetry sources are prioritized. | Collect everything available; Threat- and asset-driven requirements; Compliance-driven minimum | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage">5.1</a> |
| Choose where normalization happens. | At ingest; At query time; Hybrid by tier | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization">5.2</a> |
| Choose how to control telemetry cost. | Drop low-priority sources; Reduce and route in a pipeline; Change licensing model | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-pipelines">5.3</a> |
| Choose the telemetry platform architecture. | SIEM only; SIEM plus security data lake; Data lake with detection engine | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-platforms">5.4</a> |
| Choose a retention approach for investigation data. | 30 to 90 days in the SIEM only; 90 days hot plus 12 months or more in a cheaper tier; Multi-year retention for all data | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-retention-integrity">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Detection Engineering

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how vendor default detection content is used. | Enable all defaults; Enable selectively after review; Build own content, use defaults as reference | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Choose the primary format for detection content. | Native platform queries; Portable format such as <span data-source="sigma-specification-2">Sigma</span>; Portable where possible, native otherwise | <a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">6.2</a> |
| Choose how detections are validated. | Unit tests only; Emulation at creation; Continuous automated validation | <a href="../chapters/ch06-detection-engineering.md#sec-detection-testing">6.3</a> |
| Choose how detection coverage is reported to leadership. | Percentage of <span data-source="mitre-attack">ATT&CK;</span> techniques; Priority techniques by quality level; Scenario diagrams with detection points | <a href="../chapters/ch06-detection-engineering.md#sec-detection-coverage">6.4</a> |
| Decide how low-fidelity signals are handled. | Alert on each signal; Risk-based alerting; Hunt-only use | <a href="../chapters/ch06-detection-engineering.md#sec-alert-quality-tuning">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Endpoint and Workload Detection

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how much endpoint telemetry to keep beyond the EDR platform. | EDR platform only; Alerts and selected events to SIEM; Full telemetry to data lake | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-edr-architecture">7.1</a> |
| Decide when endpoint detections trigger automatic containment. | Never automatic; Automatic for high-confidence precursors; Automatic for broad categories | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-behavioural-detections">7.2</a> |
| Choose the detection approach for fixed-function store devices. | Full EDR sensor; Allow-listing with logging; Network monitoring only | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-store-pos-endpoints">7.3</a> |
| Choose how to monitor container workloads. | Host-level EDR only; Dedicated runtime security sensor; Runtime sensor plus delivery-supplied expectations | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-linux-container-runtime">7.4</a> |
| Choose how to achieve cross-domain correlation. | Vendor XDR platform; SIEM and data lake with own correlation; Hybrid: vendor XDR feeding the SIEM | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-xdr-correlation">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Identity Threat Detection and Response

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where identity detection effort goes first. | Accounts with phishable methods; Privileged and identity system changes; Broad anomaly detection on all sign-ins | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-attack-techniques">8.1</a> |
| Decide how far to rely on identity provider risk signals. | Provider risk only; Provider risk in policies plus custom detections; Custom detections only | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-telemetry">8.2</a> |
| Choose how to limit the value of stolen tokens. | Short token lifetimes; Compliant device requirement; Token binding and continuous evaluation | <a href="../chapters/ch08-identity-threat-detection.md#sec-session-token-abuse">8.3</a> |
| Decide which identity response actions run automatically. | All actions need analyst approval; Automatic for non-privileged, approval for privileged; Fully automatic with rate limits | <a href="../chapters/ch08-identity-threat-detection.md#sec-automated-identity-response">8.4</a> |
| Choose how to detect misuse of non-human identities. | Rules for known abuse patterns; Learned behavioural baselines; Owner-declared expectations | <a href="../chapters/ch08-identity-threat-detection.md#sec-nonhuman-identity-abuse">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Cloud and SaaS Detection

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how widely to enable data access logging. | None beyond defaults; By data classification; Everywhere | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-control-plane">9.1</a> |
| Choose how to handle high-impact cloud actions with no legitimate use. | Detect and alert; Prevent with organization policies; Detect and automatically reverse | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-attack-paths">9.2</a> |
| Decide how cluster workloads obtain cloud permissions. | Node instance role for all pods; Workload identity per service; No cloud access from pods | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-kubernetes">9.3</a> |
| Choose how to monitor SaaS platforms. | Sign-in monitoring through single sign-on only; Audit logs for sensitive platforms; SSPM plus audit log detection | <a href="../chapters/ch09-cloud-saas-detection.md#sec-saas-detection">9.4</a> |
| Choose the scope of standing cloud response permissions. | Request access per incident; Read-only standing, containment on approval; Standing containment role with alerting | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-response-permissions">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Network, Email and Application Detection

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary form of network telemetry. | Flow and firewall logs; Protocol metadata at key points; Full packet capture | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-security-monitoring">10.1</a> |
| Decide how restrictive server egress should be. | Open egress with monitoring; Default deny for crown jewels; Default deny everywhere | <a href="../chapters/ch10-network-email-application-detection.md#sec-dns-egress-analytics">10.2</a> |
| Decide how reported phishing is handled. | Manual review of reports; Automated triage with analyst review; Automated removal on high-confidence verdicts | <a href="../chapters/ch10-network-email-application-detection.md#sec-email-bec">10.3</a> |
| Decide how security and fraud teams divide application abuse. | Separate teams and tools; Shared data, separate cases; Shared cases and joint playbooks | <a href="../chapters/ch10-network-email-application-detection.md#sec-application-api-fraud-detection">10.4</a> |
| Decide how much AI application interaction to log. | Metadata only; Tool calls and retrieval in full, prompts pseudonymized; Full prompts and responses | <a href="../chapters/ch10-network-email-application-detection.md#sec-ai-application-abuse">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Threat Hunting and Deception

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how hunting capacity is organized. | Ad hoc by analysts when time allows; Dedicated hunter plus rotating analysts; Dedicated hunting team | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hypothesis-driven-hunting">11.1</a> |
| Choose the main hunting environment. | SIEM search only; Data lake with notebooks; EDR live query plus data lake | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunting-data-tools">11.2</a> |
| Decide what happens to a hunt query that finds real but noisy signals. | Alerting detection; Risk contributor; Scheduled hunt or report | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunts-to-detections">11.3</a> |
| Choose the scope of a deception programme. | Honeytokens only; Honeytokens plus low-interaction decoys; Full deception platform with engagement | <a href="../chapters/ch11-threat-hunting-deception.md#sec-deception-canaries">11.4</a> |
| Decide how to judge the hunting programme. | Number of hunts; Outcomes and improvements; Coverage of priority techniques | <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunting-measures">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Triage, Investigation and Case Management

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how alerts are ordered for triage. | Arrival order; Static severity; Dynamic priority by severity, entity and precision | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-alert-triage">12.1</a> |
| Decide when outside responders join an investigation. | Only after internal capacity is exhausted; At declaration of level 1 incidents; For specific tasks, such as forensics | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-investigation-methods">12.2</a> |
| Choose where security cases are managed. | General IT ticketing; SIEM case features; Dedicated case or orchestration platform | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-case-management">12.3</a> |
| Decide when to contain relative to scoping. | Contain immediately; Scope, then coordinated containment; Partial silent containment while scoping | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-scoping-incident">12.4</a> |
| Decide how much authority AI assistants have in investigations. | Drafting and explanation only; Suggestions with citations, human decisions; Autonomous closure of low-risk alerts | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-ai-assisted-investigation">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Automation and Orchestration

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the orchestration platform approach. | Automation features of the SIEM or XDR; Dedicated SOAR platform; General workflow engine run by security | <a href="../chapters/ch13-automation-orchestration.md#sec-orchestration-architecture">13.1</a> |
| Decide what to automate first. | Enrichment and evidence collection; Low-impact containment; Broad containment with approvals | <a href="../chapters/ch13-automation-orchestration.md#sec-automating-enrichment-response">13.2</a> |
| Decide what happens when an approval request times out. | Proceed with the action; Hold and escalate; Take a smaller safe action | <a href="../chapters/ch13-automation-orchestration.md#sec-human-in-the-loop">13.3</a> |
| Decide how far AI agents may act in security operations. | Recommendations only; Closure of a narrow low-risk alert class; Actions through governed playbooks | <a href="../chapters/ch13-automation-orchestration.md#sec-agentic-automation">13.4</a> |
| Choose how playbooks are validated before production. | Manual testing at creation; Automated tests with mocks; End-to-end lab tests plus production simulations | <a href="../chapters/ch13-automation-orchestration.md#sec-testing-playbooks">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Digital Forensics

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to source forensic capability. | Internal team for collection, retainer for analysis; Full internal forensic capability; Fully outsourced | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-readiness">14.1</a> |
| Choose the level of evidence handling formality. | Baseline handling for all significant incidents; Full legal-grade handling from the start; Informal handling | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Choose the default collection depth for affected systems. | Triage package plus memory for all affected systems; Full disk and memory images for key systems; Telemetry only, no host collection | <a href="../chapters/ch14-digital-forensics.md#sec-endpoint-memory-cloud-forensics">14.3</a> |
| Choose how to handle evidence from mobile devices. | Server-side evidence only; Work-profile collection on managed devices; Full device acquisition by specialists | <a href="../chapters/ch14-digital-forensics.md#sec-mobile-pos-forensics">14.4</a> |
| Choose who writes externally relied-upon forensic reports. | Internal team with peer review; Retainer firm engaged through counsel; Accredited investigator by mandate | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Containment, Eradication and Recovery

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose when to contain. | Immediately, as each item is found; Coordinated after scoping; Monitor without containing | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| Choose how to return compromised systems to service. | Rebuild from trusted sources; Clean in place; Replace and retire | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">15.2</a> |
| Choose the scope of identity recovery after a privileged compromise. | Targeted reset of affected accounts; Full privileged credential reset; Full identity infrastructure recovery | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-recovering-identity">15.3</a> |
| Choose where to restore a critical service while the main environment is not yet trusted. | Restore into the main environment after verification; Restore into an isolated recovery environment; Manual workaround until main environment is trusted | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-restoring-services">15.4</a> |
| Choose how to confirm the adversary is gone after a severe incident. | Heightened monitoring only; Monitoring plus internal hunts; Independent compromise assessment | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-verifying-recovery">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Incident Playbooks

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how broadly to contain when ransomware precursors appear on servers. | Isolate affected hosts only; Isolate the segment or site; Broad isolation of all sites | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a> |
| Choose how to verify supplier bank detail changes. | Call-back to a known number for every change; Supplier portal with verified identity; Email confirmation only | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-bec">16.2</a> |
| Choose how to reduce the scope of card data incidents in advance. | Point-to-point encryption and hosted payment fields; Strong monitoring of in-scope systems; Accept full scope | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-card-data">16.3</a> |
| Choose the approach to insider monitoring. | Targeted monitoring of high-risk events; Pseudonymized behavioural analytics for all staff; No specific insider monitoring | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-insider">16.4</a> |
| Choose how to respond to a suspected supplier compromise affecting access. | Revoke all supplier access immediately; Restrict access and monitor closely; Continue with heightened monitoring | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-supplier">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Crisis Management and Communication

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how cyber crises are managed. | One crisis structure for all crisis types; Separate cyber crisis structure; Incident response escalates directly to the chief executive | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-structures">17.1</a> |
| Choose how much crisis decision-making to delegate in advance. | Pre-agreed criteria and delegated authority for common decisions; All major decisions reserved to the crisis team; Incident commander decides almost everything | <a href="../chapters/ch17-crisis-management-communication.md#sec-executive-decisions">17.2</a> |
| Choose when to make a first public statement. | Early holding statement; Statement once facts are clearer; No public statement | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-communication">17.3</a> |
| Choose when to involve law enforcement. | Report early in every significant crime; Report after containment; Do not report | <a href="../chapters/ch17-crisis-management-communication.md#sec-law-enforcement">17.4</a> |
| Choose how to keep critical processes running during a long cyber disruption. | Manual workarounds; Restore in an isolated recovery environment; Accept the outage | <a href="../chapters/ch17-crisis-management-communication.md#sec-business-continuity-coordination">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Regulatory Notification and Reporting

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who owns the notification map. | Joint ownership by security operations and the data protection officer, with legal; Legal or compliance function; Security team alone | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| Choose how to handle borderline significance under <span data-source="eu-directive-2022-2555">NIS2</span>. | Notify when in doubt; Assess fully before notifying; Notify only clear cases | <a href="../chapters/ch18-regulatory-notification.md#sec-assessing-significance">18.2</a> |
| Choose where notification records are kept. | In the case management system with register fields; Separate privacy and compliance tool; Documents and spreadsheets | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-records">18.3</a> |
| Choose how to coordinate cross-border notifications. | Central coordinator with local counsel review; Each country notifies independently; Central team only, no local review | <a href="../chapters/ch18-regulatory-notification.md#sec-cross-border">18.4</a> |
| Choose whether to notify individuals when the high-risk threshold is uncertain. | Notify as a precaution; Notify only when high risk is clear; Public notice instead of individual messages | <a href="../chapters/ch18-regulatory-notification.md#sec-notifying-customers">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Post-Incident Learning

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who facilitates post-incident reviews. | Trained facilitators from outside the incident; Incident commander facilitates; External facilitator | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Choose the depth of causal analysis. | Timeline and structured questions; Formal systems analysis such as CAST; Five whys only | <a href="../chapters/ch19-post-incident-learning.md#sec-causes-contributing-factors">19.2</a> |
| Choose where improvement actions are tracked. | In owning teams’ backlogs with a common label and central report; Central security action register; In the incident record only | <a href="../chapters/ch19-post-incident-learning.md#sec-tracking-improvements">19.3</a> |
| Choose how widely to share post-incident reviews internally. | Open summaries for all staff, details restricted; Reviews shared with involved teams only; Full reviews open to all staff | <a href="../chapters/ch19-post-incident-learning.md#sec-sharing-lessons">19.4</a> |
| Choose how to handle near misses. | Capture all, review a few in depth; Full review for every near miss; No near-miss process | <a href="../chapters/ch19-post-incident-learning.md#sec-near-misses">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Exercises and Adversary Emulation

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who designs and facilitates tabletop exercises. | Internal team with trained facilitators; Retainer or specialist firm; Published exercise packages adapted internally | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-tabletop-exercises">20.1</a> |
| Choose who provides the offensive side of purple teaming. | Internal emulation engineers; Retainer or specialist operators; Automated emulation tools only | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-purple-teaming">20.2</a> |
| Choose the breach and attack simulation approach. | Commercial platform; Open source frameworks run by detection engineering; No simulation, rely on exercises | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-breach-attack-simulation">20.3</a> |
| Choose how often to run red team engagements. | Every year; Every two years, purple teaming between; As required by regulation only | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-red-teaming">20.4</a> |
| Choose where exercises run. | Lab replica for most hands-on tests, production for a selected set; Production for all hands-on tests; Discussion-based exercises only | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercise-programme">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Detection and Response in the Age of AI

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to defend against deepfake requests. | Mandatory out-of-band verification for high-risk requests; Technical deepfake detection tools; Awareness training only | <a href="../chapters/ch21-detection-response-ai.md#sec-attacks-using-ai">21.1</a> |
| Choose how much AI application content to log. | Full prompts, retrieval and outputs, pseudonymized, short retention; Metadata and policy decisions only; No AI-specific logging | <a href="../chapters/ch21-detection-response-ai.md#sec-monitoring-ai">21.2</a> |
| Choose who leads response to AI incidents. | Security incident commander with AI product owner; AI product team leads, security supports; Separate AI incident process | <a href="../chapters/ch21-detection-response-ai.md#sec-ai-incidents">21.3</a> |
| Choose the role of AI in alert triage. | Assistant with citations, analyst decides; Agent closes low-severity alerts with sampling; No AI in triage | <a href="../chapters/ch21-detection-response-ai.md#sec-ai-in-soc">21.4</a> |
| Choose how to govern AI adoption in the SOC. | Policy with use cases, evaluation thresholds and records; Case-by-case approval by the security lead; Unrestricted use | <a href="../chapters/ch21-detection-response-ai.md#sec-governing-ai">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Measuring Detection and Response

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary time measure for leadership reporting. | Median time to contain significant incidents; Time from execution to alert in exercises; Mean time to acknowledge alerts | <a href="../chapters/ch22-measuring-detection-response.md#sec-time-coverage-quality">22.1</a> |
| Choose how to assess maturity. | Self-assessment with external calibration; Independent assessment; Self-assessment only | <a href="../chapters/ch22-measuring-detection-response.md#sec-maturity-models">22.2</a> |
| Choose how to report detection and response to the board. | Few measures linked to key risk indicators, quarterly; Full scorecard with narrative; Narrative only, no measures | <a href="../chapters/ch22-measuring-detection-response.md#sec-reporting-executives">22.3</a> |
| Choose how to express the value of detection and response. | Quantified risk reduction in key scenarios; Outcome measures with case examples; Compliance and audit results | <a href="../chapters/ch22-measuring-detection-response.md#sec-cost-value">22.4</a> |
| Choose the main benchmark for detection and response. | Own history and repeated exercises; Peer exchange with agreed definitions; Industry reports | <a href="../chapters/ch22-measuring-detection-response.md#sec-benchmarking">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving the Detection and Response Capability

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the roadmap horizon. | Three years with annual revision and quarterly review; One year; Five years fixed | <a href="../chapters/ch23-evolving-capability.md#sec-dr-roadmaps">23.1</a> |
| Choose the target detection platform architecture. | SIEM plus data lake with chosen sensors; Single-vendor XDR platform; Security data lake with federated detection | <a href="../chapters/ch23-evolving-capability.md#sec-consolidating-platforms">23.2</a> |
| Choose how to grow detection and response skills. | Grow internally through apprenticeships, transfers and rotation; Hire experienced specialists; Rely on providers for specialist skills | <a href="../chapters/ch23-evolving-capability.md#sec-skills-careers">23.3</a> |
| Choose how closely to join security and reliability operations. | Shared processes, scale, pipeline and reviews; separate teams; Single merged operations team; Fully separate functions | <a href="../chapters/ch23-evolving-capability.md#sec-security-reliability">23.4</a> |
| Choose how to adopt emerging approaches. | Evaluate in pilots against roadmap gaps and own data; Early adoption of new platforms; Wait until approaches are mature | <a href="../chapters/ch23-evolving-capability.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Regulatory Notification Matrix](appendix-e-regulatory-notification-matrix.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
