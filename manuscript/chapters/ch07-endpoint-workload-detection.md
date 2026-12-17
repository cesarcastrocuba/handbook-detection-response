← [6. Detection Engineering](ch06-detection-engineering.md) · [Contents](../../README.md) · [8. Identity Threat Detection and Response](ch08-identity-threat-detection.md) →

<a id="sec-endpoint-workload-detection"></a>

# 7. Endpoint and Workload Detection

Most intrusions eventually run code somewhere: on an employee’s laptop, a server, a till in a store or a container in a cluster. Endpoints and workloads are therefore where many of the most reliable detections live, because that is where adversaries execute tools, steal credentials, persist and move on. They are also where responders take some of their most effective containment actions, such as isolating a host or killing a process. This chapter describes the architecture of endpoint detection and response, the behavioural detections that make it effective, the special case of store and point-of-sale endpoints, detection on Linux servers and container runtimes, and the correlation across endpoints, identity, network and cloud that is often called extended detection and response. It builds on the telemetry architecture in [Section 14.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1), complements the platform security controls of the *Security Architecture Handbook* and picks up the runtime detection hand-off described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch18-container-and-kubernetes-delivery-security.md#sec-runtime-handoff).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Endpoint protection is deployed, but nobody knows which devices it misses or whether its detections are tuned.
> - Store systems, tills or other special-purpose devices run without endpoint visibility.
> - Linux servers and container platforms are monitored for performance but not for security.
> - Endpoint alerts are investigated in isolation from identity and cloud events.
> - A product decision on endpoint detection and response or extended detection is pending.

> [!TIP]
>
> ### Key Takeaway
>
> Deploy endpoint and workload sensors across every class of device that can run adversary code, including stores and containers; measure their health per device; write behavioural detections for the techniques in the threat profile; treat special-purpose devices such as tills with tailored controls and detections; and correlate endpoint telemetry with identity, network and cloud signals so that analysts see one story, not scattered alerts.

<a id="sec-edr-architecture"></a>

## 7.1 Endpoint Detection and Response Architecture

Endpoint detection and response (EDR) platforms combine a sensor on each device with a back end that stores telemetry, runs detections and allows remote investigation and response. Their architecture determines what can be seen, how fast and with what impact on the devices. This section describes the components, deployment and coverage, health monitoring, response capabilities and the protection of the sensors themselves.



<a id="fig-7-1"></a>

![Endpoint detection and response architecture](../../assets/diagrams/rendered/ch07-edr.png)

*Figure 7.1: Endpoint detection and response architecture*



<a id="sec_7_1_1"></a>

### 7.1.1 Components of an EDR Platform

**Definition.** An EDR platform is a system of sensors on endpoints and a central service that collects endpoint telemetry, detects malicious behaviour and supports investigation and response.

**Purpose.** EDR gives security operations deep visibility into what runs on devices and the ability to act on them remotely.

**What it includes.** A sensor that records process, file, registry, network, module and memory events and enforces prevention policies; a cloud or on-premises back end that stores telemetry and runs detections; investigation tools such as process trees and timelines; remote response actions; integration with the SIEM, identity and automation; and management of policies and sensor versions.

**Why it is needed.** Antivirus based on file signatures catches known malware but misses the hands-on-keyboard activity, living-off-the-land techniques and fileless attacks that characterize modern intrusions.

EDR products differ in the depth of telemetry they keep, how long they keep it, how open their data is and how they combine prevention and detection. For detection engineering, the important questions are whether raw telemetry can be queried and exported to the organization’s own data platforms, as described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, and whether custom detections can be written and managed as code, as described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>. A platform that offers only its vendor’s detections and alerts limits the organization’s ability to cover its own threat profile.

<a id="sec_7_1_2"></a>

### 7.1.2 Deployment and Coverage

**Definition.** EDR coverage is the share of devices that can run adversary code and have a healthy, correctly configured sensor.

**Purpose.** Coverage determines where endpoint detection and response is possible; uncovered devices are blind spots.

**What it includes.** An inventory of device classes: laptops, desktops, servers, virtual machines, cloud instances, store systems, kiosks and special-purpose devices; sensor support per operating system; deployment through device management; coverage measured against the asset inventory; and exceptions with compensating controls.

**Why it is needed.** Adversaries seek uncovered devices. An intrusion often starts or hides on the one server or device class without a sensor.

Coverage must be measured against an independent inventory, not against the EDR console, which only knows about devices that already have a sensor. Comparing the asset inventory, directory, cloud inventories and network discovery with the EDR’s device list reveals the gaps. Coverage should be reported per device class and per business unit, because averages hide concentrated gaps, as the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example) observed for the acquired stores.

<a id="sec_7_1_3"></a>

### 7.1.3 Sensor Health

**Definition.** Sensor health is the state of each EDR sensor: running, reporting, up to date, correctly configured and not tampered with.

