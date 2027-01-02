← [11. Threat Hunting and Deception](ch11-threat-hunting-deception.md) · [Contents](../../README.md) · [13. Automation and Orchestration](ch13-automation-orchestration.md) →

<a id="sec-triage-investigation-case-management"></a>

# 12. Triage, Investigation and Case Management

Detection produces alerts; response begins when someone decides what an alert means and what to do about it. That decision chain — triage, investigation, scoping — is where most of the time between detection and containment is spent, and where many incidents are either caught early or misjudged as minor. Case management holds it together, recording what is known, who is doing what and why decisions were taken. This chapter describes alert triage, investigation methods and timelines, case management, the scoping of incidents and the careful use of AI assistance in investigation. It applies to security the incident roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3) and the production diagnosis practices in [Section 20.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-production-diagnosis), and connects investigation to the availability and recovery concerns of [Section 12.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_4) that shape how far and how fast responders can act.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Analysts triage alerts inconsistently, and similar alerts receive very different treatment.
> - Investigations depend on individual skill, and timelines are reconstructed after the fact.
> - Cases are tracked in a general ticketing tool or in chat, and evidence is scattered.
> - Incidents are contained before their scope is understood, and the adversary returns.
> - AI assistants are being introduced into the security operations workflow, and their limits are unclear.

> [!TIP]
>
> ### Key Takeaway
>
> Make triage consistent with clear questions and enrichment, investigate with explicit hypotheses and a shared timeline, keep every alert, decision and piece of evidence in one case system, scope incidents by behaviours, accounts and data rather than by a few indicators before containing, and use AI assistance to speed analysts up while keeping the decisions and their evidence with people.

<a id="sec-alert-triage"></a>

## 12.1 Alert Triage

Triage decides, for each alert, whether it needs investigation, how urgently and by whom. It is the most repetitive part of security operations and the one that most affects both workload and missed incidents. This section describes the triage process, the questions triage must answer, enrichment, prioritization and the quality of triage decisions. <a href="#fig-12-1">Figure 12.1</a> shows the path from alert to triage decision.



<a id="fig-12-1"></a>

![From alert to triage decision](../../assets/diagrams/rendered/ch12-triage.png)

*Figure 12.1: From alert to triage decision*



<a id="sec_12_1_1"></a>

### 12.1.1 The Triage Process

**Definition.** Alert triage is the initial assessment of an alert to decide whether it represents a potential incident, how severe it might be and what happens next.

**Purpose.** Triage filters and routes alerts so that analyst attention goes where it matters.

**What it includes.** Receipt of the alert with its context; a quick review of the detection’s documentation and the entities involved; enrichment; a disposition such as false positive, benign true positive, suspicious or malicious; escalation to investigation or incident declaration when warranted; and recording of the decision and its reason.

**Why it is needed.** Without consistent triage, outcomes depend on who handles the alert and how busy they are.

Triage should be fast for clear cases and deliberate for ambiguous ones. A well-documented detection, as described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, tells the analyst what the alert means, which false positives are known and what to check. Triage should end with a recorded decision, because dispositions feed the alert quality measures and the detection tuning loop. The service levels in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> — critical alerts triaged within 15 minutes, for example — apply to the start of triage, not to its completion.

<a id="sec_12_1_2"></a>

### 12.1.2 Triage Questions

**Definition.** Triage questions are the standard questions an analyst answers for each alert to reach a disposition.

**Purpose.** Standard questions make triage consistent and teachable.

**What it includes.** What behaviour does the alert describe, and does the evidence show it actually happened? Which user, host, workload or account is involved, and how important is it? Is the activity expected for this entity, for example a known administrator task or an approved tool? What happened immediately before and after on the same entity? Are there related alerts on the same entities? Could this be part of a larger pattern?

**Why it is needed.** Analysts under pressure skip steps. Questions prevent the most common mistakes, such as closing an alert without looking at what happened next.

The question about what happened before and after is the most important and most often skipped. An alert for a suspicious script on a laptop might be closed as a false positive if the script looks benign, but a look at the next ten minutes on the same host might show credential access and a connection to another server. Triage tools that show the surrounding activity on the entity by default, as unified investigation in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> described, make this step cheap.

<a id="sec_12_1_3"></a>

### 12.1.3 Enrichment

**Definition.** Triage enrichment is the automatic addition of context to an alert before or during triage.

**Purpose.** Enrichment saves analysts from looking up context manually and reduces triage time.

**What it includes.** Asset owner, criticality and environment; user role, department, privileged status and employment status; recent alerts on the same entities; threat intelligence matches; geolocation and network owner of addresses; file reputation; and the detection’s documentation and known false positives.

**Why it is needed.** Analysts spend much of their triage time gathering context. Automated enrichment returns that time to judgement.

<a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described enrichment at ingest; triage enrichment adds context that is expensive to compute at ingest, such as recent alert history for an entity or a reputation lookup. <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> describes the automation that performs it. Enrichment should be visible in the alert, not hidden in a separate tool, and should state its source and freshness so analysts can judge its reliability.

