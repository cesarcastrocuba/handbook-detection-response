← [3. Cyber Threat Intelligence](ch03-cyber-threat-intelligence.md) · [Contents](../../README.md) · [5. Security Telemetry Architecture](ch05-security-telemetry-architecture.md) →

<a id="sec-ir-readiness"></a>

# 4. Incident Response Readiness

The quality of a response is largely decided before the incident starts. When an intrusion is discovered at three in the morning, there is no time to agree who is in charge, what counts as serious, which lawyer to call or how to talk securely if email is compromised. Organizations that have settled these questions in advance respond in hours; those that have not spend the first day organizing themselves while the adversary continues. Incident response readiness is the set of decisions, documents, arrangements and tools that make a fast, coordinated response possible. This chapter covers the incident response policy and plan, the roles and on-call arrangements that staff a response, the severity and classification scheme that drives escalation, the retainers, insurance and legal arrangements that bring in outside help, and the out-of-band communication and tooling that keep responders working when normal systems cannot be trusted. It deepens the monitoring and response overview in [Section 13.7.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7_1) and the incident roles in [Section 14.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3), and connects to the cyber resilience practices of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The incident response plan exists but has not been read, updated or exercised for years.
> - Nobody can say who has authority to isolate systems, call in outside responders or notify regulators.
> - Security and reliability incidents use different severity scales and different processes.
> - The organization depends on email and chat that an adversary could read or disable during an incident.
> - Insurance, retainers and legal counsel have been arranged separately and never tested together.

> [!TIP]
>
> ### Key Takeaway
>
> Prepare the response before it is needed: a short policy that grants authority, a plan that people can use under stress, roles staffed on a sustainable rota, one severity scale shared with reliability operations, outside help contracted and aligned with insurance and counsel, and communication channels and tools that work when the normal ones are compromised — then exercise all of it.

<a id="sec-ir-policy-plan"></a>

## 4.1 Policy and Plan

Readiness starts with documents, but the documents are only as good as the decisions they record and the use people make of them. Many organizations have an incident response plan written for an audit, long and generic, which nobody opens during an incident. This section describes the hierarchy of documents from policy to runbooks, what each should contain and how to keep them usable. <a href="#fig-4-1">Figure 4.1</a> shows the incident response document hierarchy.



<a id="fig-4-1"></a>

![The incident response document hierarchy](../../assets/diagrams/rendered/ch04-documents.png)

*Figure 4.1: The incident response document hierarchy*



<a id="sec_4_1_1"></a>

### 4.1.1 The Incident Response Policy

**Definition.** The incident response policy is a short document, approved by leadership, that establishes the incident response capability, its scope and the authority of those who run it.

**Purpose.** The policy gives responders the mandate to act, including actions that disrupt business, without seeking permission during an incident.

**What it includes.** Scope and constituency; the definition of a security incident; the authority to declare incidents and to take containment actions; the obligation of staff and suppliers to report suspected incidents and cooperate; the roles accountable for response, notification and communication; requirements for preservation of evidence; and the requirement to maintain, exercise and review the plan.

**Why it is needed.** In the first hours of an incident, responders must isolate systems, disable accounts and engage outsiders. Without a pre-approved mandate, each action waits for a manager who may not be available.

A policy should fit on two or three pages. Its most important content is the authority model: who may declare an incident, who may isolate which classes of systems, who may engage the retainer firm, and who decides on notification and public communication. These decisions have business consequences, so the policy should be approved at executive level, ideally by the same body that sets impact tolerances. A policy that grants authority only to the CISO creates a single point of failure; delegation to incident commanders on rota avoids it.

<a id="sec_4_1_2"></a>

### 4.1.2 The Incident Response Plan

**Definition.** The incident response plan describes how the organization prepares for, detects, analyses, contains, recovers from and learns from incidents, and who does what at each stage.

**Purpose.** The plan coordinates people across security, IT, the business, legal and communications so that they act together rather than separately.

**What it includes.** The response lifecycle aligned with NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span> or ISO/IEC 27035; roles and responsibilities; the severity and classification scheme; declaration and escalation procedures; communication channels and cadence; criteria for engaging outside help; notification decision points; evidence handling; recovery coordination with business continuity; and post-incident review.

**Why it is needed.** Without a plan, each incident is organized from scratch, and the organization’s response depends on who happens to be present.

The plan should be written for people under stress. That means short sections, checklists rather than prose where possible, decision tables, contact details and diagrams of the response structure. A good test is whether a newly appointed incident commander could use it at night without help. ISO/IEC 27035-2:2023 provides guidelines for planning and preparing for incident response and is a useful reference for content; NIST SP 800-61 Revision 3 places the plan within the <span data-source="nist-csf-2">CSF 2.0</span> functions, linking it to governance and recovery.

<a id="sec_4_1_3"></a>

### 4.1.3 Playbooks and Runbooks

**Definition.** Playbooks describe the response to a specific type of incident, such as ransomware or account takeover; runbooks give step-by-step technical instructions for specific tasks, such as isolating an endpoint or revoking cloud credentials.

**Purpose.** Playbooks and runbooks translate the general plan into concrete actions for the incidents and tasks the organization is most likely to face.

**What it includes.** Playbooks for the priority scenarios, with triggers, key decisions, roles, communication and notification points; runbooks for common technical tasks, with commands, tools, prerequisites and checks; and links between playbooks, runbooks and automation.

**Why it is needed.** The plan cannot describe every incident type in detail without becoming unreadable. Playbooks and runbooks hold the detail where it is needed.

