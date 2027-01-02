← [The Incident Responder and SOC Lead Roles](../front-matter/incident-responder-soc-lead-roles.md) · [Contents](../../README.md) · [2. The Security Operations Operating Model](ch02-security-operations-operating-model.md) →

<a id="sec-detection-response-foundations"></a>

# 1. Detection and Response Foundations

Every organization that runs information systems will, sooner or later, be attacked successfully. Controls fail, people make mistakes, suppliers are compromised and attackers find weaknesses nobody knew existed. Detection and response is the discipline that deals with what happens next: noticing that something is wrong, understanding what it is, limiting the damage, removing the attacker, restoring normal operation and learning from the event. It is not a product or a team but a capability that combines people, telemetry, processes and decisions across the organization. This chapter lays the foundations for the rest of the book: why prevention alone is not enough, the lifecycle of detection and response, the adversary models that shape it, its relationship with reliability operations, and how to measure it. It extends the detection, response and audit overview in [Section 13.7 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7) and the operational resilience practices in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience), and relies on the controls designed in the *Security Architecture Handbook* and the delivery practices of the *Secure Software Delivery Handbook*.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The organization has security tools but cannot say how quickly it would notice and contain an intrusion.
> - Security operations and IT operations work separately and meet only during major incidents.
> - Leadership asks how good detection and response is, and nobody has a convincing answer.
> - A detection and response programme is being started or reorganized.
> - The organization’s view of attackers is a list of malware names rather than a model of how intrusions unfold.

> [!TIP]
>
> ### Key Takeaway
>
> Treat detection and response as a capability that assumes prevention will fail: model how attackers actually operate, collect the telemetry that reveals their behaviour, organize the lifecycle from preparation to learning, work with reliability operations rather than beside them, and measure the capability by how quickly and completely it finds and contains real intrusions, not by the number of alerts it produces.

<a id="sec-prevention-not-enough"></a>

## 1.1 Why Prevention Is Not Enough

Security investment has long favoured prevention: firewalls, authentication, hardening, secure code. Prevention is essential, and the sibling books describe it in depth. But no set of preventive controls is complete, and an organization that only prevents has no way of knowing when prevention has failed. This section explains why detection and response are needed alongside prevention and what they add. <a href="#fig-1-1">Figure 1.1</a> shows prevention, detection and response as complementary layers.



<a id="fig-1-1"></a>

![Prevention, detection and response as complementary layers](../../assets/diagrams/rendered/ch01-layers.png)

*Figure 1.1: Prevention, detection and response as complementary layers*



<a id="sec_1_1_1"></a>

### 1.1.1 The Limits of Prevention

**Definition.** The limits of prevention are the reasons why preventive controls, however well designed, cannot stop every attack.

**Purpose.** Understanding these limits justifies investment in detection and response and shapes where it focuses.

**What it includes.** Unknown vulnerabilities in software and products; misconfigurations introduced by change; legitimate credentials stolen through phishing or from suppliers; insiders acting within their access; attacks on suppliers and the software supply chain; and the trade-offs between security and usability that leave some paths open by design.

**Why it is needed.** Organizations that assume their controls are complete tend to discover intrusions late, often from a third party such as a customer, a payment card network or the attacker.

The limits are structural rather than temporary. Every new feature, supplier and integration adds paths that controls must cover, and attackers need only one that is not. Even where controls are strong, they are designed for known threats; novel techniques and abuse of legitimate functions pass through them. Detection and response accept this and ask a different question: given that some attacks will succeed, how quickly can we know and act?

<a id="sec_1_1_2"></a>

### 1.1.2 Assume Breach

**Definition.** Assume breach is a stance that treats a successful intrusion as a planning assumption and designs detection, containment and recovery accordingly.

**Purpose.** The stance focuses attention on what an attacker can do after initial access, which is where detection and response add most value.

**What it includes.** Asking what an attacker who controls a given component can reach next; placing telemetry on the paths between components; designing containment points; rehearsing response; and testing assumptions through exercises and adversary emulation.

**Why it is needed.** Most of the damage in serious incidents occurs after initial access, during the attacker’s movement towards valuable systems and data; that phase is the window in which detection can change the outcome.

The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-assume-breach-blast-radius) applies assume breach to design: limiting blast radius, separating recovery identity, building isolated recovery environments. This book applies it to operations: making sure that the movement an attacker must make is visible, that someone is watching, and that they can act in time. The two applications depend on each other; a design without telemetry cannot be defended, and telemetry without containment points only records the damage.

Assume breach also changes how a team talks about success. A quarter with no detected incidents is not automatically a good quarter; it may mean the controls are working, or it may mean the telemetry is blind. The retailer now reports detection coverage next to incident counts, so that a quiet period prompts the question of whether anything could have been seen at all.

<a id="sec_1_1_3"></a>

### 1.1.3 What Detection Adds

**Definition.** Detection is the capability to identify, from telemetry and reports, that malicious or unauthorized activity is occurring or has occurred.

**Purpose.** Detection turns an invisible intrusion into a known event that can be investigated and contained.

