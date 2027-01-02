← [2. The Security Operations Operating Model](ch02-security-operations-operating-model.md) · [Contents](../../README.md) · [4. Incident Response Readiness](ch04-incident-response-readiness.md) →

<a id="sec-cyber-threat-intelligence"></a>

# 3. Cyber Threat Intelligence

Detection and response work better when they know what they are looking for. Cyber threat intelligence is the analysed knowledge about adversaries — their goals, capabilities, techniques and infrastructure — that helps an organization decide where to focus detection, how to prioritize alerts and how to respond. Much of what is sold as threat intelligence is raw data: lists of addresses, domains and file hashes with little context. Useful intelligence starts from the organization’s own questions, draws on sources that can answer them, and ends in a change: a new detection, a tuned control, a better decision. This chapter describes how to define intelligence requirements, choose and share sources, build a threat profile for a retailer, turn intelligence into detections and controls, and measure whether the effort is worth it. It builds on the scenario-based risk view of operational resilience in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) and supplies the adversary model that the detection engineering chapters of Part II rely on.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The organization subscribes to threat feeds, but nobody can name a decision they changed.
> - Detection priorities are set by vendor defaults rather than by the adversaries most likely to target the organization.
> - Sector peers share warnings, and the organization has no reliable way to receive, assess and act on them.
> - Leadership asks whether a campaign in the news affects the organization, and the answer takes days.
> - A threat intelligence function is being created or its value questioned.

> [!TIP]
>
> ### Key Takeaway
>
> Start threat intelligence from a short list of questions that decision makers actually need answered, collect from sources chosen to answer them, keep a living threat profile of the adversaries and techniques that matter to the business, and judge intelligence by the detections, controls and decisions it changes, not by the volume of indicators it delivers.

<a id="sec-cti-requirements"></a>

## 3.1 Intelligence Requirements

Intelligence is a service to decision makers. Without requirements, an intelligence function collects whatever is available, reports whatever is interesting and is surprised when nobody uses its output. This section describes the intelligence cycle, the levels at which intelligence serves different audiences, and how to write and maintain the requirements that drive collection and analysis. <a href="#fig-3-1">Figure 3.1</a> shows the intelligence cycle driven by requirements and feedback.



<a id="fig-3-1"></a>

![The intelligence cycle driven by requirements and feedback](../../assets/diagrams/rendered/ch03-cycle.png)

*Figure 3.1: The intelligence cycle driven by requirements and feedback*



<a id="sec_3_1_1"></a>

### 3.1.1 The Intelligence Cycle

**Definition.** The intelligence cycle is the recurring process of direction, collection, processing, analysis, dissemination and feedback through which raw information becomes intelligence that supports decisions.

**Purpose.** The cycle gives structure to intelligence work and ensures that collection follows needs rather than availability.

**What it includes.** Direction, in which requirements are set by the people who will use the intelligence; collection from internal and external sources; processing into a usable form, such as normalized indicators or translated reports; analysis that assesses relevance, confidence and implications; dissemination in a form suited to each audience; and feedback on whether the intelligence was useful.

**Why it is needed.** Without a cycle, intelligence teams drift towards collecting as much as possible and producing reports that nobody reads.

The most neglected steps are the first and the last. Direction requires intelligence analysts to sit with detection engineers, incident responders, fraud analysts and leadership and ask what they need to know. Feedback requires those consumers to say whether the output helped. A small function that runs the whole cycle for a few requirements is more valuable than a large one that collects everything and closes no loops.

<a id="sec_3_1_2"></a>

### 3.1.2 Strategic, Operational and Tactical Intelligence

**Definition.** Strategic, operational and tactical intelligence are the levels at which intelligence serves different audiences, from leadership decisions to day-to-day detection.

**Purpose.** Distinguishing the levels ensures that each audience receives intelligence in the form and at the depth it needs.

**What it includes.** Strategic intelligence on trends, adversary motivations and risk for executives and risk forums; operational intelligence on campaigns, actors and their techniques for security operations leaders and incident responders; and tactical intelligence, such as indicators, detection logic and technical details, for analysts and engineers.

The three levels of intelligence serve different audiences and decisions, as the table summarizes.

<a id="tbl-3-1"></a>



Table 3.1: Strategic, operational and tactical intelligence

| Level | Content | Audience | Example decision |
|:---|:---|:---|:---|
| Strategic | Trends, adversary motivations and risk | Executives and risk forums | Funding for checkout protection |
| Operational | Campaigns, actors and their techniques | Security operations leaders and incident responders | Which hunts to run this month |
| Tactical | Indicators, detection logic and technical details | Analysts and engineers | Which rule to write or indicator to block |



**Why it is needed.** A board does not need hash values, and a detection engineer does not need a geopolitical essay. Mixing levels makes intelligence useless to both.

Each level has a different rhythm. Strategic intelligence might be a quarterly briefing to the risk forum and an input to the annual risk assessment. Operational intelligence is produced when a relevant campaign is reported and drives hunts and detection priorities. Tactical intelligence flows continuously into detection platforms and is consumed by machines as much as by people. Some frameworks also distinguish technical intelligence; in practice it is usually treated as part of the tactical level.

<a id="sec_3_1_3"></a>

### 3.1.3 Priority Intelligence Requirements

**Definition.** Priority intelligence requirements (PIRs) are the small set of questions that the organization’s decision makers most need intelligence to answer.

**Purpose.** PIRs focus collection and analysis on what matters and give a basis for judging whether the intelligence function delivers.

**What it includes.** Questions phrased as decisions, such as “which adversaries are actively targeting e-commerce checkout pages in Europe, and with which techniques?”; the stakeholder who owns each question; the decisions it informs; the sources expected to answer it; and a review date.