**Purpose.** Health monitoring ensures that devices shown as covered actually deliver telemetry and enforce policy.

**What it includes.** Heartbeat and last-seen time per device; sensor version; policy assignment; telemetry volume; errors and crashes; tamper alerts; and devices in reduced functionality modes because of compatibility problems.

**Why it is needed.** Sensors stop working for many reasons: operating system updates, conflicts with other software, network changes or deliberate tampering. A sensor that has not reported for weeks is no better than none.

Health should be monitored per device, with alerts when a device that should report stops. For critical servers and crown jewels, silence should be alerted within minutes; for laptops, which go offline legitimately, longer windows are appropriate. Reduced functionality modes, in which a sensor runs with limited capabilities after an incompatible update, deserve particular attention because they appear healthy in summary views.

<a id="sec_7_1_4"></a>

### 7.1.4 Response Capabilities

**Definition.** EDR response capabilities are the actions responders can take remotely on endpoints through the platform.

**Purpose.** Remote response shortens containment from hours to minutes and allows evidence collection without physical access.

**What it includes.** Network isolation of a device while keeping its connection to the EDR back end; killing processes; quarantining files; collecting files, memory and forensic artefacts; running scripts; blocking hashes or behaviours across the fleet; and restoring devices from isolation.

**Why it is needed.** Many intrusions spread within hours. The ability to isolate a device immediately, wherever it is, is one of the most effective containment controls available.

Response capabilities are also high-risk: an adversary or insider with access to the EDR console can run scripts on every device. Access should follow privileged access practices, with strong authentication, least privilege by role and logging of every action. Pre-authorized actions, as defined in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> for the MDR provider, should be configured as roles in the platform so that each party can take exactly the actions it is authorized to take.

<a id="sec_7_1_5"></a>

### 7.1.5 Protecting the Sensor

**Definition.** Sensor protection is the set of measures that prevent adversaries from disabling, evading or tampering with endpoint sensors.

**Purpose.** Protection keeps the sensor working when it matters most: when an adversary with privileges is on the device.

**What it includes.** Tamper protection that requires a token or central approval to uninstall or reconfigure the sensor; detection of attempts to stop or unload the sensor; detection of vulnerable drivers used to disable security tools; monitoring of sensor silence; and protection of the management console.

**Why it is needed.** Ransomware operators and other adversaries routinely try to disable endpoint security before acting, a behaviour ATT&CK; describes under impairing defences.

Bring-your-own-vulnerable-driver attacks, in which adversaries load a legitimately signed but vulnerable driver to gain kernel access and terminate security processes, have become common in ransomware operations. Defences include driver blocklists, detections for loading known vulnerable drivers and alerts when sensors go silent on multiple devices at once. A sudden loss of sensors across many devices should be treated as a potential incident, not a technical fault, until proven otherwise.

**Example.** The reference retailer’s EDR platform reported 97 percent coverage. Comparing it with the asset inventory, directory and cloud inventories showed that the figure covered corporate laptops and Windows servers well but missed most Linux servers, about 60 cloud instances created outside the standard images and nearly all store systems in the acquired chain. Sensor health was not monitored per device; 4 percent of devices shown as covered had not reported for more than 30 days.

> [!WARNING]
>
> ### Common Pitfall
>
> Coverage from the console. The EDR console reports high coverage because it counts the devices it knows, which are the devices with sensors. Servers, cloud instances and store devices without sensors are invisible to it. Measure coverage against independent inventories, by device class and business unit, and monitor per-device health.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much endpoint telemetry to keep beyond the EDR platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | EDR platform only | Platform retention meets investigation needs | Simple; limited by vendor retention and query features |
> | Alerts and selected events to SIEM | Correlation with other sources needed | Correlated detections; more ingest cost |
> | Full telemetry to data lake | Long investigations and hunting at scale | Long history; storage and pipeline effort |

<a id="sec-endpoint-behavioural-detections"></a>

## 7.2 Behavioural Detections

EDR platforms come with vendor detections, but their value for a specific organization depends on custom behavioural detections built for its threat profile and tuned for its environment. This section describes the main families of endpoint behaviours worth detecting: execution, credential access, persistence, lateral movement and ransomware precursors.

<a id="sec_7_2_1"></a>

### 7.2.1 Execution and Living off the Land

**Definition.** Living-off-the-land execution is the adversary’s use of legitimate system tools, such as scripting engines, administrative utilities and built-in binaries, to execute malicious actions.

**Purpose.** Detecting it catches adversaries who avoid dropping custom malware.

**What it includes.** Script interpreters launched by unusual parents, such as office applications or browsers; encoded or obfuscated command lines; built-in binaries used to download or execute code; execution from user-writable directories; and administrative tools run by accounts that do not normally use them.

**Why it is needed.** Many intrusions use only built-in tools. Signature-based detection sees nothing malicious.

