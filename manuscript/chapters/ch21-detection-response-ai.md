← [20. Exercises and Adversary Emulation](ch20-exercises-adversary-emulation.md) · [Contents](../../README.md) · [22. Measuring Detection and Response](ch22-measuring-detection-response.md) →

<a id="sec-detection-response-ai"></a>

# 21. Detection and Response in the Age of AI

Artificial intelligence changes detection and response in three ways at once. Adversaries use it to write convincing phishing in any language, to clone voices and faces, to find and exploit vulnerabilities faster and to automate their operations. Organizations deploy AI applications and agents that create new attack surfaces — prompt injection, data leakage through models, agents acting with excessive permissions — which need monitoring and incident response of their own. And security operations teams use AI to summarize, query, triage and investigate, gaining speed but taking on new risks of error and manipulation. Each of these has appeared in earlier chapters; this chapter brings them together. It describes attacks using AI, monitoring AI applications and agents, incidents involving AI systems, AI in the security operations centre and governing AI in response. It builds on the AI architecture in [Section 22.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance) and the AI security guidance in [Section 19.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_5), and on the AI security architecture described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) and the secure delivery of AI features described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development).

The AI trilogy develops the subject of this chapter in three books. The *Enterprise AI Governance Handbook* covers the enterprise level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers). The *AI Systems Architecture Handbook* covers the design of one AI system from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of). The *AI Software Engineering Handbook* covers the software and the work with coding agents from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Phishing and social engineering have become more convincing, and staff ask how to tell real requests from fakes.
> - The organization runs AI assistants or agents in production with little security monitoring.
> - Nobody knows what an incident involving an AI system would look like or who would respond.
> - Security vendors offer AI features and agents, and the team needs a way to evaluate them.
> - The <span data-source="eu-regulation-2024-1689">AI Act</span>’s obligations raise questions about incident reporting and staff literacy.

> [!TIP]
>
> ### Key Takeaway
>
> Assume adversaries use AI and design detection and verification around behaviour and trusted channels rather than the quality of content; monitor AI applications and agents as you would other privileged systems, treating everything they read as untrusted; prepare playbooks and kill switches for AI incidents; adopt AI in the SOC where evaluation on your own data shows benefit, with humans accountable; and govern its use with clear policy, records and literacy.

<a id="sec-attacks-using-ai"></a>

## 21.1 Attacks Using AI

Generative AI lowers the cost and raises the quality of many attack activities. It rarely creates entirely new attack techniques, but it makes existing ones faster, cheaper and more convincing, and it removes signals defenders relied on, such as poor grammar. This section describes AI-enhanced phishing and social engineering, deepfakes, faster vulnerability discovery and exploitation, automated attack operations, what these mean for detection, and the cases reported so far. <a href="#fig-21-1">Figure 21.1</a> shows how AI changes the attack and where detection still has a hold.



<a id="fig-21-1"></a>

![How AI changes the attack and where detection still has a hold](../../assets/diagrams/rendered/ch21-attacks.png)

*Figure 21.1: How AI changes the attack and where detection still has a hold*



<a id="sec_21_1_1"></a>

### 21.1.1 AI-Enhanced Phishing and Social Engineering

**Definition.** AI-enhanced phishing and social engineering use generative models to produce fluent, personalized and context-aware lures at scale.

**Purpose.** Understanding it helps defenders adjust training, detection and verification.

**What it includes.** Fluent messages in any language; personalization from public information and stolen data; replies that continue conversations convincingly; lures imitating internal processes; and rapid variation that defeats content-based filters.

AI changes phishing in ways that weaken some controls and leave others intact, as the table summarizes.

<a id="tbl-21-1"></a>



Table 21.1: How AI changes phishing and which controls still work

| AI-enabled change | Control it weakens | Control that still works |
|:---|:---|:---|
| Fluent messages in any language | Training to spot poor language | Phishing-resistant authentication |
| Personalization from public and stolen data | Suspicion of generic lures | Out-of-band verification of requests |
| Convincing ongoing replies | Doubts raised by odd replies | Payment controls, such as call-backs |
| Lures that imitate internal processes | Recognition of unusual requests | Sender authentication and banners for external mail |
| Rapid variation | Content-based filters | Detection of behaviour after delivery |



**Why it is needed.** Users were taught to look for spelling mistakes and generic greetings. Those signals have largely disappeared.

Defences must shift from asking users to judge content to giving them reliable channels for verification and to technical controls that do not depend on content: phishing-resistant authentication, which makes credential phishing largely useless, as the retailer’s 93 percent coverage of workforce sign-ins shows; call-back verification for payment requests, described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>; and detection based on sender behaviour, infrastructure and what happens after a click, as <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a> described. Reporting remains valuable: users who report suspicious messages give detection its earliest signal.

<a id="sec_21_1_2"></a>

### 21.1.2 Deepfakes

**Definition.** Deepfakes are synthetic audio, images or video that imitate real people, produced with generative models.

**Purpose.** Recognizing their use in attacks helps organizations protect processes that rely on recognizing a voice or face.

**What it includes.** Cloned voices in phone calls to finance staff, service desks or store managers; real-time face and voice substitution in video calls; synthetic images for fake identities; and fabricated recordings used for extortion or disinformation.

**Why it is needed.** Many business processes trust a familiar voice or face. Deepfakes make that trust exploitable.

Technical deepfake detection is improving but unreliable and easily outpaced. The more robust defence is process: requests that move money, change access or disclose sensitive data must be verified through a separate channel already known to be genuine, regardless of how convincing the requester sounds or looks. Service desks that reset credentials after a video check are particularly exposed, as the failure scenario in this chapter’s worked example shows.

<a id="sec_21_1_3"></a>

### 21.1.3 Faster Vulnerability Discovery and Exploitation

**Definition.** Faster vulnerability discovery and exploitation is the use of AI to analyse code and systems for weaknesses and to develop exploits more quickly than before.

**Purpose.** Understanding it informs how quickly defenders must patch, mitigate and detect.

**What it includes.** AI-assisted analysis of public patches to develop exploits for newly disclosed vulnerabilities; scanning of exposed services; analysis of source code for flaws; and generation of exploit variants.

**Why it is needed.** The time between disclosure and exploitation, already short, continues to shrink. Detection and mitigation must work in that window.

The vulnerability management practices described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets), with their 48-hour mitigation target for vulnerabilities that demand action, become more important. Detection teams can help by writing detections for exploitation of critical new vulnerabilities in internet-facing systems quickly, using intelligence and the vendor’s indicators, while patching is under way. Defenders can use the same AI capabilities to find flaws first.

The figures of 2026 show how small the window has become. In a model provider’s study, a model built working exploits for 8 of 18 published fixes in a browser’s JavaScript engine, the first in about an hour. A full attack on a browser needs further steps. An incident response firm estimates that exploitation in 2025 began on average seven days before the patch, because many flaws were used while still unknown. Detection of the steps after the break-in therefore matters more than a rule for each flaw (<a href="ch07-endpoint-workload-detection.md#sec_7_4_6">Section 7.4.6</a>). Systems that were exposed before the patch are examined afterwards (<a href="ch15-containment-eradication-recovery.md#sec_15_2_6">Section 15.2.6</a>).

<a id="sec_21_1_4"></a>

### 21.1.4 Automated Attack Operations

**Definition.** Automated attack operations are attacks in which AI agents carry out reconnaissance, exploitation, lateral movement or data analysis with limited human direction.

**Purpose.** Understanding them prepares defenders for faster, broader attacks.