<a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a> describes playbooks in depth and <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> describes their automation. For readiness, the important point is the hierarchy: the policy grants authority, the plan coordinates, playbooks guide decisions for specific incidents and runbooks guide tasks. Each level should reference the others rather than repeat them. The CISA incident and vulnerability response playbooks published for United States federal agencies are a useful public example of structure, even for organizations outside their scope.

<a id="sec_4_1_4"></a>

### 4.1.4 Integration With Continuity and Crisis Management

**Definition.** Integration with continuity and crisis management is the alignment of the incident response plan with business continuity, disaster recovery and the organization’s crisis management arrangements.

**Purpose.** Integration ensures that a security incident that becomes a business crisis moves smoothly into the structures designed for crises.

**What it includes.** Shared definitions of when an incident becomes a crisis; escalation from the incident commander to the crisis management team; alignment of recovery priorities with important business services and impact tolerances; joint use of business continuity procedures such as offline tills; and common communication arrangements.

**Why it is needed.** Severe incidents, such as ransomware affecting stores, are both security incidents and business crises. Two plans that do not fit together create conflicting command structures.

The operational resilience practices in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) define important business services, impact tolerances and continuity arrangements. The incident response plan should use them directly. For example, if the impact tolerance for store sales is two hours of offline tills, the plan should state at which point an incident affecting store systems escalates to the crisis management team and which continuity procedures it triggers. <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> covers recovery and <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> covers crisis management and communication.

<a id="sec_4_1_5"></a>

### 4.1.5 Maintaining the Documents

**Definition.** Document maintenance is the regular review and update of the incident response policy, plan, playbooks and runbooks.

**Purpose.** Maintenance keeps the documents accurate as people, systems, suppliers and regulations change.

**What it includes.** An owner for each document; scheduled reviews, at least annually for the plan and more often for contact details; updates after every exercise and significant incident; version control; and availability offline and out of band.

**Why it is needed.** Plans decay quickly. Contact details go out of date within months, systems are replaced and suppliers change.

Contact details deserve their own process. A monthly automated check of phone numbers and on-call entries, and a quarterly confirmation from external contacts such as the retainer firm, insurer and regulators’ reporting channels, catches most decay. Documents should be stored in version control or a document system with history, and copies should be available where responders can reach them if the main systems are unavailable, including on paper for the most critical pages.

**Example.** The reference retailer’s incident response plan had been written in 2019 for a certification audit. It ran to 48 pages, named three people who had since left, referred to a ticketing system that had been replaced and had never been exercised. Its severity scale differed from the one used by site reliability engineering. The CISO decided to replace it with a two-page policy approved by the executive committee, a plan of about 14 pages with checklists, and playbooks for the priority scenarios.

> [!WARNING]
>
> ### Common Pitfall
>
> The audit plan. An incident response plan is written to satisfy an auditor: long, generic and stored in a compliance tool. During a real incident nobody opens it, and responders improvise. Write the plan for a tired incident commander at night: short, with checklists and contact details, tested in exercises and available out of band.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who holds authority for disruptive containment actions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Executive approval for each action | Small organization; actions rarely needed | Strong control; slow at night and weekends |
> | Delegated to incident commander by asset class | Rota of trained incident commanders; defined impact tolerances | Fast action; requires clear limits and training |
> | Pre-authorized automation for defined cases | Mature detections with high precision | Fastest; risk of disruption from false positives |

<a id="sec-ir-roles-on-call"></a>

## 4.2 Roles and On-Call

A response is only as good as the people who run it. Clear roles prevent confusion, duplication and gaps; a sustainable on-call ensures that the right people are reachable at any hour. This section describes the incident command structure, the roles beyond security, how to staff the rota and how to prepare people for their roles. <a href="#fig-4-2">Figure 4.2</a> shows the incident command structure for a significant incident.



<a id="fig-4-2"></a>

![The incident command structure for a significant incident](../../assets/diagrams/rendered/ch04-roles.png)

*Figure 4.2: The incident command structure for a significant incident*



<a id="sec_4_2_1"></a>

### 4.2.1 The Incident Commander

**Definition.** The incident commander is the person who leads the response to an incident, coordinates the people involved and makes or escalates decisions.

**Purpose.** A single commander ensures that the response has direction and that decisions are taken rather than debated.

**What it includes.** Declaring and classifying the incident; assembling the response team; setting objectives and priorities; assigning tasks; managing the communication cadence; making containment decisions within delegated authority; escalating decisions beyond it; and handing over or closing the incident.

**Why it is needed.** Incidents attract many capable people, each with views. Without a commander, they investigate in parallel, duplicate effort and disagree about priorities.

The incident commander coordinates rather than investigates. A senior engineer who is the best investigator should usually not be commander, because the role requires attention on the whole response rather than on technical detail. The incident command practice described in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3), derived from emergency management, applies to security incidents with few changes. The main differences are confidentiality, since security incidents may involve insiders or legal privilege, and the need for evidence preservation.

<a id="sec_4_2_2"></a>

### 4.2.2 The Response Team

**Definition.** The response team is the group of people assigned to an incident under the incident commander, each in a defined role.

**Purpose.** Defined roles let people work in parallel without confusion about responsibilities.

**What it includes.** A technical lead who directs investigation and containment; investigators and forensic analysts; a scribe who keeps the timeline and decision log; a communications lead for internal and external messages; liaisons to affected business units and IT teams; an intelligence analyst for adversary context; and, for larger incidents, a deputy commander and a planning role for shift changes.

