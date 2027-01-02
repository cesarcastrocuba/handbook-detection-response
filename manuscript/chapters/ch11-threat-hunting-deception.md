← [10. Network, Email and Application Detection](ch10-network-email-application-detection.md) · [Contents](../../README.md) · [12. Triage, Investigation and Case Management](ch12-triage-investigation-case-management.md) →

<a id="sec-threat-hunting-deception"></a>

# 11. Threat Hunting and Deception

Detections catch what someone anticipated. Adversaries who use techniques nobody wrote a detection for, or who operate quietly below alert thresholds, can remain unseen for months. Threat hunting is the proactive, human-led search for such adversaries, based on hypotheses about how they might be operating. Deception is its complement: planting decoys and tripwires that legitimate users never touch, so that any interaction reveals an intruder. Both turn the defender from waiting for alerts to looking for trouble, and both feed what they learn back into detection engineering. This chapter describes hypothesis-driven hunting, the data and tools hunters need, the conversion of hunts into detections, deception and canaries, and the measures that show whether a hunting programme is worth its cost. It relies on the technology reference model in [Section 13.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model) to place hunting tools within the organization’s platforms and builds on the threat profile, telemetry and detection engineering of the previous chapters.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Detections are in place, but nobody looks for adversaries who might evade them.
> - Analysts have no time for proactive work, or hunting happens only when someone is curious.
> - An acquisition, a sector campaign or a major vulnerability raises the question of whether an adversary is already inside.
> - Deception tools have been offered by vendors, and the organization wants to know whether and where they help.
> - Leadership asks what the hunting team has achieved.

> [!TIP]
>
> ### Key Takeaway
>
> Hunt with purpose: start from hypotheses grounded in intelligence and the threat profile, give hunters long history and flexible query tools, record every hunt and turn its findings into detections, telemetry fixes or hardening; place cheap, well-chosen deception where adversaries go and legitimate users never do; and measure hunting by what it finds and improves, not by the number of hunts.

<a id="sec-hypothesis-driven-hunting"></a>

## 11.1 Hypothesis-Driven Hunting

Hunting without a hypothesis is browsing. A hypothesis focuses the search on a specific behaviour, in a specific place, for a specific reason, and makes the result interpretable whether or not anything is found. This section describes hunting methodologies, sources of hypotheses, the hunt process, hunt types and how to scope hunts. <a href="#fig-11-1">Figure 11.1</a> shows the hypothesis-driven hunt cycle.



<a id="fig-11-1"></a>

![The hypothesis-driven hunt cycle](../../assets/diagrams/rendered/ch11-cycle.png)

*Figure 11.1: The hypothesis-driven hunt cycle*



<a id="sec_11_1_1"></a>

### 11.1.1 What Threat Hunting Is

**Definition.** Threat hunting is the proactive, iterative search through telemetry for adversary activity that existing detections have not found.

**Purpose.** It finds intrusions that evade detection and reveals gaps in telemetry and detection.

**What it includes.** A hypothesis or analytic question; a search of current and historical data; investigation of what is found; documentation of the hunt; and conversion of results into improvements, whether or not an intrusion was found.

**Why it is needed.** No detection set is complete. Adversaries adapt to known detections, and some techniques cannot be detected with acceptable precision by automated rules.

Hunting is distinct from alert triage, which responds to detections, and from incident investigation, which follows a known incident. It is also distinct from vulnerability scanning or posture assessment, which look for weaknesses rather than adversaries. A hunt can lead to an incident if it finds one, and an incident can lead to hunts for related activity elsewhere. Methodologies such as <span data-source="tahiti">TaHiTI</span>, developed by the Dutch financial sector, and <span data-source="peak-threat-hunting">PEAK</span>, published in 2023, describe the process in detail.

<a id="sec_11_1_2"></a>

### 11.1.2 Sources of Hypotheses

**Definition.** Hunt hypotheses are testable statements about adversary activity that might be present in the environment.

**Purpose.** Good hypotheses focus hunting on likely and impactful activity.

**What it includes.** Threat intelligence about campaigns relevant to the organization, as <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> described; priority techniques with weak or no detection coverage from <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; findings from incidents and red team exercises; changes in the environment such as acquisitions, new suppliers or new technologies; anomalies noticed by analysts; and newly disclosed vulnerabilities in the organization’s technology.

**Why it is needed.** The best hunts are those most likely to find something that matters. Hypotheses grounded in intelligence and coverage gaps achieve that.

A good hypothesis names the behaviour, where it would be visible and why it is plausible: “An adversary using the remote administration tool reported in the sector warning has installed it on store servers in the acquired chain, which would appear as service creation events and outbound connections to the tool’s relay infrastructure.” Such a hypothesis tells the hunter what to search, where and for how long. Coverage gaps from the detection map are a continuous source: every priority technique at quality level two or below in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>’s scale is a candidate.

Hypotheses also have a shelf life. A hypothesis derived from a sector warning loses value as the campaign moves on, so intelligence-driven hunts should start within days. Hypotheses derived from coverage gaps stay valid until the gap is closed, and can be scheduled calmly across the quarter.

<a id="sec_11_1_3"></a>

### 11.1.3 The Hunt Process

