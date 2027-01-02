← [22. Measuring Detection and Response](ch22-measuring-detection-response.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-capability"></a>

# 23. Evolving the Detection and Response Capability

A detection and response capability is never finished. Adversaries change their techniques, the organization changes its systems and business, platforms and providers come and go, people join and leave, and regulation adds new duties. A capability that stands still falls behind within a year or two. Evolving it deliberately means maintaining a roadmap driven by threats, measures and business change; consolidating platforms without losing coverage or data; developing the people who do the work; joining security operations with reliability operations where that helps; and watching the directions in which the field is moving. This chapter describes roadmaps, platform consolidation, skills and careers, joining security and reliability operations, and emerging directions. It builds on the architecture roadmapping in [Section 20.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-team-structures) and the engineering culture in [Section 25.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-quality), and on the security roadmap described in the *Security Architecture Handbook*.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The detection and response function has delivered its first improvements and needs a plan for the next years.
> - Tools have multiplied, overlap and cost more than their value.
> - Experienced analysts leave, and recruiting is slow.
> - Security and reliability teams run separate incident processes, on-call rotas and telemetry pipelines.
> - The organization is considering a change of operating model, such as moving from a managed service to a hybrid model.

> [!TIP]
>
> ### Key Takeaway
>
> Drive the roadmap from the threat profile, outcome measures, maturity gaps, incidents and business change, and judge it by measures, not milestones; consolidate platforms only with portable detection content, open data formats and exit plans; invest in skills, career paths and sustainable on-call; share incident management and telemetry with reliability operations while keeping security’s boundaries; and adopt new approaches when evaluation shows they improve outcomes.

<a id="sec-dr-roadmaps"></a>

## 23.1 Roadmaps

A roadmap sets out how the detection and response capability will develop over the next one to three years: which initiatives, in which order, to achieve which outcomes. This section describes the inputs to a roadmap, its structure, sequencing and dependencies, funding and governance, and reviewing and adapting it. <a href="#fig-23-1">Figure 23.1</a> shows roadmap inputs and the outcome measures that judge it.



<a id="fig-23-1"></a>

![Roadmap inputs and the outcome measures that judge it](../../assets/diagrams/rendered/ch23-roadmap.png)

*Figure 23.1: Roadmap inputs and the outcome measures that judge it*



<a id="sec_23_1_1"></a>

### 23.1.1 Roadmap Inputs

**Definition.** Roadmap inputs are the sources of evidence and direction from which roadmap initiatives are derived.

**Purpose.** They ensure that the roadmap addresses real gaps and future needs rather than fashions.

**What it includes.** The threat profile and its changes, described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>; outcome measures and their trends, described in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>; maturity gaps against the target profile; contributing factors that recur across incidents, near misses and exercises, described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>; business changes such as acquisitions, new channels and products; technology changes such as cloud migration; regulation; and contract renewals of platforms and providers.

**Why it is needed.** A roadmap built from vendor proposals or individual enthusiasm wastes money on capabilities that do not address the organization’s risks.

Each input points to specific gaps. A recurring contributing factor, such as the acquired estate’s appearance in six incidents and near misses described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>, points to an initiative; a lagging measure on the scorecard, such as time to contain after the definition was corrected in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>, points to another. Contract renewals are inputs too, because they are moments when change is cheaper.

<a id="sec_23_1_2"></a>

### 23.1.2 Roadmap Structure

**Definition.** Roadmap structure is the organization of initiatives into themes, with outcomes, owners and time frames.

**Purpose.** It makes the roadmap understandable and manageable.

**What it includes.** A few themes, such as coverage, speed, resilience and people; initiatives under each theme with a clear scope; expected outcome changes in measures; owners; time frames in quarters; dependencies; and costs.

**Why it is needed.** A list of projects without themes or outcomes cannot be prioritized, communicated or judged.

Themes help executives understand the direction; outcomes help them judge progress. Each initiative should state which measures it is expected to move, as the investment cases in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> described. A roadmap of about ten initiatives over three years is manageable for most organizations; more usually means some will not be delivered.

<a id="sec_23_1_3"></a>

### 23.1.3 Sequencing and Dependencies

**Definition.** Sequencing and dependencies are the ordering of initiatives so that each builds on what it needs.

**Purpose.** It avoids initiatives that cannot succeed because their foundations are missing.

**What it includes.** Telemetry before detection; detection before automation; asset and identity inventories before coverage measurement; process and roles before tools; quick wins that build credibility early; and alignment with business calendars and contract dates.

Roadmap initiatives depend on one another, as the table summarizes.

<a id="tbl-23-1"></a>



Table 23.1: Dependencies between roadmap initiatives

| Initiative | Depends on | Reason |
|:---|:---|:---|
| Detection | Telemetry | Rules cannot match data that is not collected |
| Automation | Detection | Automating noisy alerts automates mistakes |
| Coverage measurement | Asset and identity inventories | Coverage needs a known population |
| Tools | Process and roles | Tools amplify how the team already works |
| Large initiatives | Quick wins | Early results build credibility and funding |



**Why it is needed.** Many detection and response initiatives fail because they depend on something that is not yet in place: automation without reliable detections, hunting without telemetry, AI without evaluation data.

The order in which this book’s chapters present the capability reflects common dependencies: operating model and readiness first, then telemetry, then detection, then response and automation, then learning and measurement. The retailer’s first year followed this order. Later roadmaps can run themes in parallel once foundations exist.

Dependencies also run across teams. Many detection and response initiatives depend on work by IT operations, engineering or procurement: onboarding a log source needs the system owner, automated containment needs integration rights, and coverage of an acquired estate needs its systems in the asset inventory. The roadmap should name these dependencies and their owners explicitly, and the steering forum should track them as closely as the security team’s own work, because they are the most common reason initiatives slip.

<a id="sec_23_1_4"></a>

### 23.1.4 Funding and Governance

**Definition.** Funding and governance are the arrangements by which roadmap initiatives are approved, funded and overseen.

**Purpose.** They secure resources and keep the roadmap accountable.

**What it includes.** Annual and multi-year budgets; investment cases for significant initiatives; a steering forum, such as a quarterly review with the chief information security officer and business representatives; reporting of progress on the scorecard; and decisions on changes.

**Why it is needed.** Without funding, the roadmap is a wish list; without governance, initiatives drift.

Detection and response roadmaps should be part of the overall security roadmap described in the *Security Architecture Handbook*, not a separate programme, so that they compete fairly for funding and are reported to the same forums. Progress is judged by outcome measures: as the security roadmap’s failure scenario showed, an initiative whose milestones are all green while its key measure worsens is not succeeding.

<a id="sec_23_1_5"></a>

### 23.1.5 Reviewing and Adapting

**Definition.** Reviewing and adapting is the periodic reassessment of the roadmap in light of new threats, measures, incidents and business changes.

**Purpose.** It keeps the roadmap relevant.

**What it includes.** Quarterly progress reviews; annual revision; triggers for unscheduled review, such as a major incident, an acquisition or a significant threat change; removal of initiatives that no longer matter; and communication of changes.

**Why it is needed.** A three-year roadmap that is never revised will be wrong by the second year.

Revision should be as disciplined as the original: each change should cite the evidence that prompted it. Removing initiatives is as important as adding them, because a roadmap that only grows becomes undeliverable.

**Example.** The reference retailer’s detection and response roadmap for its third year has nine initiatives in four themes: coverage of the acquired estate, identity containment automation, recovery speed for warehouse systems, and skills and career paths. Each states the scorecard measures it should move, and the roadmap is reviewed quarterly with the security steering forum.

> [!WARNING]
>
> ### Common Pitfall
>
> The vendor-shaped roadmap. The roadmap is built from the products the organization’s vendors are launching: an AI agent this year, an XDR platform next. The threat profile, the scorecard and recurring incident factors play no part. Derive initiatives from evidence of gaps, state the outcome each should achieve, and use vendor capabilities only where they serve those outcomes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the roadmap horizon.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Three years with annual revision and quarterly review | Most organizations | Direction with flexibility |
> | One year | Rapidly changing organization or early programme | Agile; little strategic direction |
> | Five years fixed | Never for detection and response | Appears strategic; obsolete quickly |

<a id="sec-consolidating-platforms"></a>

## 23.2 Consolidating Platforms

Detection and response functions accumulate tools: SIEM, data lake, EDR, network detection, user behaviour analytics, SOAR, case management, threat intelligence platforms, deception and more. Consolidation can reduce cost and complexity, but it can also lose coverage, data and hard-won detection content. This section describes tool sprawl, consolidation options, migrating detection content, data portability and open schemas, and exit planning. <a href="#fig-23-2">Figure 23.2</a> illustrates consolidating platforms while keeping detection content and data portable.



<a id="fig-23-2"></a>

![Consolidating platforms while keeping detection content and data portable](../../assets/diagrams/rendered/ch23-platforms.png)

*Figure 23.2: Consolidating platforms while keeping detection content and data portable*



<a id="sec_23_2_1"></a>

### 23.2.1 Tool Sprawl

**Definition.** Tool sprawl is the accumulation of overlapping security tools, each with its own console, data, integrations and cost.

**Purpose.** Recognizing it is the first step to rationalizing.

**What it includes.** Tools bought for specific problems and never retired; overlapping capabilities, such as behaviour analytics in several products; duplicated data collection; integrations that break; licences for unused features; and analysts switching between many consoles.

**Why it is needed.** Each tool costs money and attention. Too many dilute expertise and slow investigation.

An inventory of tools with their cost, the capabilities actually used, the data they collect and the detections they produce reveals the overlaps. The security programme’s consolidation from 27 to 16 tools over three years, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example), included detection and response tools; within the detection and response function, the retailer reduced its tools from 11 to 7.

