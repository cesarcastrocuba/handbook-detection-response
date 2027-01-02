← [16. Incident Playbooks](ch16-incident-playbooks.md) · [Contents](../../README.md) · [18. Regulatory Notification and Reporting](ch18-regulatory-notification.md) →

<a id="sec-crisis-management"></a>

# 17. Crisis Management and Communication

Most incidents are handled by the security team and the incident commander. A few become crises: they threaten the organization’s operations, finances, reputation or legal standing, demand decisions only executives can make, and draw the attention of customers, staff, regulators and the media. In a crisis, technical response is necessary but not sufficient. The organization must decide quickly with incomplete information, keep trading where it can, and communicate in a way that preserves trust. Crisis management is a discipline of its own, described in ISO 22361, and it must be joined to incident response and business continuity before the crisis comes. This chapter describes crisis structures, executive decisions under pressure, communication with customers, staff and the media, working with law enforcement and authorities, and coordination with business continuity. It builds on the crisis and continuity design in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) and on the incident roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The executive team has never met as a crisis team, even in an exercise.
> - It is unclear who decides to shut down a service, pay a ransom or make a public statement.
> - Customer and media statements are written from scratch during each incident.
> - Security incident response and business continuity plans were written by different teams and do not refer to each other.
> - A past incident left staff hearing about it first from the news.

> [!TIP]
>
> ### Key Takeaway
>
> Define in advance when an incident becomes a crisis, who forms the crisis team and how it connects to the incident commander; give executives prepared options, a decision log and a steady rhythm; communicate early, honestly and consistently, staff first, and never claim what the evidence cannot yet show; know how and when to involve law enforcement and authorities; and join cyber response to business continuity so the organization keeps trading while it recovers.

<a id="sec-crisis-structures"></a>

## 17.1 Crisis Structures

A crisis structure is the organization of people, roles and facilities that manages a crisis. It separates strategic decisions from tactical coordination and technical work, so that executives decide, managers coordinate and specialists act. This section describes when an incident becomes a crisis, the crisis management team, crisis roles, crisis facilities and the rhythm of crisis management. <a href="#fig-17-1">Figure 17.1</a> shows the crisis structure: strategic, tactical and operational levels joined to incident response.



<a id="fig-17-1"></a>

![Crisis structure: strategic, tactical and operational levels joined to incident response](../../assets/diagrams/rendered/ch17-structure.png)

*Figure 17.1: Crisis structure: strategic, tactical and operational levels joined to incident response*



<a id="sec_17_1_1"></a>

### 17.1.1 When an Incident Becomes a Crisis

**Definition.** Crisis criteria are the conditions under which an incident is escalated from incident management to crisis management.

**Purpose.** They ensure that crisis management starts early enough, and only when it is needed.

**What it includes.** Severity level 1 under the scale described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; significant disruption of critical business services; large exposure of personal data; likely media attention or regulatory scrutiny; extortion; incidents affecting safety; and the incident commander’s judgement that executive decisions are needed.

**Why it is needed.** Escalating too late leaves the incident commander making decisions beyond their authority; escalating every incident exhausts executives and devalues the crisis process.

The shared severity scale makes the trigger simple: level 1 incidents convene the crisis team, and the incident commander may convene it earlier when a level 2 incident is likely to escalate. ISO 22361 describes the characteristics of a crisis — high impact, uncertainty, urgency — and these apply whether the cause is cyber, physical or operational. Cyber incidents should use the same crisis structure as other crises rather than a separate one, so that executives learn one process.

<a id="sec_17_1_2"></a>

### 17.1.2 The Crisis Management Team

**Definition.** The crisis management team is the group of executives and functional leaders who make strategic decisions during a crisis.

**Purpose.** It provides authority, business judgement and a single point of strategic direction.

**What it includes.** A crisis lead, usually a member of the executive committee; leaders for operations, communications, legal, human resources, finance and technology; the chief information security officer; the incident response lead as the link to technical response; and advisers such as external counsel, insurers and communication specialists as needed.

**Why it is needed.** Crises require decisions — stopping services, communicating publicly, spending money, notifying authorities — that only executives can make, and that need input from several functions.

A common model has three levels: strategic, where the crisis team sets objectives and makes major decisions; tactical, where managers coordinate the response across functions; and operational, where teams such as incident response, store operations and customer service do the work. The incident commander runs the operational level of the cyber response and reports to the tactical level. Small organizations may combine levels, but the separation of deciding from doing should remain.

<a id="sec_17_1_3"></a>

### 17.1.3 Crisis Roles

**Definition.** Crisis roles are the defined responsibilities within the crisis team and its supporting functions, each with a named holder and deputies.

**Purpose.** They make clear who does what, and who can stand in when someone is unavailable.

**What it includes.** Crisis lead; crisis coordinator who runs the meetings and the decision log; communications lead; legal lead; operations lead; human resources lead; technology and security leads; a scribe; and role cards that state each role’s responsibilities, first actions and contacts.

Each crisis role has its own focus, as the table summarizes.

<a id="tbl-17-1"></a>



Table 17.1: Crisis roles and their focus