<a id="sec_12_1_4"></a>

### 12.1.4 Prioritization

**Definition.** Alert prioritization is the ordering of alerts for triage based on severity, entity importance, confidence and related activity.

**Purpose.** It ensures that the most important alerts are triaged first, especially when volume exceeds capacity.

**What it includes.** Detection severity; criticality of the entities involved, such as crown jewels and privileged accounts; detection confidence from measured precision; correlation with other alerts; and time sensitivity, such as ransomware precursors.

**Why it is needed.** Queues processed in order of arrival bury critical alerts behind routine ones.

Static severity set by the detection author is a starting point, but dynamic prioritization that combines it with entity criticality and precision is better. A medium-severity alert on a domain controller deserves attention before a high-severity alert on a test machine. Risk-based alerting, described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, already combines signals per entity; prioritization applies the same thinking to the queue.

<a id="sec_12_1_5"></a>

### 12.1.5 Triage Quality

**Definition.** Triage quality is the accuracy and consistency of triage decisions.

**Purpose.** Measuring quality catches missed incidents and inconsistent practices.

**What it includes.** Peer review of a sample of closed alerts; review of alerts later linked to incidents; consistency checks across analysts and shifts; calibration sessions where analysts triage the same alerts and compare; and feedback to individuals and detection engineers.

**Why it is needed.** A wrongly closed alert is a missed incident, and nobody may ever know.

Sampling closed alerts is the simplest quality control: each week, a senior analyst reviews a random sample of closed alerts and a targeted sample of alerts closed quickly on high-criticality entities. Alerts that were closed but later found to be part of an incident should always be reviewed, without blame, to learn what was missed. The joint sampling of provider and internal alerts described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> applies the same approach across the hybrid model.

**Example.** The reference retailer’s analysts had triaged alerts from the SIEM queue in order of arrival, with no standard questions, and the MDR provider used its own process. After the detection work in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> reduced volume to about 900 alerts a day, the retailer introduced six standard triage questions shared with the provider, automatic enrichment with asset, identity and alert history, dynamic prioritization by entity criticality and precision, and a weekly review of 30 closed alerts. The first reviews found that 4 percent of closed alerts had been closed without looking at subsequent activity on the entity.

> [!WARNING]
>
> ### Common Pitfall
>
> Closing the alert, not the question. An analyst sees that the flagged script is a known administration tool and closes the alert as benign, without looking at what happened next on the host. The adversary used the tool and moved on. Make “what happened before and after on this entity?” a mandatory triage question and show surrounding activity by default.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how alerts are ordered for triage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Arrival order | Low volume; all alerts handled quickly | Simple; critical alerts can wait behind routine ones |
> | Static severity | Detection severities well calibrated | Better ordering; ignores entity importance |
> | Dynamic priority by severity, entity and precision | Good enrichment and alert quality data | Best ordering; depends on context quality |

<a id="sec-investigation-methods"></a>

## 12.2 Investigation Methods and Timelines

Investigation establishes what happened: how the adversary got in, what they did, what they touched and whether they are still present. It turns a suspicious alert into an understood incident. This section describes investigative reasoning, timelines, pivoting between data sources, evidence handling during investigation and collaboration with outside responders. <a href="#fig-12-2">Figure 12.2</a> shows investigative reasoning towards one timeline.



<a id="fig-12-2"></a>

![Investigative reasoning towards one timeline](../../assets/diagrams/rendered/ch12-investigation.png)

*Figure 12.2: Investigative reasoning towards one timeline*



<a id="sec_12_2_1"></a>

### 12.2.1 Investigative Reasoning

**Definition.** Investigative reasoning is the structured approach investigators use to form, test and revise explanations of what happened.

**Purpose.** It keeps investigations focused and reduces the risk of anchoring on a wrong explanation.

**What it includes.** Stating the questions the investigation must answer; forming hypotheses that could explain the evidence; identifying the evidence that would confirm or refute each; gathering it; revising hypotheses; and recording conclusions with their confidence and supporting evidence.

**Why it is needed.** Investigators under pressure tend to fix on the first plausible explanation and interpret new evidence to fit it.

Competing hypotheses are a useful discipline. For an unusual sign-in followed by mailbox changes, hypotheses might include an adversary with a stolen session, a legitimate user travelling with a new device, or an assistant with delegated access. Each predicts different evidence. Writing them down and seeking evidence that distinguishes them avoids the trap of seeing only what confirms the first idea. Investigation reports should state confidence levels honestly and separate established facts from inferences.

<a id="sec_12_2_2"></a>

### 12.2.2 Building the Timeline

**Definition.** An incident timeline is the ordered record of events relevant to the incident, from the earliest adversary activity to the present, with sources for each event.

**Purpose.** The timeline is the backbone of the investigation and the basis for scoping, containment, notification and the post-incident review.

**What it includes.** Timestamped events from all relevant sources, normalized to one time zone; the entity and action for each; the source and how it was obtained; the analyst’s interpretation; and markers for key moments such as initial access, first detection, declaration and containment.