<a id="sec_23_2_2"></a>

### 23.2.2 Consolidation Options

**Definition.** Consolidation options are the architectural patterns for reducing the number of detection and response platforms.

**Purpose.** They frame the choice of target architecture.

**What it includes.** An extended detection and response (XDR) platform from one vendor covering endpoint, identity, email and cloud; a SIEM with a data lake as the central analytics layer, with best-of-breed sensors; a security data lake with federated search and detection; and hybrid combinations.

**Why it is needed.** The target architecture determines which tools can be retired and which must remain.

Each pattern has trade-offs. A single-vendor platform simplifies integration and operations but deepens dependency and may be weaker in some domains. A SIEM and data lake with chosen sensors keeps flexibility but needs more integration work. The telemetry architecture described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> — tiers, open schemas, federated search — supports any of these, and makes later changes easier.

Whatever the pattern, the choice should be made on evidence from the organization’s own estate and threats rather than on market positioning. A useful test is to take the threat profile and ask, for each technique, which telemetry and detection each candidate architecture would provide and at what cost. Purple team results, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, show where the current platforms are weak and which gaps a change would close. Contract renewal dates set the practical timetable.

<a id="sec_23_2_3"></a>

### 23.2.3 Migrating Detection Content

**Definition.** Migrating detection content is the transfer of detections, playbooks, enrichments and tests from one platform to another without losing coverage.