**Why it is needed.** Incidents need many activities at once: investigation, containment, communication, documentation and business coordination. One person cannot do them all.

The scribe is the most often omitted and most valuable role. A timeline and decision log kept in real time supports the response, notifications, insurance claims, legal proceedings and the post-incident review. The scribe need not be a security specialist. Large incidents also need a planning function that thinks ahead to the next shift, prepares handovers and anticipates resource needs, because responders absorbed in the present rarely do.

<a id="sec_4_2_3"></a>

### 4.2.3 Roles Beyond Security

**Definition.** Roles beyond security are the people from legal, privacy, communications, human resources, the business and executive leadership who take part in significant incidents.

**Purpose.** Involving them early ensures that legal, regulatory, customer and employee consequences are handled alongside the technical response.

**What it includes.** Legal counsel for privilege, contracts, law enforcement and litigation risk; the data protection officer for personal data breaches; communications for customers, media and staff; human resources for insider cases and staff welfare; business owners for impact decisions; the payment provider and card brands’ processes for payment incidents; and an executive sponsor for decisions beyond the incident commander’s authority.

Each role beyond security brings its own decisions to the response, as the table summarizes.

<a id="tbl-4-1"></a>



Table 4.1: Roles beyond security in incident response

| Role | Responsible for |
|:---|:---|
| Legal counsel | Privilege, contracts, law enforcement and litigation risk |
| Data protection officer | Personal data breach assessment and notification |
| Communications | Messages to customers, media and staff |
| Human resources | Insider cases and staff welfare |
| Business owners | Impact decisions, such as taking a service offline |
| Payment provider and card brands | Their processes for payment incidents |
| Executive sponsor | Decisions beyond the incident commander’s authority |



**Why it is needed.** Many of the hardest decisions in an incident — whether to notify, what to tell customers, whether to pay a ransom, whether to involve police — are not technical.

These roles should be named in the plan with deputies, and the people should know they hold them. Legal and privacy contacts, in particular, need to understand the regulatory clocks: personal data breaches under the General Data Protection Regulation must normally be reported to the supervisory authority within 72 hours of the organization becoming aware of them, and significant incidents under <span data-source="eu-directive-2022-2555">NIS2</span> require an early warning within 24 hours. <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> covers these obligations in detail.

<a id="sec_4_2_4"></a>

### 4.2.4 Staffing the Rota

**Definition.** The incident response rota is the schedule that ensures incident commanders and key responders are reachable at all times.

**Purpose.** A rota makes availability predictable and shares the load fairly.

**What it includes.** Primary and secondary incident commanders; technical responders by domain, such as endpoint, identity and cloud; escalation contacts for legal, communications and executives; rules for handover and swaps; compensation; and rest after call-outs.

**Why it is needed.** Without a rota, the same few people are called for every incident, and an incident at a holiday weekend finds nobody available.

<a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> discussed sustainable on-call. For incident response, a rota of at least five or six incident commanders allows each to be on call no more than one week in five or six. Incident commanders can be drawn from beyond the security team: experienced reliability engineers and IT managers often make good commanders for security incidents with some additional training. Using the same paging platform as reliability operations allows joint incidents to page the right people without a second tool.

<a id="sec_4_2_5"></a>

### 4.2.5 Training and Preparing Responders

**Definition.** Responder preparation is the training and practice that equip people to perform their incident roles.

**Purpose.** Preparation ensures that people can perform their roles under stress and that the organization does not depend on a few experienced individuals.

**What it includes.** Incident commander training; technical training on investigation and containment tools; briefings for roles beyond security; shadowing of real incidents; participation in tabletop and technical exercises; and refresher training after changes in plans or tools.

**Why it is needed.** Roles that are only performed during real incidents are performed badly. Practice builds the habits that hold up under pressure.

Shadowing is an effective and cheap form of training: a new incident commander shadows an experienced one for several incidents before taking the role. Exercises, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, provide practice for rare and severe scenarios. Executives and roles beyond security benefit most from short tabletop exercises that walk through their decisions, such as notification and public communication, with realistic time pressure.

**Example.** At the reference retailer, the CISO had personally led every significant incident, often with the same two senior analysts. The new arrangement created a rota of six incident commanders — three from security operations, two senior site reliability engineers and the IT operations manager — each on call one week in six with a secondary from the same pool. Named deputies were assigned for legal, the data protection officer, communications and human resources. Each incident commander completed a two-day training course and shadowed at least two incidents before their first week as primary.

> [!WARNING]
>
> ### Common Pitfall
>
> The hero commander. One experienced person leads every significant incident. The response depends on their availability and their memory, and they burn out. Train a rota of incident commanders, including from reliability and IT operations, and give each person practice through shadowing and exercises before they need it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who serves as incident commander for security incidents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security staff only | Large security team; confidentiality concerns dominate | Deep security knowledge; small rota; burnout risk |
> | Mixed pool with reliability and IT | Shared incident process with reliability operations | Larger rota; strong command skills; needs security training |
> | External commander from retainer firm | Rare severe incidents; small internal team | Experienced leadership; slower start; less context |

<a id="sec-ir-severity-classification"></a>

## 4.3 Severity and Classification

How an incident is classified determines who is involved, how quickly and with what authority. A good scheme is simple enough to apply in minutes and consistent enough that different people reach the same answer. This section describes severity levels, incident categories, the relationship with reliability operations’ scale, links to regulatory thresholds and how to adjust classification as an incident develops. <a href="#fig-4-3">Figure 4.3</a> shows severity levels and the escalation each triggers.