**Definition.** The hunt process is the sequence of steps a hunter follows from hypothesis to outcome.

**Purpose.** A defined process makes hunts repeatable, reviewable and comparable.

**What it includes.** Preparation: refining the hypothesis, identifying data sources and checking that they are available; execution: querying, filtering and investigating results; analysis: separating benign from suspicious findings; escalation of suspected intrusions to incident response; and closure: documenting the hunt, its result and the improvements it suggests.

**Why it is needed.** Without a process, hunts drift, are not documented and leave no lasting value.

Preparation often reveals that the data needed to test a hypothesis is missing or incomplete, which is itself a valuable result: a telemetry gap identified before an incident needs the data. Escalation criteria should be clear: once a hunter finds evidence of probable adversary activity, the hunt becomes an incident and follows the incident response plan of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>. Closure documentation should be brief and structured, so that hunts can be found and repeated.

<a id="sec_11_1_4"></a>

### 11.1.4 Hunt Types

**Definition.** Hunt types are categories of hunts distinguished by their starting point, such as hypothesis-driven, intelligence-driven, baseline or anomaly hunts, and model-assisted hunts.

**Purpose.** Recognizing the types helps balance the hunting programme.

**What it includes.** Hypothesis-driven hunts starting from a specific technique or behaviour; intelligence-driven hunts starting from a campaign report and its indicators and techniques; baseline hunts that characterize normal behaviour and look for outliers, such as rare processes or unusual parent and child relationships; and model-assisted hunts using statistical or machine learning models to surface anomalies for human review.

The four hunt types start from different places and suit different questions, as the table compares.

<a id="tbl-11-1"></a>



Table 11.1: Threat hunt types compared

| Hunt type | Starts from | Example |
|:---|:---|:---|
| Hypothesis-driven | A specific technique or behaviour | Remote management tools used from unusual hosts |
| Intelligence-driven | A campaign report with its indicators and techniques | A skimming campaign aimed at e-commerce sites |
| Baseline | Normal behaviour, looking for outliers | Rare processes or unusual parent and child pairs on tills |
| Model-assisted | Statistical or machine learning anomalies for human review | Unusual data volumes from a service account |



**Why it is needed.** Each type finds different things. Intelligence-driven hunts are fast and focused; baseline hunts find the unexpected.

The <span data-source="peak-threat-hunting">PEAK</span> framework groups hunts into hypothesis-driven, baseline and model-assisted categories. A balanced programme does all three: intelligence-driven hunts when relevant warnings arrive, hypothesis-driven hunts working through coverage gaps, and periodic baseline hunts that look for outliers in process execution, network destinations or identity behaviour. Baseline hunts are especially valuable after acquisitions or major changes, when nobody knows what normal looks like.

<a id="sec_11_1_5"></a>

### 11.1.5 Scoping Hunts

**Definition.** Hunt scoping is the definition of the systems, data and time period a hunt will cover.

**Purpose.** Scoping keeps hunts manageable and makes their results meaningful.

**What it includes.** The systems or populations in scope, such as crown jewels, a business unit or a device class; the data sources; the time window; the expected effort; and explicit exclusions.

**Why it is needed.** A hunt over everything for all time is unmanageable; a hunt over too narrow a scope may miss what it seeks.

The time window should reflect how long the hypothesized activity might have gone unnoticed and how much history is available. <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>’s data lake, with 13 months of history, makes long windows possible. The population in scope should be defined from independent inventories — network discovery, identity logs, cloud inventories — rather than from an asset management database alone, because adversaries favour systems that nobody knows about, as the worked example in section 11.6 shows.

**Example.** The reference retailer had no hunting function; analysts occasionally searched for indicators from intelligence reports. The new programme assigned one experienced analyst as a dedicated hunter, joined by one analyst per week on rotation, and adopted a lightweight process based on <span data-source="peak-threat-hunting">PEAK</span>. Hypotheses came from intelligence, from priority techniques without validated detection and from the acquisition of the regional chain. In the first quarter, the programme ran nine hunts: four intelligence-driven, three on coverage gaps and two baseline hunts of process execution on servers.

> [!WARNING]
>
> ### Common Pitfall
>
> Indicator sweeping as hunting. The team searches for lists of indicators from reports and calls it hunting. Indicators change quickly, and searches find little. Hunt for behaviours and techniques described by intelligence and coverage gaps, with hypotheses that say what, where and why, and use indicators only as a starting point.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how hunting capacity is organized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ad hoc by analysts when time allows | Small team; early stage | No dedicated cost; hunts rarely happen |
> | Dedicated hunter plus rotating analysts | Mid-sized team with defined threat profile | Steady programme and skill growth; some capacity cost |
> | Dedicated hunting team | Large organization; high threat level | Deep, continuous hunting; significant cost |

<a id="sec-hunting-data-tools"></a>

## 11.2 Data and Tools for Hunting

Hunting is limited by data and tools: a hunter cannot find what was not recorded, and cannot test hypotheses quickly with tools that take hours per query. This section describes the data hunters need, query platforms, notebooks and analytics, endpoint query tools and the role of the asset and identity context. <a href="#fig-11-2">Figure 11.2</a> shows data and tools that support hunting.



