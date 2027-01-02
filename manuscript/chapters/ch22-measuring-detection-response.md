← [21. Detection and Response in the Age of AI](ch21-detection-response-ai.md) · [Contents](../../README.md) · [23. Evolving the Detection and Response Capability](ch23-evolving-capability.md) →

<a id="sec-measuring-detection-response"></a>

# 22. Measuring Detection and Response

Detection and response is hard to measure. Its successes are invisible — incidents that stayed small, attacks stopped early — and its failures are rare and dramatic. Simple counts, such as alerts handled or incidents closed, measure activity rather than effectiveness, and can reward the wrong behaviour. Yet without measurement, leaders cannot tell whether investment is working, teams cannot see where to improve, and boards cannot judge the organization’s ability to withstand attack. Good measurement combines time, coverage and quality, uses maturity models to frame capability, reports to executives in terms of risk, connects cost to value and compares carefully with others. This chapter describes time, coverage and quality measures, maturity models, reporting to executives, cost and value, and benchmarking. It builds on the measurement practices in [Section 21.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming) and on the board key risk indicators described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-board-reporting).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Reports show alert and ticket counts but cannot say whether detection and response are improving.
> - Leadership asks whether the organization could detect and contain a ransomware attack, and nobody can answer with evidence.
> - Time-to-contain figures are reported, but their definition differs between teams and providers.
> - The detection and response budget is questioned, and its value is hard to explain.
> - A maturity assessment produced a score, but nothing changed afterwards.

> [!TIP]
>
> ### Key Takeaway
>
> Measure outcomes — how fast threats are detected and contained, how much of the threat profile is covered at what quality, and how accurate detection and escalation are — with precise definitions that resist gaming; use maturity models to set target profiles, not to chase scores; report a few measures with targets and trends in risk language; tie cost to the outcomes it buys; and benchmark mostly against your own past.

<a id="sec-time-coverage-quality"></a>

## 22.1 Time, Coverage and Quality Measures

Three families of measures together describe detection and response effectiveness: time, how fast threats are found and stopped; coverage, how much of what matters is watched and at what quality; and quality, how accurate detection, triage and escalation are. Operational health measures show whether the function can sustain its performance. This section describes each family and the discipline of defining measures carefully. <a href="#fig-22-1">Figure 22.1</a> shows time measures along the life of an incident.



<a id="fig-22-1"></a>

![Time measures along the life of an incident](../../assets/diagrams/rendered/ch22-time.png)

*Figure 22.1: Time measures along the life of an incident*



<a id="sec_22_1_1"></a>

### 22.1.1 Time Measures

**Definition.** Time measures are the durations between defined events in an incident’s life: first adversary activity, detection, triage, escalation, containment and recovery.

**Purpose.** They show how quickly threats are found and stopped, which largely determines impact.

**What it includes.** Dwell time from first adversary activity to detection; time from alert to triage; time from triage to escalation; time from incident declaration to containment of all known access paths; time from containment to recovery; and, for exercises, time from technique execution to alert.

**Why it is needed.** The longer an adversary operates undetected and uncontained, the greater the harm. Time measures are the most direct indicators of effectiveness.

Medians and percentiles are more informative than averages, which a single long incident distorts. Separate figures by severity and category, because a phishing case and a ransomware precursor have different targets. Dwell time is known only after investigation and often only roughly; it is still worth recording, because long dwell times, such as the 7 months found in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, reveal detection gaps that other measures miss. Time from execution to alert in purple team exercises, as <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> described, gives a controlled measure that does not depend on real incidents.

<a id="sec_22_1_2"></a>

### 22.1.2 Coverage Measures

**Definition.** Coverage measures describe how much of what matters is observed and detected: techniques in the threat profile, crown jewels, log sources and asset classes.

**Purpose.** They show where the organization is blind.

**What it includes.** Techniques and business abuse patterns from the threat profile with detection at each coverage quality level, described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; crown-jewel log sources that are parsed, searchable and validated, described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>; EDR and sensor coverage by asset class, described in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>; and hunt coverage of techniques without reliable detection.

**Why it is needed.** Time measures describe incidents that were found; coverage measures describe the attacks that would not be found at all.

Coverage should always be qualified by quality: a technique “covered” by a detection that was never validated is not the same as one validated daily in the lab. The coverage quality levels defined in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> make the distinction explicit. Coverage measures should be based on the threat profile rather than on the whole <span data-source="mitre-attack">ATT&CK;</span> matrix, because full matrix coverage is neither achievable nor meaningful. The retailer measures coverage of its 42 profiled techniques and 9 business abuse patterns.

Coverage of asset classes deserves the same care as coverage of techniques. An EDR console reporting 97 percent coverage, as the retailer’s did in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, may hide whole classes of systems, such as Linux servers, cloud instances or acquired store systems, that are missing from the inventory used as the denominator. Coverage measures should therefore state their denominator and its source, and the denominator should come from the most complete inventory available, combining configuration management, cloud inventories, identity data and network discovery, as the failure scenario in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> showed.