**Why it is needed.** Requirements expressed as topics, such as “ransomware”, produce general reports. Requirements expressed as questions tied to decisions produce intelligence that changes something.

Good PIRs are few — usually between five and ten — and specific to the organization’s business, technology and risk scenarios. Each can be broken into more detailed questions that analysts and collection sources can address. PIRs are not permanent: they should be reviewed at least twice a year and whenever the business changes significantly, for example after an acquisition, a new product or a move to a new cloud platform.

<a id="sec_3_1_4"></a>

### 3.1.4 Stakeholders and Consumers

**Definition.** The stakeholders of threat intelligence are the people and teams who set its requirements and consume its output.

**Purpose.** Identifying stakeholders ensures that intelligence reaches the people who can act on it and that their needs drive the work.

**What it includes.** Leadership and the risk forum; security operations and incident responders; detection engineers; vulnerability management and the product security incident response team; fraud and loss prevention; IT and cloud operations; procurement and supplier risk; and communications teams preparing for public incidents.

**Why it is needed.** Intelligence that serves only the security operations centre misses many of its most useful consumers, such as fraud teams who see the business effects of attacks.

Each stakeholder should have an agreed product: a format, a channel and a frequency. Vulnerability management needs to know which vulnerabilities are being exploited in the wild, a need served partly by public catalogues such as the CISA Known Exploited Vulnerabilities catalogue, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization) describes. Fraud teams need early warning of credential stuffing campaigns and new fraud techniques. Procurement needs intelligence on supplier compromises. Writing these products down turns a vague service into specific commitments.

<a id="sec_3_1_5"></a>

### 3.1.5 Reviewing Requirements

**Definition.** Requirements review is the periodic reassessment of intelligence requirements against changes in the business, the threat landscape and stakeholder feedback.

**Purpose.** Review keeps intelligence aligned with what the organization needs now rather than what it needed when the function was set up.

**What it includes.** A scheduled review with stakeholders; feedback on the usefulness of products; changes in risk scenarios and important business services; incidents and near misses that revealed unanswered questions; and the retirement of requirements that no longer matter.

**Why it is needed.** Requirements tend to accumulate. A function that never retires a requirement eventually spreads its effort too thinly to answer any of them well.

Incidents are the richest source of new requirements. After each significant incident, the post-incident review described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> should ask what intelligence would have helped detect or contain it sooner. If the answer is a question nobody was asking, it becomes a candidate requirement. Equally, a requirement that has produced no useful output for a year should be challenged.

**Example.** The reference retailer had subscribed to commercial threat feeds and a sector mailing list, but its intelligence work was done by one analyst who forwarded interesting reports. The new function, one intelligence analyst in the detection engineering team supported by half of a detection engineer’s time, held workshops with security operations, fraud, the e-commerce leadership and the risk forum. It agreed eight PIRs, including which adversaries target checkout pages with card-skimming scripts, which credential stuffing campaigns target European retailers, which ransomware groups exploit retail suppliers’ remote access, and which vulnerabilities in the retailer’s edge devices are being exploited.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting without questions. The intelligence function subscribes to every available feed and reports on every major campaign, but cannot say what decision any report informed. Consumers stop reading. Agree a short list of priority intelligence requirements with named owners, and judge each product by whether it answers one of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how intelligence requirements are set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Analyst-defined topics | No stakeholder engagement yet; starting out | Fast start; risk of irrelevant output |
> | Stakeholder PIRs | Stakeholders willing to engage; defined risk scenarios | Focused, valued output; needs regular review |
> | Scenario-driven requirements | Mature risk scenarios and detection programme | Tight link to detections; may miss emerging threats |

<a id="sec-cti-sources-sharing"></a>

## 3.2 Sources and Sharing

Intelligence draws on many sources: the organization’s own incidents and telemetry, commercial providers, open sources, government agencies and sector peers. Each has strengths and weaknesses, and the most valuable is often the one most organizations neglect: their own data. This section describes the main types of source, the standards for exchanging intelligence, the rules for sharing it safely and the platforms that hold it together. <a href="#fig-3-2">Figure 3.2</a> shows intelligence sources and sharing communities around the organization.



<a id="fig-3-2"></a>

![Intelligence sources and sharing communities around the organization](../../assets/diagrams/rendered/ch03-sharing.png)

*Figure 3.2: Intelligence sources and sharing communities around the organization*



<a id="sec_3_2_1"></a>

### 3.2.1 Internal Sources

**Definition.** Internal intelligence sources are the organization’s own records of attacks, incidents, investigations, fraud cases and telemetry.

**Purpose.** Internal sources provide the most relevant intelligence, because they describe the adversaries actually targeting the organization.

**What it includes.** Incident and case records; findings from investigations and forensics; blocked phishing emails and their payloads; web application firewall and bot management logs; fraud cases; reports from staff and customers; vulnerability disclosure reports; and results of threat hunts and red team exercises.

**Why it is needed.** External intelligence describes what is happening to others. Internal intelligence describes what is happening to the organization itself.

Internal sources are often scattered across tools and teams and never analysed together. A phishing campaign blocked at the email gateway, a spike in failed sign-ins on the website and a cluster of fraudulent orders may be the same adversary, but they appear in three different systems owned by three teams. Bringing them together, even through a weekly review, often reveals more than any commercial feed. Case records become far more valuable when incidents are tagged with techniques and, where possible, attributed to activity clusters.

<a id="sec_3_2_2"></a>

### 3.2.2 Commercial and Open Sources