<a id="fig-11-2"></a>

![Data and tools that support hunting](../../assets/diagrams/rendered/ch11-tools.png)

*Figure 11.2: Data and tools that support hunting*



<a id="sec_11_2_1"></a>

### 11.2.1 Data Needs for Hunting

**Definition.** Hunting data needs are the telemetry types, fields and retention that hunts require.

**Purpose.** Defining them ensures that the telemetry architecture supports hunting, not only real-time detection.

**What it includes.** Process execution with command lines and parent processes; network connections and DNS; authentication and identity events; cloud control plane and data access events; file and registry changes for persistence; and retention long enough to look back over the dwell times of interest.

**Why it is needed.** Many hunts depend on data that real-time detections do not use and that cost-cutting would otherwise remove.

The routing by value described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> must count hunting as a use. Data that no detection uses may still be essential for hunts, and belongs in the data lake rather than being dropped. Hunters are among the best judges of which data matters, and they should take part in telemetry requirement reviews. Endpoint telemetry with full command lines, kept for months, is often the single most valuable hunting source.

<a id="sec_11_2_2"></a>

### 11.2.2 Query Platforms

**Definition.** Hunting query platforms are the systems hunters use to search and analyse large volumes of telemetry interactively.

**Purpose.** They allow hunters to test hypotheses quickly and iterate.

**What it includes.** The SIEM’s search; data lake query engines; the EDR platform’s telemetry search; federated search across stores; and the query languages each uses.

**Why it is needed.** Hunting is iterative. A hunter who waits an hour for each query will test few hypotheses.

The tiered architecture of <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> shapes hunting: recent data is fast to search in the SIEM, longer history is in the data lake at lower speed, and endpoint detail may be in the EDR platform. Hunters need to know where each data type lives and for how long. Common schemas make cross-platform hunting easier; a hunter should be able to write a query once and run it over recent and historical data. The *Enterprise Architecture Handbook*’s technology reference model in [Section 13.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model) helps record which platform serves which purpose, so that hunting does not spawn a shadow data estate.

<a id="sec_11_2_3"></a>

### 11.2.3 Notebooks and Analytics

**Definition.** Hunting notebooks are interactive documents that combine queries, code, results and narrative, used for complex analysis and for documenting hunts.

**Purpose.** Notebooks support analysis beyond simple queries and make hunts reproducible.

**What it includes.** Notebook environments connected to the data lake; libraries for statistical analysis, clustering and visualization; templates for common hunt types; and storage of notebooks with hunt records.

**Why it is needed.** Baseline and model-assisted hunts need statistics and visualization that query languages handle poorly. Notebooks also document exactly what was done.

Open-source projects such as the ThreatHunter Playbook, a labelled example, publish hunting notebooks that illustrate the approach. A notebook that documents a hunt can be rerun later over new data, turning a one-off hunt into a repeatable one. Access to notebook environments should follow the same controls as other telemetry access, because notebooks can query sensitive data.

<a id="sec_11_2_4"></a>

### 11.2.4 Endpoint Query Tools

**Definition.** Endpoint query tools allow hunters to ask questions of live endpoints across the fleet, such as which devices have a particular file, service or registry key.

**Purpose.** They let hunters examine current state that telemetry did not record.

**What it includes.** Live query features of EDR platforms; open-source endpoint query agents; collection of artefacts such as autoruns, scheduled tasks and installed software; and fleet-wide searches.

**Why it is needed.** Telemetry records events; some persistence and configuration states are easier to find by asking the endpoint directly.

Live queries are powerful for persistence hunts: listing all services, scheduled tasks and start-up items across thousands of devices and finding the rare ones is often faster than reconstructing them from historical events. Live queries can affect device performance and should be scheduled carefully, especially on store devices during trading hours, as <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> described.

<a id="sec_11_2_5"></a>

### 11.2.5 Context for Hunting

**Definition.** Hunting context is the asset, identity, network and business information that helps hunters interpret what they find.

**Purpose.** Context separates the unusual from the suspicious.

**What it includes.** Asset inventory with owners and roles; identity data with roles and privileged status; network zones and allowed flows; lists of approved software and tools; change records; and knowledge of business processes.

**Why it is needed.** A rare process on one server might be a legitimate tool used only by one team. Without context, hunters waste time or miss real findings.

Inventories of approved remote administration tools, management agents and scripts are particularly valuable, because adversaries increasingly use legitimate tools. Hunters should be able to ask quickly whether a tool is approved and who owns it. Gaps in context — servers without owners, tools nobody recognizes — are themselves findings, often worth fixing even if no adversary is involved.

**Example.** The reference retailer’s hunter had access to the SIEM and EDR consoles, but the SIEM held only 30 days of data when the programme started. After the data lake went live with 13 months of history, the hunter gained a notebook environment connected to it, templates for persistence and rare-process hunts, and live query access to the EDR fleet with a schedule that avoided store trading hours. A list of approved remote administration tools, agreed with IT, became a standard input.