**Why it is needed.** Without a timeline, investigators lose track of what is known, and responders make decisions on incomplete pictures.

The timeline should be built in the case system as the investigation proceeds, not reconstructed afterwards. Timestamp normalization matters, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described: a timeline that mixes local and UTC times is misleading. Key intervals derived from the timeline — time from initial access to detection, from detection to containment — feed the measures in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>. The scribe role from <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> keeps the decision log alongside the event timeline.

<a id="sec_12_2_3"></a>

### 12.2.3 Pivoting Across Sources

**Definition.** Pivoting is the movement from one piece of evidence to related evidence in other sources, using shared attributes such as users, hosts, addresses, files or sessions.

**Purpose.** Pivoting expands the investigation from the initial alert to the full scope of adversary activity.

**What it includes.** From a host to its users and their other sessions; from a user to their sign-ins and devices; from an address to other hosts that contacted it; from a file hash to other hosts where it appeared; from a process to its network connections; and from a cloud identity to its API calls.

**Why it is needed.** Adversaries act across systems. Each piece of evidence points to others.

Pivoting depends on entity resolution and on data availability across the time window. An investigator who can move from an endpoint alert to the user’s identity provider sign-ins and then to their cloud API calls within a minute covers far more ground than one who must request data from three teams. Investigation playbooks, discussed in Chapter 16, can list standard pivots for each incident type.

<a id="sec_12_2_4"></a>

### 12.2.4 Evidence During Investigation

**Definition.** Investigative evidence handling is the preservation and recording of data collected during investigation so that it remains reliable and usable.

**Purpose.** It ensures that evidence supports conclusions, notifications, legal processes and later review.

**What it includes.** Saving queries and their results to the case; exporting relevant logs before they age out; collecting endpoint artefacts through EDR; recording hashes and collection details; and escalating to forensic acquisition when needed, as <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> describes.

**Why it is needed.** Logs expire, systems are reimaged and query results change as data is updated. Evidence not saved during the investigation may be gone later.

Investigators should save the exact queries and results that support each conclusion into the case, so that others can verify them. Logs relevant to an incident should be placed under legal hold or exported, because standard retention may delete them before the investigation or any legal process ends. <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>’s legal hold procedure applies.

<a id="sec_12_2_5"></a>

### 12.2.5 Working With Outside Responders

**Definition.** Collaboration with outside responders is the joint investigation of incidents by internal staff and external parties such as the retainer firm or the MDR provider.

**Purpose.** It combines internal context with external expertise and capacity.

**What it includes.** Onboarding of outside responders to the case system and data; clear division of investigative tasks; shared timeline and findings; regular synchronization; legal arrangements for reports; and handover at the end.

**Why it is needed.** Severe incidents exceed internal capacity, and outside responders bring experience of similar incidents elsewhere.

The retainer onboarding described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> pays off here: a firm that already has accounts on the platforms and knows the environment starts investigating in hours. The case system should be the single place for findings, even when the outside firm uses its own tools; findings recorded only in the firm’s systems are lost when the engagement ends. The legal arrangements described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> determine how reports are structured and who receives them.

**Example.** The reference retailer’s investigations had been recorded in free-text ticket comments, with timelines reconstructed afterwards from chat. The new practice requires a structured timeline in the case from the moment of escalation, with each event’s source and the saved query that produced it, a hypotheses section that lists competing explanations and their status, and standard pivots for the nine incident categories. Outside responders work in the same case system with their own accounts.

> [!WARNING]
>
> ### Common Pitfall
>
> The first explanation. Investigators decide early that an incident is a single infected laptop and interpret every new piece of evidence to fit. The adversary’s use of a stolen account on other systems goes unexamined. Write down competing hypotheses, seek evidence that distinguishes them, and revisit conclusions as the timeline grows.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when outside responders join an investigation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only after internal capacity is exhausted | Rare severe incidents; strong internal team | Lower cost; risk of calling too late |
> | At declaration of level 1 incidents | Retainer onboarded; severe incidents plausible | Early expertise; retainer hours consumed |
> | For specific tasks, such as forensics | Internal team handles coordination well | Targeted cost; coordination of tasks needed |

<a id="sec-case-management"></a>

## 12.3 Case Management

A case is the record of everything known and done about a potential or actual incident. Case management is the system and discipline that keep cases complete, coordinated and useful afterwards. This section describes case systems, case structure, workflow, collaboration and the use of case data for learning. <a href="#fig-12-3">Figure 12.3</a> shows the structure of a case.



<a id="fig-12-3"></a>

![The structure of a case](../../assets/diagrams/rendered/ch12-case.png)

*Figure 12.3: The structure of a case*



<a id="sec_12_3_1"></a>

### 12.3.1 Case Management Systems

**Definition.** A case management system is the platform in which alerts, investigations and incidents are recorded, assigned, tracked and closed.

**Purpose.** It provides one place for the state of every investigation and incident.

**What it includes.** Case records linked to alerts; assignment and status; timelines, evidence and notes; tasks; integrations with the SIEM, EDR, automation and communication tools; access control for sensitive cases; and reporting.

