← [18. Regulatory Notification and Reporting](ch18-regulatory-notification.md) · [Contents](../../README.md) · [20. Exercises and Adversary Emulation](ch20-exercises-adversary-emulation.md) →

<a id="sec-post-incident-learning"></a>

# 19. Post-Incident Learning

Every incident is expensive. The only way to recover part of that cost is to learn from it: to understand why the adversary succeeded, why detection and response took as long as they did, and what would make the next incident less likely or less harmful. Organizations that review incidents well improve steadily; those that close incidents and move on repeat them. Learning is not automatic. It requires a culture in which people can describe what happened without fear, methods that look beyond the nearest human error, discipline in tracking improvements to completion, and willingness to share lessons. This chapter describes blameless reviews for security incidents, causes and contributing factors, tracking improvements, sharing lessons and learning from near misses. It builds on the post-incident practices in [Section 14.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_5) and the learning culture in [Section 25.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-quality), adapting reliability engineering practice to the particular conditions of security incidents.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Incidents are closed without any review, or reviews end with “user error” as the cause.
> - The same kind of incident keeps happening.
> - Improvement actions from past incidents are open months later, and nobody knows whether they worked.
> - People are reluctant to report mistakes for fear of blame.
> - Security and reliability teams review their incidents in different ways and do not learn from each other.

> [!TIP]
>
> ### Key Takeaway
>
> Review every significant incident and a sample of smaller ones in a blameless way that seeks understanding rather than culprits; look for the several conditions that combined, including those that made the adversary’s work easy and the defence slow; turn findings into a few specific, owned and verified actions; share lessons widely while protecting sensitive details; and learn from near misses and successes as well as failures.

<a id="sec-blameless-reviews"></a>

## 19.1 Blameless Reviews for Security Incidents

A post-incident review is a structured examination of an incident to understand what happened and how to improve. Reliability engineering has developed blameless review practices, described in Google’s site reliability engineering guidance and Etsy’s debriefing facilitation guide, that security can adopt. Security incidents add specific conditions: an intelligent adversary, legal and regulatory sensitivity, and confidentiality. This section describes the principles of blameless review, when to review, preparation, running the review and the specific constraints of security incidents. <a href="#fig-19-1">Figure 19.1</a> shows the post-incident review process from trigger to shared lessons.



<a id="fig-19-1"></a>

![The post-incident review process from trigger to shared lessons](../../assets/diagrams/rendered/ch19-review.png)

*Figure 19.1: The post-incident review process from trigger to shared lessons*



<a id="sec_19_1_1"></a>

### 19.1.1 Principles of Blameless Review

**Definition.** A blameless review is a post-incident review that assumes people acted reasonably given what they knew, the pressures they faced and the tools they had, and seeks to understand those conditions rather than to assign blame.

**Purpose.** It encourages people to describe honestly what they saw, thought and did, which is the only way to understand an incident fully.

**What it includes.** An explicit statement of the blameless principle at the start of each review; focus on systems, processes and conditions; curiosity about why actions made sense at the time; separation of the review from any disciplinary process; and leadership support.

**Why it is needed.** If people fear blame, they hide mistakes, shape their accounts and avoid reporting. The organization then learns only the official version, which rarely contains the real lessons.

Blameless does not mean without accountability. People remain accountable for taking part honestly and for completing the improvements agreed. The rare cases of deliberate wrongdoing are handled through separate processes, such as the insider case group described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>, not through the review. Leaders set the tone: when an executive asks “who clicked the link?” the review has already failed; when they ask “what made the link convincing and what stopped us detecting it sooner?”, learning can start.

<a id="sec_19_1_2"></a>

### 19.1.2 When to Review

**Definition.** Review criteria are the rules that determine which incidents receive a post-incident review and how deep it is.

**Purpose.** They focus review effort where learning is most valuable.

**What it includes.** Mandatory reviews for incidents at levels 1 and 2 under the scale of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; reviews for incidents that missed a service level or revealed a detection gap; a sample of lower-severity incidents; reviews of near misses, described in <a href="#sec-near-misses">Section 19.5</a>; and lighter formats for smaller incidents.

**Why it is needed.** Reviewing everything in depth is impossible; reviewing only disasters misses the frequent small incidents that reveal systemic weaknesses.

A tiered approach works: a full review with a facilitator for level 1 and level 2 incidents, a short structured write-up by the case owner for level 3 incidents that missed a target or revealed a gap, and a monthly review of a sample of closed cases, which overlaps with the triage quality review described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>. The review should take place within a few weeks of closure, while memories are fresh, but after people have had time to rest.

<a id="sec_19_1_3"></a>

### 19.1.3 Preparing the Review

**Definition.** Preparing the review is the collection of the timeline, evidence and perspectives needed before the review meeting.

**Purpose.** It makes the meeting productive by starting from facts.