**What it includes.** Collection of security-relevant telemetry; analytics and rules that identify suspicious behaviour; threat hunting for what rules miss; reports from employees, customers, partners and researchers; and triage that separates real incidents from noise.

**Why it is needed.** Without detection, the length of an intrusion is set by the attacker, and the organization learns of it only when the damage becomes visible.

Detection is probabilistic. No set of rules sees everything, and every rule trades missed attacks against false alarms. The goal is not perfect detection but detection good enough, early enough, on the paths that matter most. <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> describes how detections are engineered and tested; Chapters <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a> to 10 cover each telemetry domain.

<a id="sec_1_1_4"></a>

### 1.1.4 What Response Adds

**Definition.** Response is the set of actions taken after detection to understand, contain, eradicate and recover from an incident, and to communicate about it.

**Purpose.** Response limits the impact of an incident and restores normal operation as quickly and safely as possible.

**What it includes.** Triage and investigation; containment actions such as isolating hosts and revoking credentials; eradication of the attacker’s access and tools; recovery of systems and data; communication with leadership, customers, regulators and partners; and post-incident learning.

**Why it is needed.** Detection without response only produces knowledge of damage; the value of detection is realized when response acts on it quickly and correctly.

Response is where technical work meets business decisions. Isolating a store’s systems stops an attack but also stops sales; revoking all employee sessions contains a credential theft but interrupts work. Response therefore needs prepared decisions, clear authority and an understanding of impact tolerances, which <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> and Part IV develop.

<a id="sec_1_1_5"></a>

### 1.1.5 Balancing Investment

**Definition.** Investment balance is the allocation of security effort between prevention, detection, response and recovery according to risk.

**Purpose.** A balanced allocation avoids both the false comfort of prevention-only spending and the futility of detecting attacks that could easily have been prevented.

**What it includes.** Risk scenarios and the controls that address each phase; estimates of how detection and response reduce loss for each scenario; gaps where no layer is effective; and periodic rebalancing as threats and controls change.

**Why it is needed.** Organizations often over-invest in one layer, typically prevention tools or a large monitoring platform, while leaving gaps that attackers exploit.

The risk scenarios of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-risk-based-architecture), such as store ransomware and account takeover fraud, provide a common basis. For each scenario, the question is which layer reduces loss most for the next unit of investment. For ransomware that spreads from a supplier’s remote access, earlier detection of lateral movement can reduce loss as much as another preventive control, because it shortens the time the attacker has before encryption.

**Example.** The reference retailer’s security architecture programme had invested heavily in prevention: phishing-resistant employee sign-in, tokenized payments, segmented store networks and a supplier access gateway. Yet in the year before the detection and response programme, three of its five most serious incidents were discovered by outsiders: a payment card network reported suspected card skimming on a marketing page, a customer reported a fraudulent order from an account taken over by credential stuffing, and a supplier reported that its own compromise had exposed a shared credential. Each had been active for weeks.

> [!WARNING]
>
> ### Common Pitfall
>
> Prevention as proof. Leadership treats a list of preventive controls as evidence that the organization is secure, and detection budgets are cut. Intrusions continue unseen until someone outside reports them. Measure how intrusions are discovered; if outsiders find most of them, detection is underfunded whatever the prevention spend.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the next unit of security investment goes for a major risk scenario.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | More prevention | Clear, preventable entry path; known technique | Fewer intrusions on that path; no help when prevention fails |
> | Better detection | Attacker activity after entry is observable; long dwell times today | Earlier discovery; needs analysts and response to act |
> | Better response and recovery | Detection exists but containment or restore is slow | Lower impact per incident; does not reduce frequency |

<a id="sec-dr-lifecycle"></a>

## 1.2 The Detection and Response Lifecycle

Detection and response follow a lifecycle that starts long before an incident and continues after it is closed. This section describes the lifecycle used throughout the book, its relationship to the <span data-source="nist-csf-2">NIST Cybersecurity Framework</span> and to the incident response guidance of NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span>, and the activities in each phase. <a href="#fig-1-2">Figure 1.2</a> shows the detection and response lifecycle aligned with CSF 2.0 functions.



<a id="fig-1-2"></a>

