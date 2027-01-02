← [5. Security Telemetry Architecture](ch05-security-telemetry-architecture.md) · [Contents](../../README.md) · [7. Endpoint and Workload Detection](ch07-endpoint-workload-detection.md) →

<a id="sec-detection-engineering"></a>

# 6. Detection Engineering

Telemetry by itself detects nothing. Somebody has to decide which patterns in the data indicate adversary activity, express them as logic a machine can evaluate, check that the logic works and keep it working as systems and adversaries change. That discipline is detection engineering. For many years it was an afterthought: detection content arrived with the SIEM, analysts added rules when an incident revealed a gap, and nobody knew which rules worked. Detection engineering treats detections as products with requirements, design, tests, owners and measures, built and maintained by the teams that respond to them. This chapter describes the detection lifecycle, detection as code, testing and validation, coverage mapping and the tuning that keeps alert quality high. It applies to security the operational practices in [Section 15.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_5) and the production diagnosis practices in [Section 20.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-production-diagnosis), and turns the threat profile of <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> and the telemetry of <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> into working detections.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The SIEM holds hundreds of rules, and nobody can say which ones work or why they exist.
> - Analysts are overwhelmed by false positives, while red team exercises go unnoticed.
> - Detections are changed directly in the production console without review or testing.
> - Leadership asks what share of relevant attack techniques the organization can detect, and there is no answer.
> - A detection engineering team is being created or its practices formalized.

> [!TIP]
>
> ### Key Takeaway
>
> Run detections as code: derive them from the threat profile, document each with its purpose and blind spots, keep them in version control with peer review and automated tests, validate them against emulated adversary behaviour, map coverage honestly to techniques and scenarios, and tune them continuously on measured precision, so that every alert is worth an analyst’s time.

<a id="sec-detection-lifecycle"></a>

## 6.1 The Detection Lifecycle

A detection has a life: it starts as a need, is designed and built, tested, deployed, operated, tuned and eventually retired. Managing that life explicitly is what distinguishes detection engineering from rule writing. This section describes the lifecycle, the sources of detection requirements, the design of a detection, its documentation and its retirement. <a href="#fig-6-1">Figure 6.1</a> shows the detection lifecycle from requirement to retirement.



<a id="fig-6-1"></a>

![The detection lifecycle from requirement to retirement](../../assets/diagrams/rendered/ch06-lifecycle.png)

*Figure 6.1: The detection lifecycle from requirement to retirement*



<a id="sec_6_1_1"></a>

### 6.1.1 Lifecycle Stages

**Definition.** The detection lifecycle is the sequence of stages through which a detection passes: requirement, research, design, build, test, deploy, operate, tune and retire.

**Purpose.** An explicit lifecycle makes detection work plannable, reviewable and measurable.

**What it includes.** Intake of requirements into a backlog; research into the technique and the available telemetry; design of the detection logic and response; implementation; testing against emulated activity and historical data; deployment through a controlled process; operation with measures of volume and precision; tuning from feedback; and retirement when the detection no longer adds value.

Each lifecycle stage produces something the next one needs, as the table summarizes.

<a id="tbl-6-1"></a>



Table 6.1: Detection lifecycle stages and their outputs

| Stage | Output |
|:---|:---|
| Intake | A backlog item with the requirement and its source |
| Research | Understanding of the technique and the telemetry available |
| Design | Detection logic and the expected response |
| Implementation | A detection file in version control |
| Testing | Results against emulated activity and historical data |
| Deployment | The detection running in production |
| Operation and tuning | Volume and precision measures, adjustments from feedback |
| Retirement | Removal with a recorded reason |



**Why it is needed.** Without a lifecycle, detections are created in haste after incidents and never revisited. Over time, the content becomes a mixture of useful, broken and obsolete rules that nobody understands.

The lifecycle resembles the software development lifecycle, and the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery) describes many practices that carry over: requirements, review, testing, controlled deployment and ownership. The main difference is feedback speed. A detection begins producing evidence of its quality — alerts, true and false positives — as soon as it is deployed, and the lifecycle should use that evidence continuously rather than waiting for periodic reviews.

<a id="sec_6_1_2"></a>

### 6.1.2 Sources of Detection Requirements

**Definition.** Detection requirements are requests for new or changed detections, arising from threat intelligence, incidents, exercises, coverage gaps and changes in the environment.

**Purpose.** Defined sources ensure that the backlog reflects real needs rather than whoever asks loudest.

**What it includes.** Priority techniques from the threat profile; intelligence-driven detection requests, as described in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>; findings from incidents and post-incident reviews; gaps found by red and purple team exercises; new systems, services and suppliers; requests from application, fraud and business teams; and vulnerabilities being exploited in the wild.

**Why it is needed.** Each source reveals different gaps. A backlog fed only by incidents is always one incident behind.

Every requirement should enter one backlog and be prioritized against the others, usually by the threat profile and the risk scenarios it affects. A requirement should state what behaviour is to be detected, why it matters, which systems are in scope and how the need was identified. New services deserve particular attention: when an application team launches a service that handles payments or customer data, detection requirements should be part of the launch, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> recommended for telemetry.

<a id="sec_6_1_3"></a>

### 6.1.3 Designing a Detection

**Definition.** Detection design is the choice of the logic, data, threshold and response that together reliably identify a behaviour of interest.

**Purpose.** Good design produces detections that catch the behaviour with acceptable precision and give analysts what they need to act.