**Why it is needed.** Investigations scattered across tickets, chat and personal notes lose evidence and context and cannot be measured.

Case management may be part of the SIEM, a dedicated security case platform, or the security orchestration platform described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>. The important requirements are integration with detection and response tools, structured data for measures, and access control strong enough for confidential cases such as insider investigations. The out-of-band environment described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> should have a fallback for case records if the main system is unavailable.

<a id="sec_12_3_2"></a>

### 12.3.2 Case Structure

**Definition.** Case structure is the set of fields and sections every case contains.

**Purpose.** A consistent structure makes cases complete, comparable and measurable.

**What it includes.** Identifier, title and summary; severity and category from the scheme in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; status and owner; linked alerts and entities; timeline; hypotheses and findings; evidence with sources; decisions with rationale; actions and tasks; notification assessments; and closure summary with root cause and lessons.

**Why it is needed.** Free-form cases vary in quality and cannot feed measures or reviews.

Structure should support rather than burden analysts. Many fields can be filled automatically from alerts and enrichment; others, such as hypotheses and decisions, require human input and are worth the effort. The notification assessment field, completed at every severity review for significant incidents, ensures that the question from Chapter 4 — could this meet a notification threshold? — is never forgotten.

<a id="sec_12_3_3"></a>

### 12.3.3 Case Workflow

**Definition.** Case workflow is the defined sequence of states and transitions a case passes through, with the rules for each.

**Purpose.** Workflow makes progress visible and ensures required steps happen.

**What it includes.** States such as new, triage, investigation, incident, containment, recovery and closed; criteria for each transition; required fields at each transition; escalation rules; service level timers; and closure checks.

**Why it is needed.** Without workflow, cases stall in ambiguous states and required steps, such as notification assessment or post-incident review, are skipped.

Workflow should be light for routine alerts and richer for incidents. A false positive should close in a few clicks with a disposition; a level 1 incident should not close without confirmed containment, eradication and recovery, a notification decision and a scheduled post-incident review, as <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> described. Service level timers make overdue cases visible to the shift lead and the security operations manager.

<a id="sec_12_3_4"></a>

### 12.3.4 Collaboration in Cases

**Definition.** Case collaboration is the joint work of several people and teams within a case, including analysts, responders, provider staff and roles beyond security.

**Purpose.** It keeps everyone working from the same facts.

**What it includes.** Tasks assigned to individuals and teams; comments and updates; links to communication channels; restricted sections for confidential information; and participation by providers, IT teams and legal with appropriate access.

**Why it is needed.** Incidents involve many people. Without shared records, they work from different versions of the facts.

Chat is where much incident coordination happens in practice. Integrating chat with the case, so that key decisions and findings are captured in the case record, prevents the record from diverging from reality. For confidential cases, such as suspected insider activity, access should be restricted to named people, and chat channels should be equally restricted.

<a id="sec_12_3_5"></a>

### 12.3.5 Learning From Case Data

**Definition.** Learning from case data is the analysis of closed cases to improve detection, response and prevention.

**Purpose.** Case data reveals patterns that individual cases do not.

**What it includes.** Trends by category, severity and source of detection; recurring root causes; detections with poor precision; time measures by stage; frequent manual steps that could be automated; and repeated failures of controls.

**Why it is needed.** Without analysis, the same incidents recur and the same manual work is repeated.

Structured case data feeds the measures in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>, the automation backlog in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> and the post-incident learning in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>. A quarterly review of case trends with detection engineering, automation and architecture teams turns operational experience into improvements. Categories such as “repeated root cause” are especially valuable: if the same misconfiguration causes incidents quarter after quarter, the remedy lies in prevention, not response.

**Example.** The reference retailer replaced its general ticketing for security cases with the case management features of its security orchestration platform, integrated with the SIEM, EDR and paging. Cases follow seven states, with required fields for transitions to incident and to closed, and service level timers visible to shift leads. Confidential cases have restricted access. In the first quarter, the case data showed that 30 percent of analyst time on incidents went to manual enrichment and evidence collection, which became the first targets for automation.

> [!WARNING]
>
> ### Common Pitfall
>
> The decision lost in chat. During an incident, the key decisions — what to isolate, whether to notify, when to restore — are made in a chat channel and never recorded in the case. Weeks later, nobody can say why. Capture decisions with their rationale and the person deciding in the case record, using a scribe and chat integration.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where security cases are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | General IT ticketing | Few security cases; shared with IT processes | Familiar; weak security structure and confidentiality |
> | SIEM case features | One main detection platform | Close to alerts; limited orchestration |
> | Dedicated case or orchestration platform | Many integrations, providers and automation | Rich workflow and automation; another platform |

<a id="sec-scoping-incident"></a>

## 12.4 Scoping an Incident

Scoping determines the extent of an incident: which systems, accounts and data the adversary reached, how they got in and whether they are still present. Containing before scoping often alerts the adversary while leaving footholds; scoping too long lets damage continue. This section describes the dimensions of scope, scoping methods, the balance with containment, the assessment of data impact and the communication of scope. <a href="#fig-12-4">Figure 12.4</a> shows the dimensions of incident scope.



