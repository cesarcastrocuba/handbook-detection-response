← [Appendix B — Playbook and Runbook Templates](appendix-b-playbook-and-runbook-templates.md) · [Contents](../../README.md) · [Appendix D — Readiness and Post-Incident Checklists](appendix-d-readiness-and-post-incident-checklists.md) →

<a id="sec_app_c"></a>

# Appendix C — Detection Specification and Coverage

This appendix gives the three working artefacts of detection engineering that the chapters refer to: a detection specification, stored with each detection in the repository (<a href="#sec_c_1">C.1</a>); a coverage template that grades each priority technique and abuse pattern by quality level (<a href="#sec_c_2">C.2</a>); and a table of the data sources that each kind of technique needs, used to plan telemetry from detection requirements rather than from what is easy to collect (<a href="#sec_c_3">C.3</a>). <a href="#sec_c_4">C.4</a> lists the measures each detection reports about itself. The structure follows the Alerting and Detection Strategy framework and the coverage quality levels of <a href="../chapters/ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; field names are examples and should match the organization’s repository schema.

<a id="sec_c_1"></a>

## C.1 Detection Specification

Each detection is a file in version control with its logic, its tests and this specification, in a structured format that tools can read, so that coverage reports, analyst guidance and dependency checks are generated from the same source (Sections <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> and <a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">6.2</a>).

<a id="tbl-c-1"></a>



Table C.1: Detection specification

| Field | Content | Required | Section |
|:---|:---|:---|:---|
| Identifier and name | Stable identifier; short name stating the behaviour detected | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Goal | The adversary behaviour or abuse the detection is meant to find, in one sentence | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Mapping | <span data-source="mitre-attack">ATT&CK;</span> technique or sub-technique; threat profile scenario or business abuse pattern | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-coverage">6.4</a> |
| Requirement source | Threat profile, intelligence report, incident, hunt or exercise that asked for it | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Data sources | Log sources and fields used, with the schema; minimum retention the detection assumes | Yes | <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage">5.1</a>, <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-normalization">5.2</a> |
| Strategy | How the logic identifies the behaviour, in prose | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Logic | The rule, in <span data-source="sigma-specification-2">Sigma</span> where possible or the platform’s native language | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">6.2</a> |
| Blind spots and assumptions | What the detection will not catch, and what must be true for it to work | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Expected benign activity | Known benign causes and the exclusions applied, each with an owner and expiry | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-alert-quality-tuning">6.5</a> |
| Severity and priority | Alert severity and its basis; risk contribution if it feeds risk-based alerting | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-alert-quality-tuning">6.5</a> |
| Triage guidance | Questions to answer, pivots, enrichment, related detections | Yes | <a href="../chapters/ch12-triage-investigation-case-management.md#sec-alert-triage">12.1</a> |
| Response | Playbook to start; automated actions and their autonomy level | Yes | <a href="../chapters/ch13-automation-orchestration.md#sec-human-in-the-loop">13.3</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-playbook-ransomware">16.1</a> |
| Tests | Sample events for unit tests; emulation test case for end-to-end validation | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-testing">6.3</a> |
| Owner and status | Owning engineer or team; state such as monitoring, production or retiring | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-lifecycle">6.1</a> |
| Change history | Generated from version control | Yes | <a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">6.2</a> |



**Example entry.** “Blind spots: the detection relies on process creation events from the EDR agent and does not see memory scraping on legacy tills without the agent. It assumes that the allow-listed payment application path is not writable by store users” (<a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-worked-example">Section 7.6</a>).

**Review questions.** A reviewer of a new or changed detection asks whether the goal is a behaviour rather than an indicator; whether the data sources are collected, parsed and retained as the detection assumes; whether the blind spots are honest; whether each exclusion has an owner and expiry; whether the tests fail when the logic is broken; and whether an analyst who has never seen the detection could triage its alert at night from the guidance alone (<a href="../chapters/ch06-detection-engineering.md#sec-detection-as-code">Section 6.2</a>).

<a id="sec_c_2"></a>

## C.2 Coverage Template

The coverage template records, for each priority technique and business abuse pattern of the threat profile, how well it is covered, and is regenerated from the detection repository and validation results rather than edited by hand (Section 6.4). It reports visibility and detection separately because the remedies differ.

<a id="tbl-c-2"></a>



Table C.2: Coverage quality levels

| Level | Meaning | Evidence | Remedy |
|:---|:---|:---|:---|
| 0 No telemetry | The data needed to see the technique is not collected | Data source inventory | Telemetry work (<a href="../chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>) |
| 1 Telemetry only | Data is collected, parsed and searchable; no detection | Validated log source; hunts possible | Detection engineering or hunting |
| 2 Detection, not validated | A detection exists but has not been shown to fire end to end | Detection file | Validation (<a href="../chapters/ch06-detection-engineering.md#sec-detection-testing">Section 6.3</a>) |
| 3 Validated | The detection fired on an emulation of the technique in the last validation cycle | Validation result | Precision measurement |
| 4 Validated and precise | Validated, with measured precision above the threshold set for its severity | Validation and alert quality data | Maintain; revalidate |



<a id="tbl-c-3"></a>



Table C.3: Coverage template, one row per technique or abuse pattern

| Technique or pattern | Scenario | Visibility | Detection level | Hunt | Prevention | Last validated |
|:---|:---|:---|:---|:---|:---|:---|
| ID and name | Threat class from the profile | Data sources, validated yes or no | 0 to 4 | Last hunt and result | Preventive control, if any | Date and method |



**Example entry.** “T1003 OS Credential Dumping — ransomware precursors — EDR process and memory access events, validated — level 4, precision above the threshold for critical alerts over the last 90 days — included in the acquired estate hunts — credential protection enabled on servers — validated in the weekly breach and attack simulation” (Sections <a href="../chapters/ch06-detection-engineering.md#sec-detection-worked-example">6.6</a> and 20.3).

**Reporting.** Report the number of priority techniques and abuse patterns at each level, not a single percentage, and show the trend; a move from level 2 to level 3 is often worth more than a new level 2 detection (<a href="../chapters/ch06-detection-engineering.md#sec-detection-coverage">Section 6.4</a>). Mark techniques that are prevented rather than detected, and techniques covered only by periodic hunting, explicitly.

<a id="sec_c_3"></a>

## C.3 Data Sources by Technique

The table groups common techniques of the retail threat profile by the telemetry they require (Sections <a href="../chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile">3.3</a> and <a href="../chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage">5.1</a>). It is a planning aid: the detection specifications state the exact fields.

<a id="tbl-c-4"></a>



Table C.4: Data sources by technique group

| Technique group | Examples | Primary data sources | Supporting sources | Chapters |
|:---|:---|:---|:---|:---|
| Initial access through phishing | Malicious links, AiTM sign-in pages, attachments | Email gateway and mailbox events, identity provider sign-ins | Proxy and DNS, EDR | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a>, <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> |
| Exploitation of public services | File transfer, web and VPN vulnerabilities | Web server and application logs, WAF, EDR on the server | Network metadata, vulnerability data | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> |
| Valid accounts and session theft | Token replay, infostealer cookies, MFA fatigue | Identity provider interactive and non-interactive sign-ins, token events | Device compliance, EDR | <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a> |
| Execution and living off the land | Script interpreters, remote management tools | EDR process creation and command lines | Application allow-listing logs | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a> |
| Persistence | Scheduled tasks, services, new accounts, cloud keys | EDR, directory changes, cloud control-plane audit | Configuration baselines | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a>, <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| Credential access | Memory dumping, directory replication, secrets access | EDR memory access, directory and identity logs, secrets manager audit | Kubernetes audit | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a>, <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| Lateral movement | Remote services, administrative shares, jump servers | EDR network and logon events, directory authentication | Network flow and NSM metadata | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> |
| Cloud control-plane abuse | Role assumption, policy change, snapshot sharing, mass deletion | Cloud audit logs from all accounts | Organization policy logs | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a> |
| Data collection and exfiltration | Archives, bulk exports, transfers to hosting providers | EDR file events, SaaS and database data access logs, egress and DNS | Data lake, DLP | <a href="../chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection">9</a>, <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> |
| Impact | Encryption, backup deletion, retention change, service stop | EDR, backup platform audit, hypervisor management logs | Synthetic monitoring | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">15</a> |
| Payment skimming | Script injection in checkout, POS memory scraping | CSP reports, build and dependency events, POS EDR or light sensor | Synthetic checkout | <a href="../chapters/ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">7</a>, <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a>, <a href="../chapters/ch16-incident-playbooks.md#sec-incident-playbooks">16</a> |
| Business abuse | Credential stuffing, gift card and refund fraud, loyalty theft | Customer identity events, application and fraud events, bot management | Payment provider events | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a> |
| AI application abuse | Prompt injection, data extraction, tool misuse | AI gateway prompts, responses and tool calls, retrieval logs | Application logs | <a href="../chapters/ch10-network-email-application-detection.md#sec-network-email-application-detection">10</a>, <a href="../chapters/ch21-detection-response-ai.md#sec-detection-response-ai">21</a> |



<a id="sec_c_4"></a>

## C.4 Detection Health Measures

Each detection reports measures about itself, collected automatically and reviewed in the detection engineering stand-up or monthly review (Sections <a href="../chapters/ch06-detection-engineering.md#sec-detection-testing">6.3</a> and <a href="../chapters/ch06-detection-engineering.md#sec-alert-quality-tuning">6.5</a>).

<a id="tbl-c-5"></a>



Table C.5: Detection health measures

| Measure | Definition | Use |
|:---|:---|:---|
| Alert volume | Alerts per day or week, with trend | Capacity; sudden changes signal breakage or attack |
| Precision | True positives as a share of triaged alerts over a period | Tuning priority; level 4 threshold |
| Time since last alert | Days since the detection last fired | Silent detections may be broken |
| Last validation | Date and result of the last end-to-end validation | Coverage level |
| Data source health | Whether the sources it depends on are flowing and parsed | Telemetry breakage |
| Exclusions | Number of exclusions and how many are past expiry | Hidden blind spots |
| Analyst feedback | Share of alerts marked unhelpful, with comments | Guidance and tuning |



A detection that has not fired, has not been validated and depends on a source that stopped flowing is a liability: it appears on the coverage map while protecting nothing. The weekly health report lists such detections first.

---

← [Appendix B — Playbook and Runbook Templates](appendix-b-playbook-and-runbook-templates.md) · [Contents](../../README.md) · [Appendix D — Readiness and Post-Incident Checklists](appendix-d-readiness-and-post-incident-checklists.md) →
