← [Appendix D — Readiness and Post-Incident Checklists](appendix-d-readiness-and-post-incident-checklists.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Regulatory Notification Matrix

This appendix gathers the notification obligations that the book discusses into one matrix: what triggers each obligation, when the clock starts, the deadlines, the recipient and the content expected (<a href="#sec_e_1">E.1</a> to <a href="#sec_e_3">E.3</a>). <a href="#sec_e_4">E.4</a> shows how the reference retailer records the regimes that apply to it and those that do not, and E.5 lists the facts that most notifications ask for, which the fact sheet of record should hold from the first hour (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-records">Section 18.3</a>).

**A reference, not legal advice.** The matrix summarizes the main European and selected other regimes as they stood in December 2026, when this edition was written. Each regime has implementing acts, national transpositions, guidance from authorities and sector rules that change thresholds and procedures; Member States transpose <span data-source="eu-directive-2022-2555">NIS2</span> differently, and national data protection authorities publish their own forms. Each organization maintains its own notification map, owned jointly by security operations and the data protection officer with legal counsel, verified against the current texts and its own contracts, and reviewed at least yearly (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">Section 18.1</a>). Where a regime is uncertain, the book’s default applies: notify when in doubt, early, and correct later (<a href="../chapters/ch18-regulatory-notification.md#sec-assessing-significance">Section 18.2</a>).

<a id="sec_e_1"></a>

## E.1 European Union Regimes

<a id="tbl-e-1"></a>



Table E.1: Notification obligations under European Union law

| Regime | Trigger | Clock starts | Deadlines | Recipient |
|:---|:---|:---|:---|:---|
| <span data-source="eu-directive-2022-2555">NIS2 Directive</span>, Article 23 | Significant incident affecting the provision of services of an essential or important entity | Becoming aware of the significant incident | Early warning within 24 hours; incident notification within 72 hours; intermediate reports on request; final report within one month of the notification | National CSIRT or competent authority; recipients of services where the incident is likely to affect them |
| <span data-source="eu-regulation-2016-679">GDPR</span>, Article 33 | Personal data breach, unless unlikely to result in a risk to individuals | Controller becoming aware of the breach | Without undue delay and, where feasible, within 72 hours; information may be provided in phases | Lead or competent supervisory authority |
| GDPR, Article 34 | Personal data breach likely to result in a high risk to individuals | Assessment of high risk | Without undue delay | Affected individuals |
| GDPR, Article 33(2) | Personal data breach at a processor | Processor becoming aware | Without undue delay | The controller |
| <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, Article 14 | Actively exploited vulnerability in a product with digital elements | Manufacturer becoming aware | Early warning within 24 hours; vulnerability notification within 72 hours; final report within 14 days after a corrective measure is available | CSIRT designated as coordinator and ENISA, through the single reporting platform |
| Cyber Resilience Act, Article 14 | Severe incident having an impact on the security of a product with digital elements | Manufacturer becoming aware | Early warning within 24 hours; incident notification within 72 hours; final report within one month | CSIRT designated as coordinator and ENISA; impacted users without undue delay |
| <span data-source="eu-regulation-2022-2554">DORA</span>, Article 19 | Major ICT-related incident at a financial entity | Classification as major, and awareness | Initial notification, intermediate and final reports, with deadlines set in the implementing standards | Competent financial authority |
| <span data-source="eu-regulation-2024-1689">AI Act</span>, Article 73 | Serious incident involving a high-risk AI system | Provider establishing a causal link, or its reasonable likelihood | Immediately and no later than 15 days; shorter limits for widespread infringements, critical infrastructure and deaths | Market surveillance authority of the Member State where it occurred |



**Reading the table.** The NIS2 implementing regulation (EU) 2024/2690 sets the criteria for significant incidents for digital infrastructure and digital service providers; other entities, including retailers, apply the criteria of their national transposition and the guidance of their authority, which is why the reference retailer records its own interpretation of significance (<a href="../chapters/ch18-regulatory-notification.md#sec-assessing-significance">Section 18.2</a>). The Cyber Resilience Act reporting obligations apply from 11 September 2026. DORA and the AI Act serious incident rules are listed because organizations near their scope must assess them; the reference retailer is not a financial entity and assessed its AI systems as not high-risk (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">Section 18.1</a>).

<a id="sec_e_2"></a>

## E.2 Contractual and Sector Obligations

<a id="tbl-e-2"></a>



Table E.2: Contractual and sector obligations

| Obligation | Trigger | Deadline | Recipient | Section |
|:---|:---|:---|:---|:---|
| Payment card acquirer agreement and card brand rules | Suspected or confirmed compromise of cardholder data, or a common point of purchase notice | Set by the acquirer agreement and brand rules; the reference retailer’s acquirer requires notice within 24 hours of suspicion | Acquirer; card brands through the acquirer; PFI engaged as required | <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-card-data">16.3</a> |
| Cyber insurance policy | Incident that may lead to a claim | As set in the policy, often as soon as practicable; panel providers may be required | Insurer’s incident line | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Customer and supplier contracts | Incident affecting the counterparty’s data or service | As set in each contract | Contract contact | <a href="../chapters/ch18-regulatory-notification.md#sec-notifying-customers">18.5</a> |
| Cloud and SaaS provider terms | Compromise of the account or abuse of the service | As set in the provider’s terms | Provider’s security contact | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-response-permissions">9.5</a> |
| Processor agreements, as controller | Breach at a processor handling the organization’s data | Processor notifies without undue delay, often with a contractual limit | Data protection officer | <a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">18.1</a> |



<a id="sec_e_3"></a>

## E.3 Selected Non-European Regimes

The book does not cover non-European regimes in depth. Two are listed because they are frequently cited and because organizations with listed parents or US operations meet them.

<a id="tbl-e-3"></a>



Table E.3: Selected non-European regimes

| Regime | Trigger | Deadline | Recipient | Note |
|:---|:---|:---|:---|:---|
| US SEC Form 8-K Item 1.05 | Cybersecurity incident determined to be material by a registrant | Four business days after the materiality determination | Public filing | Not applicable to the reference retailer |
| US state breach notification laws | Breach of defined personal information of state residents | Varies by state | Residents; some states’ attorneys general | Assess with counsel for any US customers |



<a id="sec_e_4"></a>

## E.4 The Reference Retailer’s Notification Map

The retailer’s map lists 11 regimes across its countries of operation and records five as not applicable with the reason (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">Section 18.1</a>). The extract below shows the structure.

<a id="tbl-e-4"></a>



Table E.4: Extract of the reference retailer’s notification map

| Regime | Applies | Threshold or interpretation | Owner | Template |
|:---|:---|:---|:---|:---|
| <span data-source="eu-directive-2022-2555">NIS2</span> (three national transpositions) | Yes, important entity | More than ten stores down for more than four hours; online orders stopped for more than two hours; distribution centre replenishment stopped for more than eight hours; a financial threshold; more than 10,000 people affected | Security operations, with legal | Early warning, notification, final report |
| <span data-source="eu-regulation-2016-679">GDPR</span> | Yes, controller | Any breach not unlikely to result in risk; high risk assessed by the data protection officer | Data protection officer | Authority notification; customer letter |
| <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> | Yes, manufacturer of scales and loyalty app | Actively exploited vulnerability or severe incident in a product | Product security incident response team | Early warning, notification, final report |
| <span data-source="pci-dss-4-0-1">PCI DSS</span> and acquirer agreement | Yes, merchant | Suspected compromise of cardholder data | Payments owner | Acquirer notice |
| Cyber insurance | Yes | Any L1 or L2 incident | Incident commander | Insurer notice |
| <span data-source="eu-regulation-2022-2554">DORA</span> | No | Not a financial entity | — | — |
| <span data-source="eu-regulation-2024-1689">AI Act</span> serious incidents | No, at present | AI systems assessed as not high-risk; reassessed on change | AI product owner | — |
| SEC Form 8-K | No | Not listed in the United States | — | — |



**Acquired entities.** During the first year after the acquisition, the acquired chain was a separate legal entity with its own notification obligations, for which the group acted as processor; the map recorded both roles until the legal merger (<a href="../chapters/ch18-regulatory-notification.md#sec-cross-border">Section 18.4</a>).

<a id="sec_e_5"></a>

## E.5 Facts Most Notifications Ask For

<a id="tbl-e-5"></a>



Table E.5: Facts commonly required, to be held in the fact sheet of record

| Fact | <span data-source="eu-directive-2022-2555">NIS2</span> | <span data-source="eu-regulation-2016-679">GDPR</span> | CRA | Acquirer |
|:---|:---|:---|:---|:---|
| Time of awareness and of the incident, if known | Yes | Yes | Yes | Yes |
| Nature of the incident and suspected cause, including whether unlawful or malicious | Yes | Yes | Yes | Yes |
| Services, products or systems affected, and cross-border impact | Yes | — | Yes | — |
| Categories and approximate number of people and records concerned | If relevant | Yes | — | Card count |
| Likely consequences and severity | Yes | Yes | Yes | — |
| Measures taken and proposed, including mitigation for those affected | Yes | Yes | Yes | Yes |
| Indicators of compromise, where available | Yes | — | Yes | — |
| Contact point | Yes | Yes | Yes | Yes |



People and records are not the same count: the retailer’s NIS2 notification once reported about 92,000 records while the GDPR notification reported 85,000 people, and the authority asked for a clarification (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-worked-example">Section 18.6</a>). The fact sheet of record keeps both, labelled.

---

← [Appendix D — Readiness and Post-Incident Checklists](appendix-d-readiness-and-post-incident-checklists.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
