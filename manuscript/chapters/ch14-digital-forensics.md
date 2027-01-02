← [13. Automation and Orchestration](ch13-automation-orchestration.md) · [Contents](../../README.md) · [15. Containment, Eradication and Recovery](ch15-containment-eradication-recovery.md) →

<a id="sec-digital-forensics"></a>

# 14. Digital Forensics

Investigation answers what happened well enough to contain an incident. Digital forensics answers it well enough to stand up to scrutiny: from a regulator asking whether personal data was accessed, from an insurer deciding a claim, from a payment card brand asking whether card data left the estate, or from a court. Forensic work depends on evidence that was collected before it disappeared, handled so that its integrity can be shown, and analysed with methods that another examiner could repeat. Most of that depends on preparation done long before an incident. This chapter describes forensic readiness, evidence handling and chain of custody, endpoint, memory and cloud forensics, the special cases of mobile devices and point-of-sale systems, and reporting for legal and regulatory use. It builds on the incident roles in [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3) and on the investigation practice of <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Incidents end with “we cannot tell whether data was taken” because the logs or systems needed were gone.
> - Responders rebuild compromised systems before anyone has captured memory or disk.
> - Evidence sits in analysts’ laptops and chat threads with no record of who collected it or when.
> - A regulator, insurer, card brand or lawyer has asked for a forensic report the team could not produce.
> - Most of the estate is in the cloud or on mobile and store devices, and traditional disk imaging no longer fits.

> [!TIP]
>
> ### Key Takeaway
>
> Decide in advance which questions forensics must answer and make sure the evidence for them exists, is retained and can be collected quickly; capture the most volatile evidence first and record every step in a chain of custody; prepare cloud accounts, tools and roles for collection without the adversary’s help; know which device types need specialist or accredited examiners; and write reports that separate facts, interpretation and uncertainty.

<a id="sec-forensic-readiness"></a>

## 14.1 Forensic Readiness

Forensic readiness is the ability to collect credible digital evidence quickly and at reasonable cost when an incident happens. It is mostly decided before the incident: by what is logged and retained, by which tools are deployed, by who is trained and by which contracts are in place. This section describes forensic readiness planning, evidence sources, collection capability, external support and the legal and privacy framework for forensic work. <a href="#fig-14-1">Figure 14.1</a> shows forensic readiness: from the questions to the evidence, tools and people.



<a id="fig-14-1"></a>

![Forensic readiness: from the questions to the evidence, tools and people](../../assets/diagrams/rendered/ch14-readiness.png)

*Figure 14.1: Forensic readiness: from the questions to the evidence, tools and people*



<a id="sec_14_1_1"></a>

### 14.1.1 Forensic Readiness Planning

**Definition.** Forensic readiness planning is the deliberate preparation of an organization to gather, preserve and use digital evidence in support of incident response, legal action and regulatory obligations.

**Purpose.** It reduces the cost and time of investigations and increases the likelihood that the questions which matter after an incident can be answered.

**What it includes.** The scenarios in which evidence will be needed; the questions each must answer, such as which data was accessed or which account acted; the evidence that answers them; retention periods; collection procedures; roles and training; and periodic tests of the whole chain.

**Why it is needed.** Without planning, evidence collection is improvised during the most stressful moments, and the evidence that would have answered the key question has often already been overwritten or deleted.

Readiness starts from the threat profile of <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> and the incident categories of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>. For each likely incident — ransomware, payment card skimming, credential stuffing, cloud compromise, insider data theft — the plan asks what a regulator, insurer or card brand will want to know and which evidence would show it. The answer usually points to specific logs, such as data access logs for personal data stores, and specific capabilities, such as memory capture on servers. The plan should be short and owned by the incident response lead, and its assumptions should be tested in exercises, as <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> describes.

<a id="sec_14_1_2"></a>

### 14.1.2 Evidence Sources

**Definition.** Evidence sources are the systems and records from which forensic examiners can reconstruct events: logs, disks, memory, network captures, cloud configuration and application records.

**Purpose.** Knowing the sources and their retention tells responders what can be reconstructed and for how long.

**What it includes.** Centralized logs in the SIEM, data lake and immutable archive described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>; EDR telemetry; endpoint disks and memory; network metadata and full captures from <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>; cloud audit, data access and flow logs from <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a>; identity provider logs; application and database audit logs; and backups and snapshots.

**Why it is needed.** Each source has its own lifetime. Memory lasts until reboot; EDR telemetry may be kept for 30 days; full packet capture for days; audit logs for months or years. The investigation can reach back only as far as the shortest relevant source allows.

A useful readiness artefact is a table that lists, for each crown jewel, the evidence sources available, their retention and where they are stored. It shows gaps plainly: a payment-adjacent server whose EDR telemetry is kept for only 30 days, while incidents are often discovered months after initial access, or a SaaS application whose audit log is only available in an expensive licence tier. The telemetry decisions of <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> should treat forensic value as one of the criteria for retention, alongside detection value.

AI applications and agents add evidence sources that readiness planning should name in advance: prompts and responses, the content retrieved for each answer, tool calls with their parameters and results, the model and prompt versions in use, and any memory or notes the agent keeps. Without them, an investigation into what an assistant disclosed or why an agent acted can only guess, because the model keeps no record and its behaviour cannot be replayed exactly. Retention needs a decision, because these logs hold personal data and business secrets; the retailer’s shopping assistant keeps pseudonymized prompts for 30 days (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>), so an incident involving it must place the relevant records under legal hold within that window, before they expire.

<a id="sec_14_1_3"></a>

### 14.1.3 Collection Capability

**Definition.** Collection capability is the combination of tools, access and skills that lets responders acquire evidence from any part of the estate within the time the evidence lasts.

**Purpose.** It turns the readiness plan into something responders can actually do at 3 a.m.

**What it includes.** EDR features for remote collection of files, memory and triage packages; memory acquisition tools for systems without EDR; disk imaging tools and write blockers; cloud snapshot and log export procedures; collection scripts for common systems; secure evidence storage; and practised procedures for each.

<a id="tbl-14-1"></a>



Table 14.1: Market examples of forensic tools by task (December 2026)

