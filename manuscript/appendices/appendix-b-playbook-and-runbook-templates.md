← [Appendix A — Worked Incidents on the Reference Scenario](appendix-a-worked-incidents.md) · [Contents](../../README.md) · [Appendix C — Detection Specification and Coverage](appendix-c-detection-specification-and-coverage.md) →

<a id="sec_app_b"></a>

# Appendix B — Playbook and Runbook Templates

This appendix gives five templates that recur in the chapters: an incident response plan, a playbook for a class of incident, a runbook for one technical task, an incident report and a post-incident review. Each template lists the fields, what goes in them, whether they are required and the section that explains why. They are written to live as Markdown or structured files in a repository, next to the detections and automation they refer to, so that they are reviewed, versioned and searchable like any other change (Sections <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> and <a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">6.2</a>). A copy of the plan, the playbooks and the contact lists must also be reachable when corporate systems are not, through the out-of-band workspace and on paper in the jump kits (<a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">Section 4.5</a>). Adapt the fields to the organization; keep the ones marked as required.

<a id="sec_b_1"></a>

## B.1 Incident Response Plan

The plan sets out who does what, with which authority, at which severity (<a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>). It is short enough to be read in an incident; detail lives in playbooks and runbooks.

<a id="tbl-b-1"></a>



Table B.1: Incident response plan

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Scope and authority | What the plan covers; the policy that gives it authority; who owns and approves it | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |
| Severity scale | Levels with impact criteria and examples, shared with reliability operations | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| Categories and attributes | Incident categories and attributes such as data exposure or AI system involved | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-ai-incidents">21.3</a> |
| Roles | Incident commander, technical lead, scribe, communications, legal, data protection; role cards | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a> |
| Declaration and escalation | Who may declare, how to page, who joins at each level, crisis team trigger | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-structures">17.1</a> |
| Containment authority | Actions pre-authorized by asset class, actions that need a call, actions never taken without the business | Yes | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| Notification triggers | Which events start which legal and contractual clocks, and who assesses them | Yes | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| Outside help | Retainer, insurer, counsel, law enforcement: contacts and when to call | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Out-of-band | Workspace, bridge, contact list, how to reach it without corporate identity | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-oob-tooling">4.5</a> |
| Evidence | Preservation defaults and the evidence register | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Closure and review | Closure criteria, recovery monitoring, review requirement by level | Yes | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-verifying-recovery">15.5</a>, <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Maintenance | Review cycle, exercise schedule, change log | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercise-programme">20.5</a> |



