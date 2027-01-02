← [1. Detection and Response Foundations](ch01-detection-and-response-foundations.md) · [Contents](../../README.md) · [3. Cyber Threat Intelligence](ch03-cyber-threat-intelligence.md) →

<a id="sec-soc-operating-model"></a>

# 2. The Security Operations Operating Model

A detection and response capability is delivered by people organized in a particular way: which services they offer, which they buy, how teams are shaped, how shifts are covered and how the work is governed. That arrangement is the security operations operating model. Tools and telemetry matter, but the same platform produces very different results in the hands of an overloaded tiered queue and in the hands of a team that engineers its own detections and owns its outcomes. This chapter describes the services a security operations function provides, the choice between building, buying and combining them, the move from tiered analyst queues to engineering-led teams, the staffing and shift patterns that keep people effective, and the governance and service levels that hold the arrangement together. It extends the incident response roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3) and the team structures in [Section 20.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-team-structures), applying them to the particular demands of security operations.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A security operations centre (SOC) is being created, reorganized or partly outsourced.
> - The organization needs round-the-clock coverage and must decide whether to build it, buy it or combine both.
> - Analysts spend most of their time closing alerts and little improving detections or responding to real incidents.
> - A managed security provider is in place, but nobody can say what it delivers or how well.
> - Attrition and fatigue in the security operations team are rising.

> [!TIP]
>
> ### Key Takeaway
>
> Design security operations as a set of named services with owners, source each service deliberately, organize teams around detection engineering, response and platform rather than escalation tiers, staff shifts for sustainability, and govern internal teams and providers with the same small set of service levels and outcome measures.

<a id="sec-soc-functions-services"></a>

## 2.1 Functions and Services

Before deciding who does the work, an organization needs to know what the work is. Security operations is not a single activity but a portfolio of services, from monitoring events and handling incidents to sharing intelligence and training others. This section describes how to define that portfolio, using the <span data-source="first-csirt-services-framework">FIRST CSIRT Services Framework</span> as a reference, and how to decide which services matter most. <a href="#fig-2-1">Figure 2.1</a> shows the security operations service catalogue grouped by service area.



<a id="fig-2-1"></a>

![The security operations service catalogue grouped by service area](../../assets/diagrams/rendered/ch02-services.png)

*Figure 2.1: The security operations service catalogue grouped by service area*



<a id="sec_2_1_1"></a>

### 2.1.1 Security Operations Functions

**Definition.** A security operations function is a coherent area of work within detection and response, such as monitoring, incident handling, threat intelligence, detection engineering or vulnerability coordination.

**Purpose.** Naming the functions makes the scope of security operations explicit and shows where responsibilities sit today.

**What it includes.** Event monitoring and triage; incident management and coordination; digital forensics; threat intelligence; detection engineering and content management; threat hunting; telemetry and platform engineering; vulnerability coordination with IT and product teams; and awareness and knowledge transfer to the rest of the organization.

**Why it is needed.** Without an explicit list, some functions are assumed to exist because a tool has been bought, and others are left to whoever happens to notice the gap during an incident.

The functions do not need to map one to one onto teams. A small organization may have one person covering threat intelligence and hunting, while a large one has dedicated teams for each. What matters is that every function has an owner and a stated level of capability, so that a gap is a known decision rather than a surprise. The functions also cross organizational boundaries: incident management involves legal, communications and business owners, and telemetry depends on platform and application teams who own the systems that produce logs.

<a id="sec_2_1_2"></a>

### 2.1.2 The FIRST CSIRT Services Framework

**Definition.** The <span data-source="first-csirt-services-framework">FIRST CSIRT Services Framework</span> is a reference model, published by the Forum of Incident Response and Security Teams, that describes the services a computer security incident response team may provide, grouped into service areas.

**Purpose.** The framework gives a common vocabulary for describing, comparing and contracting security operations services.

**What it includes.** Five service areas in version 2.1: information security event management, information security incident management, vulnerability management, situational awareness, and knowledge transfer. Each area contains services, and each service contains functions with defined purposes and outcomes.

**Why it is needed.** Organizations and providers use the same words, such as monitoring, response or threat intelligence, to mean very different things. A reference model makes a scope comparable across teams, providers and time.

The framework is descriptive, not prescriptive: it lists what a team could offer, not what every team must offer. Its value lies in forcing a deliberate choice for each service. Used with a maturity model such as <span data-source="soc-cmm">SOC-CMM</span>, which assesses the business, people, process, technology and service dimensions of a security operations centre, it supports both scoping and improvement. National guidance, such as ENISA’s material on setting up CSIRT and SOC capabilities, uses compatible categories.

<a id="sec_2_1_3"></a>

### 2.1.3 The Service Catalogue

**Definition.** A security operations service catalogue is a published list of the services the function provides, with their scope, customers, hours, service levels and owners.

**Purpose.** The catalogue sets expectations for the rest of the organization and becomes the basis for staffing, sourcing and measurement.

**What it includes.** For each service: a description in the customers’ terms; who may request it and how; hours of availability; service levels; the internal owner; the provider where the service is bought; dependencies on other teams; and the measures that show whether it works.

**Why it is needed.** Without a catalogue, every request is negotiated afresh, providers are measured against vague expectations and the function cannot explain what an increase or cut in budget would change.

A catalogue should be short enough to read. Twenty to thirty services is typical for a mid-sized organization; more suggests that functions are being listed as services. The catalogue is also a communication tool: application teams learn that they can request detection content for a new service, legal learns how to request a forensic preservation, and the board learns what round-the-clock coverage actually covers.