| Task | Open source | Commercial |
|:---|:---|:---|
| Remote triage collection | <span data-product="grr">GRR</span>, <span data-product="velociraptor">Velociraptor</span> | <span data-product="kape">KAPE</span> (free for some uses), collection features of the EDR |
| Memory analysis | <span data-product="memprocfs">MemProcFS</span>, <span data-product="volatility-3">Volatility 3</span> | <span data-product="magnet-axiom">Magnet Axiom</span> |
| Disk and file system analysis | <span data-product="autopsy">Autopsy</span> and <span data-product="the-sleuth-kit">The Sleuth Kit</span> | <span data-product="encase-forensic">OpenText Forensic</span> (formerly EnCase), <span data-product="magnet-axiom">Magnet Axiom</span>, <span data-product="x-ways-forensics">X-Ways Forensics</span> |
| Timelines | <span data-product="plaso">Plaso</span> (log2timeline), <span data-product="timesketch">Timesketch</span> | Timeline features of commercial suites |
| Mobile devices | — | <span data-product="cellebrite">Cellebrite</span>, <span data-product="magnet-graykey">Magnet Graykey</span>, <span data-product="msab-xry">MSAB XRY</span> |
| Cloud evidence | Snapshot and log export tools of each provider | Cloud forensic platforms of incident response firms |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The tasks follow the order of an investigation. Remote triage collects a small set of key artefacts from many machines quickly. Memory analysis finds processes, connections and keys that never reach the disk. Disk analysis recovers files and file system history. Timeline tools merge all sources into one sequence of events, which is how most investigations are reasoned about. Mobile tools need special access and legal care. Cloud evidence comes from snapshots and exported logs rather than from disks. Open-source tools are widely used by professional teams and suit repeatable, scripted collection. Commercial suites bundle parsers, reporting and support, which matters when evidence may go to court (<a href="#sec-evidence-handling">Section 14.2</a>).

**Why it is needed.** Evidence that could have been collected but was not, because nobody had access or the tool was not deployed, is lost as surely as evidence that never existed.

Remote collection through EDR has become the default for endpoints and servers: a responder can pull a triage package of key artefacts, a memory image or specific files without travelling. Systems outside EDR coverage — the legacy tills and Linux servers of <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, for example — need alternative procedures prepared in advance. Collection capability should be tested quarterly against a sample of system types, measuring how long it takes to acquire each kind of evidence and whether the result is usable.

<a id="sec_14_1_4"></a>

### 14.1.4 External Forensic Support

**Definition.** External forensic support is the specialist capacity provided by incident response retainers, forensic firms and accredited investigators when the internal team lacks skills, capacity or independence.

**Purpose.** It provides depth for complex cases, surge capacity in large incidents and independent findings when those are required.

**What it includes.** The retainer described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, with agreed response times; accredited investigators where regulation or contracts require them, such as a PCI Forensic Investigator for payment card breaches; specialist services for mobile devices or industrial systems; and agreements on evidence handling, reporting and confidentiality.

**Why it is needed.** Some cases demand an independent investigator, some demand skills the team uses too rarely to keep current, and large incidents demand more examiners than any internal team has.

The internal team and the external firm should agree in advance how they work together: which evidence the internal team collects before the firm arrives, which tools the firm may deploy, where evidence is stored and who owns the findings. Where legal counsel engages the firm, the engagement terms may affect whether reports are protected by legal privilege, which differs by jurisdiction. The card brands’ rules determine when a PCI Forensic Investigator must be engaged; the retailer’s acquiring bank usually triggers that requirement.

<a id="sec_14_1_5"></a>

### 14.1.5 Legal and Privacy Framework

**Definition.** The legal and privacy framework for forensics is the set of policies, agreements and safeguards that make evidence collection lawful and proportionate.

**Purpose.** It ensures that evidence can be used and that forensic work does not itself breach privacy, employment or data protection law.

**What it includes.** An acceptable use policy that informs employees about monitoring and investigation; a data protection impact assessment for forensic tools; agreements with employee representatives where required; rules for accessing personal devices and personal content; involvement of legal counsel; and rules for cross-border transfer of evidence.

**Why it is needed.** Evidence collected unlawfully may be unusable, and an investigation that intrudes disproportionately into employees’ private lives creates legal and trust problems of its own.

In the European Union, forensic collection that involves personal data is processing under the General Data Protection Regulation and must have a lawful basis, be proportionate and be documented. Investigations into individual employees raise further questions, which human resources, legal counsel and employee representatives should have agreed in advance rather than during a case. The telemetry DPIA described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> can be extended to cover forensic tools, so that a single assessment covers both monitoring and investigation.

**Example.** The reference retailer’s readiness review mapped the 19 crown jewels to their evidence sources and found that EDR telemetry was kept for 30 days, that 11 servers had no memory capture capability, and that the team had never collected a cloud disk snapshot outside a test. EDR telemetry for crown jewels was extended to 90 days in the data lake, memory capture was added to the EDR policy for servers, cloud collection procedures were written and drilled monthly with the forensic accounts described in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a>, and the retainer was confirmed to include a PCI Forensic Investigator on the card brands’ approved list.

> [!WARNING]
>
> ### Common Pitfall
>
> Readiness on paper. A forensic readiness policy exists, but nobody has tested whether the evidence it promises is actually retained or can be collected. The first real case reveals that logs rotated, tools were never deployed and responders lacked access. Test readiness by collecting each kind of evidence from a sample of systems every quarter and by asking the key forensic questions in every exercise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to source forensic capability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal team for collection, retainer for analysis | Most mid-sized organizations | Evidence preserved fast; depth bought when needed |
> | Full internal forensic capability | Large organizations with frequent cases | Fast and independent of providers; expensive to keep skills current |
> | Fully outsourced | Small teams; rare incidents | Low fixed cost; evidence may be lost before the firm arrives |

<a id="sec-evidence-handling"></a>

## 14.2 Evidence Handling and Chain of Custody