| Role                          | Focus                                   |
|:------------------------------|:----------------------------------------|
| Crisis lead                   | Decisions and priorities                |
| Crisis coordinator            | Meeting rhythm and decision log         |
| Communications lead           | Staff, customer and media messages      |
| Legal lead                    | Notifications, liability and privilege  |
| Operations lead               | Stores, distribution and online trading |
| Human resources lead          | Staff welfare and insider aspects       |
| Technology and security leads | Response and recovery status            |
| Scribe                        | Record of meetings and actions          |



**Why it is needed.** In a crisis, people default to what they normally do. Without defined roles, several people do the same things and important tasks are left undone.

Each role should have at least two deputies, because crises last for days and happen at inconvenient times. Role cards of one page, like those of the incident response roles described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, help people step into roles they rarely perform. The crisis coordinator is often overlooked but is essential: they keep the decision log, track actions and prepare the next meeting, which frees the crisis lead to decide.

<a id="sec_17_1_4"></a>

### 17.1.4 Crisis Facilities and Out-of-Band Communication

**Definition.** Crisis facilities are the physical and virtual spaces, tools and communication channels the crisis team uses.

**Purpose.** They let the crisis team meet, share information and decide even when normal systems are unavailable or untrusted.

**What it includes.** A physical crisis room with power, network and printed materials; a virtual meeting space; an out-of-band collaboration tenant with its own identity, described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; contact lists held offline; printed plans and role cards; and access to these facilities for deputies.

**Why it is needed.** In a cyber crisis, the systems the organization normally uses to coordinate — email, chat, file sharing — may be compromised or encrypted, or the adversary may be reading them.

The retailer’s out-of-band tenant, with its own identity and hardware keys, was hardened after the failure described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>. For the crisis team, the important point is that executives know it exists, have their hardware keys and have used it in an exercise. Printed contact lists and plans in the crisis room and in the jump kits are a final fallback.

<a id="sec_17_1_5"></a>

### 17.1.5 Crisis Rhythm and Decision Log

**Definition.** Crisis rhythm is the regular cycle of meetings, situation reports and updates that structures crisis management; the decision log records every significant decision and its reasoning.

**Purpose.** Rhythm gives predictability in chaos; the decision log provides accountability and memory.

**What it includes.** A fixed meeting cycle, for example every four hours at first; a standard agenda covering situation, impact, decisions needed and communication; situation reports from the incident commander and functional leads; a decision log with time, decision, options considered, reasoning and owner; and an action tracker.

**Why it is needed.** Without rhythm, executives call for updates constantly and distract responders. Without a log, decisions are forgotten, repeated or later misrepresented.

The incident commander’s situation report should follow a fixed format: what we know, what we do not know, what we are doing, what we need decided. Between meetings, the incident commander and the response team work without interruption. The decision log is also evidence for regulators, insurers and the post-incident review, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> describes, and should be kept in a form that cannot be silently changed.

**Example.** The reference retailer uses one crisis structure for all crises, with the chief operating officer as default crisis lead and the chief financial officer as deputy. Level 1 cyber incidents convene the crisis team within an hour. The crisis room at headquarters holds printed role cards, contact lists and the out-of-band tenant’s hardware keys for deputies, and the crisis coordinator role is held by the business continuity manager.

> [!WARNING]
>
> ### Common Pitfall
>
> Executives in the technical bridge. Senior leaders join the incident response call to get updates, ask questions every few minutes and give technical instructions. Responders lose focus, and strategic decisions are not made because the executives are absorbed in technical detail. Separate the crisis team from the technical bridge, connect them through the incident commander and give executives a regular situation report.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how cyber crises are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One crisis structure for all crisis types | Most organizations | Executives learn one process; cyber specifics added through roles |
> | Separate cyber crisis structure | Very large organizations with frequent cyber crises | Specialized; executives must learn two processes |
> | Incident response escalates directly to the chief executive | Small organizations | Simple; heavy load on one person and no deputies |

<a id="sec-executive-decisions"></a>

## 17.2 Executive Decisions Under Pressure

The crisis team’s main job is to decide. Cyber crises bring hard decisions — shutting down revenue-producing services, paying or refusing ransoms, disclosing publicly before the facts are clear — under time pressure and uncertainty. This section describes the typical crisis decisions, deciding under uncertainty, preparing options, managing fatigue and the role of advisers and insurers. <a href="#fig-17-2">Figure 17.2</a> illustrates preparing executive decisions under uncertainty.



<a id="fig-17-2"></a>

![Preparing executive decisions under uncertainty](../../assets/diagrams/rendered/ch17-decision-options.png)

*Figure 17.2: Preparing executive decisions under uncertainty*



<a id="sec_17_2_1"></a>

### 17.2.1 Typical Crisis Decisions

**Definition.** Typical crisis decisions are the recurring strategic choices that cyber crises demand.

**Purpose.** Knowing them in advance lets the organization prepare criteria, options and authority.

**What it includes.** Whether to take services or sites offline; whether to invoke business continuity plans; what to communicate publicly, when and how; whether and when to notify authorities and customers; whether to engage law enforcement; how to respond to extortion; how much to spend on response and recovery; and when to return to normal.

**Why it is needed.** Each of these decisions has major consequences, and several must be made in the first hours. Preparing them in advance saves time and improves quality.