**Definition.** Commercial and open intelligence sources are external providers of threat data and analysis, paid or freely available.

**Purpose.** External sources show campaigns, techniques and infrastructure that the organization has not yet encountered.

**What it includes.** Commercial intelligence platforms and reports; vendor research published by security companies; open-source feeds of indicators; reports from national cybersecurity agencies and ENISA; public catalogues such as <span data-source="mitre-attack">MITRE ATT&CK;</span> and the CISA Known Exploited Vulnerabilities catalogue; and researchers’ publications.

**Why it is needed.** No organization sees enough attacks to understand the landscape alone.

The quality of external sources varies widely. Indicator feeds, in particular, often contain stale, shared or wrongly attributed entries, and their volume overwhelms analysts and detection platforms alike. Feeds should be evaluated against the PIRs and measured over time: how many of their indicators matched real activity, how many caused false positives, and how much unique value they added. Narrative reports on campaigns are usually more useful for detection engineering than indicator lists, because they describe techniques that persist when infrastructure changes.

<a id="sec_3_2_3"></a>

### 3.2.3 Sharing Communities

**Definition.** Sharing communities are groups of organizations that exchange threat information under agreed rules, such as sector information sharing and analysis centres (ISACs), national CSIRT networks and trusted peer groups.

**Purpose.** Communities provide early, relevant warnings from organizations that face similar adversaries.

**What it includes.** Sector ISACs, such as those serving retail and hospitality; national CSIRTs and the information-sharing arrangements encouraged by <span data-source="eu-directive-2022-2555">NIS2</span>; supplier and customer communities; informal peer groups of security leaders; and community platforms for exchanging indicators and reports.

**Why it is needed.** Adversaries often target sectors in campaigns. A warning from a peer attacked yesterday can be the most valuable intelligence an organization receives.

Communities work on reciprocity and trust. Organizations that only consume, never share, gain less over time, because peers share more with those who contribute. Sharing does not need to expose sensitive details: indicators, techniques and lessons can be shared without naming victims or systems. NIS2 explicitly encourages voluntary information-sharing arrangements between entities, and many national CSIRTs run sector channels. The legal and privacy questions of sharing should be settled once, with a sharing policy approved by legal, so that analysts can share quickly during an incident.

<a id="sec_3_2_4"></a>

### 3.2.4 Exchange Standards and Sharing Rules

**Definition.** Exchange standards and sharing rules are the formats, protocols and markings that let intelligence be shared consistently and safely, such as <span data-source="stix-2-1">STIX</span>, <span data-source="taxii-2-1">TAXII</span> and the <span data-source="tlp-2-0">Traffic Light Protocol</span> (TLP).

**Purpose.** Standards make intelligence machine-readable and portable; markings tell recipients how widely they may pass it on.

**What it includes.** STIX 2.1, the OASIS standard for structured threat information, which represents objects such as indicators, attack patterns, threat actors, campaigns and relationships; TAXII 2.1, the OASIS protocol for exchanging STIX over HTTPS; TLP 2.0, maintained by FIRST, with the labels TLP:RED, TLP:AMBER+STRICT, TLP:AMBER, TLP:GREEN and TLP:CLEAR; and the organization’s own handling rules.

The TLP 2.0 labels set how far shared information may travel, as the table summarizes.

<a id="tbl-3-2"></a>



Table 3.2: TLP 2.0 labels and how far each may be shared

| Label | May be shared with |
|:---|:---|
| TLP:RED | Only the people present when it was shared |
| TLP:AMBER+STRICT | The recipient’s own organization only |
| TLP:AMBER | The recipient’s organization and its clients, on a need-to-know basis |
| TLP:GREEN | The recipient’s community, but not publicly |
| TLP:CLEAR | Anyone, without restriction |



**Why it is needed.** Without standards, every source arrives in a different format and must be handled by hand. Without markings, sensitive information leaks or useful information is hoarded.

TLP is the most important habit to establish. Every report the organization receives or produces should carry a TLP label, and analysts should know what each label permits. TLP:AMBER+STRICT, introduced in TLP 2.0, restricts sharing to the recipient’s own organization, while TLP:AMBER also allows sharing with the recipient’s clients where needed. STIX and TAXII matter most when intelligence is exchanged automatically between platforms; a small function can start with human-readable reports and adopt the standards as volume grows.

<a id="sec_3_2_5"></a>

### 3.2.5 Intelligence Platforms

**Definition.** A threat intelligence platform is a system that collects, normalizes, enriches, stores and distributes intelligence from many sources.

**Purpose.** The platform turns scattered sources into a managed knowledge base and feeds detection and response tools.

**What it includes.** Ingestion from feeds, communities and internal sources; normalization to a common model such as <span data-source="stix-2-1">STIX</span>; deduplication, scoring and expiry of indicators; links between indicators, techniques, campaigns and actors; distribution to the SIEM, endpoint, email and network controls; and analyst workspaces for reports.

**Why it is needed.** Without a platform, indicators are copied into tools by hand, never expire and lose their context.

Expiry is the most important feature and the most often ignored. Infrastructure used by adversaries changes quickly; an address that hosted a command-and-control server last month may host a legitimate service today. Indicators without expiry accumulate until they cause false positives and slow detection platforms. Each indicator type should have a default lifetime, extended only when the indicator is seen again. Small organizations can start with an open-source platform or the intelligence features of their SIEM before buying a dedicated product.

**Example.** The reference retailer received 14 indicator feeds, contributing about 250,000 indicators a day to its SIEM, none of which expired. An evaluation over three months found that nine feeds had produced no true positive matches and that most false positives came from two feeds containing shared hosting addresses. The retailer retired the nine feeds, introduced default expiry of 30 days for addresses and 90 days for domains, joined a European retail sharing community and began contributing anonymized indicators and techniques from its own incidents, marked with TLP labels under a sharing policy approved by legal.

