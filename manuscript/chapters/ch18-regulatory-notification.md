← [17. Crisis Management and Communication](ch17-crisis-management-communication.md) · [Contents](../../README.md) · [19. Post-Incident Learning](ch19-post-incident-learning.md) →

<a id="sec-regulatory-notification"></a>

# 18. Regulatory Notification and Reporting

A significant incident starts several clocks at once. In the European Union, a <span data-source="eu-directive-2022-2555">NIS2</span> entity must send an early warning to its national CSIRT or competent authority within 24 hours; a controller of personal data must notify the supervisory authority within 72 hours; a manufacturer of products with digital elements must report actively exploited vulnerabilities and severe incidents under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>; financial entities follow the Digital Operational Resilience Act; and providers of high-risk AI systems report serious incidents under the <span data-source="eu-regulation-2024-1689">AI Act</span>. Outside the EU, other regimes apply, such as the United States Securities and Exchange Commission’s disclosure rule for listed companies. Contracts and insurance policies add their own deadlines. Each regime has its own trigger, threshold, content and recipient. Missing a deadline, notifying inconsistently or notifying wrongly can create penalties and lasting reputational harm. This chapter describes the notification map, assessing significance and materiality, evidence and records, cross-border incidents and notifying customers and partners. It builds on the compliance architecture in [Section 15.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks) and the regulatory guidance in [Section 13.7.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7_3), and on the compliance mapping described in the *Security Architecture Handbook* and the product vulnerability reporting described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say quickly which authorities must be notified of a given incident, and by when.
> - Notification decisions are made by the security team alone, or by legal alone, without the facts or the context.
> - Different notifications about the same incident have given different figures.
> - The organization operates in several countries and has not mapped which authority is responsible.
> - Customers have learned about a breach from the press before the organization told them.

> [!TIP]
>
> ### Key Takeaway
>
> Maintain one notification map of every regime, trigger, threshold, clock and recipient that applies to the organization; assess significance and risk early, document the reasoning and reassess as facts change; draft every notification from a single fact sheet of record kept in the case; plan cross-border incidents in advance; and notify affected people promptly, specifically and in plain language.

<a id="sec-notification-map"></a>

## 18.1 The Notification Map

The notification map is a structured inventory of every obligation to report an incident: statutory, regulatory, contractual and insurance. It turns a confusing landscape into a tool responders can use in the first hours. This section describes the regimes to include, triggers and thresholds, clocks and stages, roles and decision rights, and keeping the map current. <a href="#fig-18-1">Figure 18.1</a> shows the notification map: one incident, several regimes with different triggers and clocks.



<a id="fig-18-1"></a>

![The notification map: one incident, several regimes with different triggers and clocks](../../assets/diagrams/rendered/ch18-map.png)

*Figure 18.1: The notification map: one incident, several regimes with different triggers and clocks*



<a id="sec_18_1_1"></a>

### 18.1.1 Regimes to Include

**Definition.** Notification regimes are the laws, regulations, rules, contracts and policies that require the organization to report incidents to an authority or another party.

**Purpose.** Listing them all ensures none is overlooked when an incident occurs.

**What it includes.** NIS2 (<span data-source="eu-directive-2022-2555">Directive (EU) 2022/2555</span>) as transposed in each member state; <span data-source="eu-regulation-2016-679">GDPR</span> Articles 33 and 34; the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s reporting obligations in Article 14 for manufacturers; <span data-source="eu-regulation-2022-2554">DORA</span> for financial entities; the <span data-source="eu-regulation-2024-1689">AI Act</span>’s serious incident reporting in Article 73 for providers of high-risk AI systems; securities disclosure rules such as Form 8-K Item 1.05 for companies listed in the United States; sector rules; card brand rules; contractual notification duties to customers, partners and suppliers; and insurance policy conditions.

**Why it is needed.** Regimes overlap and differ. An organization that knows only GDPR may miss a NIS2 early warning; one that knows the law may miss a contractual duty that carries large damages.

Not every regime applies to every organization. The retailer is an important entity under NIS2, a controller of customer and employee data under GDPR, and a manufacturer of products with digital elements under the Cyber Resilience Act through its own-brand smart kitchen scales and loyalty app. It is not a financial entity under DORA and is not listed in the United States, so those regimes are recorded in the map as not applicable, with the reason, so that nobody spends time on them during an incident. The compliance mapping described in the *Security Architecture Handbook* provides the starting inventory.

<a id="sec_18_1_2"></a>

### 18.1.2 Triggers and Thresholds

**Definition.** Triggers and thresholds are the conditions that make a notification obligation apply: the kind of event and the level of impact or risk.

**Purpose.** They tell responders which incidents start which clocks.

**What it includes.** For <span data-source="eu-directive-2022-2555">NIS2</span>, a significant incident that causes or can cause severe operational disruption or financial loss, or considerable damage to others; for <span data-source="eu-regulation-2016-679">GDPR</span>, a personal data breach, notified to the authority unless it is unlikely to result in a risk and to individuals when the risk is high; for the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, an actively exploited vulnerability or a severe incident affecting the security of a product; for the <span data-source="eu-regulation-2024-1689">AI Act</span>, a serious incident involving a high-risk AI system; and for contracts, the definitions they contain.

**Why it is needed.** Triggers differ: a ransomware attack with no personal data may trigger NIS2 but not GDPR, while a misdirected email with personal data may trigger GDPR but not NIS2.