**What it includes.** A draft timeline from the case, the crisis decision log and system records; key decisions and the information available at each; detection and response measures such as time to detect, to escalate, to contain and to recover; short individual conversations with participants; and a list of questions to explore.

**Why it is needed.** A review that spends its time reconstructing the timeline has no time left for understanding.

The case management system described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> provides most of the timeline, if it was kept well during the incident. The facilitator, who should not have been a main participant, holds short one-to-one conversations before the meeting, because people often say more in private than in a group. The draft timeline is shared in advance so that participants can correct it.

<a id="sec_19_1_4"></a>

### 19.1.4 Running the Review

**Definition.** Running the review is the facilitation of the review meeting so that it produces understanding and agreed improvements.

**Purpose.** It brings participants’ perspectives together into a shared understanding.

**What it includes.** A facilitator trained in blameless review; participants from all involved teams, including business, IT and suppliers where relevant; a walk through the timeline focusing on decision points; questions such as “what did you know at that point?” and “what made that the reasonable thing to do?”; identification of contributing factors; discussion of what went well; and agreement on a small number of improvement actions.

**Why it is needed.** Without facilitation, reviews drift into blame, defensiveness or premature solutions.

Etsy’s debriefing guide emphasizes exploring the local rationality of each participant: why their actions made sense to them at the time. Questions that start with “why didn’t you” imply blame; questions that start with “what was it like” or “what were you seeing” invite description. The facilitator should also ask what went well, because successful adaptations — an analyst who noticed something odd, a store manager who isolated a till quickly — are as important to understand as failures.

<a id="sec_19_1_5"></a>

### 19.1.5 Constraints Specific to Security Incidents

**Definition.** The constraints specific to security incidents are the conditions that make security reviews different from reliability reviews: the adversary, legal sensitivity, confidentiality and ongoing risk.

**Purpose.** Recognizing them lets reviews adapt without losing their value.

**What it includes.** The adversary as an intelligent actor whose choices exploited conditions; legal privilege and regulatory investigations, which may affect what is written down; confidentiality of details such as unremediated weaknesses; insider cases, where blameless review must not prejudice employment processes; and the possibility that the adversary is still present or will return.

**Why it is needed.** Applying reliability practice unchanged can expose sensitive details or conflict with legal advice; abandoning review because of these constraints loses the learning.

Legal counsel should agree in advance how reviews of incidents under investigation are documented, for example a privileged detailed review and a non-privileged summary of lessons and actions. Unremediated weaknesses should be recorded with restricted access until fixed. The adversary’s role should be analysed but not used to excuse defensive gaps: the question is not only “what did the adversary do?” but “what conditions made it work, and what made our detection and response slower than it could have been?”

**Example.** The reference retailer holds full reviews for all level 1 and level 2 security incidents, using the same format and trained facilitators as its site reliability engineering team, so that the two disciplines learn from each other. In the first year it held 14 full reviews and 31 short write-ups. Legal counsel agreed a two-part format for incidents with regulatory interest: a privileged detailed analysis and an open summary of lessons and actions.

> [!WARNING]
>
> ### Common Pitfall
>
> The root cause is the user. A review concludes that an employee clicked a phishing link and recommends more awareness training. The conditions that made the attack work — no phishing-resistant authentication for that group, a session that stayed valid for hours, a detection that did not cover that sign-in path — are not examined. Treat human actions as the starting point of analysis, not its end.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who facilitates post-incident reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Trained facilitators from outside the incident | Default for level 1 and level 2 incidents | Neutral and thorough; needs a pool of trained people |
> | Incident commander facilitates | Smaller incidents; few facilitators available | Fast; may defend own decisions |
> | External facilitator | Very severe incidents or conflict between teams | Independent; cost and less context |

<a id="sec-causes-contributing-factors"></a>

## 19.2 Causes and Contributing Factors

Incidents rarely have one cause. They emerge when several conditions combine: a vulnerability, a missing control, a detection gap, a delay in response, a decision made under pressure. Understanding these contributing factors, rather than a single root cause, produces better improvements. Research on human error, such as *Behind Human Error* by Woods and colleagues, shows why. This section describes moving beyond a single root cause, human error as a starting point, the adversary and the defence, analysis techniques and analysis of detection and response performance. <a href="#fig-19-2">Figure 19.2</a> shows how contributing factors combine across prevention, detection, response and organization.



<a id="fig-19-2"></a>

![Contributing factors combine across prevention, detection, response and organization](../../assets/diagrams/rendered/ch19-factors.png)

*Figure 19.2: Contributing factors combine across prevention, detection, response and organization*



<a id="sec_19_2_1"></a>

### 19.2.1 Beyond a Single Root Cause

**Definition.** Moving beyond a single root cause means identifying the several conditions and interactions that together allowed an incident to happen and to have its impact.

**Purpose.** It produces a fuller understanding and more effective improvements.

**What it includes.** Contributing factors in prevention, detection, response and recovery; organizational factors such as priorities, resourcing and ownership; technical factors such as configuration and design; and interactions between them.