The key to precise detection is context: parent and child process relationships, the account, the device role and the frequency in the environment. An encoded scripting command run by a deployment tool on a server may be routine; the same command launched by a spreadsheet on a finance laptop is not. Baselines of normal process relationships per device class, built from historical telemetry in the data lake, help separate the two.

<a id="sec_7_2_2"></a>

### 7.2.2 Credential Access

**Definition.** Credential access detections identify attempts to obtain passwords, hashes, tokens or keys from endpoints.

**Purpose.** They catch adversaries at a step that most intrusions require and that enables lateral movement and privilege escalation.

**What it includes.** Access to the memory of credential subsystems; dumping of credential stores and registry hives; extraction of browser-stored passwords and session cookies; theft of cloud and developer tokens from configuration files; and use of known credential theft tools.

**Why it is needed.** Stolen credentials let adversaries move as legitimate users, after which detection becomes much harder.

Credential access is among the highest-value detection areas because legitimate software rarely performs these actions. Session cookie and token theft deserves growing attention: with phishing-resistant authentication making password theft less useful, adversaries increasingly steal session tokens from browsers and developer tools. Detections on endpoints should be paired with identity detections for token replay, described in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>.

<a id="sec_7_2_3"></a>

### 7.2.3 Persistence

**Definition.** Persistence detections identify mechanisms adversaries use to maintain access across restarts and credential changes.

**Purpose.** They find footholds that would otherwise survive containment and allow re-entry.

**What it includes.** New services and scheduled tasks; changes to start-up locations; new local accounts; installation of remote access tools; web shells on servers; changes to authentication components; and implants in firmware or boot processes.

**Why it is needed.** Eradication fails if persistence is missed, and adversaries return after the incident is declared closed.

Persistence detections tend to produce benign true positives, because legitimate software installs services and tasks constantly. Precision improves when detections focus on unusual combinations, such as a scheduled task created by a script interpreter that runs a binary from a temporary directory, and when software deployment tools are identified so their actions can be distinguished. Remote access tools deserve their own detection and an inventory of approved ones, because adversaries increasingly use commercial remote administration software, as the campaign in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> showed.

<a id="sec_7_2_4"></a>

### 7.2.4 Lateral Movement

**Definition.** Lateral movement detections identify an adversary’s movement from one system to another using stolen credentials or remote execution techniques.

**Purpose.** They detect the spread of an intrusion before it reaches crown jewels.

**What it includes.** Remote service creation and execution; remote management protocols used from unusual sources; remote desktop sessions between workstations; administrative share access; use of the same account across many hosts in a short time; and connections from workstations to servers they do not normally reach.

**Why it is needed.** Lateral movement is the bridge from initial access to impact. Detecting it buys time before ransomware or data theft.

Lateral movement is often best detected by correlating endpoint and identity events, which is why it features prominently in risk-based alerting and extended detection. A single remote execution is common; the same account performing remote execution on ten servers in fifteen minutes, from a workstation that has never done so, is not. Network segmentation designed in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-segmentation) also simplifies detection, because connections across segments that should not talk become high-signal events.

<a id="sec_7_2_5"></a>

### 7.2.5 Ransomware Precursors

**Definition.** Ransomware precursors are the actions that commonly precede encryption, such as disabling defences, deleting backups and staging tools.

**Purpose.** Detecting precursors gives responders a chance to contain before encryption.

**What it includes.** Deletion of volume shadow copies and backup catalogues; stopping of backup and database services; disabling of security tools; mass changes to group policy; deployment of tools to many hosts through management systems; and large-scale file renaming or entropy changes.

**Why it is needed.** Once encryption starts, response becomes recovery. Precursors often appear hours before.

Precursor detections should be among the highest severity and, for some, linked to automatic containment. Deleting shadow copies on a server is rarely legitimate; when combined with disabling a security tool on the same host, it justifies immediate isolation under pre-authorized actions. <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> describes how such automation can be designed safely, and <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> covers containment decisions when an intrusion is advanced.

**Example.** The reference retailer’s detection engineers built 18 custom endpoint detections for priority techniques, including credential access from memory, scheduled tasks created by script interpreters, remote administration tools outside the approved list and shadow copy deletion. Baselines of normal parent and child process relationships for each device class were computed weekly from the data lake. Precursor detections on servers were configured for automatic isolation, with an exception list for backup servers whose own maintenance deletes snapshots.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the vendor’s verdict. The EDR blocks a known malicious file and closes the alert as prevented. Nobody asks how the file got there or what else the adversary did. Treat prevented threats on valuable systems as indicators of an intrusion to investigate, and write behavioural detections for what comes before and after.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when endpoint detections trigger automatic containment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Never automatic | Low confidence in detections; fragile systems | No disruption from false positives; slower containment |
> | Automatic for high-confidence precursors | Validated, precise detections; pre-authorized actions | Containment in seconds; occasional disruption |
> | Automatic for broad categories | Very high threat tempo; resilient systems | Fastest; higher risk of business disruption |