<a id="fig-4-3"></a>

![Severity levels and the escalation each triggers](../../assets/diagrams/rendered/ch04-severity.png)

*Figure 4.3: Severity levels and the escalation each triggers*



<a id="sec_4_3_1"></a>

### 4.3.1 Severity Levels

**Definition.** Severity levels are a small set of ranked categories that express the actual or potential impact of an incident and drive the response.

**Purpose.** Severity determines the urgency, the people involved, the communication cadence and the escalation to leadership.

**What it includes.** Typically four levels, from a minor incident handled by the on-duty analyst to a severe incident affecting important business services or large volumes of sensitive data; criteria for each level based on impact on services, data, customers, money and reputation; the response expected at each level; and who may declare and change severity.

**Why it is needed.** Without a severity scheme, every incident is either treated as an emergency, exhausting the team, or as routine, delaying the response to serious ones.

Severity criteria should refer to business impact rather than to technical details. A malware infection on one laptop is minor; the same malware on a domain controller may be severe, because of what it could lead to. Criteria should therefore include potential as well as actual impact, and the scheme should allow classification on incomplete information, erring towards higher severity early and downgrading as facts emerge.

<a id="sec_4_3_2"></a>

### 4.3.2 Incident Categories

**Definition.** Incident categories classify incidents by type, such as malware, unauthorized access, data exposure, denial of service, fraud or insider misuse.

**Purpose.** Categories select the relevant playbook, route the incident to the right specialists and support analysis of trends.

**What it includes.** A short list of categories aligned with the playbooks; mapping to external taxonomies where reporting requires them; secondary attributes such as affected business service, data types and adversary class; and rules for incidents that fit several categories.

**Why it is needed.** Categories connect the incident to the knowledge the organization has prepared for it, and allow the organization to learn which types of incident are increasing.

The list should be short — around ten categories — and practical. Elaborate taxonomies, such as the reference incident classification taxonomy maintained by ENISA and the CSIRT community, are useful for reporting and sharing but are often too detailed for first classification. A practical approach uses a short internal list and maps it to external taxonomies when reporting.

AI systems need a place in the scheme without a separate taxonomy. The retailer adds an AI attribute to its existing categories instead of new categories: a data breach through an assistant is still a data breach, but the attribute routes the case to the AI product owner and the machine learning platform team, records which model, prompt version and tools were involved, and lets incident data show how often AI is part of an incident (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>). The same attribute reminds the incident commander that the feature’s kill switch is a containment option, and that a serious incident report under the <span data-source="eu-regulation-2024-1689">AI Act</span> must be considered if the system is high-risk (<a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>).

<a id="sec_4_3_3"></a>

### 4.3.3 One Scale With Reliability Operations

**Definition.** A shared severity scale is a single set of severity levels used for both security and reliability incidents.

**Purpose.** A shared scale lets the organization compare incidents, staff a single incident process and handle incidents whose cause is unclear.

**What it includes.** Common levels and impact criteria; security-specific attributes such as confidentiality and evidence handling; a single declaration process; and shared paging and incident tooling.

**Why it is needed.** Many incidents begin without a known cause: an outage might be a failed change or a denial-of-service attack. Two scales force an early and often wrong choice about which process applies.

<a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> described the relationship between security and reliability operations. A shared scale is the most concrete expression of it. The scale’s impact criteria can be the same — impact on important business services, customers and revenue — with security adding criteria for data exposure and adversary presence. Confidentiality needs special handling: a security incident involving a suspected insider may need a restricted channel even though it uses the shared severity scale.

<a id="sec_4_3_4"></a>

### 4.3.4 Regulatory and Contractual Thresholds

**Definition.** Regulatory and contractual thresholds are the criteria at which an incident triggers an obligation to notify an authority, a customer or a partner.

**Purpose.** Linking these thresholds to classification ensures that notification decisions are considered early rather than discovered late.

**What it includes.** Personal data breach criteria under <span data-source="eu-regulation-2016-679">GDPR</span>; significant incident criteria under <span data-source="eu-directive-2022-2555">NIS2</span> and national implementing laws; payment card industry obligations to the acquirer and card brands; contractual notification duties to business customers and partners, as described in [Section 13.7.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7_3); and the people responsible for each decision.

Each external obligation has its own threshold and decision owner, as the table summarizes.

<a id="tbl-4-2"></a>



Table 4.2: Regulatory and contractual thresholds and their decision owners

| Obligation | Threshold | Decision owner |
|:---|:---|:---|
| GDPR | Personal data breach | Data protection officer with legal counsel |
| NIS2 and national law | Significant incident | Incident commander with legal counsel |
| Payment card obligations | Suspected compromise of card data | Payment owner with the acquirer |
| Contracts | Incidents affecting business customers and partners | Legal counsel with contract owners |



**Why it is needed.** Notification clocks often start when the organization becomes aware of an incident, not when the investigation ends. Late recognition of a threshold can turn an incident into a compliance failure.

Classification should include a simple question at each severity review: could this incident meet a notification threshold? If the answer is possibly, the legal and privacy roles are engaged and the clock is recorded. <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes how to make and document notification decisions. The point for readiness is that the classification scheme, the plan and the roles must make these questions routine.

<a id="sec_4_3_5"></a>

### 4.3.5 Reclassification and Closure

**Definition.** Reclassification is the change of an incident’s severity or category as facts emerge; closure is the formal end of the response with conditions met.

**Purpose.** Reclassification keeps the response proportionate; closure ensures that incidents end cleanly with follow-up actions recorded.

