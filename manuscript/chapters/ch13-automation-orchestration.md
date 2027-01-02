← [12. Triage, Investigation and Case Management](ch12-triage-investigation-case-management.md) · [Contents](../../README.md) · [14. Digital Forensics](ch14-digital-forensics.md) →

<a id="sec-automation-orchestration"></a>

# 13. Automation and Orchestration

Security operations is full of repetitive work: looking up the owner of a host, checking the reputation of a file, pulling the last hour of a user’s sign-ins, removing a phishing email from a thousand mailboxes, revoking a session. Done by hand, this work consumes analysts’ time and delays response; done by machines, it happens in seconds and frees people for judgement. Automation is not free of risk, however. A faulty playbook can lock out hundreds of users, and an AI agent that acts on adversary-controlled content can be manipulated. This chapter describes orchestration architecture, the automation of enrichment and response, the human-in-the-loop controls that keep automation safe, the emerging use of agentic AI automation and the testing of playbooks. It builds on the incident roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3) and turns the manual steps identified in the previous chapters into reliable, governed automation.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Analysts spend a large share of their time on manual lookups, evidence collection and repetitive response tasks.
> - Containment at night depends on someone waking up and logging in to several consoles.
> - A security orchestration platform has been bought, but few playbooks run reliably.
> - Vendors propose AI agents that investigate and respond autonomously.
> - A faulty automation has caused an outage, and trust in automation has fallen.

> [!TIP]
>
> ### Key Takeaway
>
> Automate the predictable parts of detection and response — enrichment, evidence collection and well-understood containment — through an orchestration layer with versioned, tested playbooks; match the level of autonomy to the confidence of the trigger and the impact of the action; build in rate limits, approvals and kill switches; give AI agents narrow permissions and treat what they read as untrusted; and test playbooks as rigorously as detections.

<a id="sec-orchestration-architecture"></a>

## 13.1 Orchestration Architecture

Orchestration connects the tools of security operations — SIEM, EDR, identity provider, email platform, cloud providers, case management, ticketing and communication — so that workflows can run across them. Its architecture determines what can be automated, how reliably and with what control. This section describes the orchestration layer, integrations, playbook representation, the credentials automation holds and the operation of the platform. <a href="#fig-13-1">Figure 13.1</a> shows the orchestration layer connecting detection, response and communication tools.



<a id="fig-13-1"></a>

![Orchestration layer connecting detection, response and communication tools](../../assets/diagrams/rendered/ch13-architecture.png)

*Figure 13.1: Orchestration layer connecting detection, response and communication tools*



<a id="sec_13_1_1"></a>

### 13.1.1 The Orchestration Layer

**Definition.** The orchestration layer is the platform that executes automated workflows across security and IT tools, triggered by alerts, cases, schedules or human requests.

**Purpose.** It lets workflows span tools without analysts switching consoles, and makes automation consistent and observable.

**What it includes.** A security orchestration, automation and response (SOAR) platform or equivalent workflow engine; triggers from detections and cases; connectors to tools; playbook execution with logging; human approval steps; and integration with case management, as <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> described.

**Why it is needed.** Without orchestration, automation is scattered across scripts and tool-specific features, each with its own logic, credentials and failure modes.

Orchestration capabilities may come from a dedicated SOAR product, from automation features of a SIEM or XDR platform, or from a general workflow engine operated by the security team. The choice matters less than the properties: playbooks defined as code, connectors for the organization’s tools, reliable execution with retries, full logging and human-in-the-loop steps. A dedicated platform eases integration with case management; a general engine may suit organizations with strong engineering teams and many non-security integrations.

<a id="sec_13_1_2"></a>

### 13.1.2 Integrations

**Definition.** Orchestration integrations are the connectors through which the orchestration layer reads data from and acts on other systems.

**Purpose.** Integrations determine which steps can be automated.

**What it includes.** Read integrations for enrichment from asset inventory, identity, threat intelligence, EDR and cloud; write integrations for response such as isolating hosts, revoking sessions, removing emails, blocking indicators and changing cloud policies; case and ticketing integrations; and communication integrations for chat, paging and email.

**Why it is needed.** A playbook is only as capable as its integrations. A missing write integration turns an automated step back into a manual one.

The case data analysis in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> shows where manual steps concentrate and therefore which integrations matter most. Integrations should use the tools’ supported interfaces and be maintained as those interfaces change. Each integration should have an owner, health monitoring and tests, because a broken connector silently disables every playbook that uses it.

<a id="sec_13_1_3"></a>

### 13.1.3 Playbooks as Code

**Definition.** Playbooks as code means representing automated workflows in versioned, reviewable, testable definitions rather than only in a graphical editor.

**Purpose.** It brings the discipline of detection as code, described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, to response automation.

**What it includes.** Playbook definitions in version control; peer review of changes; automated tests; staged deployment; links between playbooks and the detections that trigger them; and standard formats where available, such as the OASIS Collaborative Automated Course of Action Operations (<span data-source="cacao-2-0">CACAO</span>) Security Playbooks specification, version 2.0, which defines a vendor-neutral representation of security playbooks.