**Purpose.** It preserves the detection engineering investment through platform change.

**What it includes.** Detections stored as code in a vendor-neutral format such as <span data-source="sigma-specification-2">Sigma</span> where possible, with native translations; playbooks in exportable formats such as <span data-source="cacao-2-0">CACAO</span>, described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>; automated tests that can run against the new platform; a coverage comparison before and after; and parallel running.

**Why it is needed.** Detection content is the result of years of work. Platforms that hold it in proprietary formats make it expensive to leave, and migrations that lose it lose coverage.

The retailer’s choice in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> to write detections in Sigma where possible, with native rules where needed, and to keep them in a repository with tests, was partly a consolidation decision: it makes a future SIEM change a translation and test exercise rather than a rewrite. Parallel running, with both platforms receiving the same data and alerts compared, catches detections that behave differently after translation.

<a id="sec_23_2_4"></a>

### 23.2.4 Data Portability and Open Schemas

**Definition.** Data portability is the ability to move security telemetry and case data between platforms; open schemas are vendor-neutral data models, such as the <span data-source="ocsf">Open Cybersecurity Schema Framework</span> (OCSF), that make this easier.

**Purpose.** They prevent data from being locked into a platform and allow tools to share data.

**What it includes.** Telemetry normalized to an open schema in the data lake; storage in open formats in the organization’s own accounts; case and evidence data exportable with history; and contractual rights to data at exit.

**Why it is needed.** Historical data is needed for investigations and hunting long after it was collected, as the long dwell times in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> showed. Data held only in a provider’s platform may be lost when the provider changes.

The retailer’s data lake, described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, holds 13 months of telemetry in OCSF in its own cloud account, which means that its SIEM, its hunting tools and any future platform can use the same data. The failure scenario in this chapter’s worked example shows what happens when data stays only with a provider.

<a id="sec_23_2_5"></a>

### 23.2.5 Exit Planning

**Definition.** Exit planning is the preparation for leaving a platform or provider: contractual terms, data export, content migration and transition.

**Purpose.** It keeps the organization free to change and protects data and content at the end of a relationship.

**What it includes.** Contract clauses on data ownership, export formats, retention after exit and assistance with transition; documented exports tested before they are needed; ownership of detection content and playbooks developed by providers; overlap periods; and knowledge transfer.

**Why it is needed.** Leaving without a plan loses data, content and knowledge, and creates coverage gaps.

Exit terms are easiest to negotiate before signing. Contracts with managed service providers should state that detection content developed for the organization belongs to it, that telemetry is exported in a usable format at exit, and that no data is deleted until the organization confirms receipt. Testing an export once a year confirms the terms work in practice.

**Example.** The reference retailer reduced its detection and response tools from 11 to 7 over three years by retiring a standalone behaviour analytics product whose functions were covered by the SIEM and identity platform, merging two case tracking tools into the SOAR platform’s case management, and dropping a threat intelligence platform in favour of the SIEM’s intelligence features and the sector community’s feeds. Each retirement was preceded by a coverage comparison and a data export.

> [!WARNING]
>
> ### Common Pitfall
>
> Consolidation that loses coverage. A tool is retired to save licence costs, and its detections are assumed to be covered by the replacement. Months later, a purple team finds that a whole class of techniques is no longer detected. Compare coverage before and after, run in parallel, and keep detection content as code with tests that run on the new platform.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the target detection platform architecture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SIEM plus data lake with chosen sensors | Diverse estate; strong engineering | Flexible and portable; more integration work |
> | Single-vendor XDR platform | Estate mostly on one vendor’s stack; small team | Simple operations; vendor dependency |
> | Security data lake with federated detection | Very large data volumes; advanced engineering | Low storage cost and openness; maturing tooling |

<a id="sec-skills-careers"></a>

## 23.3 Skills and Careers