> [!WARNING]
>
> ### Common Pitfall
>
> Hunting in a 30-day window. The SIEM keeps a month of data, so every hunt looks back a month. An adversary who arrived three months ago and has been quiet since is invisible. Keep hunting-relevant data for many months in a cheaper tier, and size hunt windows to the dwell times of interest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main hunting environment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SIEM search only | Short history suffices; simple hunts | Familiar; limited history and analytics |
> | Data lake with notebooks | Long history; baseline and statistical hunts | Deep analysis; skills and platform needed |
> | EDR live query plus data lake | Persistence and state hunts across fleets | Current state and history; device impact to manage |

<a id="sec-hunts-to-detections"></a>

## 11.3 Turning Hunts into Detections

A hunt that finds an adversary is valuable; a hunt that leaves behind a detection, a telemetry fix or a hardening change is valuable every day afterwards. The lasting value of hunting comes from what it feeds back. This section describes hunt outcomes, conversion to detections, telemetry and hardening improvements, documentation and the relationship with detection engineering. <a href="#fig-11-3">Figure 11.3</a> shows the lasting outcomes of a hunt.



<a id="fig-11-3"></a>

![The lasting outcomes of a hunt](../../assets/diagrams/rendered/ch11-hunt-outcomes.png)

*Figure 11.3: The lasting outcomes of a hunt*



<a id="sec_11_3_1"></a>

### 11.3.1 Hunt Outcomes

**Definition.** Hunt outcomes are the results of a hunt: adversary activity found, no activity found, data insufficient, or improvements identified.

**Purpose.** Classifying outcomes makes the value of hunting visible and guides follow-up.

**What it includes.** Incidents opened from hunt findings; confirmed absence of the hypothesized activity within the available data; telemetry gaps; detection opportunities; hardening opportunities; and inventory or context gaps.

**Why it is needed.** Most hunts do not find adversaries. Without recognizing other outcomes, hunting looks like wasted effort.

A hunt that finds no adversary but produces a new detection and closes a telemetry gap has improved the organization’s defences. Recording outcomes in these categories allows the programme to report its value honestly. A hunt that concludes “no activity found” should say within which data and time window, because absence of evidence in incomplete data is not evidence of absence.

<a id="sec_11_3_2"></a>

### 11.3.2 Converting Hunts to Detections

**Definition.** Hunt-to-detection conversion is the transformation of a hunt’s query or analysis into an automated detection that runs continuously.

**Purpose.** It ensures that the behaviour hunted for is caught automatically in future.

**What it includes.** Assessment of whether the hunt logic can run with acceptable precision as a detection; refinement of logic and exclusions; submission to the detection engineering backlog; testing and validation as in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; and links from the detection to the originating hunt.

**Why it is needed.** Without conversion, the same hunt must be repeated manually, and the behaviour is undetected between hunts.

Not every hunt converts directly. Some hunt queries produce too many benign results to run as alerts, but can become risk contributors in risk-based alerting, as described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, or scheduled reports reviewed weekly. Others reveal behaviours that need a different data source to detect precisely. The detection engineering team should treat hunt outputs as high-quality detection requests, because they come with real data about volumes and false positives.

<a id="sec_11_3_3"></a>

### 11.3.3 Telemetry and Hardening Improvements

**Definition.** Hunt-driven improvements are changes to telemetry, configuration or architecture identified during hunts.

**Purpose.** They close gaps that hunts reveal, beyond detection.

**What it includes.** New or corrected telemetry sources; parsing fixes; retention changes; removal of unapproved software; disabling of unused accounts; tightening of network flows; and patching of vulnerable systems found during hunts.

**Why it is needed.** Hunts often reveal weaknesses that are better fixed than detected.

A persistence hunt that finds dozens of unapproved remote administration tools should lead to their removal and to application control, not only to a detection. A hunt that finds dormant privileged accounts should lead to their disablement. These improvements should be routed to the owning teams as tickets with clear owners, in the same way that intelligence-driven control changes are routed in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>.

<a id="sec_11_3_4"></a>

### 11.3.4 Hunt Documentation

**Definition.** Hunt documentation is the structured record of each hunt: hypothesis, scope, data, method, findings, outcome and follow-up.

**Purpose.** Documentation allows hunts to be reviewed, repeated and reported, and preserves knowledge when people change.

**What it includes.** A hunt record template; queries or notebooks; data sources and time windows; findings with evidence; outcome classification; links to incidents, detections and tickets; and the hunter’s assessment of data quality.

**Why it is needed.** Undocumented hunts leave no trace; the same ground is covered again, and successes are forgotten.

A short, structured record is better than a long narrative. The record should be searchable by technique, system and outcome, so that a future hunter can see what has been tried. Records also support the measures in section 11.5 and provide evidence for regulators and auditors that the organization actively looks for threats.

<a id="sec_11_3_5"></a>

### 11.3.5 Hunting and Detection Engineering Together

**Definition.** The relationship between hunting and detection engineering is the shared work through which hunts generate detections and detection gaps generate hunts.

**Purpose.** A close relationship ensures that each discipline strengthens the other.

**What it includes.** Shared backlogs or linked backlogs; coverage gaps from the detection map as hunt hypotheses; hunt findings as detection requests; joint reviews; and rotation of people between the two.

**Why it is needed.** Hunting without detection engineering repeats itself; detection engineering without hunting misses what nobody anticipated.

