← [15. Containment, Eradication and Recovery](ch15-containment-eradication-recovery.md) · [Contents](../../README.md) · [17. Crisis Management and Communication](ch17-crisis-management-communication.md) →

<a id="sec-incident-playbooks"></a>

# 16. Incident Playbooks

The previous chapters described the general practices of response: triage, investigation, automation, forensics, containment and recovery. Real incidents arrive as specific types, each with its own signals, decisions, partners and deadlines. Ransomware demands fast, broad containment and a decision about extortion; business email compromise demands a call to the bank within hours; a payment card compromise brings card brand rules and accredited investigators; an insider case brings human resources and employment law; a supplier compromise brings contracts and shared responsibility. Playbooks capture this specific knowledge so that responders do not have to rediscover it under pressure. This chapter describes playbooks for five incident types that matter to most organizations and particularly to retailers. It builds on the incident roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3) and the crisis design in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience), and on the product security incident response described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The incident response plan is generic, and responders improvise the specifics of each incident type.
> - Nobody knows who calls the bank when a fraudulent payment has left, or within what time.
> - The organization has not decided in advance how it would approach a ransom demand.
> - Payment card, insider or supplier incidents have never been exercised.
> - Playbooks exist but are long documents that nobody opens during an incident.

> [!TIP]
>
> ### Key Takeaway
>
> Write short, decision-focused playbooks for the incident types the threat profile makes likely; for each, define the signals, the first hour’s actions, the decisions and who makes them, the external parties and their deadlines, and the recovery and closure criteria; link each playbook to its detections and automation; and exercise each at least yearly, updating it after every real use.

<a id="sec-playbook-ransomware"></a>

## 16.1 Ransomware and Extortion

Ransomware remains the most disruptive threat most organizations face. Modern groups steal data before encrypting systems and extort victims twice: for decryption and for not publishing the data. Some skip encryption and extort with stolen data alone. The CISA \#StopRansomware guide gives widely used preparation and response guidance. This section describes the ransomware playbook: recognizing the early stages, immediate containment, data extortion, the ransom decision, and coordinating recovery and communication. <a href="#fig-16-1">Figure 16.1</a> shows the ransomware playbook stages: the earlier the detection, the cheaper the response.



<a id="fig-16-1"></a>

![Ransomware playbook stages: the earlier the detection, the cheaper the response](../../assets/diagrams/rendered/ch16-ransomware.png)

*Figure 16.1: Ransomware playbook stages: the earlier the detection, the cheaper the response*



<a id="sec_16_1_1"></a>

### 16.1.1 Recognizing the Early Stages

**Definition.** The early stages of a ransomware attack are the activities that precede encryption: initial access, credential theft, discovery, lateral movement, disabling of defences and backups, and data staging and exfiltration.

**Purpose.** Recognizing them allows response before encryption, when the cost is far lower.

**What it includes.** Detections for the precursors described in Chapters <a href="ch06-detection-engineering.md#sec-detection-engineering">6</a> and <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, such as remote access tool installation, credential dumping, mass discovery, shadow copy deletion, attempts to disable EDR and changes to backup retention; treating any of these on a server as a potential ransomware precursor; and escalation rules that bring in the incident commander immediately.

**Why it is needed.** Once encryption begins, the organization is in recovery mode. Hours or days usually separate the first precursors from encryption, which is the window in which response is cheap.

The playbook should start at the precursor, not at the ransom note. Precursor alerts on servers and identity infrastructure are treated as high severity, and analysts follow a short checklist: is there evidence of credential theft, lateral movement, defence evasion or data staging? A positive answer to two or more triggers the ransomware playbook. The retailer’s automatic isolation for precursors, described in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, with backup servers excepted, implements this at machine speed.

<a id="sec_16_1_2"></a>

### 16.1.2 Immediate Containment

**Definition.** Immediate ransomware containment is the set of fast, often broad actions that stop encryption and lateral movement from spreading.

**Purpose.** It limits the number of systems encrypted and preserves backups and recovery capability.

**What it includes.** EDR isolation of affected hosts; disabling compromised accounts and the adversary’s remote access; blocking lateral movement protocols between segments; isolating stores, sites or cloud accounts; protecting backup systems and the recovery vault; preserving evidence where possible; and, if encryption is spreading, broader disconnection.

**Why it is needed.** Encryption can spread across thousands of systems in minutes. Containment decisions that wait for complete information lose systems.

Ransomware is the main case where immediate, broad containment beats careful scoping, because harm is ongoing and fast. The playbook should pre-authorize the incident commander to isolate segments and to take systems offline when encryption is observed. Protecting backups comes first: backup administrative access should be checked and, if necessary, locked down with the separate backup identity domain described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery). For the retailer, store isolation of up to two hours is acceptable. Each store can trade offline for that long, the impact tolerance of store sales.

<a id="sec_16_1_3"></a>

### 16.1.3 Data Extortion and Leak Sites

**Definition.** Data extortion is the threat to publish or sell stolen data unless the victim pays; leak sites are the websites where ransomware groups publish victims’ names and data.

**Purpose.** Handling it well limits harm to customers, employees and partners whose data was taken, and meets notification obligations.

**What it includes.** Determining what data was exfiltrated through forensics, as <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> described; monitoring leak sites through threat intelligence; assessing the data for personal, payment and confidential content; notification decisions under data protection and other laws, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes; preparing customer communication; and handling contacts from the extortionists through legal counsel.

**Why it is needed.** Data extortion creates obligations whether or not the organization pays, and paying does not guarantee deletion.

Forensic evidence of what was taken is the foundation for every decision. If exfiltration volumes and destinations can be established from network and cloud logs, the organization can assess the data at risk rather than rely on the extortionists’ claims. Threat intelligence providers can monitor leak sites and alert if the organization appears. All communication with extortionists should go through counsel and, if used, a specialist negotiator, never through the security team directly.