Evidence is only useful if its integrity can be shown. Evidence handling covers how evidence is identified, collected, acquired, preserved and recorded so that a third party can trust it. <span data-source="iso-iec-27037">ISO/IEC 27037</span> sets out guidelines for these steps, and <span data-source="nist-sp-800-86">NIST SP 800-86</span> describes how to integrate forensic techniques into incident response. This section describes the principles of evidence handling, the order of volatility, integrity verification, chain of custody and evidence storage. <a href="#fig-14-2">Figure 14.2</a> shows evidence handling from identification to storage, with the chain of custody alongside.



<a id="fig-14-2"></a>

![Evidence handling from identification to storage, with the chain of custody alongside](../../assets/diagrams/rendered/ch14-custody.png)

*Figure 14.2: Evidence handling from identification to storage, with the chain of custody alongside*



<a id="sec_14_2_1"></a>

### 14.2.1 Principles of Evidence Handling

**Definition.** The principles of evidence handling are the rules that keep digital evidence relevant, reliable and sufficient: minimal change, documented actions, competent handlers and repeatable methods.

**Purpose.** They make findings defensible and allow another examiner to verify them.

**What it includes.** Identifying potential evidence; collecting or acquiring it with methods that change it as little as possible; documenting every action; using competent and authorized staff; preserving originals and analysing copies; and, as <span data-source="iso-iec-27041">ISO/IEC 27041</span> and 27042 describe, using methods whose suitability has been assured and interpreting results carefully.

**Why it is needed.** Every action on a live system changes it. Without discipline, responders destroy or contaminate the evidence they need, or cannot show that they did not.

The principles apply at different strengths depending on the expected use. Evidence for internal lessons learned needs less formality than evidence for a court. Because the eventual use is rarely known at the start of an incident, responders should apply a sensible baseline — document, hash, preserve originals — to all significant incidents, and raise formality when legal action, regulatory scrutiny or a card brand investigation becomes likely. Raising formality later cannot recover what was handled loosely at the start.

<a id="sec_14_2_2"></a>

### 14.2.2 Order of Volatility

**Definition.** The order of volatility is the principle of collecting evidence from the most short-lived source to the most durable, because short-lived evidence disappears first.

**Purpose.** It guides responders on what to capture first when time and access are limited.

**What it includes.** As <span data-source="rfc-3227">RFC 3227</span> describes, roughly: CPU state and memory, network connections and running processes, temporary file systems, disk, remote logging and monitoring data, physical configuration and archival media. In the cloud, instance memory and ephemeral storage come first, then volumes and snapshots, then logs held by the provider.

Evidence is collected from the most volatile source first, as the table orders it for on-premises and cloud systems.

<a id="tbl-14-2"></a>



Table 14.2: Order of volatility on premises and in the cloud

| Order | On-premises source | Cloud equivalent |
|:---|:---|:---|
| 1 | CPU state and memory | Instance memory |
| 2 | Network connections and running processes | Ephemeral storage and running state |
| 3 | Temporary file systems | Volumes and snapshots |
| 4 | Disk | Logs held by the provider |
| 5 | Remote logging and monitoring data | Organization-level log archive |
| 6 | Physical configuration and archival media | Configuration history and backups |



**Why it is needed.** Memory holds evidence that exists nowhere else — injected code, decrypted payloads, network connections and credentials — and is lost when a system is isolated badly, rebooted or terminated.

The order of volatility often conflicts with containment. Isolating a host through EDR keeps it running and its memory intact, so memory can be collected afterwards; powering it off destroys memory. Terminating a cloud instance destroys memory and ephemeral disks. Containment playbooks, as <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> describes, should therefore capture memory and volatile state before any action that would destroy them, unless the risk of waiting is greater than the value of the evidence, which the incident commander decides.

<a id="sec_14_2_3"></a>

### 14.2.3 Integrity Verification

**Definition.** Integrity verification is the use of cryptographic hashes and other controls to show that evidence has not changed since it was acquired.

**Purpose.** It allows examiners and third parties to trust that analysed copies match the originals.

**What it includes.** Hashing acquired images and files at collection with a current algorithm such as SHA-256; recording the hashes in the chain of custody; verifying hashes before and after analysis; write blockers for physical media; and immutable storage for evidence repositories.

**Why it is needed.** Without verification, a defender cannot answer the question “how do you know this is what you collected?”, and the value of the evidence falls.

Hashing is cheap and should be automatic in collection tools and scripts. For logs, integrity can be shown through the immutable archive and retention locks described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, together with the provider’s own integrity features such as digest files for cloud audit logs. For memory images, which cannot be reproduced because memory changes constantly, the hash proves only that the image has not changed since capture; the collection record must show how and when it was taken.

<a id="sec_14_2_4"></a>

### 14.2.4 Chain of Custody

**Definition.** Chain of custody is the documented, unbroken record of who collected, handled, transferred and stored each item of evidence, when and why.

**Purpose.** It shows that evidence has been controlled throughout its life and could not have been altered without record.

**What it includes.** A unique identifier for each item; description and source; collector, date, time and method; hash values; each transfer between people or locations; storage location; access to it; and its final disposition.

**Why it is needed.** A gap in the chain of custody gives an opposing party grounds to challenge evidence and weakens the credibility of findings with regulators and insurers.

For digital evidence, the chain of custody is best kept in the case management system described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, linked to each evidence item, with automatic entries where collection is automated. The orchestration platform described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> can record collections it performs. Physical items, such as a seized laptop or a till hard drive, need signed paper or electronic forms and sealed bags with tamper-evident labels. Analysts should never move evidence by chat attachment or personal storage, because those transfers leave no reliable record.

<a id="sec_14_2_5"></a>

### 14.2.5 Evidence Storage and Retention

**Definition.** Evidence storage is the secure repository in which acquired evidence is kept, and retention is how long it is kept and how it is disposed of.

**Purpose.** It protects evidence from loss, tampering and unauthorized access for as long as it may be needed.

**What it includes.** A dedicated evidence store, separate from production and from the identity domain that may be compromised; encryption; access restricted to named investigators; immutability or retention locks; logging of access; retention rules aligned with legal holds and limitation periods; and secure deletion when retention ends.

**Why it is needed.** Evidence contains sensitive data — personal data, credentials, intellectual property — and is itself a target. Losing it or keeping it forever both create risk.