**Why it is needed.** Playbooks edited in a console without history or review drift, break and are hard to audit.

Graphical editors are useful for design and for analysts to understand what a playbook does, but the authoritative definition should be exportable, versioned and reviewable. CACAO provides a common model for workflow steps, conditions, agents and targets, which helps when sharing playbooks with providers or between tools. Even where the platform uses its own format, keeping exports in version control with review gives most of the benefit.

<a id="sec_13_1_4"></a>

### 13.1.4 Automation Credentials

**Definition.** Automation credentials are the identities and secrets the orchestration layer uses to access integrated systems.

**Purpose.** Managing them carefully prevents the orchestration platform from becoming the most dangerous account in the organization.

**What it includes.** A dedicated identity per integration with least privilege; workload identity federation or managed identities instead of long-lived secrets where possible; storage of remaining secrets in a secrets manager; logging of every action; monitoring for misuse; and inclusion in the non-human identity inventory described in Chapter 8.

**Why it is needed.** An orchestration platform that can isolate any host, disable any account and change any cloud policy is an ideal target. Its compromise could disable the organization’s defences or cause widespread disruption.

The orchestration platform should be treated as a crown jewel. Its administrative access should follow privileged access practices, its identities should be scoped to the actions its playbooks need, and its actions should be monitored by detections like any other privileged identity. An unusual pattern of automated actions — mass account disablement, for example — should alert even if the platform itself performed them.

<a id="sec_13_1_5"></a>

### 13.1.5 Operating the Platform

**Definition.** Operating the orchestration platform means keeping it available, performant, current and governed.

**Purpose.** Response depends on automation once it is relied upon; its failure becomes an operational incident.

**What it includes.** Availability monitoring; execution failure alerts; capacity planning for incident bursts; connector health; upgrades; access control; backup of playbooks and configuration; and service levels for its users.

**Why it is needed.** When analysts rely on automation, a silent failure means steps that everyone thinks have happened have not.

Execution failures need visible handling: a playbook that fails halfway should alert its owner and record in the case which steps succeeded and which did not, so that analysts can complete them manually. During large incidents, automation volumes spike; the platform must handle bursts, such as removing a phishing campaign from thousands of mailboxes, without delaying other playbooks. The telemetry platform team of <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> or a dedicated automation engineer typically operates it.

**Example.** The reference retailer had bought a SOAR platform two years earlier; it ran four playbooks, all built by a departed consultant, and integrations to the identity provider and email platform had broken after interface changes. The detection engineering team took ownership, moved playbook definitions into the detection repository, rebuilt connectors for the SIEM, EDR, identity provider, email platform, primary cloud and case management with dedicated least-privilege identities, and added monitoring of connector health and execution failures.

> [!WARNING]
>
> ### Common Pitfall
>
> The all-powerful robot. The orchestration platform is given administrative rights everywhere for convenience. It becomes the most privileged identity in the organization, with weaker monitoring than a human administrator. Give each integration least privilege, prefer federated identities, monitor automated actions with detections, and protect the platform as a crown jewel.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the orchestration platform approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automation features of the SIEM or XDR | One main platform; moderate automation needs | Simple; limited to that platform’s integrations |
> | Dedicated SOAR platform | Many tools, providers and case workflows | Rich integrations and case features; another platform to run |
> | General workflow engine run by security | Strong engineering team; many custom integrations | Flexible; more build and maintenance effort |

<a id="sec-automating-enrichment-response"></a>

## 13.2 Automating Enrichment and Response

The safest and most valuable automation is enrichment: gathering context for analysts without changing anything. Response automation — changing systems to contain threats — brings greater benefit and greater risk. This section describes what to automate first, enrichment, evidence collection, containment and notification and coordination. <a href="#fig-13-2">Figure 13.2</a> shows enrichment first, containment only when pre-authorized.



<a id="fig-13-2"></a>

![Enrichment first, containment only when pre-authorized](../../assets/diagrams/rendered/ch13-enrichment-first.png)

*Figure 13.2: Enrichment first, containment only when pre-authorized*



<a id="sec_13_2_1"></a>

### 13.2.1 Choosing What to Automate

**Definition.** Automation selection is the prioritization of manual steps for automation based on frequency, effort, risk and value.

**Purpose.** It focuses automation effort where it saves most time or reduces most risk.

**What it includes.** Analysis of case data for frequent manual steps; estimates of time saved; the risk of automated errors; the value of speed, for example at night; dependencies on integrations; and a backlog ranked by these factors.

**Why it is needed.** Automating rare or risky steps first wastes effort and erodes trust; automating frequent, safe steps first builds both capacity and confidence.

A useful ordering is: first, enrichment that every alert needs; second, evidence collection for common incident types; third, containment actions that are low impact and high confidence; and last, higher-impact actions with approval steps. Each automated step should be measured: how often it runs, how much time it saves and how often it fails or needs correction.

<a id="sec_13_2_2"></a>

### 13.2.2 Automated Enrichment