For some digital entities, Commission <span data-source="eu-implementing-regulation-2024-2690">Implementing Regulation (EU) 2024/2690</span> sets out when an incident is significant under NIS2; for other entities, the directive’s general criteria and national guidance apply. The map should quote the exact definition for each regime and add the organization’s own interpretation, such as thresholds of customers affected or hours of disruption, agreed with legal counsel in advance. That interpretation is what responders apply at 3 a.m.

<a id="sec_18_1_3"></a>

### 18.1.3 Clocks and Stages

**Definition.** Notification clocks are the deadlines each regime sets, counted from a defined starting point; stages are the successive reports some regimes require.

**Purpose.** They tell responders what must be sent when.

**What it includes.** For <span data-source="eu-directive-2022-2555">NIS2</span>, an early warning within 24 hours of becoming aware of a significant incident, an incident notification within 72 hours, intermediate reports on request and a final report within one month; for <span data-source="eu-regulation-2016-679">GDPR</span>, notification to the supervisory authority without undue delay and where feasible within 72 hours of becoming aware, with information provided in phases if necessary, and to individuals without undue delay; for the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, an early warning within 24 hours, a notification within 72 hours and a final report; for Form 8-K Item 1.05, four business days after the incident is determined to be material; and the deadlines in contracts and policies.

The main regimes set different clocks and stages, as the table summarizes.

<a id="tbl-18-1"></a>



Table 18.1: Notification clocks and stages by regime

| Regime | First stage | Second stage | Final stage |
|:---|:---|:---|:---|
| NIS2 | Early warning within 24 hours | Incident notification within 72 hours | Final report within one month |
| GDPR, to the authority | Notification without undue delay, where feasible within 72 hours | Further information in phases | Not fixed |
| GDPR, to individuals | Without undue delay, when risk is high | Not applicable | Not applicable |
| Cyber Resilience Act | Early warning within 24 hours | Notification within 72 hours | Final report |
| SEC Form 8-K Item 1.05 | Four business days after materiality is determined | Amendments as facts emerge | Not applicable |



**Why it is needed.** The clocks start at different moments, such as becoming aware or determining materiality, and run in parallel. Without a clear view, deadlines are missed.

“Becoming aware” is a key and often disputed concept. The European Data Protection Board’s guidelines on personal data breach notification describe a controller as aware when it has a reasonable degree of certainty that a security incident has compromised personal data. The organization should record in the case the moment it considers itself aware for each regime and the reasoning, because authorities may ask. The case management system described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> can show each clock and its deadline once that moment is recorded.

<a id="sec_18_1_4"></a>

### 18.1.4 Roles and Decision Rights

**Definition.** Notification roles and decision rights define who assesses whether a notification is required, who drafts it, who approves it and who submits it.

**Purpose.** They ensure that notification decisions are made by the right people with the right information.

**What it includes.** The incident commander, who provides the facts; the data protection officer for <span data-source="eu-regulation-2016-679">GDPR</span>; legal counsel for statutory and contractual duties; the compliance or risk function for <span data-source="eu-directive-2022-2555">NIS2</span> and sector rules; the product security incident response team for the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>; communications for consistency; an executive approver; and named submitters with access to each authority’s portal.

**Why it is needed.** Security teams know the facts but not always the law; legal teams know the law but not always the facts. Notification needs both.

The retailer uses one reporting decision tree, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape), owned jointly by the security operations lead and the data protection officer. The tree routes an incident to the applicable regimes based on a few questions: is personal data involved, is a critical service disrupted, is one of our products affected, is a contract affected. Access to authority portals is tested yearly, because a forgotten password or an expired certificate can block a submission at the worst moment.

<a id="sec_18_1_5"></a>

### 18.1.5 Keeping the Map Current

**Definition.** Keeping the map current is the periodic and event-driven review of the notification map as laws, guidance, the organization and its contracts change.

**Purpose.** It keeps the map accurate when it is needed.

**What it includes.** Annual review by legal and compliance; review on new laws or guidance, such as national <span data-source="eu-directive-2022-2555">NIS2</span> transpositions or implementing acts; review when the organization enters a new country, launches a product or signs a critical contract; and updates to playbooks and templates.

**Why it is needed.** The regulatory landscape is changing quickly, with new reporting obligations taking effect in stages. A map that was accurate last year may be wrong now.

Several regimes have staged application dates; the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s reporting obligations, for example, apply from September 2026, before its other obligations. The map should record the application date for each obligation. New critical contracts should be reviewed for notification clauses before signature, and procurement should send them to the map’s owner.

**Example.** The reference retailer’s notification map lists 11 regimes across its countries of operation, with trigger, threshold, clock, recipient, owner and template for each, and records five regimes as not applicable with the reason. It lives in the control framework repository and is linked from every incident playbook. A quarterly check verifies access to each authority’s portal.

> [!WARNING]
>
> ### Common Pitfall
>
> <span data-source="eu-regulation-2016-679">GDPR</span> is the only clock. The team knows the 72-hour rule for personal data and starts its notification process when personal data is confirmed. Meanwhile, the incident has disrupted a critical service for a day, and the 24-hour NIS2 early warning has passed. Map every regime, start each clock independently and assess them all at the first crisis meeting.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns the notification map.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Joint ownership by security operations and the data protection officer, with legal | Most organizations | Facts and law together; needs clear tie-breaking |
> | Legal or compliance function | Heavily regulated organizations with large compliance teams | Strong legal accuracy; may be distant from incident facts |
> | Security team alone | Small organizations without legal staff | Fast; risk of legal misinterpretation |