![The detection and response lifecycle aligned with CSF 2.0 functions](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.2: The detection and response lifecycle aligned with CSF 2.0 functions*



<a id="sec_1_2_1"></a>

### 1.2.1 From Phases to a Continuous Cycle

**Definition.** The detection and response lifecycle is the sequence of activities — preparation, detection and analysis, containment, eradication and recovery, and post-incident learning — through which an organization handles incidents, repeated continuously.

**Purpose.** A shared lifecycle gives everyone involved a common language and makes gaps in the capability visible.

**What it includes.** Preparation before incidents; detection and analysis when signals appear; containment to limit spread; eradication of the attacker’s presence; recovery of affected services; and learning that feeds back into preparation and prevention.

**Why it is needed.** Without a shared model, teams focus on the phase they own and neglect hand-offs; preparation and learning, which make the other phases work, are skipped under pressure.

Earlier incident response models presented these phases as a linear sequence for each incident. In practice, phases overlap: containment begins while investigation continues, and recovery of one system proceeds while another is still being cleaned. The lifecycle is better seen as a set of activities that run in parallel during an incident and as a cycle across incidents, with each one improving the next.

<a id="sec_1_2_2"></a>

### 1.2.2 NIST SP 800-61 Revision 3 and CSF 2.0

**Definition.** NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span>, published in 2025, presents incident response recommendations as a community profile of the <span data-source="nist-csf-2">NIST Cybersecurity Framework 2.0</span>, mapping incident response activities to the framework’s functions.

**Purpose.** Aligning with this guidance connects detection and response to the organization’s broader cybersecurity risk management and reporting.

**What it includes.** The CSF 2.0 functions Govern, Identify, Protect, Detect, Respond and Recover; incident response recommendations for each; the view that preparation is spread across Govern, Identify and Protect; and the emphasis on continuous improvement across all functions.

**Why it is needed.** Treating incident response as a separate process, disconnected from governance and risk management, leaves it underfunded and poorly integrated with the rest of security.

The revision replaced the earlier four-phase incident response life cycle with this framework-aligned view. For an organization that already reports to its board using CSF 2.0, as the reference retailer does, this alignment means that detection and response measures appear in the same structure as other cybersecurity outcomes. ISO/IEC 27035 offers a comparable process view for organizations that structure their work around ISO standards.

<a id="sec_1_2_3"></a>

### 1.2.3 Preparation

**Definition.** Preparation is everything done before an incident to make detection and response effective.

**Purpose.** Preparation determines how fast and how well the organization can act when an incident occurs.

**What it includes.** Policies, plans and playbooks; roles, on-call and authority; telemetry and detection coverage; tools and access for responders; relationships with external parties such as retainers, insurers and authorities; training and exercises; and knowledge of the environment, including asset inventories and service dependencies.

**Why it is needed.** Most delays in real incidents come from missing preparation: logs that were not collected, access that responders did not have, decisions that nobody was authorized to take.

Preparation is easy to neglect because it produces no visible incidents. It is also the phase where most of the cost of a capability is incurred and most of its value is decided. Part I of this book is largely about preparation, and Chapter 20 describes how exercises test it.

Preparation is also where the cheapest gains hide. Agreeing in advance who may isolate a store server, who may disable a customer account in bulk and who speaks to the payment provider removes hours of negotiation from the first night of an incident, and none of it requires new tooling.

<a id="sec_1_2_4"></a>

### 1.2.4 Detection, Analysis and Response

**Definition.** Detection and analysis identify and understand potential incidents; containment, eradication and recovery limit and reverse their effects.

**Purpose.** These activities are where the capability acts on real threats.

**What it includes.** Alert triage and investigation; scoping of affected systems, identities and data; classification and severity; containment decisions and actions; eradication of persistence; restoration and validation of services; and communication throughout.

**Why it is needed.** The speed and accuracy of these activities determine the impact of each incident.

Analysis is the step that most often takes longer than expected. An alert shows one event; understanding an incident requires reconstructing what the attacker did before and after, across hosts, identities and cloud services. Good telemetry, case management and forensic readiness, described in Parts II and III, shorten this step more than any other investment.

<a id="sec_1_2_5"></a>

### 1.2.5 Learning and Improvement

**Definition.** Post-incident learning is the review of incidents, near misses and exercises to identify improvements in prevention, detection, response and recovery.

**Purpose.** Learning turns each incident into a lasting improvement of the capability.

**What it includes.** Blameless post-incident reviews; root cause and contributing factor analysis; actions with owners and dates; updates to detections, playbooks and controls; and tracking of whether improvements are made and effective.

**Why it is needed.** Without learning, organizations repeat the same incidents and the same response failures.

Learning connects detection and response to the other security disciplines. A detection gap leads to a new telemetry source or rule; a containment delay leads to a new playbook or automation; a root cause in code or configuration leads to a change in the delivery system, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-runtime-protection) describes. <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> covers learning in depth.

**Example.** The reference retailer’s incident response plan, written years earlier, described a linear four-phase process owned by the IT service desk, with security consulted when needed. It did not mention telemetry, external retainers or regulatory notification, and no exercise had tested it. The new programme adopted the CSF 2.0-aligned lifecycle of NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span>, assigned ownership of each activity, and reported detection and response measures alongside the other CSF outcomes on the board scorecard.

> [!WARNING]
>
> ### Common Pitfall
>
> All response, no preparation. The organization buys an incident response retainer and considers itself ready. When an incident occurs, the retainer’s responders find no logs, no asset inventory and no one authorized to isolate systems. Invest in preparation first; external responders amplify a prepared organization and can do little for an unprepared one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the reference model for the detection and response lifecycle.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Linear incident phases | Small organization; occasional incidents | Simple; neglects preparation and parallel work |
> | NIST SP 800-61 Rev. 3 aligned with <span data-source="nist-csf-2">CSF 2.0</span> | CSF used for risk reporting | Integrated with governance and reporting; broader scope to manage |
> | ISO/IEC 27035 | ISO-based management system | Fits certification; less tied to CSF reporting |

<a id="sec-adversary-models"></a>

## 1.3 Adversary Models