**Why it is needed.** The search for a single root cause stops at the first plausible answer, usually the nearest human or technical failure, and misses the conditions that would let a different incident happen the same way.

Incidents in complex systems arise from combinations of conditions, many of which existed for a long time without harm. Removing any one of them might have prevented this incident, but removing only one leaves the others in place for the next. The output of analysis should be a set of contributing factors, each with evidence, from which the review selects the improvements with the most leverage.

<a id="sec_19_2_2"></a>

### 19.2.2 Human Error as a Starting Point

**Definition.** Treating human error as a starting point means asking why an action that turned out badly made sense to the person at the time, rather than treating the error as an explanation.

**Purpose.** It reveals the conditions — design, information, pressure, training — that shaped people’s actions.

**What it includes.** Reconstruction of what people knew and saw; the goals and pressures they faced; the tools and interfaces they used; the procedures they followed or adapted; and the hindsight bias that makes the right action look obvious afterwards.

**Why it is needed.** People act reasonably given their situation. If an action was wrong, the situation was arranged so that the wrong action looked right, and someone else in the same position might have done the same.

*Behind Human Error* describes how hindsight bias makes outcomes seem predictable and actions seem careless when they were not at the time. In security incidents, typical findings include alerts that looked like the many false positives before them, phishing messages that matched real business processes, and procedures that conflicted with time pressure. The improvement is then to the alert, the process or the procedure, not only to the person.

<a id="sec_19_2_3"></a>

### 19.2.3 The Adversary and the Defence

**Definition.** Analysing the adversary and the defence means examining both what the adversary did and why the defence did not stop, detect or contain it sooner.

**Purpose.** It keeps attention on what the organization can change.

**What it includes.** The adversary’s techniques mapped to <span data-source="mitre-attack">ATT&CK;</span>; for each technique, whether a preventive control, detection or response action existed and why it did not work; the timing of each stage; and comparison with the threat profile described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>.

For each adversary technique, the review asks which defence existed and why it did not work, as the table illustrates with a store ransomware case.

<a id="tbl-19-1"></a>



Table 19.1: Defences against each adversary technique in a store ransomware case

| Technique | Prevention | Detection | Response |
|:---|:---|:---|:---|
| Phishing for supplier credentials | Supplier accounts without phishing-resistant authentication | Sign-in from a new country not alerted | None |
| Remote access through the supplier gateway | Gateway allowed access outside agreed hours | Session logged but not monitored | None |
| Credential dumping on a store server | No credential protection on legacy servers | EDR alert raised | Triage delayed by a queue backlog |
| Shadow copy deletion | Not preventable with the rights held | Detected | Isolation of store servers within minutes |



**Why it is needed.** Focusing only on the adversary — “it was a sophisticated attack” — excuses defensive gaps. Focusing only on the defence ignores what the adversary’s choices reveal about future attacks.

Mapping the incident to ATT&CK; techniques and checking each against the detection coverage described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> turns a narrative into a structured gap analysis. Each technique becomes a question: was it prevented, detected, responded to? If not, why not? The answers feed detection requests, hardening and threat intelligence. Incidents also test the threat profile: an adversary or technique not in the profile is itself a finding.

<a id="sec_19_2_4"></a>

### 19.2.4 Analysis Techniques

**Definition.** Analysis techniques are structured methods for finding contributing factors, such as timeline analysis, causal analysis based on systems theory and structured questioning.

**Purpose.** They make analysis systematic and reduce bias.

**What it includes.** Detailed timelines with decision points; the “five whys”, used with care; causal analysis based on systems theory, as described in Leveson’s CAST handbook, which looks at control structures and why they failed to enforce safety constraints; categories of contributing factors such as technology, process, people and organization; and evidence for each factor.

**Why it is needed.** Unstructured discussion follows the loudest voices and the first explanation.

The “five whys” can be useful but tends to follow a single chain and stop at a convenient answer. CAST and similar systems approaches ask, for each control that should have prevented or limited the incident, why it did not: was it missing, inadequate, not followed, or undermined by other pressures? For most security incidents, a timeline with decision points, structured questions about each prevention, detection and response stage, and categorized contributing factors give most of the benefit without formal training in any method.

<a id="sec_19_2_5"></a>

### 19.2.5 Analysing Detection and Response Performance

**Definition.** Analysing detection and response performance means measuring how the incident’s detection, escalation, containment and recovery compared with targets and with what was possible.

**Purpose.** It identifies where time was lost and why.

**What it includes.** Time from first adversary activity to detection; from detection to triage and escalation; from escalation to containment; from containment to recovery; comparison with service levels described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>; identification of delays and their causes; and the measures that feed <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>.

**Why it is needed.** Dwell time and response time determine impact. Knowing where time was lost directs improvement.

