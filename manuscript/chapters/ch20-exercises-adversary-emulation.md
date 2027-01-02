← [19. Post-Incident Learning](ch19-post-incident-learning.md) · [Contents](../../README.md) · [21. Detection and Response in the Age of AI](ch21-detection-response-ai.md) →

<a id="sec-exercises-emulation"></a>

# 20. Exercises and Adversary Emulation

A detection that has never seen the technique it was written for is a hypothesis. A response plan that has never been exercised is a document. The only way to know whether detection and response work, short of a real incident, is to test them: by talking through scenarios with the people who would respond, by emulating adversary techniques against real systems, by running automated attack simulations continuously, and by letting a red team try to reach the organization’s most important assets as a real adversary would. Each method answers different questions at different cost. Together, in a planned programme, they turn assumptions into evidence and reveal weaknesses before an adversary does. This chapter describes tabletop exercises, purple teaming, breach and attack simulation, red teaming and threat-led testing, and the exercise programme that combines them. It builds on the resilience testing in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) and the testing practices in [Section 19.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_6), and on the cyber resilience testing described in the *Security Architecture Handbook*.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Detections are deployed but nobody has checked whether they fire on the real technique.
> - The incident response plan and playbooks have never been exercised with the people who would use them.
> - Executives have never practised a crisis decision.
> - Penetration tests find vulnerabilities but say nothing about detection and response.
> - A regulator, insurer or board asks for evidence that the organization can detect and respond to realistic attacks.

> [!TIP]
>
> ### Key Takeaway
>
> Combine methods by the question they answer: tabletops test decisions and coordination, purple teaming tests and improves detection technique by technique, breach and attack simulation checks continuously that controls still work, and red teaming tests the whole defence against a realistic adversary; derive scenarios from the threat profile; run exercises safely with clear rules and deconfliction; and track every finding to verified closure.

<a id="sec-tabletop-exercises"></a>

## 20.1 Tabletop Exercises

A tabletop exercise is a discussion-based session in which participants work through a simulated incident scenario, describing what they would do at each stage. It tests plans, roles, decisions and coordination without touching systems. CISA publishes tabletop exercise packages that offer ready-made scenarios and facilitation material. This section describes types of tabletop, scenario design, running the exercise, involving executives, the business and suppliers, and capturing findings. <a href="#fig-20-1">Figure 20.1</a> shows how a tabletop scenario unfolds through timed injects that force decisions.



<a id="fig-20-1"></a>

![A tabletop scenario unfolds through timed injects that force decisions](../../assets/diagrams/rendered/ch20-tabletop.png)

*Figure 20.1: A tabletop scenario unfolds through timed injects that force decisions*



<a id="sec_20_1_1"></a>

### 20.1.1 Types of Tabletop Exercise

**Definition.** Types of tabletop exercise are the variants that differ by audience and focus: executive, operational and technical.

**Purpose.** Choosing the right type ensures the exercise tests what matters for its participants.

**What it includes.** Executive tabletops that test crisis decisions, communication and authority, as <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> described; operational tabletops that test the incident response plan, playbooks and coordination between security, IT and the business; technical tabletops that walk through investigation and containment steps in detail; and joint exercises with business continuity, suppliers or authorities.

**Why it is needed.** An exercise designed for analysts bores executives; one designed for executives tells analysts nothing. Each audience needs its own focus.

Executive tabletops should be short, around two hours, focused on a few hard decisions: whether to isolate all stores, whether to pay, what to say publicly. Operational tabletops can last half a day and walk through a playbook in detail, testing hand-offs and timings. Technical tabletops sit between discussion and hands-on work, with responders describing the queries they would run and the evidence they expect to find, which often reveals missing access or telemetry.

<a id="sec_20_1_2"></a>

### 20.1.2 Scenario Design

**Definition.** Scenario design is the construction of a realistic incident narrative, with timed injects, that tests specific objectives.

**Purpose.** A well-designed scenario exercises the decisions and processes the organization most needs to test.

**What it includes.** Objectives stated in advance; a scenario drawn from the threat profile described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>; a timeline of injects that reveal information, add pressure or change the situation; realistic artefacts such as alerts, emails, press enquiries and ransom notes; decision points; and an expected response against which to compare.

**Why it is needed.** A vague scenario produces vague discussion. Specific injects force specific decisions.

Good scenarios include uncomfortable elements: incomplete information, conflicting priorities, a key person unavailable, a journalist calling before the facts are clear, a supplier who does not answer. The identity provider compromise inject that the retailer made standard after the failure described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> is an example: it tests whether responders can work without the corporate identity system. Scenarios should be varied over time to cover the main incident categories and the playbooks described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>.