<a id="sec-store-pos-endpoints"></a>

## 7.3 Store and Point-of-Sale Endpoints

Retailers run large numbers of endpoints outside the data centre: tills, store servers, self-checkout machines, kiosks, handheld scanners and back-office computers. They are physically exposed, often managed by suppliers, constrained in what software they can run and critical to sales. This section describes how to approach detection on these devices.



<a id="fig-7-2"></a>

![Store endpoints, their constraints and detection points](../../assets/diagrams/rendered/ch07-store.png)

*Figure 7.2: Store endpoints, their constraints and detection points*



<a id="sec_7_3_1"></a>

### 7.3.1 The Store Estate

**Definition.** The store estate is the set of computing devices and networks in retail stores, including tills, store servers, payment terminals, self-checkout, kiosks, handhelds and back-office systems.

**Purpose.** Understanding the estate is the basis for deciding where and how to detect threats in stores.

**What it includes.** Device types, operating systems and versions; who manages each device, the retailer or a supplier; network segments; connections to central systems; payment data flows; physical exposure; and constraints on installing software.

**Why it is needed.** Stores have been the target of major retail breaches, through memory-scraping malware on tills and through supplier remote access. They are also part of the store ransomware scenario.

The store estate is often more diverse than the corporate estate, particularly after acquisitions. Tills may run specialized versions of desktop operating systems, embedded operating systems or Linux; payment terminals are usually closed devices managed by the payment provider or acquirer. Detection strategy must start from this inventory: which devices can host a sensor, which can only be monitored from the network, and which are outside the organization’s control.

<a id="sec_7_3_2"></a>

### 7.3.2 Constraints on Store Devices

**Definition.** Store device constraints are the technical, contractual and operational limits on deploying and running security software on store devices.

**Purpose.** Recognizing constraints leads to detection designs that work in stores rather than ones that fail on deployment.

**What it includes.** Limited processing power and memory; vendor certification of till software that may be voided by additional software; limited bandwidth to stores; long update cycles; devices managed by suppliers; operating systems at or near end of support; and the need to keep sales running.

**Why it is needed.** Deploying a corporate EDR configuration to tills without testing can slow transactions or break certified configurations during trading.

Constraints are negotiable but must be negotiated. Till vendors increasingly support EDR sensors in certified configurations, and contracts can require support for security monitoring. Where a full sensor is not possible, lighter options include application allow-listing with logging, operating system audit logs forwarded to the store server, and network monitoring at the store gateway. Any change must be tested in a lab store and rolled out in waves outside peak periods.

<a id="sec_7_3_3"></a>

### 7.3.3 Application Allow-Listing

**Definition.** Application allow-listing permits only approved software to run on a device and logs or blocks everything else.

**Purpose.** On fixed-function devices such as tills, allow-listing is both a strong preventive control and a high-signal detection source.

**What it includes.** An approved set of executables, scripts and libraries defined by signature, path or hash; audit mode that logs violations without blocking; enforcement mode that blocks them; a process for updates from the till vendor; and forwarding of violation events to the SIEM.

**Why it is needed.** Tills run a small, stable set of software. Anything else running on them is suspicious, which makes violations an unusually precise signal.

NIST SP 800-167 describes application allow-listing in detail. On fixed-function devices, allow-listing violations have high precision: after the initial tuning in audit mode, almost every violation is either an unannounced vendor change or an attack. Moving from audit to enforcement mode should follow the same waves as other store changes, with the till vendor’s update process integrated so that legitimate updates are approved before they arrive.

<a id="sec_7_3_4"></a>

### 7.3.4 Payment Data and Memory Scraping

**Definition.** Memory scraping is the theft of payment card data from the memory of till software while it is being processed, before encryption.

**Purpose.** Understanding memory scraping clarifies when it is a threat and which detections matter.

**What it includes.** Malware that reads the memory of till processes and searches for card data patterns; exfiltration through store servers or direct connections; point-to-point encryption (P2PE) validated under the PCI Security Standards Council’s standard, which encrypts card data in the terminal so that tills never see it; and detections for processes reading till process memory and for unusual outbound connections.

**Why it is needed.** Memory scraping caused some of the largest retail breaches of the past two decades. P2PE removes the data the malware seeks, but not every store has it, and the same access is used for other goals.

Where validated P2PE is in place, memory scraping on tills finds no card data, and the till falls largely out of PCI DSS scope. Where it is not — in older stores, acquired chains during migration or specialized sales channels — tills process card data in memory and remain an attractive target. Even with P2PE, an adversary on a till can steal loyalty or gift card numbers, tamper with prices or stage ransomware. Detecting processes that read the memory of till software, and tills that connect anywhere except their store server and payment endpoints, remains valuable.

<a id="sec_7_3_5"></a>

### 7.3.5 Supplier-Managed Store Devices

**Definition.** Supplier-managed store devices are devices in stores whose software and configuration are maintained by external suppliers, often through remote access.