In smaller teams, hunters and detection engineers may be the same people, which makes the loop natural. In larger teams, a regular joint review — monthly, for example — of hunt outcomes and coverage gaps keeps the two aligned. The engineering-led operating model of <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> supports this by placing both in teams that share measures.

**Example.** In its first year, the reference retailer’s hunting programme ran 34 hunts. Eight found activity that was opened as an incident, of which two were confirmed malicious; the rest were policy violations, such as unapproved tools installed by IT staff. Fourteen hunts produced new detections or risk contributors, nine identified telemetry gaps, and eleven led to hardening changes, including removal of 140 unapproved remote administration tool installations. Every hunt record was stored with its notebook and linked to the detection backlog.

> [!WARNING]
>
> ### Common Pitfall
>
> The hunt that leaves nothing behind. A hunter finds suspicious activity, investigates and closes it, but writes no detection and fixes nothing. Next month, the same behaviour recurs, unseen. End every hunt by recording its outcome and creating the detection, telemetry fix or hardening ticket it suggests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens to a hunt query that finds real but noisy signals.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Alerting detection | Precision acceptable after tuning | Continuous coverage; analyst load |
> | Risk contributor | Signal weak alone, valuable in combination | No alert load; depends on risk-based alerting |
> | Scheduled hunt or report | Signal too noisy for automation | Periodic coverage; manual effort each cycle |

<a id="sec-deception-canaries"></a>

## 11.4 Deception and Canaries

Deception places decoys in the environment — fake credentials, files, systems or data — that legitimate users have no reason to touch. Any interaction with them is a strong signal of an intruder or insider. Deception is cheap relative to its precision, but it must be designed carefully. This section describes the types of deception, placement, honeytokens, decoy systems and the operational and legal considerations. <a href="#fig-11-4">Figure 11.4</a> shows deception placed along the adversary’s path.



<a id="fig-11-4"></a>

![Deception placed along the adversary’s path](../../assets/diagrams/rendered/ch11-deception.png)

*Figure 11.4: Deception placed along the adversary’s path*



<a id="sec_11_4_1"></a>

### 11.4.1 Why Deception Works

**Definition.** Deception in cyber defence is the deliberate use of decoys and misleading information to detect, delay or study adversaries.

**Purpose.** It produces high-confidence alerts and can slow adversaries or reveal their techniques.

**What it includes.** Honeytokens such as fake credentials, keys and documents; decoy systems and services; fake data records; misleading network information; and, for advanced programmes, adversary engagement to study adversaries in controlled environments, as described by <span data-source="mitre-engage">MITRE Engage</span>.

**Why it is needed.** Adversaries must explore the environment to find what they want. Decoys placed along that exploration path catch them with very few false positives.

The key property of deception is that legitimate activity should never touch a decoy. That makes alerts from decoys among the most precise in the organization. MITRE Engage, a framework for adversary engagement, describes how deception can be used not only for detection but also to affect adversaries’ decisions and collect intelligence. Most organizations start with detection, which is the simplest and most valuable use.

<a id="sec_11_4_2"></a>

### 11.4.2 Honeytokens

**Definition.** Honeytokens are fake credentials, keys, files, records or links placed where adversaries are likely to find and use them, which raise an alert when used.

**Purpose.** They detect adversaries who harvest credentials or data, at very low cost.

**What it includes.** Fake directory accounts with attractive names and alerting on any authentication; fake cloud access keys in code repositories, configuration files and developer machines; documents with embedded beacons; fake database records that trigger alerts when accessed or appear in leaks; fake entries in password stores; and canary tokens offered by open-source and commercial services.

Each kind of honeytoken sits where an adversary looks for something specific, as the table shows.

<a id="tbl-11-2"></a>



Table 11.2: Honeytokens, where they are placed and what triggers them

| Honeytoken | Placed in | Triggers on |
|:---|:---|:---|
| Fake directory account | The directory, with an attractive name | Any authentication attempt |
| Fake cloud access key | Code repositories, configuration files, developer machines | Any use of the key |
| Document with an embedded beacon | File shares and mailboxes | Opening of the document |
| Fake database record | Customer and loyalty databases | Access, or appearance in a leak |
| Fake password store entry | Password managers and vaults | Use of the credential |



**Why it is needed.** Credential harvesting is a near-universal adversary step. A fake credential used anywhere is a clear sign of compromise.

Cloud access key honeytokens are particularly effective: adversaries who find keys in code or configuration try them quickly, and the attempt is logged by the provider. Fake customer records, such as a seeded account with a unique email address, can reveal data theft when the address receives mail from an unknown sender or appears in a leaked data set. Honeytokens should be indistinguishable from real ones to an adversary but clearly recorded as decoys internally, so that responders know at once what an alert means.

Seeded records also help with a question that is otherwise hard to answer after a breach: whether a particular data set left the organization. If a seeded address in the loyalty database starts receiving phishing, the loyalty data has almost certainly been taken, even if no log recorded the theft.

<a id="sec_11_4_3"></a>

### 11.4.3 Decoy Systems

**Definition.** Decoy systems are fake servers, services or devices that mimic real ones and alert on any interaction.