**Example entry.** “Containment authority — employee laptops, employee accounts, gateway blocks: pre-authorized for the on-shift analyst and the MDR provider. Store servers, warehouse systems and service accounts: call the incident commander first. Payment systems: never contained without the payments owner” (<a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">Section 2.6</a>).

<a id="sec_b_2"></a>

## B.2 Playbook

A playbook covers one class of incident from the first signal to closure (<a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>). It is a decision aid, not a script: it states the decisions that will have to be taken, who takes them and what information they need.

<a id="tbl-b-2"></a>



Table B.2: Playbook

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Class and triggers | The incident class; the detections, reports or intelligence that start the playbook | Yes | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a> |
| First hour | The first actions, in order, and who does them; what not to do | Yes | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a> |
| Key decisions | Each decision with its owner, options and criteria, such as isolate a region or pay a ransom | Yes | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a>, <a href="../chapters/ch17-crisis-management-communication.md#sec-executive-decisions">17.2</a> |
| Scoping questions | What must be known to scope this class: accounts, hosts, data, suppliers | Yes | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-scoping-incident">12.4</a> |
| Containment and eradication | Options by asset class, with the runbooks that implement them | Yes | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">15.2</a> |
| Evidence | What to preserve first for this class | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Notification | Clocks this class typically starts; templates to use | Yes | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |
| Communication | Internal, customer, partner and media messages; approvers | If relevant | <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-communication">17.3</a> |
| Recovery criteria | Conditions to return to normal and the monitoring period | Yes | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-verifying-recovery">15.5</a> |
| Tests | When the playbook was last exercised and with which findings | Yes | <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-tabletop-exercises">20.1</a> |
| Owner and version | Owner, approver, version, date | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |



**Example entry.** “Decision: isolate all stores in a region. Owner: incident commander, with the retail operations director informed. Criteria: confirmed ransomware precursors on store servers in two or more stores of the region, or encryption observed in one. Information needed: list of affected stores, trading hours, manual till fallback status” (Sections <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> and <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a>).

<a id="sec_b_3"></a>

## B.3 Runbook

A runbook gives the exact steps for one technical task, such as isolating a host, revoking a user’s sessions or snapshotting a cloud instance (Sections <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> and <a href="../chapters/ch13-automation-orchestration.md#sec-automating-enrichment-response">13.2</a>). Many runbooks are automated; the document then describes what the automation does, how to run it by hand and how to undo it.

<a id="tbl-b-3"></a>



Table B.3: Runbook

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Task | One action, such as “revoke all sessions of a workforce user” | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |
| Preconditions | Access, approvals and information needed | Yes | <a href="../chapters/ch13-automation-orchestration.md#sec-human-in-the-loop">13.3</a> |
| Steps | Numbered steps with commands or console paths; expected output after each | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-policy-plan">4.1</a> |
| Automation | The playbook or script that implements it; its autonomy level and rate limits | If automated | <a href="../chapters/ch13-automation-orchestration.md#sec-human-in-the-loop">13.3</a> |
| Verification | How to confirm the action took effect, such as a failed token refresh | Yes | <a href="../chapters/ch08-identity-threat-detection.md#sec-automated-identity-response">8.4</a> |
| Side effects | What the action breaks, who to tell | Yes | <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-strategies">15.1</a> |
| Rollback | How to undo it | Yes | <a href="../chapters/ch13-automation-orchestration.md#sec-human-in-the-loop">13.3</a> |
| Evidence | What the action destroys or changes; what to capture before | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Last tested | Date and result of the last test or drill | Yes | <a href="../chapters/ch13-automation-orchestration.md#sec-testing-playbooks">13.5</a> |



**Example entry.** “Verification: after revocation, confirm that no new sign-ins or token refreshes occur for the user for 60 minutes, including mobile email clients, which may hold refresh tokens until they recheck” (<a href="../chapters/ch08-identity-threat-detection.md#sec-identity-worked-example">Section 8.6</a>).

<a id="sec_b_4"></a>

## B.4 Incident Report

The incident report is the record of what happened, for the organization, auditors and, in part, regulators (Sections 14.5 and 18.3). It is written from the case and the fact sheet of record, separates fact from interpretation, and states what is unknown.

<a id="tbl-b-4"></a>



Table B.4: Incident report

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Summary | Three to five sentences for executives: what, impact, status | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |
| Classification | Severity, category, attributes; changes during the incident and why | Yes | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| Timeline | First access, detection, declaration, containment, eradication, recovery; with sources | Yes | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-investigation-methods">12.2</a> |
| Scope | Hosts, accounts, data, suppliers and customers affected, with confidence | Yes | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-scoping-incident">12.4</a> |
| Impact | Service disruption, data exposure, financial impact, people affected | Yes | <a href="../chapters/ch18-regulatory-notification.md#sec-assessing-significance">18.2</a> |
| Response | Key decisions, who took them and on what information | Yes | <a href="../chapters/ch17-crisis-management-communication.md#sec-executive-decisions">17.2</a> |
| Notifications | Each notification with recipient, time and fact sheet version | If any | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-records">18.3</a> |
| Evidence | Reference to the evidence register | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-evidence-handling">14.2</a> |
| Open questions | What could not be determined and why | Yes | <a href="../chapters/ch14-digital-forensics.md#sec-forensic-reporting">14.5</a> |
| Measures | Time to detect, declare, contain and recover, as defined in the measure register | Yes | <a href="../chapters/ch22-measuring-detection-response.md#sec-time-coverage-quality">22.1</a> |



**Example entry.** “Open question: whether a fourth instance, terminated by autoscaling six days before detection, was accessed. Its disk no longer exists; flow logs show no connections to the adversary’s addresses but cannot exclude use of the role through the metadata service” (<a href="../chapters/ch14-digital-forensics.md#sec-forensics-worked-example">Section 14.6</a>).

<a id="sec_b_5"></a>

## B.5 Post-Incident Review

The review explains how the incident became possible and why the response went as it did, and agrees actions (Chapter 19). It uses the same format as reliability reviews, is blameless, names roles rather than people and has a privileged version where counsel requires one.

<a id="tbl-b-5"></a>



Table B.5: Post-incident review

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Facilitator | Trained facilitator not involved in the response; second facilitator check | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Narrative | What happened, from the perspectives of those involved, with what they knew at each point | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Contributing factors | Conditions in technology, process and organization that made the incident possible or worse | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-causes-contributing-factors">19.2</a> |
| What went well | Practices that limited impact and should be kept | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-blameless-reviews">19.1</a> |
| Actions | Each action with owner, backlog item, due date and how completion will be verified | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-tracking-improvements">19.3</a> |
| Techniques replayed | Adversary techniques to replay in the next purple team | If L1 or L2 | <a href="../chapters/ch19-post-incident-learning.md#sec-tracking-improvements">19.3</a>, <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-purple-teaming">20.2</a> |
| Sharing | Open summary for staff; extract for sector sharing at the right TLP | If relevant | <a href="../chapters/ch19-post-incident-learning.md#sec-sharing-lessons">19.4</a> |
| Follow-up date | When the actions are reviewed | Yes | <a href="../chapters/ch19-post-incident-learning.md#sec-tracking-improvements">19.3</a> |



**Example entry.** “Contributing factor: the assistant retrieved product reviews, which any customer can write, into the same context as its instructions; the change that added reviews was not assessed as a new trust boundary” (Section 19.6).

---

← [Appendix A — Worked Incidents on the Reference Scenario](appendix-a-worked-incidents.md) · [Contents](../../README.md) · [Appendix C — Detection Specification and Coverage](appendix-c-detection-specification-and-coverage.md) →