**What it includes.** Regular severity reviews during the incident; criteria and authority for upgrading and downgrading; notification of stakeholders when severity changes; closure criteria such as containment confirmed, eradication verified and recovery complete; and scheduling of the post-incident review.

**Why it is needed.** Incidents change. An apparently minor phishing case can reveal a compromise; an apparent intrusion can turn out to be an authorized test. Without reclassification, the response is either excessive or inadequate.

Closure criteria matter because incidents that are never formally closed drain attention, and those closed too early leave adversaries in place. For significant incidents, closure should require a period of enhanced monitoring with no sign of adversary activity, confirmation by the technical lead and the incident commander, and a scheduled post-incident review. <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> describes how to run that review.

**Example.** The reference retailer replaced its separate security and reliability severity scales with one four-level scale. Level 1 covers incidents threatening an important business service beyond its impact tolerance or large-scale personal data exposure; level 2 covers confirmed adversary presence on crown jewels or impact on a service within tolerance; level 3 covers contained incidents with limited impact; level 4 covers minor events. Security adds two attributes: data exposure and confidentiality. Nine incident categories map to the playbooks, and every level 1 and level 2 review includes the question of notification thresholds.

> [!WARNING]
>
> ### Common Pitfall
>
> Severity by symptom. Analysts classify by the alert’s technical label — malware, phishing, suspicious login — rather than by what it could lead to. A phishing click that gave access to an administrator’s session is classed as minor. Classify by actual and potential business impact, start high when uncertain and review severity at a fixed cadence.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how security and reliability incidents are classified.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate scales | Teams rarely interact; very different impact models | Simple for each team; confusion in joint incidents |
> | One scale with security attributes | Shared incident process and tooling | Consistent; requires agreement on impact criteria |
> | One scale, separate confidential track | Insider and legal cases need restricted handling | Consistent with confidentiality; more process |

<a id="sec-ir-retainers-insurance-legal"></a>

## 4.4 Retainers, Insurance and Legal Privilege

Few organizations can handle a severe incident with internal staff alone. They need outside responders, forensic specialists, lawyers and, often, the support of an insurer. Arranging these relationships in the middle of an incident wastes hours and can conflict with insurance terms. This section describes incident response retainers, cyber insurance, legal counsel and privilege, law enforcement and how to align all of them.

<a id="sec_4_4_1"></a>

### 4.4.1 Incident Response Retainers

**Definition.** An incident response retainer is a pre-arranged contract with an external firm to provide incident response services on demand, with agreed response times and rates.

**Purpose.** A retainer gives fast access to experienced responders and forensic specialists without negotiating a contract during an incident.

**What it includes.** Response time commitments for remote and on-site support; pre-paid or committed hours; scope of services such as forensics, malware analysis, recovery support and negotiation; onboarding of the firm to the organization’s environment; pre-approved tool deployment; and the option to use unused hours for exercises or assessments.

**Why it is needed.** Severe incidents need skills and capacity that internal teams rarely have. Contracting at the time of need costs days.

Onboarding is what makes a retainer useful. A firm that already knows the organization’s architecture, has accounts on its platforms and has tested its tools in the environment starts work in hours rather than days. Many retainers allow unused hours to be spent on readiness assessments, tabletop exercises or threat hunts, which keeps the relationship active and the firm familiar with the environment.

<a id="sec_4_4_2"></a>

### 4.4.2 Cyber Insurance

**Definition.** Cyber insurance is a policy that covers some of the costs of cyber incidents, such as response, recovery, business interruption, notification, liability and sometimes extortion.

**Purpose.** Insurance transfers part of the financial risk of severe incidents and often provides access to response services.

**What it includes.** Coverage for first-party costs, such as investigation, recovery and business interruption, and third-party costs, such as liability and regulatory proceedings where insurable; exclusions, such as war and state-sponsored attacks under some policies; panel firms for response, legal and negotiation services; notification requirements to the insurer; and security requirements as conditions of cover.

**Why it is needed.** Severe incidents can cost far more than annual security budgets. Insurance makes those costs survivable, but only if the terms are understood and followed.

The terms of a cyber insurance policy shape the response. Many policies require prompt notification to the insurer, the use of panel firms or the insurer’s consent before engaging others, and the insurer’s agreement before costs are incurred. An organization that engages its own retainer firm without checking may find the costs uncovered. Insurance terms should therefore be part of the plan: who notifies the insurer, how quickly, and which firms are approved.

<a id="sec_4_4_3"></a>

### 4.4.3 Legal Counsel and Privilege

**Definition.** Legal counsel in incident response advises on legal obligations and risks; legal privilege, where it applies, protects certain communications and documents from disclosure.

**Purpose.** Counsel helps the organization meet its obligations and manage litigation and regulatory risk; privilege, where available, allows frank investigation.

**What it includes.** Internal legal and external counsel with incident experience; advice on notification obligations, contracts and law enforcement; direction of investigations where privilege is sought; handling of communications with regulators, customers and the public; and guidance on documentation.

**Why it is needed.** Incidents create legal exposure: regulatory investigations, claims from customers and partners, and disputes with suppliers. Early legal advice reduces that exposure.

The availability and scope of privilege vary significantly between jurisdictions, and courts in some jurisdictions have required disclosure of forensic reports that were prepared mainly for business rather than legal purposes. Organizations should not assume that involving counsel automatically protects a report. The arrangement should be designed with counsel in each relevant jurisdiction before an incident: whether counsel engages the forensic firm, how reports are structured and who receives them. Privilege should never be used to delay notifications or to hide facts from regulators.