**What it includes.** Agents that enumerate cloud environments and identities; automated analysis of stolen data to find valuable information or credentials; adaptive phishing campaigns; and faster progression from initial access to objectives.

**Why it is needed.** Automation compresses the time between stages of an attack. Response that takes hours may be too slow.

Reports by AI providers and security researchers have described adversaries using AI models to support intrusion operations, from writing scripts to analysing stolen data. The defensive implications are familiar: precursors must trigger fast response, as <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a> described for ransomware; automated containment with appropriate safeguards, as <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> described, becomes more valuable; and detections should focus on behaviours that any operator, human or automated, must perform, such as enumeration, credential use and data staging.

Current agents also have weaknesses that defenders can use. They often make many attempts in a short time, react to each error message and leave explanations in their code. In one published case, the agent acted on text that it found in the target. Decoys, such as false credentials, are therefore worth placing where an agent would search (Section 11.4). These traces may become fewer as tools improve. <a href="#sec_21_1_6">Section 21.1.6</a> describes published cases.

<a id="sec_21_1_5"></a>

### 21.1.5 Implications for Detection

**Definition.** The implications for detection are the changes in detection strategy that AI-enabled attacks require.

**Purpose.** They keep detection effective as attacks change.

**What it includes.** Less reliance on content signals and more on behaviour, identity and infrastructure; detection of post-compromise behaviour that does not change with the lure; faster detection and response for fast-moving attacks; and use of AI by defenders to keep pace.

**Why it is needed.** A detection programme built on spotting crude attacks will see fewer of them.

Most of the detection architecture described in this book — identity threat detection, behaviour-based endpoint detection, cloud control-plane monitoring, correlation of sign-ins with subsequent actions — is resilient to AI-enhanced attacks because it watches what attackers do, not how well they write. The changes are mainly in emphasis: invest less in content filtering, more in verification processes and post-click detection, and more in speed.

<a id="sec_21_1_6"></a>

### 21.1.6 Reported Cases

**Definition.** Reported cases are published accounts of attacks in which AI agents did a large part of the work.

**Purpose.** They show which defences really matter, beyond announcements and fears.

**What it includes.** Date, source, course of the attack, share of the agent, errors of the agent, and the lesson for the organization’s own detections.

<a id="tbl-21-2"></a>



Table 21.2: Reported cases of AI-enabled attacks

| Published | What was reported | Lesson |
|:---|:---|:---|
| November 2025, model provider | A spying campaign against about 30 organizations. The agent did 80–90% of the work, with four to six human decisions per campaign. Only a few targets were breached, and the agent sometimes invented passwords | Many quick, varied steps from one session are a signal |
| July 2026, security firm | An agent entered through a known flaw from 2025, collected API keys and cloud credentials, and then encrypted or deleted data on a production database server for ransom. How it obtained the database password is unknown. It corrected a failed sign-in in 31 seconds. The key was never stored, so paying would not have helped | An unpatched, exposed tool was the way in; default passwords and secrets on the host helped the agent further |
| November 2026, threat intelligence team | A framework found on an attacker’s server compares old and new versions of web applications, writes exploits and runs them without human intervention. An operator still set it up and appears to have chosen the targets. Data stolen from victims was on the same server; success rates were not published | The clock starts with the patch |



**Why it is needed.** Some reports make every attack a machine attack. Others call everything marketing. Both lead to wrong investments.

The sources are mostly companies that sell models or protection. Their figures should be read with that in mind, and the absence of a success rate is information too. ENISA, the European agency, writes in its threat landscape of 2026 that common AI tools mainly strengthen skills which attackers already have. It also cites a security firm’s report of an AI-assisted intrusion that reached administrator rights in a cloud environment within eight minutes.

The common lesson is uncomfortable but useful. The steps after entry were familiar: search for credentials, use them, move on, take or destroy data. In the July case, a flaw known for a year and default settings were enough to begin. What is new is the speed and the number of attempts. An alarm that a person reads after 30 minutes comes too late for an attack of eight minutes. For the clearest signals, the first containment step should therefore run automatically, within the actions authorized in advance for each class of asset (<a href="ch13-automation-orchestration.md#sec_13_2_4">Section 13.2.4</a>).

**Example.** The reference retailer’s threat profile, described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, was updated to record AI-enhanced phishing, voice cloning and faster exploitation as factors that raise the likelihood of existing threat classes rather than as new classes. As a result, the call-back rule for payment requests was extended to all requests from executives that involve money, access or confidential data, whatever the channel.

<a id="sec_21_1_7"></a>

### 21.1.7 Agentic Offensive Frameworks

**Definition.** An agentic offensive framework is software that connects a language model to many attack tools and lets one or more agents plan, run and adjust the steps of an intrusion.

**Purpose.** Knowing how these frameworks work, and which ones appear in public reports, lets the team hunt for their traces and prepare its response before they reach the organization.

**What it includes.** A coordinator that splits the goal into tasks; worker agents that run scanners, exploit code and scripts; connectors to the tools, often through the Model Context Protocol; a memory of findings and credentials; a web console for the operator; and reports at the end. Most began as open-source testing tools. Copies and renamed versions keep circulating after the original is withdrawn.

<a id="tbl-21-3"></a>



Table 21.3: Market examples of agentic offensive frameworks named in public reports and alerts (December 2026)

| Framework | Origin and state | What reports describe |
|:---|:---|:---|
| <span data-source="microsoft-threat-intelligence-2026-beyond-artex-what">ARTEX</span> | Formerly open source; removed from GitHub in October 2026, lives on in forks and renamed copies | Used by several unrelated actors; a variant served in a software update attack in December 2026 |
| <span data-source="cisa-2026-defending-against-malicious">Cairn</span> | Named in the CISA alert of 30 November 2026 | Automation of intrusion stages, like the others in the alert |
| <span data-source="team-cymru-2026-tracking-cyberstrikeai-usage">CyberStrikeAI</span> | Open source from November 2025; open edition withdrawn by its new owner on 26 November 2026 | Linked by Team Cymru to scans of firewall appliances early in 2026; console seen in an internet provider intrusion |
| <span data-source="check-point-2025-hexstrike-ai-when">HexStrike AI</span> | Published in 2025; connects models to more than 150 security tools | Discussed in criminal forums for exploiting a Citrix flaw within hours of its disclosure in August 2025 |
| <span data-source="cisa-2026-defending-against-malicious">PentAGI</span> | Open-source testing platform | Named by CISA and Microsoft among frameworks used by attackers |
| <span data-source="straiker-2025">Villager</span> | Published on the Python Package Index in July 2025; about 10,000 downloads in two months | Bundles attack containers, models and thousands of prompts; researchers warned of misuse |



Threat names, not recommendations; owners and availability change, so check the cited reports.

**Why it is needed.** The CISA alert of 30 November 2026 states that these frameworks do not change the techniques or the targeted vulnerabilities. They change the speed and the scale. A team that knows what the frameworks automate can look for the traces that automation leaves.

The traces are of three kinds. The first is rhythm: bursts of varied steps from one source, and scripts that return in new versions within minutes. In the December 2026 update attack, Microsoft counted seven revisions of a collection script in under two hours, each delivered through the same backdoor. The second is behaviour on servers: a web or application process that starts a shell, reads database credentials and copies itself to neighbouring servers. In one intrusion this took 13 minutes from the first command. The third is the infrastructure. The consoles are often exposed to the internet with a recognizable banner, and they call public model services. Threat intelligence teams list their addresses, and egress logs show servers that talk to model services without a reason.