Many of these decisions can be partly made in advance. The ransom position described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a> can be set by the board; the authority to isolate stores or take the online store offline can be delegated, as <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> described; notification criteria can be agreed, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes. What remains for the crisis team are the decisions that depend on the specific circumstances, which they can then focus on.

<a id="sec_17_2_2"></a>

### 17.2.2 Deciding Under Uncertainty

**Definition.** Deciding under uncertainty means making necessary decisions before all facts are known, based on the best available information and an understanding of what is unknown.

**Purpose.** It avoids both paralysis while waiting for certainty and rashness that ignores what is unknown.

**What it includes.** Stating what is known, assumed and unknown; considering the consequences of being wrong; favouring reversible decisions; setting a time to revisit; and recording the information on which each decision was based.

**Why it is needed.** In the first hours of a cyber crisis, the scope, the adversary’s intentions and the data affected are usually unclear. Waiting for clarity can be the worst decision.

A useful question is: “What would we regret more — acting now and being wrong, or waiting and being wrong?” For reversible decisions, such as isolating a network segment, acting early is usually right. For irreversible ones, such as a public statement that customer data was not affected, waiting for evidence is wiser. Decisions should be revisited at each crisis meeting as information improves, and changes recorded with their reasons.

<a id="sec_17_2_3"></a>

### 17.2.3 Preparing Options for Executives

**Definition.** Preparing options means presenting the crisis team with a small number of clearly described choices, each with its consequences, rather than an open question.

**Purpose.** It speeds decisions and improves their quality.

**What it includes.** Two to four options for each decision; for each, the expected outcome, risks, costs and reversibility; a recommendation from the responsible lead; and the time by which the decision is needed.

**Why it is needed.** Executives asked open technical questions either defer to whoever speaks most confidently or spend scarce time understanding details they do not need.

The format used throughout this book’s decision tables — options, when to choose each, consequences — works well in a crisis. The incident commander and functional leads prepare options between meetings. A recommendation, clearly labelled, helps executives without removing their choice. When the crisis team disagrees with the recommendation, the reasoning is recorded.

<a id="sec_17_2_4"></a>

### 17.2.4 Fatigue and Continuity of Leadership

**Definition.** Fatigue management is the planning of shifts, rest and handovers so that decision makers and responders remain effective throughout a long crisis.

**Purpose.** It prevents exhausted people from making poor decisions on the second or third day.

**What it includes.** Shifts for the crisis lead, coordinator and functional leads; deputies who can take over; handover briefings with the decision log; limits on continuous working hours; and attention to wellbeing, including after the crisis.

**Why it is needed.** Cyber crises often last days or weeks. Leaders who refuse to hand over make worse decisions as fatigue grows.

Fatigue planning feels unnecessary in the first hours and essential by the second night. The crisis coordinator should propose a shift plan within the first six hours of a crisis that is likely to last longer than a day. Leaders set the example by handing over. After the crisis, people who worked through it should have recovery time and access to support, because the stress of a major incident has lasting effects.

<a id="sec_17_2_5"></a>

### 17.2.5 Advisers and Insurers

**Definition.** Advisers and insurers are external parties who support the crisis team: external legal counsel, incident response firms, crisis communication advisers, ransom negotiators and the cyber insurer.

**Purpose.** They bring experience the organization lacks and resources it needs, and in the insurer’s case, funding and conditions.

**What it includes.** Pre-agreed advisers and contracts; the insurer’s notification requirements and panel of approved providers; clear roles for advisers in the crisis structure; and confidentiality arrangements.

**Why it is needed.** Few organizations have handled a major cyber crisis before. Advisers have handled many. Insurers may decline cover if their conditions are not followed.

The insurer must usually be notified early and may require use of its panel providers. The retailer chose a retainer on its insurer’s panel for this reason, as <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> described. Advisers should support the crisis team’s decisions rather than make them, and their advice should be recorded in the decision log like any other input.

**Example.** The reference retailer prepared decision papers for the six most likely crisis decisions — isolation of stores, offline online store, ransom, public statement, customer notification and invoking continuity plans — with options, criteria and owners. The crisis team works through them in its twice-yearly exercises. The insurer’s notification line and the retainer’s 24-hour number are on the crisis lead’s and coordinator’s role cards.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for certainty. The crisis team postpones decisions about isolation, communication and notification until the investigation confirms the scope. The adversary continues, rumours spread and regulatory deadlines approach. Decide with the best available information, favour reversible actions, record what is unknown and revisit decisions at each meeting.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much crisis decision-making to delegate in advance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pre-agreed criteria and delegated authority for common decisions | Most organizations | Fast early decisions; crisis team focuses on the specific |
> | All major decisions reserved to the crisis team | Highly regulated or risk-averse organizations | Full executive control; slower first hours |
> | Incident commander decides almost everything | Small organizations with experienced commanders | Fastest; executives may disagree afterwards |

<a id="sec-crisis-communication"></a>

## 17.3 Customer, Staff and Media Communication

Communication can preserve or destroy trust during a crisis. Customers want to know whether they are affected and what to do; staff want to know what is happening and what to tell customers; the media wants a story. Communication that is late, inconsistent or wrong causes more lasting harm than many incidents themselves. This section describes the principles of crisis communication, communicating with staff, with customers, with the media and on social channels, and preparing statements in advance. <a href="#fig-17-3">Figure 17.3</a> shows the communication sequence in a cyber crisis: staff first, then customers and partners, then the public.