Cloud object storage with retention locks in a separate account, such as the forensic accounts of <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a>, makes a good evidence store for most digital evidence. Large disk images may need dedicated storage with sufficient bandwidth for analysis. Legal counsel should set retention: evidence relating to a regulatory notification or possible litigation may need to be kept for years under legal hold, while routine evidence can be deleted after the case and its lessons learned are closed.

**Example.** The reference retailer’s case management platform was extended with an evidence register that creates a custody record for every collection, whether manual or automated, and hashes each item on arrival in the evidence store. The store is an object storage bucket with retention locks in each provider’s forensic account, outside the corporate identity domain and accessible only through the out-of-band accounts described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>. Jump kits at headquarters and the main distribution centre hold write blockers, tamper-evident bags and printed custody forms for physical items.

> [!WARNING]
>
> ### Common Pitfall
>
> Evidence in the chat thread. During a hectic incident, analysts paste log extracts, upload memory dumps to shared drives and pass files in chat. Afterwards nobody can say which copy is original, who handled it or whether it has changed. Provide a single evidence store reachable from the case, make collection tools write to it directly with hashes and custody entries, and make the store the only place from which evidence is analysed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level of evidence handling formality.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Baseline handling for all significant incidents | Default for incidents at severity 2 or above | Low overhead; evidence usable if the case escalates |
> | Full legal-grade handling from the start | Expected litigation, law enforcement or card brand investigation | Strongest evidence; slows early response |
> | Informal handling | Minor incidents with no external interest | Fastest; evidence weak if the incident later proves serious |

<a id="sec-endpoint-memory-cloud-forensics"></a>

## 14.3 Endpoint, Memory and Cloud Forensics

Most forensic work in a modern organization involves endpoints, servers and cloud services. Each has its own evidence, tools and pitfalls. <span data-source="nist-sp-800-86">NIST SP 800-86</span> describes the general process of collection, examination, analysis and reporting; <span data-source="iso-iec-27043">ISO/IEC 27043</span> describes incident investigation principles and processes. This section applies them to endpoint and disk forensics, memory forensics, cloud infrastructure forensics, container and serverless forensics, and SaaS forensics. <a href="#fig-14-3">Figure 14.3</a> shows the collection order for a compromised cloud instance.



<a id="fig-14-3"></a>

![Collection order for a compromised cloud instance](../../assets/diagrams/rendered/ch14-cloud.png)

*Figure 14.3: Collection order for a compromised cloud instance*



<a id="sec_14_3_1"></a>

### 14.3.1 Endpoint and Disk Forensics

**Definition.** Endpoint and disk forensics is the examination of workstations and servers, and of their storage, to reconstruct activity such as program execution, file access, persistence and user actions.

**Purpose.** It establishes how an adversary gained access, what they did on each system and which data they touched.

**What it includes.** Triage collection of key artefacts, such as execution records, event logs, registry hives, scheduled tasks, shell histories and browser data; full disk images where needed; timeline analysis; file system analysis including deleted files; and correlation with EDR telemetry.

**Why it is needed.** EDR telemetry records much activity, but not everything; disk artefacts reveal events before EDR was installed, actions EDR did not record and files the adversary left behind.

Full disk imaging of every affected system is rarely practical. Triage collection of a targeted set of artefacts, done remotely through EDR or a collection tool, answers most questions quickly and scales to dozens of systems. Full images remain appropriate for systems at the heart of an incident, for systems that may be the subject of legal action and for cases where deleted data matters. Disk encryption, now standard on laptops and many servers, means that images must be acquired from the running system or with recovery keys, which the readiness plan should cover.

<a id="sec_14_3_2"></a>

### 14.3.2 Memory Forensics

**Definition.** Memory forensics is the acquisition and analysis of a system’s volatile memory to find running processes, injected code, network connections, credentials and other artefacts that may not exist on disk.

**Purpose.** It detects fileless malware and in-memory techniques, recovers decrypted data and keys, and shows what was running at the moment of collection.

**What it includes.** Memory acquisition through EDR or dedicated tools; hashing and secure storage; analysis with memory forensics frameworks that parse process lists, loaded modules, network sockets, handles and injected regions; and comparison against known-good baselines.

**Why it is needed.** Many modern intrusion techniques — reflective loading, process injection, credential theft from memory — leave little on disk. Without memory, they remain invisible.

Memory acquisition must happen before reboot or shutdown and ideally before containment actions that might change the system’s state. It should use a tool that is already deployed or that can be loaded with minimal footprint, because installing software on a compromised system changes it. Memory images of servers can be tens of gigabytes; network bandwidth and storage should be planned. Point-of-sale memory scraping malware, which reads card data from memory before it is encrypted, is a reminder that memory is often where the most important evidence lives.

<a id="sec_14_3_3"></a>

### 14.3.3 Cloud Infrastructure Forensics

**Definition.** Cloud infrastructure forensics is the collection and analysis of evidence from infrastructure as a service: control-plane audit logs, data access logs, network flow logs, instance memory and volume snapshots.

**Purpose.** It reconstructs what an adversary did with cloud identities and resources, and on cloud workloads.

**What it includes.** Control-plane audit logs from the organization-level log archive; data access logs for storage and databases; flow logs; snapshots of volumes copied to a forensic account; memory capture from running instances through an agent; instance metadata and configuration; and identity and key usage records.

**Why it is needed.** In the cloud, the most important evidence is often in the provider’s logs rather than on any disk, and resources can be destroyed in seconds — by the adversary, by autoscaling or by a responder.

The cloud changes both the opportunities and the risks of forensics. Snapshots can be taken in seconds and copied to an isolated account without touching the running instance; audit logs record every API call; and infrastructure as code records what the environment should look like. But ephemeral resources disappear, autoscaling groups replace unhealthy instances automatically, and evidence held by the provider is available only as far as logging was enabled and retained. <span data-source="nist-ir-8006">NIST IR 8006</span> describes these challenges. Collection procedures should be scripted, run with the read-only and forensic roles described in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a>, and write directly to the forensic account.

<a id="sec_14_3_4"></a>

### 14.3.4 Container and Serverless Forensics

**Definition.** Container and serverless forensics is the collection and analysis of evidence from short-lived workloads such as containers on Kubernetes and serverless functions.