<a id="sec_22_1_3"></a>

### 22.1.3 Quality Measures

**Definition.** Quality measures describe the accuracy of detection, triage and escalation.

**Purpose.** They show whether analysts’ time goes to real threats and whether real threats are recognized.

**What it includes.** Precision of detections, overall and for the most frequent; share of escalations that were justified; share of incidents detected internally rather than reported externally; false negatives revealed by exercises, hunts and incidents; and quality review findings, such as alerts closed without checking later activity.

**Why it is needed.** A function can be fast and broad but inaccurate, drowning analysts in false positives or missing true positives among them.

The share of significant incidents detected internally is one of the most revealing measures: at the retailer’s baseline, only 2 of 8 were found internally; after the first year of detection engineering, 5 of 7. Precision of the top 50 detections by volume, which rose from about 8 to about 61 percent, shows whether analyst effort is well spent. Quality reviews, such as the weekly review of 30 closed alerts described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, provide measures that automated data cannot.

<a id="sec_22_1_4"></a>

### 22.1.4 Operational Health Measures

**Definition.** Operational health measures describe whether the detection and response function can sustain its performance: workload, backlog, service levels, automation and staff.

**Purpose.** They warn of problems before effectiveness declines.

**What it includes.** Alert volume per analyst; queue age and backlog; adherence to triage and escalation service levels described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>; share of work automated; telemetry pipeline health; analyst attrition; and time spent on engineering versus operations.

**Why it is needed.** Effectiveness falls when analysts are overloaded, pipelines fail or experienced staff leave. These are visible in health measures first.

Attrition is an underrated measure. The retailer’s reduction of analyst attrition from three of nine to one of fourteen in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> is as important to long-term effectiveness as any technical improvement. The share of analyst time spent on engineering, targeted at 25 percent, shows whether the function is improving itself or only keeping up.

<a id="sec_22_1_5"></a>

### 22.1.5 Defining Measures Carefully

**Definition.** Defining measures carefully means specifying for each measure its purpose, exact definition, start and end events, data source, owner and known limitations.

**Purpose.** It makes measures reliable, comparable and hard to game.

**What it includes.** A measure register with definitions; start and stop events tied to case states; data sources and calculation; exclusions; owners; review of definitions when processes change; and awareness of how each measure could be gamed.

**Why it is needed.** Loose definitions produce numbers that mean different things over time or between teams, and measures used as targets invite behaviour that improves the number rather than the outcome.

Goodhart’s observation that a measure used as a target ceases to be a good measure applies strongly here. Time to contain improves if cases are marked contained earlier; precision improves if difficult detections are disabled; alert volume falls if detections are suppressed. Pairing measures — time with quality, precision with coverage — and reviewing samples of the underlying cases reduce the risk. The worked example in this chapter shows how a loose definition of containment flattered a measure.

**Example.** The reference retailer keeps a measure register in its detection repository with 24 measures, each with a definition tied to case states, a query, an owner and a note on how it could be gamed. Time measures are reported as medians and 90th percentiles by severity, with the start and end events of <a href="ch01-detection-and-response-foundations.md#tbl-1-2">Table 1.2</a>: time to contain runs from incident declaration to containment of all known access paths. Coverage is reported against the threat profile with quality levels. For entities under <span data-source="eu-directive-2022-2555">NIS2</span>, the measure register also supports Article 21(2)(f), which requires procedures to assess the effectiveness of cybersecurity risk-management measures.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting activity. Reports show alerts processed, tickets closed and rules deployed. The numbers rise every quarter, and leadership believes the function is improving, while internal detection of significant incidents and coverage of the threat profile remain flat. Measure outcomes — time, coverage and quality — and treat activity counts as context.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary time measure for leadership reporting.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Median time to contain significant incidents | Enough significant incidents per year | Direct outcome measure; small samples are noisy |
> | Time from execution to alert in exercises | Few real incidents | Controlled and regular; measures detection, not full response |
> | Mean time to acknowledge alerts | Never as the primary measure | Easy to collect; says little about outcomes |

<a id="sec-maturity-models"></a>

## 22.2 Maturity Models

Maturity models describe the capabilities of a detection and response function at increasing levels of development. Used well, they help set targets and plan improvement; used badly, they become a score to chase. This section describes the purpose of maturity models, the SOC Capability and Maturity Model, the Security Incident Management Maturity Model, <span data-source="nist-csf-2">NIST Cybersecurity Framework 2.0</span> profiles, and using maturity models well. <a href="#fig-22-2">Figure 22.2</a> shows the path from current profile to target profile: maturity as a planning tool.



<a id="fig-22-2"></a>

![From current profile to target profile: maturity as a planning tool](../../assets/diagrams/rendered/ch22-maturity.png)

*Figure 22.2: From current profile to target profile: maturity as a planning tool*



<a id="sec_22_2_1"></a>

### 22.2.1 The Purpose of Maturity Models

**Definition.** A maturity model is a structured description of capability domains and the levels of practice within each, against which an organization can assess itself.