**Purpose.** They detect adversaries scanning and exploring the network, including in segments where other telemetry is weak.

**What it includes.** Low-interaction decoys that emulate services such as file shares, remote desktop or databases; high-interaction decoys that are real systems instrumented for monitoring; decoys mimicking store servers, payment systems or administrative hosts; and management platforms that deploy and refresh decoys.

**Why it is needed.** Network scanning and connection attempts to services that nobody uses are strong indicators of reconnaissance.

Low-interaction decoys are cheap and safe and suffice for detection in most organizations. They should look like the systems around them: a decoy in a store network should resemble a store server, not a generic data centre host. High-interaction decoys provide more intelligence but carry risk if an adversary uses them as a foothold, and they need careful isolation and monitoring. Decoys need maintenance, because a decoy that looks out of date or out of place may be recognized.

<a id="sec_11_4_4"></a>

### 11.4.4 Placement of Deception

**Definition.** Deception placement is the choice of where to put decoys and honeytokens to maximize the chance of adversary interaction and minimize legitimate interaction.

**Purpose.** Good placement makes deception effective and precise.

**What it includes.** Credential stores on endpoints and servers, where harvesting tools look; code repositories and pipelines; file shares that adversaries enumerate; directory objects such as fake privileged accounts or service accounts with attractive names; network segments with crown jewels; store networks; and cloud accounts.

**Why it is needed.** Decoys in places adversaries never visit catch nothing; decoys in places legitimate users visit generate noise.

Placement should follow the threat profile’s attack paths. For store ransomware, decoys in store networks and fake administrator credentials on store servers sit on the path. For cloud attacks, fake keys in repositories and pipeline configuration sit on the path. Legitimate interaction must be ruled out: vulnerability scanners, asset discovery tools and backup systems should be configured to skip decoys or have their interactions recognized.

<a id="sec_11_4_5"></a>

### 11.4.5 Operating Deception

**Definition.** Operating deception is the ongoing management of decoys and honeytokens: deployment, refresh, alert handling and governance.

**Purpose.** Good operation keeps deception credible, precise and lawful.

**What it includes.** An inventory of all decoys and honeytokens; alert routing with high priority and clear playbooks; periodic refresh to keep decoys current; exclusion of legitimate scanners; legal and privacy review, especially for deception touching employees; and testing that alerts work.

**Why it is needed.** Unmaintained decoys become stale, are recognized or stop alerting; ungoverned deception can raise legal and employee-relations concerns.

Deception touching employees, such as fake documents in shared drives, should be reviewed with legal counsel, human resources and, where required, employee representatives, in the same spirit as other monitoring in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>. Alerts from deception should be treated as high severity by default: the likelihood that an alert represents an intruder or insider is high. Each honeytoken and decoy should be tested periodically by triggering it deliberately and confirming that the alert arrives.

**Example.** The reference retailer deployed about 120 honeytokens: fake privileged accounts in the directory with alerting on any authentication attempt, fake cloud access keys in a sample of code repositories and pipeline configuration files, fake credentials in the local credential stores of store servers, and seeded customer records with unique email addresses. It deployed low-interaction decoys resembling store servers in 20 stores and four decoys resembling administrative hosts in the data centre. All decoys were registered in an inventory, excluded from vulnerability scanning and tested monthly.

> [!WARNING]
>
> ### Common Pitfall
>
> The decoy everyone touches. A decoy file share is placed where the vulnerability scanner and asset discovery tool reach it every night, and its alerts are soon ignored. When an adversary touches it, nobody responds. Exclude legitimate scanners, register every decoy, route its alerts at high priority and test each one regularly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of a deception programme.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Honeytokens only | Starting out; limited budget | Cheap, precise; limited to credential and data harvesting |
> | Honeytokens plus low-interaction decoys | Weak telemetry in some segments, such as stores | Detects reconnaissance; decoys to maintain |
> | Full deception platform with engagement | Mature programme; intelligence goals | Rich intelligence; cost, risk and governance burden |

<a id="sec-hunting-measures"></a>

## 11.5 Hunting Programme Measures

Hunting is easy to justify in principle and hard to measure in practice, because most hunts find nothing and the value of what they prevent is invisible. Measures that show improvement and findings, rather than activity, keep the programme credible. This section describes outcome measures, coverage measures, efficiency measures, deception measures and reporting.

<a id="sec_11_5_1"></a>

### 11.5.1 Outcome Measures

**Definition.** Hunting outcome measures count the results of hunts, such as incidents found, detections created, telemetry gaps closed and hardening changes made.

**Purpose.** They show what the programme has contributed.

**What it includes.** Incidents opened from hunts and their severity; confirmed malicious activity found; detections and risk contributors created; telemetry gaps identified and closed; hardening changes completed; and dwell time of activity found by hunts.

**Why it is needed.** Leadership funds what it can see. Outcomes make hunting visible.

Outcomes should be counted when completed, not when proposed: a detection created from a hunt counts when it is validated and deployed, a hardening change when it is done. The dwell time of activity found by hunts is a particularly telling measure: if hunts regularly find activity that had been present for months, detection has significant gaps; if they find activity only days old, or none, detection is strong or hunts are aimed poorly.