**What it includes.** The behaviour and technique targeted; the data sources and fields used; the detection approach, such as signature, behavioural rule, threshold, correlation, anomaly or machine learning model; known legitimate activity that resembles it; the severity and the expected response; and the context to include in the alert.

**Why it is needed.** A detection designed only to match an indicator is easily evaded; one designed without knowledge of legitimate activity drowns analysts in false positives.

The most robust detections target behaviours that adversaries find hard to avoid, as the Pyramid of Pain in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> suggests. Detecting a specific tool by its file hash is easily evaded; detecting the behaviour that tool exhibits, such as reading the memory of the credential subsystem, is harder to evade. Design should also consider the response: an alert that cannot be investigated or acted upon, because the analyst lacks context or authority, wastes effort however accurate it is.

<a id="sec_6_1_4"></a>

### 6.1.4 Documenting Detections

**Definition.** Detection documentation is the structured record of a detection’s purpose, logic, assumptions, blind spots, expected false positives, validation and response.

**Purpose.** Documentation lets analysts understand alerts, engineers maintain detections and reviewers assess coverage.

**What it includes.** The Alerting and Detection Strategy (ADS) framework published by Palantir in 2017, with sections for goal, categorization, strategy abstract, technical context, blind spots and assumptions, false positives, validation, priority and response; links to techniques and scenarios; the owner; the data sources; and the history of changes.

**Why it is needed.** An undocumented detection is a puzzle to the analyst who receives its alert at night and to the engineer who must change it a year later.

The ADS framework is valuable mainly for its blind spots and assumptions section, which forces the author to state what the detection will not catch. That information is essential for honest coverage mapping. Documentation should be kept with the detection in version control, in a structured format that tools can read, so that coverage reports, analyst guidance and dependency checks are generated from the same source.

<a id="sec_6_1_5"></a>

### 6.1.5 Retiring Detections

**Definition.** Detection retirement is the deliberate removal of detections that no longer provide value.

**Purpose.** Retirement keeps the detection set lean, understandable and affordable.

**What it includes.** Criteria such as no true positives over a defined period with no realistic expectation of any, replacement by a better detection, retirement of the system monitored, or persistent poor precision; review of the coverage impact; and recording the reason.

**Why it is needed.** Detection sets tend to grow without limit. Obsolete detections consume compute, generate noise and obscure the detections that matter.

A detection with no true positives is not necessarily useless: a detection for a rare but severe technique may never fire and still be valuable. Retirement decisions therefore need the coverage context: if a detection is the only one for a priority technique, it should be improved rather than retired. Vendor default content is a common target for retirement. Many organizations enable large numbers of default rules when deploying a SIEM and never review them.

**Example.** The reference retailer’s SIEM held about 640 enabled rules, of which about 410 were vendor defaults enabled at deployment. Nobody knew who had written the custom rules or why. The detection engineering team, created in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, introduced a lifecycle with one backlog, an ADS-based template for every detection and an owner for each. A first review retired about 380 rules: vendor defaults for technologies the retailer did not use, duplicate rules and rules that had produced no true positives in two years and covered no priority technique.

> [!WARNING]
>
> ### Common Pitfall
>
> Content without owners. Detections accumulate from vendor defaults, incident reactions and departed engineers. Nobody knows why most exist or whether they work, and nobody dares remove them. Give every detection an owner, a documented purpose and blind spots, and review the set regularly against the threat profile.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how vendor default detection content is used.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enable all defaults | New platform; no engineering capacity | Broad initial coverage; high noise; unknown quality |
> | Enable selectively after review | Defined threat profile and some engineering capacity | Relevant content; review effort |
> | Build own content, use defaults as reference | Mature engineering team | Fit to the environment; highest effort |

<a id="sec-detection-as-code"></a>

## 6.2 Detection as Code

Detection as code applies software engineering practices to detections: they live in version control, are written in structured formats, are reviewed by peers and are deployed automatically after tests. This section describes the practice, rule formats including <span data-source="sigma-specification-2">Sigma</span>, review, deployment pipelines and the management of the detection repository. <a href="#fig-6-2">Figure 6.2</a> shows the detection-as-code pipeline.



<a id="fig-6-2"></a>

![The detection-as-code pipeline](../../assets/diagrams/rendered/ch06-pipeline.png)

*Figure 6.2: The detection-as-code pipeline*



<a id="sec_6_2_1"></a>

### 6.2.1 Detections in Version Control

**Definition.** Keeping detections in version control means that the authoritative source of every detection is a file in a repository, with history, rather than a configuration in a console.

**Purpose.** Version control gives detections history, review, reproducibility and the ability to roll back.

**What it includes.** A repository of detection files with logic and metadata; branches and pull requests for changes; a history of who changed what and why; tags or releases for deployed versions; and synchronization from the repository to the detection platforms.

**Why it is needed.** Changes made directly in consoles cannot be reviewed, reproduced or reversed reliably. When a detection breaks, nobody knows what changed.

The repository becomes the single source of truth, and changes in consoles should be blocked or detected and reverted. This has a cultural dimension: analysts used to tuning rules directly in the console need training and tooling that make the repository route as fast as the console, otherwise they will work around it. A small, well-designed template and a fast pipeline are the best encouragement.

<a id="sec_6_2_2"></a>

### 6.2.2 Rule Formats and Sigma

**Definition.** Rule formats are the languages in which detections are written, from the native query languages of SIEM platforms to portable formats such as <span data-source="sigma-specification-2">Sigma</span>.