<a id="fig-17-3"></a>

![Communication sequence in a cyber crisis: staff first, then customers and partners, then the public](../../assets/diagrams/rendered/ch17-communication.png)

*Figure 17.3: Communication sequence in a cyber crisis: staff first, then customers and partners, then the public*



<a id="sec_17_3_1"></a>

### 17.3.1 Principles of Crisis Communication

**Definition.** The principles of crisis communication are the rules that make communication timely, accurate, consistent and empathetic.

**Purpose.** They guide the communications lead and spokespeople when time is short and facts are incomplete.

**What it includes.** Communicate early, even if only to say that something is being handled; say what is known and what is not; never claim what the evidence cannot yet show; be consistent across audiences; show concern for those affected; give practical advice; and commit to updates at stated times.

**Why it is needed.** In the absence of communication, others — the media, the adversary, social media — fill the gap. Statements later shown to be wrong damage credibility for the rest of the crisis.

The most damaging mistake in cyber crisis communication is an early assurance that turns out to be false, such as “no customer data was affected”, made before forensic investigation could know. The forensic reporting principles of <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> apply: separate what is known from what is assumed, and say “we are investigating whether” rather than “no”. The forensic lead should review statements for factual accuracy, as the worked example in this chapter shows.

<a id="sec_17_3_2"></a>

### 17.3.2 Communicating with Staff

**Definition.** Staff communication is the information given to employees during a crisis about what is happening, what it means for them and what they should do and say.

**Purpose.** It keeps staff informed, enables them to serve customers and prevents leaks and rumours.

**What it includes.** Early messages to all staff; specific guidance for customer-facing staff, such as store teams and customer service; instructions on what not to do, such as not discussing the incident on social media; updates at regular intervals; and channels that work if corporate systems are affected.

**Why it is needed.** Staff are the organization’s most important communicators in a crisis. Store employees will be asked by customers before any press statement is read.

Staff should hear about a crisis from the organization before they hear about it from the news. Store managers need a short script: what has happened, what customers should do and where to send questions. If corporate email or the intranet is affected, alternative channels — text messages, the managed phones of store managers, area manager phone trees — must be prepared. Staff whose own data may be affected need specific, honest communication.

<a id="sec_17_3_3"></a>

### 17.3.3 Communicating with Customers

**Definition.** Customer communication is the information given to customers about an incident that affects them, including service disruption and data exposure.

**Purpose.** It helps customers protect themselves and preserves their trust.

**What it includes.** Service status messages on the website, app and in stores; notifications to affected customers as required by law, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes; practical advice such as password changes or vigilance against phishing; customer service scripts and capacity; and follow-up as facts become clearer.

Each audience needs different messages through different channels, as the table summarizes.

<a id="tbl-17-2"></a>



Table 17.2: Crisis communication by audience

| Audience | What they need | Channels |
|:---|:---|:---|
| All staff | What is happening and what not to do | Channels that work if corporate systems are down |
| Store and customer service teams | What to tell customers and how to work | Briefings and scripts |
| Customers | Service status and practical advice | Website, app, in-store notices, direct notifications |
| Media | Facts and a contact | Spokesperson, holding statements |
| Authorities | Formal reports within deadlines | Reporting channels of each authority |



**Why it is needed.** Customers who learn from the news that their data was taken, without having heard from the organization, lose trust and complain to regulators.

Customer communication must be coordinated with notification obligations and with law enforcement, which may occasionally ask for a delay. Customer service teams need advance warning and scripts before any customer communication goes out, because calls rise sharply. Notifications should tell customers specifically what data was involved, what the organization is doing and what they can do, in plain language.

<a id="sec_17_3_4"></a>

### 17.3.4 Media and Social Channels

**Definition.** Media and social communication is the management of the organization’s public statements and its monitoring of and response to coverage on news and social media.

**Purpose.** It shapes the public narrative accurately and corrects misinformation.

**What it includes.** A designated spokesperson; holding statements; press releases and briefings; monitoring of news and social media; responses to journalists’ enquiries; correction of false claims; and coordination with the adversary’s likely actions, such as posting on a leak site.

**Why it is needed.** Cyber incidents at well-known brands attract media attention, often driven by the adversary’s own publicity or by customers posting about disruption.

Ransomware groups use publicity as leverage: they contact journalists and post samples of stolen data. The organization should anticipate this and prepare statements for the likely moments, such as the appearance on a leak site. Social media monitoring shows what customers are experiencing, such as empty shelves or failed payments, often before internal reports do. Only the designated spokesperson speaks to the media.

Crises now attract synthetic content. A fake statement attributed to the chief executive, a cloned voice message to store managers or a fabricated screenshot of stolen customer data can spread faster than the organization’s own updates. Preparation helps: publishing statements only through a few known channels and telling staff, customers and journalists which they are; agreeing in advance how the crisis team verifies instructions that arrive by voice or video, such as a call-back to a known number; and keeping platform contacts ready to request removal of impersonating accounts. The retailer’s crisis exercises now include a synthetic voice message from an executive as an inject (Chapter 20).

<a id="sec_17_3_5"></a>

### 17.3.5 Preparing Statements in Advance