Two AI scenarios belong in the plan. The first uses AI as the attacker’s tool: a synthetic voice or video of an executive asking for a payment, an access change or a public statement during a crisis, which tests call-back and second-approval rules under pressure. The second targets the organization’s own AI: an assistant or agent manipulated through injected content into disclosing data or taking actions, which tests whether the team recognizes an AI incident, reaches the right owner, uses the kill switch and preserves prompts and tool calls as evidence. Technical testing of the AI systems themselves, such as red teaming an assistant with attack prompts, belongs to the product teams, as [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch08-dynamic-interactive-and-api-testing.md#sec-api-security-testing) describes; the exercise programme tests the response around them.

<a id="sec_20_1_3"></a>

### 20.1.3 Running the Exercise

**Definition.** Running a tabletop exercise is the facilitation of the session so that participants engage honestly and the exercise meets its objectives.

**Purpose.** It produces realistic discussion and useful findings.

**What it includes.** A facilitator who controls the pace and introduces injects; a white cell that plays external parties such as the press, regulators and the adversary; observers who record decisions and timings; ground rules stating that the exercise is a learning event, not an assessment of individuals; and a hot debrief at the end.

**Why it is needed.** Without facilitation, discussion wanders, dominant voices take over or participants describe ideal behaviour rather than what would actually happen.

The facilitator should push participants from “we would follow the plan” to “who exactly would do this, how and how long would it take?” Asking participants to open the actual playbook, find the actual phone number or log in to the actual out-of-band tenant turns discussion into a partial test. The blameless principle described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> applies: participants must feel safe to say they do not know.

<a id="sec_20_1_4"></a>

### 20.1.4 Involving Executives, the Business and Suppliers

**Definition.** Involving executives, the business and suppliers means including participants beyond the security team, so that the exercise tests the whole response.

**Purpose.** Incidents involve the whole organization and its partners. Exercises should too.

**What it includes.** Executives in crisis-level exercises; business owners of affected services; store, distribution centre and customer service representatives; communications, legal and human resources; key suppliers such as the MDR provider, the retainer and critical technology providers; and, occasionally, authorities or sector peers.

**Why it is needed.** Many failures in real incidents occur at the boundaries between teams and organizations, which an exercise limited to security never tests.

Including the MDR provider in operational tabletops tests escalation paths, which, as the failure in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> showed, can break silently. Including the acquiring bank’s relationship manager in the card data tabletop described in Chapter 16 revealed a contractual deadline. Executives’ time is scarce; two well-designed exercises a year, as the *Security Architecture Handbook* describes for the retailer, are better than more frequent ones that executives skip.

<a id="sec_20_1_5"></a>

### 20.1.5 Capturing Findings

**Definition.** Capturing findings is the recording of what the exercise revealed — gaps, delays, disagreements and good practices — and turning them into improvement actions.

**Purpose.** It ensures the exercise leads to improvement.

**What it includes.** Observers’ notes against objectives; a hot debrief with participants; a short report with findings and recommended actions; actions tracked with owners and verified, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> described; and updates to plans and playbooks.

**Why it is needed.** An exercise without recorded findings is a pleasant meeting. The value lies in what changes afterwards.

Findings should be specific: “the incident commander could not find the insurer’s notification line; it is not on the role card” leads to a fix; “communication could be improved” does not. The exercise report should be short and distributed to participants within a week, and actions should go into the same tracking as post-incident actions.

**Example.** The reference retailer runs executive tabletops twice a year, operational tabletops quarterly with the MDR provider and a technical tabletop each month in the security operations team, drawing scenarios from the threat profile in rotation. In the first year, tabletops produced 37 findings, including the missing owner for all-store isolation, the acquirer’s 24-hour notification deadline and an out-of-date phone number for the bank’s fraud line.

> [!WARNING]
>
> ### Common Pitfall
>
> The comfortable tabletop. The scenario is mild, the information complete, everyone is available, and participants describe what the plan says rather than what they would do. Everyone leaves reassured, and nothing is learned. Design scenarios with incomplete information, missing people and conflicting pressures, and ask participants to show, not tell.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who designs and facilitates tabletop exercises.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal team with trained facilitators | Regular operational and technical tabletops | Cheap and frequent; may avoid uncomfortable topics |
> | Retainer or specialist firm | Executive exercises and annual major scenarios | Realistic and independent; cost |
> | Published exercise packages adapted internally | Small teams starting a programme | Quick start; less tailored to the threat profile |

<a id="sec-purple-teaming"></a>

## 20.2 Purple Teaming

Purple teaming is a collaborative exercise in which offensive specialists emulate adversary techniques while defenders watch, detect and improve in real time. Unlike a red team engagement, it is open: both sides work together, technique by technique, to find and close gaps. This section describes what purple teaming is, planning, execution, measuring outcomes and integration with detection engineering. <a href="#fig-20-2">Figure 20.2</a> shows the purple team loop: emulate, observe, improve, re-test.



<a id="fig-20-2"></a>

![The purple team loop: emulate, observe, improve, re-test](../../assets/diagrams/rendered/ch20-purple.png)

*Figure 20.2: The purple team loop: emulate, observe, improve, re-test*



<a id="sec_20_2_1"></a>

### 20.2.1 What Purple Teaming Is

**Definition.** Purple teaming is the joint execution of adversary techniques by an offensive team and observation and improvement by a defensive team, with immediate feedback between them.

**Purpose.** It tests and improves detection and response for specific techniques quickly and collaboratively.

**What it includes.** A set of techniques to test; offensive operators who execute them in controlled ways; detection engineers and analysts who observe what telemetry and alerts result; immediate tuning or creation of detections; re-testing; and recording of results.

**Why it is needed.** Red teams find gaps but often report them weeks later in a document; detection engineers write rules but rarely see real attack activity. Purple teaming joins them.

Purple teaming is the most efficient way to improve detection coverage. Each technique is tried, the defenders see exactly what it looks like in their telemetry, and a detection can often be written and validated within the session. The offensive side may be internal emulation engineers, the retainer’s operators or a specialist firm. The open format means it tests detection rather than stealth: a purple team does not tell you whether defenders would notice a careful adversary, only whether the telemetry and detections can.

<a id="sec_20_2_2"></a>

### 20.2.2 Planning a Purple Team Exercise

**Definition.** Planning a purple team exercise is the selection of scope, techniques, test cases and logistics before execution.

**Purpose.** It focuses the exercise on the techniques and systems that matter most.

**What it includes.** Scope, such as a business process, an asset class or a threat actor; techniques selected from the threat profile and mapped to <span data-source="mitre-attack">ATT&CK;</span>; test cases describing exactly how each technique will be executed, with which tools and on which systems; expected telemetry and detections; safety measures and rollback; and a schedule.

**Why it is needed.** Unplanned purple teaming drifts to techniques the operators find interesting rather than those the adversaries the organization faces actually use.

Threat-informed planning, using the threat profile and intelligence reports described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, keeps the exercise relevant. Several variations of each technique should be planned, because detections often catch one implementation and miss another. Test cases should be agreed with system owners, and production systems should be used where the lab cannot reproduce the relevant telemetry.

<a id="sec_20_2_3"></a>

### 20.2.3 Executing the Exercise

**Definition.** Executing a purple team exercise is the iterative running of test cases, observation, improvement and re-testing.

**Purpose.** It turns test results into improved detections during the exercise.

**What it includes.** Executing each test case and recording the exact time and method; defenders searching for the activity in telemetry and checking alerts; diagnosing why something was not seen — missing telemetry, routing, parsing, detection logic or suppression; writing or tuning detections; re-executing to confirm; and recording the final result.

**Why it is needed.** The value of purple teaming lies in the loop. Running all test cases first and analysing later loses the immediacy that makes it efficient.

Diagnosis follows the chain described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>: was the event generated, collected, parsed, routed, searchable, detected, alerted and handled? The validation failures the retailer found in its first month of lab testing — nine in telemetry, three in routing and two from suppression — are typical. Where a fix needs more than a few hours, such as onboarding a new log source, it becomes an action with an owner and the test case is re-run later.

<a id="sec_20_2_4"></a>

### 20.2.4 Measuring Outcomes

**Definition.** Measuring purple team outcomes is the classification of each test case’s result and the aggregation of results into coverage measures.

**Purpose.** It shows the state of detection and the improvement achieved.

**What it includes.** Outcome levels such as not seen, telemetry only, detected but not alerted, alerted, and responded to; results before and after improvement; time from execution to alert; mapping to <span data-source="mitre-attack">ATT&CK;</span> coverage, as <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> described; and trends across exercises.

Each test case ends at one outcome level, and the level points to the improvement needed, as the table shows.

<a id="tbl-20-1"></a>



Table 20.1: Outcome levels of a detection test

| Outcome level | Meaning | Improvement |
|:---|:---|:---|
| Not seen | No telemetry recorded the activity | Add or fix telemetry |
| Telemetry only | Data exists but no detection used it | Write a detection |
| Detected, not alerted | A detection matched but did not raise an alert | Tune or raise the detection to alert |
| Alerted | An alert reached the analysts | Check triage and response |
| Responded to | The team acted correctly | Keep and validate continuously |



**Why it is needed.** Without consistent classification, results cannot be compared over time or reported meaningfully.

The outcome levels should match the coverage quality levels used in detection engineering, so that purple team results update the coverage map directly. Reporting before-and-after results shows the value of the exercise: “15 of 24 test cases alerted at the start of the week, 22 by the end of the month” is a clear message for leadership.

<a id="sec_20_2_5"></a>

### 20.2.5 Integration with Detection Engineering

**Definition.** Integration with detection engineering means that purple team results feed directly into the detection repository, tests and coverage map.

**Purpose.** It makes improvements durable and testable.

**What it includes.** New and tuned detections committed to the detection repository with peer review; test cases converted into automated tests in the validation lab; coverage map updates; detection requests for gaps that need more work; and telemetry gaps raised with the telemetry platform team.

**Why it is needed.** A detection improvised during an exercise and never committed will be lost or broken by the next change.

Each test case executed in a purple team should, where possible, become an automated test that runs daily in the lab, as the retailer’s validation described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> does. This turns a one-off exercise into continuous assurance and prevents regression: if a later change breaks the detection, the test fails.

**Example.** The reference retailer runs a purple team week each quarter, with its emulation engineer and two operators from the retainer, funded from the pre-paid hours described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>. Each week focuses on one business process or threat class from the profile. Every test case becomes a daily lab test, and results update the coverage map.

> [!WARNING]
>
> ### Common Pitfall
>
> One implementation per technique. The purple team runs one tool for each technique, the detection fires, and the technique is marked covered. A real adversary uses a different tool or command line and is not seen. Plan several variations per technique and test the behaviour, not the tool.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who provides the offensive side of purple teaming.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal emulation engineers | Regular programme with steady demand | Deep knowledge of the estate; needs scarce skills |
> | Retainer or specialist operators | Periodic weeks; access to current adversary tradecraft | Fresh techniques; cost and scheduling |
> | Automated emulation tools only | Small teams; well-documented techniques | Repeatable; less realistic and less adaptive |

<a id="sec-breach-attack-simulation"></a>

## 20.3 Breach and Attack Simulation

Breach and attack simulation tools run automated, safe versions of attack techniques continuously or on schedule, and check whether controls prevented or detected them. They complement human-led exercises by providing frequent, broad validation. This section describes what breach and attack simulation is, its uses, its limitations, integration with continuous validation and managing scenarios and noise. <a href="#fig-20-3">Figure 20.3</a> shows breach and attack simulation checking prevention and detection.



<a id="fig-20-3"></a>

![Breach and attack simulation checking prevention and detection](../../assets/diagrams/rendered/ch20-bas.png)

*Figure 20.3: Breach and attack simulation checking prevention and detection*



<a id="sec_20_3_1"></a>

### 20.3.1 What Breach and Attack Simulation Is

**Definition.** Breach and attack simulation is the automated execution of attack techniques, usually through agents on endpoints and simulated traffic, to test whether preventive and detective controls respond as expected.

**Purpose.** It provides frequent, repeatable evidence that controls work.

**What it includes.** Agents on representative systems; libraries of simulated techniques mapped to <span data-source="mitre-attack">ATT&CK;</span>; scheduled or continuous runs; checks against prevention tools and detection platforms; reports of what was blocked, detected or missed; and trend tracking.

**Why it is needed.** Controls degrade silently: a policy change, an agent update or a new exclusion can disable a control without anyone noticing. Human exercises are too infrequent to catch this.

Breach and attack simulation tools range from commercial platforms with large technique libraries to open source frameworks that execute ATT&CK-mapped; tests. Their value lies in frequency and breadth: they can test hundreds of techniques across many systems every week, which no human team can do.

<a id="sec_20_3_2"></a>

### 20.3.2 Uses of Breach and Attack Simulation

**Definition.** The uses of breach and attack simulation are the questions it can answer well.

**Purpose.** Knowing them helps the organization apply it where it adds most value.

**What it includes.** Detecting control drift after changes; validating that email and web gateways block known malicious content; checking that endpoint protection prevents known techniques; verifying that detections alert on simulated activity; testing segmentation between zones; and producing evidence for audits and regulators.

**Why it is needed.** Many control failures are mundane — an agent not running, a rule disabled — and are best found by frequent automated checks.

Segmentation testing is a strong use: agents in different zones attempt connections that should be blocked, such as from a store network to the cardholder data environment, and alert if they succeed. Regular email and web gateway tests show whether filtering still works after configuration changes. Results can feed the control effectiveness evidence described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-control-effectiveness).