**Purpose.** Managing detection on these devices extends visibility to an important attack path.

**What it includes.** Contracts requiring logging, security monitoring support and notification of incidents; supplier remote access through the organization’s gateway with session logging; an inventory of supplier tools on store devices; detection of unapproved remote access tools; and joint incident procedures.

**Why it is needed.** Supplier remote access has been the entry point for several major retail breaches and was the path in the campaign described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>.

The supplier access gateway designed in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture) gives a single point where supplier sessions can be logged and analysed. Detections there — sessions at unusual hours, from unusual locations, to unusual stores or by accounts that have been dormant — complement endpoint detections on the devices themselves. Unapproved remote access tools, such as the one found in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>’s hunt, should be detected on store devices and the network.

**Example.** The reference retailer’s own stores ran tills with validated P2PE terminals and EDR sensors certified by the till vendor. The acquired chain’s 40 stores were being migrated in three tranches; the first two had moved to the retailer’s store template, but the last tranche of 14 stores still ran the acquired chain’s older tills, which processed card data in memory and had no EDR, until their planned migration five months later. These stores became the subject of the worked example in section 7.6.

> [!WARNING]
>
> ### Common Pitfall
>
> The corporate configuration in the store. A corporate EDR policy is pushed to tills during trading without lab testing. Transactions slow, a till vendor withdraws support, and the stores demand the sensor’s removal. Test every store change in a lab store with the till vendor, roll out in waves outside peak periods, and design detections for the device’s real constraints.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the detection approach for fixed-function store devices.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full EDR sensor | Vendor-certified support; adequate device resources | Deep visibility and response; certification and testing effort |
> | Allow-listing with logging | Constrained devices; stable software set | High-precision signal and prevention; limited investigation depth |
> | Network monitoring only | No software can be installed | No device impact; sees only network behaviour |

<a id="sec-linux-container-runtime"></a>

## 7.4 Linux and Container Runtime

Much of a modern retailer’s online business runs on Linux servers and containers in managed Kubernetes clusters. These workloads are often monitored thoroughly for performance and barely at all for security. This section describes detection on Linux hosts, container runtime security, Kubernetes audit signals, cloud workload sensors and the hand-off from delivery to runtime.



<a id="fig-7-3"></a>

![Detection layers for Linux hosts and container workloads](../../assets/diagrams/rendered/ch07-runtime.png)

*Figure 7.3: Detection layers for Linux hosts and container workloads*



<a id="sec_7_4_1"></a>

### 7.4.1 Linux Host Detection

**Definition.** Linux host detection is the collection and analysis of security events from Linux servers, such as process execution, file changes, network connections and authentication.

**Purpose.** It extends endpoint detection to the servers that run many crown jewels.

**What it includes.** EDR sensors for Linux; the kernel audit subsystem; sensors based on extended Berkeley Packet Filter (eBPF) programs; authentication logs; file integrity monitoring of sensitive paths; and detections for web shells, reverse shells, cryptocurrency miners, credential theft and persistence through cron or systemd.

**Why it is needed.** Linux servers are common targets for initial access through exposed services and for persistence, and are often less monitored than Windows estates.

eBPF-based sensors have become a common way to observe Linux systems with limited overhead and without kernel modules. They can record process execution, file access and network activity in detail, and many EDR and runtime security products use them. Detections for Linux follow the same principles as for Windows — behaviour, context and baselines — but the behaviours differ: an interactive shell spawned by a web server process is one of the most reliable signs of exploitation.

<a id="sec_7_4_2"></a>

### 7.4.2 Container Runtime Security

**Definition.** Container runtime security is the detection of malicious or anomalous behaviour inside running containers.

**Purpose.** It catches exploitation and misuse of containerized workloads that build-time controls cannot prevent.

**What it includes.** Sensors that observe system calls and process activity per container; detections for shells in containers, unexpected processes, writes to read-only paths, privilege escalation attempts and container escape techniques; context from the orchestrator such as namespace, workload and image; and integration with the SIEM. Falco, a graduated Cloud Native Computing Foundation project, is a labelled example of an open-source runtime detection engine with a rule language for such behaviours.

**Why it is needed.** Containers built from minimal, signed images still run code that can be exploited. Runtime detection is the last layer.

Containers simplify detection in one important way: they are supposed to be immutable and to run a small, known set of processes. A shell, a package manager or a compiler running in a production container is almost always suspicious. Runtime detections can therefore be precise if workloads follow the hardening practices described in the *Secure Software Delivery Handbook*: minimal images, read-only file systems and non-root users.

<a id="sec_7_4_3"></a>

### 7.4.3 Kubernetes Audit Signals

**Definition.** Kubernetes audit signals are the records of requests to the cluster’s API server, showing who did what to which resources.

**Purpose.** They reveal attacks on the orchestration layer itself, such as creating privileged pods or stealing service account tokens.