**Definition.** Prepared statements are templates for holding statements, staff messages, customer notices and media responses, drafted and approved before a crisis.

**Purpose.** They allow fast, accurate communication in the first hours.

**What it includes.** Templates for the main scenarios — service disruption, data breach, ransomware, supplier incident; pre-approval by legal and communications; placeholders for specific facts; translations for the countries where the organization operates; and periodic review.

**Why it is needed.** Writing statements from scratch under pressure, with legal review, takes hours. Templates reduce that to minutes.

Templates should be reviewed yearly and used in exercises. Each template should avoid assertions that might not hold in a real case: “we are investigating” rather than “no data was affected”. A holding statement that says the organization is aware, is investigating, has engaged experts and will provide updates can go out within an hour of a crisis being declared.

**Example.** The reference retailer’s communications team holds approved templates for six scenarios in the out-of-band tenant and in print in the crisis room. Store managers receive crisis messages and scripts on their managed phones through a text message channel that does not depend on corporate email. Templates were rewritten after the first executive exercise to remove the phrase “no customer data has been affected” from the default holding statement.

> [!WARNING]
>
> ### Common Pitfall
>
> The premature all-clear. To reassure customers, an early statement says that no customer data was affected. Two days later, forensics finds that it was, and the organization has to correct itself publicly. Trust falls further than it would have with an honest “we are investigating”. Never state the absence of impact until the evidence supports it, and have the forensic lead check every statement.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when to make a first public statement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Early holding statement | Visible disruption or likely media attention | Controls the narrative; must avoid unproven claims |
> | Statement once facts are clearer | No public visibility yet; investigation progressing quickly | More informative; risk that others speak first |
> | No public statement | Internal incident with no public impact or obligation | Avoids attention; risky if the incident becomes public |

<a id="sec-law-enforcement"></a>

## 17.4 Law Enforcement and Authorities

Cyber crises often involve public authorities: law enforcement investigating the crime, national computer security incident response teams and competent authorities receiving notifications, and sometimes government crisis mechanisms. Working with them well brings support and fulfils obligations; working with them badly creates friction and risk. This section describes reporting to law enforcement, national CSIRTs and competent authorities, sector information sharing, handling law enforcement requests and government crisis mechanisms.

<a id="sec_17_4_1"></a>

### 17.4.1 Reporting to Law Enforcement

**Definition.** Reporting to law enforcement is notifying police or specialized cybercrime units of a crime against the organization and cooperating with their investigation.

**Purpose.** It supports the pursuit of criminals, can provide intelligence and help, and may be required by insurers or for legal action.

**What it includes.** Criteria for reporting; a contact at the national cybercrime unit established in advance; the information to provide; legal counsel’s involvement; coordination with forensic evidence handling; and expectations about what law enforcement can and cannot do.

**Why it is needed.** Law enforcement may hold decryption keys, intelligence about the group or knowledge of other victims, and reporting contributes to disrupting criminal groups.

Organizations often hesitate to involve law enforcement for fear of losing control or publicity. In practice, cybercrime units generally work discreetly and focus on the criminals. Establishing contact before an incident, for example through sector events or national cybercrime programmes, makes reporting easier. Reports should be made through legal counsel, with evidence handled as <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> described.

<a id="sec_17_4_2"></a>

### 17.4.2 National CSIRTs and Competent Authorities

**Definition.** National CSIRTs and competent authorities are the public bodies to which significant incidents must be reported under laws such as <span data-source="eu-directive-2022-2555">NIS2</span>, and which may offer support.

**Purpose.** Reporting meets legal obligations, and engagement can bring technical help and warnings for others.

**What it includes.** Identification of the relevant authority and CSIRT for each country of operation; the reporting deadlines and formats, which <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes in detail; contacts for support; and coordination of what is shared.

**Why it is needed.** Under NIS2, essential and important entities must report significant incidents within strict timelines, starting with an early warning within 24 hours.

The crisis team does not draft notifications itself, but it must make sure that the notification process described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> starts in time and that notifications are consistent with public communication. National CSIRTs can be a valuable source of support, particularly for smaller organizations, and their warnings to other organizations help the wider community.

<a id="sec_17_4_3"></a>

### 17.4.3 Sector Information Sharing

**Definition.** Sector information sharing is the exchange of indicators, techniques and experience with peer organizations through communities such as information sharing and analysis centres.

**Purpose.** It helps others defend themselves and brings the organization intelligence from peers who may have faced the same adversary.

**What it includes.** Sharing indicators and techniques under the <span data-source="tlp-2-0">Traffic Light Protocol</span>, described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>; timing that does not interfere with the investigation; legal review of what is shared; and receiving intelligence from peers.

**Why it is needed.** Adversaries often target several organizations in the same sector. Sharing early can prevent the same attack elsewhere.

The retailer’s membership in a European retail sharing community, described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, provides a trusted channel. During a crisis, the threat intelligence analyst handles sharing, with legal approval, so that the crisis team is not distracted. Peers who have faced the same group can give practical advice on its behaviour, such as how it handles negotiations or leak site postings.

<a id="sec_17_4_4"></a>

### 17.4.4 Law Enforcement Requests

**Definition.** Law enforcement requests are requests from authorities for evidence, information, delays to notification or other cooperation.

**Purpose.** Handling them properly supports investigations while protecting the organization’s legal position and obligations.