> [!WARNING]
>
> ### Common Pitfall
>
> Indicators forever. Indicators are loaded into detection tools and never removed. Within a year, the lists hold millions of entries, many pointing to infrastructure now used legitimately, and false positives rise while matching slows. Give every indicator a source, a confidence and an expiry, and measure each feed’s true and false positives before renewing it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main sources of external intelligence.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open sources and communities | Limited budget; active sector community | Relevant and cheap; needs analyst time to process |
> | Commercial intelligence service | Need for curated analysis and broad coverage | Context and analyst support; cost; risk of generic output |
> | Both, measured against PIRs | Established function with clear requirements | Best coverage; requires evaluation and pruning |

<a id="sec-cti-retail-threat-profile"></a>

## 3.3 A Threat Profile for Retail

A threat profile describes the adversaries most likely to target an organization, what they want, how they operate and which of their techniques matter most. It connects intelligence to the risk scenarios of security architecture and to the detection priorities of Part II. This section describes the adversaries that typically target retailers, how to model them with <span data-source="mitre-attack">ATT&CK;</span> and complementary models, and how to keep the profile current. <a href="#fig-3-3">Figure 3.3</a> shows the retailer’s threat profile: adversary classes, goals and priority techniques.



<a id="fig-3-3"></a>

![The retailer’s threat profile: adversary classes, goals and priority techniques](../../assets/diagrams/rendered/ch03-profile.png)

*Figure 3.3: The retailer’s threat profile: adversary classes, goals and priority techniques*



<a id="sec_3_3_1"></a>

### 3.3.1 Adversary Classes in Retail

**Definition.** Adversary classes are groups of threat actors with similar motivations, capabilities and methods, such as financially motivated criminals, ransomware operators, fraud crews, hacktivists and state-sponsored groups.

**Purpose.** Classes let the organization reason about likely threats without tracking every named group.

**What it includes.** Card-skimming groups that inject scripts into checkout pages; ransomware operators and their affiliates who gain access through phishing, exposed services or suppliers; credential stuffing and account takeover crews who monetize loyalty points, stored value and fraudulent orders; gift card and refund fraud crews; access brokers who sell footholds to others; hacktivists who disrupt websites with denial-of-service attacks during high-profile events; and, less often for retailers, state-sponsored groups interested in suppliers or intellectual property.

**Why it is needed.** A retailer’s adversaries differ from a bank’s or a government’s. Detection effort spent on threats that do not target the business is effort not spent on those that do.

Retail has particular features that shape its threats: large numbers of customer accounts with stored value, high-volume online payments, many stores with distributed systems, seasonal peaks when defenders are stretched and attackers are active, and long supplier chains with remote access. ENISA’s annual threat landscape reports and sector reports from ISACs give a view of which classes are currently most active. The organization’s own incident history is the best guide to which ones target it.

AI changes these classes less than headlines suggest, and the profile should say so. The retailer’s assessment is that AI raises the likelihood and lowers the cost of attacks it already faces, through more convincing phishing in more languages, faster reconnaissance and exploitation, and voice and video impersonation for payment fraud, rather than creating a new class of adversary (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>). Intelligence about AI use is recorded against the existing classes as a capability, and <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> is used alongside <span data-source="mitre-attack">ATT&CK;</span> for techniques aimed at the retailer’s own AI systems, such as prompt injection against the shopping assistant. Reports that claim AI-enabled attacks deserve the same scrutiny of evidence as any other: many describe what is possible, few describe operations that were observed.

<a id="sec_3_3_2"></a>

### 3.3.2 Modelling Techniques With ATT&CK;

**Definition.** Technique modelling with <span data-source="mitre-attack">ATT&CK;</span> is the description of adversary behaviour using the tactics, techniques and sub-techniques of the MITRE ATT&CK; knowledge base.

**Purpose.** ATT&CK; gives a common language for describing what adversaries do and for measuring which behaviours the organization can detect.

**What it includes.** The ATT&CK; matrices for enterprise, cloud, mobile and industrial control systems; tactics such as initial access, credential access and exfiltration; techniques and sub-techniques with examples of use by named groups; data sources and detection guidance; and the mapping of each adversary class to the techniques it uses.

**Why it is needed.** Without a common language, intelligence reports, detections and red team findings cannot be compared, and coverage cannot be measured.

The result of modelling is a prioritized list of techniques: those used by several relevant adversary classes, against the organization’s technology, with significant impact. This list drives detection engineering in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> and coverage measurement in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>. ATT&CK; has limits: it describes enterprise intrusions well but business-layer abuse, such as refund fraud or loyalty point theft, only partly. A retailer therefore needs to complement ATT&CK; with its own catalogue of business abuse patterns, as <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> noted.

<a id="sec_3_3_3"></a>

### 3.3.3 Complementary Models

**Definition.** Complementary models are analytical frameworks used alongside <span data-source="mitre-attack">ATT&CK;</span> to reason about adversaries, such as the <span data-source="caltagirone-2013-diamond-model-intrusion">Diamond Model</span> of Intrusion Analysis and the Pyramid of Pain.

**Purpose.** These models help analysts link events into campaigns and decide which kinds of intelligence are worth acting on.

**What it includes.** The Diamond Model, which describes each intrusion event by adversary, capability, infrastructure and victim and the relationships between them; the Pyramid of Pain, which ranks indicators by how much effort it costs an adversary to change them, from hash values at the bottom to tactics, techniques and procedures at the top; and the intrusion kill chain described in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>.