<a id="sec_16_1_4"></a>

### 16.1.4 The Ransom Decision

**Definition.** The ransom decision is the choice whether to pay a ransom for decryption or non-publication, made by the organization’s leadership with legal advice.

**Purpose.** It ensures the decision is made deliberately, lawfully and by the right people, rather than under panic.

**What it includes.** A board-approved position set in advance; criteria for exceptions; legal checks, including sanctions screening of the threat actor, such as the guidance of the United States Treasury’s Office of Foreign Assets Control and equivalent European Union sanctions regimes; insurer involvement; law enforcement engagement; and the recognition that paying does not guarantee working decryption or deletion of data.

**Why it is needed.** A ransom decision has legal, ethical, financial and reputational consequences. Making it for the first time during an incident leads to poor decisions.

Most security guidance, including that of CISA and law enforcement, discourages payment, because it funds criminal groups and does not reliably restore data or prevent publication. Organizations should decide their position in advance and invest in recovery capability so that they never need to consider paying. The retailer’s board decided that no ransom is paid unless the crisis committee, with legal counsel, decides otherwise, and the recovery vault exists so that the question does not have to arise.

<a id="sec_16_1_5"></a>

### 16.1.5 Coordinating Recovery and Communication

**Definition.** Coordinating ransomware recovery and communication is the management of parallel recovery streams and stakeholder communication over the days or weeks a major ransomware incident lasts.

**Purpose.** It keeps a large, long incident organized and the business, customers, regulators and staff informed.

**What it includes.** Crisis management structure, as <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> describes; recovery in business priority order, as <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> described; shift patterns for responders over many days; communication with employees, customers, suppliers, regulators and the media; notification to authorities, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes; and coordination with insurers, the retainer and law enforcement.

**Why it is needed.** A major ransomware incident is a business crisis lasting weeks, not a technical incident lasting hours. Without structure, people burn out and stakeholders hear rumours.

Sustained response requires planning for fatigue: incident commanders and analysts in shifts, with handovers recorded in the case. Recovery streams — identity, infrastructure, applications, stores — each need a lead reporting to the incident commander. Communication follows the crisis plan, with the out-of-band collaboration tenant used if corporate email and chat are affected.

**Example.** The reference retailer’s ransomware playbook fits on four pages. It starts at precursors, pre-authorizes the incident commander to isolate store regions and data centre segments, lists backup protection steps first, and links to the recovery runbooks and the crisis plan. It was exercised in the first year with the executive committee, which found that nobody owned the decision to isolate all stores at once; the chief operating officer was named.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting at the ransom note. The playbook begins when files are encrypted. Precursor alerts — a remote access tool on a server, shadow copies deleted — are handled as routine, and the encryption that follows a day later is a surprise. Start the ransomware playbook at the precursors and treat them on servers as high severity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how broadly to contain when ransomware precursors appear on servers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Isolate affected hosts only | Single host, no sign of spread | Minimal disruption; adversary may hold other access |
> | Isolate the segment or site | Several hosts or credential theft observed | Stops spread within reach; site disruption |
> | Broad isolation of all sites | Encryption observed or domain-level compromise | Maximum protection; major business disruption |

<a id="sec-playbook-bec"></a>

## 16.2 Business Email Compromise and Payment Fraud

Business email compromise uses compromised or impersonated email accounts to trick organizations into paying fraudsters, typically by changing a supplier’s bank details or requesting an urgent transfer. The losses are large and the recovery window is short. The FBI’s Internet Crime Complaint Center publishes guidance on recognizing and reporting it. This section describes the business email compromise playbook: patterns, detection signals, payment recall, mailbox investigation and supplier coordination. It closes with a related fraud that targets customers instead of the finance team: fake shops and cloned apps. <a href="#fig-16-2">Figure 16.2</a> shows business email compromise: from suspicious request to payment recall.



<a id="fig-16-2"></a>

![Business email compromise: from suspicious request to payment recall](../../assets/diagrams/rendered/ch16-bec.png)

*Figure 16.2: Business email compromise: from suspicious request to payment recall*



<a id="sec_16_2_1"></a>

### 16.2.1 Patterns of Business Email Compromise

**Definition.** Business email compromise patterns are the recurring schemes fraudsters use: supplier impersonation, compromised supplier mailboxes, compromised internal mailboxes, executive impersonation and payroll diversion.

**Purpose.** Knowing the patterns helps finance staff and analysts recognize them and helps the playbook cover each.

**What it includes.** Bank detail change requests from suppliers; urgent payment requests apparently from executives; payroll redirection requests from employees; invoice manipulation within real email threads; lookalike domains; and attacks through genuinely compromised supplier mailboxes, which pass email authentication checks.

**Why it is needed.** Business email compromise relies on plausibility. The most dangerous version comes from a real supplier’s mailbox in an existing conversation, where nothing looks wrong technically.

Compromised supplier mailboxes are a supplier incident and a fraud attempt at once. The retailer’s accounts payable team, described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, receives about 23 bank detail change requests a year, of which 9 came from compromised supplier mailboxes. Technical controls alone cannot stop these; the decisive control is a business process: verifying any bank change by calling the supplier on a number already held, never on one in the email.

<a id="sec_16_2_2"></a>

### 16.2.2 Detection Signals

**Definition.** Business email compromise detection signals are the technical and business indicators that a fraud attempt or mailbox compromise is under way.

**Purpose.** They allow intervention before money moves, or at least before it is unrecoverable.

**What it includes.** Mailbox rules that hide or forward messages; sign-ins from unusual locations followed by mailbox access; lookalike domains in email; bank change requests; payment requests outside normal patterns; reports from accounts payable; and correlations such as a risky sign-in followed by a finance-related email, described in Chapter 10.

**Why it is needed.** Most business email compromise is discovered after payment, when recovery is hardest. Earlier signals save money.