<a id="sec_2_1_4"></a>

### 2.1.4 Customers and Constituency

**Definition.** The constituency of a security operations function is the set of organizations, business units, systems and people it serves and for which it has authority to act.

**Purpose.** Defining the constituency clarifies where the function may collect telemetry, investigate and take containment actions.

**What it includes.** Business units and subsidiaries in scope; recently acquired companies and their integration status; cloud tenants, SaaS services and operational technology such as store equipment; suppliers with privileged access; customers where the organization offers products with digital elements; and explicit exclusions.

**Why it is needed.** Incidents often begin at the edges of the constituency: an acquired company’s network, a supplier’s remote access or a SaaS tenant created outside central IT. Ambiguity about authority delays response at the worst moment.

Constituency also determines the authority model. A function may have authority to isolate endpoints in the core organization but only to advise an acquired subsidiary that runs its own IT. Writing this down, and having it approved by leadership, prevents hours of negotiation during an incident. Product security incidents, handled by a product security incident response team as described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services), need an agreed interface rather than an overlapping constituency.

<a id="sec_2_1_5"></a>

### 2.1.5 Prioritizing Services

**Definition.** Service prioritization is the choice of which services to offer, at which level of capability, based on risk, regulation and available resources.

**Purpose.** Prioritization focuses limited people and budget on the services that reduce the most risk for the organization.

**What it includes.** The priority risk scenarios from <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>; regulatory obligations such as incident notification; impact tolerances of important business services; the current capability of each service; dependencies between services; and an explicit list of services not offered or offered only on a best-effort basis.

**Why it is needed.** A function that tries to offer every service at full strength offers none of them well. Explicit choices allow leadership to accept or fund the gaps.

The dependencies matter more than the individual services. Incident management depends on event management to find incidents and on forensics to understand them; threat hunting depends on telemetry and on detection engineering to turn findings into rules. A sensible order starts with the services that make others possible: telemetry, monitoring and incident coordination, then detection engineering, then hunting and advanced forensics.

**Example.** The reference retailer’s baseline in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> had found that nobody could say what its security operations team was responsible for. Using the FIRST framework, the team listed 23 candidate services. It decided to offer 14 itself, including incident coordination, detection engineering, threat intelligence and vulnerability coordination; to buy 5 from partners, including overnight monitoring, advanced forensics and malware analysis; and not to offer 4, including deep operational technology monitoring in stores, which was recorded as a risk accepted by the CISO for 12 months. The catalogue was published on the internal portal with request routes for application teams.

> [!WARNING]
>
> ### Common Pitfall
>
> The tool as the service. A function lists its platforms, such as a SIEM, an endpoint tool and a ticketing system, and assumes the corresponding services exist. Nobody owns the detection content, the escalation route or the outcome. List services in the customers’ terms with an owner and a measure for each, and treat tools as means, not as services.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the scope of the security operations service catalogue.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Narrow: monitoring and incident handling | Small team; first year; little telemetry | Clear focus; gaps in intelligence, hunting and engineering must be accepted |
> | Balanced: core services plus engineering | Mid-sized organization with priority scenarios | Detections improve over time; needs engineering skills |
> | Broad: full framework coverage | Large or regulated organization; mature platform | Comprehensive; high cost and coordination overhead |

<a id="sec-soc-sourcing"></a>

## 2.2 Sourcing: In-House, Hybrid and Managed

Few organizations can build every security operations service themselves, and fewer should. The sourcing decision determines which services are run by internal staff, which are bought from providers and how the two work together. This section compares the options, explains what managed detection and response really provides and describes the contractual and technical conditions that make a provider effective. <a href="#fig-2-2">Figure 2.2</a> shows sourcing options: in-house, hybrid and managed.



<a id="fig-2-2"></a>

![Sourcing options: in-house, hybrid and managed](../../assets/diagrams/rendered/ch02-sourcing.png)

*Figure 2.2: Sourcing options: in-house, hybrid and managed*



<a id="sec_2_2_1"></a>

### 2.2.1 In-House Security Operations

**Definition.** In-house security operations means that the organization’s own staff run the security operations services, using platforms the organization controls.

**Purpose.** An in-house model maximizes context, control and the ability to act directly on the organization’s systems.

**What it includes.** Internal analysts, engineers and responders; platforms licensed and operated by the organization; direct access to system owners; internal on-call; and full ownership of detection content and case records.

**Why it is needed.** Some services depend so much on business context, such as fraud patterns, store operations or insider risk, that an external party cannot deliver them well. Some regulators and customers also expect specific capabilities to be held internally.

The main limits of in-house operation are scale and hours. A round-the-clock in-house function needs enough people to cover nights, weekends, holidays, training and attrition, which is expensive for organizations whose overnight alert volume is low. Specialized skills, such as malware reverse engineering or large-scale forensics, are needed rarely but urgently, and are hard to keep sharp internally. In-house teams also risk insularity: they see only their own incidents and may not notice techniques that providers see across many customers.

<a id="sec_2_2_2"></a>

### 2.2.2 Managed Security Services

**Definition.** Managed security services are security operations services delivered by an external provider, typically a managed security service provider (MSSP) that monitors the customer’s tools and forwards alerts.

**Purpose.** Managed services provide coverage and skills that the organization cannot staff economically.