**Why it is needed.** ATT&CK; describes behaviour; the complementary models help analysts cluster activity and prioritize their own effort.

The Pyramid of Pain is the most practical guide for detection priorities. Blocking a hash or an address costs an adversary almost nothing; detecting a technique, such as credential dumping from memory or the creation of a scheduled task by an unusual process, forces the adversary to change how they operate. Intelligence that describes behaviour is therefore worth more for detection engineering than intelligence that lists indicators, even though indicators are easier to load into tools.

<a id="sec_3_3_4"></a>

### 3.3.4 Mapping Threats to Scenarios and Assets

**Definition.** Threat mapping is the linking of adversary classes and techniques to the organization’s risk scenarios, important business services and crown jewel assets.

**Purpose.** Mapping shows where each threat would cause harm and which detections protect which services.

**What it includes.** The risk scenarios of security architecture, such as store ransomware, checkout skimming and account takeover; the crown jewels and important business services they affect; the techniques each scenario requires; the telemetry needed to detect them; and current detection coverage.

**Why it is needed.** A list of techniques without business context does not tell detection engineers where to start or leadership why it matters.

The mapping is the bridge between intelligence and the rest of the book. For each priority scenario, it shows the path an adversary would take, the techniques at each step and the points where the organization can detect them. It reuses the scenarios and crown jewels already defined by the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-attack-paths) and the impact tolerances of [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience), so that detection priorities and resilience priorities are expressed in the same terms.

<a id="sec_3_3_5"></a>

### 3.3.5 Keeping the Profile Current

**Definition.** Profile maintenance is the regular update of the threat profile as adversaries, the business and the technology change.

**Purpose.** A current profile keeps detection priorities aligned with the threats that matter now.

**What it includes.** A scheduled review, at least quarterly; updates after significant incidents or sector campaigns; changes in the business such as acquisitions or new channels; updates to <span data-source="mitre-attack">ATT&CK;</span> and other models; and a version history so that changes in coverage can be explained.

**Why it is needed.** Adversaries adapt. A profile written once becomes a historical document within a year.

The profile should be short enough to be read by detection engineers, incident responders and the risk forum. A few pages describing each adversary class, its goals and its priority techniques, with a matrix of techniques against scenarios, is usually enough. Longer actor dossiers can sit behind it for analysts who need them. Changes to the profile should trigger a review of detection priorities, so that intelligence and engineering stay connected.

**Example.** The reference retailer’s first threat profile described six adversary classes: card-skimming groups, ransomware operators and access brokers, credential stuffing crews, gift card and refund fraud crews, hacktivists disrupting websites during sales events, and supplier compromise as an entry path for others. Mapping their techniques against the store ransomware, checkout skimming and account takeover scenarios produced 42 priority ATT&CK; techniques and 9 business abuse patterns. The emulation in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> had tested 30 of the techniques; the remaining 12 were added to the detection backlog.

> [!WARNING]
>
> ### Common Pitfall
>
> The actor encyclopaedia. The intelligence team maintains detailed dossiers on dozens of named groups, most of which have never targeted the sector. Detection engineers cannot find the techniques that matter. Keep a short profile of adversary classes and priority techniques mapped to the organization’s scenarios, and hold actor detail behind it for analysts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the unit of the threat profile.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Named threat groups | Mature function; attribution matters for response | Precise; heavy to maintain; groups rename and split |
> | Adversary classes with techniques | Most organizations; detection-driven profile | Stable and usable; less precise for attribution |
> | Scenarios only | Early stage; no intelligence analyst | Simple; weak link to adversary behaviour |

<a id="sec-cti-to-detections"></a>

## 3.4 From Intelligence to Detections and Controls

Intelligence earns its keep when it changes something: a detection is written, a control is tightened, a hunt is launched, a decision is made. This section describes how intelligence flows into detection engineering, threat hunting, preventive controls, vulnerability prioritization and incident response, and how to make the handoffs reliable. <a href="#fig-3-4">Figure 3.4</a> shows five uses of threat intelligence.



<a id="fig-3-4"></a>

![Five uses of threat intelligence](../../assets/diagrams/rendered/ch03-intel-uses.png)

*Figure 3.4: Five uses of threat intelligence*



<a id="sec_3_4_1"></a>

### 3.4.1 Intelligence-Driven Detection

**Definition.** Intelligence-driven detection is the creation and prioritization of detections based on the techniques that relevant adversaries are known to use.

**Purpose.** It directs detection engineering effort towards behaviours that matter, rather than towards whatever content a tool provides by default.

**What it includes.** Detection requests from intelligence analysts to detection engineers, with the technique, its context, example procedures and the expected telemetry; prioritization by the threat profile; behavioural detections rather than indicator matching wherever possible; and tests that reproduce the technique.

**Why it is needed.** Default detection content covers generic threats and often misses the techniques specific to the organization’s adversaries and technology.

The handoff works best as a structured request in the detection engineering backlog described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>. A good request explains which adversary uses the technique, how it appears in the organization’s environment, which telemetry would show it and how it could be emulated. Detection engineers then decide whether existing content covers it, whether a new detection is needed or whether the telemetry is missing. Each outcome is useful intelligence in itself.

<a id="sec_3_4_2"></a>

### 3.4.2 Intelligence-Driven Hunting

**Definition.** Intelligence-driven hunting is the proactive search for adversary activity that existing detections might have missed, based on hypotheses derived from intelligence.

**Purpose.** Hunting tests whether a reported threat is already present in the environment and discovers gaps in detection.