Accounts payable is the most important sensor. Every bank change request should be reported to security, not only verified, so that analysts can check for a mailbox compromise behind it. Internal mailbox compromise is detected through identity signals and mailbox rule creation; supplier mailbox compromise can only be inferred from the request itself and the supplier’s response to verification.

Business email compromise increasingly leaves email. Attackers follow a spoofed message with a call in a cloned voice, or join a video call with a synthetic face, to add urgency and authority, as in the attempted fraud on the retailer’s finance team (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>). The signals then sit in collaboration logs as well as mail: external accounts in meetings that use an internal executive’s name, unfamiliar external tenants inviting finance staff, and payment requests that arrive outside the normal process. The control that worked was process rather than detection: a call-back to a known number and a second approval for any payment change, which the playbook treats as mandatory whatever channel the request came through.

<a id="sec_16_2_3"></a>

### 16.2.3 Payment Recall

**Definition.** Payment recall is the attempt to stop or reverse a fraudulent payment through the organization’s bank, the receiving bank and, where available, law enforcement.

**Purpose.** It recovers funds before fraudsters move them on.

**What it includes.** Immediate contact with the organization’s bank’s fraud team, with payment details; requests for recall through interbank channels; reports to law enforcement and, where they exist, national fraud reporting channels; preservation of evidence; and documentation for insurance.

**Why it is needed.** Fraudsters move funds within hours. Recall succeeds far more often when started on the same day than after several days.

The playbook must make the first call fast and specific: who in treasury calls which bank number, with which information, at any hour. Treasury and security should agree this in advance and test the contact numbers. Insurance policies often cover business email compromise losses only if specific verification procedures were followed, so the playbook records evidence that they were.

<a id="sec_16_2_4"></a>

### 16.2.4 Mailbox Investigation

**Definition.** Mailbox investigation determines how a mailbox was compromised, what the adversary did with it and what data they could have read.

**Purpose.** It establishes scope, identifies other targets and supports notification decisions.

**What it includes.** Sign-in and token history; mailbox audit records of items read, sent and deleted; mailbox rules and forwarding; application consents; messages sent to other organizations; and the content the adversary accessed, which may include personal data.

**Why it is needed.** A compromised mailbox may have been used to defraud other organizations and may have exposed personal data, creating obligations beyond the payment.

Mailbox audit logging must be enabled in advance, with retention long enough for investigation, as <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> noted for SaaS evidence. When an internal mailbox sent fraudulent requests to customers or suppliers, the organization should warn them promptly, because they are now targets. When the mailbox held personal data that the adversary read, the notification assessment described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> applies.

<a id="sec_16_2_5"></a>

### 16.2.5 Supplier Coordination

**Definition.** Supplier coordination in business email compromise is the communication with a supplier whose mailbox appears compromised, or whose identity was impersonated.

**Purpose.** It stops further fraud, helps the supplier contain their incident and protects the relationship.

**What it includes.** Notifying the supplier through a known contact, not the compromised mailbox; sharing indicators; pausing payments to that supplier until bank details are verified; agreeing how the supplier will confirm containment; and recording the case for supplier risk management.

**Why it is needed.** A supplier with a compromised mailbox will target other customers too and may continue to target the organization.

Suppliers are often smaller organizations with limited security capability. A brief, helpful notification with specific indicators — the sign-in source, the time of the fraudulent message — is more useful than a demand. Procurement and supplier risk teams should record the incident so that it informs the supplier’s risk rating and future contract terms.

<a id="sec_16_2_6"></a>

### 16.2.6 Fake Shops and Cloned Apps

**Definition.** A fake shop or cloned app imitates the organization’s brand in order to collect payments, passwords or card data from its customers.

**Purpose.** The playbook shortens the life of each copy and limits the harm to customers.

**What it includes.** Monitoring of new domains and certificates, advertisements, app stores and social media; a simple way for customers and staff to report; evidence with date, address and screenshots; reports to several parties at once; a public page with the genuine addresses and apps; and measures for time to removal and for customers harmed.

Whom the team contacts depends on what stops the harm fastest.

<a id="tbl-16-1"></a>



Table 16.1: Parties that can stop fake shops and cloned apps

| Party | What it can do |
|:---|:---|
| Payment provider or bank | Stop the payments to the operator |
| Advertising platform | Stop the flow of new visitors |
| Browser and email filters | Warn visitors, often within hours |
| App store | Remove the app and the publisher’s other apps |
| Host and domain registrar | Switch off the site or the name |
| Police and consumer organizations | Connect cases and warn the public |



**Why it is needed.** The organization’s own systems have usually not been attacked, so it is often unclear who is responsible. The playbook therefore names one owner, usually in security or fraud, with legal counsel for trademark and domain claims. The customers still call the organization, and its name is on the fake receipt.

A study for the European Parliament of July 2026 shows how large the wider problem is. A German consumer organization had listed more than 60,000 fake shops in German-speaking countries by 2025, with more than 1,000 new entries each month. Not all of them copy a known brand. According to the study, a shop that has been taken down is often back within hours. Removing single addresses is therefore not enough. The team groups copies by payment account, advertising account and page structure, and reports the group. It also checks its web logs for copies that load images from the genuine shop, because they reveal new addresses early.

The message to customers is short: how to recognize the genuine shop, whom to call at the bank, and that the organization never asks for a card number by message. The organization rarely knows who entered data on a copy. It asks customers to report it, and watches for sign-ins that follow the pattern of account takeover (<a href="ch10-network-email-application-detection.md#sec_10_4_2">Section 10.4.2</a>). Accounts that are known or suspected to be affected get their sessions ended and their password reset (Section 10.4.5). Customers who entered card data are told to call their bank at once. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-browser-front-end-security) explains what can and cannot be protected against copying.