**What it includes.** Monitoring of the customer’s security platforms; alert triage and notification; device management such as firewall and endpoint policy; reporting; and sometimes vulnerability scanning and compliance services.

**Why it is needed.** Round-the-clock monitoring, in particular, is cheaper when shared across many customers.

The classic weakness of managed security services is the forwarding model: the provider triages an alert and sends a notification, and the customer still has to investigate and respond. If the customer’s team is not available at night, a notification at 2 a.m. waits until morning. Providers that see only alerts, not raw telemetry, also struggle to investigate, and providers that do not understand the business escalate too much or too little. These weaknesses are not inherent but depend on the contract and the integration.

<a id="sec_2_2_3"></a>

### 2.2.3 Managed Detection and Response

**Definition.** Managed detection and response (MDR) is a managed service in which the provider not only detects and triages threats but also investigates them and takes agreed response actions on the customer’s systems.

**Purpose.** MDR closes the gap between notification and action that the forwarding model leaves open.

**What it includes.** Provider-operated or customer-operated detection platforms with access to raw telemetry; investigation by the provider’s analysts; pre-authorized response actions such as isolating an endpoint, disabling an account or blocking an indicator; escalation to the customer for decisions beyond the authorized actions; and threat hunting across the provider’s customer base.

Managed security services and managed detection and response differ in depth of analysis and in authority to act, as the table compares.

<a id="tbl-2-1"></a>



Table 2.1: Managed security services and managed detection and response compared

| Aspect | Managed security services | Managed detection and response |
|:---|:---|:---|
| Telemetry | Alerts from the customer’s platforms | Raw telemetry on a detection platform |
| Analysis | Alert triage and notification | Investigation by the provider’s analysts |
| Response | Notification to the customer | Pre-authorized actions, such as isolating an endpoint |
| Hunting | Rarely included | Across the provider’s customer base |
| Other services | Device management, reporting, sometimes scanning | Escalation for decisions beyond authorized actions |



**Why it is needed.** Attackers often act in the hours when internal teams are absent. Pre-authorized containment shortens time to contain for the most common intrusion paths.

The decisive question with MDR is the scope of pre-authorized actions. Isolating a laptop is usually acceptable; isolating a store server stops sales; disabling a service account can stop a warehouse. The customer must define which actions the provider may take on which assets without asking, which need a call to the internal on-call, and which are never taken by the provider. This is a business decision that relies on impact tolerances, not a technical setting.

<a id="sec_2_2_4"></a>

### 2.2.4 Hybrid Models

**Definition.** A hybrid security operations model combines internal teams and one or more providers, with a deliberate division of services, hours or both.

**Purpose.** Hybrid models combine the context and control of internal teams with the coverage and specialized skills of providers.

**What it includes.** A division of services, for example internal detection engineering and incident command with provider monitoring and forensics; a division of hours, for example internal day coverage with provider nights and weekends; shared or federated platforms; a joint escalation model; and joint exercises.

**Why it is needed.** Most mid-sized organizations need round-the-clock coverage but have the business context and enough volume to justify an internal core.

A hybrid model succeeds or fails at its seams. Handovers between provider and internal teams, escalations at night and the ownership of detection content are where things go wrong. The model should therefore be designed as one service with two delivery parties, not as two services. Both parties should see the same cases, use the same severity scale and take part in the same exercises. Internal teams should own detection content for business-specific scenarios, while the provider contributes generic detections and threat intelligence from its customer base.

<a id="sec_2_2_5"></a>

### 2.2.5 Contracts, Data and Exit

**Definition.** The contractual and data arrangements of a sourced service are the terms that define what the provider delivers, what data it receives, how it is measured and how the customer can leave.

**Purpose.** These arrangements turn a provider’s marketing into enforceable commitments and protect the organization if the relationship ends.

**What it includes.** The service scope mapped to the catalogue; service levels for detection, triage, escalation and containment; pre-authorized actions; data residency, retention and access by provider staff; the ownership of detection content and case records; the provider’s own security and its incident notification obligations; audit rights; regulatory obligations such as those under the <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span> for financial entities or <span data-source="eu-directive-2022-2555">NIS2</span> for essential and important entities; and exit terms including data return.

**Why it is needed.** A security provider is itself a privileged supplier with access to sensitive telemetry and, under MDR, the ability to act on systems. Its compromise or failure is a risk the organization must manage.

Exit terms deserve particular attention. If detection rules, case history and playbooks belong to the provider, leaving means starting again. A customer-owned platform with provider access, or a contractual right to export content and records in usable formats, keeps options open. The provider’s access should follow the privileged access practices of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-privileged-access): named accounts, strong authentication, least privilege, logging and periodic review.

**Example.** The reference retailer’s managed provider had monitored firewall and proxy logs at night since before the baseline. Its contract defined service levels only for notification, not for investigation or containment, and notifications went by email. Over the previous year, the provider had sent 312 overnight notifications, of which 41 were rated high; the median time from notification to action by the internal team was about nine hours, because nobody read the mailbox until the morning. The provider had no access to identity or cloud telemetry and could not investigate beyond the network logs it held.

> [!WARNING]
>
> ### Common Pitfall
>
> Coverage on paper. A contract promises round-the-clock monitoring, and leadership believes the organization is covered at night. In practice the provider sends notifications that nobody acts on until morning. Measure time from detection to containment at night and at weekends separately, and contract for pre-authorized actions and escalation to a person, not to a mailbox.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to source round-the-clock detection and response.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In-house 24x7 | High overnight volume; strong business context needed; budget for 10+ extra staff | Full control and context; highest cost; hard to staff |
> | Hybrid with MDR | Internal core with business context; low to moderate overnight volume | Coverage with containment at night; seams need design and exercises |
> | Fully managed | Small organization; little internal capacity | Fast coverage; limited context; dependency on one provider |