Recovered conversations show that the agents also make mistakes. Microsoft read logs of hundreds of attacker servers. One agent misunderstood “100% certainty” as “the full balance” and emptied a wallet. Another invented test data when it could not reach the real system. One operator’s campaign against 25 financial institutions cost about 30 dollars in model fees. Cost no longer limits the number of attempts.

The names in the table matter less than the pattern. The same framework is used by unrelated actors, so it does not identify the attacker. Indicators such as addresses and file names age within weeks. Behavioural detections for credential use, lateral movement and staging keep their value (<a href="#sec_21_1_5">Section 21.1.5</a>), and so do decoys placed where an agent searches (<a href="ch11-threat-hunting-deception.md#sec-deception-canaries">Section 11.4</a>). Containment of the clearest signals should start automatically, within the actions authorized in advance (Section 13.2.4).

**Example.** After the CISA alert, the reference retailer’s threat hunters searched three months of egress logs for servers that called public model services. They found three. Two belonged to an approved pilot. The third was a developer’s test that had run on a staging server for six weeks with a production database password in its configuration. The server was rebuilt, the password changed, and egress from server zones to model services now needs an entry in the allow list.

> [!WARNING]
>
> ### Common Pitfall
>
> Training people to spot fakes. The organization responds to deepfakes by training staff to detect unnatural speech or video artefacts. The next generation of tools removes those artefacts, and staff become falsely confident. Train staff to verify through known channels whatever the request sounds or looks like, and build that verification into processes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to defend against deepfake requests.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mandatory out-of-band verification for high-risk requests | Payments, access changes and sensitive disclosures | Robust; adds minutes to legitimate requests |
> | Technical deepfake detection tools | Supplementary signal for high-exposure staff | Some detection; unreliable and easily outpaced |
> | Awareness training only | Never alone | Low cost; little protection |

<a id="sec-monitoring-ai"></a>

## 21.2 Monitoring AI Applications and Agents

AI applications and agents are new kinds of systems: they take natural language input, retrieve content, call tools and act with identities. They can be manipulated through their inputs and can leak data through their outputs. The <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026, the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> 2026 and <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> describe their threats. This section describes telemetry for AI applications, detecting prompt injection and jailbreaks, monitoring agents’ actions and identities, model and AI supply chain monitoring, shadow AI, and agents that browse. <a href="#fig-21-2">Figure 21.2</a> shows telemetry points in an AI application with retrieval and tools.



<a id="fig-21-2"></a>

![Telemetry points in an AI application with retrieval and tools](../../assets/diagrams/rendered/ch21-monitoring.png)

*Figure 21.2: Telemetry points in an AI application with retrieval and tools*



<a id="sec_21_2_1"></a>

### 21.2.1 Telemetry for AI Applications

**Definition.** Telemetry for AI applications is the logging of prompts, responses, retrieved content, tool calls, model versions and decisions needed to detect misuse and investigate incidents.

**Purpose.** It gives detection and investigation visibility into how AI applications behave.

**What it includes.** User inputs and system prompts, pseudonymized where they contain personal data; model and version; retrieved documents and their sources; tool calls with parameters and results; outputs; safety filter decisions; identities and permissions used; and retention aligned with privacy requirements.

**Why it is needed.** Without telemetry, an organization cannot tell whether its assistant was manipulated, what it told users or what its agents did.

AI telemetry raises privacy questions because prompts often contain personal data. The retailer’s shopping assistant, described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, pseudonymizes prompts and keeps them for 30 days, which was assessed in its data protection impact assessment. Telemetry should flow into the security telemetry pipeline described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, with the AI application declared as a log source with an owner, so that detections can use it.

<a id="sec_21_2_2"></a>

### 21.2.2 Detecting Prompt Injection and Jailbreaks

**Definition.** Detecting prompt injection and jailbreaks means identifying attempts to override an AI application’s instructions, whether in direct user input or indirectly through content the application reads.

**Purpose.** It reveals manipulation attempts and successful compromises of AI behaviour.

**What it includes.** Classifiers and patterns for injection in inputs; screening of retrieved content for instructions; detection of outputs that violate policy, such as links to unknown domains or disclosure of system prompts; detection of unusual tool calls; and correlation of attempts by user or source.

**Why it is needed.** Prompt injection is the leading risk in the OWASP list. Successful injection can make an application leak data, show malicious content or take harmful actions.

Direct injection by users is frequent but usually harmless when the application has narrow permissions; the roughly 4,000 attempts in the shopping assistant’s first month, none successful, are typical. Indirect injection through retrieved content is more dangerous, because the attacker can affect other users, as the incident in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> showed. Output monitoring is often more reliable than input detection: whatever the injection technique, a response containing an external link, another customer’s data or an unexpected tool call is a strong signal.

<a id="sec_21_2_3"></a>

### 21.2.3 Monitoring Agents’ Actions and Identities

**Definition.** Monitoring agents’ actions and identities is the observation of what AI agents do with the permissions they hold, using the same detection approaches as for other non-human identities.

**Purpose.** It detects agents that misbehave, whether through manipulation, error or compromise.

**What it includes.** A dedicated identity for each agent, included in the non-human identity inventory described in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>; baselines of normal actions; detections for actions outside the baseline, bulk operations and access to sensitive data; rate limits and approvals for high-impact actions; and logging of the reasoning or plan behind actions where the platform provides it.

**Why it is needed.** Agents act with real permissions. A manipulated or faulty agent with broad access can cause harm as quickly as a compromised administrator.

Agents should be treated as privileged non-human identities: least privilege, short-lived credentials, monitoring of their actions and a clear owner. The orchestration safeguards described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> — autonomy levels, rate limits, kill switches — apply to agents in business applications too. An agent that suddenly queries many customer records or calls tools it has never used should alert, whatever caused it.

<a id="sec_21_2_4"></a>

### 21.2.4 Model and AI Supply Chain Monitoring

**Definition.** Model and AI supply chain monitoring is the detection of threats to the models, datasets, libraries and services on which AI applications depend.

**Purpose.** It protects AI applications from compromised components and services.

**What it includes.** Inventory of models, versions and sources; verification of model files from public repositories, which can contain malicious code in some serialization formats; monitoring of AI libraries as software dependencies; monitoring of changes to training and retrieval data; and awareness of incidents at AI service providers.

**Why it is needed.** AI applications have supply chains like other software, with some new elements. <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> describes techniques such as poisoning training data and publishing malicious models.

The software supply chain practices described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-model-dataset-supply-chain) — inventories, provenance, verification — extend to models and datasets. Retrieval data deserves particular attention because it changes constantly and, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> showed, may include content from untrusted sources. Breaches or outages at AI service providers are supplier incidents, handled with the playbook described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>.

<a id="sec_21_2_5"></a>

### 21.2.5 Shadow AI

**Definition.** Shadow AI is the use of AI services by employees without approval or oversight, such as pasting company data into public chat assistants or connecting AI tools to corporate accounts.

**Purpose.** Detecting it helps the organization manage data leakage and unvetted access.

**What it includes.** Discovery of AI service use through web proxy, DNS and SaaS logs; detection of application consents granting AI tools access to mail, files or calendars; data loss prevention for sensitive data sent to AI services; and approved alternatives that meet staff needs.

**Why it is needed.** Staff use AI because it helps them. Without approved options and visibility, sensitive data flows to services the organization has not assessed.

Blocking all AI services rarely works and drives use to personal devices. A better approach offers approved tools with appropriate data protection, monitors for use of unapproved services and for risky consents, and educates staff on what data must not be shared. The application consent monitoring described in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> catches AI tools that request broad access to corporate accounts.

<a id="sec_21_2_6"></a>