**Example.** The reference retailer’s business email compromise playbook names the treasury manager and a deputy as the people who call the bank’s fraud line, with the numbers printed on their role cards; a test call is made each quarter. The supplier bank change caught by the accounts payable call-back during the phishing campaign in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> followed this playbook: the supplier was told through its known account manager, payments to it were paused for two days, and indicators were shared with the European retail sharing community.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting until Monday. A fraudulent payment is discovered on Friday afternoon, and the team decides to investigate thoroughly before contacting the bank. By Monday the funds have been moved through several accounts. Call the bank’s fraud team immediately, investigate in parallel and make sure the right people can do this at any hour.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to verify supplier bank detail changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Call-back to a known number for every change | Default for all organizations | Stops most fraud; small delay for suppliers |
> | Supplier portal with verified identity | Large supplier base; procurement platform available | Scalable and auditable; portal accounts can also be compromised |
> | Email confirmation only | Never for bank changes | Fast; defeated by compromised supplier mailboxes |

<a id="sec-playbook-card-data"></a>

## 16.3 Payment Card Data Compromise

For a retailer, a payment card compromise is among the most consequential incidents. It involves the acquiring bank, the card brands, possibly an accredited forensic investigator, and strict obligations under <span data-source="pci-dss-4-0-1">PCI DSS</span>. Requirement 12.10 of PCI DSS version 4.0.1 requires an incident response plan that covers card data compromise, including the card brands’ specific procedures. This section describes the card data compromise playbook: indicators, immediate actions, working with the acquirer and card brands, establishing scope and window, and e-commerce skimming. <a href="#fig-16-3">Figure 16.3</a> illustrates handling a payment card data compromise with the acquirer and card brands.



<a id="fig-16-3"></a>

![Handling a payment card data compromise with the acquirer and card brands](../../assets/diagrams/rendered/ch16-card-compromise.png)

*Figure 16.3: Handling a payment card data compromise with the acquirer and card brands*



<a id="sec_16_3_1"></a>

### 16.3.1 Indicators of Card Data Compromise

**Definition.** Indicators of card data compromise are signals, internal or external, that cardholder data may have been stolen from the organization’s systems.

**Purpose.** Recognizing them early starts the obligations and actions the card brands require.

**What it includes.** Notification from the acquirer of a common point of purchase, where fraud on many cards traces back to the organization; detections of memory scraping malware on tills, as <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> described; unauthorized scripts or changes on payment pages; skimming devices found on terminals; and reports from customers or law enforcement.

**Why it is needed.** Card data compromises are often discovered externally, months after they began, through fraud analysis by card brands and banks.

The retailer’s own detections cover the main internal indicators: payment page script monitoring, described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-runtime-protection), terminal integrity checks in stores and the till detections of <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>. External notification from the acquirer is handled as an incident at level 2 at least, even before any internal evidence is found, because the card brands set deadlines from that moment.

<a id="sec_16_3_2"></a>

### 16.3.2 Immediate Actions

**Definition.** Immediate actions in a card data compromise are the steps taken in the first hours to stop the theft and preserve evidence without destroying it.

**Purpose.** They stop further card theft and preserve what the forensic investigator will need.

**What it includes.** Containment that does not destroy evidence, such as network isolation rather than rebuild; preservation of logs, memory and disk images; notification of legal counsel; notification of the acquirer within the time the contract requires; restricting knowledge of the incident to those who need it; and documenting every action.

**Why it is needed.** Remediating payment systems before preservation can make it impossible to establish the compromise window, which increases the number of cards treated as at risk and the liability.

The playbook’s first page should state clearly: do not wipe, rebuild or power off payment systems without the incident commander’s decision; isolate them through the network; capture memory first. These instructions run against the instinct to clean up, which is why they need to be explicit. The forensic preparation in <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> — the till collection procedure agreed with the vendor and the accredited investigator on the retainer — exists for this moment.

<a id="sec_16_3_3"></a>

### 16.3.3 Working with the Acquirer and Card Brands

**Definition.** Working with the acquirer and card brands means meeting the notification, investigation and reporting obligations that card brand rules and the acquiring agreement impose.

**Purpose.** It limits penalties and liability and keeps the ability to accept cards.

**What it includes.** Notifying the acquirer, which informs the card brands; engaging a PCI Forensic Investigator when required; providing information and access to the investigator; reviewing preliminary and final reports; agreeing remediation; and validating compliance afterwards.

**Why it is needed.** The card brands’ processes run on their own timetable and the organization does not control the investigator’s findings. Cooperation and preparation reduce the cost.

Legal counsel and the payment team lead the relationship with the acquirer; the incident response team supports the investigator. Because the investigator’s report goes to the card brands, the organization should make sure its own forensic understanding is ready so that factual errors can be corrected in review. Costs can include investigator fees, card reissuance, fraud losses and penalties, which is a strong argument for point-to-point encryption and tokenization, as the retailer uses in its own stores.

<a id="sec_16_3_4"></a>

### 16.3.4 Establishing Scope and Window

**Definition.** Establishing scope and window means determining which systems, locations and channels were affected and the period during which card data was at risk.

**Purpose.** Scope and window determine which cards are treated as compromised and therefore the size of the impact.

**What it includes.** Identification of affected tills, stores, servers or web pages; the earliest evidence of compromise; the date of containment; the payment flows that passed through affected systems; and logs or evidence that allow the window to be narrowed.

**Why it is needed.** Without evidence to narrow it, the window defaults to a wide period and every card used in it is at risk.

Evidence that narrows scope and window has direct financial value. Logs that show when a malicious script first appeared on a payment page, or EDR records that show when malware first ran on a till, can reduce the window from months to weeks. Point-to-point encryption narrows scope dramatically, because cards entered on validated encrypting terminals were never exposed to the tills. The legacy tills in the retailer’s acquired stores were a priority for migration precisely because they widened the potential scope.