<a id="sec_20_3_3"></a>

### 20.3.3 Limitations

**Definition.** The limitations of breach and attack simulation are the questions it cannot answer and the ways it can mislead.

**Purpose.** Knowing them prevents over-reliance.

**What it includes.** Simulations designed to be safe, which may differ from real attacks in ways that matter; signatures of the simulation tool itself, which detections may learn; limited coverage of identity, cloud and SaaS techniques in some tools; no test of human analysis and response; and no test of a creative adversary.

**Why it is needed.** A dashboard showing 90 percent of simulated techniques detected can give false confidence if the simulations are unrealistic or the detections key on the simulation tool.

Detections should be written for adversary behaviour, not for the simulation tool’s artefacts; detection engineers should check that a detection fires on real tooling in purple team exercises, not only on the simulation. Breach and attack simulation tests whether controls fire, not whether analysts respond well; that needs exercises and red teaming.

<a id="sec_20_3_4"></a>

### 20.3.4 Integration with Continuous Validation

**Definition.** Integration with continuous validation means combining breach and attack simulation with the detection validation lab and synthetic events into one view of control effectiveness.

**Purpose.** It avoids several partial views and gives one picture of what works.

**What it includes.** Daily lab validation of detections, described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; synthetic events for log sources, described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>; breach and attack simulation in production zones; and a combined report that shows, for each technique and control, the latest test result.