<a id="fig-12-4"></a>

![The dimensions of incident scope](../../assets/diagrams/rendered/ch12-scope.png)

*Figure 12.4: The dimensions of incident scope*



<a id="sec_12_4_1"></a>

### 12.4.1 Dimensions of Scope

**Definition.** The dimensions of incident scope are the aspects along which an incident’s extent is determined: entry point, systems, identities, data, time, persistence, and tools and techniques.

**Purpose.** Considering every dimension prevents partial understanding.

**What it includes.** The initial access vector; systems where adversary activity occurred; identities used or compromised, human and non-human; data accessed, staged or exfiltrated; the time window from initial access to the present; persistence mechanisms; and the adversary’s tools and techniques.

Each dimension of scope answers its own question and draws on its own sources, as the table summarizes.

<a id="tbl-12-1"></a>



Table 12.1: Dimensions of incident scope and their sources

| Dimension | Question | Main sources |
|:---|:---|:---|
| Initial access | How did the adversary get in? | Email, edge devices, identity logs |
| Systems | Where did the adversary act? | EDR telemetry, cloud audit logs |
| Identities | Which accounts were used or compromised? | Sign-in and directory logs |
| Data | What was accessed, staged or taken? | Data access logs, network and DNS records |
| Time window | When did it start? | Timeline across all sources |
| Persistence | How could the adversary come back? | EDR, directory and cloud configuration changes |
| Tools and techniques | How does the adversary operate? | Forensic artefacts mapped to <span data-source="mitre-attack">ATT&CK;</span> |



**Why it is needed.** Containment and eradication that miss one dimension — an unknown persistence mechanism or a second compromised account — let the adversary return.

Each dimension leads to the others. A compromised account leads to the systems it accessed; a system leads to the accounts used on it; a tool leads to other systems where it appears. Scoping therefore iterates until new pivots stop revealing new entities. The time dimension is often underestimated: the earliest evidence found is not necessarily the earliest activity, especially when logs are short.

<a id="sec_12_4_2"></a>

### 12.4.2 Scoping Methods

**Definition.** Scoping methods are the techniques investigators use to find all affected entities.

**Purpose.** They make scoping systematic rather than dependent on chance discoveries.

**What it includes.** Searching for indicators across the estate; searching for behaviours and techniques observed in the incident; tracing every action of compromised accounts; enterprise-wide artefact collection for persistence; comparison with baselines; and threat hunting for related activity.

**Why it is needed.** Adversaries rarely use one tool or one account. Scoping by a single indicator misses the rest.

Indicators — hashes, addresses, domains — are the starting point but the weakest scoping method, because adversaries vary them. Behaviours and accounts are more reliable: tracing everything a compromised account did, and searching for the techniques the adversary used regardless of tool, finds activity that indicator searches miss. The hunting capabilities of <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> apply directly; scoping is, in effect, a set of urgent hunts with a known adversary.

<a id="sec_12_4_3"></a>

### 12.4.3 Balancing Scoping and Containment

**Definition.** The balance between scoping and containment is the decision about when to act against the adversary relative to how much is known about the incident’s extent.

**Purpose.** Getting the balance right minimizes both ongoing damage and the risk of incomplete containment.

**What it includes.** Assessment of ongoing harm, such as active exfiltration or imminent encryption; risk that containment actions alert the adversary; confidence in the current scope; options for immediate partial containment that do not alert the adversary; and a decision by the incident commander recorded with rationale.

**Why it is needed.** Acting too early may cause the adversary to change tactics or trigger destructive actions; acting too late lets harm continue.

When harm is ongoing or imminent, such as ransomware precursors or active data theft, containment comes first. When the adversary appears to be quiet and the scope is unclear, a short period of scoping before coordinated containment often pays off: containing all footholds at once is more effective than containing them one at a time as they are found. <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> describes containment strategies in detail. The incident commander makes the call, with the technical lead’s assessment, and records it.

<a id="sec_12_4_4"></a>

### 12.4.4 Assessing Data Impact

**Definition.** Data impact assessment is the determination of which data the adversary accessed, copied or altered, and whose data it was.

**Purpose.** It drives notification decisions, customer communication and legal assessment.

**What it includes.** Data stores reachable by compromised accounts and systems; data access logs; staging activity such as archive creation; outbound transfers; classification of affected data, such as personal, payment or confidential business data; the number of affected individuals; and the confidence of each conclusion.

**Why it is needed.** Notification obligations under regulations such as <span data-source="eu-regulation-2016-679">GDPR</span> and <span data-source="eu-directive-2022-2555">NIS2</span> depend on what data was affected and how many people.

Data impact is often the hardest dimension to establish with confidence. Without data access logs, investigators may know that an adversary could reach a data store but not whether they read it, as the worked example in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> showed. Assessments should state what was confirmed, what was possible but unconfirmed and what was ruled out, so that legal counsel and the data protection officer can make notification decisions on an honest basis. <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes those decisions.

<a id="sec_12_4_5"></a>

### 12.4.5 Communicating Scope