**What it includes.** Routing all requests through legal counsel; verifying the authority of the requester; providing evidence with proper chain of custody; considering requests to delay notification, which some laws allow; and recording all interactions.

**Why it is needed.** Requests made during a crisis can conflict with other obligations, such as notifying customers. Mishandling them can harm the investigation or breach the law.

Under <span data-source="eu-regulation-2016-679">GDPR</span>, notification to individuals may be delayed in some cases where law enforcement requests it, but the supervisory authority must still be notified. Any request to delay should be in writing and assessed by counsel. Evidence provided to law enforcement should be a copy, with custody records, so that the organization retains its own.

<a id="sec_17_4_5"></a>

### 17.4.5 Government Crisis Mechanisms

**Definition.** Government crisis mechanisms are the national and European arrangements for coordinating responses to large-scale cyber incidents, such as national cyber crisis plans and the European cyber crisis liaison organization network.

**Purpose.** Knowing them helps organizations understand how they fit in when an incident affects many organizations or critical services.

**What it includes.** National cyber crisis guidance and plans; the European Cyber Crisis Liaison Organisation Network (EU-CyCLONe) established under <span data-source="eu-directive-2022-2555">NIS2</span>; sector regulators’ crisis roles; and the organization’s points of contact.

**Why it is needed.** In a large-scale incident — a widespread supply chain compromise, for example — governments may coordinate responses and communication, and organizations need to work within that.

For most organizations, government crisis mechanisms are relevant only in large-scale events affecting many entities. It is enough to know the national guidance, to have contacts with the competent authority and CSIRT, and to follow the instructions issued during such events. Organizations in sectors with critical roles, such as food wholesale and logistics, may be asked for information about their operations during national crises.

**Example.** The reference retailer’s crisis plan lists, for each of its countries of operation, the competent authority, the national CSIRT, the cybercrime unit and the data protection supervisory authority, with contacts verified yearly. Its legal counsel met the national cybercrime unit during a sector event, and the contact is on the legal lead’s role card.

> [!WARNING]
>
> ### Common Pitfall
>
> Finding the authorities during the crisis. The crisis team realizes at hour 20 that an early warning is due within 24 hours, but nobody knows which authority to notify or how. Notification is late and incomplete. List authorities, CSIRTs and cybercrime units for each country in advance, verify contacts yearly and start the notification process at the first crisis meeting.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when to involve law enforcement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Report early in every significant crime | Ransomware, extortion, fraud, data theft | Support and intelligence; some loss of control over timing |
> | Report after containment | Concern that early involvement will slow response | Response unaffected; misses early help |
> | Do not report | Minor incidents with no legal or insurer requirement | Least effort; contributes nothing to disrupting criminals |

<a id="sec-business-continuity-coordination"></a>

## 17.5 Coordination with Business Continuity

Cyber crises are business continuity events: they disrupt services the business depends on. Business continuity management, described in <span data-source="iso-22301">ISO 22301</span>, prepares the organization to keep operating through disruption. Cyber response and business continuity must work together so that the organization trades while it recovers. This section describes integrating cyber and continuity planning, continuity plans for cyber scenarios, the minimum viable company, supplier and partner continuity, and the return to normal. <a href="#fig-17-4">Figure 17.4</a> shows cyber response and business continuity working in parallel.



<a id="fig-17-4"></a>

![Cyber response and business continuity working in parallel](../../assets/diagrams/rendered/ch17-continuity.png)

*Figure 17.4: Cyber response and business continuity working in parallel*



<a id="sec_17_5_1"></a>

### 17.5.1 Integrating Cyber and Continuity Planning

**Definition.** Integrating cyber and continuity planning means aligning the incident response plan, crisis plan and business continuity plans so that they refer to each other and use the same structures.

**Purpose.** It ensures that response, crisis management and continuity work as one system.

**What it includes.** Shared severity and escalation criteria; common crisis structure; continuity plans that include cyber scenarios; incident response plans that trigger continuity plans; joint exercises; and joint ownership by the chief information security officer and the business continuity manager.

**Why it is needed.** Plans written separately leave gaps at their boundaries: the incident team assumes continuity will handle operations, while continuity plans assume systems will be back within hours.

The retailer’s choice to make the business continuity manager the crisis coordinator reflects this integration. Joint exercises, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, test the boundaries. Business impact analysis under <span data-source="iso-22301">ISO 22301</span> provides the recovery priorities that <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> described, and the incident response plan uses them.

<a id="sec_17_5_2"></a>

### 17.5.2 Continuity Plans for Cyber Scenarios

**Definition.** Continuity plans for cyber scenarios are the procedures that allow business processes to continue when IT systems are unavailable or untrusted because of a cyber incident.

**Purpose.** They keep the business operating during the days or weeks recovery may take.

**What it includes.** Manual workarounds for critical processes; offline capabilities such as stores trading without central systems; alternative suppliers or routes; prioritization of products and customers; staffing for manual processes; and limits on how long workarounds can last.

**Why it is needed.** Traditional continuity plans often assume a site outage with systems available elsewhere. Cyber incidents can make systems unavailable everywhere at once.