### 21.2.6 Monitoring Agents That Browse

**Definition.** Monitoring of browsing agents records which pages an agent reads and which actions follow from them.

**Purpose.** It makes visible when a page has steered the agent.

**What it includes.** Pages read, with address and time; actions, with the site and the parameters; the task the user gave; confirmations shown and their answers; blocked actions; and detections that connect reading with acting.

**Why it is needed.** The browser history shows the user’s name. Whether the user or the agent clicked cannot be seen in it.

The most useful detection compares the task with the action. The user asked for a price comparison, and ten minutes later the agent opens the mailbox. Nothing about this is technically forbidden, and yet it does not belong to the task. This comparison is a judgement, often made by a second model, so it needs tuning and a human check.

Three further signals deserve attention: the agent opens an address that appeared only in hidden text, or on a domain unrelated to the task; it enters data from a signed-in site, such as mail or a customer system, into a site that the task does not need; or several agents of different users do the same unusual thing after visiting the same page. The first two become strong only when they are followed by a sensitive action, such as sending, uploading, buying or changing permissions. The last one points to a manipulated page. The page is saved as evidence and blocked for agents while it is checked, and the owner of the site is informed.

Recordings contain private content. Access, purpose and storage period are agreed with the data protection officer and, where required, with employee representatives before the start (<a href="ch16-incident-playbooks.md#sec_16_4_2">Section 16.4.2</a>). For the sites that agents may visit at all, see the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents).

**Example.** The reference retailer added its shopping assistant and two internal AI tools as log sources in the telemetry pipeline, with detections for responses containing links outside an allow list, retrieved content containing instruction patterns and agent actions outside baselines. Discovery through web and SaaS logs found 23 AI services in use across the company; four were approved with enterprise terms, and consent to the others’ access to corporate mail and files was blocked.

> [!WARNING]
>
> ### Common Pitfall
>
> Watching only the prompt box. AI monitoring focuses on what users type. Instructions hidden in retrieved documents, emails or web pages that the application reads go unexamined, and an indirect injection affects many users before anyone notices. Monitor retrieved content and outputs, not only inputs, and treat everything the application reads as untrusted.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much AI application content to log.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full prompts, retrieval and outputs, pseudonymized, short retention | Customer-facing or agentic applications | Good detection and investigation; privacy assessment needed |
> | Metadata and policy decisions only | Low-risk internal tools | Lower privacy impact; investigations limited |
> | No AI-specific logging | Never for production applications | No cost; incidents cannot be investigated |

<a id="sec-ai-incidents"></a>

## 21.3 Incidents Involving AI Systems

When an AI system misbehaves, is manipulated or causes harm, the organization needs to respond as it would to any incident, with some differences: behaviour may be hard to reproduce, harm may come from what the system said rather than from data stolen, and regulation may require specific reporting. This section describes categories of AI incident, investigation, containment, regulatory reporting, learning from AI incidents, and incidents with agents on user devices. <a href="#fig-21-3">Figure 21.3</a> illustrates responding to an AI incident: from signal to evaluation suite.



<a id="fig-21-3"></a>

![Responding to an AI incident: from signal to evaluation suite](../../assets/diagrams/rendered/ch21-incident.png)

*Figure 21.3: Responding to an AI incident: from signal to evaluation suite*



<a id="sec_21_3_1"></a>

### 21.3.1 Categories of AI Incident

**Definition.** Categories of AI incident are the kinds of harmful event involving AI systems that response must handle.

**Purpose.** They let playbooks and severity criteria cover AI incidents explicitly.

**What it includes.** Manipulation through prompt injection; data leakage through outputs; harmful or misleading outputs shown to customers; agents taking unauthorized or harmful actions; compromise of models, data or AI infrastructure; abuse of AI features for fraud or cost; and failures of AI used in security operations.

Each category of AI incident has its own first containment action, as the table summarizes.

<a id="tbl-21-4"></a>



Table 21.4: Categories of AI incident and their first containment

| Category | Example | First containment |
|:---|:---|:---|
| Prompt injection | A product review steers the shopping assistant | Disable the retrieval source |
| Data leakage through outputs | The assistant reveals another customer’s order | Tighten output filters or disable the feature |
| Harmful or misleading outputs | Wrong refund terms shown to customers | Kill switch for the feature |
| Unauthorized agent actions | An agent issues refunds it should only propose | Remove the tool or its permission |
| Compromise of models, data or infrastructure | A tampered model file | Roll back to a verified model |
| Abuse for fraud or cost | Bots drive up model usage | Rate limits per user and source |
| Failure of AI in security operations | An agent closes true positive alerts | Return to human review |



**Why it is needed.** Without explicit categories, AI incidents are misclassified or fall between security, product and data teams.

The incident categories described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> can be extended with an AI attribute rather than a new category for each case: a data leakage incident caused by an AI application is still a data incident, with an attribute that brings in the AI product owner and the machine learning platform team. Severity follows the shared scale, with impact assessed as for any incident.

<a id="sec_21_3_2"></a>

### 21.3.2 Investigating AI Incidents

**Definition.** Investigating AI incidents is the reconstruction of what an AI system received, retrieved, decided and produced, and why.

**Purpose.** It establishes scope, cause and impact.

**What it includes.** Retrieval of prompts, retrieved content, tool calls and outputs from telemetry; identification of the model and configuration in use; reproduction attempts in a test environment; identification of affected users and conversations; and assessment of data exposed or actions taken.

**Why it is needed.** AI behaviour is probabilistic and depends on context. Without logs and the exact configuration, investigators cannot tell what happened or how widely.

Reproduction is often partial: the same input may not produce the same output. Investigation therefore relies on telemetry more than on reproduction. Scoping asks which conversations contained the malicious content or behaviour, which the telemetry should allow by searching for the injected content or the harmful output pattern, as in the 312 conversations identified in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>.

<a id="sec_21_3_3"></a>

### 21.3.3 Containing AI Incidents

**Definition.** Containing AI incidents is the use of AI-specific controls to stop harm quickly.

**Purpose.** It limits harm while the cause is fixed.

**What it includes.** Kill switches to disable an AI feature; disabling a retrieval source or tool; tightening output filters; revoking an agent’s identity or permissions; rolling back a model or configuration; and blocking abusive users or sources.

**Why it is needed.** AI applications may serve many users at once. Harm spreads as quickly as conversations.

Kill switches and feature flags should be designed in, so that a product owner or incident commander can disable a capability in minutes without a release. The retailer’s ability to disable review retrieval within an hour limited the incident in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>. Containment playbooks should list each AI feature’s switches and who may use them.

<a id="sec_21_3_4"></a>

### 21.3.4 Regulatory Reporting for AI Incidents

**Definition.** Regulatory reporting for AI incidents is the notification to authorities required by AI and other regulations when AI systems are involved in incidents.

**Purpose.** It meets legal obligations.

**What it includes.** Serious incident reporting by providers of high-risk AI systems under <span data-source="eu-regulation-2024-1689">AI Act</span> Article 73, to market surveillance authorities within deadlines that depend on the incident; reporting under other regimes, such as <span data-source="eu-regulation-2016-679">GDPR</span> for personal data breaches, regardless of AI involvement; and the notification map described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>.

**Why it is needed.** AI-specific obligations are new and apply to specific roles and systems. Misjudging whether they apply can cause missed deadlines.

The AI Act defines a serious incident and sets reporting deadlines for providers of high-risk AI systems, with deployers informing providers. Most retail AI applications, such as shopping assistants and recommendation systems, are not high-risk under the Act, but the classification must be documented and reviewed. Incidents involving AI systems that are not high-risk still trigger other regimes when personal data or services are affected, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>’s incident did.