**Purpose.** A suitable format makes detections readable, testable and, where needed, portable across platforms.

**What it includes.** Native query languages of each platform; Sigma, an open, YAML-based generic signature format for log events maintained by the SigmaHQ project, with converters to many SIEM query languages and a specification whose version 2.0 was published in 2024 and version 2.1 in August 2025; YARA for file and memory patterns; network signature formats; and the organization’s own metadata conventions.

<a id="tbl-6-2"></a>



Table 6.2: Market examples of rule and query formats (December 2026)

| Kind | Formats | Where they run |
|:---|:---|:---|
| Portable log signatures | <span data-source="sigma-specification-2">Sigma</span> | Converted to many SIEM languages |
| File and memory patterns | <span data-product="yara">YARA</span>, <span data-product="yara-x">YARA-X</span> | Scanners, EDR, sandboxes, forensic tools |
| Network signatures | <span data-product="snort">Snort</span> and <span data-product="suricata">Suricata</span> rules, <span data-product="zeek">Zeek</span> scripts | Network sensors (<a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>) |
| Native SIEM languages | ES\|QL and EQL (<span data-product="elastic-security">Elastic Security</span>), KQL (<span data-product="microsoft-sentinel">Microsoft Sentinel</span>), SPL (<span data-product="splunk-enterprise-security">Splunk Enterprise Security</span>), YARA-L (<span data-product="google-security-operations">Google Security Operations</span>) | The platform that defines them |
| Open schema queries | Queries over <span data-source="ocsf">OCSF</span> data, SQL on the data lake | Security data lakes |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The kinds answer different questions. Sigma describes a pattern in log events and is converted to the platform’s language, which suits rules that the community shares. YARA describes byte and text patterns in files and memory; YARA-X is its newer engine, written in Rust, and the original YARA is now only maintained, so new rule work targets YARA-X. Network rules describe packets and sessions. Native languages express what portable formats cannot, such as sequences, joins and statistics, at the price of lock-in. Many teams keep the detection’s intent and metadata in one portable record and store the native query beside it, so that migration means rewriting queries, not rediscovering why each detection exists.

**Why it is needed.** Native formats tie content to one platform; portable formats allow sharing and migration but cannot express every feature.

Sigma is valuable for common, single-event detections and for sharing with communities: the SigmaHQ repository holds thousands of community rules mapped to <span data-source="mitre-attack">ATT&CK;</span>. Complex correlations, statistical detections and detections that depend on platform-specific features are often better written natively. A pragmatic approach writes detections in Sigma where it can express them and natively where it cannot, with the same metadata conventions for both, so that coverage and documentation tools work across formats.

<a id="sec_6_2_3"></a>

### 6.2.3 Peer Review

**Definition.** Peer review of detections is the examination of every detection change by another engineer or analyst before deployment.

**Purpose.** Review catches logic errors, performance problems, missing documentation and unintended effects, and spreads knowledge.

**What it includes.** Review of the logic against the documented behaviour; checks of performance and data source dependencies; review of exclusions for breadth; confirmation that tests exist and pass; and review of the documentation, especially blind spots and response.

**Why it is needed.** A single misplaced condition can silence a detection or flood analysts. Exclusions, in particular, can create blind spots that adversaries exploit.

Exclusions deserve the most scrutiny. A broad exclusion, such as all activity from a management tool’s directory or all actions by an administrator group, silences legitimate noise but also gives adversaries a path to hide. Review should require exclusions to be as narrow as possible — for example, a specific signed binary with a specific parent process rather than a whole directory — and to record why they exist. Analysts who triage the detection’s alerts make good reviewers, because they know its false positives.

<a id="sec_6_2_4"></a>

### 6.2.4 Deployment Pipelines

**Definition.** A detection deployment pipeline automatically validates, tests and deploys detections from the repository to the detection platforms.

**Purpose.** Automated deployment makes changes fast, consistent and reversible.

**What it includes.** Syntax and schema validation; conversion from portable formats to platform queries; unit tests against sample events; checks against data source declarations; performance checks; staged deployment, for example in a test tenant or in a non-alerting mode first; deployment to production; and rollback.

**Why it is needed.** Manual deployment is slow and error-prone, and discourages the small, frequent improvements that keep detections healthy.

Staged deployment is particularly useful. A new or significantly changed detection can run in a monitoring mode, recording matches without alerting analysts, for a period such as a week. The matches show its likely volume and precision before it reaches the queue. The pipeline also enforces the data source declarations introduced in Chapter 5: a detection that depends on a source not routed to its platform fails the check before deployment.

<a id="sec_6_2_5"></a>

### 6.2.5 Managing the Detection Repository

**Definition.** Repository management is the organization of detections, metadata, tests and tooling so that the repository remains usable as it grows.

**Purpose.** Good management keeps the repository navigable and the pipeline reliable.

**What it includes.** A directory structure by platform, technique or data source; metadata conventions and their validation; shared test data; ownership rules; branch protection and required reviews; documentation generation; and contribution guidelines for analysts, providers and other teams.

**Why it is needed.** A repository of hundreds of detections without structure is no easier to manage than a console.

The repository should follow the same protections as any important code repository, as the *Secure Software Delivery Handbook* describes: branch protection, required reviews and restricted write access. Detections are security controls, and an adversary who can change them can blind the organization. Contributions from the MDR provider described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> can enter through the same pull request process, which keeps provider and internal content consistent and visible.