**What it includes.** Hypotheses based on campaign reports, such as “an adversary using this remote administration tool is present on store servers”; queries across historical telemetry; investigation of matches; and conversion of findings into detections.

**Why it is needed.** When a relevant campaign is reported, the organization needs to know not only whether it can detect it in future but whether it has already happened.

<a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> describes hunting in depth. The important link for intelligence is speed: when a sector peer reports a campaign, a hunt in the following days may find activity before it causes harm. This depends on retaining telemetry long enough to look back, which is one of the telemetry decisions in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>. A hunt that finds nothing is still valuable if it confirms that the telemetry exists and produces a detection for the future.

<a id="sec_3_4_3"></a>

### 3.4.3 Informing Preventive Controls

**Definition.** Intelligence-informed prevention is the use of threat intelligence to adjust preventive controls, such as email filtering, web application firewall rules, access policies and hardening.

**Purpose.** Intelligence helps prevention focus on the paths adversaries currently use.

**What it includes.** Blocking of high-confidence indicators at gateways; tuning of email and web filters for current phishing themes; hardening against techniques in the threat profile; conditional access rules responding to campaigns; and input to architecture decisions about exposed services and supplier access.

**Why it is needed.** Detection is not the only consumer of intelligence. A technique that can be prevented cheaply should be.

Automated blocking based on indicators needs care. High-confidence indicators from trusted sources can be blocked automatically at email and web gateways, but indicators of shared infrastructure, such as content delivery networks and cloud hosting, can block legitimate services. Rules should define which sources and confidence levels may be blocked automatically, which require review, and which are used only for detection. The architecture decisions of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-risk-based-architecture) also benefit from strategic intelligence, for example on the exploitation of edge devices.

<a id="sec_3_4_4"></a>

### 3.4.4 Prioritizing Vulnerabilities

**Definition.** Intelligence-informed vulnerability prioritization is the use of information about exploitation in the wild to decide which vulnerabilities to fix first.

**Purpose.** It concentrates remediation effort on vulnerabilities adversaries actually use.

**What it includes.** Catalogues of known exploited vulnerabilities such as the CISA KEV catalogue; exploitation probability scores such as EPSS; reports of exploitation by groups in the threat profile; and alerts to vulnerability management and asset owners when a vulnerability in the organization’s technology is exploited.

**Why it is needed.** Organizations face far more vulnerabilities than they can fix quickly. Exploitation status is one of the strongest predictors of risk.

The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization) describes vulnerability management for the organization’s own software, including the use of stakeholder-specific decision models. Security operations and intelligence contribute the external view: when an edge device vulnerability is exploited by a ransomware group in the profile, the intelligence team alerts vulnerability management and detection engineering at the same time, so that patching and detection of exploitation proceed in parallel.

<a id="sec_3_4_5"></a>

### 3.4.5 Supporting Incident Response

**Definition.** Intelligence support to incident response is the provision of context about the adversary, their techniques and likely next steps during an active incident.

**Purpose.** Context helps responders scope the incident, anticipate the adversary and choose containment actions.

**What it includes.** Identification of the adversary class or campaign from observed techniques and infrastructure; expected next steps and objectives; indicators to search for across the environment; information shared by peers about the same campaign; and assessments for leadership of likely impact and intent.

**Why it is needed.** Responders who know that a technique is typical of a ransomware affiliate preparing for encryption act differently from those who think it is an isolated malware infection.

An intelligence analyst should be part of the response team for significant incidents, as described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>. Their role is not attribution for its own sake but practical context: which systems the adversary is likely to target next, what persistence mechanisms to look for and whether peers have seen the same activity. After the incident, the analyst captures what was learned as internal intelligence and, where appropriate, shares it with the community.

**Example.** At the reference retailer, intelligence products had been emailed to a security operations distribution list. The new process routes each relevant report to one of four destinations: a detection request in the engineering backlog, a hunt hypothesis, a control change ticket for the owning team, or a vulnerability alert. Indicators from the sector community with high confidence are blocked automatically at the email and web gateways; all others feed detection only. In the first six months, intelligence produced 23 detection requests, 11 hunts and 7 control changes.

> [!WARNING]
>
> ### Common Pitfall
>
> Reports without routes. Intelligence analysts write good reports and send them to a distribution list. Some readers act; most assume someone else will. Route every actionable item to a named destination — a detection request, a hunt, a control change or a vulnerability alert — and track it to closure.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how indicators from external intelligence are used.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Detection only | Uncertain source quality; risk of blocking legitimate services | No business disruption; adversary activity still reaches systems |
> | Automatic blocking for high-confidence sources | Trusted sources; indicators with expiry and confidence | Fast prevention; risk of blocking shared infrastructure |
> | Reviewed blocking | Moderate confidence; analyst capacity available | Balanced; slower than automation |

<a id="sec-cti-measuring"></a>

## 3.5 Measuring Intelligence Value

Threat intelligence is hard to measure, and functions that cannot show their value are among the first to be cut. Measurement should focus on whether intelligence changes decisions and outcomes rather than on how much is collected. This section describes measures of output, impact, timeliness and stakeholder satisfaction, and how to report them.

<a id="sec_3_5_1"></a>

### 3.5.1 Output Measures

**Definition.** Output measures count what the intelligence function produces, such as reports, detection requests, hunts and indicators.

**Purpose.** Output measures show activity and capacity, and help balance effort across stakeholders.

**What it includes.** Number of products by type and stakeholder; detection requests raised; hunts proposed; control changes recommended; indicators added and expired; and contributions shared with communities.

**Why it is needed.** Output is the starting point for measuring impact, and shows whether the function serves all its stakeholders or only one.