**Definition.** Scope communication is the regular reporting of what is known about an incident’s extent to the incident commander, leadership and other stakeholders.

**Purpose.** It keeps decision makers informed with accurate, current information.

**What it includes.** A short scope statement covering each dimension; confidence levels; what has changed since the last update; open questions; and the next update time.

**Why it is needed.** Leaders make decisions — on notification, communication and business impact — based on scope. Overconfident or outdated scope statements lead to wrong decisions.

Scope statements should resist the pressure to sound certain. “We have confirmed adversary activity on nine systems; we have not yet ruled out others in the distribution centre network” is more useful than “the incident is limited to nine systems”. Updates on a fixed cadence, as the incident plan in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> prescribes, give leaders predictable information and reduce interruptions to responders.

**Example.** The reference retailer’s previous practice had been to reimage an infected host as soon as malware was confirmed, without scoping. The new scoping checklist requires the technical lead to report on each dimension — entry point, systems, identities, data, time, persistence and tools — before coordinated containment, unless harm is ongoing, and to state confidence for each. Scope statements to leadership follow a fixed template with confirmed, possible and ruled-out findings.

> [!WARNING]
>
> ### Common Pitfall
>
> Whack-a-mole containment. Each compromised host is reimaged as soon as it is found. The adversary, alerted, moves to others and changes tools, and the incident drags on for weeks. Unless harm is ongoing, scope along every dimension first and contain all known footholds together.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when to contain relative to scoping.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Contain immediately | Ongoing or imminent harm | Limits damage; may alert adversary and miss footholds |
> | Scope, then coordinated containment | Adversary quiet; harm not ongoing | More complete eradication; brief continued exposure |
> | Partial silent containment while scoping | Some actions possible without alerting adversary | Reduces risk during scoping; requires care |

<a id="sec-ai-assisted-investigation"></a>

## 12.5 AI Assistance in Investigation

AI assistants based on large language models are being built into security platforms to summarize alerts, explain detections, draft queries, suggest next steps and write reports. Used well, they speed analysts up and help less experienced staff; used carelessly, they introduce confident errors into investigations. This section describes uses, limits, verification, data protection and measurement. <a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> returns to AI in detection and response more broadly.

<a id="sec_12_5_1"></a>

### 12.5.1 Uses of AI Assistance

**Definition.** AI assistance in investigation is the use of language models and related tools to support analysts in triage, investigation and reporting.

**Purpose.** It reduces time spent on routine cognitive work and helps analysts work across unfamiliar data and tools.

**What it includes.** Summaries of alerts and their context; explanations of detections, command lines and scripts; translation of natural language questions into queries; suggestions of next investigative steps; drafting of timelines and reports from case data; and translation of findings for non-technical audiences.

**Why it is needed.** Analysts spend much time reading, querying and writing. Assistance can return that time to judgement.

The most reliable uses are those where the analyst can verify the output easily: explaining an obfuscated command line, drafting a query whose results the analyst then inspects, or summarizing a case for a status report the analyst reviews. Less reliable are uses where the assistant draws conclusions from data the analyst does not check, such as declaring an alert benign.

<a id="sec_12_5_2"></a>

### 12.5.2 Limits and Failure Modes

**Definition.** The limits of AI assistance are the ways in which assistants can mislead, such as fabricating facts, misreading data, missing context and being manipulated by content they process.

**Purpose.** Understanding the limits shapes where and how assistance is used.

**What it includes.** Fabricated details, such as invented process names or events; confident but wrong interpretations; incomplete reasoning over large data; sensitivity to how questions are phrased; and prompt injection from attacker-controlled content, such as log entries, email bodies or file names the assistant reads.

Each failure mode of an AI assistant has a matching verification practice, as the table shows.

<a id="tbl-12-2"></a>



Table 12.2: Failure modes of AI assistants in triage and their verification

| Failure mode | Example | Verification practice |
|:---|:---|:---|
| Fabricated details | An invented process name in a summary | Citation of the underlying event for each claim |
| Confident but wrong interpretation | A benign script described as malicious | Inspection of query results, not just the summary |
| Incomplete reasoning over large data | Events missed in a long timeline | Peer review of conclusions for significant incidents |
| Sensitivity to phrasing | Different answers to similar questions | Training analysts on failure modes |
| Prompt injection from content | A log entry that tells the assistant to close the alert | Labelling AI content; no action on instructions found in data |



**Why it is needed.** Investigations depend on accuracy. An assistant error accepted without verification can close a real incident or misdirect a response.

Prompt injection deserves particular attention in security operations, because analysts routinely ask assistants to process adversary-controlled content: phishing emails, malicious scripts, command lines and file names. An adversary who expects AI-assisted triage can embed instructions in that content, as <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a> described for customer-facing AI applications. Assistants used in investigation should not have the authority to close cases or take response actions based on content they have read.

<a id="sec_12_5_3"></a>

### 12.5.3 Verification Practices

**Definition.** Verification practices are the habits and controls that ensure AI-generated content is checked before it influences decisions.