Detection and response are only as good as their understanding of the adversary. Organizations that think of attacks as individual malware samples or indicators chase artefacts that attackers change easily. Organizations that model how attackers operate — their goals, techniques and constraints — can detect behaviour that persists across campaigns. This section introduces the models used throughout the book. <a href="#fig-1-3">Figure 1.3</a> shows the intrusion as a sequence of tactics, with detection opportunities at each step.



<a id="fig-1-3"></a>

![The intrusion as a sequence of tactics, with detection opportunities at each step](../../assets/diagrams/rendered/ch01-intrusion.png)

*Figure 1.3: The intrusion as a sequence of tactics, with detection opportunities at each step*



<a id="sec_1_3_1"></a>

### 1.3.1 Threat Actors and Their Goals

**Definition.** A threat actor is an individual or group that carries out attacks; threat actors differ in motivation, capability and persistence.

**Purpose.** Knowing which actors are likely to target the organization focuses detection on their methods.

**What it includes.** Financially motivated criminals, including ransomware operators and fraud groups; state-sponsored groups seeking espionage or disruption; hacktivists; insiders; and opportunistic attackers using automated tools.

**Why it is needed.** Different actors use different techniques and pursue different assets; detection tuned for one may miss another.

For a retailer, financially motivated actors dominate: ransomware groups that encrypt stores and distribution centres, card skimming groups that inject scripts into payment pages, fraud groups that take over customer accounts and abuse loyalty points or refunds. <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> builds a threat profile for retail from intelligence sources; this chapter uses the actor types only to frame the models that follow.

<a id="sec_1_3_2"></a>

### 1.3.2 Kill Chains and the Intrusion Lifecycle

**Definition.** A kill chain is a model that divides an intrusion into ordered stages, from reconnaissance to action on objectives, each of which the defender can try to detect or disrupt.

**Purpose.** Kill chains show that an intrusion is a sequence of steps, each offering a chance to detect and stop it.

**What it includes.** Stages such as reconnaissance, weaponization, delivery, exploitation, installation, command and control and actions on objectives in the original model; tactics in later models, such as lateral movement and exfiltration; the observation that defenders need to break only one link; and the idea of measuring how far attackers get before detection.

**Why it is needed.** Treating an intrusion as a single event leads to detection focused only on initial access, where attackers have the most options and defenders the least visibility.

The intrusion kill chain described by Hutchins, Cloppert and Amin in 2011 popularized this view. Later models refined it, recognizing that real intrusions loop through stages repeatedly and that many attacks, such as account takeover, have few stages at all. The lasting lesson is that detection should be spread across the stages, with emphasis where the attacker must perform distinctive actions, such as credential access and lateral movement.

<a id="sec_1_3_3"></a>

### 1.3.3 MITRE ATT&CK;

**Definition.** <span data-source="mitre-attack">MITRE ATT&CK;</span> is a publicly available knowledge base of adversary tactics, techniques and procedures observed in real intrusions, organized in matrices for enterprise, mobile and industrial control systems.

**Purpose.** ATT&CK; gives defenders a common vocabulary for describing attacker behaviour and for mapping detection coverage.

**What it includes.** Tactics, which are the adversary’s goals at each stage; techniques and sub-techniques, which are how those goals are achieved; procedure examples from named groups and software; data sources that can reveal each technique; and mitigations.

**Why it is needed.** Without a common vocabulary, intelligence reports, detection rules and test results cannot be compared or combined.

ATT&CK; is often misused as a checklist to be filled: an organization counts the techniques it has a rule for and reports a coverage percentage. Coverage of a technique is not binary, techniques differ greatly in relevance and many cannot be detected reliably by a single rule. Used well, ATT&CK; helps prioritize the techniques most relevant to the organization’s threat profile and test whether detections for them work, as Chapters <a href="ch06-detection-engineering.md#sec-detection-engineering">6</a> and <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> describe. <span data-source="mitre-d3fend">MITRE D3FEND</span> and Engage complement it with defensive techniques and adversary engagement.

<a id="sec_1_3_4"></a>

### 1.3.4 The Pyramid of Pain

**Definition.** The Pyramid of Pain, described by David Bianco in 2013, ranks types of indicators by how much it costs an adversary to change them when defenders detect them.

**Purpose.** The pyramid shows which detections last and which are easily evaded.

**What it includes.** From bottom to top: hash values, IP addresses, domain names, network and host artefacts, tools, and tactics, techniques and procedures; with the observation that detecting higher levels imposes more cost on the attacker.

The higher a detection sits on the pyramid, the more it costs the attacker to evade it, as the table shows.

<a id="tbl-1-1"></a>



Table 1.1: The pyramid of pain: indicator levels and the attacker’s cost of changing them

| Level | Example | Cost to the attacker of changing it |
|:---|:---|:---|
| Hash values | Hash of a ransomware binary | Trivial: recompile or repack |
| IP addresses | Address of a command-and-control server | Easy: move to new infrastructure |
| Domain names | Domain used for phishing | Simple: register another |
| Network and host artefacts | A distinctive user agent or registry key | Annoying: change the tooling configuration |
| Tools | A specific remote administration tool | Challenging: find or build another tool |
| Tactics, techniques and procedures | Credential dumping followed by lateral movement | Tough: change how the attacker operates |