**Definition.** Automated enrichment is the gathering of context for alerts and cases by playbooks before or during analyst review.

**Purpose.** It reduces triage time and makes triage more consistent.

**What it includes.** Asset and owner lookups; user role and employment status; recent alerts on the same entities; threat intelligence and reputation lookups; recent activity of the user and host from identity, endpoint and cloud sources; and detection documentation and known false positives.

**Why it is needed.** <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>’s case data showed analysts spending much of their incident time on lookups that machines can do in seconds.

Enrichment should be presented in the alert or case in a compact, readable form, with sources. Some enrichment, such as sending a file to an external reputation service, can leak information to adversaries or third parties; playbooks should use private analysis or hash lookups rather than uploading files where confidentiality matters. Enrichment that runs on every alert must be efficient; expensive enrichment can run on escalated cases only.

<a id="sec_13_2_3"></a>

### 13.2.3 Automated Evidence Collection

**Definition.** Automated evidence collection is the gathering and preservation of evidence by playbooks when an incident is suspected.

**Purpose.** It captures volatile and expiring evidence quickly and consistently.

**What it includes.** Collection of endpoint artefacts and memory through EDR; snapshots of cloud resources; export of relevant logs before they age out; mailbox and audit log exports; hashing and chain-of-custody records; and storage in the case or forensic account.

**Why it is needed.** Evidence disappears: processes end, logs expire and responders under pressure forget steps.

Evidence collection is safe to automate because it does not change the systems involved, apart from the load of collection. Triggering it automatically at escalation, rather than waiting for an analyst to remember, preserves evidence that later proves decisive. <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> describes forensic acquisition in detail; automation handles the routine first steps so that forensic specialists start with evidence already secured.

<a id="sec_13_2_4"></a>

### 13.2.4 Automated Containment

**Definition.** Automated containment is the execution of containment actions by playbooks, such as isolating hosts, revoking sessions, disabling accounts, blocking indicators and removing emails.

**Purpose.** It shortens time to contain from hours to minutes, especially outside working hours.

**What it includes.** Containment playbooks linked to high-confidence detections; pre-authorized actions by asset class, as defined in Chapters <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> and <a href="ch04-incident-response-readiness.md#sec-ir-readiness">4</a>; ordering of actions across domains; verification that each action succeeded; and recording in the case.

**Why it is needed.** Adversaries act quickly. Containment that waits for a human may come too late.

The pre-authorized actions agreed for the MDR provider in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> provide a natural boundary for automation: what the provider may do without asking, automation may also do; what requires a call to the on-call requires an approval step in automation. Earlier chapters gave examples: isolation on ransomware precursors in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, session revocation on token replay in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>. Each containment playbook should verify its effect — the host is isolated, the session is gone — rather than assume it.

<a id="sec_13_2_5"></a>

### 13.2.5 Notification and Coordination

**Definition.** Automated notification and coordination are playbook steps that inform people and organize the response, such as paging, creating channels and sending status updates.

**Purpose.** They get the right people involved quickly and keep stakeholders informed without burdening responders.

**What it includes.** Paging the on-call according to severity; creating incident channels with the right members; posting summaries to channels; notifying users and managers through trusted channels; creating tasks for IT teams; and scheduling status updates.

**Why it is needed.** Coordination tasks consume the incident commander’s attention in the first minutes, when it is most needed elsewhere.

Automated coordination should follow the incident plan of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>: severity determines who is paged, which channel is created and which roles are invited. Status updates can be drafted automatically from case data for the incident commander to review and send. Notifications to users, as <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> described, should go through channels the adversary is unlikely to control.

**Example.** The retailer’s first automation backlog, ranked from case data, began with enrichment for every alert, then evidence collection at escalation for endpoint, identity and cloud incidents, then containment playbooks for the actions already pre-authorized for the MDR provider. After six months, 14 playbooks ran in production. Automated enrichment cut the analyst time spent on lookups during incidents from about 30 percent to about 10 percent, and evidence collection ran automatically on every escalated case.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming the action worked. A playbook sends an isolation command and marks the host contained. The command failed because the sensor was in a reduced functionality mode, and nobody checked. Verify the effect of every automated containment action, record the result in the case and alert when verification fails.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to automate first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enrichment and evidence collection | Starting out; building trust | Safe; saves analyst time; no faster containment |
> | Low-impact containment | Validated high-precision detections | Faster containment; some risk of disruption |
> | Broad containment with approvals | Mature automation and on-call | Fast response at scale; complex playbooks to maintain |

<a id="sec-human-in-the-loop"></a>

## 13.3 Human-in-the-Loop and Safety

Automation fails in ways people do not: it repeats a mistake at machine speed and scale. Research on automation in other fields has long shown that people both over-trust and under-trust automated systems, and that taking people out of the loop can erode the skills needed when automation fails. This section describes levels of autonomy, approval steps, rate limits and kill switches, exclusions, and the preservation of human skills. <a href="#fig-13-3">Figure 13.3</a> shows levels of autonomy matched to confidence and impact.



<a id="fig-13-3"></a>