**Purpose.** They keep humans accountable for conclusions and catch assistant errors.

**What it includes.** Requiring citations of the underlying events or queries for every factual claim; inspecting query results rather than accepting summaries; labelling AI-generated content in cases; peer review of AI-assisted conclusions for significant incidents; and training analysts on failure modes.

**Why it is needed.** Without verification, assistant output becomes indistinguishable from verified fact in the case record.

A practical rule is that every factual statement in a case must trace to evidence: an event, a query result or an artefact. Assistants that cite their sources make this easy; those that do not should be used only for drafting and explanation. Labelling AI-generated text in the case record helps reviewers and the post-incident review understand how conclusions were reached.

<a id="sec_12_5_4"></a>

### 12.5.4 Data Protection and Access

**Definition.** Data protection for AI assistance is the control of what security data assistants can access, where it is processed and how it is retained.

**Purpose.** It prevents AI assistance from becoming a channel for leaking sensitive security data or personal data.

**What it includes.** Assessment of where the assistant processes data and under which terms; restrictions on data sent to external models; access controls so that assistants see only what the analyst may see; retention of prompts and responses; and inclusion in the data protection impact assessment.

**Why it is needed.** Security data includes personal data, details of vulnerabilities and evidence of investigations. Sending it to services without appropriate terms creates legal and security risk.

Assistants integrated into security platforms usually process data under the platform’s terms, which should be reviewed like any other supplier, as <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> described for providers. General-purpose AI services used informally by analysts are a greater risk; the organization should provide an approved assistant and a clear rule against pasting case data into unapproved services. The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-ai-context-hygiene)’s approach of approving a small number of assistants applies equally to security operations.

Some assistants now run queries and enrichment themselves through tools. Give them read-only access scoped to the analyst’s case and log every tool call to the case. Require approval for any action that changes a system. Treat a tool call triggered by content the assistant read as a possible injection.

<a id="sec_12_5_5"></a>

### 12.5.5 Measuring AI Assistance

**Definition.** Measuring AI assistance is the assessment of its effect on speed, quality and analyst experience.

**Purpose.** Measurement shows whether assistance helps and where it causes problems.

**What it includes.** Triage and investigation times with and without assistance; quality review results for AI-assisted cases; errors attributable to assistant output; analyst satisfaction; and use by task type.

**Why it is needed.** Claims about AI productivity are common; evidence in the organization’s own context is what matters.

A controlled introduction — assistance enabled for some tasks or teams first, with measures compared — gives better evidence than a general rollout. Quality reviews of AI-assisted cases should look specifically for errors the assistant introduced and errors it helped catch. Measures should be reported honestly, including where assistance did not help.

**Example.** The reference retailer enabled the AI assistant in its security orchestration platform for alert summaries, command line explanations and query drafting, with every summary citing the events it used and AI-generated text labelled in cases. The assistant could not close cases or trigger actions. After three months, median triage time for medium-severity alerts had fallen from about 11 to about 7 minutes; quality reviews found two cases where an analyst had accepted an incorrect summary without checking the cited events, both caught in review, which led to additional training.

> [!WARNING]
>
> ### Common Pitfall
>
> The assistant as investigator. An analyst asks the assistant whether an alert is malicious and closes it when the assistant says it is benign, without checking the evidence. The assistant had misread the data, or had been misled by text the adversary planted in a command line. Use assistants to explain, draft and summarize with citations, and keep conclusions and actions with verified human judgement.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much authority AI assistants have in investigations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Drafting and explanation only | Early adoption; unproven accuracy | Low risk; modest gains |
> | Suggestions with citations, human decisions | Approved assistant with evidence links | Faster triage; verification discipline needed |
> | Autonomous closure of low-risk alerts | Measured accuracy on narrow alert types; strong controls | Large time savings; risk of missed incidents and manipulation |

<a id="sec-triage-worked-example"></a>

## 12.6 Worked Example — From One Alert to a Scoped Incident

**Context and constraints.** At 23:40 on a Wednesday, an alert fired for credential access from memory on a server at one of the reference retailer’s distribution centres. The MDR provider was on shift; the internal on-call incident commander and technical lead were reachable by phone. The distribution centre’s warehouse systems were an important business service with a tolerance of four hours for disruption to outbound shipping, and the server was one of those that exchanged shipment files with carriers.

**Alternatives considered.** After the first hour of investigation, the incident commander considered three courses of action.

<a id="tbl-12-3"></a>



Table 12.3: Options considered after the first hour of the distribution centre alert

| Option | Approach | Main drawback |
|:---|:---|:---|
| Isolate the alerting server now | Contain the one known host immediately | Fast; the adversary might be elsewhere and change tactics |
| Isolate the whole distribution centre network | Cut the site off until scoped | Stops shipping, breaking the impact tolerance |
| Silent partial containment, rapid scoping, coordinated containment | Block known adversary infrastructure and watch compromised accounts while scoping for up to three hours, then contain everything together | Brief continued exposure; needs a disciplined team at night |