**Purpose.** It reconstructs activity in environments where the workload may exist for minutes and leave no disk behind.

**What it includes.** Kubernetes audit logs; container runtime telemetry from the sensors described in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>; container image provenance from the delivery pipeline; snapshots of node volumes and, where supported, checkpoints of running containers; function invocation and execution logs; and identity usage by workloads.

**Why it is needed.** By the time an alert is investigated, the container may have been rescheduled and its file system discarded. Evidence must be captured continuously or very quickly.

Container forensics relies more on telemetry collected in advance than on artefacts collected afterwards. Runtime sensors record process executions, file writes and network connections in each container; Kubernetes audit logs record API actions; and image provenance and software bills of materials, described in the *Secure Software Delivery Handbook*, show what should have been running. When a running container is suspected, responders can isolate its pod with network policy, prevent rescheduling and capture the node’s state before deleting it.

<a id="sec_14_3_5"></a>

### 14.3.5 SaaS Forensics

**Definition.** SaaS forensics is the collection and analysis of evidence from software-as-a-service applications, mainly their audit logs, sign-in records and data access or export events.

**Purpose.** It establishes what an adversary did inside business applications such as email, collaboration, customer relationship management and finance.

**What it includes.** Audit and sign-in logs exported through provider interfaces; mailbox audit records; file sharing and download events; administrative changes; token and application consent records; and provider support for extended investigations.

**Why it is needed.** SaaS applications hold much of an organization’s most sensitive data, and their evidence exists only in the provider’s systems, for the period and level of detail the licence allows.

SaaS evidence is entirely dependent on prior configuration. If mailbox audit or file access logging was not enabled, or the licence tier keeps logs for only a short period, the evidence never existed. The SaaS logging review in <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> should therefore consider forensic questions — “which records did this account export?” — alongside detection. Exports should be taken early in an incident, because some providers’ retention periods are short and the adversary may have administrative rights to delete logs.

**Example.** The reference retailer added memory capture to its EDR policy for all servers, wrote collection scripts for each cloud provider that snapshot volumes and copy them to the forensic account, capture memory through the EDR agent and export relevant audit logs with hashes, and configured the managed Kubernetes clusters so that responders can cordon a node and checkpoint suspect containers. SaaS audit exports for the five major applications were scripted and tested monthly.

> [!WARNING]
>
> ### Common Pitfall
>
> Rebuild first, ask later. Under pressure to restore service, teams terminate compromised instances or reimage laptops immediately. The adversary’s tools, memory artefacts and timeline vanish, and the organization cannot say how the attacker got in or what they took. Capture memory and snapshots before destructive containment, script it so it takes minutes, and require the incident commander to decide explicitly when evidence is sacrificed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default collection depth for affected systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Triage package plus memory for all affected systems | Default for most incidents | Fast and scalable; deep questions may need follow-up |
> | Full disk and memory images for key systems | Systems at the heart of the incident or under legal scrutiny | Complete evidence; slow, large and costly to analyse |
> | Telemetry only, no host collection | Low-severity cases with complete EDR records | Quickest; misses what EDR did not record |

<a id="sec-mobile-pos-forensics"></a>

## 14.4 Mobile and Point-of-Sale Forensics

Some devices need specialist methods, tools and sometimes accredited examiners. For a retailer, the most important are mobile phones, which carry authentication and business communication, and point-of-sale systems, which handle payment card data. NIST <span data-source="nist-sp-800-101r1">SP 800-101</span> Revision 1 gives guidelines on mobile device forensics, and the PCI Forensic Investigator programme governs investigations of payment card breaches. This section describes mobile device forensics, managed versus personal devices, point-of-sale forensics, payment card breach investigations and store and other specialized systems.

<a id="sec_14_4_1"></a>

### 14.4.1 Mobile Device Forensics

**Definition.** Mobile device forensics is the acquisition and analysis of evidence from smartphones and tablets, including messages, application data, location history and authentication artefacts.

**Purpose.** It establishes whether a mobile device was compromised, how it was used in an attack and what data it held.

**What it includes.** Logical, file system and, where possible, physical acquisition with specialist tools; mobile device management records; application logs and cloud backups; analysis for indicators of compromise, such as malicious profiles or spyware; and the procedures described in NIST <span data-source="nist-sp-800-101r1">SP 800-101</span>.

**Why it is needed.** Phones are authenticators, email clients and messaging platforms. Phishing, session theft and targeted spyware increasingly involve them, and their evidence differs from that of a laptop.

Modern phones are strongly encrypted and locked down, so full acquisition is difficult and often requires the device to be unlocked and specialist commercial tools. For most enterprise cases, the most useful evidence comes from outside the device: mobile device management logs, identity provider sign-ins from the device, application server logs and email platform records. Device acquisition is reserved for cases such as suspected targeted spyware against executives, where specialist firms with current tools should be engaged.

<a id="sec_14_4_2"></a>

### 14.4.2 Managed and Personal Devices

**Definition.** Managed devices are owned or enrolled by the organization and governed by its policies; personal devices are owned by employees and may be used for work under limited controls.

**Purpose.** The distinction determines what the organization may collect and how.

**What it includes.** Mobile device management or application management for work data; policies stating what the organization may access on each kind of device; consent procedures for personal devices; separation of work and personal data through work profiles; and legal review before any collection from a personal device.

**Why it is needed.** Collecting from a personal phone without a lawful basis and consent can breach privacy and employment law, while lacking any access to devices used for work leaves investigations blind.

The safest approach is to keep work data in managed containers or work profiles, so that investigations can collect from them without touching personal data, and to rely on server-side evidence wherever possible. When a personal device must be examined, the employee’s informed consent, legal advice and a narrow scope agreed in writing are essential. The retailer’s managed phone programme for store managers, brought forward after the incident in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>, reduced this problem for the largest group of mobile users.

<a id="sec_14_4_3"></a>

### 14.4.3 Point-of-Sale Forensics

**Definition.** Point-of-sale forensics is the examination of tills, payment terminals, store servers and their networks to determine whether payment card data was compromised and how.

**Purpose.** It establishes whether card data was exposed, for which period and from which locations — the facts on which card brand obligations depend.