![Levels of autonomy matched to confidence and impact](../../assets/diagrams/rendered/ch13-autonomy.png)

*Figure 13.3: Levels of autonomy matched to confidence and impact*



<a id="sec_13_3_1"></a>

### 13.3.1 Levels of Autonomy

**Definition.** Levels of autonomy describe how much an automated workflow decides and acts on its own, from suggesting actions to acting without human involvement.

**Purpose.** Choosing a level per playbook matches automation to the confidence of the trigger and the impact of the action.

**What it includes.** Suggest: automation proposes an action for a human to take; approve: automation prepares the action and a human approves it; act and notify: automation acts and informs humans; and act silently: automation acts and records the action without notification, for routine low-impact actions.

The four levels of autonomy differ in who acts and who knows, as the table summarizes.

<a id="tbl-13-1"></a>



Table 13.1: Levels of automation autonomy

| Level | Who acts | Human role | Suitable for |
|:---|:---|:---|:---|
| Suggest | A human | Decides and acts | New playbooks and high-impact actions |
| Approve | Automation, after approval | Approves each action | Containment of important assets |
| Act and notify | Automation | Reviews after the fact | High-confidence, low-impact containment |
| Act silently | Automation | Reviews records periodically | Routine enrichment and low-impact actions |



**Why it is needed.** A single level for all automation is either too timid to help or too bold to be safe.

The level should be set by two factors: the confidence that the trigger represents a real threat, from the detection’s measured precision, and the impact of the action if the trigger is wrong. High confidence and low impact, such as removing a confirmed phishing email, suits acting and notifying. Low confidence or high impact, such as disabling an executive’s account, suits approval. Levels should change as evidence accumulates: a playbook that has run at the approval level for months with every action approved can move to act and notify.

<a id="sec_13_3_2"></a>

### 13.3.2 Approval Steps

**Definition.** Approval steps are points in a playbook where a human must confirm before automation proceeds.

**Purpose.** They keep human judgement in high-impact decisions while letting automation do the preparation.

**What it includes.** Approval requests with the evidence and the proposed action; delivery through paging or chat for fast response; timeouts with defined default behaviour; records of who approved and why; and escalation if no approval arrives.

**Why it is needed.** Some actions are too consequential to take on automated judgement, but too urgent to wait for a human to do all the work.

Approvals must be fast to be useful. An approval that requires logging in to the SOAR console at 3 a.m. will be slow; one delivered as a page with the summary and a single confirm action takes seconds. The default on timeout is a design decision: for containment of ongoing harm, proceeding may be safer; for disruptive actions on critical systems, waiting is. Approvals should not become rubber stamps; their rate and the cases where approval was refused are worth reviewing.

<a id="sec_13_3_3"></a>

### 13.3.3 Rate Limits and Kill Switches

**Definition.** Rate limits cap the number of actions automation may take in a period; kill switches stop automation immediately.

**Purpose.** They prevent automation errors from becoming mass outages.

**What it includes.** Limits per playbook and per action type, such as accounts disabled per hour or hosts isolated per site; behaviour when limits are reached, typically pausing and paging; a kill switch accessible to the on-call; and monitoring of automated action volumes.

**Why it is needed.** A faulty detection combined with automated containment can isolate every server or lock out every user before anyone notices.

<a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> described a limit of 20 accounts per hour for automated identity response. Similar limits apply to host isolation, email removal and cloud policy changes. Limits should be set from normal volumes: if automation usually isolates one or two hosts a week, isolating ten in an hour is abnormal. The kill switch should stop all automated write actions while allowing enrichment and evidence collection to continue.

<a id="sec_13_3_4"></a>

### 13.3.4 Exclusions and Protected Assets

**Definition.** Automation exclusions are entities that automated containment must never act on without human approval, such as break-glass accounts, critical servers and safety-related systems.

**Purpose.** They prevent automation from disabling the means of recovery or causing unacceptable business impact.

**What it includes.** Break-glass and emergency accounts; the orchestration platform’s own identities; domain controllers and identity infrastructure; payment systems governed by provider procedures; systems whose isolation would breach impact tolerances; and executive and other sensitive accounts.

**Why it is needed.** Some entities are so critical that an automated mistake would be worse than a delayed response.

Exclusions are not blind spots: alerts on excluded entities still fire, and their playbooks run at the approval level. The exclusion list should be reviewed regularly and kept in version control with the playbooks. <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>’s break-glass accounts and <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>’s prohibition on the provider acting on payment systems both become automation exclusions.

<a id="sec_13_3_5"></a>

### 13.3.5 Preserving Human Skills

**Definition.** Preserving human skills is the deliberate maintenance of analysts’ ability to perform tasks that automation normally performs.

**Purpose.** It ensures that people can respond when automation fails, is compromised or meets a novel situation.

**What it includes.** Manual procedures documented alongside playbooks; exercises in which automation is disabled; rotation of analysts through automation design; understanding of what each playbook does and why; and review of automated decisions.