**Purpose.** It provides a common language for capability, a way to identify gaps and a basis for planning.

**What it includes.** Domains such as business, people, process, technology and services; levels from initial to optimized; assessment questions; and guidance on what higher levels look like.

The main maturity models suit different purposes, as the table compares.

<a id="tbl-22-1"></a>



Table 22.1: Detection and response maturity models compared

| Model | Scope | Best for |
|:---|:---|:---|
| <span data-source="soc-cmm">SOC-CMM</span> | Security operations by domain and service, with separate maturity and capability scores | Detailed self-assessment of a SOC over time |
| <span data-source="sim3">SIM3</span> | Incident management teams, in four categories of parameters | Team certification and peer comparison in CSIRT communities |
| <span data-source="nist-csf-2">NIST CSF 2.0</span> profiles and tiers | Organization-wide cybersecurity outcomes | Linking detection and response to enterprise risk |



**Why it is needed.** Outcome measures say how well the function performs; maturity models say why, by showing which capabilities are weak.

Maturity models are most useful for planning: they show what the next level of practice looks like in each domain, which helps build a roadmap, as <a href="ch23-evolving-capability.md#sec-evolving-capability">Chapter 23</a> describes. They are less useful as performance measures, because a function can have mature processes and still perform poorly, or immature processes and perform well for a time.

<a id="sec_22_2_2"></a>

### 22.2.2 The SOC Capability and Maturity Model

**Definition.** The SOC Capability and Maturity Model (<span data-source="soc-cmm">SOC-CMM</span>) is a self-assessment model for security operations centres covering business, people, process, technology and services domains.

**Purpose.** It helps SOCs assess their maturity and capability in detail and plan improvement.

**What it includes.** Assessment questions per domain and sub-domain; separate maturity and capability scores; services such as security monitoring, incident response, threat hunting, threat intelligence and vulnerability management; and results that can be compared over time.

**Why it is needed.** SOCs need a structured, detailed view of their capabilities that goes beyond a single score.

SOC-CMM is widely used and freely available. Its detail is a strength for internal planning and a weakness if used naively: answering hundreds of questions produces many numbers, and teams may focus on raising scores in easy areas. The retailer uses it yearly, with the assessment reviewed by its MDR provider and retainer for calibration, and uses the results to choose the two or three domains to improve next.

<a id="sec_22_2_3"></a>

### 22.2.3 The Security Incident Management Maturity Model

**Definition.** The Security Incident Management Maturity Model (<span data-source="sim3">SIM3</span>) is a maturity model for incident response teams covering organization, human, tools and processes parameters.

**Purpose.** It assesses the maturity of incident response capability specifically, and is used in CSIRT communities for certification and peer review.

**What it includes.** Parameters in four categories, each assessed on a scale; use by communities such as the Trusted Introducer process for team certification; and alignment with the FIRST CSIRT services framework.

**Why it is needed.** Incident response capability has its own maturity dimensions — mandate, constituency, cooperation, processes — that SOC-focused models may cover less deeply.

SIM3 is useful where the incident response team is distinct or participates in CSIRT communities. The FIRST CSIRT services framework, which the retailer used to define its service catalogue in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, complements it by describing the services a team offers. Together they help define what the incident response function is responsible for and how mature each part is.

<a id="sec_22_2_4"></a>

### 22.2.4 NIST Cybersecurity Framework 2.0 Profiles

**Definition.** <span data-source="nist-csf-2">NIST Cybersecurity Framework 2.0</span> profiles describe an organization’s current and target cybersecurity outcomes using the framework’s functions, categories and subcategories, including Detect, Respond and Recover.

**Purpose.** They align detection and response with the organization’s overall cybersecurity programme and with external expectations.

**What it includes.** Current and target profiles; tiers describing the rigour of risk governance and management; the Detect, Respond and Recover functions and their categories; community profiles such as NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span> for incident response; and mappings to other frameworks.

**Why it is needed.** Boards, regulators and insurers often think in framework terms. Profiles let detection and response report in the same terms as the rest of security.

The retailer’s security programme uses CSF 2.0 profiles, assessed independently every second year, as the *Security Architecture Handbook* describes. The detection and response function contributes its part of the profile, with <span data-source="soc-cmm">SOC-CMM</span> providing the detailed view underneath. NIST SP 800-61 Revision 3, organized around CSF 2.0, connects the incident response practices in this book to the framework.

<a id="sec_22_2_5"></a>

### 22.2.5 Using Maturity Models Well

**Definition.** Using maturity models well means setting target profiles based on risk and using assessments to plan improvement, rather than maximizing scores.

**Purpose.** It keeps maturity work focused on outcomes.

**What it includes.** Target levels set per domain according to the threat profile and business needs; assessments repeated at intervals with consistent method; calibration by external parties; improvement plans linked to outcome measures; and acceptance that not every domain needs the highest level.

**Why it is needed.** Chasing the highest level everywhere wastes money; a target profile focuses investment where risk demands it.