**What it includes.** API server audit logs with appropriate policy levels; events such as creation of privileged or host-mounted pods, execution into running containers, changes to role bindings, access to secrets and creation of workloads in system namespaces; managed Kubernetes provider logs; and admission controller decisions.

**Why it is needed.** An adversary who controls the cluster API controls every workload in it. Many cluster attacks leave traces only in the audit log.

Audit logs can be voluminous, so the audit policy should record request metadata for most resources and full detail only for sensitive ones, such as secrets and role bindings. Admission controller decisions, described in the *Secure Software Delivery Handbook*, are useful detection signals: repeated denials of privileged pods from a service account that normally deploys ordinary workloads may indicate an adversary probing.

<a id="sec_7_4_4"></a>

### 7.4.4 Cloud Workload Sensors

**Definition.** Cloud workload sensors are agents or agentless mechanisms that provide security visibility into virtual machines, containers and serverless functions in cloud environments.

**Purpose.** They extend workload detection to ephemeral and managed compute where traditional agents are hard to deploy.

**What it includes.** Agents baked into machine images; daemon sets in Kubernetes clusters; agentless scanning of disk snapshots for vulnerabilities and malware; runtime protection for serverless functions where available; and integration with cloud provider threat detection services.

**Why it is needed.** Cloud workloads are created and destroyed constantly. Agents installed manually miss most of them.

Sensors should be part of the golden images and cluster templates, so that every new workload is covered by default, in line with the paved road approach of the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads). Coverage measurement must handle ephemerality: rather than counting hosts, measure the share of running workload hours covered by a sensor. <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a> describes cloud control plane detection, which complements workload sensors.

<a id="sec_7_4_5"></a>

### 7.4.5 The Hand-Off From Delivery to Runtime

**Definition.** The delivery-to-runtime hand-off is the transfer of knowledge about a workload’s expected behaviour from the teams that build it to the teams that monitor it.

**Purpose.** The hand-off lets runtime detections distinguish expected from unexpected behaviour precisely.

**What it includes.** Software bills of materials and image provenance; expected processes, network destinations and file paths; deployment events; runtime policies generated from build information; and the routing of runtime findings back to delivery teams.

**Why it is needed.** Runtime detection without knowledge of what a workload should do produces either noise or blind spots.

The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch18-container-and-kubernetes-delivery-security.md#sec-runtime-handoff) describes the hand-off from the delivery side. From the detection side, the most valuable inputs are the expected process set and network destinations for each workload, which turn generic runtime rules into precise allow-list style detections, and deployment events, which explain sudden changes. Runtime findings should flow back to the owning team through the same channels as other vulnerabilities and defects, so that a container repeatedly flagged for writing to its file system is fixed in its image rather than excluded in the detection.

**Example.** The reference retailer’s checkout platform ran on managed Kubernetes with a runtime sensor deployed by the platform team, producing fewer than five alerts a month. Linux virtual machines outside the clusters, about 140 of them, had no security sensor. The detection engineering team added EDR sensors to the standard Linux images, enabled Kubernetes audit logging at metadata level with full detail for secrets and role bindings, and wrote detections for shells in production containers, execution into pods and privileged pod creation, using the expected process sets supplied by the delivery teams.

> [!WARNING]
>
> ### Common Pitfall
>
> Watched for latency, blind to intrusion. Linux servers and clusters have rich performance monitoring, so teams assume they are observed. No security telemetry is collected, and a web shell runs for weeks. Add security sensors to standard images and cluster templates, collect Kubernetes audit logs, and measure coverage by workload hours.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to monitor container workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Host-level EDR only | Few clusters; limited container expertise | Some visibility; little container context |
> | Dedicated runtime security sensor | Production clusters running crown jewels | Container-aware detections; another tool to operate |
> | Runtime sensor plus delivery-supplied expectations | Mature delivery practices with SBOM and provenance | Precise detections; depends on delivery data quality |

<a id="sec-xdr-correlation"></a>

## 7.5 Extended Detection and Correlation

Endpoint signals become far more powerful when combined with identity, network, email and cloud signals. The combination is often marketed as extended detection and response (XDR). Whether bought as a product or built on a SIEM and data lake, the underlying need is the same: correlate signals across domains into one view of an incident. This section describes what correlation requires and how to achieve it.

<a id="sec_7_5_1"></a>

### 7.5.1 What Extended Detection Means

**Definition.** Extended detection and response is the correlation of detection signals and telemetry across endpoints, identity, email, network and cloud to detect and respond to incidents as wholes rather than as isolated alerts.

**Purpose.** XDR approaches reduce the work of manually linking related alerts and reveal attacks that span domains.

**What it includes.** Ingestion of signals from several domains; entity resolution across them; correlation rules and models that link signals into incidents; unified investigation views; and response actions across domains, such as isolating a device and revoking a user’s sessions together.