Each delay has a story: an alert that sat in a queue, a page that went to the wrong person, an approval that took hours, a log source that was not searchable. The failure scenarios in this book’s worked examples are typical: an escalation to an old mailbox in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, a refresh token that kept access in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>, an autoscaling group that destroyed evidence in <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a>. Performance analysis makes these delays visible and comparable across incidents.

**Example.** The reference retailer’s review template has four sections: timeline with decision points; technique-by- technique analysis of prevention, detection and response; detection and response performance against service levels; and contributing factors in four categories. Each contributing factor must cite evidence from the case.

> [!WARNING]
>
> ### Common Pitfall
>
> Sophisticated attacker, nothing to learn. The review concludes that the adversary was highly skilled and that the incident could not reasonably have been prevented. On examination, the adversary used common techniques that detections did not cover and a vulnerability that had been known for months. Analyse what the defence missed, technique by technique, regardless of how capable the adversary was.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of causal analysis.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Timeline and structured questions | Most reviews | Good insight with moderate effort |
> | Formal systems analysis such as CAST | Severe or recurring incidents with organizational causes | Deep insight; needs training and time |
> | Five whys only | Simple, low-severity incidents | Quick; tends to find a single, convenient cause |

<a id="sec-tracking-improvements"></a>

## 19.3 Tracking Improvements

A review that produces actions nobody completes changes nothing. Tracking improvements turns findings into lasting change. This section describes writing good actions, ownership and prioritization, tracking to completion, verifying effectiveness and measuring the learning programme. <a href="#fig-19-3">Figure 19.3</a> shows the life of an improvement action from finding to verified closure.



<a id="fig-19-3"></a>

![The life of an improvement action from finding to verified closure](../../assets/diagrams/rendered/ch19-actions.png)

*Figure 19.3: The life of an improvement action from finding to verified closure*



<a id="sec_19_3_1"></a>

### 19.3.1 Writing Good Actions

**Definition.** Good improvement actions are specific, owned, time-bound changes that address a contributing factor and whose completion can be verified.

**Purpose.** They make improvement concrete and checkable.

**What it includes.** A clear statement of the change; the contributing factor it addresses; an owner; a due date; a definition of done; and a way to verify that it works.

**Why it is needed.** Vague actions such as “improve monitoring” or “raise awareness” cannot be completed or verified and are quietly abandoned.

Compare “improve detection of cloud credential misuse” with “add a detection for instance role credentials used from outside the cloud provider, deployed to production and validated by the purple team by the end of next month”. The second can be done, checked and closed. Reviews should agree a few actions with high leverage rather than many small ones; a review that produces 30 actions usually completes few of them.

<a id="sec_19_3_2"></a>

### 19.3.2 Ownership and Prioritization

**Definition.** Ownership and prioritization assign each action to a named person or team with authority to complete it, and rank actions against other work.

**Purpose.** They ensure actions are actually done.

**What it includes.** Owners in the teams that can make the change, which are often outside security; agreement from the owner’s manager; priority set against the team’s other work; and escalation when actions conflict with other priorities.

**Why it is needed.** Many improvements require changes by IT, engineering or business teams with their own priorities. Without agreement, actions sit in security’s list and are never done.

Owners should be present at or consulted after the review and agree to the action and its date. Actions that need funding or significant effort should go through the normal planning process with the incident’s evidence as justification. Where an action is not accepted, the risk should be recorded and accepted explicitly, as the exception process described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance) requires.

<a id="sec_19_3_3"></a>

### 19.3.3 Tracking to Completion

**Definition.** Tracking to completion is the monitoring of improvement actions until they are done, with regular reporting of status and overdue items.

**Purpose.** It keeps actions visible and prevents them from being forgotten.

**What it includes.** Actions recorded in the owning team’s backlog, linked to the incident; a central view of all post-incident actions; regular review of status; reporting of overdue actions to management; and clear rules for changing dates or cancelling actions.

**Why it is needed.** Without tracking, actions drift, and the next incident reveals the same gap.

Actions should live in the tools teams already use, such as engineering backlogs, rather than in a separate security list, so that they compete fairly with other work and are visible to the people doing it. A central report drawn from those tools shows the security leadership the overall picture. Overdue actions for severe incidents should be reported to the executive team, alongside the measures described in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>.

<a id="sec_19_3_4"></a>

### 19.3.4 Verifying Effectiveness

**Definition.** Verifying effectiveness is checking that a completed action actually addresses the contributing factor it was meant to fix.

**Purpose.** It confirms that improvement happened, not just that work was done.

**What it includes.** Tests of new detections through the validation described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; purple team exercises, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, that replay the incident’s techniques; checks that configuration changes are in place across the estate; and review of whether similar incidents have recurred.

**Why it is needed.** Actions can be completed in a way that does not work: a detection with a wrong query, a configuration applied to some systems but not others, a procedure that nobody follows.

The most convincing verification is to replay the incident: emulate the adversary’s techniques in the lab or in production with a purple team and confirm that prevention, detection and response now work. The retailer replays the techniques of every level 1 and level 2 incident in its next purple team exercise. Verification is part of the action’s definition of done.