<a id="sec_4_4_4"></a>

### 4.4.4 Law Enforcement and Authorities

**Definition.** Engagement with law enforcement and authorities is the reporting of incidents to police, national cybersecurity agencies and other public bodies, and cooperation with their investigations.

**Purpose.** Engagement supports the prosecution of criminals, gives access to intelligence and assistance, and meets reporting obligations.

**What it includes.** Contacts at national police cybercrime units and the national CSIRT; criteria for reporting crimes; cooperation procedures, including evidence sharing; the relationship with regulatory notification; and considerations for extortion cases.

**Why it is needed.** Many incidents are crimes. Law enforcement may have intelligence about the adversary, decryption keys from disrupted operations or the ability to seize infrastructure.

Decisions about involving law enforcement belong to legal counsel and executives, guided by the plan. In ransomware cases, early contact with authorities can provide information about the group involved and sanctions risks: paying a ransom to a sanctioned entity may itself be unlawful. The national CSIRT, designated under <span data-source="eu-directive-2022-2555">NIS2</span> in each European Union member state, can also provide assistance and is often the recipient of mandatory notifications.

<a id="sec_4_4_5"></a>

### 4.4.5 Aligning Outside Help

**Definition.** Alignment of outside help is the coordination of retainers, insurance, legal counsel and authorities so that they work together during an incident.

**Purpose.** Alignment avoids conflicts, such as an insurer refusing to cover a firm the organization engaged, and delays from sequential decisions.

**What it includes.** A retainer firm on the insurer’s panel or pre-approved by the insurer; counsel familiar with the retainer firm and the insurer’s processes; a single sequence in the plan for engaging them; contact details and contract references available out of band; and joint exercises.

**Why it is needed.** Each outside party has its own procedures. Discovering conflicts during an incident costs time and money.

The simplest test of alignment is a tabletop exercise in which the organization calls each party, at least in simulation, in the order the plan describes. Questions that surface — whether the insurer must approve the retainer firm, whether counsel must engage it, who pays for what — can then be resolved calmly. Many organizations discover that their retainer firm, chosen by security, is not on the panel of their insurer, chosen by finance.

**Example.** The reference retailer had a cyber insurance policy arranged by finance and an incident response retainer arranged by IT two years apart. A review found that the retainer firm was not on the insurer’s panel and that the policy required the insurer’s consent before engaging non-panel firms. At renewal, the retailer chose a retainer firm on the insurer’s panel, with 200 pre-paid hours, remote response within four hours and on-site response within 24 hours, and agreed with external counsel a standard engagement letter for forensic work. Unused hours fund an annual tabletop exercise and a compromise assessment.

> [!WARNING]
>
> ### Common Pitfall
>
> Outside help in conflict. Security contracts a retainer firm, finance buys insurance and legal has its own preferred counsel, and nobody checks that they fit together. During an incident, the insurer refuses to cover the retainer firm’s fees. Align retainer, insurer and counsel before an incident, write the engagement sequence into the plan and test it in a tabletop.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how external incident response capacity is arranged.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No retainer; rely on insurer’s panel | Small organization; insurance with strong panel | Low fixed cost; firm unfamiliar with environment |
> | Retainer aligned with insurer’s panel | Mid-sized organization with insurance | Fast, onboarded response; costs covered |
> | Retainer plus internal forensic capability | Large organization; frequent incidents | Fast and deep; highest cost |

<a id="sec-ir-oob-tooling"></a>

## 4.5 Out-of-Band Communication and Tooling

During a severe incident, the organization’s own systems may be unavailable or under the adversary’s control. Email may be read, chat may be monitored, identity systems may be compromised and documentation may be encrypted. Responders need ways to communicate and work that do not depend on the systems they are investigating. This section describes out-of-band communication, access, tooling, evidence preservation and documentation. <a href="#fig-4-4">Figure 4.4</a> shows out-of-band communication and tooling when corporate systems cannot be trusted.



<a id="fig-4-4"></a>

![Out-of-band communication and tooling when corporate systems cannot be trusted](../../assets/diagrams/rendered/ch04-out-of-band.png)

*Figure 4.4: Out-of-band communication and tooling when corporate systems cannot be trusted*



<a id="sec_4_5_1"></a>

### 4.5.1 Out-of-Band Communication

**Definition.** Out-of-band communication is a means for responders to communicate that is independent of the organization’s normal communication systems and identity infrastructure.

**Purpose.** It allows responders to coordinate securely when normal channels are unavailable or may be monitored by the adversary.

**What it includes.** A separate collaboration or chat service with accounts not tied to the corporate identity provider; strong authentication with hardware security keys; a conference bridge; phone trees and contact lists on paper and personal devices; criteria for switching to out-of-band channels; and regular tests.

**Why it is needed.** Adversaries in ransomware and espionage incidents have been known to read incident response emails and chats and adapt their actions. An identity provider compromise can lock everyone out.

The out-of-band environment should be small, simple and tested. It needs accounts for the incident response rota, key roles beyond security, the retainer firm and counsel. Its independence from the corporate identity provider is the critical design point: if responders sign in through the same identity provider that the adversary controls, the channel is not out of band. Quarterly tests, in which each account holder signs in and posts a message, keep accounts alive and people familiar with them.

<a id="sec_4_5_2"></a>

### 4.5.2 Emergency Access

**Definition.** Emergency access is the pre-arranged means for responders to access systems when normal access paths are unavailable or untrusted.