**Why it is needed.** Intrusions cross domains: a phishing email leads to a session on a laptop, credential theft, a cloud console sign-in and data access. Seen separately, each signal may look minor.

XDR is offered both by endpoint vendors, who extend their platforms to other domains, and by SIEM vendors, who add endpoint depth. The distinction matters less than the capabilities: whether correlation works across the organization’s actual sources, whether the data model is open, and whether custom detections can be written across domains. An organization that has built a SIEM, data lake and detection-as-code practice can achieve most XDR outcomes on its own platforms.

<a id="sec_7_5_2"></a>

### 7.5.2 Entity Resolution

**Definition.** Entity resolution is the identification of the same user, device, workload or account across different data sources.

**Purpose.** It allows signals from different domains to be linked to the same entity.

**What it includes.** Mapping of user identifiers across the identity provider, endpoints, cloud and applications; device identifiers across EDR, device management and network logs; workload identifiers across cloud and orchestrator; handling of shared and service accounts; and history, since identifiers change over time.

**Why it is needed.** Without entity resolution, a user called by an email address in one source, a login name in another and an object identifier in a third appears as three different people.

Entity resolution depends on good identity and asset data, discussed in Chapters <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> and <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">8</a>. It is usually implemented as enrichment at ingest or as lookup tables at query time. Getting it right is unglamorous work but determines whether correlation and risk-based alerting function at all.

<a id="sec_7_5_3"></a>

### 7.5.3 Cross-Domain Correlation

**Definition.** Cross-domain correlation is the linking of detections and events from different domains into sequences that indicate an attack.

**Purpose.** Correlation turns weak individual signals into strong combined evidence.

**What it includes.** Sequence rules, such as a risky sign-in followed by a new device registration and a mailbox rule creation; risk accumulation per entity, as described in <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a>; graph-based analysis linking entities through shared events; and time windows appropriate to each sequence.

**Why it is needed.** Many attacks are only visible as patterns across domains.

Correlation should be designed from the priority scenarios. For each scenario, the steps and their observable signals across domains define the sequence to detect. The store ransomware scenario, for example, might link a supplier remote access session at an unusual hour, the appearance of a new remote administration tool on a store server and the creation of scheduled tasks on several tills. Correlated detections deserve the same lifecycle, testing and validation as any other.

<a id="sec_7_5_4"></a>

### 7.5.4 Unified Investigation

**Definition.** Unified investigation is the ability for analysts to see all relevant signals and telemetry for an incident in one place, across domains.

**Purpose.** It shortens investigation and reduces the risk of missing related activity.

**What it includes.** Incident views that group related alerts; timelines across sources; entity pages showing all activity for a user or device; pivoting between domains; and links to raw telemetry.

**Why it is needed.** Analysts who switch between five consoles to follow an intrusion lose time and context.

The case management practices of <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> build on unified investigation. A practical target is that an analyst can, from any alert, see the full recent activity of the user and device involved, across identity, endpoint, email and cloud, within a minute. Achieving this usually requires both correlation in the platform and good entity resolution.

<a id="sec_7_5_5"></a>

### 7.5.5 Coordinated Response

**Definition.** Coordinated response is the execution of containment actions across several domains at once, such as isolating a device, revoking sessions, resetting credentials and blocking indicators.

**Purpose.** It prevents adversaries from using one remaining foothold to regain access after partial containment.

**What it includes.** Response actions available across domains through a single interface or automation; playbooks that define which actions go together; ordering, so that actions do not alert the adversary prematurely; and verification that each action succeeded.

**Why it is needed.** Containing a device while the user’s cloud sessions remain valid leaves the adversary in place.

The order of actions matters. Revoking a user’s sessions before isolating their compromised device may simply prompt the adversary to steal new tokens from the device; isolating first prevents that. <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> describes automation of coordinated response and <a href="ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery">Chapter 15</a> describes containment strategy.

**Example.** The reference retailer’s endpoint, identity and email alerts arrived in the SIEM as separate alerts, and analysts linked them manually. The detection engineering team built entity resolution tables from the identity provider, device management and EDR, and wrote correlated detections for the three priority scenarios. For account takeover of employees, a correlated detection links a risky sign-in, a token used from a new device and a new mailbox forwarding rule, and its response playbook isolates the device first and then revokes sessions.

> [!WARNING]
>
> ### Common Pitfall
>
> Partial containment. The device is isolated, and the incident is closed, but the user’s cloud sessions and tokens remain valid. The adversary continues from their own infrastructure. Design response playbooks across domains, in the right order, and verify that every foothold — device, sessions, credentials, persistence — has been removed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to achieve cross-domain correlation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Vendor XDR platform | Most sources from one vendor; limited engineering capacity | Fast results; vendor dependence; gaps for other sources |
> | SIEM and data lake with own correlation | Diverse sources; strong detection engineering | Flexible and open; more engineering effort |
> | Hybrid: vendor XDR feeding the SIEM | Strong endpoint vendor plus diverse other sources | Depth and breadth; some duplication |