**What it includes.** Collection from tills and store servers, often outside normal EDR; memory analysis for scraping malware; review of payment application configuration; network and DNS records from store gateways; terminal integrity checks; and correlation with fraud reports from the acquiring bank.

**Why it is needed.** Point-of-sale systems are a classic target, they often run legacy or specialized software, and the questions they raise — which cards, when, where — have direct financial and contractual consequences.

Where card data is encrypted at the terminal and tokenized, as with point-to-point encryption, tills never see cleartext card data and the scope of a point-of-sale compromise is greatly reduced. Legacy tills that hold card data in memory, like those in the retailer’s last acquired stores in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, remain in full scope. Collection from tills must respect vendor support terms and avoid disrupting trading, so procedures are agreed with the point-of-sale vendor and store operations in advance.

<a id="sec_14_4_4"></a>

### 14.4.4 Payment Card Breach Investigations

**Definition.** A payment card breach investigation is a formal investigation of a suspected compromise of cardholder data, conducted under card brand rules, usually by a PCI Forensic Investigator.

**Purpose.** It determines whether a compromise occurred, its scope and window, and the cards at risk, so that card brands and issuers can act.

**What it includes.** Notification of the acquiring bank; engagement of a PCI Forensic Investigator from the approved list when required; preservation of evidence before the investigator arrives; cooperation with the investigation; reports in the format the programme guide specifies; and remediation and validation afterwards.

**Why it is needed.** Card brand rules and acquiring agreements impose specific obligations; failing to preserve evidence or engage the right investigator can increase fines and liability.

The internal team’s main job in a payment card investigation is preservation: isolating affected systems without destroying evidence, preserving logs and network captures, and documenting everything for the investigator. The investigator determines the scope and reports directly to the card brands as well as to the organization, so the organization does not control the findings. Legal counsel should be involved from the first suspicion, and the notification decisions described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> must be coordinated with the investigation.

<a id="sec_14_4_5"></a>

### 14.4.5 Store and Specialized Systems

**Definition.** Store and specialized systems are devices such as store servers, self-checkout units, handheld scanners, digital signage, building management and warehouse automation that run embedded or vendor-managed software.

**Purpose.** Knowing how to collect evidence from them extends forensic coverage to the whole estate.

**What it includes.** Inventory of device types and their evidence sources; vendor contacts and support terms; collection procedures agreed with vendors; network evidence as a substitute where devices cannot be examined; and specialist support for operational technology.

**Why it is needed.** Adversaries use these devices as footholds precisely because they are poorly monitored and hard to examine.

For many such devices, the network is the best forensic source: flow records and DNS logs from store gateways, as described in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>, show what a device talked to even if the device itself cannot be imaged. Vendor contracts should include cooperation with security investigations, and procedures for removing and preserving storage from embedded devices should be written before they are needed. Store operational technology, which the retailer’s service catalogue in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> deliberately left out of scope for 12 months, needs specialist help.

**Example.** The reference retailer agreed with its point-of-sale vendor a procedure for collecting memory and disk from legacy tills in the acquired stores during closing hours, tested it on a lab till and stored the instructions in the jump kits. Its retainer confirmed that the PCI Forensic Investigator on the panel could attend a store within 48 hours. For mobile devices, investigations rely on mobile device management and identity records, with device acquisition reserved for executives’ phones and performed only by the retainer’s mobile specialists.

> [!WARNING]
>
> ### Common Pitfall
>
> Investigating the tills yourself. Suspecting a card skimming compromise, the team examines and cleans store systems before telling the acquiring bank. When the bank requires a PCI Forensic Investigator, the evidence has changed and the compromise window cannot be established, increasing the cards treated as at risk. Preserve, notify legal counsel and follow card brand rules before remediating payment systems.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle evidence from mobile devices.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Server-side evidence only | Most cases; personal or managed devices | Least intrusive; misses on-device compromise |
> | Work-profile collection on managed devices | Managed programme with separated work data | Targeted and lawful; requires enrolment |
> | Full device acquisition by specialists | Suspected targeted spyware or legal need | Most complete; intrusive, slow and costly |

<a id="sec-forensic-reporting"></a>

## 14.5 Reporting for Legal and Regulatory Use

Forensic findings have value only if they are communicated clearly to the people who must act on them: executives, regulators, insurers, card brands, lawyers and sometimes courts. Forensic reports have particular requirements for accuracy, structure and separation of fact from opinion. <span data-source="iso-iec-27042">ISO/IEC 27042</span> describes the analysis and interpretation of digital evidence and the reporting of results. This section describes forensic report structure, separating fact from interpretation, writing for different audiences, legal privilege and expert testimony, and quality assurance. <a href="#fig-14-4">Figure 14.4</a> shows one forensic report for several audiences.



<a id="fig-14-4"></a>

![One forensic report for several audiences](../../assets/diagrams/rendered/ch14-report-audiences.png)

*Figure 14.4: One forensic report for several audiences*



<a id="sec_14_5_1"></a>

### 14.5.1 Forensic Report Structure

**Definition.** A forensic report is a written account of the evidence examined, the methods used, the findings and the conclusions drawn from them.

**Purpose.** It communicates findings in a form that can be relied upon, checked and, if necessary, defended.

**What it includes.** Scope and questions; summary of findings; evidence examined, with identifiers and hashes; methods and tools with versions; a timeline of events; detailed findings with references to evidence; conclusions; limitations and uncertainty; and appendices with supporting detail.

**Why it is needed.** Decisions about notification, claims and legal action depend on the report, and a poorly structured report invites misinterpretation or challenge.

The report should answer the questions set at the start of the investigation, such as “was personal data accessed?” or “when did access begin?”, directly in its summary. Every finding should trace to evidence items in the register, so that a reviewer can follow the reasoning. Tools and versions matter because results can differ between versions of a parser. A template agreed with legal counsel and the retainer saves time and ensures consistency.

<a id="sec_14_5_2"></a>

### 14.5.2 Separating Fact from Interpretation

**Definition.** Separating fact from interpretation means distinguishing what the evidence shows directly from what the examiner infers from it, and stating the confidence of each inference.