Detection and response depends on people: analysts, detection engineers, hunters, incident responders, forensic examiners, automation engineers. Their skills take years to develop and are in demand everywhere. Developing, retaining and renewing them is as important as any technology choice. This section describes skills frameworks, roles and career paths, training and practice, retention and wellbeing, and hiring pipelines. <a href="#fig-23-3">Figure 23.3</a> shows hiring pipelines and career paths in detection and response.



<a id="fig-23-3"></a>

![Hiring pipelines and career paths in detection and response](../../assets/diagrams/rendered/ch23-career-paths.png)

*Figure 23.3: Hiring pipelines and career paths in detection and response*



<a id="sec_23_3_1"></a>

### 23.3.1 Skills Frameworks

**Definition.** Skills frameworks are structured descriptions of cybersecurity work roles, tasks, knowledge and skills, such as the NICE Framework in <span data-source="nist-sp-800-181r1">NIST SP 800-181</span> Revision 1 and the <span data-source="enisa-ecsf">European Cybersecurity Skills Framework</span> published by ENISA.

**Purpose.** They provide a common language for roles, hiring, training and career development.

**What it includes.** Work roles such as incident responder, cyber threat intelligence specialist and digital forensics investigator; tasks, knowledge and skills for each; and mappings to training and certifications.

**Why it is needed.** Without a shared language, job descriptions, training plans and career paths are inconsistent, and skills gaps are hard to identify.

The European Cybersecurity Skills Framework describes twelve role profiles, including the cyber incident responder and the cyber threat intelligence specialist, which suit European organizations. The NICE Framework’s task, knowledge and skill statements are more granular and useful for detailed training plans. Mapping the team’s roles to one of these frameworks makes skills gaps visible and supports hiring.

<a id="sec_23_3_2"></a>

### 23.3.2 Roles and Career Paths

**Definition.** Roles and career paths describe the positions in detection and response and the routes between them.

**Purpose.** They show people how they can grow, which helps retention and capability.

**What it includes.** Entry roles such as analyst; specialist roles such as detection engineer, threat hunter, incident responder, forensic examiner, intelligence analyst and automation engineer; leadership roles such as incident commander and team lead; technical and management tracks; and routes to and from other teams such as engineering, reliability and architecture.

Roles in detection and response form paths from entry to leadership, as the table summarizes.

<a id="tbl-23-2"></a>



Table 23.2: Detection and response roles and career paths

| Stage | Roles | Main focus |
|:---|:---|:---|
| Entry | Analyst | Triage and investigation |
| Specialist | Detection engineer, threat hunter, incident responder, forensic examiner, intelligence analyst, automation engineer | Depth in one discipline |
| Leadership | Incident commander, team lead | Coordination and people |
| Moves | To and from engineering, reliability and architecture | Broader context for both sides |



**Why it is needed.** Analysts who see no path beyond triage leave. Clear paths retain them and build specialist capability internally.

The retailer’s operating model in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> gave analysts 25 percent of their time for engineering work and created paths into detection engineering, hunting and incident command. Rotation, such as the weekly rotating analyst in the hunting programme described in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, gives analysts experience of specialist roles before they commit to them.

<a id="sec_23_3_3"></a>

### 23.3.3 Training and Practice

**Definition.** Training and practice are the activities through which people build and maintain skills: courses, certifications, labs, exercises and mentoring.

**Purpose.** They keep skills current and build confidence for real incidents.

**What it includes.** Individual training plans linked to the skills framework; hands-on labs and capture-the-flag exercises; participation in purple team weeks and tabletops, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>; shadowing of incidents; mentoring; certifications where they add value; and time protected for learning.

**Why it is needed.** Techniques and tools change constantly. Skills not practised decay, especially for rare tasks such as forensics or crisis command.

Practice matters more than certification. The incident commanders described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> completed a two-day course and shadowed two real incidents before joining the rota; the exercise programme gives everyone regular practice. A training budget per person, protected time and a lab environment where people can try techniques safely are the practical foundations.

<a id="sec_23_3_4"></a>

### 23.3.4 Retention and Wellbeing

**Definition.** Retention and wellbeing are the conditions that keep people in the team and healthy: workload, on-call burden, recognition, growth and support after stressful incidents.

**Purpose.** They protect the team’s capability and the people in it.

**What it includes.** Manageable alert volumes; sustainable on-call rotas; reduction of repetitive work through automation; recognition of good work; career growth; support after major incidents; flexible working; and monitoring of attrition and engagement.

**Why it is needed.** Burnout is common in security operations. Losing experienced people costs far more than retaining them.

The improvements described throughout this book have retention benefits: reducing alerts from 4,200 to 900 a day, automating phishing analysis, sharing the on-call rota among six incident commanders at one week in six, and ending night shifts for internal analysts by using the MDR provider. Wellbeing after major incidents, described in <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a>, is part of the same picture.

On-call deserves particular attention because its burden is unevenly felt. Measures such as pages per on-call week, night pages and the share of pages that needed action, tracked as the retailer tracks escalation quality in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, show whether the rota is sustainable. Pages that did not need action are toil to be removed through tuning or automation, and compensation and time off after heavy weeks show that the organization values the burden people carry.