**Why it is needed.** Separate tools with separate reports leave gaps between them and make it hard to see the overall state.

The retailer’s lab runs end-to-end tests of detections daily; breach and attack simulation agents in production zones — a store server, an office laptop, a cloud workload, a distribution centre server — run a smaller set of techniques weekly to confirm that production behaves like the lab. Differences between lab and production results are themselves findings.

<a id="sec_20_3_5"></a>

### 20.3.5 Choosing Scenarios and Managing Noise

**Definition.** Choosing scenarios and managing noise means selecting the simulations that matter and preventing them from overwhelming analysts or masking real activity.

**Purpose.** It keeps simulation useful and safe.

**What it includes.** Scenarios selected from the threat profile; tagging of simulation activity so that alerts can be recognized; routing of simulation alerts to the detection engineering team rather than analysts; deconfliction with the MDR provider; and care that simulation tags cannot be abused by real adversaries to hide.

**Why it is needed.** Simulation alerts that look like real incidents waste analyst time; simulation exclusions that are too broad create blind spots an adversary could use.

Simulation alerts should be identifiable by verified properties, such as a signed agent and a known schedule, rather than by a simple tag an adversary could copy. Alerts should still flow through the normal pipeline, to test it end to end, but be routed for validation rather than response.

**Example.** The reference retailer runs breach and attack simulation weekly from agents in eight production zones, including the cardholder data environment boundary. In its first quarter, simulation found that segmentation from a store guest wireless network to a store server had been opened by a maintenance change, and that one region’s endpoint policy had a disabled prevention rule after an update; both were fixed within a week.