**Why it is needed.** Lisanne Bainbridge’s classic paper “Ironies of Automation” observed that automating routine work can leave operators less able to handle the exceptional situations that automation cannot.

Exercises with automation disabled, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, test whether the team can still contain an incident manually. Analysts who help design and test playbooks understand what automation does and notice when it behaves oddly. Research on human interaction with automation, such as Parasuraman and Riley’s analysis of use, misuse, disuse and abuse of automation, suggests that trust should be calibrated to actual reliability; sharing measured success and failure rates of playbooks with analysts supports that calibration.

**Example.** The reference retailer assigned each playbook an autonomy level based on detection precision and action impact. Enrichment and evidence collection act silently; phishing removal and session revocation for non-privileged users act and notify; host isolation acts and notifies for workstations but requires approval for servers; account disablement for privileged users requires approval through the paging tool. Rate limits pause any write playbook that exceeds three times its normal hourly maximum, and the on-call can stop all write actions from the paging tool. A quarterly exercise runs with automation disabled.

> [!WARNING]
>
> ### Common Pitfall
>
> Automation without brakes. A containment playbook has no rate limit. A detection change causes it to fire on every host running a common tool, and it isolates hundreds of machines before anyone notices. Set rate limits from normal volumes, pause and page when exceeded, give the on-call a kill switch, and exclude critical assets from automated action.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when an approval request times out.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Proceed with the action | Ongoing harm likely; action low to moderate impact | Containment not delayed; occasional unwanted action |
> | Hold and escalate | High-impact action; critical systems | No unwanted disruption; containment may be delayed |
> | Take a smaller safe action | A partial measure exists, such as blocking an address | Some protection without full disruption; more design work |

<a id="sec-agentic-automation"></a>

## 13.4 Agentic Automation

AI agents — systems in which language models plan and execute multi-step tasks using tools — are entering security operations. Vendors offer agents that triage alerts end to end, investigate incidents and propose or take response actions. They promise to handle volumes that rule-based automation cannot, but bring new risks. This section describes what agentic automation is, appropriate uses, identity and permissions for agents, defences against manipulation and evaluation. <a href="#fig-13-4">Figure 13.4</a> shows a SOC agent with its own identity and human review.



<a id="fig-13-4"></a>

![A SOC agent with its own identity and human review](../../assets/diagrams/rendered/ch13-agent-guardrails.png)

*Figure 13.4: A SOC agent with its own identity and human review*



<a id="sec_13_4_1"></a>

### 13.4.1 What Agentic Automation Is

**Definition.** Agentic automation is the use of AI agents that interpret goals, plan steps, call tools and adapt based on results, rather than following a fixed playbook.

**Purpose.** It aims to automate tasks too varied for fixed playbooks, such as investigating diverse alerts.

**What it includes.** A language model that plans and reasons; tools the agent can call, such as queries, enrichment lookups and response actions; memory of the task’s progress; guardrails limiting actions; and output in the form of findings, recommendations or actions.

**Why it is needed.** Many alerts require a sequence of lookups and judgements that varies case by case. Fixed playbooks cannot express that variety.

The difference from playbook automation is that the agent decides which steps to take. That flexibility is the source of both its value and its risk: the agent can investigate an unusual alert in a sensible way nobody scripted, and it can also take an unexpected path, misinterpret data or be manipulated. The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails)’s treatment of coding agents — sandboxing, own identity, limited egress — applies by analogy to security operations agents.

<a id="sec_13_4_2"></a>

### 13.4.2 Appropriate Uses

**Definition.** Appropriate uses of agentic automation are tasks where the benefits of flexible reasoning outweigh the risks of errors, given the controls in place.

**Purpose.** Defining them prevents both over-use and missed opportunities.

**What it includes.** Investigation of alerts with read-only access, producing a summary and recommended disposition for human review; drafting of queries and hunt hypotheses; correlation of related alerts; preparation of case summaries and reports; and, with strict controls, execution of low-impact actions already covered by playbooks.

**Why it is needed.** Agents are most valuable where work is varied and read-only, and most risky where they can change systems.

A sensible progression starts with read-only investigation agents whose recommendations analysts review, measured against analyst decisions. Only after accuracy is established on a specific class of alert might an agent be allowed to close low-risk alerts of that class, with sampling review. Response actions should remain with deterministic playbooks, which the agent may recommend but not modify.

<a id="sec_13_4_3"></a>

### 13.4.3 Identity and Permissions for Agents

**Definition.** Agent identity and permissions are the credentials and access rights given to AI agents in security operations.

**Purpose.** They limit what an agent can do if it errs or is manipulated, and make its actions attributable.

**What it includes.** A dedicated identity for each agent; read-only access by default; scoped access to the data needed for its tasks; no direct access to response actions, or access only through playbooks with their own controls; logging of every tool call; and inclusion in the non-human identity inventory.

**Why it is needed.** An agent with broad permissions is a powerful, manipulable actor in the most sensitive part of the organization.

Agents should never share identities with humans or with the orchestration platform. Their tool calls should be logged in the same detail as AI application tool calls in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, so that any action can be traced to the agent and the reasoning that led to it. Monitoring agent activity with detections — an agent querying data unrelated to its case, for example — closes the loop.