<a id="sec_11_5_2"></a>

### 11.5.2 Coverage Measures

**Definition.** Hunting coverage measures track which techniques, systems and hypotheses have been hunted, and how recently.

**Purpose.** They show where hunting has looked and where it has not.

**What it includes.** Priority techniques hunted in the past period; systems and populations covered; hypotheses repeated on a schedule; and gaps where no hunting has occurred.

**Why it is needed.** Hunting naturally gravitates to interesting areas. Coverage measures reveal neglected ones.

Coverage should be mapped onto the same threat profile and detection coverage map used in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>, so that the combined view shows techniques covered by validated detections, techniques covered by recent hunts and techniques covered by neither. The last category is the highest priority for both hunting and detection engineering.

<a id="sec_11_5_3"></a>

### 11.5.3 Efficiency Measures

**Definition.** Hunting efficiency measures assess the effort hunts take and the obstacles hunters meet.

**Purpose.** They reveal where better data and tools would increase hunting output.

**What it includes.** Effort per hunt; time spent finding and preparing data versus analysing it; hunts abandoned for lack of data; query performance; and the share of hunts reused or repeated.

**Why it is needed.** Hunters who spend most of their time wrangling data hunt little.

If hunters report spending most of their time preparing data, the remedy is in telemetry and tools rather than in more hunters. Hunts abandoned because data was missing should feed the telemetry backlog directly. A rising share of repeatable hunts, documented in notebooks, shows the programme building lasting capability rather than one-off efforts.

<a id="sec_11_5_4"></a>

### 11.5.4 Deception Measures

**Definition.** Deception measures assess the coverage, health and results of decoys and honeytokens.

**Purpose.** They show whether deception is deployed where it matters and working.

**What it includes.** Number and placement of decoys and honeytokens by attack path; results of monthly alert tests; alerts received and their dispositions; false positives from legitimate tools; and time from deception alert to response.

**Why it is needed.** Deception that is never triggered may be working, or may be broken or misplaced. Measures distinguish the two.

Monthly tests are the main health measure: every decoy and honeytoken should be triggered deliberately and its alert confirmed. A deception alert in a real incident, or in a red team exercise, is strong evidence of value; red team exercises described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> should be checked for whether they triggered deception, and if not, why not.

<a id="sec_11_5_5"></a>

### 11.5.5 Reporting Hunting Value

**Definition.** Hunting value reporting is the presentation of hunting and deception outcomes, coverage and needs to leadership and stakeholders.

**Purpose.** It sustains support for proactive work that is otherwise invisible.

**What it includes.** Outcomes with examples; coverage of priority techniques by detection and hunting; deception health and results; obstacles and needs; and plans for the next period.

**Why it is needed.** Proactive work is the first to be cut when budgets tighten, unless its value is shown.

As with intelligence in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, stories matter. An account of how a hunt found an unapproved remote tool on a store server, removed it and created a detection that later caught a technician’s misuse is more persuasive than a count. Reports should also be honest about hunts that found nothing and what that means.

**Example.** The reference retailer reports hunting quarterly to the security operations service review and annually to the risk forum. Its first annual report showed 34 hunts, 2 confirmed malicious findings with dwell times of 11 days and about 7 months, 14 detections created, 140 unapproved remote tool installations removed, coverage of 38 of 42 priority techniques by either validated detection or a hunt in the past six months, and all honeytokens passing their monthly tests. The red team triggered fake credentials on a store server during its exercise, which raised an alert within two minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting hunts. The programme reports the number of hunts per month, and the number rises as hunts become shorter and shallower. Nothing is found or improved. Report outcomes — incidents, detections, telemetry and hardening changes — and coverage of priority techniques, and explain hunts that found nothing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to judge the hunting programme.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Number of hunts | Programme just started | Easy to measure; encourages shallow hunts |
> | Outcomes and improvements | Hunt records and follow-up tracked | Shows real value; needs discipline |
> | Coverage of priority techniques | Threat profile and detection map in place | Shows gaps closed; less visible to leadership |

<a id="sec-hunting-worked-example"></a>

## 11.6 Worked Example — Hunting for Persistence in the Acquired Estate

**Context and constraints.** The reference retailer’s acquisition of a regional chain with 40 stores, about 46 applications and a security team of three was being integrated over 24 months in three tranches. The intelligence-driven hunt in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> had already found an unapproved remote administration tool on a point-of-sale server in one of the acquired stores. Before connecting the acquired chain’s directory to the retailer’s identity provider and opening wider network paths between the estates, planned for the second tranche, the CISO wanted assurance that no adversary was present in the rest of the acquired estate. The acquired chain had used a different managed service provider for IT support, kept logs for about 30 days and had no EDR on most servers. The integration timetable allowed six weeks for the assessment.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-11-3"></a>



Table 11.3: Options considered for hunting in the acquired estate

| Option | Approach | Main drawback |
|:---|:---|:---|
| External compromise assessment only | Use the retainer firm’s compromise assessment service | Independent; limited by the acquired estate’s sparse telemetry |
| Connect first, monitor afterwards | Integrate on schedule and rely on the retailer’s detections | Fast; any adversary present would gain access to the retailer |
| Deploy sensors, then hunt | Deploy EDR across the acquired estate, collect artefacts, run a set of persistence hunts with the retainer firm’s support | Six weeks of effort; integration delayed by two weeks |