**Why it is needed.** Detection programmes built mostly on indicator lists, such as hashes and IP addresses, are easily evaded and generate work without lasting protection.

Indicators still have value: they are cheap to deploy, useful for scoping an incident and sometimes the only information available. But a mature detection programme spends most of its engineering effort on behaviour — how attackers move, escalate and persist — because behaviour changes slowly. The retailer’s detection engineering programme in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> uses the pyramid to classify its rules and track the share based on behaviour.

<a id="sec_1_3_5"></a>

### 1.3.5 Insider and Fraud Models

**Definition.** Insider and fraud models describe attacks by people with legitimate access, or by outsiders using legitimate functions, where malicious intent is shown by patterns rather than by technical exploits.

**Purpose.** These models extend detection to threats that do not look like intrusions.

**What it includes.** Malicious and negligent insiders; misuse of administrative access; abuse of business processes such as refunds, discounts and loyalty points; account takeover using valid credentials; and collusion between insiders and outsiders.

**Why it is needed.** Many of a retailer’s losses come from abuse of legitimate functions, which technical intrusion detection does not see.

Fraud detection is often a separate discipline with its own team and tools. Its overlap with security operations is large: account takeover, refund abuse and loyalty fraud all start with security events such as unusual sign-ins. Sharing telemetry and cases between fraud and security teams, as <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> describes for identity, catches more and duplicates less.

**Example.** The reference retailer’s security team had tracked threats as lists of malware families and indicators from its vendors. The new detection programme built an adversary model around three priority scenarios from the security architecture’s risk analysis: ransomware spreading from supplier access into stores, card skimming on payment pages and account takeover fraud. For each, the team mapped the likely <span data-source="mitre-attack">ATT&CK;</span> techniques and the business abuse patterns, which became the basis of detection priorities.

> [!WARNING]
>
> ### Common Pitfall
>
> ATT&CK; coverage as a score. The SOC reports that it covers 70 percent of ATT&CK; techniques because it has at least one rule mapped to each. Most rules were never tested and many are irrelevant to the organization’s threats. Prioritize techniques by threat profile, test detections against them, and report validated coverage of priority techniques.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary basis for detection priorities.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Indicator feeds | Early stage; little engineering capacity | Quick to deploy; easily evaded; high noise |
> | ATT&CK; techniques, broadly | Mature tooling; wide threat exposure | Common language; risk of chasing coverage numbers |
> | Priority scenarios mapped to techniques | Known risk scenarios; limited capacity | Focused on what matters; may miss unexpected actors |

<a id="sec-secops-reliability"></a>

## 1.4 Security Operations and Reliability Operations

Security incidents and reliability incidents look alike at first. A service slows down, errors rise, customers complain. Whether the cause is a faulty release, an exhausted database or an attacker, the first responders are often the same on-call engineers. This section describes how security operations and reliability operations relate and how to make them work together. <a href="#fig-1-4">Figure 1.4</a> shows one incident process shared by security and reliability operations.



<a id="fig-1-4"></a>

![One incident process shared by security and reliability operations](../../assets/diagrams/rendered/ch01-shared-incidents.png)

*Figure 1.4: One incident process shared by security and reliability operations*



<a id="sec_1_4_1"></a>

### 1.4.1 Two Disciplines, One Production

**Definition.** Security operations detect and respond to malicious activity; reliability operations, often organized as site reliability engineering, keep services available and performant.

**Purpose.** Recognizing what the disciplines share and where they differ allows each to use the other’s strengths.

**What it includes.** Shared production environments and telemetry; on-call practices; incident management processes; post-incident learning; and different goals, adversaries and evidence requirements.

**Why it is needed.** Separate disciplines with separate tools and processes duplicate effort and miss incidents that cross the boundary, such as an attack that causes an outage.

The main difference is the adversary. A reliability incident is caused by failure; a security incident is caused by someone who adapts, hides and returns. That difference affects how evidence is handled, how widely information is shared during the incident and whether a quick fix is enough. Otherwise, the disciplines have much to learn from each other: security operations from reliability engineering’s practices of on-call health, blameless reviews and service level objectives; reliability operations from security’s attention to evidence and to adversarial thinking.

<a id="sec_1_4_2"></a>

### 1.4.2 Shared Telemetry

**Definition.** Shared telemetry is the use of the same logs, metrics, traces and events for reliability and security purposes.

**Purpose.** Sharing telemetry reduces cost and gives both disciplines a fuller picture.

**What it includes.** Common collection pipelines; schemas that serve both uses; access controls for sensitive security data; retention set by the stricter need; and cross-referencing between operational and security views.

**Why it is needed.** Collecting the same data twice into separate platforms doubles cost and leaves each team blind to what the other sees.

Shared telemetry has limits. Security needs some data that reliability does not, such as authentication details and endpoint process events, and must protect it from tampering and broad access. Reliability needs high-volume metrics that security rarely uses. <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> describes a telemetry architecture that shares pipelines while routing each data type to the store that fits its use and cost.

<a id="sec_1_4_3"></a>

### 1.4.3 Shared Incident Management