**Purpose.** It allows investigation and recovery to proceed when identity systems or administrative tools are compromised.

**What it includes.** Break-glass accounts for critical systems, stored securely with use alerting; access to cloud tenants independent of the corporate identity provider; local administrator credentials managed by a dedicated tool; physical access arrangements for data centres and stores; and procedures to rotate emergency credentials after use.

**Why it is needed.** An adversary who has compromised identity infrastructure can lock out responders or monitor their use of administrative accounts.

Break-glass accounts are themselves high-value targets. They need strong protection, such as hardware security keys stored in a safe, alerting on every use, and regular checks that they work. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-privileged-access) describes privileged access design; readiness ensures that the emergency paths exist, are known to the rota and have been tested. A break-glass account that has never been used is likely to fail when it is needed.

<a id="sec_4_5_3"></a>

### 4.5.3 Response Tooling

**Definition.** Response tooling is the set of tools and environments responders use to investigate, contain and recover from incidents.

**Purpose.** Prepared tooling lets responders act immediately rather than procuring and deploying tools during an incident.

**What it includes.** Endpoint detection and response with remote investigation and isolation; forensic collection tools; secure analysis workstations isolated from the corporate network; jump kits with laptops, storage, cables and adapters; cloud forensic accounts; case management; and pre-approved scripts for common containment tasks.

**Why it is needed.** Procuring and deploying tools during an incident costs days and may alert the adversary.

Tools should be deployed and tested before they are needed. Remote forensic collection should be possible from any endpoint and server class, including store systems. A forensic account in each cloud provider, with permissions to snapshot and copy resources, allows evidence to be preserved quickly. <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> describes forensic tooling in detail; for readiness, the measure is whether responders can collect evidence from each crown jewel within an agreed time.

<a id="sec_4_5_4"></a>

### 4.5.4 Evidence Preservation

**Definition.** Evidence preservation is the collection and protection of data that may be needed to understand an incident, support legal action or meet regulatory obligations.

**Purpose.** Preservation ensures that facts can be established after the incident and that evidence will be accepted where needed.

**What it includes.** Log retention long enough for investigation; procedures for collecting volatile data such as memory before containment; integrity protection such as hashing; chain-of-custody records; secure evidence storage; and legal hold procedures.

**Why it is needed.** Containment and recovery actions, such as reimaging systems, destroy evidence. Without preparation, organizations often cannot say what happened.

The tension between speed of recovery and preservation of evidence should be resolved in advance. For each class of system, the plan should state what must be collected before containment, such as memory and disk images of a compromised server, and what can be sacrificed for speed. Log retention is a telemetry decision covered in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>; investigations often need months of history because dwell times can be long. <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> describes forensic acquisition and chain of custody.

<a id="sec_4_5_5"></a>

### 4.5.5 Documentation During Incidents

**Definition.** Incident documentation is the real-time record of facts, actions and decisions during an incident.

**Purpose.** Documentation supports the response, notifications, legal and insurance processes, and learning.

**What it includes.** A timeline of events; a decision log with rationale and the person deciding; actions taken and by whom; evidence collected; communications sent; and status reports.

**Why it is needed.** Memories fade and conflict. Regulators, insurers, courts and the post-incident review all depend on an accurate record.

Documentation should be kept in the case management system or, if that is unavailable, in the out-of-band environment, by the scribe. Templates for the timeline, decision log and status reports should be ready in both places. Decisions should be recorded with the information available at the time, which protects responders who made reasonable choices on incomplete facts and helps the post-incident review focus on learning rather than blame.

**Example.** The reference retailer’s responders had used corporate email and chat for every incident. The new arrangements created an out-of-band collaboration tenant with 40 accounts for the rota, roles beyond security, the retainer firm and counsel, using hardware security keys, and printed contact cards for the incident commanders. Four break-glass accounts for the identity provider and cloud tenants were stored in safes at two locations, with alerts on use. Three jump kit laptops, prepared with forensic tools and kept off the corporate domain, were placed at headquarters and the main distribution centre.

> [!WARNING]
>
> ### Common Pitfall
>
> Out of band in name only. The organization sets up an incident chat channel but its accounts sign in through the corporate identity provider. When the identity provider is compromised, the channel is either unavailable or visible to the adversary. Make out-of-band communication independent of corporate identity and test sign-in to it every quarter.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the out-of-band communication arrangement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Phone bridge and contact lists only | Small organization; simple incidents | Cheap; weak for documentation and file sharing |
> | Separate collaboration tenant with independent identity | Mid-sized or larger organization | Full collaboration out of band; small running cost and tests |
> | Retainer firm’s platform | Firm provides a secure environment | No internal effort; dependency on the firm’s availability |

<a id="sec-ir-worked-example"></a>

## 4.6 Worked Example — Writing the Incident Response Plan

**Context and constraints.** The <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> baseline had found that the reference retailer’s incident response plan had never been exercised, and <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>’s operating model had introduced a hybrid service with an MDR provider and an internal on-call. The plan had to work for the internal rota, the provider, roles beyond security and outside parties, and had to meet the retailer’s <span data-source="eu-directive-2022-2555">NIS2</span> obligations as an important entity in its member state, <span data-source="eu-regulation-2016-679">GDPR</span> and its payment card industry obligations. The CISO wanted it in place and exercised within three months, before the peak trading season.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-4-3"></a>



Table 4.3: Options considered for writing the incident response plan