Output measures alone are misleading. A function that produces more reports is not necessarily more useful, and a growing indicator count is often a warning sign rather than an achievement. Output should be reported alongside impact and with attention to balance: if all products go to security operations and none to fraud or vulnerability management, the requirements may be out of date.

<a id="sec_3_5_2"></a>

### 3.5.2 Impact Measures

**Definition.** Impact measures assess the changes intelligence caused, such as detections created, threats found, controls improved and decisions informed.

**Purpose.** Impact measures show whether intelligence makes the organization safer.

**What it includes.** Detections created from intelligence and their true positive matches; hunts that found activity; incidents detected or scoped with intelligence input; control changes implemented; vulnerabilities prioritized because of exploitation intelligence; and decisions by leadership informed by strategic intelligence.

**Why it is needed.** Impact is the only convincing answer to the question of whether intelligence is worth its cost.

Impact requires traceability: each detection, hunt and control change should record whether it originated from intelligence and from which source. This makes it possible to report, for example, that a share of true positive detections in a year came from intelligence-driven content, and which sources contributed. Traceability also supports source evaluation, showing which feeds and communities produce results.

<a id="sec_3_5_3"></a>

### 3.5.3 Timeliness Measures

**Definition.** Timeliness measures track how quickly intelligence moves from receipt to action.

**Purpose.** Timeliness matters because the value of much intelligence decays quickly as adversaries move on.

**What it includes.** Time from receipt of a relevant report to assessment; time from assessment to detection deployed or hunt completed; time from exploitation report to vulnerability alert; and time to answer leadership questions about campaigns in the news.

**Why it is needed.** A warning that takes two weeks to become a detection may arrive after the campaign has ended.

Timeliness targets should differ by product. A high-relevance sector warning about an active campaign might have a target of assessment within four hours and a hunt within two working days. A strategic report on trends has no such urgency. Measuring time to answer “are we affected?” questions from leadership is particularly useful, because it reflects how well intelligence, asset inventory and telemetry work together.

<a id="sec_3_5_4"></a>

### 3.5.4 Stakeholder Feedback

**Definition.** Stakeholder feedback is the structured collection of consumers’ views on the relevance, timeliness and usefulness of intelligence products.

**Purpose.** Feedback closes the intelligence cycle and guides changes in requirements and products.

**What it includes.** Feedback options on each product; periodic surveys of stakeholders; review meetings with key consumers; and analysis of which products are read and acted on.

**Why it is needed.** Producers are poor judges of their own usefulness. Only consumers can say whether a product helped.

Feedback should be lightweight. A one-click rating on each product and a short quarterly conversation with each stakeholder group give enough signal. Persistent low ratings for a product suggest it should be changed or stopped; persistent requests for something not produced suggest a missing requirement.

<a id="sec_3_5_5"></a>

### 3.5.5 Reporting Intelligence Value

**Definition.** Intelligence value reporting is the regular presentation of output, impact, timeliness and feedback to the people who fund and direct the function.

**Purpose.** Reporting sustains support for intelligence and connects it to the organization’s risk management.

**What it includes.** A short summary of the threat landscape for the organization; impact measures with examples; timeliness against targets; source evaluation results; changes to requirements; and gaps or decisions needed.

**Why it is needed.** Without reporting, intelligence becomes invisible when it works, because its successes are threats that did not cause harm.

The most persuasive reporting combines measures with stories. A statement that intelligence produced 23 detection requests is useful; an account of how a sector warning led to a hunt that found and removed an unauthorized remote access tool before a campaign reached the organization is memorable. Reports should also be honest about what intelligence did not achieve, such as requirements it could not answer.

**Example.** The reference retailer’s intelligence function reports quarterly to the security operations service review and twice a year to the risk forum. After its first year, it reported that 18 percent of true positive detections came from intelligence-driven content, that the median time from a high-relevance sector warning to a completed hunt was two working days, that stakeholder ratings averaged four out of five, and that two PIRs, on point-of-sale threats and on supplier remote access, had produced most of the impact. The PIR on hacktivist activity was merged into the denial-of-service scenario owned by reliability operations.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting indicators. The intelligence function reports that it processed millions of indicators, and leadership assumes it is effective. Nobody asks how many led to a true detection. Report impact — detections, hunts, control changes and decisions traced to intelligence — and the time from receipt to action.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to judge the intelligence function’s value.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Output measures | Function is new; traceability not yet in place | Easy to collect; says little about value |
> | Impact with traceability | Detections and hunts record their origin | Shows real value; needs discipline in recording |
> | Stakeholder satisfaction | Many consumers with different needs | Captures perceived value; subjective |

<a id="sec-cti-worked-example"></a>

## 3.6 Worked Example — Acting on a Report of a POS Malware Campaign

**Context and constraints.** In the autumn, the European retail sharing community circulated a report, marked TLP:AMBER, about a campaign against retailers’ store systems. The adversary gained access through store support suppliers’ remote administration tools, moved laterally to point-of-sale servers, deployed memory-scraping malware aimed at payment data and, at two victims, staged ransomware before the peak season. The report included 31 indicators and described the techniques used. The reference retailer’s card data is encrypted at the payment terminal and tokenized by its payment provider, so memory scraping on point-of-sale servers should find no usable card numbers; but the same servers hold loyalty data and are part of the store ransomware scenario, and the retailer had recently integrated stores from an acquired chain with a different support supplier.

**Alternatives considered.** Three responses were considered.

<a id="tbl-3-3"></a>



Table 3.3: Options considered for acting on the POS malware report