**Definition.** Shared incident management is a common process and tooling for declaring, coordinating and reviewing incidents, whatever their cause.

**Purpose.** A common process lets incidents move between reliability and security handling without restarting.

**What it includes.** One way to declare an incident; common severity definitions linked to business impact; incident commander and communication roles; escalation to security when malicious cause is suspected; and confidential handling where needed.

**Why it is needed.** An outage that turns out to be an attack should not need a second declaration, a second bridge and a second set of roles.

The handover point matters. When a reliability incident shows signs of malicious activity, the incident commander should bring in security responders, and the incident may move to a restricted channel to avoid tipping off an insider or attacker. The *Solutions Architecture Handbook* describes incident response for solutions in [Section 14.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3); this book extends it for security incidents.

<a id="sec_1_4_4"></a>

### 1.4.4 On-Call and Sustainability

**Definition.** On-call sustainability is the design of rotations, alert volumes and support so that responders remain effective over time.

**Purpose.** Sustainable on-call prevents burnout and the errors that follow from fatigue.

**What it includes.** Rotation sizes; limits on pages per shift; follow-the-sun or hybrid arrangements; compensation and recovery time; and continuous reduction of noisy alerts.

**Why it is needed.** Security operations have high attrition, often driven by alert fatigue and night work; tired analysts miss real incidents.

Reliability engineering has well-established practices for on-call health, such as limiting the number of pages per shift and treating noisy alerts as defects. Security operations can adopt them directly. <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> develops staffing and shifts for the security operations centre.

<a id="sec_1_4_5"></a>

### 1.4.5 Service Level Objectives for Security

**Definition.** Security service level objectives are measurable targets for the detection and response service, such as time to triage high-severity alerts or time to contain confirmed incidents.

**Purpose.** Objectives make expectations explicit and allow the capability to be managed like any other service.

**What it includes.** Objectives per severity; measurement from case records; error budgets or review triggers when objectives are missed; and reporting to stakeholders.

**Why it is needed.** Without objectives, the capability’s performance is judged by anecdote and the last memorable incident.

Objectives should be few and meaningful. Time to acknowledge a critical alert, time to contain a confirmed critical incident and the share of incidents found internally are more useful than dozens of activity measures. <a href="#sec-dr-measures">Section 1.5</a> and <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> cover measurement in depth.

**Example.** The reference retailer’s site reliability team ran a mature on-call with service level objectives and blameless reviews; the security operations team ran a separate ticket queue during business hours. When a denial-of-service attack against the storefront coincided with a release, the two teams worked on separate bridges for two hours before realizing they were handling the same incident. The programme introduced one incident declaration process, common severities and a rule that the incident commander brings in security when malicious activity is suspected.

> [!WARNING]
>
> ### Common Pitfall
>
> Two bridges for one incident. Reliability and security teams each open their own incident for the same event, with different commanders and different stories for leadership. Use one declaration process, one commander and one timeline, with a confidential side channel when the investigation requires it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security and reliability incident management relate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fully separate processes | Very different teams; strict confidentiality needs | Clear ownership; duplicated effort and gaps |
> | Shared process with security escalation | Shared production; mature reliability practice | One declaration and timeline; needs clear handover rules |
> | Merged operations team | Small organization | Efficient; security depth may be thin |

<a id="sec-dr-measures"></a>

## 1.5 Measures of Detection and Response

What gets measured gets managed, and detection and response are often measured badly: by numbers of alerts, tickets or blocked attacks, which say little about whether real intrusions are found and stopped. This section introduces the measures used throughout the book; <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> develops them into a full measurement programme. <a href="#fig-1-5">Figure 1.5</a> shows time measures across the life of an incident.



<a id="fig-1-5"></a>

![Time measures across the life of an incident](../../assets/diagrams/rendered/ch01-time-measures.png)

*Figure 1.5: Time measures across the life of an incident*



<a id="sec_1_5_1"></a>

### 1.5.1 Time Measures

**Definition.** Time measures express how long each part of the detection and response lifecycle takes, such as time to detect, time to contain and dwell time.

**Purpose.** Time measures show how long attackers have to act and where the capability is slow.

**What it includes.** Dwell time from initial compromise to detection; time to detect from first observable activity to alert; time to triage; time to contain; time to recover; and the timestamps in case records needed to compute them.

Each time measure spans a different part of an incident, as the table summarizes.

<a id="tbl-1-2"></a>



Table 1.2: Incident time measures and where each starts and ends

| Measure         | Starts                    | Ends                             |
|:----------------|:--------------------------|:---------------------------------|
| Dwell time      | Initial compromise        | Detection                        |
| Time to detect  | First observable activity | Alert                            |
| Time to triage  | Alert                     | Triage decision                  |
| Time to contain | Incident declaration      | All known access paths contained |
| Time to recover | Containment               | Service restored                 |



**Why it is needed.** Attackers’ impact grows with time; shortening the time from compromise to containment is the most direct way to reduce damage.

Averages mislead. A mean time to detect dominated by many trivial incidents can hide a few intrusions that ran for months. Medians and high percentiles per severity, with the longest cases reviewed individually, give a truer picture. Time measures also depend on knowing when compromise began, which is often established only through investigation and sometimes never.