<a id="sec_19_3_5"></a>

### 19.3.5 Measuring the Learning Programme

**Definition.** Measuring the learning programme means tracking whether post-incident learning is happening and making a difference.

**Purpose.** It shows whether the investment in reviews and actions produces improvement.

**What it includes.** Percentage of qualifying incidents reviewed; time from closure to review; number of actions and percentage completed on time; percentage verified; recurrence of incidents with the same contributing factors; and participants’ views of the reviews’ value.

**Why it is needed.** Learning programmes can become ritual: reviews held, actions written, nothing changed. Measures reveal this.

Recurrence is the most meaningful measure: are the same contributing factors appearing in new incidents? A tag for each contributing factor category in the case system allows this analysis. A falling number of incidents with known, previously identified factors suggests learning is working.

**Example.** The reference retailer’s post-incident actions live in the owning teams’ backlogs with a common label, and a weekly report shows overdue actions to the security leadership; actions from level 1 and level 2 incidents overdue by more than a month go to the executive committee. In the first year, the 14 full reviews produced 63 actions, 81 percent of which were completed on time and 70 percent verified by test or exercise.

> [!WARNING]
>
> ### Common Pitfall
>
> Thirty actions, three done. A thorough review produces a long list of improvements. They are assigned to many teams, most of whom were not at the review, and only a few are ever completed. Agree a small number of high-leverage actions with owners who accept them, track them in the owners’ backlogs and verify them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where improvement actions are tracked.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In owning teams’ backlogs with a common label and central report | Most organizations | Actions compete fairly and stay visible; needs a reporting view |
> | Central security action register | Few owning teams or strong central governance | Easy oversight; actions may be ignored by owners |
> | In the incident record only | Very small teams | Simple; actions are easily forgotten |

<a id="sec-sharing-lessons"></a>

## 19.4 Sharing Lessons

Lessons that stay with the review participants help only them. Sharing lessons spreads learning across the organization and, where appropriate, beyond it. This section describes internal sharing, reporting to leadership, sharing with engineering teams, external sharing and protecting sensitive details. <a href="#fig-19-4">Figure 19.4</a> shows where the lessons of a review are shared.



<a id="fig-19-4"></a>

![Where the lessons of a review are shared](../../assets/diagrams/rendered/ch19-sharing-lessons.png)

*Figure 19.4: Where the lessons of a review are shared*



<a id="sec_19_4_1"></a>

### 19.4.1 Internal Sharing

**Definition.** Internal sharing is the communication of incident lessons to people across the organization who can benefit from them.

**Purpose.** It spreads learning beyond the teams directly involved.

**What it includes.** Short written summaries of reviews; regular sessions where teams present incidents; a searchable library of reviews; inclusion of lessons in training and onboarding; and stories in internal communication.

**Why it is needed.** Many lessons apply widely: a weakness found in one team’s service may exist in others; a response technique that worked may help other responders.

Short, readable summaries reach more people than long reports. A monthly session where an incident is presented, in the blameless spirit, by the people involved, builds both learning and culture. The retailer’s security and site reliability teams hold a joint monthly incident review session open to all engineers.

<a id="sec_19_4_2"></a>

### 19.4.2 Reporting to Leadership

**Definition.** Reporting to leadership is the communication of incident lessons and improvement status to executives and the board.

**Purpose.** It informs risk decisions, investment and priorities.

**What it includes.** Summaries of significant incidents, their impact and their main contributing factors; status of improvement actions; trends across incidents; and requests for decisions or resources.

**Why it is needed.** Executives decide priorities and budgets. Lessons that require investment or organizational change need their support.

Leadership reports should connect incidents to risk: “this incident shows that our recovery for warehouse systems has not been rehearsed since the upgrade” leads to a decision; a technical narrative does not. The board scorecard described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> and the measures in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> provide the context.

<a id="sec_19_4_3"></a>

### 19.4.3 Sharing with Engineering Teams

**Definition.** Sharing with engineering teams is the communication of lessons that affect how systems are designed, built and operated.

**Purpose.** It feeds security lessons into engineering practice so that new systems avoid old weaknesses.

**What it includes.** Lessons translated into engineering terms; updates to secure design guidance, threat models and paved road templates; new tests or policies in delivery pipelines, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch17-policy-as-code-and-guardrails.md#sec-guardrails-stages) describes; and participation of engineers in reviews.

**Why it is needed.** Many contributing factors lie in design and delivery choices. Unless engineering teams learn from incidents, the same choices are made again.

The most durable form of learning is a change to the paved road: a template, a policy or a pipeline check that makes the secure choice the default. After the compromised dependency incident in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>, for example, the dependency update cooldown became part of the standard pipeline for all teams, not only the storefront.

<a id="sec_19_4_4"></a>

### 19.4.4 External Sharing

**Definition.** External sharing is the communication of incident lessons to peers, communities and the public.