<a id="sec-soc-team-structures"></a>

## 2.3 From Tiers to Engineering-Led Teams

The traditional security operations centre was organized in tiers: tier 1 analysts triaged alerts, tier 2 investigated escalations and tier 3 handled complex incidents and hunting. The model is easy to staff and explain, but it wastes talent and learns slowly. This section describes the weaknesses of tiered queues, the engineering-led alternative and how team design principles from Team Topologies apply to security operations. <a href="#fig-2-3">Figure 2.3</a> shows the path from tiered queues to engineering-led teams.



<a id="fig-2-3"></a>

![From tiered queues to engineering-led teams](../../assets/diagrams/rendered/ch02-teams.png)

*Figure 2.3: From tiered queues to engineering-led teams*



<a id="sec_2_3_1"></a>

### 2.3.1 The Tiered Model and Its Limits

**Definition.** The tiered model organizes security analysts into levels by skill, with alerts flowing from the lowest tier to higher tiers by escalation.

**Purpose.** The model was designed to let junior staff handle high volumes while keeping experts for difficult cases.

**What it includes.** Tier 1 triage of alerts against runbooks; tier 2 investigation of escalated alerts; tier 3 incident handling, forensics and hunting; separate content or engineering roles, often outside the SOC; and metrics based on alert volumes and handling times.

Each tier has its own work and its own limits, as the table summarizes.

<a id="tbl-2-2"></a>



Table 2.2: SOC tiers, their work and their limits

| Tier | Work | Limitation |
|:---|:---|:---|
| Tier 1 | Triage of alerts against runbooks | Repetitive work, high turnover, little context |
| Tier 2 | Investigation of escalated alerts | Hand-offs lose context and add delay |
| Tier 3 | Incident handling, forensics and hunting | Scarce experts pulled into routine escalations |
| Content or engineering roles | Rules and integrations, often outside the SOC | Detections built far from those who handle their alerts |



**Why it is needed.** Understanding the model’s limits explains why many organizations move away from it.

The tiered model has three structural weaknesses. First, the people who see noisy alerts most often, tier 1 analysts, have the least authority to fix them, so false positives persist. Second, knowledge flows upwards but rarely back, so tier 1 work does not improve. Third, the repetitive work causes fatigue and attrition, which removes the people who were about to become experienced. The result is a function measured by how many alerts it closes rather than by how many intrusions it finds.

<a id="sec_2_3_2"></a>

### 2.3.2 Detection as Engineering

**Definition.** Detection as engineering is the practice of treating detections as software, written, tested, reviewed, deployed and maintained by the people who also respond to them.

**Purpose.** The practice creates a feedback loop in which every false positive and every missed intrusion improves the detection content.

**What it includes.** Detections in version control; review and testing before deployment; ownership of each detection by a named team; measures of precision and coverage per detection; and time reserved for improving content rather than only handling alerts.

**Why it is needed.** Analysts who can change the rules that generate their work have both the incentive and the means to reduce noise and close gaps.

<a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> describes the detection engineering lifecycle in detail. For the operating model, the key decision is that the people who triage alerts also own, or work in the same team as those who own, the detections that produce them. This does not mean every analyst must be a programmer. It means that the team includes engineering skills, that improving detections is part of the job and that the team’s measures reward fewer, better alerts.

<a id="sec_2_3_3"></a>

### 2.3.3 Team Topologies for Security Operations

**Definition.** Team Topologies is a model for organizing technology teams into four types — stream-aligned, platform, enabling and complicated-subsystem — with three interaction modes: collaboration, X-as-a-service and facilitating.

**Purpose.** Applying the model to security operations produces teams with clear purposes and limited cognitive load.

**What it includes.** Stream-aligned teams for detection and response operations, aligned to threat areas or business domains; a platform team for telemetry, the SIEM and automation; enabling teams for threat intelligence or detection engineering practice; and complicated-subsystem teams for specialist areas such as forensics or malware analysis.

**Why it is needed.** Security operations teams often accumulate responsibilities until nobody can hold the whole picture. Team types and interaction modes make boundaries and dependencies explicit.

The enterprise team structures in [Section 20.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-team-structures) describe how these team types work at scale. In security operations, a common arrangement is one or more detection and response teams that own detections, triage and first response for their area; a telemetry platform team that offers collection, storage and search as a service; and a small enabling team for intelligence and hunting that coaches the others. Specialist forensics is often bought rather than built, but the interface with the provider is designed as a complicated-subsystem relationship.

<a id="sec_2_3_4"></a>

### 2.3.4 Roles in an Engineering-Led Function

**Definition.** Roles in an engineering-led security operations function are the defined responsibilities, such as analyst, detection engineer, incident commander and platform engineer, that people hold in the teams.

**Purpose.** Clear roles let people grow without moving away from operational work and let the function assign responsibilities in incidents.

**What it includes.** Security analysts who triage, investigate and improve detections; detection engineers who build and test content; incident responders and incident commanders who coordinate significant incidents; telemetry and automation engineers; threat intelligence analysts; threat hunters; and a security operations manager who owns the service catalogue and measures.