A good test of maturity work is whether each improvement it drives is expected to move an outcome measure. Raising the maturity of threat hunting should increase coverage of techniques without detection and reveal incidents earlier; raising the maturity of automation should reduce time to contain. If no outcome is expected to change, the improvement may not be worth doing.

**Example.** The reference retailer’s first <span data-source="soc-cmm">SOC-CMM</span> assessment showed low maturity in threat intelligence, detection engineering and automation, and moderate maturity elsewhere. Its target profile set level three for most aspects and level four for the detection engineering and incident management services, the two most connected to its threat profile. After two years, it had reached its targets in seven of nine prioritized aspects.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing the score. The team sets a goal of raising its overall maturity score by one level and focuses on the questions easiest to improve, such as documenting procedures. The score rises; detection of real attacks does not. Set target profiles by risk, link each improvement to an outcome measure, and report outcomes alongside maturity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to assess maturity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-assessment with external calibration | Most organizations | Affordable and honest if calibrated; some bias |
> | Independent assessment | Board or regulator requires assurance | Credible; cost and less detail on internal context |
> | Self-assessment only | Early programmes | Cheap; optimism bias |

<a id="sec-reporting-executives"></a>

## 22.3 Reporting to Executives

Executives and boards need to understand whether the organization can detect and respond to the attacks that matter, and whether investment is working. They do not need, and will not read, operational detail. This section describes audiences, scorecard design, narrative and context, risk language, and cadence and honesty. <a href="#fig-22-3">Figure 22.3</a> shows audiences and the level of detail each needs.



<a id="fig-22-3"></a>

![Audiences and the level of detail each needs](../../assets/diagrams/rendered/ch22-audiences.png)

*Figure 22.3: Audiences and the level of detail each needs*



<a id="sec_22_3_1"></a>

### 22.3.1 Audiences

**Definition.** Reporting audiences are the groups that receive detection and response information, each with different needs and decisions.

**Purpose.** Identifying them lets each report fit its readers.

**What it includes.** The board or its risk committee, which oversees risk; the executive committee, which sets priorities and budgets; the chief information security officer, who manages the programme; the security operations team, which runs the function; and external parties such as regulators, insurers and auditors.

Each audience needs different content from detection and response reporting, as the table summarizes.

<a id="tbl-22-2"></a>



Table 22.2: What each audience needs from detection and response reporting

| Audience | Interest | Content |
|:---|:---|:---|
| Board or risk committee | Oversight of risk | Risk position, significant incidents, trends |
| Executive committee | Priorities and budgets | Scorecard, investment needs, decisions |
| CISO | Programme management | Measures by service, initiatives, providers |
| Security operations team | Running the function | Operational health, quality and backlog |
| Regulators, insurers and auditors | Assurance | Evidence of controls and of reporting |



**Why it is needed.** A single report for everyone serves nobody: too detailed for the board, too thin for the team.

The board needs a few measures connected to risk appetite and the key risk indicators described in the *Security Architecture Handbook*. The executive committee needs a monthly view of performance, risks and decisions needed. The security leadership needs the full measure set. The team needs operational dashboards updated continuously. Each level should be a summary of the one below, using the same definitions.

<a id="sec_22_3_2"></a>

### 22.3.2 Scorecard Design

**Definition.** Scorecard design is the selection and layout of a small number of measures, with targets and trends, for executive reporting.

**Purpose.** It gives executives a quick, reliable view of performance.

**What it includes.** Eight to twelve measures across outcomes, capability and health; a target and a status for each; a trend over several periods; a short comment on significant changes; and a consistent layout from period to period.

**Why it is needed.** Executives read many reports. A consistent, concise scorecard is read; a long, changing report is not.

Measures on an executive scorecard should be stable over time, so trends are visible, and each should be one that executives can act on or should be concerned about. A traffic-light status against target makes the page scannable, but the thresholds must be defined in advance and not adjusted to keep everything green. The worked example in this chapter shows a one-page scorecard.

A useful discipline is to ask, for every measure proposed for the scorecard, what decision a red status would prompt. If nobody can name one, the measure belongs in the leadership register rather than on the executive page. Equally, the scorecard should include at least one measure that is likely to be red at the start, such as coverage of the acquired estate, because a scorecard that begins all green suggests that the targets were chosen to be met rather than to drive improvement.

<a id="sec_22_3_3"></a>

### 22.3.3 Narrative and Context

**Definition.** Narrative and context are the explanations that accompany measures: what changed, why, and what it means.

**Purpose.** They turn numbers into understanding.

**What it includes.** A short summary of the period; explanation of significant movements; notable incidents and their lessons, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> described; changes in the threat landscape; progress on the roadmap; and decisions or resources needed.

**Why it is needed.** Numbers without context are misread: a rise in incidents may mean better detection, not more attacks.

A rise in detected incidents after new detections are deployed is good news, but looks bad without explanation. A fall in time to contain may reflect a change of definition. The narrative should address the obvious questions before they are asked and should be honest about bad news, which builds the credibility needed when asking for investment.