<a id="sec-endpoint-worked-example"></a>

## 7.6 Worked Example — Detecting Memory Scraping on Tills

**Context and constraints.** The last tranche of 14 acquired stores, with about 230 tills, would not move to validated P2PE terminals and the retailer’s till platform for another five months. Their tills ran an older operating system build certified by the acquired chain’s till vendor, processed card data in memory and had no EDR sensor. The campaign reported in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> had targeted exactly this kind of till, and the peak trading season fell within the five months. Any change had to keep the vendor’s certification and could not slow transactions.

**Alternatives considered.** Three approaches were compared.

| Option | Approach | Main drawback |
|:---|:---|:---|
| Accelerate migration | Move the 14 stores to P2PE terminals and new tills before peak | Removes the risk; impossible to complete before peak with available suppliers |
| Network monitoring only | Monitor till traffic at the store gateway | No change to tills; misses activity that stays on the till or uses the store server |
| Allow-listing plus targeted detections | Allow-listing in audit then enforcement, a lightweight EDR build certified by the vendor, network rules | Effort with the till vendor; residual risk until migration |

**Outcome.** The retailer chose allow-listing plus targeted detections. The till vendor certified a lightweight EDR sensor configuration for its build within six weeks. Allow-listing ran in audit mode for three weeks, then in enforcement mode store by store. Detection engineers wrote three detections: any process other than the till application and approved vendor tools reading the till application’s memory; any allow-listing violation on a till; and any connection from a till to a destination other than its store server and the payment endpoints. Each was emulated in a lab store with a benign memory-reading tool. The MDR provider was pre-authorized to isolate a single till, since the store can keep selling on its other tills, but must call the on-call before isolating a store server.



<a id="fig-7-4"></a>

![Layered detection on legacy tills until migration](../../assets/diagrams/rendered/ch07-tills.png)

*Figure 7.4: Layered detection on legacy tills until migration*



**Costs and measures.** The work took about 18 person-days for the retailer and a fee for the vendor’s certification. In the first weeks, the memory access detection produced about 11 alerts a week from the vendor’s diagnostic tool, which was given a narrow exclusion by signed binary and parent process. After tuning, the three detections produced fewer than two alerts a month across the 14 stores, all benign true positives from vendor maintenance. No malicious activity was found before the stores migrated, but a test by the retailer’s red team, which placed a benign memory reader on a lab till connected to production monitoring, was detected and isolated in four minutes.

**Failure scenario.** Six weeks after deployment, the till vendor pushed an operating system update to the 14 stores. On 61 tills, the update was incompatible with the sensor, which entered a reduced functionality mode and stopped sending telemetry, while still reporting as installed. Sensor silence was monitored per store, not per device, and each store still had working tills, so nothing alerted for nine days until a weekly coverage report showed the gap. The vendor issued a compatible build, the retailer added per-device heartbeat monitoring with alerts after four hours of silence during trading hours for tills, and vendor updates to these stores now require a lab store test with the sensor before release.

> [!NOTE]
>
> ### Review Checklist — Endpoint and Workload Detection
>
> - □ EDR coverage is measured against independent inventories by device class, including servers, cloud and stores.
> - □ Sensor health is monitored per device, including reduced functionality modes and tamper attempts.
> - □ Remote response actions are restricted by role and match the pre-authorized actions of each party.
> - □ Custom behavioural detections cover execution, credential access, persistence, lateral movement and ransomware precursors.
> - □ High-confidence precursor detections trigger automatic containment with documented exceptions.
> - □ Store devices have tailored controls: certified sensors, allow-listing or network monitoring.
> - □ Tills without P2PE are identified, with detections for memory access and unexpected connections until migration.
> - □ Linux hosts and containers have security sensors in standard images, and Kubernetes audit logs are collected.
> - □ Runtime detections use expected behaviour supplied by delivery teams, and findings flow back to them.
> - □ Signals are correlated across endpoint, identity, email and cloud, and response playbooks act across domains in the right order.

<a id="sec_7_7"></a>

## 7.7 Further Reading

- MITRE. *ATT&CK; for Enterprise and Containers*. Current version.
- Sedgewick, A., Souppaya, M. and Scarfone, K. *Guide to Application Whitelisting*. NIST SP 800-167, 2015.
- Souppaya, M., Morello, J. and Scarfone, K. *Application Container Security Guide*. NIST SP 800-190, 2017.
- PCI Security Standards Council. *Point-to-Point Encryption (P2PE) Standard*. Current version.
- Cloud Native Computing Foundation. *Falco documentation*. Current version (labelled example).
- Kubernetes project. *Auditing*. Kubernetes documentation, current version.

---

← [6. Detection Engineering](ch06-detection-engineering.md) · [Contents](../../README.md) · [8. Identity Threat Detection and Response](ch08-identity-threat-detection.md) →