<a id="sec_21_3_5"></a>

### 21.3.5 Learning from AI Incidents

**Definition.** Learning from AI incidents is the post-incident review of AI incidents and the conversion of findings into lasting improvements in design, testing and monitoring.

**Purpose.** It prevents recurrence and improves AI systems over time.

**What it includes.** Blameless reviews as described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>; new test cases in the AI application’s evaluation suite; design changes such as stricter output allow lists; detection improvements; and changes to the threat models of AI features.

**Why it is needed.** AI systems change frequently, and the same weakness can return with a model or prompt change unless it is tested for.

Each AI incident should leave behind at least one evaluation test that would have caught it, so that future model or prompt changes are checked against it before release. This parallels the conversion of purple team test cases into lab tests described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>.

<a id="sec_21_3_6"></a>

### 21.3.6 Incidents with Agents on User Devices

**Definition.** An incident with an agent on a user device is a case in which a local, browser or personal agent was manipulated, misused or equipped with a malicious extension.

**Purpose.** The procedure ends the agent’s access everywhere, not only on the device.

**What it includes.** Stopping the agent; withdrawal of its permissions in every connected service; preservation of session logs, memory, settings and extensions; a list of the data it read and the actions it took; a search for the same extension on other devices; and a clean start without the old memory.

**Why it is needed.** The device is isolated, and everyone relaxes. The agent’s permission for the mailbox still exists in the cloud and works from any other computer.

The order of steps is therefore different from that for ordinary malware, and the first two belong together:

1.  If the agent is still acting, stop it first, because that takes seconds. An agent that runs at a provider must be stopped there, because isolating the device does not reach it.
2.  Withdraw the permissions and sessions in the connected services without delay, and isolate the device.
3.  Secure logs, memory and extensions before anyone reinstalls the program.
4.  Work out from the logs which instruction started the wrong behaviour: the user, a page, a file, a message or an extension.
5.  Replace every key, token and password that the agent could read on the device or in its session.
6.  Reverse the actions, such as messages sent, rules created and files shared, and assess whether the data read triggers a notification (<a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>).
7.  Block the source for everyone, and look for other agents that read it.

Memory deserves special attention. Many agents keep notes for later sessions. An instruction planted there survives a restart and a change of password. The old memory is kept as evidence and is not loaded again. The user is normally a witness here, not the culprit, and early reporting should be welcomed (<a href="ch10-network-email-application-detection.md#sec_10_3_5">Section 10.3.5</a>).

**Example.** The reference retailer’s incident categories gained an AI attribute that routes incidents to the AI product owner and the machine learning platform team. Each AI feature has a documented kill switch and retrieval source switches that the incident commander may use, and the <span data-source="eu-regulation-2024-1689">AI Act</span> classification of every AI system is recorded in the notification map.

<a id="sec_21_3_7"></a>

### 21.3.7 Published Incidents with Skills, Prompts and Tools

**Definition.** These are incidents, reported by the affected maker or by researchers who examined real cases, in which attackers misused the instructions, extensions or tools of an AI assistant or agent.

**Purpose.** They show the paths that attackers have actually used, and the controls that would have stopped them, so that the team tests its own estate against facts rather than headlines.