<a id="sec_22_3_4"></a>

### 22.3.4 Risk Language

**Definition.** Risk language means expressing detection and response information in terms of the risks the organization faces and its capacity to withstand them.

**Purpose.** It connects detection and response to the decisions executives make about risk.

**What it includes.** Links between measures and key risk scenarios, such as store ransomware or customer data theft; statements of how capability affects likelihood and impact; links to the board’s key risk indicators; and quantified risk where available.

**Why it is needed.** Executives decide on risk, not on detection rules. Reporting that does not connect to risk is treated as technical detail.

“Coverage of the techniques used by ransomware groups rose from 19 to 23 of 26” connects to the store ransomware scenario that the board understands, as <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> described. The quantified risk scenarios described in the *Security Architecture Handbook*, with their estimated losses, allow detection and response improvements to be expressed as reductions in expected loss.

<a id="sec_22_3_5"></a>

### 22.3.5 Cadence and Honesty

**Definition.** Cadence and honesty are the regularity of reporting and the commitment to report bad news as clearly as good.

**Purpose.** They build trust in reporting and allow early intervention.

**What it includes.** Fixed reporting cycles, such as monthly to the executive committee and quarterly to the board; immediate escalation of significant incidents and risks; consistent definitions; disclosure of definition changes and data problems; and corrections when errors are found.

**Why it is needed.** Reports that are always green lose credibility, and executives who learn of problems late lose trust in the function.

Changing a measure’s definition should be disclosed, with the old and new values shown for at least one period. When a measure is found to have been wrong, the correction should be reported plainly. The worked example in this chapter shows such a correction.

**Example.** The reference retailer’s board receives the five detection and response measures on its scorecard from <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> quarterly, alongside the eight key risk indicators; the board moved from half-yearly to quarterly security reporting in the second year of the programme. The executive committee receives a one-page detection and response scorecard monthly, with a short narrative. The security leadership reviews the full register of 24 measures monthly.

> [!WARNING]
>
> ### Common Pitfall
>
> The always-green dashboard. Every measure on the executive scorecard shows green, quarter after quarter, because thresholds were set loosely and adjusted when they were missed. When a serious incident occurs, executives ask why the scorecard gave no warning. Set thresholds in advance by risk, keep them stable and report red honestly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to report detection and response to the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few measures linked to key risk indicators, quarterly | Most boards | Concise and risk-focused; detail available on request |
> | Full scorecard with narrative | Boards with a dedicated risk or technology committee | More insight; more reading |
> | Narrative only, no measures | Never as the main form | Easy to write; no trend or accountability |

<a id="sec-cost-value"></a>

## 22.4 Cost and Value

Detection and response costs money: staff, platforms, telemetry, providers and exercises. Executives rightly ask what they get for it. Answering requires a cost model, a way to express value, measures that relate cost to outcomes, sound comparisons between options, and well-made investment cases. This section describes each. <a href="#fig-22-4">Figure 22.4</a> shows the path from cost and value to an investment case.



<a id="fig-22-4"></a>

![From cost and value to an investment case](../../assets/diagrams/rendered/ch22-cost-value.png)

*Figure 22.4: From cost and value to an investment case*



<a id="sec_22_4_1"></a>

### 22.4.1 The Cost Model

**Definition.** The cost model is the structured breakdown of what detection and response costs, by category and by service.

**Purpose.** It shows where money goes and supports decisions about it.

**What it includes.** Staff costs; SIEM and data platform licences and infrastructure; telemetry ingestion and storage; EDR and other sensors; managed services such as MDR; retainers; threat intelligence; automation and other tools; exercises; and training.

**Why it is needed.** Without a cost model, savings and investments cannot be compared, and costs that grow silently, such as telemetry ingestion, go unnoticed.

Telemetry is often the fastest-growing cost, which is why the tiered architecture described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> matters: moving low-value, high-volume logs to the data lake reduced the retailer’s SIEM ingestion from about 600 to about 290 GB a day and its licence from about 0.9 to about 0.5 million euros a year. A cost model by service — monitoring, incident response, hunting, intelligence — shows what each capability costs.

<a id="sec_22_4_2"></a>

### 22.4.2 Expressing Value

**Definition.** Expressing value is the description of what detection and response delivers in terms the organization values: reduced risk, avoided losses, compliance and resilience.

**Purpose.** It justifies the cost and guides where to invest.

**What it includes.** Reduction in expected loss from key risk scenarios; incidents contained early and their likely cost had they progressed; regulatory obligations met; insurance terms; customer and partner trust; and support for the business’s digital activities.

**Why it is needed.** The value of detection and response is mostly in things that did not happen, which is hard to see without deliberate effort.

Quantified risk scenarios give the most rigorous expression of value: if better detection and containment reduce the expected loss of the store ransomware scenario, the reduction is the value. Case examples complement this: the distribution centre incident in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, contained 2 hours 45 minutes after it was declared, can be compared with the four-day median time to contain at the baseline, and the likely difference in data exfiltrated and disruption described.