<a id="sec-assessing-significance"></a>

## 18.2 Assessing Significance and Materiality

Whether a notification is required usually depends on an assessment: is the incident significant, is the risk to individuals high, is it material to investors? These assessments must be made early, with incomplete facts, and revisited as facts emerge. This section describes <span data-source="eu-directive-2022-2555">NIS2</span> significance, <span data-source="eu-regulation-2016-679">GDPR</span> risk assessment, materiality, product and AI incidents, and deciding with incomplete information. <a href="#fig-18-2">Figure 18.2</a> shows the reporting decision tree: from incident facts to applicable regimes.



<a id="fig-18-2"></a>

![The reporting decision tree: from incident facts to applicable regimes](../../assets/diagrams/rendered/ch18-decision.png)

*Figure 18.2: The reporting decision tree: from incident facts to applicable regimes*



<a id="sec_18_2_1"></a>

### 18.2.1 NIS2 Significance

**Definition.** <span data-source="eu-directive-2022-2555">NIS2</span> significance is the assessment of whether an incident meets the directive’s definition of a significant incident for an essential or important entity.

**Purpose.** It determines whether the NIS2 reporting stages apply.

**What it includes.** Severe operational disruption of the services the entity provides; financial loss for the entity; considerable material or non-material damage to other people or organizations; the implementing regulation’s criteria where the entity falls within its scope; national guidance; and the organization’s documented interpretation.

**Why it is needed.** The early warning deadline of 24 hours leaves little time. A pre-agreed interpretation lets the incident commander and compliance decide quickly.

The retailer’s interpretation, agreed with counsel, treats as significant any incident that stops trading in more than ten stores for more than four hours, stops online orders for more than two hours, stops replenishment from a distribution centre for more than eight hours, causes financial loss above a set amount, or exposes personal data of more than 10,000 people. Incidents at level 1 are almost always significant; incidents at level 2 are assessed at the first meeting. Where in doubt, the retailer sends an early warning, because a warning later found unnecessary costs little.

<a id="sec_18_2_2"></a>

### 18.2.2 GDPR Risk Assessment

**Definition.** <span data-source="eu-regulation-2016-679">GDPR</span> risk assessment is the evaluation of the likelihood and severity of risk to individuals’ rights and freedoms from a personal data breach.

**Purpose.** It determines whether the supervisory authority and the affected individuals must be notified.

**What it includes.** The type and sensitivity of data; the number of individuals; the ease of identifying them; the severity of consequences, such as fraud, discrimination or distress; special characteristics of the individuals, such as children; whether data was encrypted with keys not compromised; and mitigating actions.

**Why it is needed.** Notification to the authority is required unless the breach is unlikely to result in a risk; notification to individuals is required when the risk is high. The assessment must be documented either way.

The European Data Protection Board’s guidelines and examples help structure the assessment. Names and addresses alone carry lower risk than financial or health data, but large volumes and the possibility of targeted phishing raise it. The data protection officer leads the assessment with facts from the incident commander. Where facts are uncertain, such as whether data was exfiltrated or only accessed, the assessment should state the assumption made and be revised as forensics provides answers.

<a id="sec_18_2_3"></a>

### 18.2.3 Materiality

**Definition.** Materiality is the assessment of whether an incident is important enough that a reasonable investor would consider it significant, which triggers disclosure duties for listed companies.

**Purpose.** It determines whether securities disclosure obligations apply.

**What it includes.** Quantitative factors such as financial impact; qualitative factors such as reputational harm, customer and supplier relationships, competitiveness and litigation or regulatory risk; the timing rule of the applicable regime, such as four business days after a materiality determination under Form 8-K Item 1.05; and coordination with investor relations and the board.

**Why it is needed.** Listed companies that fail to disclose material incidents, or disclose misleadingly, face enforcement and litigation.

For organizations listed in the United States, the materiality determination must be made without unreasonable delay after discovery, and the disclosure clock runs from that determination. European listed companies are subject to market abuse rules that require disclosure of inside information. The retailer is not listed in the United States; its investor relations team assesses market disclosure duties under European rules for level 1 incidents.

<a id="sec_18_2_4"></a>

### 18.2.4 Product and AI Incidents

**Definition.** Product and AI incidents are those that trigger reporting under product regulations: the Cyber Resilience Act for products with digital elements and the <span data-source="eu-regulation-2024-1689">AI Act</span> for high-risk AI systems.

**Purpose.** It ensures that incidents affecting the organization’s own products and AI systems are reported to the right bodies.

**What it includes.** For the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, actively exploited vulnerabilities and severe incidents affecting the security of a product with digital elements, reported through the single reporting platform to the CSIRT designated as coordinator and to ENISA, with a stated sequence of early warning, notification and final report, and information to users; for the AI Act, serious incidents involving high-risk AI systems reported to market surveillance authorities within deadlines set in Article 73; and coordination with the product security response.

Product and AI incidents follow their own reporting routes, as the table compares.

<a id="tbl-18-2"></a>



Table 18.2: Reporting routes for product and AI incidents