**Why it is needed.** Without defined roles, the most capable analyst becomes the default incident commander, hunter and engineer, and leaves when the load becomes unsustainable.

Roles are not titles. One person may be an analyst most of the week and incident commander on rotation. Incident command, in particular, is a role assigned per incident rather than a job, following the practice described in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3). Career paths should allow analysts to develop into engineering, response or intelligence without leaving the function, which supports retention and keeps operational experience in the teams that design detections.

<a id="sec_2_3_5"></a>

### 2.3.5 Interfaces With the Rest of the Organization

**Definition.** The interfaces of security operations are the agreed ways in which it works with IT operations, site reliability engineering, application teams, fraud, legal, communications and business owners.

**Purpose.** Defined interfaces let security operations act quickly without negotiating access and authority during incidents.

**What it includes.** Joint incident declaration with reliability operations, as described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>; request routes for application teams to obtain detection content; escalation routes to fraud and loss prevention teams; legal and privacy contacts for investigations; communications and crisis management; and the product security incident response team for product vulnerabilities.

**Why it is needed.** Incidents cross organizational lines. The interfaces determine whether the first hours are spent responding or finding the right people.

Interfaces should be described in the same terms as the service catalogue: who requests what, through which channel and with what response time. Fraud is a particular case for retailers. Account takeover and refund abuse appear first in fraud systems, and credential stuffing appears first in security telemetry. A shared case model, with joint triage of overlapping signals, avoids each team seeing half of the attack.

**Example.** The reference retailer’s nine analysts had been organized in two tiers, with a separate engineering team in IT maintaining the SIEM. Analysts could not change detection rules; change requests took weeks. The new structure created a detection and response operations team of analysts who own triage and detection tuning, a detection engineering team of four that builds content and coaches the analysts, and a telemetry platform team of three that runs collection and the SIEM as a service. The four engineers were two internal transfers and two new hires; the platform team moved from IT with its existing staff.

> [!WARNING]
>
> ### Common Pitfall
>
> Renaming tiers. The organization renames tier 1 as “analysts” and tier 3 as “engineers” but keeps the same queues, permissions and measures. Nothing changes. Give the people who triage alerts the authority and time to change the detections, and measure teams by precision and coverage rather than by alerts closed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a team structure for security operations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tiered queues | Very high alert volume; mostly junior staff; short term | Easy to staff; slow learning; high attrition |
> | Engineering-led teams by threat area | Mid-sized function with engineering skills | Fast feedback; needs investment in skills and tooling |
> | Federated: central platform, domain teams | Large organization with distinct business domains | Context close to the business; risk of uneven quality |

<a id="sec-soc-staffing"></a>

## 2.4 Staffing, Shifts and Sustainability

Security operations is a continuous service delivered by people who need sleep, training, holidays and interesting work. Many functions fail not because of tools or design but because the people burn out and leave. This section covers how to size the team, choose a shift pattern, organize on-call for responders, build skills and protect the team’s wellbeing. <a href="#fig-2-4">Figure 2.4</a> shows what drives the size and shifts of the security operations team.



<a id="fig-2-4"></a>

![What drives the size and shifts of the security operations team](../../assets/diagrams/rendered/ch02-sizing.png)

*Figure 2.4: What drives the size and shifts of the security operations team*



<a id="sec_2_4_1"></a>

### 2.4.1 Sizing the Team

**Definition.** Team sizing is the estimation of the number of people needed to deliver the service catalogue at the required hours and service levels.

**Purpose.** Realistic sizing prevents chronic overload and gives leadership an honest basis for sourcing decisions.

**What it includes.** Alert and case volumes by hour and severity; the time each case type takes; time for detection engineering, hunting and improvement; incident load; training, holidays and absence; the number of seats needed per shift; and the conversion of seats into full-time equivalents.

**Why it is needed.** Functions sized only for alert handling have no capacity for improvement, and functions sized for business hours cannot absorb a night-time incident.

A useful rule is that one seat staffed every hour of the year needs between five and six full-time equivalents once nights, weekends, holidays, training and absence are counted. A two-person night shift therefore costs ten to twelve people, which is why so many organizations buy night coverage. Sizing should also reserve a fixed share of capacity, often a quarter to a third, for engineering and improvement. That share is the first to disappear under pressure and the most important to protect.

<a id="sec_2_4_2"></a>

### 2.4.2 Shift Patterns

**Definition.** A shift pattern is the arrangement of working hours that provides coverage across the required service hours.

**Purpose.** A good pattern provides coverage with continuity of knowledge and acceptable working conditions.

**What it includes.** Fixed or rotating shifts; shift length; follow-the-sun arrangements across regions; overlap periods for handover; weekend and holiday coverage; and the combination of staffed shifts with on-call.

**Why it is needed.** Poor patterns lead to fatigue, lost context at handover and gaps at the hours attackers prefer.

Rotating night shifts are hard on health and family life, and the evidence from other round-the-clock professions suggests that fatigue degrades judgement. Follow-the-sun across time zones avoids night work but requires several regional teams and strong handover. For many organizations, the practical answer is staffed day shifts, a provider for nights and weekends, and an internal on-call responder who can be woken for decisions beyond the provider’s authority. Handover should be structured, written in the case system, and include open cases, recent changes and anything the next shift should watch.

<a id="sec_2_4_3"></a>

### 2.4.3 On-Call for Responders

**Definition.** Responder on-call is the arrangement in which named internal staff are reachable outside working hours to lead or support incident response.