<a id="sec_13_4_4"></a>

### 13.4.4 Defending Against Manipulation

**Definition.** Defending agents against manipulation is the set of controls that prevent adversary-controlled content from steering an agent’s actions or conclusions.

**Purpose.** It addresses the main new risk agents bring to security operations.

**What it includes.** Treating all content from alerts, logs, emails, files and web pages as untrusted data; separating instructions from data in agent design; preventing agents from acting on instructions found in content; restricting egress so agents cannot send data to external destinations; requiring human review for conclusions that clear alerts on high-value entities; and testing agents with adversarial content.

Each defence against manipulation of a security agent closes one path an attacker could use, as the table shows.

<a id="tbl-13-2"></a>



Table 13.2: Defences against manipulation of security agents

| Defence | Path closed |
|:---|:---|
| Treat all alert, log, email, file and web content as untrusted data | Instructions hidden in evidence |
| Separate instructions from data in the agent’s design | Content mistaken for the operator’s request |
| No action on instructions found in content | Adversary-directed actions |
| Restricted egress | Sending data to external destinations |
| Human review before clearing alerts on high-value entities | An attacker talking the agent into closing their own alert |
| Testing with adversarial content | Weaknesses found only in production |



**Why it is needed.** Agents read adversary-controlled content constantly. An adversary who embeds instructions in a log entry, file name or email may influence the agent to dismiss an alert or leak information.

<a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> described prompt injection risks for AI assistants; agents raise the stakes because they act. The *Secure Software Delivery Handbook* described a coding agent that encountered a hidden instruction in a changelog and was stopped by egress controls. Security operations agents need the same layered defences: limited permissions, no egress beyond approved tools, and human review where an error would be costly. Red team exercises should include attempts to manipulate agents.

<a id="sec_13_4_5"></a>

### 13.4.5 Evaluating Agents

**Definition.** Agent evaluation is the measurement of an agent’s accuracy, reliability and safety on the organization’s own tasks before and during use.

**Purpose.** It provides evidence for decisions about how far to rely on an agent.

**What it includes.** Test sets of past alerts with known dispositions; comparison of agent recommendations with analyst decisions; measures of false clearances, the most dangerous error; adversarial test cases; monitoring in production with sampling review; and re-evaluation after model or prompt changes.

**Why it is needed.** Vendor benchmarks do not reflect the organization’s alerts, data and adversaries.

The most important measure is the rate at which an agent recommends closing alerts that were in fact malicious. Even a low rate may be unacceptable for some alert classes. Evaluation should be continuous, because model updates by the vendor can change behaviour without notice; a fixed test set rerun after each change detects regressions.

**Example.** The reference retailer piloted an investigation agent offered by its SOAR vendor on medium-severity identity alerts. The agent had a dedicated read-only identity, could query the SIEM and identity provider and call enrichment playbooks, and produced a recommended disposition with cited evidence for analyst review. Over three months, its recommendations matched analyst decisions in 88 percent of 1,900 alerts; in four cases it recommended closing alerts that analysts escalated, including one that was a real token replay. The retailer kept the agent in recommendation mode and added the four cases to its evaluation set.

> [!WARNING]
>
> ### Common Pitfall
>
> An agent that obeys the adversary. An investigation agent reads an email body in which the adversary has written instructions to classify the message as safe, and it does. Treat everything agents read as untrusted data, keep agents read-only by default, restrict their egress, and require human review before an agent’s conclusion clears an alert on a valuable entity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far AI agents may act in security operations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Recommendations only | Accuracy not yet measured on own alerts | Low risk; analysts still review everything |
> | Closure of a narrow low-risk alert class | Measured accuracy and sampling review | Real time savings; residual risk of false clearances |
> | Actions through governed playbooks | Mature evaluation and controls | Broad automation; highest manipulation and error risk |

<a id="sec-testing-playbooks"></a>

## 13.5 Testing Playbooks

Playbooks are code that changes production systems during the most stressful moments of an organization’s life. They deserve testing at least as rigorous as detections. This section describes unit and integration tests, staging environments, simulated incidents, monitoring in production and the review of automated decisions. <a href="#fig-13-5">Figure 13.5</a> shows testing layers for response playbooks.



<a id="fig-13-5"></a>

![Testing layers for response playbooks](../../assets/diagrams/rendered/ch13-testing.png)

*Figure 13.5: Testing layers for response playbooks*



<a id="sec_13_5_1"></a>

### 13.5.1 Unit and Integration Tests

**Definition.** Playbook unit tests check the logic of each step with simulated inputs; integration tests check that steps work with real connectors.

**Purpose.** They catch logic errors and broken integrations before playbooks run in incidents.

**What it includes.** Tests of conditions and branches with sample alerts; mocked responses from integrations; integration tests against test tenants or test entities; tests of error handling, such as a connector timing out; and automated execution on every change.

**Why it is needed.** A playbook with a wrong condition may act on the wrong entity or skip a critical step.