| Regime | What is reported | Reported to |
|:---|:---|:---|
| Cyber Resilience Act | Actively exploited vulnerabilities and severe incidents affecting a product with digital elements | The coordinating CSIRT and ENISA, through the single reporting platform; information to users |
| AI Act | Serious incidents involving high-risk AI systems | Market surveillance authorities, within the Article 73 deadlines |



**Why it is needed.** These regimes are new and their triggers differ from data and service incidents. Security operations may detect the incident, but product teams own the products.

For the retailer, the product security incident response team described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting) owns Cyber Resilience Act reporting for the smart scales and loyalty app, and security operations hands over any incident that touches them. The retailer’s AI systems, such as the shopping assistant in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, were assessed as not high-risk under the AI Act, which the map records; that assessment is reviewed when systems change.

<a id="sec_18_2_5"></a>

### 18.2.5 Deciding with Incomplete Information

**Definition.** Deciding with incomplete information means making notification decisions within deadlines when the facts of the incident are not yet established.

**Purpose.** It avoids both missed deadlines and unnecessary or wrong notifications.

**What it includes.** Notifying on the basis of what is known and reasonably suspected; using phased notification where the regime allows it; stating uncertainty explicitly; documenting the reasoning and the facts available at the time; and revisiting decisions as facts change.

**Why it is needed.** Deadlines are short and facts take time. Waiting for certainty can miss deadlines; guessing can cause wrong notifications.

<span data-source="eu-regulation-2016-679">GDPR</span> and <span data-source="eu-directive-2022-2555">NIS2</span> both allow information to be provided in stages, and authorities generally prefer a timely notification with acknowledged gaps over a late complete one. A decision not to notify should be documented as carefully as a decision to notify, with the facts and assessment, because authorities may later ask why. The decision log of the crisis team, described in <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a>, and the case record hold this documentation.

**Example.** For the cloud breach described in <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a>, the retailer’s assessment concluded that the incident was not significant under NIS2, because no service was disrupted and the personal data of about 1,300 supplier staff was below the threshold, but that the breach of contact details required notification to the supervisory authority because targeted phishing of supplier staff was a plausible risk. Both conclusions and their reasoning were recorded in the case.

> [!WARNING]
>
> ### Common Pitfall
>
> No notification, no record. The team decides that a breach is unlikely to result in a risk and does not notify, but records nothing. A year later, the authority investigates a related complaint and asks for the assessment; there is none. Document every assessment, including decisions not to notify, with the facts known at the time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle borderline significance under NIS2.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Notify when in doubt | Default for borderline cases | Deadlines met; some unnecessary warnings |
> | Assess fully before notifying | Clear criteria and fast facts | Fewer notifications; risk of missing the 24-hour window |
> | Notify only clear cases | Never as a policy | Least effort; regulatory risk |

<a id="sec-notification-records"></a>

## 18.3 Evidence and Records

Notifications are statements of fact to authorities, and they must be accurate, consistent and supported. Records of incidents, assessments and notifications are themselves legal obligations. This section describes the fact sheet of record, the content of notifications, the incident register, consistency across notifications, and retention.

<a id="sec_18_3_1"></a>

### 18.3.1 The Fact Sheet of Record

**Definition.** The fact sheet of record is a single, versioned document in the case that states the current established facts of an incident, from which all notifications and communications are drafted.

**Purpose.** It ensures that every notification uses the same facts and figures.

**What it includes.** What happened; when it started, was detected and was contained; systems and services affected; data and individuals affected, with counts and how they were derived; cause, as far as known; actions taken; known unknowns; and the version, time and author of each update.

**Why it is needed.** Different teams drafting different notifications from different sources produce inconsistent figures, which authorities notice.

The incident commander and the forensic lead own the fact sheet; the data protection officer, legal counsel and communications draft from it. Each figure should state how it was derived, such as “unique customer records after removal of duplicates”, so that everyone uses the same count. When the facts change, the fact sheet is updated and the change is noted, which supports updated notifications. The worked example in this chapter shows why this matters.

<a id="sec_18_3_2"></a>

### 18.3.2 Content of Notifications

**Definition.** The content of notifications is the information each regime requires in each stage of reporting.

**Purpose.** Preparing it in templates speeds notification and ensures completeness.

**What it includes.** For <span data-source="eu-directive-2022-2555">NIS2</span>, in the early warning, whether the incident is suspected to be caused by unlawful or malicious acts and whether it could have a cross-border impact; in the notification, an initial assessment including severity, impact and indicators of compromise; in the final report, a detailed description, the threat type or root cause, mitigation measures and cross-border impact. For <span data-source="eu-regulation-2016-679">GDPR</span>, the nature of the breach, categories and approximate numbers of individuals and records, contact details of the data protection officer, likely consequences and measures taken or proposed.

**Why it is needed.** Missing required content leads to follow-up requests and may be treated as incomplete notification.

Templates should follow each authority’s forms, which national authorities publish and often provide through online portals. The retailer keeps a template per regime and stage, pre-filled with standing information such as contacts and entity details, so that responders fill in only the incident facts from the fact sheet.

<a id="sec_18_3_3"></a>

### 18.3.3 The Incident Register

**Definition.** The incident register is the record of all incidents, including personal data breaches, whether or not they were notified.

**Purpose.** It fulfils record-keeping obligations and supports oversight, trend analysis and audits.