<a id="sec_22_4_3"></a>

### 22.4.3 Cost per Outcome

**Definition.** Cost per outcome measures relate costs to the outcomes they produce, such as cost per incident handled, per technique covered or per gigabyte of useful telemetry.

**Purpose.** They show efficiency and support comparisons over time.

**What it includes.** Cost per significant incident handled; cost per technique with validated detection; telemetry cost per crown-jewel source; analyst time per alert type; and automation savings.

**Why it is needed.** Total cost alone says nothing about efficiency. Cost per outcome shows whether the function is getting more for its money.

Cost per outcome measures should be used carefully: cost per incident falls if trivial incidents are counted, and cost per technique falls if techniques are counted loosely. They are most useful as internal trends with stable definitions. Automation savings, such as the 58 analyst hours a week freed by the phishing playbook in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>, are concrete and easily understood.

Automation and AI change the cost structure of detection and response, shifting cost from analyst time to platform licences, usage charges and engineering. Cost per outcome measures make this shift visible: if the cost per alert triaged falls while the precision of escalations holds or improves, automation is paying for itself; if usage charges for AI features grow faster than the analyst time they save, the business case needs review. The evaluation approach described in <a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> provides the quality side of this comparison.

<a id="sec_22_4_4"></a>

### 22.4.4 Comparing Options

**Definition.** Comparing options is the evaluation of alternatives, such as building or buying a capability, on cost, outcomes and risk.

**Purpose.** It supports sound decisions about how to deliver detection and response.

**What it includes.** Total cost of ownership over several years; expected outcomes for each option; risks such as dependency on a provider or difficulty recruiting; transition costs; and the decision tables used throughout this book.

**Why it is needed.** Choices such as in-house versus managed operations, one platform versus several, or commercial versus open source tools have large and long-lasting consequences.

The retailer’s choice to raise its MDR spending from 0.15 to about 0.4 million euros a year, in exchange for night-time containment and better integration, is an example: night containment time fell from 9 hours to 40 minutes. The comparison of options in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>’s worked example shows a full analysis of moving from a managed to a hybrid model; <a href="ch23-evolving-capability.md#sec-evolving-capability">Chapter 23</a>’s worked example follows the transition itself.

<a id="sec_22_4_5"></a>

### 22.4.5 Investment Cases

**Definition.** An investment case is a structured argument for funding a detection and response improvement, with costs, benefits, risks and measures.

**Purpose.** It secures funding and sets expectations for what the investment will deliver.

**What it includes.** The problem and its risk; options considered; costs over time; expected outcome changes in measures; risks and dependencies; and how success will be measured and reported.

**Why it is needed.** Funding competes with other priorities. Cases that show expected outcome changes and commit to measuring them are more persuasive and easier to hold to account.

Each investment case should name the outcome measures it is expected to move and by how much, so that the scorecard later shows whether it delivered. The retailer’s 12-month plan of about 1.3 million euros, described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>, committed to specific changes in coverage, precision and time to contain, which the scorecard tracked.

**Example.** The reference retailer’s detection and response function costs about 3.2 million euros a year including staff, platforms, managed services, retainer and exercises. Its cost model is broken down by service, and the annual budget review shows the cost of each service alongside its outcome measures and the estimated reduction in expected loss from the store ransomware and customer data theft scenarios.

> [!WARNING]
>
> ### Common Pitfall
>
> Value by fear. The function justifies its budget with industry breach statistics and frightening headlines. Executives grow sceptical, and budgets are cut when no disaster occurs. Express value through the organization’s own risk scenarios, contained incidents and outcome measures, and commit to measurable results.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to express the value of detection and response.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Quantified risk reduction in key scenarios | Risk quantification exists in the organization | Rigorous and comparable; depends on estimates |
> | Outcome measures with case examples | Most organizations | Concrete and credible; less directly financial |
> | Compliance and audit results | Heavily regulated organizations | Clear for regulators; says little about real capability |

<a id="sec-benchmarking"></a>

## 22.5 Benchmarking

Benchmarking compares the organization’s detection and response with others or with itself over time. It can reveal gaps and motivate improvement, but comparisons are easily distorted by differences in definition and context. This section describes the purpose and limits of benchmarking, sources of benchmarks, comparability, internal benchmarking and exercises as benchmarks.

<a id="sec_22_5_1"></a>

### 22.5.1 Purpose and Limits of Benchmarking

**Definition.** Benchmarking is the comparison of measures, practices or maturity with peers, industry figures or the organization’s own history.

**Purpose.** It puts performance in context and identifies practices worth adopting.

**What it includes.** Comparisons of time measures, staffing, cost and maturity; practice comparisons through peer exchange; and comparisons with the organization’s own past.

**Why it is needed.** Executives ask how the organization compares, and isolated numbers are hard to interpret.

The limits are serious. Organizations define and measure differently; surveys rely on self-reporting; and context — sector, size, threat exposure, architecture — varies. Benchmarks are best used to raise questions (“why is our time to contain longer than peers report?”) rather than to set targets directly.