**Example.** The reference retailer’s detection engineers moved all remaining rules into a repository. New detections are written in <span data-source="sigma-specification-2">Sigma</span> where possible, with native queries for correlations and statistical rules. Each pull request runs syntax checks, unit tests with sample events, data source checks and conversion to the SIEM’s query language; merged detections deploy first in monitoring mode for seven days and then to alerting. Console edits are detected nightly and reverted, with a notification to the editor.

> [!WARNING]
>
> ### Common Pitfall
>
> The broad exclusion. To stop false positives from an IT management tool, an analyst excludes everything that runs from its directory. Months later, an adversary drops their tools into the same directory and runs unseen. Require exclusions to be narrow and specific, review every exclusion in a pull request, and give exclusions an expiry date for review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary format for detection content.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Native platform queries | One platform; complex correlations | Full features; tied to the platform |
> | Portable format such as Sigma | Several platforms, migration or sharing | Portable and shareable; limited expressiveness |
> | Portable where possible, native otherwise | Most organizations | Balance; two formats with shared metadata |

<a id="sec-detection-testing"></a>

## 6.3 Testing and Validating Detections

A detection that has never been seen to fire on the behaviour it targets is a hypothesis, not a control. Testing confirms that detections work when deployed; validation confirms that they keep working as systems, telemetry and adversaries change. This section describes unit tests, adversary emulation, continuous validation, historical testing and the measurement of detection health. <a href="#fig-6-3">Figure 6.3</a> illustrates testing and validating a detection through its life.



<a id="fig-6-3"></a>

![Testing and validating a detection through its life](../../assets/diagrams/rendered/ch06-detection-testing.png)

*Figure 6.3: Testing and validating a detection through its life*



<a id="sec_6_3_1"></a>

### 6.3.1 Unit Tests With Sample Events

**Definition.** Detection unit tests check that a detection’s logic matches known malicious sample events and does not match known benign ones.

**Purpose.** Unit tests catch logic errors before deployment and protect detections against regression.

**What it includes.** Sample events that should match, derived from emulation or real incidents; sample events that should not match, from legitimate activity; automated execution in the pipeline; and updates when the schema or the detection changes.

**Why it is needed.** Logic errors are common, especially in complex conditions, and changes to one part of a detection can break another.

Unit tests are fast and cheap but test only the logic, not the telemetry. A detection can pass its unit tests and still fail in production because the source is not collected, the parser has changed or the field is empty. Unit tests should therefore be complemented by end-to-end tests that generate real activity in the environment, which the following units describe.

<a id="sec_6_3_2"></a>

### 6.3.2 Adversary Emulation for Detection Testing

**Definition.** Adversary emulation for detection testing is the controlled execution of techniques in the environment to confirm that detections fire end to end.

**Purpose.** Emulation tests the whole chain: the activity, the telemetry, the pipeline, the detection and the alert.

**What it includes.** Libraries of technique tests, such as the open-source Atomic Red Team project; adversary emulation plans based on real groups, such as those published by MITRE’s Center for Threat-Informed Defense; breach and attack simulation platforms; lab environments that mirror production; and safe execution in production where appropriate.

**Why it is needed.** Most detection failures happen outside the detection logic: missing telemetry, broken parsing, misrouted data or alerts that never reach the queue.

Emulation should be routine, not a special event. Each new detection should be tested by emulation before it is declared working, and the results recorded in its documentation. <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> describes larger exercises, including purple teaming, in which red and blue teams work together. For detection engineering, the essential habit is that coverage is claimed only for techniques that have been emulated and seen to produce an alert.

<a id="sec_6_3_3"></a>

### 6.3.3 Continuous Validation

**Definition.** Continuous validation is the scheduled, automated re-execution of detection tests to confirm that detections keep working over time.

**Purpose.** It catches detections that stop working because of changes in systems, agents, parsers, pipelines or the detections themselves.

**What it includes.** A schedule of automated technique tests on representative systems; checks that the expected alerts appear within the expected time; alerts to detection engineers when tests fail; and reporting of validated coverage over time.

**Why it is needed.** Environments change constantly. A detection validated once may be silently broken months later, as the failure scenarios in Chapters <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">1</a> and <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">5</a> showed.

Continuous validation turns coverage from a claim into a measured state. A practical design runs a set of safe technique tests daily or weekly on dedicated test systems in each major environment — corporate endpoints, servers, a lab store and cloud accounts — and compares the resulting alerts with expectations. Failures are treated as incidents in the detection platform, with an owner and a fix.

<a id="sec_6_3_4"></a>

### 6.3.4 Testing Against Historical Data

**Definition.** Historical testing runs a new or changed detection against past telemetry to estimate its volume and precision and to find past activity it would have caught.

**Purpose.** Historical testing reveals false positive rates before deployment and can uncover past intrusions.

**What it includes.** Execution of the detection over a defined period of stored telemetry, often in the data lake; analysis of matches; review of a sample to estimate precision; and investigation of matches that look malicious.

**Why it is needed.** Monitoring mode shows future behaviour; historical testing shows past behaviour immediately and across a longer period.

The security data lake described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> makes historical testing affordable. Running a new detection over 90 days of history gives a realistic estimate of its alert volume, including periodic events such as monthly maintenance that a week in monitoring mode would miss. Occasionally it finds a real past intrusion, which then becomes an incident in its own right.

<a id="sec_6_3_5"></a>

### 6.3.5 Detection Health

**Definition.** Detection health is the operational state of each detection: whether it runs, whether its data is present, how often it fires and whether its alerts are useful.