> [!WARNING]
>
> ### Common Pitfall
>
> Green dashboard, real gaps. Breach and attack simulation shows nearly every technique detected, and leadership is reassured. A red team later finds that detections keyed on the simulation tool’s process names, and real tools passed unseen. Write detections for behaviour, confirm them against real tooling in purple team exercises, and treat simulation as a check for drift, not as proof of coverage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the breach and attack simulation approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Commercial platform | Many zones and controls; need for reporting | Broad library and reports; licence cost |
> | Open source frameworks run by detection engineering | Engineering capacity; focus on detection validation | Flexible and cheap; more effort to operate |
> | No simulation, rely on exercises | Small estates with frequent purple teaming | No tool; control drift found late |

<a id="sec-red-teaming"></a>

## 20.4 Red Teaming and Threat-Led Testing

A red team engagement emulates a realistic adversary trying to reach defined objectives, without the defenders’ knowledge, to test the whole defence: prevention, detection, response and people. Threat-led testing frameworks such as <span data-source="tiber-eu">TIBER-EU</span>, updated in 2025 to align with <span data-source="eu-regulation-2022-2554">DORA</span>’s threat-led penetration testing requirements, structure such engagements around current threat intelligence. This section describes red teaming, threat-led frameworks, rules of engagement, scenarios and targeted intelligence, and replay after the engagement. <a href="#fig-20-4">Figure 20.4</a> shows phases of a threat-led red team engagement.



<a id="fig-20-4"></a>

![Phases of a threat-led red team engagement](../../assets/diagrams/rendered/ch20-redteam.png)

*Figure 20.4: Phases of a threat-led red team engagement*



<a id="sec_20_4_1"></a>

### 20.4.1 What Red Teaming Is

**Definition.** Red teaming is an objective-based, covert emulation of a realistic adversary by an independent team, testing the organization’s ability to prevent, detect and respond.

**Purpose.** It provides the most realistic test of the defence as a whole, including human detection and response.

**What it includes.** Objectives such as reaching the cardholder data environment or the backup administration; reconnaissance; initial access through realistic means; lateral movement and privilege escalation; actions on objectives; a small control group that knows about the engagement; and a report of the path and the defence’s reactions.

**Why it is needed.** Penetration tests find vulnerabilities; purple teams test detections openly. Only a covert engagement tests whether defenders notice and respond to a careful adversary.

Red teaming is expensive and should come after basic detection coverage exists; a red team against an organization with weak detection simply confirms what purple teaming would have shown more cheaply. Engagements typically last weeks and should be repeated every year or two. The independent team may be a specialist firm; using the same firm as the retainer can be efficient but reduces independence.

<a id="sec_20_4_2"></a>

### 20.4.2 Threat-Led Testing Frameworks

**Definition.** Threat-led testing frameworks are structured methods for intelligence-led red teaming, such as <span data-source="tiber-eu">TIBER-EU</span> and <span data-source="eu-regulation-2022-2554">DORA</span> threat-led penetration testing.

**Purpose.** They make engagements realistic, comparable and acceptable to regulators.

**What it includes.** A preparation phase with scoping and governance; a threat intelligence phase in which an independent provider produces a targeted threat intelligence report and scenarios; a red team testing phase; a closure phase with replay, purple teaming and remediation planning; and, under DORA, requirements for financial entities in scope to conduct such testing at least every three years, set out in regulatory technical standards.

**Why it is needed.** Unstructured red teaming may test what the red team finds interesting rather than what real adversaries would do. Frameworks anchor it in intelligence.

The retailer is not a financial entity and is not required to perform DORA threat-led testing. It nonetheless used the TIBER-EU structure for its first red team engagement, because the separation of threat intelligence and red team providers, the control group and the closure phase with replay give a high-quality engagement. Organizations in financial services should follow their regulator’s implementation.

<a id="sec_20_4_3"></a>

### 20.4.3 Rules of Engagement

**Definition.** Rules of engagement are the agreed boundaries, permissions and safety measures for a red team engagement.

**Purpose.** They keep the engagement legal, safe and controlled.

**What it includes.** Written authorization from an executive; objectives and scope; excluded systems and techniques, such as denial of service or payment systems in production; rules for social engineering, including protection of employees; handling of data encountered; emergency stop procedures; deconfliction with the incident response team and the MDR provider through the control group; and legal review.

**Why it is needed.** Without clear rules, a red team can cause outages, breach privacy or trigger a real incident response that wastes resources and causes alarm.