**Purpose.** It helps others defend themselves and builds trust and reputation.

**What it includes.** Indicators and techniques shared through sector communities under the <span data-source="tlp-2-0">Traffic Light Protocol</span>; anonymized case studies shared with peers; conference talks and publications; and public post-incident reports where appropriate.

Each audience receives lessons in its own form, as the table summarizes.

<a id="tbl-19-2"></a>



Table 19.2: How lessons are shared with each audience

| Audience | Form | Content |
|:---|:---|:---|
| Staff across the organization | Summaries, sessions, review library, training | What happened and what changed |
| Leadership | Summaries and trends | Impact, contributing factors, action status, decisions needed |
| Engineering teams | Guidance, templates, pipeline tests | Lessons in engineering terms |
| Sector communities | Indicators and techniques under TLP | What peers can detect and block |
| The public | Post-incident reports, where appropriate | An account of the incident and the response |



**Why it is needed.** Adversaries reuse techniques across organizations. Sharing what worked and what did not helps the whole sector.

Legal counsel and communications should approve external sharing, which should exclude details that would help adversaries or harm the organization’s legal position. Some organizations publish post-incident reports for major public incidents; they can build trust when honest and specific.

<a id="sec_19_4_5"></a>

### 19.4.5 Protecting Sensitive Details

**Definition.** Protecting sensitive details means controlling access to information in reviews that could cause harm if disclosed.

**Purpose.** It allows honest analysis without exposing the organization or individuals.

**What it includes.** Restricted access to details of unremediated weaknesses; removal of personal names from widely shared summaries; privileged handling where legal counsel requires; and review of summaries before wider distribution.

**Why it is needed.** Reviews contain information about weaknesses, individuals’ actions and legal positions. Careless sharing can harm individuals, help adversaries or create legal exposure.

Summaries for wide sharing should describe roles rather than names — “the on-call analyst” rather than a person — which also reinforces the blameless principle. Details of weaknesses can be shared widely once they are fixed.

**Example.** The reference retailer publishes a one-page summary of each full review on its internal engineering site, naming roles rather than people and omitting unremediated weaknesses until fixed. Twice a year, anonymized lessons are shared with the European retail sharing community, and the threat intelligence analyst shares indicators within days of an incident.

> [!WARNING]
>
> ### Common Pitfall
>
> Lessons locked in the security team. Reviews are held and documented within security, and their findings never reach the engineering teams whose design choices contributed. The same weakness appears in the next service they build. Share lessons in engineering terms and turn them into paved road changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how widely to share post-incident reviews internally.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open summaries for all staff, details restricted | Most organizations | Broad learning; requires careful summaries |
> | Reviews shared with involved teams only | Highly sensitive environments | Limits exposure; limits learning |
> | Full reviews open to all staff | Mature blameless culture with few sensitive details | Maximum learning; risk of exposing weaknesses |

<a id="sec-near-misses"></a>

## 19.5 Learning from Near Misses

Incidents are not the only source of learning. Near misses — events that could have caused harm but did not — reveal the same weaknesses at much lower cost. Exercises, red team findings and successful responses also teach. This section describes near misses, capturing them, other learning sources, trend analysis across incidents and learning from success.

<a id="sec_19_5_1"></a>

### 19.5.1 What a Near Miss Is

**Definition.** A near miss is an event in which a weakness was exposed or an adversary made progress, but harm was prevented by chance, by a late control or by a quick reaction.

**Purpose.** Recognizing near misses lets the organization learn from weaknesses before they cause harm.

**What it includes.** Attacks stopped by a single remaining control; misconfigurations found before exploitation; detections that fired late but in time; mistakes caught before impact; and exercise findings that would have been incidents in real life.

**Why it is needed.** Near misses are far more frequent than incidents and reveal the same contributing factors, at no cost beyond the time to analyse them.

The difference between a near miss and an incident is often luck. An exposed storage bucket found by a scanner before anyone accessed it, or a phishing campaign that reached mailboxes but that nobody happened to act on, shares the contributing factors of the incidents that would have followed. Treating near misses as learning opportunities, rather than as relief, multiplies the organization’s learning.

<a id="sec_19_5_2"></a>

### 19.5.2 Capturing Near Misses

**Definition.** Capturing near misses is the low-friction reporting and recording of near misses so that they can be analysed.

**Purpose.** It ensures near misses are not lost.

**What it includes.** A simple way to report, such as a form or chat command; encouragement and recognition for reporting; recording in the case system with a near-miss label; light review; and aggregation for trend analysis.

**Why it is needed.** Near misses are often noticed by individuals who fix them quietly. Without capture, the organization never learns of them.

Reporting must be easy and safe: people will not report their own near misses if they fear blame. Recognition, such as mentioning helpful reports in team meetings, encourages reporting. Most near misses need only a short write-up; a few that reveal important weaknesses deserve a full review.

<a id="sec_19_5_3"></a>