<a id="sec_16_3_5"></a>

### 16.3.5 E-commerce Skimming

**Definition.** E-commerce skimming is the theft of card and personal data from online checkout pages through malicious scripts injected into the page or its dependencies.

**Purpose.** A specific playbook addresses the most common way card data is stolen online.

**What it includes.** Inventory and authorization of payment page scripts and monitoring of changes and of HTTP headers, as <span data-source="pci-dss-4-0-1">PCI DSS 4.0.1</span> requirements 6.4.3 and 11.6.1 require; content security policy and its violation reports; synthetic browser checks; identification of the injected code and its source; rollback; analysis of exfiltration destinations; and determination of affected sessions.

**Why it is needed.** Skimming scripts can run for months unnoticed, and they often arrive through third-party scripts or compromised dependencies rather than through the organization’s own code.

The design of the checkout matters most: when card fields are entered in the payment provider’s hosted fields, as at the retailer, scripts on the retailer’s page cannot read card numbers, though they may still capture personal data or overlay fake forms. Content security policy limits where scripts may send data, and violation reports are an early detection signal. The worked example in this chapter shows a skimming attempt arriving through a compromised dependency.

**Example.** The reference retailer’s card data playbook begins with a one-page instruction card for store managers and analysts — isolate, do not power off, call the incident commander — and names the head of payments and legal counsel as owners of the acquirer relationship. It was exercised as a tabletop with the acquirer’s relationship manager attending, which revealed that the acquiring agreement required notification within 24 hours of suspicion, not of confirmation, and the playbook was corrected.

> [!WARNING]
>
> ### Common Pitfall
>
> Confirm before telling the acquirer. The team waits for proof before notifying the acquirer, while the contract requires notification on suspicion. When the investigation later confirms the compromise, the delay itself becomes a breach of contract and a factor in penalties. Read the acquiring agreement, put its deadlines in the playbook and involve legal counsel from the first suspicion.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to reduce the scope of card data incidents in advance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Point-to-point encryption and hosted payment fields | New or refreshed payment estate | Greatly reduced scope and impact; investment and vendor dependency |
> | Strong monitoring of in-scope systems | Legacy systems that cannot be changed soon | Earlier detection and narrower windows; full scope remains |
> | Accept full scope | Never as a long-term position | Lowest effort; largest liability in an incident |

<a id="sec-playbook-insider"></a>

## 16.4 Insider Threat

Insider incidents involve people who have legitimate access: employees, contractors and partners. They may act maliciously, carelessly, or because their credentials or devices were compromised. Insider cases raise distinct legal, privacy and human questions. The CERT *Common Sense Guide to Mitigating Insider Threats* describes practices for prevention and response. This section describes insider types, indicators and monitoring, coordination with human resources and legal counsel, proportionate investigation, and departing employees.

<a id="sec_16_4_1"></a>

### 16.4.1 Types of Insider Threat

**Definition.** Insider threat types are the categories of harm caused by people with legitimate access: malicious insiders, negligent insiders and compromised insiders whose access is used by an outside adversary.

**Purpose.** Distinguishing them shapes the response, which differs greatly between a careless mistake and deliberate theft.

**What it includes.** Data theft, often by departing employees; fraud, such as refund or gift card abuse in stores; sabotage; negligent data exposure, such as sharing files publicly; policy violations; and compromised accounts that look like insider activity.

Insider threats differ in intent and in the signals they leave, as the table summarizes.

<a id="tbl-16-2"></a>



Table 16.2: Types of insider threat, their intent and their signals

| Type | Intent | Typical signal |
|:---|:---|:---|
| Data theft | Deliberate, often on departure | Mass downloads or uploads to personal storage |
| Fraud | Deliberate gain | Unusual refunds or gift card activity at a till |
| Sabotage | Deliberate harm | Deletion or configuration changes outside duties |
| Negligent exposure | Accidental | Files shared publicly |
| Policy violation | Often convenience | Use of unapproved tools or services |
| Compromised account | External adversary acting as an insider | Activity at odd times or from unusual devices |



**Why it is needed.** Treating a negligent employee as a criminal damages trust and may break employment law; treating a malicious insider as a mistake lets harm continue.

For a retailer, store-level fraud — refund abuse, gift card manipulation, discount misuse — is the most frequent insider issue and is usually handled by loss prevention rather than security. The security playbook concentrates on cases involving systems and data: privileged users abusing access, data theft, and sabotage. Clear boundaries between loss prevention, security, human resources and legal counsel prevent cases from falling between teams.

<a id="sec_16_4_2"></a>

### 16.4.2 Indicators and Monitoring

**Definition.** Insider indicators are behaviours and events that may signal insider risk, and insider monitoring is the collection and analysis of such signals within legal limits.

**Purpose.** They allow early detection of insider harm while respecting employees’ rights.

**What it includes.** Technical signals such as unusual data downloads, mass file access, uploads to personal storage, access outside role and privilege misuse; business signals such as resignation, disciplinary action or role change; user behaviour analytics; data loss prevention; and governance through privacy assessment and employee representatives.

**Why it is needed.** Insiders do not need to break in, so many intrusion detections do not apply. Behavioural signals are often the only ones.

Insider monitoring must be proportionate and transparent. In the European Union, monitoring of employees is subject to data protection law and often to agreement with employee representatives, as the telemetry DPIA in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described. Pseudonymizing analytics until a threshold is met, so that analysts see a pattern before they see a name, is one effective safeguard. Combining technical signals with human resources events, such as a notice of resignation, improves precision but must be agreed with human resources and legal counsel.

<a id="sec_16_4_3"></a>

### 16.4.3 Coordination with Human Resources and Legal Counsel

**Definition.** Coordination with human resources and legal counsel is the joint management of insider cases by security, human resources, legal and the employee’s management.

**Purpose.** It ensures that investigation and any action against an individual are lawful, fair and effective.