<a id="sec_1_5_2"></a>

### 1.5.2 Coverage Measures

**Definition.** Coverage measures express how much of the environment and of the relevant attacker behaviour the capability can see and detect.

**Purpose.** Coverage measures reveal blind spots before attackers exploit them.

**What it includes.** Share of assets sending required telemetry; share of crown jewels with full telemetry; validated detection coverage of priority techniques; and coverage of business abuse scenarios.

**Why it is needed.** Fast response to what is seen is of little value if large parts of the environment are unseen.

Coverage must be measured against reality. A log source “connected” to the security platform but not parsed, or sending only a fraction of events, provides no coverage. The retailer’s baseline in section 1.6 found exactly this. Validated coverage, tested by emulating the technique and confirming the alert, is the strongest form.

<a id="sec_1_5_3"></a>

### 1.5.3 Quality Measures

**Definition.** Quality measures express how well detections and investigations perform, such as precision of alerts, accuracy of triage and completeness of investigations.

**Purpose.** Quality measures show whether analysts’ time is spent on real threats and whether incidents are understood fully.

**What it includes.** Share of alerts that are true positives per rule; share of incidents correctly classified at triage; incidents reopened after closure; and findings from post-incident reviews about missed scope.

**Why it is needed.** A capability that produces thousands of false alarms exhausts analysts and hides real incidents among the noise.

Precision per rule is the simplest and most useful quality measure. Rules with very low precision should be tuned, redesigned or retired, and the effort saved redirected to detections of priority techniques. <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> treats alert quality as a property of the detection engineering process.

<a id="sec_1_5_4"></a>

### 1.5.4 Source of Discovery

**Definition.** Source of discovery records how each incident was first identified: by internal detection, internal report, external notification or the attacker.

**Purpose.** Source of discovery is a simple, robust indicator of detection maturity.

**What it includes.** Categories such as automated detection, threat hunting, employee report, customer report, partner or supplier notification, law enforcement or regulator notification, and attacker disclosure such as a ransom note.

**Why it is needed.** An organization that learns of most serious incidents from outsiders has a detection problem, whatever its other measures say.

Source of discovery is hard to game and easy to explain to leadership. Tracking the share of significant incidents found internally, and the dwell time for each source, shows progress in a way that technical coverage numbers cannot.

<a id="sec_1_5_5"></a>

### 1.5.5 Outcome Measures and Business Impact

**Definition.** Outcome measures express the business effect of incidents and of the capability, such as service downtime, data exposed, fraud losses and regulatory consequences.

**Purpose.** Outcome measures connect detection and response to what the business cares about.

**What it includes.** Impact of incidents against impact tolerances of important business services; financial losses; customer and data subjects affected; regulatory notifications and their outcomes; and trends over time.

**Why it is needed.** Leadership funds capabilities that reduce business impact; technical measures alone do not make that case.

The impact tolerances of the important business services — four hours for online ordering, two hours for store sales — provide a natural yardstick. An incident that kept online ordering down for six hours breached its tolerance; one that was contained in 40 minutes did not. Reporting incidents against tolerances links the capability to the board’s resilience goals and to NIS2 continuity duties, as <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> describes.

**Example.** The reference retailer had reported monthly numbers of alerts and blocked emails. The new programme replaced them with five measures: median and 90th percentile time to contain by severity, share of significant incidents found internally, validated coverage of priority techniques, alert precision for the top 50 rules, and parsed, searchable and validated telemetry for crown jewels. Incidents breaching impact tolerances are reported with each significant incident. The first report showed that only two of the previous year’s eight significant incidents had been found internally.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting alerts as success. Monthly reports show millions of events processed and thousands of alerts handled, and leadership concludes that the SOC is busy and therefore effective. Report how quickly real incidents were found and contained, who found them and how much of the environment is covered.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the headline measure for detection and response.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mean time to detect and respond | Simple reporting demanded | Familiar; distorted by trivial incidents |
> | Percentile times by severity plus source of discovery | Enough incidents for statistics | Robust and explainable; needs good case records |
> | Business impact against tolerances | Board impact tolerances in place | Meaningful to leadership; lagging and infrequent |

<a id="sec-dr-worked-example"></a>

## 1.6 Worked Example — The Retailer’s Detection and Response Baseline

**Context and constraints.** Most significant incidents had been discovered externally; section 1.1 describes three of them. The reference retailer’s CISO then commissioned a baseline of its detection and response capability. The security operations team had nine analysts working business hours on weekdays, with a security information and event management (SIEM) platform ingesting about 600 GB a day. A managed security service provider monitored firewall and proxy logs at night. The board wanted a clear view of the capability and a plan within two months, under the <span data-source="eu-directive-2022-2555">NIS2 Directive</span>’s expectations for incident handling and the retailer’s own impact tolerances.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-1-3"></a>



Table 1.3: Options considered for the detection and response baseline

| Option | Approach | Main drawback |
|:---|:---|:---|
| Maturity questionnaire | Self-assessment against a SOC maturity model | Fast; measures processes on paper, not real capability |
| External assessment | Consultancy reviews tools and interviews staff | Independent; expensive; may miss operational detail |
| Evidence-based baseline | Telemetry coverage checks, case record analysis, emulation of priority techniques, interviews | Takes longer; requires access and some engineering effort |