**Purpose.** Health monitoring finds broken, silent and noisy detections quickly.

**What it includes.** Execution status and errors; data source presence and volume; alert counts over time; sudden changes in alert volume; last validation result; precision from analyst dispositions; and owner notifications.

**Why it is needed.** Detections fail in many ways that do not produce errors: a query returns nothing because a field was renamed, or a threshold never triggers because volumes changed.

A health dashboard, generated from the repository metadata and platform data, gives detection engineers a daily view of problems. Particularly useful signals are detections whose alert volume drops to zero, which may indicate broken data, and detections whose volume jumps, which may indicate an environmental change or an attack. Each signal routes to the detection’s owner.

**Example.** The reference retailer’s detections had never been tested end to end. The detection engineering team built a lab environment with a replica store, corporate endpoints and cloud test accounts, and set up daily automated execution of safe technique tests for every detection that claims coverage of a priority technique. In the first month of continuous validation, 14 detections that had passed unit tests failed end to end: nine because of missing or misparsed telemetry, three because of routing changes and two because alerts were suppressed by an old automation rule.

> [!WARNING]
>
> ### Common Pitfall
>
> Coverage by assertion. A detection is mapped to a technique because its author believes it detects it. Nobody has run the technique and watched the alert arrive. Claim coverage only for detections validated end to end by emulation, and re-validate continuously so that silent failures are found by tests rather than by adversaries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how detections are validated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Unit tests only | Early stage; no lab | Catches logic errors; misses telemetry and pipeline failures |
> | Emulation at creation | Lab available; limited automation | Confirms end-to-end function once; decay unnoticed |
> | Continuous automated validation | Priority techniques defined; test systems available | Measured coverage over time; tooling and maintenance cost |

<a id="sec-detection-coverage"></a>

## 6.4 Coverage Mapping

Coverage mapping answers the question leadership most often asks of detection: what can we see, and what can we not? An honest map guides the backlog, informs risk decisions and shows progress. A dishonest one, in which every technique with a related rule is coloured green, creates false confidence. This section describes mapping to <span data-source="mitre-attack">ATT&CK;</span>, mapping to scenarios and business abuse, coverage quality levels, visualization and the limits of coverage metrics. <a href="#fig-6-4">Figure 6.4</a> shows coverage mapped to priority techniques and scenarios, by quality level.



<a id="fig-6-4"></a>

![Coverage mapped to priority techniques and scenarios, by quality level](../../assets/diagrams/rendered/ch06-coverage.png)

*Figure 6.4: Coverage mapped to priority techniques and scenarios, by quality level*



<a id="sec_6_4_1"></a>

### 6.4.1 Mapping to ATT&CK;

**Definition.** <span data-source="mitre-attack">ATT&CK;</span> coverage mapping links each detection to the techniques and sub-techniques it is designed to detect.

**Purpose.** The mapping shows which adversary behaviours the organization can detect and which it cannot.

**What it includes.** Technique identifiers in each detection’s metadata; generation of coverage layers for visualization; comparison with the priority techniques of the threat profile; and recording of partial coverage, such as one procedure of a technique but not others.

**Why it is needed.** Without a common reference, coverage cannot be measured, compared or communicated.

Techniques are broad. A single technique, such as command and scripting interpreter, includes many sub-techniques and countless procedures, and one detection rarely covers all of them. Mapping should therefore be at sub-technique level where possible and should record which procedures are covered. MITRE has been developing detection strategies and analytics as part of ATT&CK; to describe how techniques can be detected, which helps engineers judge how complete their coverage is.

<a id="sec_6_4_2"></a>

### 6.4.2 Mapping to Scenarios and Business Abuse

**Definition.** Scenario mapping links detections to the organization’s risk scenarios and business abuse patterns, alongside <span data-source="mitre-attack">ATT&CK;</span>.

**Purpose.** Scenario mapping shows coverage in terms leadership understands and includes threats ATT&CK; does not describe.

**What it includes.** The priority scenarios, such as store ransomware, checkout skimming and account takeover; the steps of each scenario and the techniques at each step; business abuse patterns such as refund fraud and loyalty point theft; and the detections covering each step.

**Why it is needed.** Leadership asks whether the organization would detect ransomware in stores, not whether it covers a particular sub-technique. Some of the most damaging retail threats are business abuse that ATT&CK; covers poorly.

Scenario mapping also reveals depth. A scenario with detections at only one step, for example the final encryption, will be detected too late; a scenario with detections at several steps offers several chances to catch the adversary early. <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> described the threat profile’s mapping of techniques to scenarios; detection engineering adds the detections and their quality to that map.

<a id="sec_6_4_3"></a>

### 6.4.3 Coverage Quality Levels

**Definition.** Coverage quality levels grade how well a technique or scenario step is covered, from no data to validated, high-precision detection.

**Purpose.** Quality levels prevent the mapping from treating a fragile, untested rule as equivalent to a validated, precise detection.

**What it includes.** Levels such as: no telemetry; telemetry available but no detection; detection exists but not validated; detection validated end to end; detection validated with measured precision above a threshold. Tools such as DeTT&CT;, an open-source framework, also score visibility and detection separately.

Coverage quality is measured in levels, each adding confidence, as the table shows.

<a id="tbl-6-3"></a>



Table 6.3: Detection coverage quality levels