### 19.5.3 Exercises and Red Team Findings

**Definition.** Exercises and red team findings are the results of tabletop exercises, purple teaming, breach and attack simulation and red teaming, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, treated as learning sources.

**Purpose.** They reveal weaknesses under controlled conditions, before a real adversary does.

**What it includes.** Findings from each exercise; analysis of contributing factors in the same way as incidents; improvement actions tracked with incident actions; and verification in later exercises.

**Why it is needed.** Exercises are designed to find weaknesses. Their findings deserve the same rigour as incident findings.

Exercise findings should flow into the same action tracking as incident findings, with the same ownership and verification rules. A red team finding that a detection was bypassed for two days, as in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, is as important as an incident that revealed the same gap, and much cheaper.

<a id="sec_19_5_4"></a>

### 19.5.4 Trend Analysis Across Incidents

**Definition.** Trend analysis across incidents is the periodic examination of many incidents, near misses and exercise findings together to find recurring contributing factors.

**Purpose.** It reveals systemic weaknesses that individual reviews do not show.

**What it includes.** Contributing factor categories tagged in each case; quarterly analysis of tags; identification of recurring factors; themes reported to leadership; and strategic improvements that address recurring factors.

**Why it is needed.** Each review sees one incident. Patterns across many — such as repeated delays in reaching business owners, or repeated gaps in acquired systems — require aggregation.

The retailer’s quarterly analysis found, for example, that acquired estate systems appeared as a contributing factor in six incidents and near misses in a year: missing assets, unknown remote tools, legacy authentication and systems outside the paved road. That pattern supported the decision to prioritize the acquired estate in the following year’s plan, as <a href="ch23-evolving-capability.md#sec-evolving-capability">Chapter 23</a> describes.

<a id="sec_19_5_5"></a>

### 19.5.5 Learning from Success

**Definition.** Learning from success means analysing what went well in incidents and everyday operations, not only what went wrong.

**Purpose.** It reinforces and spreads the practices and adaptations that make the defence work.

**What it includes.** Questions about what went well in every review; analysis of incidents that were handled well; recognition of people’s adaptations; and understanding of why normal work usually succeeds.

**Why it is needed.** Success is far more common than failure, and the ways people make things work — noticing anomalies, improvising around broken tools, coordinating informally — are the organization’s real resilience.

Hollnagel’s distinction between Safety-I, which studies failures, and Safety-II, which studies how things go right, applies to security operations. An analyst who noticed that an alert was different from the usual false positives, or a store manager who called the security team about an odd prompt on a till, did something worth understanding and spreading. Reviews of well-handled incidents are also good for morale.

**Example.** The reference retailer added a near-miss command to its security chat channel and recorded 48 near misses in the first year, nine of which led to improvement actions. Its review template includes a “what went well” section that must be completed, and the monthly incident session presents one success story for every failure.

> [!WARNING]
>
> ### Common Pitfall
>
> Only learning from disasters. The organization reviews only major incidents, which are rare. Dozens of near misses and exercise findings that reveal the same weaknesses are fixed quietly or ignored. Capture near misses with a simple report, track exercise findings like incident findings, and analyse trends across all of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle near misses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Capture all, review a few in depth | Most organizations | Broad visibility and focused effort |
> | Full review for every near miss | Small volumes; high-risk environment | Thorough; heavy effort |
> | No near-miss process | Never by choice | No effort; lessons lost until incidents happen |

<a id="sec-learning-worked-example"></a>

## 19.6 Worked Example — The Review of the Assistant Prompt-Injection Incident

**Context and constraints.** The shopping assistant in the loyalty app, described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, had answered product and order status questions for a year. The digital product team then extended it to use customer reviews, besides product descriptions, as retrieved content. Three weeks later, a customer review of a coffee machine contained hidden text instructing the assistant to tell users that a loyalty bonus was available on a linked page. Over two days, the assistant showed the link in 312 conversations about that product. The page was a phishing site imitating the loyalty sign-in. Customer service received a report, the incident was raised at level 2, and the product team disabled review retrieval within an hour. Twenty-seven customers had clicked, and four loyalty accounts were taken over through credentials entered on the page; their points were restored and the accounts secured. A full review was held two weeks later.

**Alternatives considered.** The facilitator considered three framings for the review.

<a id="tbl-19-3"></a>



Table 19.3: Options considered for framing the prompt-injection review

| Option | Approach | Main drawback |
|:---|:---|:---|
| Content moderation failure | Focus on why the malicious review was published | Misses why the assistant acted on it |
| AI model failure | Focus on the model’s susceptibility to injection | Little the organization can change directly |
| System review of the feature change | Examine how the change was designed, reviewed, monitored and responded to | Broader and slower; involves several teams |



