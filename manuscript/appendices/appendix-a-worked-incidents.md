← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Playbook and Runbook Templates](appendix-b-playbook-and-runbook-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Incidents on the Reference Scenario

The chapters develop the reference retailer’s detection and response capability one practice at a time, in the examples of each section and the worked example at the end of each chapter. This appendix assembles those steps into incidents that cross chapters. A.1 describes the reference organization and its security operations. A.2 summarizes the 23 worked examples. A.3 to <a href="#sec_a_8">A.8</a> follow six incidents through several chapters, each with its timeline, the decisions taken, what went wrong and the lessons that changed the capability: data theft from a distribution centre, a cloud credential breach, the destruction of click and collect, a compromised storefront dependency, a ransomware crisis in the remaining data centre and a deepfake call to the finance team. <a href="#sec_a_9">A.9</a> lists the canonical facts of the scenario, which every chapter keeps consistent.

The incidents are fictitious and composite. They are built from patterns that public incident reports, regulators and response providers describe repeatedly, and they are told with their failures because the failures are where most of the learning sits. Numbers are internally consistent within the book, not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the architecture trilogy. It sells through about 180 own stores, a web shop and a mobile app with about 7.2 million customer accounts (4.6 million loyalty members), and it replenishes the stores from distribution centres. Card data is encrypted at the terminal in its own stores and tokenized at the payment provider. During the period the book describes, it acquires a regional competitor with 40 stores, which move to its store template in waves.

**Obligations.** The retailer is an important entity under <span data-source="eu-directive-2022-2555">NIS2</span>, as provider of an online marketplace, a controller of customer and employee personal data under the <span data-source="eu-regulation-2016-679">GDPR</span>, a merchant under <span data-source="pci-dss-4-0-1">PCI DSS</span> and a manufacturer of products with digital elements under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, through its own-brand smart kitchen scales and its loyalty app. It is not a financial entity under <span data-source="eu-regulation-2022-2554">DORA</span> and is not listed in the United States (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-map">Section 18.1</a>).

**Technology.** Most workloads run in a primary cloud of 42 accounts with organization-level logging; an analytics platform runs on a second provider. One on-premises data centre remains, hosting the warehouse management system for part of the estate. The workforce uses a collaboration suite with a central identity provider; customers sign in through a separate customer identity platform, with passkeys adopted by about a third of accounts.

**Security operations at the start.** Nine analysts work business hours; a managed security service provider (MSSP) covers nights by email. The SIEM ingests about 600 GB a day, 92 percent of 4,200 daily alerts are false positives, only 54 percent of the log sources of the 19 crown jewels are parsed, and nine of 30 emulated techniques raise an alert. The incident response plan has never been exercised and the median time to contain is four days; six of eight significant incidents in the previous year were reported from outside (<a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">Section 1.6</a>).

**Security operations at the end.** After two years the function has 14 staff in three teams — detection and response operations, detection engineering and the telemetry platform — with a managed detection and response (MDR) provider at night under pre-authorized containment actions, six incident commanders on a shared rota with site reliability engineering, an incident response retainer of 200 pre-paid hours and an annual cost of about 3.2 million euros all in (Sections <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a>, <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-worked-example">4.6</a> and <a href="../chapters/ch22-measuring-detection-response.md#sec-cost-value">22.4</a>).

<a id="sec_a_2"></a>

## A.2 Summary of the Worked Examples

<a id="tbl-a-1"></a>



Table A.1: Worked examples by chapter

| Chapter | Worked example | Main decision | What went wrong |
|:---|:---|:---|:---|
| <a href="../chapters/ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a> | Detection and response baseline | Measure coverage and outcomes before buying tools | POS logs dropped by a parsing error; “collected” redefined as parsed, searchable and validated |
| <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> | Choosing a hybrid SOC | In-house day team, MDR at night with pre-authorized actions | Supplier gateway escalation sent to an old mailbox; paging and monthly test |
| <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">3</a> | Acting on a POS malware campaign report | Turn the report into a hunt and four detections | An automatic block of a shared CDN address broke loyalty app images |
| <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-readiness">4</a> | Writing the incident response plan | Two-page policy, 14-page plan, role cards | Out-of-band tenant signed in through the corporate identity provider |
| <a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> | Halving ingest cost without losing coverage | SIEM for 90 days, data lake for 13 months | Moving DNS logs to the lake broke a beaconing detection for three weeks |
| <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">6</a> | A detection backlog driven by threat profile | Retire 380 rules, build to the threat profile | A broad directory exclusion hid the red team for two days |
| <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a> | Detecting memory scraping on tills | Certified light sensor and allow-listing on legacy tills | A vendor update put 61 tills into reduced mode for nine days |
| <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a> | AiTM phishing of store managers | Revoke sessions automatically, call back on bank changes | A mobile email refresh token kept access for six hours |
| <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> | A leaked access key in a public repository | Deny and delete the key through a paged owner | Two sample-extract stores had no data access logs |
| <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> | Credential stuffing against customer accounts | Notify the regulator and customers within six hours of decision | The app API gateway was not under bot management |
| <a href="../chapters/ch11-threat-hunting-deception.md#sec-threat-hunting-deception">11</a> | Hunting for persistence in the acquired estate | Hunt before connecting the directory | Eleven hosts were missing from the acquired asset list |
| <a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">12</a> | From one alert to a scoped incident | Coordinated containment after scoping | One more host at another site used a different remote tool |
| <a href="../chapters/ch13-automation-orchestration.md#sec-automation-orchestration">13</a> | Automating phishing response | Auto-close with removal and approval thresholds | A benefits email was removed from about 9,000 mailboxes |
| <a href="../chapters/ch14-digital-forensics.md#sec-digital-forensics">14</a> | Preserving evidence in a cloud breach | Revoke sessions first, then scripted preservation | A fourth instance had been terminated by autoscaling |
| <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> | Restoring click and collect from the recovery vault | Rebuild in a clean room from the vault | A notification queue replay sent about 4,000 duplicate SMS |
| <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> | A compromised dependency in the storefront | Roll back the canary on CSP signals | An acquired microsite off the paved road was skimmed for three days |
| <a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-management">17</a> | Seventy-two hours of a ransomware crisis | No ransom; recover from the vault | “No customer data affected” had to be publicly corrected |
| <a href="../chapters/ch18-regulatory-notification.md#sec-regulatory-notification">18</a> | One incident, five notification clocks | Notify when in doubt, phased notifications | <span data-source="eu-directive-2022-2555">NIS2</span> report counted records, not people |
| <a href="../chapters/ch19-post-incident-learning.md#sec-post-incident-learning">19</a> | Review of the assistant prompt-injection incident | Five contributing factors, five actions | The draft review named the moderator |
| <a href="../chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation">20</a> | A purple-team week on the payment path | 24 test cases with operators and engineers | A production store server was on the target list |
| <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> | A deepfake call to the finance team | Second approval by call-back | A cloned voice and face passed a service desk video check |
| <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-detection-response">22</a> | A one-page SOC scorecard | Ten measures in three rows with narrative | “Contained” was counted at the first host isolation |
| <a href="../chapters/ch23-evolving-capability.md#sec-evolving-capability">23</a> | Moving from a managed SOC to a hybrid model | Nine-month transition with parallel running | The old MSSP deleted 13 months of logs after exit |



<a id="sec_a_3"></a>

## A.3 Incident 1: Data Theft from a Distribution Centre

**Chapters.** 12 (triage and scoping), 14 (evidence), 15 (eradication), 17 (crisis), 18 (notification), 19 (review).

**Timeline.** At 23:40 a credential-access alert fires on a distribution centre server. Triage confirms suspicious use of a warehouse IT administrator account and the incident is raised to L2 at 00:25. Investigation finds the entry point: a vulnerability in the managed file transfer server used by carriers, exploited three days earlier. The adversary has reached nine hosts with a service account and the administrator account, staged 4 GB of shipping manifests and exfiltrated 1.2 GB to a hosting provider. At 03:10 all nine hosts are isolated, both accounts disabled and the file transfer server taken offline, and the incident is raised to L1 because personal data of about 85,000 customers is involved. Shipping continues through a backup route (<a href="../chapters/ch12-triage-investigation-case-management.md#sec-triage-worked-example">Section 12.6</a>).

**Decisions.** The incident commander rejects both isolating the one alerting server and cutting off the whole site, which would have broken the four-hour tolerance for outbound shipping. Instead the team blocks known adversary infrastructure and watches the compromised accounts while scoping for up to three hours, then contains everything together. Eradication rebuilds the affected hosts and moves the file transfer server behind the supplier gateway; a sweep finds a scheduled task and a second remote tool (<a href="../chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild">Section 15.2</a>). The legal and data protection teams start five notification clocks: the insurer, the <span data-source="eu-directive-2022-2555">NIS2</span> early warning within 24 hours, the <span data-source="eu-regulation-2016-679">GDPR</span> notification to the data protection authority, the full NIS2 notification and the customer letters (<a href="../chapters/ch18-regulatory-notification.md#sec-notification-worked-example">Section 18.6</a>).

**What went wrong.** One more host, at another distribution centre, was reached through the same administrator account with a different remote tool and was missed by the first scope. Separately, the NIS2 notification reported about 92,000 “records” while the GDPR notification reported 85,000 people, because duplicates were counted; the authority asked for a clarification.

**Lessons.** Trace compromised accounts across the whole estate, and scope by technique as well as by indicator. Keep a versioned fact sheet of record for every L1 and L2 incident, and make every notification cite its version. The response took about 70 person-days over three weeks with the retainer, and the case became a standard scenario for tabletops.

<a id="sec_a_4"></a>

## A.4 Incident 2: A Cloud Credential Breach

**Chapters.** 9 (cloud detection), 14 (forensics), 18 (notification).

**Timeline.** At 10:15 an alert reports that an instance role’s credentials are being used from outside the cloud. The source is a server-side request forgery flaw in an internal supplier reporting application running on three autoscaled instances. Responders first revoke the role’s sessions with a deny policy, then run the preservation script: termination protection, detaching the instances from the autoscaling group, memory capture through the EDR agent, disk snapshots shared to the forensic account, log export and network isolation. The script completes in 26 minutes (<a href="../chapters/ch14-digital-forensics.md#sec-forensics-worked-example">Section 14.6</a>).

**Findings.** One instance was abused. The adversary listed and read 214 objects holding contact details of about 1,300 supplier staff over a nine-day window. The data protection authority and the suppliers are notified; the incident does not meet the retailer’s <span data-source="eu-directive-2022-2555">NIS2</span> significance thresholds (<a href="../chapters/ch18-regulatory-notification.md#sec-assessing-significance">Section 18.2</a>).

**What went wrong.** A fourth instance had been terminated by autoscaling six days earlier, and whether it was abused could not be determined. Flow logs kept for 13 months narrowed the question but did not close it.

**Lessons.** Enforce session-token access to the instance metadata service in all 42 accounts; snapshot production instances automatically on termination and keep the snapshots for 14 days; add a scoping checklist item for terminated workloads. The response took about 12 person-days and 20 retainer hours.

<a id="sec_a_5"></a>

## A.5 Incident 3: The Destruction of Click and Collect

**Chapters.** 8 (identity), 15 (recovery), 17 (crisis), 22 (measurement).

**Timeline.** On a Sunday at 05:40 an adversary uses a browser session stolen from a platform engineer’s laptop by an information-stealing malware. The engineer holds a standing elevated role. The adversary deletes the click and collect database clusters, their replicas and in-account snapshots in three production accounts and creates two users with access keys in other accounts. The deletion of the central backups and a change to their retention are blocked by organization policies and the two-administrator rule. The alert fires at 05:52; the session is revoked at 06:20; click and collect is suspended at 06:30 while home delivery continues, and the incident is raised to L1 (<a href="../chapters/ch15-containment-eradication-recovery.md#sec-recovery-worked-example">Section 15.6</a>).

**Recovery.** A clean-room environment is built by 09:55 and restored from the 02:00 copy in the recovery vault. About 1,100 orders placed after the copy are reconciled from the event stream and the payment provider. Click and collect reopens nationally at 19:30, 13 hours and 50 minutes after the deletion, and returns to the primary cloud after nine days. Lost sales are about 0.3 million euros; the response took about 90 person-days and 30 retainer hours.

**What went wrong.** Replaying the notification queue after the restore sent about 4,000 duplicate “ready for collection” text messages before the replay was stopped 25 minutes later.

**Lessons.** Replace standing elevated roles with just-in-time elevation, which the platform team delivers in six weeks; drain and check queues, and dry-run replays, before reconnecting a restored service. In the scorecard, the incident shows why time to contain must count until all known access paths are removed, not until the first action (Section 22.6).

<a id="sec_a_6"></a>

## A.6 Incident 4: A Compromised Dependency in the Storefront

**Chapters.** 10 (application detection), 16 (playbooks), 18 (notification).

**Timeline.** The maintainer account of a form-validation library is taken over and a malicious version is published. The storefront’s automatic dependency update pulls it, and at 14:10 the new build reaches the canary at 5 percent of traffic. The script skims names, addresses, email addresses and phone numbers; card data is entered in the payment provider’s hosted fields and is not exposed. Content security policy violation reports rise at 14:16, a synthetic checkout check fails at 14:25, the canary is rolled back at 14:40 and the software bill of materials query at 14:50 shows that only the storefront platform used the version (<a href="../chapters/ch16-incident-playbooks.md#sec-playbooks-worked-example">Section 16.6</a>).

**Impact and decisions.** About 2,600 canary checkout sessions were served the script; most transmissions were blocked by the policy, and about 40 could not be confirmed either way. Those customers are informed as a precaution; the data protection assessment concludes that no notification to the authority is required. The incident is classified L2 and took about 14 person-days.

**What went wrong.** An acquired marketing microsite, built outside the paved road, used the same library without a content security policy. It was skimmed for three days and about 2,300 names and email addresses were exfiltrated, which the retailer notified to the authority within 72 hours.

**Lessons.** A 72-hour cooldown for new dependency versions; the content security policy violation rate as an automatic rollback signal for canaries; a diff of outbound destinations for every build; and a software bill of materials for every web property, including those outside the platform, queried across all repositories in an incident.

<a id="sec_a_7"></a>

## A.7 Incident 5: A Ransomware Crisis in the Remaining Data Centre

**Chapters.** 15 (recovery), 16 (ransomware playbook), 17 (crisis), 18 (notification).

**Timeline.** On a Friday at 22:50 the EDR raises precursors on a jump server in the on-premises data centre, reached through a legacy remote access service with an IT contractor’s account. The jump server can reach the hypervisor management network, and at 23:30 the hypervisor cluster is encrypted, taking down the warehouse management system for the northern distribution centre, which serves about a third of the stores, label printing and two file servers. The cluster is isolated at 23:45 and the crisis team convenes at L1 (<a href="../chapters/ch17-crisis-management-communication.md#sec-crisis-worked-example">Section 17.6</a>).

**Hour by hour.** Contingency picking and the southern distribution centre keep stores supplied. The crisis team decides at hour 14 not to pay, the police are informed at hour 8, a holding statement goes out at hour 10, the CSIRT early warning at hour 20, label printing is restored at hour 20 and the warehouse management system at hour 31 from the recovery vault — seven hours beyond its 24-hour target, because the restore had not been rehearsed after an upgrade. Data appears on a leak site at hour 36, the press asks at hour 40, the data protection authority is notified at hour 60 and about 3,100 employees whose data was on the file servers are informed at hour 70.

**What went wrong.** A statement that “no customer data was affected” was added during legal review. At hour 50 the forensic team found an export of 18,000 loyalty email addresses on one file server, and the statement had to be corrected publicly.

**Lessons.** The forensic lead approves every external statement; communication templates no longer contain the phrase. The legacy remote access service is shut down two months early, and restores are rehearsed after every upgrade of a minimum viable company system. The response cost about 0.9 million euros, with about 2.1 million euros of lost sales.

<a id="sec_a_8"></a>

## A.8 Incident 6: A Deepfake Call to the Finance Team

**Chapters.** 16 (business email compromise playbook), 21 (AI), 19 (review).

**Timeline.** On a Thursday a finance manager joins a video call from an external collaboration account showing the chief financial officer’s name and photograph. A cloned voice and a live face swap ask for 1.4 million euros to be sent to an “escrow” account for a confidential acquisition. The payment requires a second approval; the treasury manager calls the chief financial officer back on the number on record and the request collapses. The attempt is reported to security within 30 minutes. The same external tenant had invited two other finance staff and an executive assistant (<a href="../chapters/ch21-detection-response-ai.md#sec-ai-worked-example">Section 21.6</a>).

**Response.** The tenant is blocked, the police and the sector sharing community are informed, and about 120 staff attend a short session on the attempt. The response took about six person-days. In the following six months four more attempts were made; none succeeded.

**What went wrong.** A separate attempt used a cloned voice and a live face swap to ask the service desk to reset the authenticator of a regional operations director. It passed the service desk’s video check; the sign-in was blocked by the conditional access rule that requires a compliant device, and the attempt was contained in 15 minutes.

**Lessons.** Video is no longer accepted as proof of identity; authenticator resets need approval by the person’s manager through an authenticated channel or in person. Call-back on a number on record now covers every executive request that moves money, grants access or releases confidential data.

<a id="sec_a_9"></a>

## A.9 Canonical Facts of the Scenario

<a id="tbl-a-2"></a>



Table A.2: Canonical facts of the reference scenario

| Fact | Value | Section |
|:---|:---|:---|
| Stores | About 180 own stores; about 220 with the 40 acquired stores, moved in waves | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a>, <a href="../chapters/ch11-threat-hunting-deception.md#sec-hunting-worked-example">11.6</a> |
| Customer accounts | About 7.2 million (4.6 million loyalty members); about a third with passkeys | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-worked-example">10.6</a> |
| Cloud | 42 accounts in the primary cloud; analytics on a second provider | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-control-plane">9.1</a> |
| Crown jewels | 19; log source coverage 54 percent at baseline, 96 percent after two years | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-worked-example">22.6</a> |
| Threat profile | Six threat classes, 42 techniques and nine business abuse patterns | <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile">3.3</a> |
| SIEM ingest | About 600 GB a day at baseline, about 290 GB a day after tiering | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-worked-example">5.6</a> |
| Telemetry retention | SIEM 90 days; data lake 13 months; immutable archive for audit logs | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-worked-example">5.6</a> |
| Alerts | 4,200 a day at baseline; about 900 a day after detection engineering | <a href="../chapters/ch06-detection-engineering.md#sec-detection-worked-example">6.6</a>, <a href="../chapters/ch12-triage-investigation-case-management.md#sec-alert-triage">12.1</a> |
| Staff | Nine analysts at baseline; 14 staff in three teams after the transition | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a>, <a href="../chapters/ch23-evolving-capability.md#sec-evolving-worked-example">23.6</a> |
| Night cover | MDR with pre-authorized containment, about 0.4 million euros a year | <a href="../chapters/ch02-security-operations-operating-model.md#sec-soc-worked-example">2.6</a> |
| Incident commanders | Six, one week in six, shared rota with site reliability engineering | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-roles-on-call">4.2</a> |
| Severity | Four levels shared with reliability operations, L1 highest | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-severity-classification">4.3</a> |
| Retainer | 200 pre-paid hours; four hours remote, 24 hours on site | <a href="../chapters/ch04-incident-response-readiness.md#sec-ir-retainers-insurance-legal">4.4</a> |
| Significant incidents found internally | Two of eight at baseline; nine of 11 in year two | <a href="../chapters/ch01-detection-and-response-foundations.md#sec-dr-worked-example">1.6</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-worked-example">22.6</a> |
| Validated alerting coverage | Nine of 30 techniques at baseline; 38 of 42 and seven of nine abuse patterns in year two | <a href="../chapters/ch06-detection-engineering.md#sec-detection-worked-example">6.6</a>, <a href="../chapters/ch22-measuring-detection-response.md#sec-measuring-worked-example">22.6</a> |
| Annual cost | About 3.2 million euros a year, all in | <a href="../chapters/ch22-measuring-detection-response.md#sec-cost-value">22.4</a> |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Playbook and Runbook Templates](appendix-b-playbook-and-runbook-templates.md) →