**Purpose.** On-call ensures that decisions requiring internal authority and context can be made at any hour.

**What it includes.** A rota of incident commanders and technical responders; escalation criteria from the provider or monitoring; paging tools with acknowledgement; compensation and rest after call-outs; and measures of call-out frequency and duration.

**Why it is needed.** Even with a provider handling nights, some decisions — isolating a store server, disabling a supplier’s access, notifying a regulator — need an internal person with authority.

Security on-call should follow the same principles as reliability on-call described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> and in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3): a rota large enough that each person is on call no more than one week in four or five, clear escalation criteria so that people are woken only when needed, and review of every call-out. Joining security responders to the reliability paging platform, rather than running a separate tool, simplifies joint incidents and reuses mature practice.

<a id="sec_2_4_4"></a>

### 2.4.4 Skills and Development

**Definition.** Skills development in security operations is the planned growth of the team’s technical, analytical and communication abilities.

**Purpose.** Development keeps skills current as attackers and platforms change, and gives people a reason to stay.

**What it includes.** A skills matrix by role; training on platforms, investigation, cloud and identity; participation in exercises and capture-the-flag events; rotation between operations, engineering and hunting; mentoring; and time budgeted for learning.

**Why it is needed.** The techniques and platforms change faster than in most IT disciplines. A team that does not learn falls behind attackers within a few years.

The most effective development is often internal. Analysts who spend a rotation in detection engineering return with the ability to fix their own alerts. Analysts who take part in purple team exercises, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, learn how attackers operate. Post-incident reviews, described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>, are learning opportunities when they include the whole team rather than only the incident’s participants.

<a id="sec_2_4_5"></a>

### 2.4.5 Wellbeing and Retention

**Definition.** Wellbeing and retention are the conditions and practices that keep security operations staff healthy, engaged and in the organization.

**Purpose.** Retaining experienced staff preserves the knowledge and judgement that detection and response depend on.

**What it includes.** Workload limits and measures; reduction of repetitive work through automation and tuning; recovery time after major incidents; psychological support after distressing cases; recognition; career paths; and regular conversations about workload and satisfaction.

**Why it is needed.** Security operations work can be repetitive, stressful and sometimes distressing, and attrition rates in many functions are high. Each departure removes months of investment and context.

The strongest lever for retention is often the work itself. Teams that spend most of their time closing false positives leave; teams that spend a meaningful share of their time on engineering, hunting and real incidents tend to stay. Measuring the share of time spent on repetitive triage, and setting a target to reduce it, connects wellbeing to the engineering-led model. Major incidents need explicit recovery: rest days for those who worked through the night, and a review that recognizes the effort as well as the lessons.

**Example.** The reference retailer’s analysts had worked weekdays from 8 a.m. to 6 p.m., with the managed provider covering nights by email notification. In the year before the change, three of the nine analysts had left, an attrition rate of about one third, and exit interviews cited repetitive work and the lack of a career path. The new model kept internal coverage from 7 a.m. to 9 p.m. on weekdays and 9 a.m. to 5 p.m. at weekends with two overlapping shifts, gave nights to the managed provider, and created an internal on-call rota of six incident commanders, each on call one week in six. A quarter of each analyst’s time was reserved for detection tuning and engineering.

> [!WARNING]
>
> ### Common Pitfall
>
> Improvement time as a buffer. A function reserves time for engineering and improvement, but every busy week consumes it, and after six months nobody has done any. Protect improvement time as a planned commitment, track it, and treat its erosion as a staffing problem to report rather than a normal state.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to cover nights and weekends.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal rotating shifts | Large team; high overnight volume | Context at all hours; fatigue and attrition risk |
> | Follow-the-sun regional teams | Operations in several time zones | No night work; handover and consistency challenges |
> | Provider nights with internal on-call | Low to moderate overnight volume | Affordable coverage; depends on escalation design |

<a id="sec-soc-governance"></a>

## 2.5 Governance and Service Levels

An operating model needs governance: who decides, how performance is measured and how internal teams and providers are held to account. Without it, security operations drifts between being treated as an IT help desk and as a black box. This section covers the governance structure, service levels, measures, provider management and the reporting that connects security operations to leadership.

<a id="sec_2_5_1"></a>

### 2.5.1 Governance Structure

**Definition.** The governance structure of security operations is the set of roles, forums and decision rights through which its direction, resources and performance are overseen.

**Purpose.** Governance aligns security operations with business risk and makes trade-offs visible to people who can fund or accept them.

**What it includes.** An accountable executive, usually the CISO; a security operations manager responsible for the service catalogue; a regular service review with IT, reliability, fraud and business representatives; a risk forum where coverage gaps are accepted or funded; and the board or audit committee’s oversight of incident readiness.

**Why it is needed.** Security operations makes decisions with business impact, such as containing systems and accepting coverage gaps. These decisions need legitimate authority.

The governance structure should mirror the wider security governance described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch02-security-architecture-practice.md#sec-security-practice-mandate) rather than add a parallel one. Security operations reports into the same risk forum that owns the risk scenarios, so that a gap in detection for store ransomware is discussed alongside the preventive controls for the same scenario. Decision rights for containment, in particular, should be written down and approved: which roles may isolate which systems, and when a business owner must be consulted.

<a id="sec_2_5_2"></a>

### 2.5.2 Service Levels

**Definition.** Service levels are measurable commitments for the timeliness and quality of security operations services, expressed as targets for internal teams and contractual levels for providers.