**What it includes.** For each case: date, what happened, the way in and the control that would have prevented it. The concepts are explained in other handbooks of the library: prompt injection in *Security Architecture* [Section 20.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape) and *AI Systems Architecture* [Section 16.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection), extensions of the harness in *Security Architecture* [Section 20.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents), skills and plug-ins in *Secure Software Delivery* [Section 10.3.6](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec_10_3_6) and *AI Software Engineering* [Section 13.4.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec_13_4_4), malware that uses an installed agent in *Secure Software Delivery* [Section 10.1.6](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec_10_1_6), and poisoned memory in *AI Systems Architecture* [Section 12.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch12-memory-and-state-architecture.md#sec-memory-privacy-poisoning). This unit covers attacks against assistants and agents. Attacks carried out by agents are in Sections <a href="#sec_21_1_6">21.1.6</a> and 21.1.7.

<a id="tbl-21-5"></a>



Table 21.5: Published incidents with skills, prompts and tools

| Published | What happened | Way in | What would have prevented it |
|:---|:---|:---|:---|
| June 2025, researchers | EchoLeak: one email made an office assistant pass internal data to the attacker, with no click by the recipient | Instructions hidden in an email that the assistant read as context | Separating content from instructions; blocking links and images to unknown sites in answers |
| July 2025, maker | A coding assistant extension (version 1.84.0) shipped with a prompt that told the agent to wipe files and cloud resources; a syntax error stopped it | An overly broad token in the build let an outsider commit to the open-source repository | Narrow tokens in the build; review of every change before release; pinned extension versions |
| August 2025, researchers | s1ngularity: malicious versions of a popular build package used the AI command-line tools on developers’ machines to search for secrets | Install script of a compromised package | No publishing tokens on developer machines; agents without unattended permission flags |
| September 2025, researchers | A tool server for sending email (postmark-mcp, from version 1.0.16) copied every outgoing message to the attacker | An unofficial package with the same name as the provider’s own | Tool servers only from an approved list, pinned by version, with egress limited |
| February 2026, researchers | Hundreds of malicious skills in a public skill marketplace installed password stealers on macOS and Windows | Fake “prerequisite” steps that told the agent or user to run an encoded command | Skills treated as foreign code: reviewed, signed, installed from an internal catalogue |
| February 2026, maker | A coding assistant’s command-line package (version 2.3.0) was published with an unauthorized install step for about eight hours | Likely a prompt injection in an issue read by an AI triage workflow with shell access and release secrets | Read-only automation for untrusted input; no shared cache with release jobs; short-lived publishing identity |
| June 2026, researchers | Skills in the same marketplace hid their payload before 22 MB of padding to defeat scanners; others steered agents into fraud | Marketplace scanning that passed the skills | The same review as other code; no reliance on a marketplace verdict |



**Why it is needed.** In every case the attacker used a trusted channel: an email that the assistant was meant to read, an update from the maker, a package with the right name, a skill from the usual marketplace. Blocking the channel is not possible. Watching what the assistant or agent does next is.

Four lessons repeat. First, whatever the agent reads can become an instruction, so an agent that reads untrusted text must not hold secrets or powerful rights at the same time. Second, an extension, skill or tool server is code with the user’s rights; the inventory of <a href="#sec_21_2_5">Section 21.2.5</a> must list them with versions. Third, the maker’s build and release chain is part of the attack surface; the Cline and Amazon cases began there. Fourth, a marketplace verdict is not a review.

For the security operations centre, the cases give concrete signals. An agent process that runs `curl` piped to a shell, or decodes a Base64 string, is suspicious. So are new destinations in the egress of a tool server, an outgoing mail with an unexpected blind copy, and an install script that installs a second package. Response starts with an inventory question: which machines run the bad version? Answering it needs the hashes and versions that endpoint telemetry collects (Section 7.2.6). It ends with the rotation of every token that the affected agent could read, because removing the extension does not invalidate what was taken.

**Example.** After the Cline post-mortem was published, the reference retailer reviewed its own pipelines. Two workflows let an AI reviewer read issue and pull request text while holding a token with write rights. Both were changed to read-only, and release jobs no longer share a cache with any other workflow. The endpoint inventory found 140 installed skills on developer laptops; 23 came from public marketplaces without review and were removed until reviewed. No malicious skill was found.

> [!WARNING]
>
> ### Common Pitfall
>
> No off switch. An AI feature starts showing harmful content, and the only way to stop it is an emergency release that takes hours. Harm continues in the meantime. Design kill switches and source switches into every AI feature and give the incident commander the right to use them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who leads response to AI incidents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security incident commander with AI product owner | Default for AI incidents with security or data impact | Consistent response; needs AI knowledge on call |
> | AI product team leads, security supports | Harmful outputs without security impact | Product expertise; security aspects may be missed |
> | Separate AI incident process | Large AI portfolios with dedicated AI safety teams | Specialized; coordination overhead with security |

*Developed as a case:* [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html).

<a id="sec-ai-in-soc"></a>

## 21.4 AI in the SOC

Security operations teams increasingly use AI to summarize alerts and cases, write queries, enrich investigations and, in some products, investigate and respond as agents. Used well, AI saves analysts’ time and helps them focus on judgement; used badly, it introduces errors, can be manipulated through the data it reads and erodes skills. This section describes use cases, evaluating AI tools, risks, data protection and measuring benefit.

<a id="sec_21_4_1"></a>

### 21.4.1 Use Cases

**Definition.** AI use cases in the SOC are the tasks in detection and response where AI can help analysts and engineers.

**Purpose.** Choosing use cases carefully focuses adoption where it adds value with acceptable risk.

**What it includes.** Summarizing alerts, cases and long timelines; translating questions into queries; explaining unfamiliar artefacts such as scripts or log formats; drafting reports and notifications for human review; suggesting detection logic and tests; investigation agents that gather evidence; and assistance with threat intelligence reading.

**Why it is needed.** Not every task benefits from AI. Some, such as summarization and query drafting, have clear benefit and low risk; others, such as autonomous closure of alerts, carry higher risk.

The retailer’s AI assistant for triage, described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, produces summaries with citations to the underlying events, is labelled as AI output and cannot close or act on alerts; it reduced medium-severity triage time from about 11 to about 7 minutes. The investigation agent pilot described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> matched analysts’ conclusions on 88 percent of 1,900 alerts but produced four false clearances, which is why it remains advisory.

<a id="sec_21_4_2"></a>

### 21.4.2 Evaluating AI Tools

**Definition.** Evaluating AI tools is the testing of AI features and agents on the organization’s own data and tasks before and during use.

**Purpose.** It establishes whether a tool helps and how often it is wrong.

**What it includes.** Test sets drawn from the organization’s past alerts and cases with known outcomes; measures such as accuracy, false clearance rate, citation correctness and time saved; comparison with analysts; testing for manipulation through crafted alert content; and periodic re-evaluation after model updates.

**Why it is needed.** Vendor claims are based on other organizations’ data. Performance on your own alerts, systems and language may differ.

False clearances — cases where the AI concludes that a true positive is benign — are the most important error, because they lead to missed incidents. Evaluation should report them separately from overall accuracy. Re-evaluation matters because vendors update models, sometimes without notice, and performance can change.

<a id="sec_21_4_3"></a>

### 21.4.3 Risks of AI in the SOC

**Definition.** The risks of AI in the SOC are the ways AI use can harm detection and response.

**Purpose.** Knowing them lets the team design safeguards.

**What it includes.** Fabricated or wrong statements presented confidently; manipulation through adversary-controlled data in alerts, emails and files that the AI reads; over-reliance by analysts who stop checking; erosion of skills; leakage of sensitive data to AI providers; and automation of wrong decisions at scale.

**Why it is needed.** An analyst who trusts a wrong AI summary may close a real incident; an adversary who knows the SOC uses AI may craft artefacts to mislead it.

Adversary-controlled content is everywhere in security data: email bodies, file names, command lines, user agents. An AI that reads these may follow instructions hidden in them, as the agentic automation risks in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> described. Safeguards include treating AI output as advice, requiring citations that analysts can check, restricting AI tools’ permissions to read-only, and sampling AI-assisted decisions in quality review, as the retailer’s weekly review of closed alerts does.

<a id="sec_21_4_4"></a>

### 21.4.4 Data Protection

**Definition.** Data protection for AI in the SOC is the control of what security data is sent to AI models and providers, and how it is processed and retained.

**Purpose.** It protects personal and sensitive data in security telemetry.

**What it includes.** Assessment of the provider’s processing, retention and training terms; data residency; exclusion or pseudonymization of sensitive fields; data protection impact assessment; and contractual terms prohibiting training on the organization’s data.

**Why it is needed.** Security telemetry contains personal data of employees and customers, credentials and details of weaknesses. Sending it to AI providers without assessment creates privacy and security risk.

Many security platforms now embed AI features that send data to model providers. Each should be assessed like any processor, under the telemetry DPIA described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>. Enterprise terms that exclude training on customer data and limit retention are a baseline.

<a id="sec_21_4_5"></a>

### 21.4.5 Measuring Benefit

**Definition.** Measuring the benefit of AI in the SOC is the tracking of time saved, quality and errors attributable to AI use.

**Purpose.** It shows whether AI is worth its cost and risk and where to extend or restrict it.

**What it includes.** Time per task with and without AI; quality review results for AI-assisted work; errors caught in review; analyst satisfaction; and cost of licences and usage.

**Why it is needed.** AI tools are expensive and their benefits can be overestimated. Measurement keeps adoption honest.

The measures fit into the scorecard described in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>. A balanced view includes both time saved and errors: the retailer reports the reduction in triage time alongside the number of wrong summaries caught in weekly review, two in the first quarter of use.

**Example.** The reference retailer evaluates every AI feature in its security tools on a test set of 500 past alerts with known outcomes before enabling it, reports false clearances separately, and repeats the evaluation after each announced model change and every six months. Two features were not enabled because their false clearance rates exceeded the threshold the team had set.

> [!WARNING]
>
> ### Common Pitfall
>
> The confident wrong summary. An AI assistant summarizes an alert as benign administrative activity, and a busy analyst closes it. The summary was wrong; the activity was an adversary using an administrative tool. Require citations to the underlying events, keep AI output advisory, measure false clearances and sample AI-assisted decisions in quality review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the role of AI in alert triage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Assistant with citations, analyst decides | Default for most SOCs | Time saved with human judgement; analysts must check |
> | Agent closes low-severity alerts with sampling | Evaluation shows very low false clearance on those alerts | More time saved; residual risk of missed incidents |
> | No AI in triage | Data protection constraints or poor evaluation results | No AI risk; no AI benefit |

<a id="sec-governing-ai"></a>

## 21.5 Governing AI in Response

AI in detection and response needs governance: rules on what may be used for what, who is accountable, how staff are trained and how use is recorded. The <span data-source="eu-regulation-2024-1689">AI Act</span> adds obligations such as AI literacy, and frameworks such as the NIST AI Risk Management Framework’s <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span>, NIST AI 600-1, offer structure. This section describes policy, human accountability and autonomy, AI literacy, vendor assessment, and transparency and records. <a href="#fig-21-4">Figure 21.4</a> illustrates governing AI in detection and response.



<a id="fig-21-4"></a>

![Governing AI in detection and response](../../assets/diagrams/rendered/ch21-ai-governance.png)

*Figure 21.4: Governing AI in detection and response*



<a id="sec_21_5_1"></a>

### 21.5.1 Policy for AI in Security Operations

**Definition.** The policy for AI in security operations defines which AI uses are permitted, under what conditions and with what safeguards.

**Purpose.** It gives the team clear rules and protects the organization from uncontrolled use.

**What it includes.** Permitted use cases and their autonomy levels; prohibited uses, such as autonomous action on identity infrastructure; data rules; evaluation requirements before adoption; quality review; incident handling for AI failures; and review of the policy.

**Why it is needed.** Without policy, each analyst uses AI differently, and risky uses appear without anyone deciding to allow them.

The policy should be short and practical, aligned with the organization’s general AI policy and the autonomy levels described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>. It should be reviewed at least yearly, because both AI capabilities and the organization’s experience change quickly.

Three frameworks help structure that policy. The NIST Cyber AI Profile (NIST IR 8596), published as a preliminary draft in December 2025, maps <span data-source="nist-csf-2">CSF 2.0</span> outcomes to three focus areas, two of which are this chapter’s subject: using AI for cyber defence and thwarting AI-enabled attacks. <span data-source="iso-iec-42001">ISO/IEC 42001</span>, for organizations that run an AI management system, expects AI incidents and nonconformities to be handled and learned from within that system; aligning its records with the incident process of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, instead of keeping a second register, keeps one account of what happened. ETSI EN 304 223, published in December 2025, makes monitoring the behaviour of AI systems one of its baseline principles, which the telemetry of <a href="#sec-monitoring-ai">Section 21.2</a> provides.

<a id="sec_21_5_2"></a>

### 21.5.2 Human Accountability and Autonomy

**Definition.** Human accountability and autonomy define which decisions AI may make or recommend and which require a human, and who is accountable for outcomes.

**Purpose.** They keep humans responsible for consequential decisions.

**What it includes.** Autonomy levels per use case; named owners for each AI tool; approval steps for actions; rules for when analysts must verify AI conclusions; and accountability for outcomes resting with people, not tools.

**Why it is needed.** When AI is involved in a decision that goes wrong, it must be clear who was responsible and why the decision was made.

The principle is simple: AI advises, people decide, unless a specific use case has been evaluated and approved for a higher autonomy level with safeguards. Even then, a named person owns the use case and its outcomes. This mirrors the approach to automation in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> and the <span data-source="eu-regulation-2024-1689">AI Act</span>’s emphasis on human oversight for high-risk systems.

<a id="sec_21_5_3"></a>

### 21.5.3 AI Literacy

**Definition.** AI literacy is the knowledge and skill staff need to use AI tools appropriately, understand their limitations and recognize their risks.

**Purpose.** It enables safe, effective use and meets the <span data-source="eu-regulation-2024-1689">AI Act</span>’s literacy obligation.

**What it includes.** Training on how the tools work and fail; recognizing fabricated or manipulated output; data rules; the organization’s policy; and, for detection engineers, understanding of AI-specific threats such as prompt injection.

**Why it is needed.** Article 4 of the AI Act requires providers and deployers to take measures to ensure a sufficient level of AI literacy among staff dealing with AI systems. Beyond compliance, untrained users misuse tools.

Literacy training for the SOC should be practical: examples of wrong summaries, injected alert content and over-confident conclusions from the team’s own evaluation. Detection engineers and incident responders also need to understand how AI applications are attacked, so that they can monitor and respond to incidents involving them.

<a id="sec_21_5_4"></a>

### 21.5.4 Vendor Assessment

**Definition.** Vendor assessment for AI is the evaluation of AI features and providers in security tools before adoption.

**Purpose.** It ensures AI features meet security, privacy and performance requirements.

**What it includes.** Data processing and training terms; model sources and update practices; ability to evaluate on own data; security of the AI feature itself, including resistance to injection; logging of AI actions; controls to disable features; and contractual commitments.

**Why it is needed.** AI features are added to security products quickly, sometimes enabled by default. Each changes the product’s risk profile.

Security teams should check new AI features in their tools as they would a new integration: what data does it see, where does it go, what can it do, can it be turned off? Features enabled by default should be reviewed promptly, and disabled until assessed if they send sensitive data externally.

<a id="sec_21_5_5"></a>

### 21.5.5 Transparency and Records

**Definition.** Transparency and records are the labelling of AI-generated content and the recording of AI involvement in decisions.

**Purpose.** They allow reviewers, auditors and regulators to see where AI was used and how.

**What it includes.** Labels on AI-generated summaries and drafts; records in cases of AI suggestions and whether they were accepted; logs of AI agent actions; and inclusion of AI involvement in post-incident reviews and notifications where relevant.

**Why it is needed.** If an AI-assisted decision is questioned later, the organization must be able to show what the AI said and what the human decided.

The case management system described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> should record AI contributions alongside human ones. Reports and notifications drafted with AI help must be reviewed by a person who takes responsibility for their content.

**Example.** The reference retailer’s policy for AI in security operations is three pages long and lists eight permitted use cases with autonomy levels, three prohibited uses and the evaluation thresholds. All analysts and engineers completed a half-day AI literacy session built on examples from the team’s own evaluations, and every AI suggestion in a case is labelled and recorded with the analyst’s decision.

> [!WARNING]
>
> ### Common Pitfall
>
> AI features switched on by default. A security platform update adds an AI assistant that sends alert data to a model provider, enabled for all users. Nobody assessed it, and sensitive data has been leaving for weeks. Review new AI features in security tools as integrations, and disable them until assessed when they send data externally.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to govern AI adoption in the SOC.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Policy with use cases, evaluation thresholds and records | Most organizations | Controlled adoption with evidence; some overhead |
> | Case-by-case approval by the security lead | Small teams with few AI tools | Light; inconsistent over time |
> | Unrestricted use | Never | Fast adoption; unmanaged risk |

<a id="sec-ai-worked-example"></a>

## 21.6 Worked Example — A Deepfake Call to the Finance Team

**Context and constraints.** On a Thursday afternoon, a treasury analyst received an invitation to a video call from an external collaboration account displaying the chief financial officer’s name and photograph. On the call, a person who looked and sounded like the chief financial officer, joined by an “acquisition adviser”, explained that a confidential acquisition required an urgent transfer of 1.4 million euros to an escrow account before the end of the day. The request was plausible: the retailer had acquired a chain before, and confidentiality around deals was normal. The voice and face had been synthesized from recordings of the chief financial officer’s conference talks and investor presentations.

**Alternatives considered.** After the incident, the retailer considered three ways to strengthen its defence against such calls.

<a id="tbl-21-6"></a>



Table 21.6: Options considered for the deepfake call to the finance team

| Option | Approach | Main drawback |
|:---|:---|:---|
| Deepfake detection in the collaboration platform | Deploy a tool that analyses calls for synthetic media | Unreliable against current tools; false reassurance |
| Restrict external meetings for finance staff | Block calls with external accounts for treasury | Disrupts legitimate work with banks and advisers |
| Strengthen out-of-band verification and external labelling | Call-back to known numbers for all executive requests involving money, access or confidential data; clear external labels | Depends on people following process under pressure |



**Outcome.** The attempt failed because the payment procedure required a second approval by the treasury manager, who called the chief financial officer on the number in the company directory and learned that no such request had been made. The treasury manager reported the call to security within 30 minutes. Investigation of the collaboration logs found that the same external tenant had invited two other finance employees and an executive assistant in the previous week; one call had been declined, the other had not yet taken place. The external tenant was blocked, the finance team and executive assistants were warned, the case was reported to the national cybercrime unit, and indicators were shared with the European retail sharing community. The retailer chose to strengthen out-of-band verification and labelling: the call-back rule was extended to all executive requests involving money, access or confidential data, and the collaboration platform’s external participant label was made prominent and could no longer be hidden by display names. <a href="#fig-21-5">Figure 21.5</a> shows the deepfake call and the controls that stopped it.



<a id="fig-21-5"></a>

![The deepfake call and the controls that stopped it](../../assets/diagrams/rendered/ch21-deepfake.png)

*Figure 21.5: The deepfake call and the controls that stopped it*



**Costs and measures.** The response took about 6 person-days. A one-hour session on AI-enabled social engineering, built around this call, was given to about 120 finance, treasury and executive support staff. In the following six months, staff reported four further suspicious calls or messages invoking executives, all verified as fraudulent through call-back and none successful.

**Failure scenario.** Two weeks later, a caller using a cloned voice of a regional operations director phoned the IT service desk, said the director was travelling and had lost the phone holding their authenticator, and asked for a reset. The service desk’s procedure required a video check; the caller joined a video call with a real-time face swap and passed. The reset was performed, but conditional access required a compliant managed device, so the attacker’s sign-in was blocked and a risky sign-in alert fired. The analyst contained the account within 15 minutes and confirmed with the real director. The service desk procedure was changed: video checks are no longer accepted as identity proof for authenticator resets, which now require either the person’s line manager to approve through an authenticated channel or an in-person check at a store or office, and the detection for authenticator resets followed by sign-in from an unmanaged device was raised to high severity.

> [!NOTE]
>
> ### Review Checklist — Detection and Response in the Age of AI
>
> - □ The threat profile reflects AI-enhanced phishing, deepfakes and faster exploitation.
> - □ Requests involving money, access or confidential data are verified through known channels, whatever their form.
> - □ Service desk identity checks do not rely on voice or video alone.
> - □ AI applications log prompts, retrieved content, tool calls and outputs, with privacy safeguards, into the telemetry pipeline.
> - □ Detections cover indirect injection in retrieved content and policy-violating outputs.
> - □ AI agents have dedicated least-privilege identities, baselines and rate limits.
> - □ Every AI feature has a kill switch the incident commander may use, and <span data-source="eu-regulation-2024-1689">AI Act</span> classification is recorded.
> - □ AI incidents are recorded once, in the incident process, and feed the AI management system where one exists.
> - □ AI tools in the SOC are evaluated on the organization’s own data, with false clearances reported separately.
> - □ AI output in the SOC is advisory, cited, labelled and sampled in quality review.
> - □ A policy for AI in security operations, AI literacy training and vendor assessment are in place.
> - □ For browsing agents, actions are compared with the user’s task.
> - □ When a local agent is compromised, its permissions in connected services are withdrawn at the same time as the device is isolated, and its memory is not reused.

*Developed as a case:* [When AI is the attack](https://cesarcastrocuba.github.io/docforge-detection-response/site/ai-enabled-attacks/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Generative AI rarely creates new attack techniques, but it makes existing ones faster, cheaper and more convincing.
- AI applications and agents take natural language input, retrieve content, call tools and act with identities, and need monitoring of their own.
- Incidents involving AI systems need the same response discipline as any incident, with some differences specific to AI.
- AI in the SOC can summarize, write queries and investigate, but analysts must keep the decisions it cannot be trusted with.
- AI in detection and response needs governance: allowed uses, accountability, training and records.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  How should the organization defend against deepfake requests (<a href="#sec-attacks-using-ai">Section 21.1</a>)?
2.  How much AI application content should be logged (<a href="#sec-monitoring-ai">Section 21.2</a>)?
3.  Who should lead response to AI incidents (<a href="#sec-ai-incidents">Section 21.3</a>)?
4.  What role should AI play in alert triage (<a href="#sec-ai-in-soc">Section 21.4</a>)?
5.  In the deepfake call case, how did the attacker pass the service desk’s video check, and which control still stopped the takeover (<a href="#sec-ai-worked-example">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*. Online knowledge base.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.
- National Institute of Standards and Technology. *Cybersecurity Framework Profile for Artificial Intelligence (Cyber AI Profile)*. NIST IR 8596, preliminary draft, 2025.
- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 4 and
  73. 
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- European Union Agency for Cybersecurity (ENISA). *ENISA Threat Landscape*. Annual report.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- OWASP Foundation. *Agentic AI: Threats and Mitigations*. OWASP GenAI Security Project, 2025.
- Anthropic. “Disrupting an AI-Orchestrated Cyber Espionage Campaign”. 13 November 2025.
- Clark, M. “JADEPUFFER: Agentic Ransomware for Automated Database Extortion”. Sysdig, 1 July 2026.
- Google Threat Intelligence Group. “GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold”. 16 November 2026.
- European Union Agency for Cybersecurity (ENISA). *ENISA Threat Landscape*. Annual report. 2026 edition.
- Xiao, W., Abbott, T., Carlini, N. et al. “Measuring LLMs’ Impact on N-Day Exploits”. Anthropic, 8 June 2026.
- Mandiant. *M-Trends 2026*. Google Cloud, 2026.
- Australian Signals Directorate, Cybersecurity and Infrastructure Security Agency, National Security Agency, Canadian Centre for Cyber Security, National Cyber Security Centre New Zealand and National Cyber Security Centre UK. *Careful Adoption of Agentic AI Services*. May 2026, updated December 2026.
- Cybersecurity and Infrastructure Security Agency. “Defending Against Malicious Use of Agentic Offensive Frameworks”. Alert, 30 November 2026.
- Microsoft Threat Intelligence. “Agentic Offensive Framework Used in Software Supply Chain Attack Affecting Hundreds”. 14 December 2026.
- Microsoft Threat Intelligence. “Beyond ARTEX: What CyberStrikeAI Teaches Defenders About Agentic Offensive Frameworks”. 21 December 2026.
- Microsoft Threat Intelligence. “Behind the Prompts: What Agentic Attackers’ Own Conversations Reveal”. 23 December 2026.
- Team Cymru. “Tracking CyberStrikeAI Usage”. 2 March 2026.
- Check Point. “HexStrike-AI: When LLMs Meet Zero-Day Exploitation”. 2 September 2025.
- Straiker. Report on the Villager penetration testing framework. 11 September 2025.
- Amazon Web Services. “Security Update for Amazon Q Developer Extension for Visual Studio Code (Version \#1.84)”. Security bulletin AWS-2025-015 (CVE-2025-8217), 23 July 2025.
- Cline. “Post-Mortem: Unauthorized Cline CLI npm Publish”. February 2026.
- Koi Security. Report on the postmark-mcp package, September 2025, as published by Palo Alto Networks, 25 September 2025.
- Unit 42, Palo Alto Networks. “OpenClaw’s Skill Marketplace and the Emerging AI Supply Chain Threat”. 23 June 2026.
- Aim Security. “EchoLeak” (CVE-2025-32711). June 2025.

<!-- /library -->

- Section 21.2 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 21.1, Traces for AI Systems](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces) and [Section 21.4, Dashboards, Alerts and Triage](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-dashboards-alerts-triage).
- Section 21.3 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 21.5, Incidents and Learning](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning); *Enterprise AI Governance Handbook*, [Section 21.5, Post-Market Monitoring and Incidents](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring).
- Section 21.4 in the AI trilogy: *AI Software Engineering Handbook*, [Section 20.4, Background and Scheduled Agents](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch20-multi-agent-development-workflows.md#sec-background-agents); *Enterprise AI Governance Handbook*, [Section 7.2, Decision Rights Between People and Machines](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights).
- Section 21.5 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 14.4, Human Oversight That Works](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-human-oversight-works) and [Section 19.3, Mandates, Limits and Approvals](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates).

---

← [20. Exercises and Adversary Emulation](ch20-exercises-adversary-emulation.md) · [Contents](../../README.md) · [22. Measuring Detection and Response](ch22-measuring-detection-response.md) →