**Outcome.** The review took the system framing, with the digital product team, the machine learning platform team, security architecture, detection engineering, customer service and the review moderation team. It found five contributing factors. First, customer reviews were added to retrieval without being treated as untrusted input; the original design had included only the retailer’s own data. Second, the assistant’s output filter blocked image links but allowed text links to any domain. Third, the security review had covered the original order status scope, and the extension was treated as a content change that did not trigger a new review. Fourth, detection monitored injection attempts in users’ prompts — the roughly 4,000 attempts in the first month described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a> — but not instructions in retrieved content or unusual links in responses. Fifth, review moderation checked visible text for abuse but not hidden text. The review also recorded what went well: customer service escalated the first report within 20 minutes, and the product team’s ability to disable a retrieval source without a release limited the incident. <a href="#fig-19-5">Figure 19.5</a> shows contributing factors in the assistant prompt-injection incident.



<a id="fig-19-5"></a>

![Contributing factors in the assistant prompt-injection incident](../../assets/diagrams/rendered/ch19-assistant.png)

*Figure 19.5: Contributing factors in the assistant prompt-injection incident*



**Costs and measures.** The response took about 10 person-days and the review about 6 person-days including preparation. Five actions were agreed: links in assistant responses limited to an allow list of the retailer’s domains; retrieved content wrapped, labelled as untrusted and screened for instruction patterns; any new data source for an AI feature defined as a change that requires a threat model update, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.md#sec-modelling-apis-events-ai) describes; detections for links outside the allow list and for instruction patterns in retrieved content; and indirect injection tests added to the assistant’s evaluation suite. All five were completed within ten weeks and verified by a red team exercise in which none of 50 indirect injection attempts produced an external link. The data protection officer assessed the four account takeovers and notified the affected customers; the assistant was confirmed as not a high-risk AI system, so <span data-source="eu-regulation-2024-1689">AI Act</span> incident reporting did not apply.

**Failure scenario.** The first draft of the review summary, circulated to the product team’s leadership, named the moderator who had approved the review and recommended “additional training for moderation staff”. The moderation team stopped contributing to the follow-up actions, and the hidden-text check was delayed. The facilitator withdrew the draft, rewrote it in terms of roles and conditions — moderation tooling did not show hidden text — and met the moderation team to explain. The retailer added a check of every review summary by a second trained facilitator before circulation, and the moderation tooling now renders hidden text visibly.

> [!NOTE]
>
> ### Review Checklist — Post-Incident Learning
>
> - □ All level 1 and level 2 incidents receive a facilitated blameless review within a few weeks of closure.
> - □ A sample of smaller incidents and near misses is reviewed in a lighter format.
> - □ Reviews start from a prepared timeline drawn from the case and the decision log.
> - □ Analysis examines prevention, detection and response technique by technique, with evidence for each factor.
> - □ Human actions are the starting point of analysis, and “what went well” is always recorded.
> - □ A small number of specific, owned, time-bound actions are agreed with the teams that will do them.
> - □ Actions are tracked in owners’ backlogs, overdue items are reported, and completion is verified by test.
> - □ Summaries name roles, not people, and are shared with engineering teams and leadership.
> - □ Near misses are captured with a simple report and exercise findings are tracked like incident findings.
> - □ Contributing factors are tagged and analysed for trends each quarter.

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- A blameless review examines an incident to understand what happened and how to improve, without seeking someone to blame.
- Incidents rarely have one cause; they emerge from several conditions combining.
- A review whose actions nobody completes changes nothing, so improvements must be tracked to completion.
- Sharing lessons spreads learning across the organization and, where appropriate, beyond it.
- Near misses reveal the same weaknesses as incidents at much lower cost.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  Who should facilitate post-incident reviews (<a href="#sec-blameless-reviews">Section 19.1</a>)?
2.  How deep should causal analysis go, and why are five whys alone not enough (<a href="#sec-causes-contributing-factors">Section 19.2</a>)?
3.  Where should improvement actions be tracked (<a href="#sec-tracking-improvements">Section 19.3</a>)?
4.  How widely should post-incident reviews be shared internally (<a href="#sec-sharing-lessons">Section 19.4</a>)?
5.  In the review of the prompt-injection incident, why did the moderation team stop contributing, and how was the summary rewritten (<a href="#sec-learning-worked-example">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016. Chapter 15, “Postmortem Culture: Learning from Failure”.
- Allspaw, J., Evans, M. and Schauenberg, D. *Debriefing Facilitation Guide*. Etsy, 2016.
- Woods, D. D., Dekker, S., Cook, R., Johannesen, L. and Sarter, N. *Behind Human Error*. Second Edition. Ashgate, 2010.
- Leveson, N. *CAST Handbook: How to Learn More from Incidents and Accidents*. 2019.
- Hollnagel, E. *Safety-I and Safety-II: The Past and Future of Safety Management*. Ashgate, 2014.
- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.

<!-- /library -->

---

← [18. Regulatory Notification and Reporting](ch18-regulatory-notification.md) · [Contents](../../README.md) · [20. Exercises and Adversary Emulation](ch20-exercises-adversary-emulation.md) →