**Outcome.** The retailer chose to deploy sensors and hunt. EDR was deployed to the acquired chain’s servers and back-office computers within two weeks, using unused retainer hours for support. The hunter and two rotating analysts ran seven hypothesis-driven hunts: unapproved remote administration tools; unusual services and scheduled tasks; web shells on internet-facing servers; dormant and unexpected privileged accounts; persistence in start-up locations; connections to the former IT provider’s infrastructure; and rare processes compared with the retailer’s own baseline. The hunts found three unapproved remote administration tools on store servers, two scheduled tasks that connected to the former provider’s management servers, 17 dormant privileged accounts and a web shell on a legacy server that had hosted the acquired chain’s old webshop. The web shell was declared a level 2 incident; it had been placed about seven months earlier, and the limited logs showed no evidence of use in the available 30 days. <a href="#fig-11-5">Figure 11.5</a> shows persistence hunts in the acquired estate and their findings.



<a id="fig-11-5"></a>

![Persistence hunts in the acquired estate and their findings](../../assets/diagrams/rendered/ch11-acquired.png)

*Figure 11.5: Persistence hunts in the acquired estate and their findings*



**Costs and measures.** The assessment took about 40 person-days internally and about 60 retainer hours. All findings were remediated before integration: the remote tools were removed, the scheduled tasks and the former provider’s access were removed, the dormant accounts were disabled, and the legacy server was preserved for forensics and decommissioned. Three of the hunts became detections in the retailer’s set, and the persistence hunt was added to the standard checklist for future acquisitions. Integration proceeded two weeks later than planned.

**Failure scenario.** The hunts’ scope had been built from the acquired chain’s asset list. Three months after integration, network discovery in the acquired headquarters found 11 hosts that were not on the list, including a forgotten file server in a storeroom. One of them had another installation of an unapproved remote administration tool, of the same family found in the hunt; it showed no sign of malicious use, but it had been reachable from the internet throughout. The retailer changed its acquisition checklist so that hunt scope is built from network discovery, identity logs and DHCP and DNS records rather than from the acquired company’s inventory, and repeated the remote tool hunt across the whole acquired estate.

> [!NOTE]
>
> ### Review Checklist — Threat Hunting and Deception
>
> - □ Hunting capacity is planned, with a dedicated hunter or team and protected time.
> - □ Hunts start from hypotheses grounded in intelligence, coverage gaps and environmental changes.
> - □ Hunt scope is built from independent inventories, not only from an asset database.
> - □ Hunters have months of history, query platforms, notebooks and endpoint live query.
> - □ Every hunt is documented with hypothesis, scope, data, outcome and follow-up.
> - □ Hunt findings become detections, risk contributors, telemetry fixes or hardening tickets.
> - □ Honeytokens and decoys sit on the attack paths of the threat profile and are invisible to legitimate users.
> - □ Decoys are registered, excluded from scanners, alert at high priority and are tested monthly.
> - □ Deception touching employees has been reviewed with legal, HR and employee representatives where required.
> - □ Hunting is measured by outcomes, coverage and efficiency, not by the number of hunts.

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Hunting without a hypothesis is browsing; a hypothesis makes the result interpretable whether or not something is found.
- Hunting is limited by recorded data and by tools fast enough to test hypotheses.
- The lasting value of hunting comes from what it leaves behind: detections, telemetry fixes and hardening changes.
- Deception places decoys that legitimate users have no reason to touch, so any interaction is a strong signal.
- Most hunts find nothing, so measures should show outcomes and improvements rather than counts of hunts.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  How should hunting capacity be organized (<a href="#sec-hypothesis-driven-hunting">Section 11.1</a>)?
2.  What is the right hunting environment, and why (<a href="#sec-hunting-data-tools">Section 11.2</a>)?
3.  What should happen to a hunt query that finds real but noisy signals (<a href="#sec-hunts-to-detections">Section 11.3</a>)?
4.  What are the trade-offs of honeytokens, low-interaction decoys and a full deception platform (<a href="#sec-deception-canaries">Section 11.4</a>)?
5.  In hunting the acquired estate, why were 11 hosts missed, and what did it show about the scope of hunts (<a href="#sec-hunting-worked-example">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- MITRE. *MITRE Engage*. Current version.
- Dutch Payments Association. *TaHiTI: Targeted Hunting integrating Threat Intelligence*. 2018.
- Bianco, D. J. and others. *The PEAK Threat Hunting Framework*. Splunk, 2023.
- Rodriguez, R. and Open Threat Research Forge. *ThreatHunter Playbook*. Open-source project, current version (labelled example).
- Lee, R. M. and Lee, R. *The Who, What, Where, When, Why and How of Effective Threat Hunting*. SANS Institute, 2016.

<!-- /library -->

---

← [10. Network, Email and Application Detection](ch10-network-email-application-detection.md) · [Contents](../../README.md) · [12. Triage, Investigation and Case Management](ch12-triage-investigation-case-management.md) →