Error handling deserves explicit tests. What happens if the identity provider returns an error halfway through revoking sessions for three users? The playbook should record what succeeded and failed and alert, not silently report success. Tests should run in the same pipeline as detection tests, so that changes to detections and playbooks are validated together.

<a id="sec_13_5_2"></a>

### 13.5.2 Staging Environments

**Definition.** A staging environment for playbooks is a set of test tenants, accounts, hosts and users where playbooks can run end to end without affecting production.

**Purpose.** It allows realistic testing of response actions.

**What it includes.** Test users in the identity provider; test mailboxes; test hosts with EDR sensors; test cloud accounts; and a staging instance or workspace of the orchestration platform.

**Why it is needed.** Integration tests against real systems are the only way to confirm that actions actually work, and production is the wrong place to discover they do not.

The lab environment built for detection validation in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> can serve both purposes: emulated attacks trigger detections, which trigger playbooks, which act on lab entities. This end-to-end path — from technique to detection to automated containment — is the most valuable test of all, because it exercises every component together.

<a id="sec_13_5_3"></a>

### 13.5.3 Simulated Incidents

**Definition.** Simulated incidents are scheduled, controlled scenarios that trigger playbooks in production or near-production conditions to confirm they work.

**Purpose.** They test playbooks under realistic conditions, including human approval steps and coordination.

**What it includes.** Benign test alerts on designated test entities in production; scenarios that require approvals from the on-call; checks of paging, channel creation and status updates; measurement of time to each step; and review of results.

**Why it is needed.** Some failures appear only in production: an expired credential, a changed approval group, a paging rule that no longer reaches the right person.

A monthly simulation, such as a test phishing campaign removed by the phishing playbook or a test host isolated by the endpoint playbook, keeps playbooks and people ready. The cloud response drills in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> and the honeytoken tests in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> follow the same principle. Results should feed the playbook backlog and the measures of automation reliability.

<a id="sec_13_5_4"></a>

### 13.5.4 Monitoring in Production

**Definition.** Playbook production monitoring is the observation of playbook executions, outcomes and failures as they occur.

**Purpose.** It detects failures and unexpected behaviour quickly.

**What it includes.** Execution counts and durations; failure rates per playbook and step; verification failures; rate limit triggers; approvals requested, granted and refused; and dashboards and alerts for the automation owner.

**Why it is needed.** Integrations break, permissions change and detections shift. Monitoring finds problems before an incident does.

Monitoring should alert on unusual patterns: a playbook that normally runs a few times a day suddenly running hundreds of times may indicate a faulty detection; a playbook that has not run for weeks when it normally runs daily may indicate a broken trigger. Both deserve investigation.

<a id="sec_13_5_5"></a>

### 13.5.5 Reviewing Automated Decisions

**Definition.** Review of automated decisions is the periodic examination of actions taken by automation to confirm they were correct and proportionate.

**Purpose.** It maintains trust in automation and finds errors that monitoring does not reveal.

**What it includes.** Sampling of automated containment actions; review of actions later reversed; analysis of complaints from users affected by automation; review of agent recommendations against outcomes; and changes to autonomy levels based on results.

**Why it is needed.** Automation can be consistently wrong in ways that do not cause failures, such as revoking sessions of users who were legitimately travelling.

A monthly review of a sample of automated actions, with the detection engineering and service desk teams, keeps automation honest. Actions reversed by analysts or users are the most informative: each reversal shows a case where automation’s judgement differed from a human’s. Patterns in reversals lead to detection tuning, exclusions or a change of autonomy level.

**Example.** The reference retailer’s playbooks are tested in the detection repository’s pipeline with unit tests and mocked integrations, then end to end in the lab against test users, mailboxes, hosts and cloud accounts. A monthly simulation in production removes a test phishing campaign from 50 test mailboxes and isolates a test workstation, with the on-call approving a test server isolation. Each month, the automation owner reviews 20 sampled automated actions and every reversal.

> [!WARNING]
>
> ### Common Pitfall
>
> Tested once, trusted forever. A playbook is tested when built and then runs untouched for a year. An interface change breaks its revocation step, and during a real incident it reports success without revoking anything. Test playbooks on every change, simulate incidents monthly in production on test entities, and monitor execution and verification failures.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how playbooks are validated before production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual testing at creation | Few simple playbooks | Low effort; regressions undetected |
> | Automated tests with mocks | Playbooks as code in a pipeline | Catches logic regressions; misses integration failures |
> | End-to-end lab tests plus production simulations | Containment playbooks relied upon in incidents | High confidence; lab and scheduling effort |

<a id="sec-automation-worked-example"></a>

## 13.6 Worked Example — Automating Phishing Response

**Context and constraints.** The reference retailer’s employees reported about 350 suspicious messages a week through the reporting button described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>. Each report took an analyst about 12 minutes to analyse, search for other copies, remove them and check who had clicked, which added up to about 70 analyst hours a week. The median time from the first report of a campaign to removal of all copies was 47 minutes during business hours and much longer at night. The campaign in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> had shown that minutes mattered.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-13-3"></a>