Deconfliction is critical: when defenders detect the red team, the control group must be able to confirm quickly that it is the exercise, so that real response is not escalated unnecessarily, while not telling defenders too early, which would spoil the test. The control group typically includes the chief information security officer, the incident response lead and a representative of legal counsel. Real incidents during the engagement take priority.

<a id="sec_20_4_4"></a>

### 20.4.4 Scenarios and Targeted Intelligence

**Definition.** Scenarios and targeted intelligence are the adversary profiles and attack paths that the red team emulates, derived from intelligence about threats to the organization.

**Purpose.** They make the engagement test the threats the organization actually faces.

**What it includes.** A targeted threat intelligence report on the organization’s attack surface and relevant adversaries; scenarios that combine an adversary profile, initial access method and objective; mapping to the threat profile; and agreement of scenarios with the control group.

**Why it is needed.** A red team that uses only its favourite techniques may miss the paths real adversaries use, or use paths no relevant adversary would.

For the retailer, scenarios drawn from the threat profile in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> include a ransomware affiliate entering through a supplier’s remote access, an e-commerce skimming group targeting the checkout, and a credential stuffing operation against loyalty accounts. The targeted intelligence report also looks at what an adversary could learn about the organization from public sources, such as exposed services and employee information.

<a id="sec_20_4_5"></a>

### 20.4.5 Replay and Purple Teaming After the Engagement

**Definition.** Replay is the joint review of the red team’s path with defenders after the engagement, followed by purple teaming of the techniques that were not detected.

**Purpose.** It turns the red team’s findings into learning and improved detection.

**What it includes.** A timeline of the red team’s actions alongside the defenders’ observations; identification of missed detection opportunities; purple team sessions for missed techniques; remediation plans; and verification in a later test.

**Why it is needed.** A red team report read by a few people changes little. Replay lets defenders see exactly what they missed and fix it.

The replay should be blameless, as described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>: defenders who did not notice the red team were working with the tools and information they had. The question is what would have let them notice. The retailer’s first red team, in which the team went unseen for two days because of a broad detection exclusion, led directly to the narrowing of 37 exclusions described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>.

**Example.** The reference retailer commissions a red team engagement every two years using the <span data-source="tiber-eu">TIBER-EU</span> structure, with separate threat intelligence and red team providers, a control group of four and rules that exclude production payment processing and denial of service. The yearly purple team from a supplier laptop described in the *Security Architecture Handbook* fills the year between.

> [!WARNING]
>
> ### Common Pitfall
>
> Red team before basics. The organization commissions an expensive red team engagement while basic detection coverage is weak. The red team reaches every objective unseen, and the report lists dozens of gaps that a purple team would have found more cheaply. Build coverage with purple teaming first, then use red teaming to test the whole defence.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how often to run red team engagements.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Every year | High-value target; mature detection | Regular realistic assurance; high cost |
> | Every two years, purple teaming between | Most mature organizations | Balanced cost and realism |
> | As required by regulation only | Regulated entities with limited budgets | Compliance met; long gaps in realistic testing |

<a id="sec-exercise-programme"></a>

## 20.5 The Exercise Programme

Individual exercises are useful; a programme that combines them over time, aligned with the threat profile and the organization’s changes, is far more valuable. This section describes the annual exercise plan, the mix of methods, safety and deconfliction, tracking findings and measuring the programme. <a href="#fig-20-5">Figure 20.5</a> shows the exercise programme as a cycle.



<a id="fig-20-5"></a>

![The exercise programme as a cycle](../../assets/diagrams/rendered/ch20-exercise-programme.png)

*Figure 20.5: The exercise programme as a cycle*



<a id="sec_20_5_1"></a>

### 20.5.1 The Annual Exercise Plan

**Definition.** The annual exercise plan is the schedule of exercises for the year, with objectives, scope and owners.

**Purpose.** It ensures that exercises cover the important threats, plans and teams over time.

**What it includes.** A calendar of tabletops, purple team weeks, simulation and red team engagements; objectives for each linked to the threat profile, playbooks and recent incidents; participants; budget and providers; and alignment with business calendars, such as avoiding peak trading periods.

**Why it is needed.** Without a plan, exercises happen when someone has time, cover what they find interesting and skip uncomfortable areas.

The plan should be reviewed when the threat profile changes, after significant incidents and when the organization changes, such as after an acquisition. It should respect business calendars: the retailer avoids production exercises in the weeks before Christmas and during major sales events, but runs tabletops on peak-season scenarios in the autumn.

<a id="sec_20_5_2"></a>

### 20.5.2 The Mix of Methods

**Definition.** The mix of methods is the combination of tabletop, purple team, simulation and red team exercises that together answer the organization’s questions.

**Purpose.** It ensures that each method is used for what it does best.

**What it includes.** Frequent, low-cost methods for broad coverage, such as simulation and technical tabletops; periodic, deeper methods such as purple team weeks and operational and executive tabletops; and occasional, comprehensive methods such as red team engagements.

The exercise methods balance frequency, cost and depth, as the table compares.

<a id="tbl-20-2"></a>



Table 20.2: Exercise methods compared by frequency, cost and depth