| Level | State | What it tells you |
|:---|:---|:---|
| 0 | No telemetry | The technique cannot be seen |
| 1 | Telemetry available, no detection | Hunting is possible, alerting is not |
| 2 | Detection exists, not validated | Coverage is claimed but unproven |
| 3 | Detection validated end to end | The alert fires on emulated activity |
| 4 | Validated with measured precision above a threshold | The alert fires and is worth an analyst’s time |



**Why it is needed.** A coverage map without quality levels overstates capability.

Separating visibility from detection is useful because the remedies differ: a gap in visibility needs telemetry work, as described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, while a gap in detection with good visibility needs engineering. Hunting, described in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, can partially cover techniques with visibility but no reliable detection, and the map should record that too. Reporting the number of priority techniques at each quality level gives a much more honest picture than a single percentage.

<a id="sec_6_4_4"></a>

### 6.4.4 Visualizing Coverage

**Definition.** Coverage visualization is the presentation of coverage maps for different audiences, from detailed technique matrices for engineers to scenario summaries for leadership.

**Purpose.** Visualization makes coverage understandable and supports prioritization.

**What it includes.** Technique heat maps such as <span data-source="mitre-attack">ATT&CK;</span> Navigator layers; scenario diagrams with detection points; trend charts of priority techniques by quality level; and gap lists linked to the backlog.

**Why it is needed.** A coverage map that only engineers can read does not inform risk decisions.

Heat maps of the full ATT&CK; matrix are popular but often misleading, because they show hundreds of techniques of very different relevance and invite the false goal of colouring everything green. Visualizations should focus on the priority techniques and scenarios. For leadership, a small number of scenario diagrams showing where detection points exist and how well they are validated is usually more useful than a matrix.

<a id="sec_6_4_5"></a>

### 6.4.5 The Limits of Coverage Metrics

**Definition.** The limits of coverage metrics are the ways in which coverage measures can mislead or be gamed.

**Purpose.** Understanding the limits prevents coverage from becoming an end in itself.

**What it includes.** Breadth without depth: one procedure of a technique covered but not others; coverage without precision: detections so noisy that alerts are ignored; static coverage: validated once and broken since; and irrelevant coverage: techniques adversaries targeting the organization do not use.

**Why it is needed.** Once a coverage percentage becomes a target, teams can raise it with shallow detections that do not improve real detection capability.

Coverage should always be reported with quality levels and alongside outcome measures from <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>, such as the share of incidents found internally and time to detect. If coverage rises while outcomes do not improve, something is wrong with the coverage. Red team and purple team results, described in <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a>, are the most direct check: they show whether coverage on paper becomes detection in practice.

**Example.** The reference retailer’s first coverage map, based on the emulation in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>, showed 9 of 30 tested techniques producing an alert. The detection engineering team extended the map to all 42 priority techniques and 9 business abuse patterns, with five quality levels, and linked every gap to the backlog. The risk forum receives a one-page view of the three priority scenarios showing detection points and their quality, rather than an <span data-source="mitre-attack">ATT&CK;</span> matrix.

> [!WARNING]
>
> ### Common Pitfall
>
> Painting the matrix green. The team sets a target of covering a percentage of ATT&CK; techniques, and writes shallow rules for many techniques to reach it. The percentage rises; red team exercises still go unnoticed. Focus on priority techniques, grade coverage by validation and precision, and check it against exercise results and incident outcomes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how detection coverage is reported to leadership.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Percentage of ATT&CK; techniques | Simple reporting requested | Easy to read; misleading and easily gamed |
> | Priority techniques by quality level | Threat profile defined; validation in place | Honest; requires explanation |
> | Scenario diagrams with detection points | Leadership thinks in business scenarios | Business relevance; less granular |

<a id="sec-alert-quality-tuning"></a>

## 6.5 Alert Quality and Tuning

Detections are only useful if their alerts are acted upon. When most alerts are false positives, analysts learn to dismiss them, and the real one is missed. This section describes how to measure alert quality, tune detections, use risk-based alerting, feed analyst feedback into engineering and manage alert volume as a capacity constraint. <a href="#fig-6-5">Figure 6.5</a> shows risk-based alerting from low-fidelity detections.



<a id="fig-6-5"></a>

![Risk-based alerting from low-fidelity detections](../../assets/diagrams/rendered/ch06-risk-alerting.png)

*Figure 6.5: Risk-based alerting from low-fidelity detections*



<a id="sec_6_5_1"></a>

### 6.5.1 Measuring Alert Quality

**Definition.** Alert quality measures assess how often a detection’s alerts represent real security concerns and how useful they are to analysts.

**Purpose.** Quality measures show which detections deserve analysts’ time and which need tuning or retirement.

**What it includes.** Precision: the share of alerts that are true positives or otherwise useful; volume per detection; time to triage; the share of alerts escalated; dispositions such as true positive, benign true positive and false positive; and analyst ratings of alert usefulness.

**Why it is needed.** Without measures, noisy detections persist, and analysts’ frustration has no constructive outlet.

Dispositions need careful definition. A benign true positive — the detection correctly identified the behaviour, but it was authorized, such as an administrator using a remote tool — is different from a false positive, where the detection matched something it should not have. The remedies differ: benign true positives may need context or narrow exclusions, while false positives need logic changes. Consistent disposition categories in the case system, described in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, make these measures possible.

<a id="sec_6_5_2"></a>

### 6.5.2 Tuning Detections

**Definition.** Detection tuning is the adjustment of detection logic, thresholds, exclusions or context to improve precision without losing the behaviour targeted.