**Purpose.** It lets readers judge the strength of conclusions and prevents opinions from being mistaken for facts.

**What it includes.** Observed facts with evidence references; inferences with the reasoning that supports them; alternative explanations considered; confidence levels; and explicit statements of what could not be determined.

A report states each kind of content differently, as the table shows.

<a id="tbl-14-3"></a>



Table 14.3: How a forensic report states facts, inferences and unknowns

| Content | How it is stated | Example |
|:---|:---|:---|
| Observed fact | With an evidence reference | “Event log entry 4624 at 02:14 UTC shows a sign-in by the service account (item E-12).” |
| Inference | With the reasoning that supports it | “The sign-in likely used a stolen password, because no multi-factor prompt was recorded.” |
| Alternative explanation | With why it was rejected or kept open | “A misconfigured script was considered; no script runs at that time.” |
| Confidence | As a stated level | “High confidence” |
| Unknown | As an explicit statement | “Whether data left the network could not be determined.” |



**Why it is needed.** “The attacker exfiltrated customer data” and “1.2 GB was transferred to an external address from a server holding customer data” are different statements with different consequences. Reports that blur them mislead.

Absence of evidence deserves particular care. “No evidence of data access was found” means something only if the logs that would record such access existed and were examined; if they did not, the report must say that access could not be determined. Regulators increasingly ask exactly this question, and the answer often decides whether a notification is required. The analytic confidence language used in threat intelligence, described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, works well here too.

<a id="sec_14_5_3"></a>

### 14.5.3 Writing for Different Audiences

**Definition.** Writing for different audiences means producing versions or sections of findings suited to executives, technical teams, regulators, insurers and legal counsel.

**Purpose.** It ensures each audience gets what it needs to act without being overwhelmed or misled.

**What it includes.** An executive summary in business terms; a technical report with full detail; input to regulatory notifications in the form the authority requires; information for insurers on cause, scope and costs; and indicators and techniques for detection engineering.

**Why it is needed.** A single technical report rarely serves executives or regulators, while summaries without the technical detail cannot be checked.

All versions must be consistent: an executive summary that says “no customer data was affected” while the technical report says “access could not be determined” creates serious risk. Versions for external parties should be reviewed by legal counsel before release. The crisis communication described in <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> and the notifications described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a> draw on the forensic findings, so the forensic lead should be part of those reviews.

<a id="sec_14_5_4"></a>

### 14.5.4 Legal Privilege and Expert Testimony

**Definition.** Legal privilege protects certain communications with lawyers from disclosure; expert testimony is evidence given by a qualified examiner in legal proceedings.

**Purpose.** Understanding them helps organizations protect sensitive analysis where the law allows and prepare examiners to defend their work.

**What it includes.** Engagement of forensic firms through legal counsel where privilege is sought; labelling and distribution rules for privileged material; separation of privileged analysis from operational records; preparation of examiners for depositions or testimony; and awareness that rules differ between jurisdictions.

**Why it is needed.** Forensic findings may be sought by regulators, litigants and insurers. How the work was commissioned and recorded affects what must be disclosed.

Privilege is a legal question and should be decided by counsel, not by the security team. Courts in several jurisdictions have found that forensic reports commissioned for business purposes are not privileged even when lawyers engaged the firm, so organizations should not assume protection. Regardless of privilege, operational facts recorded in cases and notifications are not hidden. Examiners who may testify need clear notes, reproducible methods and the discipline to state only what the evidence supports.

<a id="sec_14_5_5"></a>

### 14.5.5 Quality Assurance

**Definition.** Forensic quality assurance is the set of practices that ensure methods are suitable, tools are validated and findings are reviewed before release.

**Purpose.** It reduces errors and increases confidence in findings.

**What it includes.** Validated tools and methods, as <span data-source="iso-iec-27041">ISO/IEC 27041</span> describes; peer review of findings and reports; documented procedures; examiner training and proficiency testing; and records of tool versions and settings.

**Why it is needed.** Forensic tools can misparse artefacts and examiners can draw wrong conclusions. Errors in a report given to a regulator or court are costly to correct.

Even a small team can apply proportionate quality assurance: a second examiner reviews the key findings and the timeline before any report leaves the team, tools are tested against known data sets when updated, and procedures are kept in version control. For incidents with external reporting, the retainer’s senior examiner or the internal forensic lead should review the final report.

**Example.** The reference retailer adopted a forensic report template agreed with legal counsel and its retainer, with sections for facts, interpretations with confidence, and limitations. For the distribution centre incident in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, the report stated that 1.2 GB of shipping manifests was transferred to an external hosting provider, that the manifests contained names and addresses of about 85,000 customers, and that no evidence suggested access to payment data, which was not stored on the affected servers; it supported the notifications described in <a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> No evidence of access, no logs to show it. A report states that there is no evidence customer data was accessed, and the organization decides not to notify. Later it emerges that data access logging was not enabled, so access could never have been seen. Reports must state which evidence was available and examined, and say “could not be determined” when the evidence did not exist.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who writes externally relied-upon forensic reports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal team with peer review | Routine cases; regulator accepts internal findings | Fast and cheap; less independent |
> | Retainer firm engaged through counsel | Significant breaches; possible litigation | Independent and experienced; costly; privilege not guaranteed |
> | Accredited investigator by mandate | Card brand or regulator requires it | Required; organization does not control findings |

<a id="sec-forensics-worked-example"></a>

## 14.6 Worked Example — Preserving Evidence in a Cloud Breach

**Context and constraints.** Three months after the cloud collection procedures were drilled, a detection for instance role credentials used from outside the primary cloud fired at 10:15 on a weekday. The credentials belonged to a virtual machine in an autoscaling group that ran an internal supplier reporting application. Within minutes the analyst saw that the credentials had been used from a hosting provider to list storage buckets and to read objects in a bucket holding supplier price files and contact details of supplier staff. The likely cause was a server-side request forgery flaw that let the application fetch the instance metadata service. The application had three instances; any of them could have been abused. The incident was declared at level 2.

**Alternatives considered.** Three approaches were compared for the first hour.

<a id="tbl-14-4"></a>



Table 14.4: Options considered for the first hour of the cloud breach