| Option | Approach | Main drawback |
|:---|:---|:---|
| Update the 2019 plan | Correct names, systems and severity scale | Fast; keeps a long, generic structure nobody used |
| Adopt a public template | Base the plan on a published template and <span data-source="nist-sp-800-61r3">NIST SP 800-61</span> Rev. 3 | Good structure; generic, not tied to the retailer’s services |
| Write from scenarios | Build the plan from the priority scenarios, authority model and impact tolerances, using <span data-source="iso-iec-27035-2">ISO/IEC 27035-2</span> and NIST SP 800-61 Rev. 3 for structure | More effort; needs input from executives and many teams |



**Outcome.** The retailer wrote the plan from its scenarios. A two-page policy, approved by the executive committee, delegated containment authority to incident commanders by asset class, matching the pre-authorized actions agreed with the MDR provider. The plan of 14 pages had a one-page response structure, the shared four-level severity scale, a declaration checklist, the engagement sequence for retainer, insurer and counsel, a notification decision table, and links to six initial playbooks for the priority scenarios. Each role had a one-page card. The plan was tested in a three-hour executive tabletop exercise based on ransomware spreading from a supplier’s remote access to store servers during a weekend sale. <a href="#fig-4-5">Figure 4.5</a> shows the path from scenarios and authority to plan, playbooks and exercise.



<a id="fig-4-5"></a>

![From scenarios and authority to plan, playbooks and exercise](../../assets/diagrams/rendered/ch04-plan.png)

*Figure 4.5: From scenarios and authority to plan, playbooks and exercise*



**Costs and measures.** Writing the policy, plan, role cards and first playbooks took about 35 person-days over eight weeks, plus a day of the executive committee’s time for review and the tabletop. In the tabletop, the time from first alert to declaration of a level 1 incident was 95 minutes, mainly because participants debated whether the plan’s criteria were met; after the criteria were simplified, a second tabletop two months later reached declaration in 20 minutes. Three months after publication, the plan’s first real use, a credential stuffing attack on customer accounts declared at level 2, followed the plan without improvisation, and the notification decision was recorded within six hours.

**Failure scenario.** In the second tabletop, the facilitator introduced an inject in which the corporate identity provider was compromised. The out-of-band tenant had been set up with accounts that signed in through the corporate identity provider for convenience. Participants could not reach the out-of-band channel in the scenario, and the exercise stalled. The tenant was reconfigured with its own identity and hardware security keys for every account, a quarterly sign-in test was added to the rota’s duties, and the identity provider compromise inject became a standard part of tabletop exercises.

> [!NOTE]
>
> ### Review Checklist — Incident Response Readiness
>
> - □ A short incident response policy, approved at executive level, delegates authority for declaration and containment.
> - □ The plan is short, uses checklists and decision tables, and is available out of band and on paper.
> - □ Playbooks exist for the priority scenarios, and runbooks for common containment tasks.
> - □ The plan is integrated with business continuity, impact tolerances and crisis management.
> - □ A rota of trained incident commanders, with secondaries, covers every hour.
> - □ Roles beyond security — legal, privacy, communications, HR, business owners — are named with deputies.
> - □ One severity scale is shared with reliability operations and includes notification threshold checks.
> - □ Retainer, insurer and counsel are aligned, and the engagement sequence is written and tested.
> - □ Out-of-band communication and emergency access are independent of corporate identity and tested quarterly.
> - □ Evidence collection before containment is defined per system class, and the scribe keeps a decision log.

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- An incident response plan is only as good as the decisions it records and the use people make of it.
- Clear roles and a sustainable on-call make sure the right people are reachable at any hour.
- A severity scheme must be simple enough to apply in minutes and consistent across the people who apply it.
- Retainers, insurance and legal privilege bring outside responders, forensic specialists and lawyers that few organizations can do without.
- During a severe incident the organization’s own systems may be unavailable or controlled by the adversary, so out-of-band communication must be independent.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Who should hold authority for disruptive containment actions, and how can it be delegated (<a href="#sec-ir-policy-plan">Section 4.1</a>)?
2.  Who should serve as incident commander for security incidents (<a href="#sec-ir-roles-on-call">Section 4.2</a>)?
3.  How should security and reliability incidents be classified (<a href="#sec-ir-severity-classification">Section 4.3</a>)?
4.  Why should a retainer be aligned with the insurer’s panel (<a href="#sec-ir-retainers-insurance-legal">Section 4.4</a>)?
5.  In writing the plan, why did the tabletop stall when the identity provider was compromised, and how was the out-of-band tenant reconfigured (<a href="#sec-ir-worked-example">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- International Organization for Standardization. *ISO/IEC 27035-1:2023 Information technology — Information security incident management — Part 1: Principles and process*. ISO, 2023.
- International Organization for Standardization. *ISO/IEC 27035-2:2023 Information technology — Information security incident management — Part 2: Guidelines to plan and prepare for incident response*. ISO, 2023.
- Cybersecurity and Infrastructure Security Agency. *Federal Government Cybersecurity Incident and Vulnerability Response Playbooks*. CISA, 2021.
- European Union Agency for Cybersecurity (ENISA). *Good Practice Guide for Incident Management*. ENISA, 2010.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016. Chapter 14, “Managing Incidents”.
- Forum of Incident Response and Security Teams. *Computer Security Incident Response Team (CSIRT) Services Framework*. Version 2.1, 2019.

<!-- /library -->

---

← [3. Cyber Threat Intelligence](ch03-cyber-threat-intelligence.md) · [Contents](../../README.md) · [5. Security Telemetry Architecture](ch05-security-telemetry-architecture.md) →