| Option | Approach | Main drawback |
|:---|:---|:---|
| Load indicators only | Add the 31 indicators to the SIEM and gateways | Fast; misses the adversary if infrastructure has changed |
| Assess as not applicable | Rely on terminal encryption and tokenization | No effort; ignores the ransomware and loyalty data risk |
| Full intelligence response | Assess applicability, hunt, write behavioural detections, review supplier access | More effort; needs store telemetry and supplier cooperation |



**Outcome.** The retailer chose the full response. The intelligence analyst assessed the report within four hours and mapped the campaign to the store ransomware scenario, identifying seven techniques, four of which had no validated detection. A hunt over 90 days of store telemetry searched for the remote administration tool, the lateral movement pattern and the persistence mechanism described in the report. It found the same remote administration tool on one point-of-sale server in an acquired store, installed by the acquired chain’s former support supplier and still reachable from the internet. There was no sign of malicious use; the tool was removed, the supplier’s access was revoked and all acquired stores were checked. Detection engineers wrote four behavioural detections for the missing techniques, tested them by emulation in a lab store and deployed them within two working days. High-confidence indicators were blocked at the gateways and the rest used for detection. <a href="#fig-3-5">Figure 3.5</a> shows the path from sector report to hunt, detections and control changes.



<a id="fig-3-5"></a>

![From sector report to hunt, detections and control changes](../../assets/diagrams/rendered/ch03-pos-campaign.png)

*Figure 3.5: From sector report to hunt, detections and control changes*



**Costs and measures.** The response took about nine person-days across intelligence, hunting, detection engineering and store IT. The retailer shared anonymized findings about the unmanaged remote administration tool with the community under TLP:AMBER. The four new detections raised coverage of the store ransomware scenario’s techniques from 19 to 23 of 26. In the following quarter, one of the new detections fired on an internal IT technician using an unapproved tool, leading to a policy clarification rather than an incident.

**Failure scenario.** Among the high-confidence indicators blocked automatically was an address that, by the time it was loaded, belonged to a content delivery network serving images for the retailer’s loyalty app. For about 40 minutes, customers saw the app without product images until an analyst traced the block and removed it. The retailer changed its rules: indicators that resolve to known shared infrastructure — content delivery networks, major cloud providers and hosting platforms — are never blocked automatically, every blocked indicator is checked against an allow list of the retailer’s own dependencies before deployment, and automatic blocks expire after 30 days unless renewed.

> [!NOTE]
>
> ### Review Checklist — Cyber Threat Intelligence
>
> - □ A short list of priority intelligence requirements has named owners and a review date.
> - □ Each stakeholder group has an agreed intelligence product, format and channel.
> - □ Internal sources — incidents, fraud cases, blocked attacks — are analysed together as intelligence.
> - □ External feeds are evaluated against requirements and measured for true and false positives.
> - □ The organization shares as well as receives intelligence, under a policy approved by legal and <span data-source="tlp-2-0">TLP 2.0</span> labels.
> - □ Every indicator has a source, a confidence and an expiry.
> - □ A threat profile of adversary classes and priority techniques is mapped to risk scenarios and crown jewels.
> - □ Actionable intelligence is routed to a detection request, hunt, control change or vulnerability alert.
> - □ Automatic blocking excludes shared infrastructure and the organization’s own dependencies.
> - □ Intelligence value is reported as impact and timeliness, not volume.

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Intelligence is a service to decision makers, and without requirements it collects and reports whatever is available.
- Each source of intelligence, internal, commercial, open, governmental or from peers, has strengths and weaknesses.
- A threat profile connects intelligence to the organization: which adversaries are likely, what they want and which techniques matter most.
- Intelligence earns its keep when it changes a detection, a control, a hunt or a decision.
- Intelligence functions that cannot show their value are among the first to be cut, so measures should show changed decisions and outcomes.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  What are the trade-offs of analyst-defined topics, stakeholder PIRs and scenario-driven requirements (<a href="#sec-cti-requirements">Section 3.1</a>)?
2.  How should external intelligence sources be chosen and judged (<a href="#sec-cti-sources-sharing">Section 3.2</a>)?
3.  Why do most organizations build the threat profile around adversary classes with techniques rather than named groups (<a href="#sec-cti-retail-threat-profile">Section 3.3</a>)?
4.  When is automatic blocking of indicators acceptable, and when should blocking be reviewed (<a href="#sec-cti-to-detections">Section 3.4</a>)?
5.  In acting on the POS malware report, why did an automatic block remove images from the loyalty app, and which rule was added for shared infrastructure (<a href="#sec-cti-worked-example">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Roberts, S. J. and Brown, R. *Intelligence-Driven Incident Response: Outwitting the Adversary*. 2nd ed. O’Reilly, 2023.
- OASIS. *STIX Version 2.1*. OASIS Standard, 2021.
- OASIS. *TAXII Version 2.1*. OASIS Standard, 2021.
- Forum of Incident Response and Security Teams. *Traffic Light Protocol (TLP)*. Version 2.0, 2022.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version.
- European Union Agency for Cybersecurity (ENISA). *ENISA Threat Landscape*. Annual report.
- Caltagirone, S., Pendergast, A. and Betz, C. *The Diamond Model of Intrusion Analysis*. Center for Cyber Intelligence Analysis and Threat Research, 2013.
- Bianco, D. J. “The Pyramid of Pain”. Blog post, 2013.
- Mandiant. *M-Trends 2026*. Google Cloud, 2026.
- Verizon. *2026 Data Breach Investigations Report*. Verizon, 2026.

<!-- /library -->

---

← [2. The Security Operations Operating Model](ch02-security-operations-operating-model.md) · [Contents](../../README.md) · [4. Incident Response Readiness](ch04-incident-response-readiness.md) →