**Outcome.** The MDR analyst’s triage, following the standard questions, found that the credential access was followed within minutes by a remote service creation on a second server using a service account that never normally logged on interactively. The provider called the on-call, who declared a level 2 incident at 00:25. The incident commander chose silent partial containment and rapid scoping. Pivoting from the service account and the technique found adversary activity on nine hosts, two compromised accounts — the service account and a warehouse IT administrator — and an entry point: a vulnerability in the managed file transfer server used with carriers, exploited three days earlier. Scoping also found 4 GB of shipment manifests staged in an archive, and egress logs showed 1.2 GB transferred to a hosting provider before the first alert. At 03:10, all nine hosts were isolated, both accounts disabled, the file transfer server taken offline and carriers switched to a backup exchange route. The incident was raised to level 1 when the exfiltration of personal data was confirmed. <a href="#fig-12-5">Figure 12.5</a> shows the path from one alert to a scoped incident: the first three and a half hours.



<a id="fig-12-5"></a>

![From one alert to a scoped incident: the first three and a half hours](../../assets/diagrams/rendered/ch12-scoped.png)

*Figure 12.5: From one alert to a scoped incident: the first three and a half hours*



**Costs and measures.** Outbound shipping continued throughout, using the backup route from 03:10. The response, including the retainer firm’s forensic support on the file transfer server, took about 70 person-days over three weeks. The manifests contained names and delivery addresses of about 85,000 customers; legal counsel and the data protection officer notified the supervisory authority within 72 hours. The national CSIRT received an early warning within 24 hours, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes. The data protection officer judged the risk to customers high, because of the volume and the risk of targeted phishing. Customers were therefore told within a week. Time from declaration to coordinated containment was 2 hours 45 minutes; from first alert, 3 hours 30 minutes.

**Failure scenario.** Two days after containment, a hunt for the adversary’s techniques across all distribution centres, rather than for their tools, found one more host at a different distribution centre with a different remote access tool, installed using the same administrator account before it was disabled. Initial scoping had searched for the tools and addresses seen at the first site and had traced the administrator account’s activity only within that site’s network. The host was contained, and the scoping checklist was changed: every compromised account’s activity is traced across the whole estate, and scoping searches always include techniques, not only indicators.

> [!NOTE]
>
> ### Review Checklist — Triage, Investigation and Case Management
>
> - □ Analysts and providers share standard triage questions, including what happened before and after on each entity.
> - □ Alerts are enriched automatically and ordered by severity, entity criticality and precision.
> - □ A sample of closed alerts is reviewed weekly, and alerts later linked to incidents are always reviewed.
> - □ Investigations record competing hypotheses and build the timeline in the case as they proceed.
> - □ Supporting queries and evidence are saved to the case and placed under legal hold when needed.
> - □ One case system holds alerts, timelines, evidence, decisions and tasks, with restricted access for confidential cases.
> - □ Case workflow requires notification assessment, containment confirmation and a post-incident review before closure.
> - □ Scoping covers entry point, systems, identities, data, time, persistence and tools, traced across the whole estate.
> - □ Scope statements separate confirmed, possible and ruled-out findings.
> - □ AI assistants cite evidence, are labelled in cases and cannot close cases or act on content they read.

*Developed as a case:* [Data theft at a distribution centre](https://cesarcastrocuba.github.io/docforge-detection-response/site/distribution-centre-theft/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Triage decides for each alert whether, how urgently and by whom it is investigated, and it drives both workload and missed incidents.
- Investigation turns a suspicious alert into an understood incident: how the adversary got in, what they did and whether they are still present.
- Case management keeps cases complete, coordinated and useful afterwards.
- Containing before scoping often alerts the adversary, so the timing of containment is a decision in its own right.
- AI assistants can summarize, draft queries and suggest next steps, but their authority in investigations must be bounded.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  How should alerts be ordered for triage (<a href="#sec-alert-triage">Section 12.1</a>)?
2.  When should outside responders join an investigation (<a href="#sec-investigation-methods">Section 12.2</a>)?
3.  Where should security cases be managed (<a href="#sec-case-management">Section 12.3</a>)?
4.  When should containment happen relative to scoping (<a href="#sec-scoping-incident">Section 12.4</a>)?
5.  In scoping the distribution centre incident, why was a second host missed at first, and why did hunting for techniques rather than tools find it (<a href="#sec-triage-worked-example">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- International Organization for Standardization. *ISO/IEC 27035-2:2023 Information technology — Information security incident management — Part 2: Guidelines to plan and prepare for incident response*. ISO, 2023.
- Luttgens, J. T., Pepe, M. and Mandia, K. *Incident Response and Computer Forensics*. 3rd ed. McGraw-Hill, 2014.
- Heuer, R. J. *Psychology of Intelligence Analysis*. Center for the Study of Intelligence, Central Intelligence Agency, 1999.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- Yahia, M. *Effective Threat Investigation for SOC Analysts*. Packt, 2023.

<!-- /library -->

---

← [11. Threat Hunting and Deception](ch11-threat-hunting-deception.md) · [Contents](../../README.md) · [13. Automation and Orchestration](ch13-automation-orchestration.md) →