**Outcome.** The retailer chose the evidence-based baseline, run by two senior analysts and a detection engineer with an external facilitator for interviews. They checked telemetry from the 19 crown jewels, analysed case records for the previous year and emulated 30 priority techniques from the three priority scenarios in a controlled way. The baseline found that 54 percent of required log sources for crown jewels were parsed and searchable; 9 of 30 emulated techniques produced an alert; the median time to contain significant incidents was four days, with dwell times measured in weeks for the externally discovered ones; about 92 percent of the 4,200 daily alerts were closed as false positives; and the incident response plan had never been exercised. <a href="#fig-1-6">Figure 1.6</a> shows baseline findings across the lifecycle.



<a id="fig-1-6"></a>

![Baseline findings across the lifecycle](../../assets/diagrams/rendered/ch01-baseline.png)

*Figure 1.6: Baseline findings across the lifecycle*



**Costs and measures.** The baseline took six weeks and about 45 person-days, plus the facilitator’s fees. It led to a 12-month plan of about 1.3 million euros covering telemetry, detection engineering, a 24-hour hybrid operating model, incident response readiness and exercises. Five baseline measures were set as targets for the board scorecard: crown-jewel log sources connected to the SIEM, validated coverage of priority techniques, median time to contain significant incidents, share of significant incidents found internally, and alert precision for the top 50 rules.

**Failure scenario.** Three months later, the telemetry measure showed 88 percent of crown jewel log sources connected. A follow-up emulation in a store found that point-of-sale server logs were arriving but being dropped by a parsing error in the collection pipeline after a vendor update changed the log format; about 30 percent of store events were silently discarded. The measure was redefined from “connected” to “parsed, searchable and validated by a test event”, with a daily synthetic event per source type and an alert when it does not arrive.

> [!NOTE]
>
> ### Review Checklist — Detection and Response Foundations
>
> - □ Detection and response are funded and planned as a capability that assumes prevention will fail.
> - □ Priority risk scenarios define where detection and response must be strongest.
> - □ The lifecycle, aligned with <span data-source="nist-sp-800-61r3">NIST SP 800-61</span> Rev. 3 or ISO/IEC 27035, has owners for every activity.
> - □ Preparation — telemetry, access, authority, retainers, exercises — is assessed before tooling purchases.
> - □ Detection priorities are based on how attackers operate, mapped to <span data-source="mitre-attack">ATT&CK;</span> and to business abuse patterns.
> - □ Most detection engineering effort targets behaviour rather than easily changed indicators.
> - □ Security and reliability incidents share one declaration process, severity scale and timeline.
> - □ On-call arrangements for security responders are sustainable and measured.
> - □ Time measures are reported as percentiles by severity, with source of discovery for each incident.
> - □ Coverage is measured as parsed, searchable and validated telemetry and detections, not connections.

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Prevention is essential, but intrusions still happen, so detection, response and recovery decide how much damage they cause.
- Detection and response follow a lifecycle that starts long before an incident and continues after it is closed.
- Detection priorities should rest on adversaries’ behaviour and techniques, not on artefacts such as indicators that attackers change easily.
- Security and reliability incidents look alike at first, so the two forms of incident management need a defined relationship.
- Counts of alerts, tickets or blocked attacks say little about whether real intrusions are found and stopped in time.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  When should the next unit of investment go to detection or to response and recovery rather than to more prevention (<a href="#sec-prevention-not-enough">Section 1.1</a>)?
2.  What does a reference model such as <span data-source="nist-sp-800-61r3">NIST SP 800-61</span> Rev. 3 aligned with <span data-source="nist-csf-2">CSF 2.0</span> add to linear incident phases (<a href="#sec-dr-lifecycle">Section 1.2</a>)?
3.  What are the trade-offs of indicator feeds, broad <span data-source="mitre-attack">ATT&CK;</span> coverage and priority scenarios mapped to techniques as a basis for detection priorities (<a href="#sec-adversary-models">Section 1.3</a>)?
4.  How should security and reliability incident management relate (<a href="#sec-secops-reliability">Section 1.4</a>)?
5.  In the retailer’s baseline, why was a telemetry measure of 88 percent misleading, and how was it redefined (<a href="#sec-dr-worked-example">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024.
- Bejtlich, R. *The Practice of Network Security Monitoring*. No Starch Press, 2013.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- Hutchins, E. M., Cloppert, M. J. and Amin, R. M. “Intelligence-Driven Computer Network Defense Informed by Analysis of Adversary Campaigns and Intrusion Kill Chains”. Lockheed Martin, 2011.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version.
- Schnepp, R., Vidal, R. and Hawley, C. *Incident Management for Operations*. O’Reilly, 2017.

<!-- /library -->

---

← [The Incident Responder and SOC Lead Roles](../front-matter/incident-responder-soc-lead-roles.md) · [Contents](../../README.md) · [2. The Security Operations Operating Model](ch02-security-operations-operating-model.md) →