| Option | Approach | Main drawback |
|:---|:---|:---|
| Terminate and redeploy at once | Kill all instances, rotate role, redeploy patched image | Fastest containment; loses memory, disks and the entry evidence |
| Preserve then contain | Detach instances from autoscaling, capture memory, snapshot volumes, then isolate and revoke | About 30 minutes of continued exposure unless credentials are revoked first |
| Wait for the retainer | Contain credentials only, leave instances for the retainer’s examiners | Retainer on site within 24 hours; ephemeral evidence lost meanwhile |



**Outcome.** The incident commander chose to preserve then contain, with one change: the role’s active sessions were revoked first, through a deny policy on sessions issued before that time, because revocation does not destroy instance evidence. The responder then ran the collection script using the forensic role: it set termination protection and detached each instance from the autoscaling group, captured memory through the EDR agent, snapshotted the root and data volumes, copied the snapshots to the forensic account with hashes and opened custody records in the case. Audit, data access and flow logs for the period were exported from the log archive. Only then were the instances isolated with a security group allowing traffic only to the forensic account. Collection took 26 minutes for three instances. <a href="#fig-14-5">Figure 14.5</a> illustrates preserving evidence before containment in the cloud breach.



<a id="fig-14-5"></a>

![Preserving evidence before containment in the cloud breach](../../assets/diagrams/rendered/ch14-breach.png)

*Figure 14.5: Preserving evidence before containment in the cloud breach*



**Costs and measures.** Analysis took about 12 person-days internally and about 20 retainer hours for independent review. Memory from one instance showed the web application making requests to the metadata service and an attacker’s reconnaissance commands run through a second flaw; the other two instances were clean. Data access logs showed that 214 objects were read, containing contact details of about 1,300 supplier staff; no customer or payment data was in the bucket. The report stated these facts, the entry method and the window of nine days, and supported a notification to the supervisory authority and to the affected suppliers. The application was fixed, the instance metadata service was restricted to the version that requires session tokens across all 42 accounts, and a detection for direct metadata requests from web processes was added.

**Failure scenario.** The collection script ran correctly, but a fourth instance had been launched and terminated by the autoscaling group six days earlier during a traffic spike, before anyone knew of the incident. Data access logs showed reads from its credentials too, but its disks and memory were gone, so whether the attacker had also used it to reach other systems could not be determined from the host. The report said so. Flow logs, which were kept for 13 months in the data lake, showed that the instance had connected only to the bucket and the hosting provider, which narrowed but did not close the question. The retailer configured its autoscaling groups to snapshot volumes of terminated instances in production accounts for 14 days and added “instances that no longer exist” to its cloud scoping checklist.

> [!NOTE]
>
> ### Review Checklist — Digital Forensics
>
> - □ A forensic readiness plan names the questions each likely incident must answer and the evidence that answers them.
> - □ Each crown jewel has known evidence sources, retention periods and tested collection procedures.
> - □ Memory and volatile state are captured before containment actions that would destroy them.
> - □ Evidence is hashed at collection, kept in an isolated store with retention locks and tracked in a chain of custody.
> - □ Cloud collection is scripted, uses dedicated forensic roles and writes to a forensic account.
> - □ Container and SaaS evidence depends on telemetry configured in advance, and its gaps are known.
> - □ Mobile collection follows agreed rules for managed and personal devices.
> - □ Payment card incidents follow card brand rules, preserve evidence and involve legal counsel from the start.
> - □ Forensic reports separate facts, interpretation and uncertainty, and say what could not be determined.
> - □ Findings are peer reviewed before external use, and retainer and accredited investigators are contracted in advance.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Forensic readiness, the ability to collect credible evidence quickly and at reasonable cost, is mostly decided before the incident.
- Evidence is only useful if its integrity can be shown, through handling and chain of custody.
- Endpoints, servers and cloud services each have their own evidence, tools and pitfalls.
- Mobile phones and point-of-sale devices need specialist methods and sometimes accredited examiners.
- Forensic findings have value only when they are reported clearly to executives, regulators, insurers and card brands.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  How should forensic capability be sourced (<a href="#sec-forensic-readiness">Section 14.1</a>)?
2.  How formal should evidence handling be from the start of an incident (<a href="#sec-evidence-handling">Section 14.2</a>)?
3.  What default collection depth suits affected systems (<a href="#sec-endpoint-memory-cloud-forensics">Section 14.3</a>)?
4.  How should evidence from mobile devices be handled (<a href="#sec-mobile-pos-forensics">Section 14.4</a>)?
5.  In the cloud breach, why could some questions not be answered from the hosts, and how did the report deal with the gap (<a href="#sec-forensics-worked-example">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- ISO/IEC 27037:2012. *Information technology — Security techniques — Guidelines for identification, collection, acquisition and preservation of digital evidence*.
- ISO/IEC 27041:2015. *Guidance on assuring suitability and adequacy of incident investigative method*.
- ISO/IEC 27042:2015. *Guidelines for the analysis and interpretation of digital evidence*.
- ISO/IEC 27043:2015. *Incident investigation principles and processes*.
- Kent, K., Chevalier, S., Grance, T. and Dang, H. *Guide to Integrating Forensic Techniques into Incident Response*. NIST SP 800-86, 2006.
- Ayers, R., Brothers, S. and Jansen, W. *Guidelines on Mobile Device Forensics*. NIST SP 800-101 Revision 1, 2014.
- Brezinski, D. and Killalea, T. *Guidelines for Evidence Collection and Archiving*. RFC 3227, 2002.
- NIST Cloud Computing Forensic Science Working Group. *NIST Cloud Computing Forensic Science Challenges*. NIST IR 8006, 2020.
- PCI Security Standards Council. *PCI Forensic Investigator (PFI) Program Guide*.
- Carvey, H. *Investigating Windows Systems*. Academic Press, 2018.
- Ligh, M. H., Case, A., Levy, J. and Walters, A. *The Art of Memory Forensics*. Wiley, 2014.

<!-- /library -->

---

← [13. Automation and Orchestration](ch13-automation-orchestration.md) · [Contents](../../README.md) · [15. Containment, Eradication and Recovery](ch15-containment-eradication-recovery.md) →