Cyber scenarios differ from traditional ones: the disruption may affect all sites simultaneously, last longer, and leave systems untrusted even when they are running. Continuity plans should be tested against scenarios such as “the warehouse management system is unavailable for three days” or “the identity provider is untrusted”. The retailer’s stores can trade offline for four hours by design; beyond that, store continuity plans cover manual card and cash processes.

<a id="sec_17_5_3"></a>

### 17.5.3 The Minimum Viable Company

**Definition.** The minimum viable company is the smallest set of business services and their dependencies that the organization needs to keep operating in a severe disruption.

**Purpose.** It focuses continuity and recovery effort on what matters most.

**What it includes.** The critical services and their recovery objectives; their technical dependencies, especially on identity, PKI and secrets; the manual workarounds that support them; and the recovery sequence, as <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> described.

**Why it is needed.** In a severe crisis, the organization cannot restore everything at once. The minimum viable company tells the crisis team what to protect first.

The retailer’s minimum viable company, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company), includes store trading with cards and cash, the online core range with home delivery, replenishment from the two largest distribution centres, store refunds, and supplier and staff payments, with price file distribution, label printing and bank connectivity identified as hidden dependencies. Its recovery objective in a severe scenario is 24 hours, and the crisis team uses the list to prioritize.

<a id="sec_17_5_4"></a>

### 17.5.4 Supplier and Partner Continuity

**Definition.** Supplier and partner continuity is the coordination with suppliers, logistics partners, payment providers and others whose operations interact with the disrupted organization.

**Purpose.** It keeps the supply chain working around the disruption and prevents the incident from spreading to partners.

**What it includes.** Communication with critical suppliers and partners; alternative ordering and delivery arrangements; disconnection of shared integrations if needed; reassurance about data and payments; and coordination of recovery.

**Why it is needed.** A retailer depends on suppliers, carriers and payment providers every hour. Their response to the incident — such as disconnecting from the retailer out of caution — can extend the disruption.

Partners will want to know whether they are at risk from the organization’s incident. Clear, prompt information about the scope and the measures taken prevents them from disconnecting unnecessarily. Where integrations are disconnected, manual arrangements, such as emailed orders or telephone confirmations, keep goods moving.

<a id="sec_17_5_5"></a>

### 17.5.5 Returning to Normal

**Definition.** Returning to normal is the planned transition from crisis operations and workarounds back to normal business processes and systems.

**Purpose.** It ends the crisis in an orderly way and reconciles what happened during it.

**What it includes.** Criteria for standing down the crisis team; transition from manual processes back to systems; reconciliation of transactions made manually; communication of the return to normal; and handover to post-incident learning, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> describes.

**Why it is needed.** Ending a crisis abruptly leaves manual transactions unrecorded, workarounds in place and staff uncertain.

The crisis team stands down when the recovery criteria described in <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> are met for critical services and remaining work can be managed through normal structures. Manual records — paper picking lists, offline card transactions, manually approved payments — must be entered and reconciled. The crisis lead communicates the return to normal to staff and partners and thanks those who worked through the crisis.

**Example.** The reference retailer’s continuity plans were revised to include five cyber scenarios, each linked to the minimum viable company and to the recovery runbooks. Distribution centres hold printed contingency picking procedures, and the top 200 suppliers have a named contact for manual ordering. The business continuity manager and the incident response lead run one joint exercise each half-year.

> [!WARNING]
>
> ### Common Pitfall
>
> Continuity plans that assume IT works somewhere. The continuity plan for the warehouses moves operations to the other distribution centre if one site is lost. In a cyber incident, the warehouse management system is unavailable at both, and the plan does not help. Write continuity plans for scenarios in which systems are unavailable or untrusted everywhere, and test them with the incident response team.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to keep critical processes running during a long cyber disruption.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual workarounds | Processes that can run on paper for days | Low technical risk; staff effort and errors |
> | Restore in an isolated recovery environment | Critical systems with no viable manual alternative | Faster resumption; needs a prepared clean room |
> | Accept the outage | Non-critical processes | No effort; business loss for the duration |

<a id="sec-crisis-worked-example"></a>

## 17.6 Worked Example — Seventy-Two Hours of a Ransomware Crisis

**Context and constraints.** At 22:50 on a Friday, EDR precursor alerts fired on a jump server in the retailer’s remaining on-premises data centre. An adversary had signed in through the legacy remote access service, scheduled for retirement, with the account of an IT contractor, and used the jump server, which was permitted to reach the isolated hypervisor management network. At 23:30 the hypervisor cluster that hosted the warehouse management system of the northern distribution centre, the label printing service and two file servers was encrypted. The incident commander isolated the data centre from the network at 23:45 and declared level 1. The northern distribution centre, which replenishes about a third of the stores, could not pick orders. A ransom note claimed 300 GB of stolen data.

**Alternatives considered.** At the first crisis meeting, at 00:40, the crisis team considered how to keep the northern stores supplied.

<a id="tbl-17-3"></a>



Table 17.3: Options considered for keeping the northern stores supplied

| Option | Approach | Main drawback |
|:---|:---|:---|
| Wait for recovery of the warehouse system | Northern stores go without replenishment until restored | Empty shelves in fresh food within a day |
| Contingency picking and southern support | Printed contingency picking for fresh lines in the north, southern centre covers top lines | Reduced range; heavy manual effort |
| Pay for decryption | Negotiate with the adversary | Against the board’s position; no guarantee; sanctions risk |