**What it includes.** A small insider case group with named members; criteria for opening a case; confidentiality rules; decisions on interviewing, suspending or dismissing; preservation of evidence for possible legal action; and involvement of law enforcement where appropriate.

**Why it is needed.** Security teams are not equipped to make employment decisions, and human resources teams need evidence they can rely on. Acting alone, either can cause legal harm.

The case group should meet quickly when a case opens and agree the next steps before anyone confronts the individual. Security’s role is to collect and analyse evidence; human resources and legal counsel decide what to do with it. Cases must be strictly confidential, with access in the case management system limited to the group, because an insider investigation that leaks harms the individual whether or not they are guilty.

<a id="sec_16_4_4"></a>

### 16.4.4 Proportionate Investigation

**Definition.** Proportionate investigation means limiting insider investigation to what is necessary to establish the facts, with safeguards for privacy and fairness.

**Purpose.** It protects employees’ rights and the organization’s legal position.

**What it includes.** A defined scope and question; authorization by the case group; collection limited to relevant systems and periods; avoiding personal content where possible; documentation of decisions; and the forensic handling described in <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a>.

**Why it is needed.** An investigation that collects everything about an employee may itself breach privacy law and undermine any later action.

Proportionality also protects investigators from bias. Starting with a specific question — “did this person copy the customer list to personal storage before resigning?” — and collecting only the evidence that answers it produces clearer findings than a broad search. Where the evidence shows a compromised account rather than a malicious insider, the case becomes an ordinary security incident and the employee is treated as a victim.

<a id="sec_16_4_5"></a>

### 16.4.5 Departing Employees and Role Changes

**Definition.** Departing employees and role changes are the transitions in which insider risk peaks, through data taken on departure or access retained after a move.

**Purpose.** Managing them reduces the most common insider data loss and the access that outlives its need.

**What it includes.** Timely removal of access on departure, driven by human resources data; review of access on role change; heightened monitoring, within legal limits, for data movement in the notice period; recovery of devices; and reminders of confidentiality obligations.

**Why it is needed.** Departing employees are responsible for a large share of insider data theft, and orphaned accounts of former employees are a favourite target of outside adversaries.

The human resources feed added to identity monitoring in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> lets detections know who is leaving and who has changed role. Access removal on the last day should be automatic. For roles with access to sensitive data, such as customer data or pricing, the notice period may warrant closer attention to data movement, agreed with employee representatives in advance.

**Example.** The reference retailer’s insider case group consists of the incident response lead, a human resources business partner, employment counsel and the data protection officer. In its first year it handled six cases: four negligent sharing of files, one compromised account first suspected as an insider and one departing buyer who copied supplier pricing files to personal storage, which was resolved through legal counsel without dismissal proceedings.

> [!WARNING]
>
> ### Common Pitfall
>
> The security team as investigator, judge and jury. Analysts who suspect an employee search their mailbox, files and browsing history without authorization, then confront them. The evidence is challenged, the employee’s representatives complain and the organization faces a privacy claim. Open insider cases only through the case group, define the question and scope, and let human resources and legal counsel decide on action.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the approach to insider monitoring.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Targeted monitoring of high-risk events | Most organizations | Proportionate; misses insiders who avoid those events |
> | Pseudonymized behavioural analytics for all staff | Large workforce with sensitive data; agreed with employee representatives | Broader detection; complexity and governance effort |
> | No specific insider monitoring | Small organizations with low data sensitivity | No intrusion; insider harm found late |

<a id="sec-playbook-supplier"></a>

## 16.5 Supplier and Supply Chain Incidents

Suppliers are part of the attack surface: their access to the organization’s systems, the software they provide, and the data they hold on its behalf can all be compromised. NIST SP 800-161 Revision 1 describes cybersecurity supply chain risk management practices. This section describes supplier incident types, containing supplier access, software supply chain incidents, breaches at service providers, and coordination through contracts. <a href="#fig-16-4">Figure 16.4</a> shows three kinds of supplier incident and the first response to each.



<a id="fig-16-4"></a>

![Three kinds of supplier incident and the first response to each](../../assets/diagrams/rendered/ch16-supplier.png)

*Figure 16.4: Three kinds of supplier incident and the first response to each*



<a id="sec_16_5_1"></a>

### 16.5.1 Types of Supplier Incident

**Definition.** Supplier incident types are the ways a supplier’s compromise can affect the organization: through access the supplier has, through software or services it provides, and through data it holds.

**Purpose.** The type determines the response: containing access, assessing software, or managing a breach the organization cannot investigate itself.

**What it includes.** Compromised supplier remote access or accounts; malicious or vulnerable software and updates; compromised open source dependencies; breaches of service providers holding the organization’s data; outages of critical providers caused by attacks; and compromised supplier mailboxes, covered in <a href="#sec-playbook-bec">Section 16.2</a>.

Each kind of supplier incident needs a different first response, as the table summarizes.

<a id="tbl-16-3"></a>



Table 16.3: Types of supplier incident and the first response to each

| Type | First response |
|:---|:---|
| Compromised supplier remote access or accounts | Restrict or revoke the supplier’s access paths |
| Malicious or vulnerable software and updates | Find affected installations and stop updates |
| Compromised open source dependencies | Query SBOMs for the affected versions |
| Breach at a provider holding the organization’s data | Verify the notification and identify the data affected |
| Outage of a critical provider caused by an attack | Invoke continuity plans |
| Compromised supplier mailbox | Contact the supplier through a known channel; hold payment changes |



**Why it is needed.** Supplier incidents are increasing and often affect many organizations at once, which changes how information arrives and how much control the organization has.

Several incidents earlier in this book involved suppliers: the remote administration tool on an acquired store server installed by a former supplier in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, the supplier gateway alert escalated to an old mailbox in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, and the managed file transfer server used by carriers in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>. The threat profile in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> lists supplier compromise as one of six main threat classes.