**What it includes.** For <span data-source="eu-regulation-2016-679">GDPR</span>, under Article 33(5), documentation of every personal data breach, its facts, effects and remedial action; for <span data-source="eu-directive-2022-2555">NIS2</span> and other regimes, records of significant incidents and notifications; links to cases, assessments and notifications; and outcomes.

**Why it is needed.** Authorities can request the register to verify compliance, and it shows patterns that individual cases do not.

The case management system can serve as the register if it captures the required fields and can produce reports. The data protection officer reviews the personal data breach entries regularly. The register also feeds the measurements described in <a href="ch22-measuring-detection-response.md#sec-measuring-detection-response">Chapter 22</a>, such as the number of notifiable incidents per quarter and the time from awareness to notification.

<a id="sec_18_3_4"></a>

### 18.3.4 Consistency Across Notifications

**Definition.** Consistency across notifications means that statements to authorities, customers, partners, insurers and the public agree with each other and with the facts.

**Purpose.** It preserves credibility and avoids the appearance of concealment.

**What it includes.** Drafting from the fact sheet; review of each notification against the others; explanation when figures change between stages; coordination with public statements, as <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> described; and a record of what was sent to whom and when.

**Why it is needed.** Authorities share information with each other and read the press. Inconsistencies raise questions and can harm the organization’s standing.

When facts change, all recipients who received the earlier figure should receive the update, with an explanation. A simple notification log in the case — recipient, regime, stage, time, version of the fact sheet used — makes it easy to see who needs an update.

<a id="sec_18_3_5"></a>

### 18.3.5 Retention

**Definition.** Retention of notification records is how long incident records, assessments, notifications and evidence are kept.

**Purpose.** It ensures records are available for authorities, audits and litigation, and deleted when no longer needed.

**What it includes.** Retention periods set by legal counsel for each record type; legal holds when litigation or investigation is possible; links to evidence retention, described in <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a>; and deletion when retention ends.

**Why it is needed.** Authorities may investigate years after an incident; litigation may follow even later. Records deleted too early cannot be produced.

The retailer keeps incident records and notifications for the period legal counsel sets based on limitation periods, which is longer than the retention of routine operational logs. The immutable evidence store described in the *Security Architecture Handbook* holds the final versions of notifications and assessments.

**Example.** The reference retailer’s case management system holds a fact sheet template, a notification log and the register fields required by <span data-source="eu-regulation-2016-679">GDPR</span> and <span data-source="eu-directive-2022-2555">NIS2</span>. After the failure scenario in this chapter, every notification template requires the fact sheet version number it was drafted from, and the case shows a warning if a notification cites an older version than the current one.

> [!WARNING]
>
> ### Common Pitfall
>
> Two teams, two numbers. Legal drafts the regulator notification from the forensic interim report, while the data protection officer uses a count from the customer database. The figures differ by thousands, and the authority asks which is right. Draft every notification from one versioned fact sheet that states how each figure was derived.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where notification records are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the case management system with register fields | Case system can hold the required fields | One source; ties notifications to facts and evidence |
> | Separate privacy and compliance tool | Organization already runs one for other obligations | Specialized features; risk of drift from case facts |
> | Documents and spreadsheets | Very small organizations | Cheap; hard to keep consistent and auditable |

<a id="sec-cross-border"></a>

## 18.4 Cross-Border Incidents

Many organizations operate in several countries, and incidents affect people and services across borders. Determining which authorities are responsible, coordinating notifications in different languages and handling regimes outside the EU add complexity. This section describes the <span data-source="eu-regulation-2016-679">GDPR</span> one-stop-shop, <span data-source="eu-directive-2022-2555">NIS2</span> jurisdiction, regimes outside the EU, language and coordination, and groups and subsidiaries. <a href="#fig-18-3">Figure 18.3</a> shows cross-border notification: lead authority, national authorities and affected countries.



<a id="fig-18-3"></a>

![Cross-border notification: lead authority, national authorities and affected countries](../../assets/diagrams/rendered/ch18-crossborder.png)

*Figure 18.3: Cross-border notification: lead authority, national authorities and affected countries*



<a id="sec_18_4_1"></a>

### 18.4.1 The GDPR One-Stop-Shop

**Definition.** The <span data-source="eu-regulation-2016-679">GDPR</span> one-stop-shop is the mechanism by which a controller with establishments in several member states deals with a lead supervisory authority for cross-border processing.

**Purpose.** It simplifies notification for cross-border breaches.

**What it includes.** Identification of the main establishment and the lead supervisory authority under Article 56; notification of cross-border breaches to the lead authority; awareness that local breaches may be handled by local authorities; and cooperation between authorities.

**Why it is needed.** Notifying every authority in every country is slow and inconsistent; notifying the wrong one may not satisfy the obligation.

The lead authority should be determined in advance and recorded in the map. For breaches affecting individuals in several member states, the controller notifies the lead authority, which coordinates with the others concerned. Where a breach affects only individuals in one member state, through an establishment there, the local authority may be the right recipient. Legal counsel confirms the route for each case.

<a id="sec_18_4_2"></a>

### 18.4.2 NIS2 Jurisdiction

**Definition.** <span data-source="eu-directive-2022-2555">NIS2</span> jurisdiction is the rule that determines which member state’s authority and CSIRT an entity reports to.

**Purpose.** It tells the organization where to send NIS2 notifications.

**What it includes.** The general rule that entities fall under the jurisdiction of the member state where they are established; special rules for certain digital entities based on their main establishment; national transposition details; possible single entry points; and the CSIRT’s role in informing other affected member states.