**Purpose.** Tuning keeps alert volumes manageable and alerts trustworthy.

**What it includes.** Analysis of false and benign true positives; narrowing of conditions; adjustment of thresholds; narrow exclusions with expiry; enrichment that helps analysts decide quickly; changes in severity; and re-validation after each change.

**Why it is needed.** Environments differ and change. Detections that are precise in one environment are noisy in another.

Tuning must not silently reduce coverage. Each tuning change goes through the same pull request, review and validation as a new detection, so that an exclusion that would hide the targeted technique is caught. Exclusions should have expiry dates and be reviewed, because the legitimate activity they exclude may end while the exclusion remains as a blind spot.

<a id="sec_6_5_3"></a>

### 6.5.3 Risk-Based Alerting

**Definition.** Risk-based alerting assigns risk scores to observations about users, hosts or other entities and raises alerts when the accumulated risk for an entity crosses a threshold, rather than alerting on each observation.

**Purpose.** It reduces alert volume while detecting adversaries whose individual actions are each too weak to justify an alert.

**What it includes.** Low-fidelity detections that contribute risk instead of alerting; risk scores weighted by entity criticality and technique severity; accumulation over time windows; thresholds for alerting; and the list of contributing observations in each alert.

**Why it is needed.** Many adversary actions, such as discovery commands, look like legitimate administration on their own. Alerting on each one creates noise; ignoring them misses the pattern.

Risk-based alerting changes the unit of triage from an event to an entity story: this host performed discovery, then accessed credentials, then connected to an unusual server. Analysts receive fewer, richer alerts. The approach requires good entity resolution — knowing that events from different sources refer to the same user or host — and careful tuning of scores, but it is one of the most effective ways to raise precision while keeping sensitivity to subtle activity.

<a id="sec_6_5_4"></a>

### 6.5.4 Analyst Feedback Loops

**Definition.** Analyst feedback loops are the mechanisms by which analysts’ experience with alerts informs detection engineering.

**Purpose.** Feedback ensures that the people who see every alert shape the detections that produce them.

**What it includes.** Disposition data from cases; quick feedback options on alerts, such as “noisy” or “missing context”; regular reviews of the noisiest detections with analysts and engineers; analyst participation in tuning pull requests; and rotation of analysts into detection engineering.

**Why it is needed.** The engineering-led model of <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> depends on this loop. Without it, engineers and analysts drift apart, and the tiered model’s problems return.

A weekly review of the ten detections with the most false positives, attended by analysts and engineers, is a simple and effective routine. Each detection reviewed leaves with a decision: tune, add context, change severity, convert to a risk contributor or retire. Tracking the results over time shows whether the loop works.

<a id="sec_6_5_5"></a>

### 6.5.5 Alert Volume as a Capacity Constraint

**Definition.** Treating alert volume as a capacity constraint means managing the total number of alerts to match the analysts available to handle them well.

**Purpose.** It ensures that each alert receives adequate attention and that analysts retain time for engineering and investigation.

**What it includes.** A target alert volume per analyst per shift; measurement of actual volume and handling time; a policy that new detections must fit within capacity or displace weaker ones; automation of enrichment and triage steps, as described in <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>; and escalation to leadership when volume exceeds capacity.

**Why it is needed.** When volume exceeds capacity, analysts triage superficially, and the quality of every alert’s handling falls.

Capacity thinking changes the conversation about new detections. Instead of adding every possible rule, the team asks whether a new detection is worth more than the weakest existing one. This creates pressure to improve precision and to convert weak signals into risk contributors. <a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>’s automation can raise capacity by doing enrichment and routine triage, but the principle remains: alert volume is a budget, not an unlimited resource.

**Example.** The reference retailer’s analysts handled about 4,200 alerts a day, of which about 92 percent were closed as false positives. The detection engineering team introduced consistent dispositions, a weekly review of the noisiest detections and risk-based alerting for discovery and lateral movement observations on servers. Twenty-two low-fidelity detections were converted into risk contributors, so that they no longer alerted on their own but raised alerts when combined on the same host.

> [!WARNING]
>
> ### Common Pitfall
>
> Tuning by suppression. To cut alert volume quickly, analysts suppress whole detections or add broad exclusions. Volume falls, and so does coverage, without anyone recording it. Tune through reviewed pull requests with re-validation, convert weak signals into risk contributors, and track coverage alongside volume.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how low-fidelity signals are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Alert on each signal | Low volume; high analyst capacity | Nothing hidden; noise and fatigue |
> | Risk-based alerting | Good entity resolution; many weak signals | Fewer, richer alerts; tuning of scores |
> | Hunt-only use | Signals too weak even for risk scoring | No alert load; depends on hunting capacity |

<a id="sec-detection-worked-example"></a>

## 6.6 Worked Example — A Detection Backlog Driven by Threat Profile

**Context and constraints.** The reference retailer’s threat profile in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> had identified 42 priority techniques and 9 business abuse patterns, and the telemetry work in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> was raising coverage of required sources. The detection engineering team of four had 12 months to show that the organization could detect the priority scenarios. Analysts were handling about 4,200 alerts a day, almost all false positives, and the board scorecard included validated coverage of priority techniques and alert precision for the top 50 rules.

**Alternatives considered.** Three ways to organize the work were compared.

<a id="tbl-6-4"></a>



Table 6.4: Options considered for organizing the detection backlog