**Purpose.** Service levels set expectations, guide prioritization and give a basis for improvement and provider management.

**What it includes.** Time to triage alerts by severity; time to escalate to the internal on-call; time to contain for pre-authorized actions; time to acknowledge requests from application teams; and quality measures such as the share of escalations that were justified.

**Why it is needed.** Without service levels, urgency is decided case by case, and providers meet their contracts while the organization remains exposed.

Service levels should focus on outcomes that matter rather than on activities that are easy to count. A provider that triages every alert in 15 minutes but escalates half of them without investigation meets a time target while failing the purpose. Pairing a time measure with a quality measure, such as the share of escalations confirmed as real, avoids this. Service levels should be the same for internal teams and providers delivering the same service, so that hybrid models present one service to the organization.

<a id="sec_2_5_3"></a>

### 2.5.3 Performance Measures

**Definition.** Security operations performance measures are indicators that show whether the function finds and contains intrusions effectively and sustainably.

**Purpose.** Measures guide improvement, justify investment and reveal when the operating model is failing.

**What it includes.** The outcome measures of <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>, such as time to detect and contain and the source of discovery; detection coverage of priority techniques; alert precision; service level achievement; capacity measures such as improvement time and on-call load; and people measures such as attrition and training.

**Why it is needed.** A function measured only by alert volume optimizes for closing alerts.

<a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a> develops measurement in depth. For the operating model, the important point is balance: outcome measures show effectiveness, capacity measures show whether the effectiveness is sustainable, and people measures show whether it will last. Maturity models such as <span data-source="soc-cmm">SOC-CMM</span> complement these measures by assessing capability across business, people, process, technology and service dimensions, and are useful for annual planning rather than monthly reporting.

<a id="sec_2_5_4"></a>

### 2.5.4 Managing Providers

**Definition.** Provider management is the ongoing governance of security operations providers, including performance review, joint improvement and risk management.

**Purpose.** Active management turns a contract into a working partnership and detects provider failures early.

**What it includes.** Monthly service reviews against service levels; joint review of significant incidents and missed detections; sharing of detection content and intelligence; joint exercises; review of provider access and its own security; and planning for renewal or exit.

**Why it is needed.** Providers are measured on what the contract says. Without active management, gaps between the contract and the organization’s needs grow unnoticed.

The most useful provider review is a case review rather than a dashboard. Taking a sample of escalations and non-escalations each month and reviewing them together shows whether the provider understands the business, whether its triage is sound and whether the internal team acts on what it receives. Joint exercises, at least annually and including night-time scenarios, test the seams that dashboards never show.

<a id="sec_2_5_5"></a>

### 2.5.5 Reporting to Leadership

**Definition.** Leadership reporting is the regular communication of security operations performance, risk and needs to executives and the board.

**Purpose.** Reporting keeps leadership informed of real capability and risk, and supports decisions on funding and risk acceptance.

**What it includes.** A short scorecard of outcome measures with trends; significant incidents and lessons; accepted coverage gaps; progress on the improvement plan; and requests for decisions.

**Why it is needed.** Boards are increasingly accountable for cyber risk under regulations such as <span data-source="eu-directive-2022-2555">NIS2</span>, and need evidence beyond assurances.

Reports should use the language of risk and business impact, not of alerts and tools. A statement that the function now detects 21 of 30 priority techniques, up from 9, and contains significant incidents in a median of 14 hours, down from four days, tells leadership what has changed. A statement that 1.5 million events were processed does not. Each report should also include the gaps that remain and the decisions leadership is asked to take.

**Example.** The reference retailer’s managed provider had reported monthly totals of alerts and notifications, which the internal team filed unread. Under the new model, a monthly service review chaired by the security operations manager covers one set of service levels for internal teams and the provider: critical alerts triaged within 15 minutes, escalation to the internal on-call by phone within 30 minutes of confirmation, pre-authorized containment within one hour, and at least 70 percent of escalations confirmed as justified. Ten escalations and ten closed alerts are sampled and reviewed jointly each month.

> [!WARNING]
>
> ### Common Pitfall
>
> Green dashboards, missed intrusions. Every service level is met every month, yet a red team exercise goes unnoticed for a week. The measures track activity, not outcomes. Pair each time measure with a quality measure, review sampled cases jointly, and include detection coverage and source of discovery in every service review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how service levels apply across internal teams and providers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate levels per party | Distinct services with no overlap | Simple contracts; seams invisible to measures |
> | One set of levels per service | Hybrid model delivering the same service | One view of performance; needs shared case data |
> | Outcome levels only | Mature relationship with trust | Focus on results; harder to diagnose failures |

<a id="sec-soc-worked-example"></a>

## 2.6 Worked Example — Choosing a Hybrid SOC

**Context and constraints.** The baseline in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> had shown that the reference retailer’s security operations covered business hours only, that overnight notifications from the managed provider waited about nine hours for action, and that analysts had no authority over the detections they triaged. The 12-month plan of about 1.3 million euros included a 24-hour operating model. The board’s impact tolerances required online ordering to be restored within four hours and store sales to continue for up to two hours with offline tills, which meant that intrusions affecting those services had to be contained at any hour. The existing provider contract was due for renewal in five months.

**Alternatives considered.** Three operating models were compared.

<a id="tbl-2-3"></a>



Table 2.3: Options considered for the SOC operating model