**Why it is needed.** An organization with subsidiaries in several member states may have NIS2 obligations in each, with different national rules.

Because NIS2 is a directive, national laws differ in details such as forms, portals and additional requirements. The map should record each country’s transposition and the authority to notify. When an incident affects services in several member states, the CSIRT notified informs the others concerned, but the organization may also have direct obligations in each country where an affected entity is established.

<a id="sec_18_4_3"></a>

### 18.4.3 Regimes Outside the European Union

**Definition.** Regimes outside the EU are the notification laws of other countries where the organization operates, has customers or is listed.

**Purpose.** Including them ensures that incidents affecting people or operations outside the EU are handled correctly.

**What it includes.** The United Kingdom’s data protection law and network and information systems regulations; United States state breach notification laws and federal rules; securities disclosure rules; and laws of other countries where customers are located.

**Why it is needed.** Online retailers often have customers in many countries, and their data protection laws may apply even without a local establishment.

The map should list regimes for countries where the organization has establishments or significant numbers of customers, with thresholds and deadlines. For countries with only a few customers, legal counsel may decide on a case-by-case basis. The retailer ships to a small number of customers outside the EU; the map lists the two largest such markets and leaves others to counsel’s assessment.

<a id="sec_18_4_4"></a>

### 18.4.4 Language and Coordination

**Definition.** Language and coordination in cross-border incidents are the management of notifications and communications in several languages and to several authorities at once.

**Purpose.** It ensures that notifications are accurate in every language and consistent across countries.

**What it includes.** Templates in each required language; translators or local counsel available at short notice; review of translations against the fact sheet; a coordinator for cross-border notifications; and timing alignment across countries.

**Why it is needed.** Translation errors can change meaning, and different countries receiving different messages at different times undermines consistency.

Templates translated in advance save hours. Local counsel or country managers review translations of incident-specific facts. Customer notifications in each language should be sent at the same time to avoid customers in one country learning from customers in another.

<a id="sec_18_4_5"></a>

### 18.4.5 Groups and Subsidiaries

**Definition.** Groups and subsidiaries are corporate structures in which several legal entities share systems and security operations but have separate legal obligations.

**Purpose.** Clarity on which entity is affected and responsible ensures the right entity notifies.

**What it includes.** Mapping of legal entities to systems and data; identification of the controller for each data set; <span data-source="eu-directive-2022-2555">NIS2</span> status of each entity; agreements on who notifies on behalf of whom; and processor relationships within the group.

**Why it is needed.** A shared security team may detect an incident affecting several group entities, each with its own obligations.

The retailer’s acquired chain remained a separate legal entity for its first year, with its own controller responsibilities for customer data of its stores. The notification map recorded this, and the group’s security team acted as processor for the acquired entity’s incident response under an intra-group agreement until the legal merger.

**Example.** The reference retailer’s map records its lead supervisory authority under the one-stop-shop, the competent authority and CSIRT under NIS2 in its home country, and the national authorities in its two other countries of operation. Customer notification templates exist in the three languages of its markets, reviewed yearly by local counsel.

> [!WARNING]
>
> ### Common Pitfall
>
> Notifying every authority separately. Unsure of the rules, the organization notifies the supervisory authority in every country where it has customers, with slightly different texts. Authorities coordinate and find inconsistencies, and the lead authority is notified last. Determine the lead authority and NIS2 jurisdictions in advance and route notifications through the map.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to coordinate cross-border notifications.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central coordinator with local counsel review | Several countries with regular incidents | Consistent and accurate; needs local relationships |
> | Each country notifies independently | Highly decentralized group with separate operations | Local accuracy; inconsistency risk |
> | Central team only, no local review | Few countries with similar laws and languages | Fast; translation and local law errors |

<a id="sec-notifying-customers"></a>

## 18.5 Notifying Customers and Partners

When an incident affects customers or partners, notifying them is often a legal duty and always a matter of trust. Notifications must be timely, specific and useful. This section describes when individual notification is required, the content of notifications, channels and timing, notifications to and from partners, and support for affected people. <a href="#fig-18-4">Figure 18.4</a> illustrates deciding on and delivering customer notifications.



<a id="fig-18-4"></a>

![Deciding on and delivering customer notifications](../../assets/diagrams/rendered/ch18-customer-notice.png)

*Figure 18.4: Deciding on and delivering customer notifications*



<a id="sec_18_5_1"></a>

### 18.5.1 When Individual Notification Is Required

**Definition.** Individual notification is the communication of a personal data breach to the people affected, required under <span data-source="eu-regulation-2016-679">GDPR</span> Article 34 when the breach is likely to result in a high risk to them.

**Purpose.** It lets people take steps to protect themselves.

**What it includes.** The high-risk assessment described in <a href="#sec-assessing-significance">Section 18.2</a>; exceptions where data was protected by encryption with uncompromised keys, where measures taken mean the high risk is no longer likely, or where individual communication would involve disproportionate effort and a public communication is used instead; and the possibility that the supervisory authority requires notification.

**Why it is needed.** People whose data was stolen face phishing, fraud and distress. Telling them helps them protect themselves, and failing to do so when required is a serious breach.

Even where the legal threshold is not clearly met, many organizations notify affected people as good practice, as the retailer did in the compromised dependency incident in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>. The decision balances the benefit to individuals against the risk of causing unnecessary concern, and the data protection officer makes it with legal counsel.