**Outcome.** The crisis team chose contingency picking with support from the southern centre and restoration of the warehouse management system and label printing from the recovery vault. The board’s position was confirmed at hour 14 with counsel and the insurer: no payment. The timeline over 72 hours was as follows.

- Hour 1: crisis team convened in the out-of-band tenant; insurer and retainer notified.
- Hour 3: staff message to all employees; scripts to northern store managers on their managed phones.
- Hour 8: report to the national cybercrime unit.
- Hour 10: public holding statement on the website and social channels.
- Hour 20: early warning to the national CSIRT under <span data-source="eu-directive-2022-2555">NIS2</span>.
- Hour 20: label printing restored in the clean room.
- Hour 31: warehouse management system restored for the northern centre from the vault.
- Hour 36: the adversary posted samples on a leak site; prepared statement issued.
- Hour 40: regional press coverage of empty shelves; spokesperson interviews.
- Hour 60: notification to the data protection supervisory authority.
- Hour 70: notification to about 3,100 current and former employees in the northern region whose data was on the file servers.

<a href="#fig-17-5">Figure 17.5</a> shows the first 72 hours of the ransomware crisis.



<a id="fig-17-5"></a>

![The first 72 hours of the ransomware crisis](../../assets/diagrams/rendered/ch17-ransomware.png)

*Figure 17.5: The first 72 hours of the ransomware crisis*



**Costs and measures.** Response costs, including the retainer and external counsel, were about 0.9 million euros, and lost sales in the northern region about 2.1 million euros, mostly in the first two days. The minimum viable company objective of 24 hours was missed for replenishment by seven hours, because the warehouse system’s restore had not been rehearsed since a version upgrade. The legacy remote access service was shut down two months ahead of plan, the jump server’s path to the hypervisor management network was removed, and warehouse system restores were added to the quarterly restore tests.

**Failure scenario.** The public holding statement at hour 10 said that “no customer data has been affected”, a phrase added during legal review late at night that departed from the approved template. At hour 50, forensic analysis of the exfiltrated file list found an export of about 18,000 loyalty customers’ names and email addresses on one of the file servers, left there by a marketing analyst. The retailer had to correct its statement publicly, notify the affected customers and explain the correction to the supervisory authority, and the correction drew more press coverage than the original incident. The crisis plan now requires the forensic lead to approve every external statement for factual accuracy, and departures from approved templates need the communications lead’s and the forensic lead’s agreement.

> [!NOTE]
>
> ### Review Checklist — Crisis Management and Communication
>
> - □ Crisis criteria are linked to the shared severity scale, and level 1 incidents convene the crisis team.
> - □ Crisis roles have named holders, two deputies each and one-page role cards.
> - □ The crisis team can meet and communicate through out-of-band facilities it has used in an exercise.
> - □ A fixed crisis rhythm, situation report format and tamper-evident decision log are used.
> - □ Decision papers with options and criteria exist for the most likely crisis decisions.
> - □ Fatigue plans and deputies allow leadership to continue over several days.
> - □ Approved statement templates exist for the main scenarios and avoid claims evidence cannot yet support.
> - □ Staff hear first, through channels that work without corporate systems.
> - □ Authorities, CSIRTs and cybercrime units are listed per country, with contacts verified yearly.
> - □ Continuity plans cover cyber scenarios where systems are unavailable everywhere, and are exercised jointly.

*Developed as a case:* [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- A crisis structure separates strategic decisions, tactical coordination and technical work.
- Cyber crises bring hard decisions under pressure, and delegating common decisions in advance speeds them up.
- Communication can preserve or destroy trust: customers, staff and media each need timely and accurate information.
- Cyber crises often involve law enforcement, national CSIRTs and competent authorities.
- Cyber crises are business continuity events, and continuity plans keep critical processes running during long disruptions.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  Should cyber crises use the organization’s general crisis structure or a separate one (<a href="#sec-crisis-structures">Section 17.1</a>)?
2.  How much crisis decision-making should be delegated in advance (<a href="#sec-executive-decisions">Section 17.2</a>)?
3.  When should a first public statement be made (<a href="#sec-crisis-communication">Section 17.3</a>)?
4.  When should law enforcement be involved (<a href="#sec-law-enforcement">Section 17.4</a>)?
5.  In the 72-hour ransomware crisis, why did the retailer have to correct its holding statement, and what does it teach about statement templates (<a href="#sec-crisis-worked-example">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- ISO 22361:2022. *Security and Resilience — Crisis Management — Guidelines*.
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- Cybersecurity and Infrastructure Security Agency and Multi-State Information Sharing and Analysis Center. *\#StopRansomware Guide*. 2023.
- Boin, A., ’t Hart, P., Stern, E. and Sundelius, B. *The Politics of Crisis Management: Public Leadership under Pressure*. Second Edition. Cambridge University Press, 2016.
- Council of the European Union. *Council Recommendation on an EU Blueprint for cyber crisis management*. Official Journal of the European Union, C/2025/3445, 2025.

<!-- /library -->

---

← [16. Incident Playbooks](ch16-incident-playbooks.md) · [Contents](../../README.md) · [18. Regulatory Notification and Reporting](ch18-regulatory-notification.md) →