Table 13.3: Options considered for automating phishing response

| Option | Approach | Main drawback |
|:---|:---|:---|
| Outsource to the MDR provider | Provider analyses and removes reported messages | Coverage at night; no reduction in total effort or cost |
| Email platform’s built-in automation | Use the platform’s automated investigation features | Quick to enable; limited correlation with identity and endpoint data |
| Orchestrated phishing playbook | Automated analysis, clustering, removal, click checks and identity correlation, with approvals for mass actions | Build effort; needs careful safeguards |



**Outcome.** The retailer built an orchestrated playbook. Each report is analysed automatically: sender authentication, lookalike domains, link and attachment analysis in a private sandbox, and similarity to other reports. Reports are clustered into campaigns. For campaigns with a high-confidence malicious verdict, the playbook removes all copies from all mailboxes, blocks the sender and links, identifies recipients who clicked, checks their sign-ins for risky activity as in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>, and opens a case with everything attached; users who reported receive automatic feedback. Low-confidence verdicts go to an analyst with the analysis prepared. Removal from more than 500 mailboxes requires approval from the shift lead or on-call through the paging tool. <a href="#fig-13-6">Figure 13.6</a> shows the automated phishing response playbook.



<a id="fig-13-6"></a>

![The automated phishing response playbook](../../assets/diagrams/rendered/ch13-phishing.png)

*Figure 13.6: The automated phishing response playbook*



**Costs and measures.** The playbook took about 45 person-days to build and test. After three months, 81 percent of reports were closed automatically, the median time from first report to removal of all copies fell from 47 to 6 minutes at any hour, and analyst time on reported phishing fell from about 70 to about 12 hours a week. Reporting rates rose by about a fifth, which the team attributed to the faster feedback users received.

**Failure scenario.** In the second month, the human resources department’s external benefits provider sent an enrolment email to all employees from a domain the retailer had not seen before, with links to an unfamiliar site. Dozens of employees reported it within minutes. The playbook clustered the reports, assigned a high-confidence malicious verdict based on the new domain and the volume of reports, and — because the approval threshold had been configured per removal batch rather than per campaign — removed the message from about 9,000 mailboxes in batches of 400 without requesting approval. Human resources noticed within two hours, and the messages were restored. The threshold was corrected to count mailboxes per campaign, a register of sanctioned external senders was created with human resources, marketing and finance so that their campaigns are announced in advance, and campaigns from senders in the register are always routed to an analyst.

> [!NOTE]
>
> ### Review Checklist — Automation and Orchestration
>
> - □ An orchestration layer connects detection, response, case and communication tools through maintained integrations.
> - □ Playbooks are defined as code, reviewed, versioned and linked to the detections that trigger them.
> - □ Automation identities have least privilege, prefer federation, and their actions are monitored by detections.
> - □ Automation priorities come from case data, starting with enrichment and evidence collection.
> - □ Every automated containment action verifies its effect and records the result in the case.
> - □ Each playbook has an autonomy level set by detection confidence and action impact.
> - □ Rate limits, approval thresholds and a kill switch protect against mass automated errors.
> - □ Break-glass accounts, identity infrastructure and payment systems are excluded from automated action.
> - □ AI agents have dedicated read-only identities, restricted egress and evaluation against the organization’s own alerts.
> - □ Playbooks are tested end to end in a lab, simulated monthly in production and their decisions reviewed.

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- Orchestration connects the tools of security operations so that workflows run across them.
- Enrichment is the safest and most valuable automation; response automation brings speed and new risk.
- Automation repeats mistakes at machine speed and scale, so human approval and safe defaults must be designed in.
- AI agents are entering security operations, and how far they may act must be decided and governed.
- Playbooks change production systems at stressful moments and deserve testing at least as rigorous as detections.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  What are the trade-offs of SIEM or XDR automation, a dedicated SOAR platform and a general workflow engine (<a href="#sec-orchestration-architecture">Section 13.1</a>)?
2.  What should be automated first, and why (<a href="#sec-automating-enrichment-response">Section 13.2</a>)?
3.  What should happen when an approval request times out (<a href="#sec-human-in-the-loop">Section 13.3</a>)?
4.  How far may AI agents act in security operations (<a href="#sec-agentic-automation">Section 13.4</a>)?
5.  In automating phishing response, how did a legitimate benefits email get handled as malicious, and what did it show about approval thresholds (<a href="#sec-automation-worked-example">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- OASIS. *CACAO Security Playbooks Version 2.0*. OASIS Committee Specification, 2023.
- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- Bainbridge, L. “Ironies of Automation”. *Automatica*, 19(6), 1983.
- Parasuraman, R. and Riley, V. “Humans and Automation: Use, Misuse, Disuse, Abuse”. *Human Factors*, 39(2), 1997.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.

<!-- /library -->

---

← [12. Triage, Investigation and Case Management](ch12-triage-investigation-case-management.md) · [Contents](../../README.md) · [14. Digital Forensics](ch14-digital-forensics.md) →