| Method | Frequency | Cost | Depth |
|:---|:---|:---|:---|
| Breach and attack simulation | Daily or weekly | Low | Known techniques, safe variants |
| Technical tabletop | Monthly or quarterly | Low | Decisions and procedures |
| Purple team week | Quarterly or half-yearly | Medium | Techniques with detection improvement |
| Operational and executive tabletop | Yearly or half-yearly | Medium | Crisis decisions and communication |
| Red team engagement | Every one to three years | High | Realistic end-to-end attack |



**Why it is needed.** Relying on one method leaves gaps: tabletops do not test detection, simulations do not test people and red teams are too infrequent for drift.

A useful way to think about the mix is by question: “do our controls still work?” is answered weekly by simulation; “can we detect this technique?” quarterly by purple teaming; “do our plans and people work?” by tabletops; and “can a realistic adversary reach our crown jewels unseen?” every year or two by red teaming.

<a id="sec_20_5_3"></a>

### 20.5.3 Safety and Deconfliction

**Definition.** Safety and deconfliction are the measures that prevent exercises from causing harm or being confused with real incidents.

**Purpose.** They allow realistic testing without outages, false alarms or missed real attacks.

**What it includes.** Rules of engagement for every hands-on exercise; target lists enforced by tooling where possible; notification of the MDR provider and on-call incident commander through a deconfliction channel; tagging of test activity; emergency stop procedures; and a rule that real incidents take priority.

**Why it is needed.** Exercises on production systems can trigger real automation, page real people and, in the worst case, cause outages. Without deconfliction, a real attack could also be dismissed as an exercise.

Deconfliction must work both ways: responders need to be able to confirm quickly that activity is an exercise, and they must never assume it is without confirmation. The worked example in this chapter shows what happens when a target list is not enforced. Automated containment, described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>, deserves particular attention, because it acts before anyone has time to check.

<a id="sec_20_5_4"></a>

### 20.5.4 Tracking Findings

**Definition.** Tracking exercise findings is the recording of findings as improvement actions with owners, dates and verification, in the same system as post-incident actions.

**Purpose.** It ensures exercises lead to improvement.

**What it includes.** Findings recorded with evidence; actions in owners’ backlogs, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> described; verification by re-test; and reporting of open findings.

**Why it is needed.** Exercises that find the same gaps year after year are a sign that findings are not acted on.

Re-testing closes the loop: a finding is closed only when the technique, decision or process has been tested again and works. Purple team findings can often be re-tested within the same week; tabletop findings at the next exercise of the same type.

<a id="sec_20_5_5"></a>

### 20.5.5 Measuring the Programme

**Definition.** Measuring the exercise programme is the tracking of whether exercises happen as planned, find useful things and lead to improvement.

**Purpose.** It shows the programme’s value and directs its evolution.

**What it includes.** Exercises completed against plan; findings per exercise; findings closed and verified; coverage change from purple teaming; time to detect in red team and purple team exercises; and recurrence of findings.

**Why it is needed.** An exercise programme consumes significant time and money. Measures justify it and show where to change it.

The measures feed the scorecard described in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>. The most persuasive measure for leadership is usually the change in detection coverage of the techniques in the threat profile and the time to detect in exercises, both of which purple teaming and red teaming produce directly.

**Example.** The reference retailer’s annual plan includes two executive tabletops, four operational tabletops, twelve technical tabletops, four purple team weeks, weekly simulation and, every second year, a red team engagement. In the first year, the programme produced 86 findings, 71 of which were closed and verified by year end, and the share of the 42 profiled techniques with alerting coverage rose from 31 to 38.

> [!WARNING]
>
> ### Common Pitfall
>
> Exercise theatre. Exercises are run to satisfy an audit or board request, findings are recorded in a report and the next year’s exercise finds the same gaps. Track findings as actions with owners, verify them by re-test and measure recurrence.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where exercises run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lab replica for most hands-on tests, production for a selected set | Lab can reproduce key telemetry | Safe and repeatable; lab drift must be watched |
> | Production for all hands-on tests | Lab cannot reproduce the estate | Most realistic; needs strict safety and deconfliction |
> | Discussion-based exercises only | Very early programme | No technical risk; no evidence of detection |

<a id="sec-exercises-worked-example"></a>

## 20.6 Worked Example — A Purple-Team Week on the Payment Path

**Context and constraints.** In its second year, the reference retailer dedicated a purple team week to the payment path: the online checkout through the storefront, checkout and payment services to the payment provider; store tills through store servers to the payment gateway; and the administrative paths to them — the payments team’s access to the managed Kubernetes clusters, the secrets manager and the delivery pipeline. Card data never reaches the retailer’s own systems in cleartext, thanks to point-to-point encryption in stores and hosted payment fields online, but an adversary on the payment path could still skim personal data, manipulate the payment page or disrupt trading. The team consisted of the emulation engineer, two retainer operators, two detection engineers, an analyst and, on call, the payments platform lead.

**Alternatives considered.** Three ways to test the payment path were compared.

<a id="tbl-20-3"></a>



Table 20.3: Options considered for testing the payment path