| Option | Approach | Main drawback |
|:---|:---|:---|
| Vendor content first | Enable and tune the platform’s latest content packs | Fast start; not driven by the retailer’s threats |
| Incident-driven backlog | Write detections as incidents and exercises reveal gaps | Responds to real events; always behind |
| Threat-profile backlog | Prioritize by scenario and technique, validate everything, retire weak content | Slower first results; needs telemetry and lab |



**Outcome.** The retailer chose the threat-profile backlog. Every priority technique and abuse pattern became a backlog item ranked by the number of scenarios it affected and its position in the scenario: techniques early in an intrusion, such as initial access through supplier remote access, ranked above late ones. Each item was researched, designed with the ADS template, built in the repository, unit tested, emulated in the lab and deployed in monitoring mode before alerting. In parallel, the weekly noise review tuned or retired existing content. Fraud analysts co-designed the detections for business abuse patterns, using application events newly collected under <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>. <a href="#fig-6-6">Figure 6.6</a> shows the path from threat profile to a ranked, validated detection backlog.



<a id="fig-6-6"></a>

![From threat profile to a ranked, validated detection backlog](../../assets/diagrams/rendered/ch06-backlog.png)

*Figure 6.6: From threat profile to a ranked, validated detection backlog*



**Costs and measures.** The work occupied most of the detection engineering team’s time for 12 months, about 700 person-days, with analysts contributing a quarter of their time to tuning as planned in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>. Validated coverage rose from 9 of the 30 originally tested techniques to 31 of the 42 priority techniques, and from none to 6 of the 9 business abuse patterns. Daily alerts fell from about 4,200 to about 900, and precision of the top 50 rules rose from about 8 percent to about 61 percent. In the same period, 5 of 7 significant incidents were found internally, compared with 2 of 8 in the baseline year.

**Failure scenario.** In a purple team exercise, the red team ran its tools from the installation directory of the retailer’s IT management agent and went undetected for two days. A detection for suspicious script execution had an exclusion for that directory, added two years earlier to stop false positives, which had survived the move into the repository without review. The exclusion was replaced with one limited to the agent’s signed binary and expected parent process, all existing exclusions were reviewed — 37 were narrowed and 12 removed — and exclusions now require an expiry date and are re-reviewed at expiry.

> [!NOTE]
>
> ### Review Checklist — Detection Engineering
>
> - □ One backlog holds all detection requirements, prioritized by the threat profile and scenarios.
> - □ Every detection has an owner and ADS-style documentation including blind spots and response.
> - □ Detections live in version control, with peer review and automated deployment; console edits are reverted.
> - □ Exclusions are narrow, justified, reviewed and given an expiry date.
> - □ New detections run in monitoring mode or against historical data before alerting.
> - □ Coverage is claimed only after end-to-end validation by emulation, and re-validated continuously.
> - □ Coverage is mapped to priority techniques, scenarios and business abuse patterns with quality levels.
> - □ Alert dispositions distinguish true, benign true and false positives, and precision is measured per detection.
> - □ Weak signals feed risk-based alerting rather than individual alerts.
> - □ Alert volume is managed as a capacity budget, with analysts and engineers reviewing noisy detections weekly.

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- A detection has a lifecycle from need to retirement, and managing it explicitly is what distinguishes detection engineering.
- Detection as code puts detections in version control, in structured formats, with peer review and automated deployment after tests.
- A detection that has never been seen to fire on its target behaviour is a hypothesis, not a control.
- An honest coverage map tells leadership what can and cannot be seen, and guides the backlog.
- When most alerts are false positives, analysts learn to dismiss them, so alert quality and tuning matter as much as coverage.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  How should vendor default detection content be used (<a href="#sec-detection-lifecycle">Section 6.1</a>)?
2.  What are the trade-offs of native queries and a portable format such as <span data-source="sigma-specification-2">Sigma</span> (<a href="#sec-detection-as-code">Section 6.2</a>)?
3.  What does continuous automated validation add to unit tests and emulation at creation (<a href="#sec-detection-testing">Section 6.3</a>)?
4.  Why is a percentage of <span data-source="mitre-attack">ATT&CK;</span> techniques a weak way to report coverage to leadership (<a href="#sec-detection-coverage">Section 6.4</a>)?
5.  In the threat-driven detection backlog, how did an old exclusion let the red team go undetected for two days, and how was it replaced (<a href="#sec-detection-worked-example">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- Roddie, M., Deyalsingh, J. and Katz, G. J. *Practical Threat Detection Engineering*. Packt, 2023.
- SigmaHQ. *Sigma Specification*. Version 2.1.0, August 2025.
- Palantir. *Alerting and Detection Strategy Framework*. 2017.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version. Data sources and detection strategies.
- Red Canary. *Atomic Red Team*. Open-source project, current version.
- Center for Threat-Informed Defense. *Adversary Emulation Library*. MITRE Engenuity, current version.
- Bakker, M. and Bouman, R. *DeTT&CT;: Detect Tactics, Techniques and Combat Threats*. Open-source project, current version.
- MITRE. *D3FEND: A Knowledge Graph of Cybersecurity Countermeasures*. Current version.
- Bollinger, J., Enright, B. and Valites, M. *Crafting the InfoSec Playbook*. O’Reilly, 2015.
- MITRE Center for Threat-Informed Defense. *Summiting the Pyramid*. MITRE, 2023.

<!-- /library -->

---

← [5. Security Telemetry Architecture](ch05-security-telemetry-architecture.md) · [Contents](../../README.md) · [7. Endpoint and Workload Detection](ch07-endpoint-workload-detection.md) →