<a id="sec_16_5_2"></a>

### 16.5.2 Containing Supplier Access

**Definition.** Containing supplier access is the rapid restriction or revocation of a supplier’s connections and accounts when the supplier or its access is suspected to be compromised.

**Purpose.** It cuts off an adversary who is using a supplier’s trusted path.

**What it includes.** An inventory of supplier access paths, ideally concentrated in a supplier access gateway as the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture) describes; the ability to revoke a supplier’s access in one action; review of what the supplier’s accounts did; contact with the supplier through known channels; and criteria for restoring access.

**Why it is needed.** Supplier access is often broad and lightly monitored. Revocation that requires finding accounts across many systems is too slow.

Containment of supplier access affects business operations that depend on the supplier, so the playbook should name the business owner of each critical supplier who must be told. Restoring access should require the supplier’s confirmation of containment and, for high-risk suppliers, evidence such as a summary of their investigation.

<a id="sec_16_5_3"></a>

### 16.5.3 Software Supply Chain Incidents

**Definition.** Software supply chain incidents are compromises of software the organization uses or builds on: malicious versions of open source packages, compromised vendor updates, or tampering in build systems.

**Purpose.** A specific playbook allows fast identification of where the affected software runs and what it did.

**What it includes.** Advisories from vendors, registries and threat intelligence; queries of software bills of materials to find affected components, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms) describes; analysis of the malicious behaviour; detection of that behaviour in telemetry; rollback or replacement; credential rotation where the code could have stolen secrets; and coordination with the product security response for the organization’s own products.

**Why it is needed.** A malicious package may be pulled into many applications automatically. Without an inventory, the organization cannot say quickly whether it is affected.

Software bills of materials turn “are we affected?” from days of manual searching into a query. The retailer’s SBOM query in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-vuln-worked-example) found a vulnerable library in 60 components in 20 minutes. Malicious packages differ from vulnerable ones: they act, so the playbook must also ask what the code did while it ran — whether it read secrets, contacted external hosts or altered pages — and treat any secrets in the affected environment as exposed.

<a id="sec_16_5_4"></a>

### 16.5.4 Breaches at Service Providers

**Definition.** A breach at a service provider is a compromise of a third party that holds or processes the organization’s data or runs part of its operations.

**Purpose.** A playbook ensures the organization assesses its exposure and meets its own obligations, even though it cannot investigate directly.

**What it includes.** Receiving and verifying the provider’s notification; identifying which data and services are affected; assessing personal data and notification obligations as controller, as <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> describes; rotating credentials shared with the provider; adjusting detections; and requesting information under the contract.

**Why it is needed.** The organization remains responsible for its customers’ data even when a processor is breached, and its customers will hold it responsible.

Information from breached providers is often slow and incomplete. The playbook should list the questions to ask — which data, which period, what evidence of access, what containment — and record the answers. Contracts should require prompt notification and cooperation, which <a href="#sec_16_5_5">Section 16.5.5</a> describes.

<a id="sec_16_5_5"></a>

### 16.5.5 Coordination and Contracts

**Definition.** Coordination and contracts in supplier incidents are the agreements and relationships that set out notification duties, cooperation, evidence sharing and remedies.

**Purpose.** They give the organization the information and support it needs during a supplier incident.

**What it includes.** Contract clauses for incident notification within defined times; cooperation with investigations; access to logs and evidence; security requirements; right to audit; named security contacts verified periodically; and participation in sector sharing communities.

**Why it is needed.** Without contractual duties, a supplier may notify late or not at all and may refuse to share information.

<span data-source="eu-directive-2022-2555">NIS2</span> requires essential and important entities to address supply chain security, including security aspects of relationships with direct suppliers, and the retailer, as an important entity, includes incident notification and cooperation clauses in contracts with critical suppliers. Security contacts at suppliers should be verified yearly, because, as the product security response in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure) found with a partner, contacts change without notice.

**Example.** The reference retailer’s supplier incident playbook covers the three types with separate first pages. Supplier access is revoked through the supplier access gateway in one action by the incident commander; software supply chain incidents start with an SBOM query and a check of what the code did; service provider breaches start with a standard questionnaire sent to the provider’s security contact and an assessment by the data protection officer.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for the supplier. A critical supplier announces a breach, and the organization waits for details before acting. Meanwhile the supplier’s credentials and connections into the organization remain active. Restrict supplier access and rotate shared credentials immediately, then restore them when the supplier has confirmed containment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to a suspected supplier compromise affecting access.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Revoke all supplier access immediately | Evidence of compromise or high-risk access | Stops the threat; business processes depending on the supplier stop |
> | Restrict access and monitor closely | Low-risk access; critical business dependency | Business continues; residual risk during investigation |
> | Continue with heightened monitoring | Unconfirmed reports; minimal access | No disruption; relies on detection |

<a id="sec-playbooks-worked-example"></a>

## 16.6 Worked Example — A Compromised Dependency in the Storefront

**Context and constraints.** On a Tuesday afternoon, the storefront team’s automated dependency update merged a new minor version of a small front-end form validation library, which passed all tests and the security checks in the pipeline. The release went to the canary at 14:10, serving 5 percent of traffic. Unknown to the team, the library’s maintainer account had been taken over the day before, and the new version contained code that, on the checkout page, collected the name, address, email and phone fields and tried to send them to a lookalike analytics domain. Card fields, entered in the payment provider’s hosted fields, were not readable. At 14:16 content security policy violation reports from customers’ browsers spiked, and at 14:25 the synthetic browser check reported a new outbound destination on the checkout page.

**Alternatives considered.** The incident commander considered three responses at 14:30.

<a id="tbl-16-4"></a>



Table 16.4: Options considered for the compromised storefront dependency