| Option | Approach | Main drawback |
|:---|:---|:---|
| In-house 24x7 | Hire about 11 more analysts to staff two seats around the clock | About 0.9 million euros a year more; hiring would take over a year |
| Fully managed | Outsource monitoring, triage and first response to an MDR provider | Loses business context; internal team reduced to coordination |
| Hybrid with MDR | Internal day shifts, detection engineering and incident command; MDR provider at night with pre-authorized containment | Seams between provider and internal team need design and exercises |



**Outcome.** The retailer chose the hybrid model. A competitive tender replaced the existing provider’s notification service with an MDR service working on the retailer’s own platforms, with access to endpoint, identity and cloud telemetry. Pre-authorized actions were defined by asset class: the provider may isolate employee laptops and disable employee accounts at any hour, may block indicators at the email and web gateways, must call the internal on-call before acting on store servers, warehouse systems or service accounts, and never acts on payment systems, where the payment provider’s procedures apply. Internal teams kept detection engineering, threat intelligence, incident command and all business-specific detections. Both parties work in the retailer’s case system with one severity scale. <a href="#fig-2-5">Figure 2.5</a> shows the retailer’s hybrid security operations model.



<a id="fig-2-5"></a>

![The retailer’s hybrid security operations model](../../assets/diagrams/rendered/ch02-hybrid.png)

*Figure 2.5: The retailer’s hybrid security operations model*



**Costs and measures.** The MDR service costs about 0.4 million euros a year, replacing a notification contract of about 0.15 million euros. Two detection engineers were hired and the tender, contract work and integration took about 60 person-days over four months. After six months, the median time from detection to containment for overnight high-severity alerts fell from about nine hours to 40 minutes, the internal on-call was paged 11 times, and 78 percent of escalations were confirmed as justified. Analyst attrition in the following 12 months fell to one departure out of the expanded function of 14.

**Failure scenario.** In the second month, the provider detected anomalous sign-ins to the supplier remote access gateway at 2 a.m. The gateway was classed as a service the provider must not act on without calling the on-call, and the escalation runbook still pointed to a shared mailbox from the old contract. The on-call incident commander was not paged until an analyst read the mailbox at 7 a.m., five hours later; the session turned out to be a supplier engineer using a new device, but the gap was real. Escalation was changed to a phone call through the paging platform with acknowledgement within 15 minutes, a second escalation to the security operations manager if unacknowledged, and a monthly test page. A joint night-time exercise was added every quarter.

> [!NOTE]
>
> ### Review Checklist — The Security Operations Operating Model
>
> - □ A service catalogue lists each security operations service with its owner, customers, hours and service levels.
> - □ The constituency and the authority to act in each part of it are written down and approved.
> - □ Each service has a deliberate sourcing decision: in-house, provider or both.
> - □ Provider contracts define pre-authorized actions by asset class, data access, content ownership and exit.
> - □ Teams that triage alerts have the authority and time to change the detections that produce them.
> - □ Team types and interaction modes are explicit for operations, platform, engineering and specialists.
> - □ Staffing accounts for round-the-clock coverage, training, absence and protected improvement time.
> - □ On-call for responders is sustainable, shared with reliability tooling and reviewed after each call-out.
> - □ One set of service levels, paired with quality measures, applies to internal teams and providers.
> - □ Night-time escalation is tested regularly and exercised jointly with providers.

*Developed as a case:* [A hybrid security operations model](https://cesarcastrocuba.github.io/docforge-detection-response/site/hybrid-soc/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- Security operations is a portfolio of services, and the organization must know what the work is before deciding who does it.
- The sourcing decision sets which services are run internally, by providers or in a hybrid model.
- Traditional tiered SOCs are giving way to engineering-led teams that automate repetitive work and own threat areas.
- Security operations is a continuous service delivered by people, and many functions fail through staffing and burnout rather than tools.
- Governance and service levels hold internal teams and providers to account for outcomes.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  How broad should the security operations service catalogue be (<a href="#sec-soc-functions-services">Section 2.1</a>)?
2.  What are the trade-offs of in-house 24x7, hybrid with MDR and fully managed detection and response (<a href="#sec-soc-sourcing">Section 2.2</a>)?
3.  When do engineering-led teams by threat area serve better than tiered queues (<a href="#sec-soc-team-structures">Section 2.3</a>)?
4.  How can nights and weekends be covered sustainably (<a href="#sec-soc-staffing">Section 2.4</a>)?
5.  In the hybrid SOC, why was the on-call not paged for five hours, and what did the gap show about runbooks and contracts (<a href="#sec-soc-worked-example">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Forum of Incident Response and Security Teams. *Computer Security Incident Response Team (CSIRT) Services Framework*. Version 2.1, 2019.
- van Os, R. *SOC-CMM: Security Operations Center Capability Maturity Model*. Current version.
- Knerler, K., Parker, I. and Zimmerman, C. *11 Strategies of a World-Class Cybersecurity Operations Center*. MITRE, 2022.
- Skelton, M. and Pais, M. *Team Topologies*. IT Revolution, 2019.
- European Union Agency for Cybersecurity (ENISA). *How to Set Up CSIRT and SOC*. ENISA, 2020.
- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- Muniz, J., McIntyre, G. and AlFardan, N. *Security Operations Center: Building, Operating, and Maintaining Your SOC*. Cisco Press, 2015.

<!-- /library -->

---

← [1. Detection and Response Foundations](ch01-detection-and-response-foundations.md) · [Contents](../../README.md) · [3. Cyber Threat Intelligence](ch03-cyber-threat-intelligence.md) →