<a id="sec_23_3_5"></a>

### 23.3.5 Hiring Pipelines

**Definition.** Hiring pipelines are the routes through which new people enter the detection and response team.

**Purpose.** They ensure a steady supply of talent in a tight market.

**What it includes.** Apprenticeships and graduate programmes; internal transfers from IT operations, engineering and the service desk; partnerships with universities; inclusive job descriptions and hiring practices; and onboarding programmes.

**Why it is needed.** Experienced hires are scarce and expensive. Organizations that grow their own talent are less exposed to the market.

Internal transfers bring valuable knowledge of the organization’s systems: the retailer’s detection engineering team included two transfers from IT operations, and its telemetry platform team came from IT. Job descriptions that list every possible certification deter capable candidates; describing the work and the support offered attracts a broader pool.

**Example.** The reference retailer mapped its roles to the <span data-source="enisa-ecsf">European Cybersecurity Skills Framework</span>, created technical and management tracks to principal level, and started an apprenticeship programme with two places a year. Each person has a training budget and two days a month for learning or lab work, and analyst attrition stayed at one of fourteen in the second year.

> [!WARNING]
>
> ### Common Pitfall
>
> The triage treadmill. Analysts spend all their time triaging alerts, with no engineering work, no rotation and no path upward. The best leave within two years, taking their knowledge with them, and the team is always junior. Give analysts time for engineering and specialist work, clear paths and sustainable workloads.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to grow detection and response skills.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Grow internally through apprenticeships, transfers and rotation | Long-term capability matters | Loyal, knowledgeable team; slower to build |
> | Hire experienced specialists | Urgent gaps in rare skills | Fast capability; expensive and harder to retain |
> | Rely on providers for specialist skills | Rare tasks such as deep forensics | Access on demand; little internal depth |

<a id="sec-security-reliability"></a>

## 23.4 Joining Security and Reliability Operations

Security operations and site reliability engineering both run production incidents, watch telemetry, manage on-call rotas and learn from failures. In many organizations they work separately, with different tools, severity scales and bridges. Joining them where it helps improves both. This section describes shared incident management, shared telemetry, joint on-call and bridges, reliability practices in security operations, and the boundaries that remain. <a href="#fig-23-4">Figure 23.4</a> shows what security and reliability operations share and what stays separate.



<a id="fig-23-4"></a>

![What security and reliability operations share and what stays separate](../../assets/diagrams/rendered/ch23-sre.png)

*Figure 23.4: What security and reliability operations share and what stays separate*



<a id="sec_23_4_1"></a>

### 23.4.1 Shared Incident Management

**Definition.** Shared incident management is the use of one incident process, severity scale and set of roles for security and reliability incidents.

**Purpose.** It avoids confusion when incidents have both security and reliability aspects, which many do.

**What it includes.** One severity scale with attributes for security, such as data exposure and confidentiality, as described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; shared incident commander roles; common case or incident tooling where possible; and one crisis escalation path.

**Why it is needed.** A denial of service attack, a ransomware outage or a faulty security automation is both a security and a reliability incident. Separate processes create duplicated bridges and conflicting decisions.

The retailer’s single severity scale, shared with site reliability engineering, and its incident commander rota, which includes two senior reliability engineers, came from the failure described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>: during a denial of service attack, the reliability and security teams ran separate bridges. Shared incident management resolved that.

Shared incident management also helps with incidents that begin in one domain and turn out to belong to the other. A latency problem that reliability engineers investigate may turn out to be cryptomining on compromised workloads; a security alert may turn out to be a faulty deployment. With one process and one set of roles, the incident simply changes its attributes and brings in the right people, rather than being handed between teams and losing time and context at each hand-over.

<a id="sec_23_4_2"></a>

### 23.4.2 Shared Telemetry

**Definition.** Shared telemetry is the use of a common pipeline and, where appropriate, common stores for observability and security data.

**Purpose.** It reduces duplicated collection and gives both teams a fuller view.

**What it includes.** A shared collection and routing pipeline, as described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>; routing of each source to the stores each team needs; shared service and asset context; and access controls that respect security’s confidentiality needs.

**Why it is needed.** Collecting the same logs twice wastes money; separate pipelines break in different ways.

Many security investigations need reliability data, such as application logs and traces, and many reliability investigations need security data, such as authentication events. A shared pipeline with routing to each team’s stores gives both what they need without duplication. The routing change that broke a DNS detection for three weeks, described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, shows why detections must declare their data sources and routing changes must be checked.

<a id="sec_23_4_3"></a>

### 23.4.3 Joint On-Call and Bridges

**Definition.** Joint on-call and bridges are arrangements in which security and reliability responders are reachable together and work in one incident bridge when needed.

**Purpose.** They speed response to incidents that span both domains.

**What it includes.** Paging that reaches both teams for relevant incident types; one bridge per incident with roles for each discipline; shared communication channels; and joint exercises.

**Why it is needed.** Incidents that span domains are slowed when each team has to find the other.

Joint on-call does not mean one rota for everything; it means that the right people from each team are paged together for incident types that need both, such as attacks on availability or security automation failures. Joint exercises, as <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> described, build the working relationships that make this smooth.

