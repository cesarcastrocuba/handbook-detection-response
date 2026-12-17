← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Detection and Response Foundations](../chapters/ch01-detection-and-response-foundations.md) →

<a id="B_sec_the_incident_responder__8b30c91e07"></a>

# The Incident Responder and SOC Lead Roles

Two roles carry most of the responsibility for detection and response. The security operations lead — often called the SOC lead or head of security operations — is accountable for the function as a whole: its people, services, platforms, providers and performance, every day of the year. The incident responder — in its senior form, the incident commander — is accountable for bringing each significant incident to a safe end: understanding it, containing it, coordinating the people involved and handing over to recovery and learning. In small organizations one person may hold both roles; in larger ones they are distinct and work closely together. Both work between communities: analysts and engineers who know the telemetry and the techniques, and executives, lawyers, communicators, business owners and suppliers who must make decisions during an incident. The rest of this handbook describes the knowledge these roles apply; this section describes how the roles work.

<a id="B_sec_responsibilities_and_ac_ad9fd88f69"></a>

## Responsibilities and Accountabilities

The security operations lead is responsible for:

<div class="rc2-list-group">

1.  **Operating model.** Define the function’s services, sourcing, team structure, shifts and service levels, and manage the MDR provider and retainer (Chapters <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a> and <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a>).
2.  **Threat-informed priorities.** Maintain the threat profile and make sure intelligence turns into detections, hunts and control changes (<a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>).
3.  **Readiness.** Own the incident response policy and plan, the roles, the on-call rota and the out-of-band arrangements, and keep them exercised (Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> and <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a>).
4.  **Visibility.** Sponsor the telemetry architecture and detection engineering practice, and the coverage they provide across the estate (Chapters <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a>–<a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a>).
5.  **Operations.** Run triage, investigation, case management and automation with quality and sustainable workloads (Chapters <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a> and <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a>).
6.  **Learning and measurement.** Make sure every significant incident and exercise leads to verified improvement, and report the capability to executives with honest measures (Chapters <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">19</a> and <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a>).
7.  **Evolution.** Maintain the roadmap, platforms, skills and partnerships that keep the capability current (Chapters <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> and 23).

</div>

The incident responder and incident commander are responsible for:

<div class="rc2-list-group">

1.  **Declaration and severity.** Decide when an alert or report becomes an incident, set its severity and convene the right people (<a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>).
2.  **Investigation and scope.** Direct the investigation, keep the timeline and fact sheet, and decide when scope is sufficient (Chapters <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a> and <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a>).
3.  **Containment and recovery.** Choose and authorize containment, eradication and recovery actions within delegated authority, weighing evidence, business impact and adversary awareness (Chapters <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> and <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a>).
4.  **Coordination.** Run the incident bridge, brief the crisis team and coordinate with legal, communications, business owners, suppliers and providers (<a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a>).
5.  **Obligations.** Record the moment of awareness and start the notification process on time (<a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>).
6.  **Closure.** Confirm recovery criteria, hand over open actions and make sure the incident is reviewed (Chapters <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> and 19).

</div>

The security operations lead is accountable for the effectiveness of detection and response, not for preventing every incident. Control owners own their controls, system owners own their systems and the risks they accept, and executives own crisis decisions. The roles’ job is to make attacks visible quickly, to stop them safely, and to make sure the organization learns.

<a id="B_sec_working_with_security_a_d062b84c71"></a>

## Working With Security Architecture, Delivery, Legal and Communications

Most of the impact of these roles comes through other people. Security architects design the controls and the telemetry and recovery capabilities that operations relies on; delivery and platform teams build and run the systems that must be monitored and contained; legal counsel and the data protection officer decide on notification and privilege; communications speaks for the organization; business owners decide on disruption. The following allocation is consistent with the security architect role in the *Security Architecture Handbook*, the product security engineer role in the *Secure Software Delivery Handbook* and the governance chapters of the architecture trilogy (R responsible, A accountable, C consulted, I informed).

<a id="tbl-0-7"></a>



Table 0.7: Allocation of detection and response activities

| Activity | SOC lead | Incident commander | Security architect | Delivery or platform team | Legal and DPO | Communications |
|:---|:---|:---|:---|:---|:---|:---|
| Threat profile and detection priorities | A, R | C | C | I | I | I |
| Telemetry requirements for a new system | R | I | A | C | C | I |
| Incident declaration and severity | I | A, R | I | I | I | I |
| Containment of a production service | C | A | C | R | I | I |
| Notification assessment and filing | C | R | I | I | A | C |
| Public and customer statements | I | C | I | I | C | A, R |
| Post-incident review and actions | A | R | C | C | C | I |
| Detection and response roadmap | A, R | C | C | C | I | I |



Two boundaries cause the most confusion. With security architecture, the architect decides which controls and logs a design needs and the SOC lead states what operations needs to detect and contain; when a design cannot provide the telemetry a crown jewel needs, the gap is resolved in the design, not discovered in an incident. With delivery and platform teams, the incident commander decides that a service must be contained, and the owning team carries out the change, because they know how to do it safely; neither should improvise the other’s part during an incident.

<a id="B_sec_working_with_providers__0bf6281724"></a>

## Working With Providers and the Business

The hybrid model described in this handbook depends on partners. The MDR provider covers nights and may contain within pre-authorized limits; the retainer provides forensics, surge capacity and independent review; the insurer sets conditions; suppliers hold access and data. The security operations lead manages these relationships through service levels, regular quality sampling, joint exercises and contracts that secure data and detection content. The incident commander knows how to reach each partner at any hour and what each may do without asking.

The business is a partner too. Store operations, distribution centres, customer service, finance and human resources take part in incidents and own decisions that only they can make, such as accepting the disruption of isolating a store region or pausing payments to a supplier. The roles build these relationships in calm, through tabletops and agreed delegations, so that they work under pressure.

<a id="B_sec_detection_and_response__b7ee9137cb"></a>

## Detection and Response at Different Speeds

These roles work at several rhythms at once. At the speed of an alert, the work is mostly indirect: detections, enrichment and automation tuned by the team do their job, and analysts triage within service levels. At the speed of an incident, the incident commander has minutes to hours to decide on containment and notification. At the speed of a week, the team reviews closed cases, tunes detections, runs hunts and meets providers. At the speed of a quarter, the security operations lead reviews the scorecard, runs purple team weeks and exercises, and updates the roadmap.

Balancing these rhythms is the hardest part of both roles. A function that spends all its time on alerts has no time to remove the noise that produces them; an incident commander who never steps away from incidents has no time to prepare for the next one. A good rule of thumb is that analysts spend about a quarter of their time on engineering, and that the security operations lead protects that time even in busy weeks.

<a id="B_sec_competencies_and_career_b425df4ce8"></a>

## Competencies and Career Paths

The roles combine technical depth with judgement under pressure. Both need to understand attack techniques, operating systems, identity, cloud and networks well enough to read telemetry and reason about an adversary’s next step. The incident commander adds calm decision making with incomplete information, clear communication with executives and non-specialists, and knowledge of the legal and regulatory consequences of incidents. The security operations lead adds the skills that make a function work: building teams, managing providers and budgets, setting priorities and reporting honestly.

<a id="tbl-0-8"></a>



Table 0.8: Detection and response career levels

| Level | Typical scope | Distinguishing competencies |
|:---|:---|:---|
| Security analyst | Triage and investigation of alerts | Telemetry, triage questions, case discipline |
| Senior analyst or incident responder | Investigation and response for level 2 and 3 incidents | Scoping, forensics basics, containment, playbooks |
| Incident commander | Level 1 and 2 incidents across the organization | Decision making, coordination, crisis and notification interfaces |
| Security operations lead | The detection and response function | Operating model, providers, budget, measures, executive reporting |



People reach these roles from several directions: analysts who grow through triage, investigation and incident command; detection engineers and hunters with deep technical knowledge; IT operations and site reliability engineers who bring production experience; and, for incident command, experienced managers from other operational disciplines. The retailer’s rota of six incident commanders, drawn from security operations, site reliability engineering and IT operations, shows that the combination of backgrounds is a strength.

<a id="B_sec_anti_patterns_manuscrip_b670639439"></a>

## Anti-Patterns

- **The alert factory.** The function measures itself by alerts handled and tickets closed. Analysts burn out on false positives and real threats hide among them. Measure outcomes and invest in detection quality (Chapters <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a> and <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a>).
- **The hero commander.** One experienced person handles every serious incident and never hands over. The organization depends on their availability, and they burn out. Train a rota of incident commanders and practise handovers (Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> and <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a>).
- **The black-box provider.** The MDR provider’s detections, decisions and data are invisible to the organization. Quality cannot be checked and leaving is expensive. Sample the provider’s work, own the detection content and the data (Chapters <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> and <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a>).
- **The paper plan.** A long incident response plan exists but has never been exercised. The first real incident reveals that contacts, access and authority are missing. Keep the plan short and exercise it regularly (Chapters <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> and 20).
- **The rebuild reflex.** Compromised systems are wiped immediately to restore service. Evidence is lost and the adversary’s entry and scope remain unknown. Capture evidence first and decide explicitly when to sacrifice it (Chapters 14 and 15).
- **The blame review.** Post-incident reviews look for the person who clicked or misconfigured. People hide mistakes and the conditions that caused them remain. Review blamelessly and fix the conditions (<a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>).

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Detection and Response Foundations](../chapters/ch01-detection-and-response-foundations.md) →