| Option | Approach | Main drawback |
|:---|:---|:---|
| Roll back and investigate | Stop the canary and roll back, then analyse the library | Some evidence of the code’s behaviour must be reconstructed from the artefact |
| Leave the canary running to observe | Observe the exfiltration attempts to learn more | Exposes more customers; unacceptable |
| Take the checkout offline | Stop all online sales until analysis is complete | Large revenue loss; the canary rollback already removes the code |



**Outcome.** The canary was rolled back at 14:40 and the dependency was pinned to the previous version. The software supply chain playbook ran in parallel: an SBOM query at 14:50 found the malicious version in no other component of the checkout platform, the library’s behaviour was analysed in the lab, and the lookalike domain was blocked at the edge and added to detection. Content security policy reports showed that every exfiltration attempt from the about 2,600 canary sessions that reached checkout was blocked by browsers that enforce the policy; for about 40 sessions from browsers that do not send reports, blocking could not be confirmed. The incident was set at level 2. The data protection officer assessed the risk to those 40 customers as low but decided to inform them as a precaution; no notification to the supervisory authority was required. The registry and the library’s maintainers were informed, and indicators were shared with the European retail sharing community. <a href="#fig-16-5">Figure 16.5</a> shows timeline of the compromised dependency response.



<a id="fig-16-5"></a>

![Timeline of the compromised dependency response](../../assets/diagrams/rendered/ch16-dependency.png)

*Figure 16.5: Timeline of the compromised dependency response*



**Costs and measures.** The response took about 14 person-days across security, the storefront team and the platform team. Three changes followed: automated dependency updates now wait for a new version to be at least 72 hours old before merging, except for security fixes; the rate of content security policy violations became a canary health signal that triggers automatic rollback; and the payment page script inventory gained a check that compares outbound destinations of each build with the previous release.

**Failure scenario.** The SBOM query covered the checkout platform, but not a marketing microsite run by the acquired chain’s former e-commerce team outside the paved road, which the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads) notes was never in the scorecard. Two days later, an advisory from the registry led an analyst to search all repositories and find the same malicious version in the microsite’s newsletter sign-up form, live for three days without any content security policy. About 2,300 email addresses and names had been sent to the lookalike domain. The incident was reopened, the supervisory authority was notified within 72 hours of that discovery and the affected people were informed. The SBOM inventory was extended to every web property, including acquired ones, the microsite was moved to the paved road, and the playbook’s first query now runs across all repositories rather than the affected platform only.

> [!NOTE]
>
> ### Review Checklist — Incident Playbooks
>
> - □ Playbooks exist for the incident types the threat profile makes likely, each with a short first page.
> - □ The ransomware playbook starts at precursors and protects backups first.
> - □ The ransom decision, sanctions checks and authority are agreed with the board in advance.
> - □ Named people can call the bank’s fraud line at any hour, and the numbers are tested quarterly.
> - □ Every supplier bank change is verified by call-back and reported to security.
> - □ The card data playbook preserves evidence, meets the acquirer’s deadlines and involves legal counsel at once.
> - □ Payment page scripts, content security policy reports and synthetic checks detect skimming.
> - □ Insider cases are opened only through a case group with human resources, legal counsel and data protection.
> - □ Supplier access can be revoked in one action, and SBOM queries cover all software including acquired estates.
> - □ Each playbook is linked to its detections and automation, exercised yearly and updated after every use.
> - □ Fake shops and cloned apps have a playbook with contacts at payment providers, platforms, app stores and hosts.

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Modern ransomware groups steal data before encrypting and extort victims twice, which makes ransomware the most disruptive threat.
- Business email compromise tricks organizations into paying fraudsters, and verification of payment changes is the key control.
- A payment card compromise involves acquiring banks, card brands and investigators, and scope reduction in advance limits its impact.
- Insider incidents involve people with legitimate access, so monitoring must be targeted and proportionate.
- Suppliers’ access, software and data are part of the attack surface, and supplier incidents need their own playbook.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  How broadly should the organization contain when ransomware precursors appear on servers (<a href="#sec-playbook-ransomware">Section 16.1</a>)?
2.  How should supplier bank detail changes be verified (<a href="#sec-playbook-bec">Section 16.2</a>)?
3.  How can the scope of card data incidents be reduced in advance (<a href="#sec-playbook-card-data">Section 16.3</a>)?
4.  What are the trade-offs of targeted monitoring and behavioural analytics for insider threat (<a href="#sec-playbook-insider">Section 16.4</a>)?
5.  In the compromised storefront dependency, why was the marketing microsite missed, and what did it show about inventories outside the paved road (<a href="#sec-playbooks-worked-example">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Cybersecurity and Infrastructure Security Agency and Multi-State Information Sharing and Analysis Center. *\#StopRansomware Guide*. 2023.
- Federal Bureau of Investigation, Internet Crime Complaint Center. *Business Email Compromise* public service announcements and guidance. Online.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Software Engineering Institute, CERT National Insider Threat Center. *Common Sense Guide to Mitigating Insider Threats*, Seventh Edition. Carnegie Mellon University, 2022.
- Boyens, J. et al. *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*. NIST SP 800-161 Revision 1, 2022.
- U.S. Department of the Treasury, Office of Foreign Assets Control. *Updated Advisory on Potential Sanctions Risks for Facilitating Ransomware Payments*. 2021.
- Kravchyk, V., Martinaitis, Ž., Bagdonas, J. and Namysłowska, M. *Online Fraud and Fake Web Shops*. Study for the European Parliament, PE 772.655, July 2026.

<!-- /library -->

- Section 16.3 in the data trilogy: *Data Architecture Handbook*, [Section 16.4, Auditing Data Access](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-auditing-data-access).

---

← [15. Containment, Eradication and Recovery](ch15-containment-eradication-recovery.md) · [Contents](../../README.md) · [17. Crisis Management and Communication](ch17-crisis-management-communication.md) →