<a id="sec_18_5_2"></a>

### 18.5.2 Content of Customer Notifications

**Definition.** The content of customer notifications is the information given to affected people about the breach and what they should do.

**Purpose.** It informs and helps people, in language they can understand.

**What it includes.** Under <span data-source="eu-regulation-2016-679">GDPR</span>, a description in clear and plain language of the nature of the breach, the contact details of the data protection officer, the likely consequences and the measures taken or proposed; practical advice, such as vigilance against phishing that uses the stolen data; how to get more information; and an apology.

**Why it is needed.** Vague or legalistic notifications confuse and anger people, generate calls and complaints, and fail to help.

Notifications should say specifically which data was involved for the recipient, such as “your name and delivery address”, rather than listing every possible field. Advice should be concrete: what a phishing message using this data might look like and how the organization will and will not contact them. The communications team and the data protection officer draft notifications together, from the fact sheet.

<a id="sec_18_5_3"></a>

### 18.5.3 Channels and Timing

**Definition.** Channels and timing are the means and the moment by which notifications reach affected people.

**Purpose.** They ensure notifications are received, trusted and timely.

**What it includes.** Email, letters, in-app messages and account notices; public notices where individual contact is not possible; coordination with customer service capacity; avoidance of formats that look like phishing; and sending without undue delay once the content is ready.

**Why it is needed.** A notification that looks like phishing, arrives without customer service ready, or comes weeks late fails its purpose.

Notifications sent after a breach are themselves a phishing risk: adversaries may send fake notifications. Messages should avoid links that ask for credentials and should point people to the organization’s website or app, where the same information is available. Customer service should be briefed and staffed before notifications go out. Letters are needed for people without email addresses on file.

<a id="sec_18_5_4"></a>

### 18.5.4 Notifications to and from Partners

**Definition.** Partner notifications are the communications with suppliers, customers, processors and controllers that contracts or law require when an incident affects them.

**Purpose.** They fulfil contractual and legal duties and allow partners to protect themselves.

**What it includes.** Notifications by processors to controllers without undue delay under <span data-source="eu-regulation-2016-679">GDPR</span> Article 33(2); contractual notification duties to business customers and partners; notifications received from suppliers and service providers, handled as described in <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a>; and coordination of messages to shared customers.

**Why it is needed.** Partners whose data or services are affected need to fulfil their own obligations, which depend on timely information from the organization.

Contractual deadlines are sometimes shorter than statutory ones, such as 24 or 48 hours. The notification map records them for critical partners. When the organization acts as processor, as with services it provides to franchisees or partners, its notification to the controller starts the controller’s own 72-hour clock, so speed matters.

<a id="sec_18_5_5"></a>

### 18.5.5 Support for Affected People

**Definition.** Support for affected people is the help offered to individuals after a breach, beyond the notification itself.

**Purpose.** It reduces harm and demonstrates responsibility.

**What it includes.** A dedicated information page and frequently asked questions; customer service scripts and extra capacity; password resets or account protections where relevant; monitoring for misuse of the data, such as phishing campaigns using it; and, where financial data was exposed, support such as card reissue through banks.

**Why it is needed.** Affected people who receive help are less likely to suffer harm, complain or leave.

The detection team can contribute directly: phishing campaigns that use stolen customer data can be watched for through brand monitoring and customer reports, and takedowns requested. For the retailer, the loyalty account protections described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a> — risky sign-in detection and step-up for redemptions — protect customers whose details were exposed.

**Example.** The reference retailer’s customer notification templates use plain language reviewed by a readability check, name only the data involved for each recipient, contain no links that ask for credentials, and point to an information page in the app and on the website. Customer service receives the scripts and the volume forecast at least four hours before any mass notification.

> [!WARNING]
>
> ### Common Pitfall
>
> The notification that looks like phishing. A breach notification email contains a link asking customers to sign in and “verify their account”. Customers suspect phishing and ignore it, while real phishing messages copying its style follow. Send notifications without credential-asking links, point to the website and app, and warn customers about fake notifications.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose whether to notify individuals when the high-risk threshold is uncertain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Notify as a precaution | Plausible risk such as targeted phishing | Individuals can protect themselves; some concern and calls |
> | Notify only when high risk is clear | Low-sensitivity data with strong mitigation | Fewer notifications; risk of criticism if harm follows |
> | Public notice instead of individual messages | Contact details unavailable or disproportionate effort | Reaches people; less personal and less specific |

<a id="sec-notification-worked-example"></a>

## 18.6 Worked Example — One Incident, Five Notification Clocks

**Context and constraints.** The distribution centre incident described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> began with a credential access alert at 23:40 and was raised to level 1 at 03:10, when scoping showed that 1.2 GB of shipping manifests had been sent to a hosting provider and that the manifests contained customers’ names and delivery addresses. Shipping had moved to a backup route, so replenishment and home delivery had been disrupted for several hours. The incident commander recorded 03:10 as the moment of awareness for both <span data-source="eu-directive-2022-2555">NIS2</span> and <span data-source="eu-regulation-2016-679">GDPR</span>. Five clocks applied: the NIS2 early warning within 24 hours, the NIS2 incident notification within 72 hours and final report within one month, the GDPR notification to the supervisory authority within 72 hours, notification of affected customers without undue delay, and notification to the cyber insurer within 48 hours under the policy.