<a id="sec_23_4_4"></a>

### 23.4.4 Reliability Practices in Security Operations

**Definition.** Reliability practices in security operations are site reliability engineering methods adopted by security teams, such as service level objectives, toil reduction, blameless postmortems and error budgets.

**Purpose.** They bring proven operational discipline to security operations.

**What it includes.** Service level objectives for detection and response, such as triage within 15 minutes for critical alerts; measurement and reduction of toil, the repetitive manual work that automation can remove; blameless reviews, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> described; and treating detection pipelines and platforms as production services with their own reliability targets.

**Why it is needed.** Security operations shares many problems with reliability operations — alert fatigue, toil, burnout, incident learning — and reliability engineering has well-tested answers.

Google’s site reliability engineering guidance describes limiting toil to a share of engineers’ time and automating the rest, which maps directly to the retailer’s 25 percent engineering time for analysts and its automation backlog ranked from case data. Treating the telemetry pipeline and detection platform as production services with service level objectives, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described for “parsed, searchable, validated”, applies reliability thinking to security infrastructure.

<a id="sec_23_4_5"></a>

### 23.4.5 Boundaries That Remain

**Definition.** The boundaries that remain are the areas where security operations must stay separate from reliability operations.

**Purpose.** They protect confidentiality, separation of duties and the integrity of investigations.

**What it includes.** Restricted access to investigations involving insiders or ongoing adversaries; separation of duties for actions that security monitors, such as privileged access by reliability engineers; confidential handling of unremediated weaknesses; and security’s independent view of the systems reliability engineers run.

**Why it is needed.** Reliability engineers hold privileged access that security must monitor. Full merging would leave nobody watching the watchers.

An adversary who compromises a reliability engineer’s account, as in the click and collect incident in <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a>, operates with that engineer’s permissions; security monitoring must see this even though the reliability team is a close partner. Insider investigations, described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>, must not be visible to the people they concern. These boundaries are compatible with shared processes and tools when access controls are designed for them.

**Example.** The reference retailer’s security and reliability teams share the severity scale, the incident commander rota, the telemetry pipeline and the monthly incident review session, and page each other automatically for denial of service, security automation failures and incidents affecting checkout availability. Investigations involving privileged engineers or insiders are restricted to the security team.

> [!WARNING]
>
> ### Common Pitfall
>
> Two bridges, one incident. During an attack that degrades service, the reliability team runs a bridge focused on restoring performance while the security team runs another focused on the attacker. Each takes actions that undo the other’s work. Share the severity scale, incident roles and bridge for incidents that span both domains.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how closely to join security and reliability operations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared processes, scale, pipeline and reviews; separate teams | Most organizations with both functions | Better coordination with preserved boundaries |
> | Single merged operations team | Small organizations with few specialists | Efficient; boundaries harder to keep |
> | Fully separate functions | Strict regulatory separation requirements | Clear boundaries; duplicated effort and slower joint incidents |

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

The field of detection and response continues to change. Some changes are already under way and will shape the next few years. This section describes five: agentic AI in operations, open standards and data portability, identity-first and SaaS-heavy estates, exposure management, and regulation-driven resilience.

<a id="sec_23_5_1"></a>

### 23.5.1 Agentic AI in Operations

**Definition.** Agentic AI in operations is the use of AI agents that investigate, enrich and in some cases act within detection and response workflows.

**Purpose.** It promises to absorb routine investigation and let people focus on judgement.

**What it includes.** Investigation agents that gather evidence and propose conclusions; agents that draft detections and tests; agents that run playbooks; and the evaluation, permission and oversight practices described in Chapters <a href="ch13-automation-orchestration.md#sec-automation-orchestration">13</a> and 21.

**Why it is needed.** Alert volumes and attack speeds continue to grow faster than teams can. Agents may help close the gap.

The evidence so far, including the retailer’s pilot in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>, suggests that agents can match analysts on many routine alerts but make errors that matter, such as false clearances. The likely path is gradual: agents handling more enrichment and evidence collection, recommending conclusions with citations, and taking low-impact actions with safeguards, while people remain accountable. Organizations that build evaluation sets from their own cases now will be able to adopt agents safely as they improve.

<a id="sec_23_5_2"></a>

### 23.5.2 Open Standards and Data Portability

**Definition.** Open standards and data portability are the growing use of vendor-neutral formats for telemetry, detections and playbooks, such as <span data-source="ocsf">OCSF</span>, <span data-source="sigma-specification-2">Sigma</span> and <span data-source="cacao-2-0">CACAO</span>.

**Purpose.** They reduce lock-in and make tools interoperable.

**What it includes.** Telemetry normalized to open schemas; detections written in portable formats; playbooks in open specifications; and security data stored in the organization’s own accounts in open formats.

**Why it is needed.** Proprietary formats tie organizations to vendors and make change expensive.

Adoption of open schemas by major vendors has grown, and security data lakes in organizations’ own cloud accounts have become common. Organizations that adopt these standards gain freedom to change platforms and to use several tools on the same data, as the retailer’s data lake allows.