| Option | Approach | Main drawback |
|:---|:---|:---|
| Red team engagement on the payment path | Covert test of the whole defence | Expensive; next engagement a year away; slower feedback |
| Breach and attack simulation only | Run the tool’s payment-related scenarios | Limited coverage of application, pipeline and cluster techniques |
| Purple team week with lab and selected production targets | 24 test cases from the profile, lab first, production for telemetry the lab lacks | Open format does not test stealth or analyst vigilance |



**Outcome.** The team chose the purple team week. It planned 24 test cases covering 14 techniques and three business abuse patterns from the threat profile, including payment page script injection, theft of pipeline credentials, reading of payment service secrets, abuse of a cluster administrator role, tampering with the store payment gateway configuration and disabling of till telemetry. At the start of the week, 15 test cases produced alerts, 4 produced telemetry but no alert, and 5 were not seen. The five unseen cases included reads of the payment service’s secrets in one cluster, where audit logging for secrets was at metadata level instead of full level, and administrative changes on the payment gateway console, whose logs were not forwarded. By Friday, six detections had been written, tested and committed, and two telemetry gaps had been raised as actions. <a href="#fig-20-6">Figure 20.6</a> shows the payment path coverage before and after the purple team week.



<a id="fig-20-6"></a>

![Payment path coverage before and after the purple team week](../../assets/diagrams/rendered/ch20-payment.png)

*Figure 20.6: Payment path coverage before and after the purple team week*



**Costs and measures.** The week took about 40 person-days, of which 10 were retainer hours from the pre-paid pool. By the end of the month, after the two telemetry gaps were closed, 22 of the 24 test cases alerted, and the remaining two were covered by preventive controls verified in the same week. The median time from execution to alert across alerting test cases was 6 minutes. All 24 test cases became daily lab tests or weekly simulation scenarios.

**Failure scenario.** A test case for till telemetry tampering, moved from Thursday to the following Saturday, was meant to run against the lab replica store, but the operator’s target list included a production store server from an earlier pilot. The automatic isolation for precursors described in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> isolated the real store server at 10:20 on a Saturday trading day, and the MDR provider, which had not been told of the test, paged the incident commander, who opened a real incident. The store’s tills traded offline as designed, but receipts and loyalty lookups were unavailable for 35 minutes, and queues formed. The exercise rules were changed so that target lists are enforced by the emulation tooling against an approved inventory, the MDR provider and the on-call incident commander are told of every hands-on exercise through a deconfliction channel with the test schedule, and production tests are not run on trading days at weekends.

> [!NOTE]
>
> ### Review Checklist — Exercises and Adversary Emulation
>
> - □ Executive, operational and technical tabletops run on a schedule, with scenarios drawn from the threat profile.
> - □ Scenarios include incomplete information, missing people and conflicting pressures.
> - □ The MDR provider, business owners and key suppliers take part in operational exercises.
> - □ Purple team exercises plan several variations per technique and classify outcomes consistently.
> - □ Every purple team test case becomes an automated lab test or simulation scenario.
> - □ Breach and attack simulation runs regularly in production zones and is not mistaken for proof of coverage.
> - □ Red team engagements follow a threat-led structure with rules of engagement and a control group.
> - □ Replay and purple teaming follow every red team engagement.
> - □ Target lists are enforced by tooling, and the MDR provider and on-call commander are told of every hands-on test.
> - □ Exercise findings are tracked with incident actions and closed only after re-test.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Tabletop exercises test plans, decisions and communication through discussion of a simulated incident.
- Purple teaming lets offensive specialists and defenders work together to detect and improve in real time.
- Breach and attack simulation runs safe versions of attack techniques continuously to check controls.
- Red teaming emulates a realistic adversary without the defenders’ knowledge to test the whole defence.
- A programme that combines exercises over time, aligned with the threat profile, is far more valuable than single exercises.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Who should design and facilitate tabletop exercises (<a href="#sec-tabletop-exercises">Section 20.1</a>)?
2.  Who should provide the offensive side of purple teaming (<a href="#sec-purple-teaming">Section 20.2</a>)?
3.  What are the trade-offs of a commercial simulation platform and open source frameworks (<a href="#sec-breach-attack-simulation">Section 20.3</a>)?
4.  How often should red team engagements run (<a href="#sec-red-teaming">Section 20.4</a>)?
5.  In the purple-team week, how did a test isolate a production store server, and what does it teach about exercise safety (<a href="#sec-exercises-worked-example">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- European Central Bank. *TIBER-EU Framework: How to implement the European framework for Threat Intelligence-based Ethical Red Teaming*. Updated 2025.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA). Articles 26 and 27, and the regulatory technical standards on threat-led penetration testing,
  2025. 
- MITRE. *ATT&CK; Evaluations* methodology. Online.
- Cybersecurity and Infrastructure Security Agency. *CISA Tabletop Exercise Packages*. Online.
- Strom, B. E., Applebaum, A., Miller, D. P., Nickels, K. C., Pennington, A. G. and Thomas, C. B. *MITRE ATT&CK;: Design and Philosophy*. The MITRE Corporation, 2018.

<!-- /library -->

---

← [19. Post-Incident Learning](ch19-post-incident-learning.md) · [Contents](../../README.md) · [21. Detection and Response in the Age of AI](ch21-detection-response-ai.md) →