**Alternatives considered.** At the first crisis meeting, at 05:00, the team considered how to sequence the notifications.

<a id="tbl-18-3"></a>



Table 18.3: Options considered for sequencing the notifications

| Option | Approach | Main drawback |
|:---|:---|:---|
| Wait for full forensic results | Notify everyone once the customer count is final | Early warning deadline would be missed |
| Notify each regime as its clock requires, from one fact sheet | Early warning first, phased GDPR notification, customers when count is reliable | Several updates as facts change |
| Notify everything at once on day one | Send all notifications with preliminary facts | Customer notices with uncertain scope; possible corrections |



**Outcome.** The team chose to notify each regime as its clock required, from a single fact sheet. The insurer was notified at 04:30. The NIS2 early warning went to the national CSIRT at 14:00 on day one, stating suspected malicious cause and no known cross-border impact. The GDPR notification to the lead supervisory authority was sent on day three at 11:00, stating about 85,000 affected customers, of whom about 9,000 lived in a neighbouring member state, and indicating that information would be completed in phases. The NIS2 incident notification followed on day three at 16:00 with an initial assessment and indicators of compromise. Customers were notified on day seven, by email and, for about 12,000 without an email address, by letter. The NIS2 final report was submitted on day 29. <a href="#fig-18-5">Figure 18.5</a> shows five notification clocks running from the moment of awareness.



<a id="fig-18-5"></a>

![Five notification clocks running from the moment of awareness](../../assets/diagrams/rendered/ch18-clocks.png)

*Figure 18.5: Five notification clocks running from the moment of awareness*



**Costs and measures.** Notification work took about 25 person-days across legal counsel, the data protection officer, communications, compliance and customer service, plus printing and postage for the letters. All statutory deadlines were met with time to spare. Customer service handled about 6,000 calls in the week after notification, within the capacity planned. The supervisory authority asked two follow-up questions and closed its file after four months without further action.

**Failure scenario.** The GDPR notification stated about 85,000 customers, a figure of unique customers after removing duplicates across manifests. The NIS2 incident notification, drafted five hours later by the compliance team from the forensic interim report, stated about 92,000 “records affected”, without saying that this counted duplicate entries. The CSIRT and the supervisory authority, which coordinate under national law, noticed the difference and asked which was correct, and the retailer had to send a clarification to both. The fact sheet of record was introduced as a required artefact for every level 1 and level 2 incident, with each figure’s derivation stated, and every notification now cites the fact sheet version it was drafted from.

> [!NOTE]
>
> ### Review Checklist — Regulatory Notification and Reporting
>
> - □ A notification map lists every regime, trigger, threshold, clock, recipient, owner and template, including contracts and insurance.
> - □ Regimes that do not apply are recorded with the reason.
> - □ The organization’s interpretation of NIS2 significance and GDPR risk is agreed with counsel in advance.
> - □ One reporting decision tree, jointly owned by security operations and the data protection officer, routes incidents to regimes.
> - □ The moment of awareness for each regime is recorded in the case with its reasoning.
> - □ Every notification is drafted from a single, versioned fact sheet of record.
> - □ Decisions not to notify are documented with the facts known at the time.
> - □ The lead supervisory authority, NIS2 jurisdictions and authority portals are known and access is tested.
> - □ Customer notifications are specific, in plain language, without credential-asking links and in every needed language.
> - □ Customer service is briefed and staffed before mass notifications are sent.

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- A notification map inventories every statutory, regulatory, contractual and insurance obligation to report an incident.
- Whether notification is required usually depends on an assessment of significance, risk to individuals or materiality.
- Notifications are statements of fact to authorities, so records must be accurate, consistent and supported.
- Cross-border incidents need coordination of responsible authorities, deadlines and content.
- Notifying affected customers and partners is often a legal duty and always a matter of trust.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Who should own the notification map (<a href="#sec-notification-map">Section 18.1</a>)?
2.  How should borderline significance under <span data-source="eu-directive-2022-2555">NIS2</span> be handled (<a href="#sec-assessing-significance">Section 18.2</a>)?
3.  Where should notification records be kept (<a href="#sec-notification-records">Section 18.3</a>)?
4.  How should cross-border notifications be coordinated (<a href="#sec-cross-border">Section 18.4</a>)?
5.  In the incident with five notification clocks, why did two notifications give different figures, and what does it teach about consistent records (<a href="#sec-notification-worked-example">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- Commission Implementing Regulation (EU) 2024/2690 laying down rules for the application of Directive (EU) 2022/2555, 2024.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- European Data Protection Board. *Guidelines 9/2022 on personal data breach notification under GDPR*. Version 2.0, 2023.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA).
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- U.S. Securities and Exchange Commission. *Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure*. Final rule, 2023 (Form 8-K Item 1.05).
- European Union Agency for Cybersecurity (ENISA). *NIS2 Technical Implementation Guidance*. ENISA,
  2025. 

<!-- /library -->

- Section 18.3 in the data trilogy: *Data Governance Handbook*, [Section 21.4, Breach Readiness and Notification](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch21-data-risk-and-compliance-assurance.md#sec-breach-readiness).

---

← [17. Crisis Management and Communication](ch17-crisis-management-communication.md) · [Contents](../../README.md) · [19. Post-Incident Learning](ch19-post-incident-learning.md) →