<a id="sec_23_5_3"></a>

### 23.5.3 Identity-First and SaaS-Heavy Estates

**Definition.** Identity-first and SaaS-heavy estates are environments in which most business activity happens in software-as-a-service applications accessed through a central identity provider, with few traditional endpoints or networks under the organization’s control.

**Purpose.** Understanding the trend helps detection shift its centre of gravity.

**What it includes.** Identity provider and SaaS audit logs as primary telemetry; detection of session theft, token abuse and consent abuse; SaaS configuration monitoring; and response through identity controls rather than network or host isolation.

**Why it is needed.** As more activity moves to SaaS, endpoint and network telemetry see less of what matters, and identity becomes the main control and detection plane.

The identity threat detection described in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> and the SaaS detection described in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> will grow in importance. Response playbooks will rely more on per-application session revocation and conditional access, and less on host isolation. Licence tiers that include audit logs, as the retailer upgraded for its CRM, become a security requirement.

<a id="sec_23_5_4"></a>

### 23.5.4 Exposure Management

**Definition.** Exposure management is the continuous discovery, prioritization and reduction of the ways an adversary could reach important assets, combining vulnerability, configuration, identity and attack path information.

**Purpose.** It connects detection and response with prevention, by focusing both on the paths adversaries are most likely to use.

**What it includes.** Attack path analysis across identity, cloud and network; prioritization of exposures by reachability and asset value; validation through simulation and exercises; and feedback from detection and incidents into prioritization.

**Why it is needed.** Detection and prevention work best when both focus on the same likely attack paths.

Attack paths found by exposure analysis are natural priorities for detection: where a path cannot be closed quickly, it should be monitored. Conversely, incidents and exercises reveal paths that exposure analysis missed. The domain administrator path measures among the board’s key risk indicators, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-entitlements), show how exposure management reaches executive reporting.

<a id="sec_23_5_5"></a>

### 23.5.5 Regulation-Driven Resilience

**Definition.** Regulation-driven resilience is the growing body of law requiring organizations to detect, respond to, report and recover from incidents, and to demonstrate that they can.

**Purpose.** Understanding it helps organizations plan capability that meets obligations without becoming a compliance exercise.

**What it includes.** <span data-source="eu-directive-2022-2555">NIS2</span> incident handling and reporting; the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s vulnerability and incident reporting for products; <span data-source="eu-regulation-2022-2554">DORA</span>’s resilience testing for financial entities; the <span data-source="eu-regulation-2024-1689">AI Act</span>’s serious incident reporting; and supervisory expectations for evidence of capability.

**Why it is needed.** Regulation now sets minimum expectations for detection and response and requires evidence, which affects priorities and reporting.

Regulation can be an ally: it gives security leaders a clear case for capability and recovery investment. The risk is a capability built to produce compliance evidence rather than to detect and stop adversaries. The approach of this book — outcomes measured against the threat profile, with evidence generated from real operations — satisfies regulators as a by-product.

**Example.** The reference retailer’s third-year roadmap includes an evaluation of investigation agents on a set of 2,000 labelled past alerts, the extension of its data lake to two more SaaS applications in <span data-source="ocsf">OCSF</span>, and a joint project with the security architecture team to feed attack path analysis into detection priorities.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing every trend. Each year brings a new category of product and a new acronym, and the team adopts them in turn, never finishing the integration of the last. Adopt new approaches when they address a gap in the roadmap and when evaluation on your own data shows they improve outcomes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to adopt emerging approaches.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Evaluate in pilots against roadmap gaps and own data | Default | Adopts what works; slower than early adopters |
> | Early adoption of new platforms | Large teams with capacity to absorb change | Possible advantage; risk of churn |
> | Wait until approaches are mature | Small teams with limited capacity | Low risk; may fall behind |

<a id="sec-evolving-worked-example"></a>

## 23.6 Worked Example — Moving from a Managed SOC to a Hybrid Model

**Context and constraints.** At the baseline described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>, the reference retailer’s detection relied on nine analysts working business hours and a managed security service provider covering nights. The provider sent about 312 email notices a year, of which 41 were high severity, took about nine hours on average from detection to action and did not cover identity or cloud. Its contract was due for renewal in five months and was extended by four to cover the transition. The provider ran its own SIEM, in which it held the retailer’s firewall and proxy logs for 13 months, and its correlation rules were proprietary. The board’s scorecard showed a median time to contain of four days.

**Alternatives considered.** Three operating models were compared.

<a id="tbl-23-3"></a>



Table 23.3: Options considered for the SOC operating model after the contract

| Option | Approach | Main drawback |
|:---|:---|:---|
| Renew with the provider on better terms | Tighter service levels, identity and cloud added | Same structural limits; detection content not owned |
| Fully internal 24/7 operations | Hire about 11 more analysts for shifts | About 0.9 million euros a year more; hard to recruit and retain night staff |
| Hybrid: internal team with MDR for nights | Internal team owns detection, response and platforms; MDR provider covers nights with pre-authorized containment | Two parties to coordinate; dependency on the MDR provider |