<a id="sec_22_5_2"></a>

### 22.5.2 Sources of Benchmarks

**Definition.** Sources of benchmarks are the places comparison data comes from: industry reports, peer communities, assessment providers and frameworks.

**Purpose.** Knowing the sources and their biases helps use them sensibly.

**What it includes.** Annual industry reports on breaches and incident response, which report dwell times and costs; peer exchanges in sector communities; aggregate results from maturity assessments; MDR and retainer providers’ views of their customer base; and insurers’ data.

**Why it is needed.** Different sources answer different questions and carry different biases.

Industry reports based on incident response engagements describe incidents serious enough to call in a firm, which biases them towards severe cases. Peer exchanges in sector communities, such as the European retail sharing community the retailer belongs to, give more comparable but smaller samples. Providers can compare the organization with their other customers, which is useful but not independent.

<a id="sec_22_5_3"></a>

### 22.5.3 Comparability

**Definition.** Comparability is the degree to which measures from different organizations or periods mean the same thing.

**Purpose.** Assessing it prevents false conclusions.

**What it includes.** Definitions of start and stop events; populations included, such as all incidents or only significant ones; methods of calculation; and context differences.

**Why it is needed.** “Median time to contain” can mean very different things: from first alert or from declaration, to first host isolated or to all access removed, across all incidents or only severe ones.

When comparing with peers, agree definitions explicitly or compare practices rather than numbers. When comparing over time internally, keep definitions stable, and when they change, recalculate history where possible or show both values for a transition period.

<a id="sec_22_5_4"></a>

### 22.5.4 Internal Benchmarking

**Definition.** Internal benchmarking is the comparison of the organization’s measures over time and between its own parts, such as regions, business units or providers.

**Purpose.** It shows improvement and reveals internal differences in performance.

**What it includes.** Trends over quarters and years; comparisons between the internal team and the MDR provider on shared measures; comparisons between business units or regions; and before-and-after comparisons for improvements.

**Why it is needed.** The organization’s own history is the most comparable benchmark available.

The retailer compares its internal team and its MDR provider on the same triage and escalation service levels and escalation quality measures, using the joint monthly review of ten escalations and ten closed alerts described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>. It also compares coverage and incident measures between its own stores and the acquired estate, which showed the acquired estate lagging and supported its prioritization.

<a id="sec_22_5_5"></a>

### 22.5.5 Exercises as Benchmarks

**Definition.** Exercises as benchmarks means using the results of purple team, red team and simulation exercises as controlled, repeatable measures of capability.

**Purpose.** They provide comparable measures independent of the random occurrence of real incidents.

**What it includes.** Coverage results from purple team exercises; time from execution to alert; red team objectives reached and detection points; simulation pass rates; and comparisons with previous exercises using the same scenarios.

**Why it is needed.** Real incidents are too few and too varied for reliable measurement. Exercises can be repeated under controlled conditions.

Repeating a scenario from a previous exercise, such as the payment path purple team described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, gives a direct comparison over time. Red team engagements, repeated every two years with similar objectives, show whether a realistic adversary is detected sooner. These measures complement incident measures and are often more convincing to boards, because they show capability against a known test.

**Example.** The reference retailer benchmarks mainly against its own history and exercise results. It exchanges anonymized measures twice a year with four peers in its sector community, using definitions agreed in advance for time to contain, internal detection share and coverage of a shared list of techniques, and treats the comparison as a source of questions rather than targets.

> [!WARNING]
>
> ### Common Pitfall
>
> Comparing incomparable numbers. The organization reports that its mean time to detect is far better than an industry report’s figure. The industry figure counts dwell time from first compromise in serious breaches; the organization’s counts time from alert to acknowledgement. Agree definitions before comparing, prefer comparisons with your own history, and use external benchmarks to raise questions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main benchmark for detection and response.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Own history and repeated exercises | Default for most organizations | Comparable and actionable; no external context |
> | Peer exchange with agreed definitions | Trusted sector community available | Meaningful external context; small samples |
> | Industry reports | Context for boards | Easily available; rarely comparable |

<a id="sec-measuring-worked-example"></a>

## 22.6 Worked Example — A One-Page SOC Scorecard

**Context and constraints.** At the start of its second year, the reference retailer’s executive committee asked for a single page each month that would show whether detection and response were working, without operational detail. The existing monthly report ran to 14 pages, mostly alert and ticket counts, and the committee admitted it did not read it. The scorecard had to use measures with stable definitions, show targets and trends, connect to the board’s key risk indicators and fit on one page.

**Alternatives considered.** Three designs were compared.

<a id="tbl-22-3"></a>



Table 22.3: Options considered for the SOC scorecard

| Option | Approach | Main drawback |
|:---|:---|:---|
| Maturity score summary | Show <span data-source="soc-cmm">SOC-CMM</span> scores by domain | Changes yearly; says little about monthly performance |
| Vendor dashboard export | Use the SIEM and SOAR platforms’ built-in dashboards | Activity counts; no coverage or quality context |
| Custom scorecard of outcome, capability and health measures | Ten measures in three rows with targets, status and twelve-month trends | Requires agreed definitions and data from several systems |