**Outcome.** The retailer chose the hybrid model, as <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> described. The transition ran in three phases over nine months. In the first three months, the service catalogue was defined using the FIRST services framework, the team grew from nine to fourteen with the detection engineering and telemetry platform teams, and detections began to be rebuilt as code in the retailer’s own SIEM, because the old provider’s rules could not be exported. In months four to six, the MDR provider was selected and onboarded, with eight weeks of parallel running in which both providers received alerts and their actions were compared. In months seven to nine, the old provider’s contract was exited. Over the following two years, the hybrid model matured: the pre-authorized containment of laptops, employee accounts and gateway blocks was exercised and refined, the internal team took on hunting, intelligence and automation, and the roadmap moved through the improvements described in this book. At the end of the third year, the retailer reviewed the model again and kept it, with MDR contract terms tied to scorecard measures. <a href="#fig-23-5">Figure 23.5</a> shows the transition from a managed SOC to the hybrid model.



<a id="fig-23-5"></a>

![The transition from a managed SOC to the hybrid model](../../assets/diagrams/rendered/ch23-hybrid.png)

*Figure 23.5: The transition from a managed SOC to the hybrid model*



**Costs and measures.** The MDR service costs about 0.4 million euros a year against the old provider’s 0.15 million, and the five additional staff cost about 0.6 million euros a year; the transition itself took about 60 person-days. Over two years, night containment time fell from about nine hours to about 40 minutes, the share of MDR escalations that were justified reached 78 percent, analyst attrition fell from three of nine to one of fourteen, the share of significant incidents detected internally rose from 2 of 8 to 9 of 11, and coverage of the profiled techniques with validated alerting rose from 9 of 30 emulated at the baseline to 38 of 42.

**Failure scenario.** The old provider’s contract allowed it to delete the retailer’s data 30 days after exit, and nobody had asked for an export of the 13 months of firewall and proxy logs it held. When the web shell on the acquired chain’s old webshop server was found during the hunts described in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, with a dwell time of about seven months, the investigation needed proxy logs from that period to determine what the adversary had downloaded and from where. The logs had been deleted, and the question could not be answered. The retailer now requires, in every security service contract, ownership of data and detection content, export in an open format before any deletion, and confirmation of receipt; telemetry is collected first into its own data lake, so that providers receive copies rather than holding the only one; and exports from current providers are tested once a year.

> [!NOTE]
>
> ### Review Checklist — Evolving the Detection and Response Capability
>
> - □ The roadmap is derived from the threat profile, scorecard trends, maturity gaps, recurring incident factors and business change.
> - □ Each roadmap initiative names the outcome measures it should move, and progress is judged by them.
> - □ The roadmap is reviewed quarterly and revised yearly, with evidence for each change.
> - □ A tool inventory with costs, used capabilities and coverage supports consolidation decisions.
> - □ Detection content and playbooks are kept as code in portable formats with tests.
> - □ Telemetry is held first in the organization’s own accounts in an open schema.
> - □ Contracts with platforms and providers secure data and content ownership and tested exports.
> - □ Roles map to a skills framework, with career paths, training budgets and protected learning time.
> - □ Security and reliability operations share severity, incident roles, telemetry and reviews, with defined boundaries.
> - □ Emerging approaches are adopted through pilots evaluated on the organization’s own data.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- A roadmap sets which initiatives, in which order, will develop the capability over one to three years.
- Detection and response functions accumulate tools, and consolidation should follow a target platform architecture.
- Skills take years to grow, so the function needs a deliberate way to build them.
- Security and reliability operations share much of their work and can share processes, scale and reviews.
- Emerging approaches should be evaluated against roadmap gaps and the organization’s own data.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  What roadmap horizon suits detection and response, and how should it be reviewed (<a href="#sec-dr-roadmaps">Section 23.1</a>)?
2.  What are the trade-offs of SIEM plus data lake, single-vendor XDR and a security data lake with federated detection (<a href="#sec-consolidating-platforms">Section 23.2</a>)?
3.  How should detection and response skills be grown (<a href="#sec-skills-careers">Section 23.3</a>)?
4.  How closely should security and reliability operations be joined (<a href="#sec-security-reliability">Section 23.4</a>)?
5.  In moving from a managed to a hybrid SOC, why were old proxy logs missing when they were needed, and what does it teach about provider exit (<a href="#sec-evolving-worked-example">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Petersen, R., Santos, D., Wetzel, K., Smith, M. and Witte, G. *Workforce Framework for Cybersecurity (NICE Framework)*. NIST SP 800-181 Revision 1, 2020.
- European Union Agency for Cybersecurity. *European Cybersecurity Skills Framework (ECSF)*. ENISA,
  2022. 
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- van Os, R. *SOC-CMM: Security Operations Center Capability Maturity Model*. Current version.
- Open Cybersecurity Schema Framework project. *OCSF Schema*. Current version.

<!-- /library -->

---

← [22. Measuring Detection and Response](ch22-measuring-detection-response.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