**Outcome.** The team built a custom scorecard of ten measures in three rows. Outcomes: median and 90th percentile time to contain level 1 and level 2 incidents; share of significant incidents detected internally; and incidents by severity with a one-line note on each level 1 or level 2. Capability: coverage of the 42 profiled techniques and 9 abuse patterns with validated alerting; crown-jewel log sources parsed, searchable and validated; and exercise findings closed and verified. Health: precision of the top 50 detections; triage of critical alerts within 15 minutes, internal team and MDR; justified escalations; and analyst attrition over twelve months. Each measure showed a target, a status against thresholds agreed in advance and a twelve-month trend line. A short narrative of no more than 150 words accompanied it. The board’s five measures were drawn from the same page. <a href="#fig-22-5">Figure 22.5</a> shows the one-page detection and response scorecard.



<a id="fig-22-5"></a>

![The one-page detection and response scorecard](../../assets/diagrams/rendered/ch22-scorecard.png)

*Figure 22.5: The one-page detection and response scorecard*



**Costs and measures.** Building the scorecard took about 20 person-days, mostly agreeing definitions and writing the queries in the measure register; producing it each month takes about two hours. At the end of the second year, the scorecard showed 9 of 11 significant incidents detected internally, 38 of 42 techniques and 7 of 9 abuse patterns with validated alerting, 96 percent of crown-jewel sources validated, top-50 precision of about 68 percent and 94 percent of critical alerts triaged within 15 minutes. The executive committee used it to approve funding for acquired estate coverage after the trend showed that estate lagging for six months.

**Failure scenario.** The first issues of the scorecard showed a median time to contain level 1 and level 2 incidents of 3 hours 10 minutes, well within target. In the review of an incident described in the measure’s sample, the team found that cases were marked contained when the first affected host was isolated, contrary to the register’s definition (“all known access paths contained”, <a href="ch01-detection-and-response-foundations.md#tbl-1-2">Table 1.2</a>), while in that case a compromised account had kept access for two more days. A containment checklist in the case now enforces the definition, and historical cases were recalculated: the median rose to 7 hours 50 minutes, outside target. The scorecard reported the correction with both values for three months, the narrative explained it, and identity containment became a focus of the following quarter’s automation work.

> [!NOTE]
>
> ### Review Checklist — Measuring Detection and Response
>
> - □ Time, coverage, quality and health measures are defined in a register with owners, queries and gaming notes.
> - □ Time measures are reported as medians and percentiles by severity, with start and stop events tied to case states.
> - □ Coverage is measured against the threat profile and qualified by coverage quality levels.
> - □ Internal detection share and escalation quality are tracked alongside precision.
> - □ Maturity models are used to set risk-based target profiles, with external calibration.
> - □ Executives receive a one-page scorecard with stable measures, pre-agreed thresholds, trends and a short narrative.
> - □ Board reporting links detection and response measures to key risk indicators and risk scenarios.
> - □ A cost model by service relates spending to outcome measures and expected loss reduction.
> - □ Investment cases name the outcome measures they will move and are tracked on the scorecard.
> - □ Benchmarks use agreed definitions, and definition changes are disclosed with old and new values.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Time, coverage and quality measures together describe detection and response effectiveness.
- Maturity models help set targets and plan improvement when used well, and become scores to chase when used badly.
- Executives need to know whether the organization can detect and respond to the attacks that matter, in a few measures linked to risk.
- Executives rightly ask what detection and response buys, and value can be shown through risk reduction and outcomes.
- Benchmarking reveals gaps, but comparisons are easily misleading without agreed definitions.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Which time measure should be primary in leadership reporting (<a href="#sec-time-coverage-quality">Section 22.1</a>)?
2.  How should maturity be assessed (<a href="#sec-maturity-models">Section 22.2</a>)?
3.  How should detection and response be reported to the board (<a href="#sec-reporting-executives">Section 22.3</a>)?
4.  How can the value of detection and response be expressed (<a href="#sec-cost-value">Section 22.4</a>)?
5.  In the one-page scorecard, why was the time to contain misleading, and how was the definition of containment enforced (<a href="#sec-measuring-worked-example">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- van Os, R. *SOC-CMM: Security Operations Center Capability Maturity Model*. Current version.
- Open CSIRT Foundation. *SIM3: Security Incident Management Maturity Model*. Online documentation.
- Forum of Incident Response and Security Teams. *Computer Security Incident Response Team (CSIRT) Services Framework*. Version 2.1, 2019.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024.
- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- Hubbard, D. W. and Seiersen, R. *How to Measure Anything in Cybersecurity Risk*, 2nd ed. Wiley,
  2023. 

<!-- /library -->

---

← [21. Detection and Response in the Age of AI](ch21-detection-response-ai.md) · [Contents](../../README.md) · [23. Evolving the Detection and Response Capability](ch23-evolving-capability.md) →
