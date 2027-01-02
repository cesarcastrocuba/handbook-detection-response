← [4. Incident Response Readiness](ch04-incident-response-readiness.md) · [Contents](../../README.md) · [6. Detection Engineering](ch06-detection-engineering.md) →

<a id="sec-security-telemetry-architecture"></a>

# 5. Security Telemetry Architecture

Detection depends on data. Every detection, hunt and investigation in this book assumes that the right events were recorded, collected, parsed, kept and made searchable. In practice, telemetry is where many detection and response programmes quietly fail: sources are missing or misparsed, costs force arbitrary cuts, logs are deleted before an investigation needs them, and nobody notices until an incident reveals the gap. Security telemetry architecture is the design of how security-relevant data is produced, moved, shaped, stored and queried. This chapter covers log sources and how to measure their coverage, normalization and common schemas, pipelines that route data by value and cost, the choice between a SIEM, a data lake and federated search, and the retention, integrity and legal hold arrangements that make telemetry trustworthy as evidence. It builds on the general telemetry architecture in [Section 14.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1), the instrumentation practices in [Section 20.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-instrumentation) and the technology reference model in [Section 13.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model), and focuses on what security adds to them.

The data trilogy develops the subject of this chapter in three books. The *Data Governance Handbook* covers policy, privacy and the data lifecycle from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for). The *Data Architecture Handbook* covers stores, platforms and resilience from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides). The *Data Engineering Handbook* covers pipelines, data products and their operation from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say which systems send security telemetry, or whether it is parsed correctly.
> - SIEM licensing or storage costs are forcing decisions about which logs to drop.
> - Investigations are hampered because logs were not kept long enough or cannot be searched together.
> - Security and observability teams run separate pipelines that collect the same data twice.
> - Logs may be needed as evidence, and nobody has checked whether they would be accepted.

> [!TIP]
>
> ### Key Takeaway
>
> Treat telemetry as a product with requirements: derive sources from threats and crown jewels, measure coverage as parsed, searchable and validated data, normalize to a common schema, route each data type to the tier that matches its detection and investigation value, and protect retention and integrity so that the data still exists, and can be trusted, when an incident needs it.

<a id="sec-telemetry-sources-coverage"></a>

## 5.1 Log Sources and Coverage

The first question in telemetry architecture is not which tool to buy but which data is needed. The answer comes from the threat profile and the crown jewels: what adversaries do, where they do it and what evidence each step leaves. This section describes how to derive telemetry requirements, the main source categories, how to handle sources the organization does not control, and how to measure coverage honestly. <a href="#fig-5-1">Figure 5.1</a> shows telemetry sources across the retailer’s estate.



<a id="fig-5-1"></a>

![Telemetry sources across the retailer’s estate](../../assets/diagrams/rendered/ch05-sources.png)

*Figure 5.1: Telemetry sources across the retailer’s estate*



<a id="sec_5_1_1"></a>

### 5.1.1 Telemetry Requirements

**Definition.** Telemetry requirements state which events must be recorded, from which systems, with which fields, at what latency and for how long, to support detection, investigation and evidence.

**Purpose.** Requirements turn telemetry from whatever systems emit by default into data chosen for its security value.

**What it includes.** The priority techniques from the threat profile in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a> and the data sources each needs; crown jewels and important business services; investigation questions responders must be able to answer; regulatory and contractual logging obligations; latency needs for real-time detection; and retention needs for investigation and evidence.

**Why it is needed.** Default logging captures much that has no security value and misses much that does. Without requirements, cost cuts remove valuable data as readily as noise.

<span data-source="mitre-attack">MITRE ATT&CK;</span> lists data sources and data components for each technique, which gives a structured way to derive requirements from the threat profile: if credential dumping from memory is a priority technique, process access events on servers are a requirement. The investigation questions add a second view: responders need to know who signed in where, which processes ran, which network connections were made and which data was accessed. Public guidance, such as the joint *Best Practices for Event Logging and Threat Detection* published in 2024 by the Australian Signals Directorate with CISA and other partners, lists high-priority event types for common platforms.

<a id="sec_5_1_2"></a>

### 5.1.2 Source Categories

**Definition.** Source categories group telemetry by the layer of the estate it describes, such as identity, endpoint, network, cloud, application and operational technology.

**Purpose.** Categories make it possible to check coverage systematically and to assign ownership.

**What it includes.** Identity: authentication, authorization and directory changes from identity providers and directories. Endpoint and workload: process, file, registry and network events from endpoint detection agents and container sensors. Network: firewall, DNS, proxy and flow data. Cloud: control plane audit logs, data access logs and configuration changes. SaaS: audit logs from business applications. Application: authentication, transactions and security events from the organization’s own software. Email and web gateways. Store and operational technology: point-of-sale servers, store networks and devices.

Each source category shows a different part of an attack, as the table summarizes.

<a id="tbl-5-1"></a>



Table 5.1: Telemetry source categories and what each shows

| Category | Typical sources | Shows |
|:---|:---|:---|
| Identity | Identity providers and directories | Sign-ins, authorization and directory changes |
| Endpoint and workload | Endpoint detection agents, container sensors | Processes, files, registry and network activity on hosts |
| Network | Firewalls, DNS, proxies, flow data | Connections, lookups and data movement |
| Cloud | Control plane, data access and configuration logs | Changes to resources and access to data |
| SaaS | Business application audit logs | Administration and use of data in SaaS |
| Application | The organization’s own software | Authentication, transactions and abuse of business flows |
| Email and web gateways | Mail and web filtering | Phishing and malicious downloads |
| Store and operational technology | Point-of-sale servers, store networks and devices | Activity in stores |



**Why it is needed.** Each category reveals different steps of an intrusion. An organization strong in endpoint telemetry but weak in identity and cloud telemetry will miss the intrusions that never touch an endpoint.

Identity and cloud control plane logs are often the most valuable per gigabyte: they are low volume and record the actions adversaries most need to take. Network data is often the most voluminous and, for many detections, the least valuable per gigabyte, though DNS and proxy logs remain important for spotting command-and-control traffic. Application telemetry from the organization’s own software is often missing entirely, although it is the only place where business abuse such as account takeover or refund fraud is visible.

<a id="sec_5_1_3"></a>

### 5.1.3 Application Security Telemetry

**Definition.** Application security telemetry is the set of security-relevant events that the organization’s own applications emit, such as sign-ins, privilege changes, failed authorization and high-risk transactions.

**Purpose.** Application telemetry reveals attacks that infrastructure logs cannot see, especially business logic abuse.

**What it includes.** Authentication events with outcome and method; session creation and termination; authorization failures; changes to accounts, payment methods and addresses; high-value or unusual transactions; administrative actions; and input validation failures that suggest attack.

**Why it is needed.** Credential stuffing, account takeover, gift card fraud and refund abuse all look like normal web traffic at the network layer. Only the application knows what the request meant.

The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources) describes how to make security logging part of application requirements, and [Section 20.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-instrumentation) covers instrumentation patterns. For security operations, the key is a short, stable event vocabulary that application teams can implement consistently, with fields that link events to users, sessions and devices. Security teams should provide the vocabulary and a library or logging convention rather than asking each team to invent its own.

<a id="sec_5_1_4"></a>

### 5.1.4 Sources Outside the Organization’s Control

**Definition.** External telemetry sources are systems operated by suppliers, SaaS providers, managed service providers and partners whose logs the organization needs but does not produce.

**Purpose.** External sources close visibility gaps in services that are part of the organization’s attack surface but run elsewhere.

**What it includes.** SaaS audit logs and their availability by licence tier; cloud provider logs that must be enabled and paid for; supplier remote access logs; managed service provider activity logs; payment provider and marketplace security notifications; and contractual rights to obtain logs during an incident.

**Why it is needed.** A growing share of the organization’s systems runs on others’ infrastructure. If their logs cannot be obtained, intrusions there are invisible.

Contracts and licences determine access. Some SaaS providers offer detailed audit logs only at higher licence tiers or keep them for short periods; some cloud data access logs are disabled by default because of their volume. Telemetry requirements should therefore feed procurement: before a new SaaS service is adopted, the security team confirms which audit logs are available, for how long and through which interface. For suppliers with privileged access, logs of their activity should be collected at the organization’s side, for example at the remote access gateway, rather than relying on the supplier.

<a id="sec_5_1_5"></a>

### 5.1.5 Measuring Coverage

**Definition.** Telemetry coverage is the share of required sources that deliver data that is parsed, searchable and validated, measured against the telemetry requirements.

**Purpose.** Coverage measurement shows where visibility is missing and prevents false confidence from sources that are connected but unusable.

**What it includes.** An inventory of required sources by asset and category; the status of each source: not connected, connected, parsed, searchable, validated; synthetic test events per source type; monitoring of volume anomalies such as sudden drops; and coverage of priority techniques by available data.

**Why it is needed.** <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a>’s failure scenario showed how a connected source can silently lose data. Coverage measured by connections overstates visibility.

Validation is the decisive step. A source is covered only when a known test event, generated at the source, arrives in the expected place with the expected fields within the expected time. Daily synthetic events per source type, with an alert when one does not arrive, catch parsing failures, agent outages and pipeline errors. Volume monitoring adds a second safeguard: a source whose volume drops by half overnight has probably failed, even if some events still arrive. Coverage should be reported per crown jewel and per priority technique, not only as a total.

**Example.** The reference retailer’s SIEM ingested about 600 GB a day from 31 source types. A telemetry requirements exercise, starting from the 42 priority techniques and the 19 crown jewels, identified 54 required source types, of which 23 were not collected at all — including identity provider sign-in logs for the customer platform, cloud data access logs for the order database and the checkout service’s application events. Of the 31 collected types, 9 were not parsed correctly. The retailer set the coverage measure from <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> — parsed, searchable and validated — for every required source, with a daily synthetic event per source type.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting what is easy. Telemetry grows by connecting whatever systems can send logs, usually high-volume network devices, while identity, cloud and application events that reveal adversary actions are never collected. Derive sources from the threat profile and investigation questions, and measure coverage against those requirements rather than by volume.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how telemetry sources are prioritized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Collect everything available | Small estate; generous budget | Broad visibility; high cost and noise |
> | Threat- and asset-driven requirements | Defined threat profile and crown jewels | Focused value; requires analysis and maintenance |
> | Compliance-driven minimum | Logging done only to meet obligations | Low cost; large detection gaps |

<a id="sec-telemetry-normalization"></a>

## 5.2 Normalization and Schemas

Telemetry arrives in hundreds of formats. A sign-in looks different in the identity provider, the VPN, the cloud console and the organization’s own application. Detection and investigation need to treat them as the same kind of event. This section describes parsing and normalization, common schemas such as <span data-source="ocsf">OCSF</span>, enrichment, data quality and how schemas are governed. <a href="#fig-5-2">Figure 5.2</a> shows the path from source formats to a common, enriched schema.



<a id="fig-5-2"></a>

![From source formats to a common, enriched schema](../../assets/diagrams/rendered/ch05-normalization.png)

*Figure 5.2: From source formats to a common, enriched schema*



<a id="sec_5_2_1"></a>

### 5.2.1 Parsing and Normalization

**Definition.** Parsing extracts fields from raw events; normalization maps those fields to a common schema with consistent names, types and values.

**Purpose.** Normalization lets detections, hunts and investigations work across sources without knowing each source’s format.

**What it includes.** Parsers for each source format; field mapping to the common schema; value normalization for things such as timestamps, user names, host names and outcomes; handling of format changes; and retention of the raw event for evidence.

**Why it is needed.** Without normalization, a detection for suspicious sign-ins must be written separately for each source, and an investigator must know the field names of every system.

Normalization can happen at ingest, at query time or both. Normalizing at ingest makes queries fast and simple but requires parsers to be maintained as sources change; normalizing at query time keeps raw data and defers the work, at the cost of slower and more complex queries. Many organizations combine them: normalize at ingest for high-value sources used by detections, and at query time for less frequently used data in cheaper storage. In either case, the raw event should be kept, because evidence and investigations sometimes need fields that the schema does not hold.

<a id="sec_5_2_2"></a>

### 5.2.2 Common Schemas

**Definition.** A common schema is a shared data model for security events, defining event classes, fields and values that sources are mapped to.

**Purpose.** A common schema lets tools, detections and teams exchange and reuse content.

**What it includes.** Open schemas such as the <span data-source="ocsf">Open Cybersecurity Schema Framework</span> (OCSF), an open-source project started in 2022 by a group of security vendors and now hosted by the Linux Foundation; vendor schemas used by specific SIEM platforms; the OpenTelemetry semantic conventions, into which the Elastic Common Schema was contributed in 2023; and the organization’s own extensions.

**Why it is needed.** Every tool has its own data model. Without a common one, moving between tools or combining data from several requires extensive translation.

OCSF organizes events into categories and classes, such as authentication, process activity, network activity and API activity, with shared objects for users, devices and resources. A growing number of security products and cloud services can emit or convert to OCSF. The choice of schema matters less than having one and applying it consistently. Organizations bound to a single SIEM often use its native schema; those that combine a SIEM with a data lake or want portability across tools increasingly choose OCSF.

<a id="sec_5_2_3"></a>

### 5.2.3 Enrichment

**Definition.** Enrichment is the addition of context to events, such as asset owner, criticality, user role, geolocation or threat intelligence matches.

**Purpose.** Enrichment lets detections and analysts judge events by their significance without looking up context manually.

**What it includes.** Asset inventory data: owner, business service, crown jewel status, environment; identity data: department, role, privileged status, employment status; network context: internal zones, store identifiers; threat intelligence matches; and geolocation of addresses.

**Why it is needed.** A sign-in from an unusual country matters more for a privileged administrator than for a test account. Without enrichment, analysts must find that out for every alert.

Enrichment is only as good as its sources. An asset inventory that is incomplete or stale produces misleading context, such as a crown jewel server labelled as a test system. Enrichment should record the time and source of the context it adds, because investigations need to know what an asset or user looked like at the time of an event, not today. Enriching at ingest adds context permanently but costs storage and processing; enriching at query time keeps data lean but depends on context sources being available and historically accurate.

<a id="sec_5_2_4"></a>

### 5.2.4 Data Quality

**Definition.** Telemetry data quality is the degree to which events are complete, accurate, timely and consistent.

**Purpose.** Quality assurance prevents detections and investigations from failing because of bad data.

**What it includes.** Timestamp accuracy and time zone handling; clock synchronization across sources; completeness of required fields; latency from event to searchability; duplicate events; parsing failure rates; and monitoring of all of these.

**Why it is needed.** A detection that correlates events within five minutes fails if clocks differ by ten. A parser that silently drops a field breaks every detection that uses it.

Time is the most common quality problem. Sources that log in local time without a zone, devices with drifting clocks and pipelines that replace event time with ingest time all corrupt timelines. Requiring synchronized clocks and UTC timestamps with explicit zones, and monitoring latency per source, prevents most problems. Parsing failure rates should be monitored per source, with alerts when they rise, because vendor updates often change log formats without warning.

<a id="sec_5_2_5"></a>

### 5.2.5 Schema Governance

**Definition.** Schema governance is the process for maintaining the common schema, approving extensions and coordinating changes across sources, parsers and detections.

**Purpose.** Governance prevents the schema from fragmenting and protects detections from breaking changes.

**What it includes.** An owner for the schema; a process for adding fields and event classes; versioning; impact analysis of changes on parsers and detections; documentation for detection engineers and application teams; and tests that validate parsers against sample events.

**Why it is needed.** Schemas drift: each team adds fields with slightly different names, and detections written against one version break when another is introduced.

The telemetry platform team described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> is the natural owner. Parsers and mappings should be kept in version control with tests that run sample events through them, in the same way that detections are tested in Chapter 6. When a source changes format, the failing test should be the first warning, not a missed detection weeks later.

**Example.** The reference retailer’s SIEM used its vendor’s schema for some sources and raw fields for others, so detection engineers wrote source-specific rules. The telemetry platform team adopted <span data-source="ocsf">OCSF</span> as the common schema for new sources and for the data lake, mapped the 20 highest-value existing sources to it, and added enrichment from the asset inventory and the identity provider at ingest. Parsers were moved into version control with sample events for each source and tests in the pipeline’s build.

> [!WARNING]
>
> ### Common Pitfall
>
> Silent parser drift. A vendor update changes a log format, the parser fails quietly, and fields used by detections arrive empty. Nothing alerts, because the events still arrive. Test parsers against sample events in version control, monitor parsing failure rates and required field completeness per source, and alert on changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where normalization happens.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At ingest | High-value sources used by real-time detections | Fast, simple queries; parser maintenance |
> | At query time | Large volumes in cheap storage; infrequent use | Low ingest cost; slower, more complex queries |
> | Hybrid by tier | Mixed SIEM and data lake architecture | Balanced; two normalization paths to maintain |

<a id="sec-telemetry-pipelines"></a>

## 5.3 Pipelines, Routing and Cost

Between sources and storage sits the telemetry pipeline: agents, collectors, buffers and processors that move data, transform it and decide where it goes. A well-designed pipeline is one of the most effective ways to control cost and improve quality. This section describes pipeline architecture, routing by value, reduction techniques, reliability and the economics of telemetry. <a href="#fig-5-3">Figure 5.3</a> shows a telemetry pipeline routing data by value.



<a id="fig-5-3"></a>

![A telemetry pipeline routing data by value](../../assets/diagrams/rendered/ch05-pipeline.png)

*Figure 5.3: A telemetry pipeline routing data by value*



<a id="sec_5_3_1"></a>

### 5.3.1 Pipeline Architecture

**Definition.** A telemetry pipeline is the set of components that collect events from sources, process them and deliver them to one or more destinations.

**Purpose.** A pipeline decouples sources from destinations, so that data can be shaped, routed and protected independently of the tools that store it.

**What it includes.** Agents and collectors at sources; transport with encryption and authentication; buffering and queuing to absorb bursts and outages; processing for parsing, filtering, enrichment and transformation; routing to destinations; and monitoring of throughput, latency and loss.

**Why it is needed.** When sources send directly to the SIEM, every change of tool means reconfiguring every source, and there is no place to reduce or reshape data before it is paid for.

The *Solutions Architecture Handbook* describes telemetry pipelines for observability in [Section 14.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1). Security and observability pipelines often collect the same data, such as application logs and cloud audit events. Sharing one pipeline, with routing to both security and observability destinations, avoids double collection and double cost. Open standards such as OpenTelemetry for collection and transport make this easier and reduce dependence on a single vendor’s agents.

<a id="sec_5_3_2"></a>

### 5.3.2 Routing by Value

**Definition.** Routing by value is the delivery of each type of telemetry to the destination whose cost and capability match its detection and investigation value.

**Purpose.** Routing lets high-value data go to fast, expensive analytics and lower-value data to cheaper storage, without losing it.

**What it includes.** A classification of data types by use: real-time detection, investigation and hunting, compliance only; destinations for each class, such as the SIEM, a security data lake or archive storage; rules in the pipeline that implement the classification; and review as detections change.

Each class of data goes to the destination that matches its use, as the table shows.

<a id="tbl-5-2"></a>



Table 5.2: Routing telemetry by use class

| Use class | Destination | Retention |
|:---|:---|:---|
| Real-time detection | SIEM | Short, hot storage |
| Investigation and hunting | Security data lake | Longer, cheaper storage with query on demand |
| Compliance only | Archive storage | As long as required, rarely queried |



**Why it is needed.** Sending all data to the most expensive destination wastes money; dropping data to save money loses evidence.

A practical classification has three classes. Data used by real-time detections goes to the SIEM. Data needed for investigations and hunting, but not for real-time detection, goes to a data lake with search. Data kept only for compliance or rare forensic needs goes to archive storage. The classification follows the detections: when a new detection needs data that is currently in the lake, either the data is routed to the SIEM or the detection runs as a scheduled query against the lake.

<a id="sec_5_3_3"></a>

### 5.3.3 Reduction Techniques

**Definition.** Telemetry reduction is the removal or compression of data that adds little value, applied in the pipeline before storage.

**Purpose.** Reduction lowers cost and noise without losing the information detections and investigations need.

**What it includes.** Filtering of events with no security value, such as debug logs and health checks; removal of redundant fields; deduplication; aggregation of high-volume repetitive events, such as allowed firewall connections, into summaries; sampling, used with great care; and conversion to efficient formats.

**Why it is needed.** A large share of telemetry volume typically comes from a few high-volume sources with low value per event.

Reduction must be guided by detections and investigation needs, not by volume alone. Aggregating allowed firewall connections into hourly summaries per source and destination may preserve what investigations need while reducing volume greatly; dropping them entirely may remove evidence of exfiltration. Sampling is rarely appropriate for security data, because the rare event is often the one that matters. Every reduction rule should be documented with its rationale and reviewed when detections change, and the raw data should, where affordable, still reach archive storage.

<a id="sec_5_3_4"></a>

### 5.3.4 Pipeline Reliability

**Definition.** Pipeline reliability is the ability of the telemetry pipeline to deliver data completely and on time despite failures and bursts.

**Purpose.** Reliability ensures that telemetry is available when it matters most, which is often during an incident when volumes spike.

**What it includes.** Buffering at sources and collectors; persistent queues; back-pressure handling; redundancy of collectors; monitoring of loss, latency and queue depth; alerts on source silence; and capacity planning for peaks such as sales events.

**Why it is needed.** Incidents often produce bursts of events, and some adversaries deliberately disable logging. A pipeline that drops data under load fails exactly when needed.

Silence detection is the most important reliability control: an alert when a source that normally sends data stops. It catches both technical failures and adversaries who disable logging, a technique <span data-source="mitre-attack">ATT&CK;</span> describes under impairing defences. Peak planning matters for retailers, whose telemetry volumes during seasonal sales can be several times normal. The pipeline should be load tested for those peaks, as reliability teams test their services.

<a id="sec_5_3_5"></a>

### 5.3.5 Telemetry Economics

**Definition.** Telemetry economics is the understanding and management of the costs of collecting, processing, storing and querying security data.

**Purpose.** Understanding cost drivers allows deliberate trade-offs rather than arbitrary cuts.

**What it includes.** Licensing models such as volume ingested, compute used or assets monitored; storage costs by tier; query and compute costs; egress costs from cloud providers; staff costs for operating the pipeline and platforms; cost per source and per detection; and forecasts as the estate grows.

**Why it is needed.** Telemetry costs grow with the estate. Without cost visibility, budgets force cuts that remove valuable data while expensive low-value data remains.

Cost per source is the most useful view. Allocating ingest and storage costs to each source type and comparing them with the detections and investigations each supports often reveals that a few high-volume sources consume most of the budget while supporting few detections. Licensing models matter: volume-based SIEM licences reward reduction in the pipeline, while asset-based licences do not. The decision of which platform to use, discussed next, should consider the licensing model as much as the features.

**Example.** The reference retailer’s sources sent directly to the SIEM, and the observability team ran a separate collection for application logs and cloud events. Analysis showed that firewall traffic logs accounted for about 210 GB of the 600 GB daily ingest but supported only three detections, while identity provider and cloud audit logs together accounted for less than 20 GB but supported over a third of all detections. The retailer introduced a shared telemetry pipeline, operated by the telemetry platform team, routing to both the SIEM and the observability platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Cutting by volume. Facing a budget limit, the team drops the sources it considers least important, without checking which detections depend on them. A detection silently stops working. Map every detection to the data it uses, and route or reduce data based on that map, with a test that fails when a detection loses its data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to control telemetry cost.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Drop low-priority sources | Severe budget pressure; no alternative storage | Immediate savings; permanent loss of evidence |
> | Reduce and route in a pipeline | Volume-based licensing; cheaper storage tier available | Large savings without loss; pipeline to operate |
> | Change licensing model | Volume growth outpaces budget | Predictable cost; may require platform change |

<a id="sec-telemetry-platforms"></a>

## 5.4 SIEM, Data Lake and Federated Search

The traditional answer to security telemetry was a SIEM: one platform that ingests, stores, correlates and searches everything. Rising volumes and costs have led many organizations to combine a SIEM with a security data lake or to search data where it lives. This section describes the roles of each, how they combine, and how to choose. <a href="#fig-5-4">Figure 5.4</a> shows storage and analytics tiers: SIEM, security data lake and archive.



<a id="fig-5-4"></a>

![Storage and analytics tiers: SIEM, security data lake and archive](../../assets/diagrams/rendered/ch05-tiers.png)

*Figure 5.4: Storage and analytics tiers: SIEM, security data lake and archive*



<a id="sec_5_4_1"></a>

### 5.4.1 The Security Information and Event Management Platform

**Definition.** A security information and event management (SIEM) platform collects, normalizes, stores and analyses security events, providing real-time detection, alerting, search and case workflows.

**Purpose.** The SIEM is the central analytics platform for security operations.

**What it includes.** Ingestion and parsing; real-time correlation and detection rules; search and dashboards; alert management and often case management; integration with threat intelligence and automation; and, in many products, user and entity behaviour analytics.

**Why it is needed.** Security operations needs one place where detections run across sources and analysts can investigate quickly.

The SIEM’s strength is fast, integrated analytics on recent, normalized data. Its weakness is cost at scale: most SIEM licensing makes it expensive to keep large volumes or long histories. Using the SIEM for everything leads to either high cost or short retention. Many organizations therefore keep the SIEM for detection-relevant data and recent history, and move other data elsewhere.

<a id="sec_5_4_2"></a>

### 5.4.2 The Security Data Lake

**Definition.** A security data lake stores large volumes of security telemetry in low-cost object storage in open formats, with query engines that can search it.

**Purpose.** The lake provides long retention and large-scale analytics at much lower cost than a SIEM.

**What it includes.** Object storage with open columnar formats; a catalogue of tables and schemas, often OCSF-based; query engines for interactive search and batch analytics; access controls and audit; and integration with the SIEM for detections and investigations.

**Why it is needed.** Investigations and hunts often need months of history and data that real-time detections do not use. Keeping that data in the SIEM is unaffordable for many organizations.

The data lake trades speed and convenience for cost and scale. Queries are slower and analysts need skills in the query language. Some cloud providers offer security data lake services that store data in <span data-source="ocsf">OCSF</span> and open formats. A data lake also supports detections that need large-scale analysis, such as baselines of normal behaviour over months, which are expensive in a SIEM. The *Enterprise Architecture Handbook*’s technology reference model in [Section 13.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model) is a useful place to record which platform serves which purpose, so that security does not build a parallel data estate.

<a id="sec_5_4_3"></a>

### 5.4.3 Federated Search

**Definition.** Federated search is the ability to query data in several stores — the SIEM, data lakes, cloud provider logs and SaaS platforms — from one interface without first copying it to one place.

**Purpose.** Federation lets analysts investigate across data that is too expensive or too sensitive to centralize.

**What it includes.** Connectors to data stores; query translation; consistent schemas or mappings across stores; access control that respects each store’s rules; and performance limits for queries over large remote data.

**Why it is needed.** Some data, such as cloud provider logs or SaaS audit logs, already sits in searchable stores. Copying it all to a SIEM duplicates cost.

Federated search is useful for investigations and hunts but rarely for real-time detection, which needs data in one place with predictable latency. It also depends on consistent schemas: a query across stores that use different field names returns partial results. Federation works best as a complement to a SIEM and a data lake, not as a replacement for either.

<a id="sec_5_4_4"></a>

### 5.4.4 Choosing an Architecture

**Definition.** The telemetry platform architecture is the combination of SIEM, data lake, federated search and archive that the organization uses, and the division of data among them.

**Purpose.** A deliberate architecture balances detection capability, investigation depth, cost and operational effort.

**What it includes.** The role of each platform; data classes and their routing; retention per tier; query and detection capabilities per tier; the skills and team needed; vendor dependence and exit; and costs over several years.

<a id="tbl-5-3"></a>



Table 5.3: Market examples of security operations platforms by role (December 2026)

| Role | Cloud provider offerings | Independent vendors | Open source |
|:---|:---|:---|:---|
| SIEM | <span data-product="google-security-operations">Google Security Operations</span>, <span data-product="microsoft-sentinel">Microsoft Sentinel</span> | <span data-product="crowdstrike-falcon-next-gen-siem">CrowdStrike Falcon Next-Gen SIEM</span>, <span data-product="elastic-security">Elastic Security</span>, <span data-product="splunk-enterprise-security">Splunk Enterprise Security</span>, <span data-product="sumo-logic">Sumo Logic</span> | <span data-product="wazuh">Wazuh</span> |
| Security data lake | <span data-product="amazon-security-lake">Amazon Security Lake</span> | <span data-product="cribl-lake">Cribl Lake</span>, <span data-product="databricks">Databricks</span>, <span data-product="snowflake">Snowflake</span> | <span data-product="clickhouse">ClickHouse</span> with own pipelines, <span data-product="opensearch">OpenSearch</span> |
| Extended detection and response (XDR) | <span data-product="microsoft-defender-xdr">Microsoft Defender XDR</span> | <span data-product="crowdstrike-falcon">CrowdStrike Falcon</span>, <span data-product="cortex-xdr">Palo Alto Networks Cortex XDR</span>, <span data-product="sentinelone-singularity">SentinelOne Singularity</span>, <span data-product="trend-vision-one">TrendAI Vision One</span> | — |
| Orchestration (SOAR) | <span data-product="google-security-operations">Google Security Operations SOAR</span>, <span data-product="microsoft-sentinel-playbooks">Microsoft Sentinel playbooks</span> | <span data-product="cortex-xsoar">Palo Alto Networks Cortex XSOAR</span>, <span data-product="splunk-soar">Splunk SOAR</span>, <span data-product="tines">Tines</span>, <span data-product="torq">Torq</span> | <span data-product="shuffle">Shuffle</span> |
| Telemetry pipelines | Built into several SIEM platforms | <span data-product="cribl-stream">Cribl Stream</span> | <span data-product="fluent-bit">Fluent Bit</span>, <span data-product="opentelemetry-collector">OpenTelemetry Collector</span>, <span data-product="vector">Vector</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The roles overlap more each year. A SIEM keeps detection-relevant data hot and runs correlation rules. A security data lake stores large volumes cheaply in open formats such as <span data-source="ocsf">OCSF</span> and Parquet, and is queried for investigations and hunting. XDR starts from the vendor’s own endpoint sensors and adds identity, mail and cloud signals, with response built in. SOAR runs playbooks across tools (<a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a>), and many SIEM and XDR platforms now include it. Telemetry pipelines filter and route data before it reaches any of them (<a href="#sec-telemetry-pipelines">Section 5.3</a>). The choice turns on the data classes, where the data must stay, the skills of the team and the cost of leaving: open schemas and a pipeline under the organization’s control keep the exit possible.

**Why it is needed.** Platform choices are expensive to change and shape what security operations can do for years.

For most mid-sized organizations, a tiered architecture works well: a SIEM for detection-relevant data with 60 to 90 days of hot retention, a security data lake for investigation data and longer history, and archive storage for compliance. Smaller organizations may do well with a SIEM alone; very large ones may build detection pipelines directly on a data lake. The key is to decide by data class and use, not by the features of a single product.

<a id="sec_5_4_5"></a>

### 5.4.5 Platform Operations

**Definition.** Platform operations is the running of the telemetry platforms, including capacity, performance, upgrades, access and cost management.

**Purpose.** Good operations keep the platforms reliable, affordable and secure.

**What it includes.** Capacity and performance monitoring; upgrades and patching; access control for analysts, engineers and providers; audit of access to sensitive telemetry; backup of configuration and content; cost reporting; and service levels for the platform’s customers.

**Why it is needed.** Telemetry platforms hold some of the organization’s most sensitive data, including user activity and security findings. Poorly operated platforms become both a reliability and a security risk.

Access to telemetry deserves particular care. Security logs contain personal data, details of vulnerabilities and evidence of investigations. Access should follow least privilege, be logged and be reviewed, and providers’ access should be limited to what their service needs. The telemetry platform team runs the platforms as a service, in the Team Topologies sense described in <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a>, with service levels for availability and search latency.

**Example.** The reference retailer’s SIEM kept 30 days of data at a licence cost of about 0.9 million euros a year, and anything older was deleted. Investigations into the externally discovered incidents in <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> had found that the relevant logs were already gone. The retailer decided on a tiered architecture: the SIEM for detection-relevant data with 90 days of hot retention, a security data lake in its primary cloud using <span data-source="ocsf">OCSF</span> and open formats with 13 months of retention, and archive storage for audit logs with longer legal requirements. Federated search covered the cloud provider and the two largest SaaS platforms.

> [!WARNING]
>
> ### Common Pitfall
>
> The SIEM as the only store. All telemetry goes to the SIEM, so cost limits retention to weeks, and investigations into long-running intrusions find the evidence already deleted. Separate detection-relevant data from investigation data, keep long history in a cheaper tier and make it searchable before you need it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the telemetry platform architecture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SIEM only | Small estate; moderate volumes | Simple operations; cost limits retention and scale |
> | SIEM plus security data lake | Mid-sized or large estate; long investigations | Lower cost per GB and long history; two platforms |
> | Data lake with detection engine | Very large volumes; strong engineering team | Most scalable; highest engineering effort |

<a id="sec-telemetry-retention-integrity"></a>

## 5.5 Retention, Integrity, Audit Trails and Legal Hold

Telemetry that is deleted too soon, altered by an adversary or rejected as evidence fails when it matters most. This section describes retention policy, integrity protection, audit trails, legal hold and the privacy obligations that apply to security data. <a href="#fig-5-5">Figure 5.5</a> shows retention, immutable storage and legal hold.



<a id="fig-5-5"></a>

![Retention, immutable storage and legal hold](../../assets/diagrams/rendered/ch05-retention-hold.png)

*Figure 5.5: Retention, immutable storage and legal hold*



<a id="sec_5_5_1"></a>

### 5.5.1 Retention Policy

**Definition.** A retention policy defines how long each class of telemetry is kept in each storage tier and when it is deleted.

**Purpose.** Retention balances investigation needs, legal obligations, privacy and cost.

**What it includes.** Retention periods per data class and tier; legal and regulatory minimums and maximums; investigation needs based on typical dwell times; deletion procedures; exceptions for legal hold; and periodic review.

**Why it is needed.** Too short a retention loses evidence; too long a retention increases cost and privacy risk.

Retention for investigation should reflect how long intrusions go unnoticed. Dwell times reported in industry studies have fallen over the past decade but remain weeks for many intrusions and months for some, particularly those discovered by third parties. A common pattern is 90 days of hot data for detection and fast investigation, and 12 months or more in a cheaper tier. The United States Office of Management and Budget memorandum M-26-14 of May 2026, which replaced M-21-31, for example, requires federal agencies to keep logs actively searchable for at least six months and retrievable for one year, which gives a useful reference point even outside its scope.

<a id="sec_5_5_2"></a>

### 5.5.2 Integrity Protection

**Definition.** Telemetry integrity protection is the set of controls that prevent or detect alteration and deletion of security data.

**Purpose.** Integrity ensures that telemetry reflects what actually happened and can be trusted in investigations and as evidence.

**What it includes.** Write-once or immutable storage for critical logs; separation of telemetry storage from the systems that generate it; restricted administrative access to telemetry platforms; cryptographic hashing or signing of log batches; alerting on deletion or configuration changes; and copies outside the reach of compromised administrator accounts.

**Why it is needed.** Adversaries delete and modify logs to hide their activity. Ransomware operators target backups and log stores alike.

The most important protection is separation: an adversary who gains administrative access to production systems should not thereby gain the ability to delete their logs. Sending logs off the source system quickly, to storage in a separate account or tenant with different administrators and immutable retention, achieves this. Cloud object storage with retention locks is an affordable way to protect audit logs and critical security telemetry.

<a id="sec_5_5_3"></a>

### 5.5.3 Audit Trails

**Definition.** Audit trails are records of who did what, when and with what result, kept for accountability, compliance and investigation.

**Purpose.** Audit trails make actions attributable and support both security investigations and compliance evidence.

**What it includes.** Administrative actions on systems and platforms; access to sensitive data; changes to security configurations; actions of service accounts and automation; and actions on the telemetry platforms themselves.

**Why it is needed.** Investigations depend on knowing which account performed an action. Regulations and standards such as <span data-source="pci-dss-4-0-1">PCI DSS</span> require audit trails for systems in their scope.

The audit trail design in [Section 13.7.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_7_2) covers what applications should record. For security operations, two points matter. First, audit trails of the telemetry platforms themselves — who searched what, who changed rules, who deleted data — are needed both to detect insider misuse and to defend the integrity of evidence. Second, actions by automation and AI agents must be attributable to the identity that performed them, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity) emphasizes for delivery pipelines.

<a id="sec_5_5_4"></a>

### 5.5.4 Legal Hold

**Definition.** Legal hold is the suspension of normal deletion for data that may be relevant to an investigation, litigation or regulatory inquiry.

**Purpose.** Legal hold ensures that relevant data is preserved even when retention policy would delete it.

**What it includes.** A procedure, triggered by legal counsel, to identify relevant data; technical mechanisms to exempt that data from deletion in each storage tier; records of what is held and why; release procedures; and coordination with forensic preservation.

**Why it is needed.** Significant incidents often lead to litigation or regulatory inquiries that last longer than standard retention periods.

Legal hold must work in every tier, including the data lake and archive, and for data held by providers. It should be tested: a hold applied to a sample data set should demonstrably survive the normal deletion cycle. The incident response plan in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> should include the trigger for legal hold, so that it is applied early in significant incidents rather than after data has expired.

<a id="sec_5_5_5"></a>

### 5.5.5 Privacy and Proportionality

**Definition.** Privacy in security telemetry is the application of data protection principles, such as purpose limitation, minimization and proportionality, to the collection and use of security data.

**Purpose.** Privacy safeguards ensure that security monitoring is lawful, proportionate and trusted by employees and customers.

**What it includes.** A lawful basis for processing, often legitimate interests or legal obligation under <span data-source="eu-regulation-2016-679">GDPR</span>; data protection impact assessments for monitoring; minimization and pseudonymization where possible; access controls and audit for sensitive data; retention limits; transparency to employees; and works council or employee representative consultation where required.

**Why it is needed.** Security telemetry contains personal data about employees and customers. Monitoring that is disproportionate or opaque can be unlawful and erode trust.

Security and privacy are not opposed. Retention limits, access controls and audit trails serve both. The data protection officer should be involved in telemetry requirements and in retention decisions, and monitoring of employees should be documented, proportionate and, in many European countries, discussed with employee representatives. A data protection impact assessment for the telemetry platform, updated when significant new sources are added, provides a record of these decisions.

**Example.** The reference retailer had deleted all security telemetry after 30 days by default. The new retention policy sets 90 days in the SIEM, 13 months in the security data lake, and longer periods in immutable archive storage only for audit logs where <span data-source="pci-dss-4-0-1">PCI DSS</span> or other obligations require them. Telemetry is written to a separate cloud account with its own administrators and retention locks. Legal hold is triggered by counsel through a documented procedure, and a data protection impact assessment, agreed with the data protection officer and discussed with employee representatives, covers employee monitoring.

> [!WARNING]
>
> ### Common Pitfall
>
> Logs within the adversary’s reach. Telemetry is stored on systems administered by the same accounts that manage production. An adversary with domain administrator rights deletes the logs of their own activity. Send critical telemetry quickly to storage in a separate account with different administrators and immutable retention.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a retention approach for investigation data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | 30 to 90 days in the SIEM only | Small budget; low regulatory demand | Low cost; long intrusions cannot be investigated |
> | 90 days hot plus 12 months or more in a cheaper tier | Most organizations | Investigations possible; two tiers to operate |
> | Multi-year retention for all data | Strong regulatory or litigation needs | Maximum evidence; high cost and privacy burden |

<a id="sec-telemetry-worked-example"></a>

## 5.6 Worked Example — Halving Ingest Cost Without Losing Coverage

**Context and constraints.** The reference retailer’s SIEM licence, based on daily ingest volume, cost about 0.9 million euros a year for about 600 GB a day, and renewal quotes showed a further 20 percent increase. At the same time, the telemetry requirements exercise had identified 23 required source types not yet collected, which would add volume. The 12-month plan from <a href="ch01-detection-and-response-foundations.md#sec-detection-response-foundations">Chapter 1</a> had no budget for a larger licence. The CISO asked the telemetry platform team to reduce SIEM ingest substantially while raising coverage of required sources.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-5-4"></a>



Table 5.4: Options considered for halving ingest cost

| Option | Approach | Main drawback |
|:---|:---|:---|
| Drop sources | Stop collecting firewall traffic and proxy logs | Immediate saving; loses evidence for exfiltration and command-and-control |
| Change SIEM vendor | Move to a product with a different licensing model | Possible saving; a year of migration and retraining |
| Pipeline and tiering | Shared pipeline, routing by value, reduction, security data lake | Engineering effort; detections must be mapped to data |



**Outcome.** The retailer chose the pipeline and tiering approach. The team first mapped every active detection to the fields and sources it used. Firewall allowed-connection logs were aggregated into hourly summaries in the SIEM, with full records sent to the data lake. DNS query logs were routed to the lake, with only queries matching threat intelligence or rare-domain filters sent to the SIEM. Debug and health check events were dropped. Endpoint telemetry was filtered to the event types used by detections, with full telemetry kept for 30 days on the endpoint platform. The 23 missing source types, mostly low-volume identity, cloud and application events, were added to the SIEM. <a href="#fig-5-6">Figure 5.6</a> shows SIEM ingest before and after routing by value.



<a id="fig-5-6"></a>

![SIEM ingest before and after routing by value](../../assets/diagrams/rendered/ch05-cost.png)

*Figure 5.6: SIEM ingest before and after routing by value*



**Costs and measures.** The work took the telemetry platform team about 70 person-days over four months, with lake storage and query costs of about 0.1 million euros a year. SIEM ingest fell from about 600 GB to about 290 GB a day, and the renegotiated licence cost about 0.5 million euros a year. Coverage of required sources — parsed, searchable and validated — rose from 54 percent to 96 percent for crown jewels, and investigation history grew from 30 days to 13 months. The observability team retired its separate collection for application and cloud logs.

**Failure scenario.** Three weeks after DNS logs were moved to the lake, a purple team exercise found that a detection for command-and-control beaconing over DNS no longer fired. The detection had been mapped to the proxy logs it originally used, but a later revision had added DNS as a second source, and the mapping had not been updated. The DNS filter sent only threat intelligence matches and rare domains to the SIEM, not the regular query intervals the detection looked for. The detection was rewritten as a scheduled query against the lake, every detection now declares its data sources in its metadata, and pipeline routing changes are checked automatically against those declarations before deployment.

> [!NOTE]
>
> ### Review Checklist — Security Telemetry Architecture
>
> - □ Telemetry requirements are derived from priority techniques, crown jewels and investigation questions.
> - □ Identity, cloud control plane and application security events are collected, not only network and endpoint data.
> - □ Coverage is measured as parsed, searchable and validated, with daily synthetic events per source type.
> - □ Telemetry needs are checked before new SaaS services and suppliers are adopted.
> - □ A common schema is applied consistently, with parsers in version control and tested.
> - □ A shared pipeline routes data by value to SIEM, data lake and archive tiers.
> - □ Every detection declares its data sources, and routing changes are checked against them.
> - □ Source silence and volume drops raise alerts.
> - □ Retention reflects investigation needs, legal obligations and privacy, with legal hold tested in every tier.
> - □ Critical telemetry is stored outside the reach of production administrators, with immutable retention.

*Developed as a case:* [Halving SIEM ingest without losing coverage](https://cesarcastrocuba.github.io/docforge-detection-response/site/telemetry-half-cost/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- The first question in telemetry architecture is which data is needed, answered from the threat profile and the crown jewels.
- Telemetry arrives in hundreds of formats, and normalization to a schema makes detections and searches work across sources.
- A telemetry pipeline that reduces and routes data is one of the most effective ways to control cost without losing coverage.
- Rising volumes have led many organizations from a SIEM alone to a SIEM with a security data lake or federated search.
- Telemetry deleted too soon, altered or rejected as evidence fails when it matters most, so retention, integrity and legal hold need design.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  What do threat- and asset-driven requirements give that collecting everything or a compliance minimum does not (<a href="#sec-telemetry-sources-coverage">Section 5.1</a>)?
2.  Where should normalization happen, and what does each choice cost (<a href="#sec-telemetry-normalization">Section 5.2</a>)?
3.  What are the options for controlling telemetry cost, and what does each risk (<a href="#sec-telemetry-pipelines">Section 5.3</a>)?
4.  When does a security data lake beside the SIEM pay off (<a href="#sec-telemetry-platforms">Section 5.4</a>)?
5.  In halving ingest cost, why did a DNS beaconing detection stop firing, and what did it show about mapping detections to sources (<a href="#sec-telemetry-worked-example">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Kent, K. and Souppaya, M. *Guide to Computer Security Log Management*. NIST SP 800-92, 2006.
- Scarfone, K. and Souppaya, M. *Cybersecurity Log Management Planning Guide*. NIST SP 800-92 Revision 1, initial public draft, 2023.
- Australian Signals Directorate and partners, including CISA. *Best Practices for Event Logging and Threat Detection*. 2024.
- Office of Management and Budget. *Ensuring Effective and Efficient Agency Logging and Network Visibility to Defend Against Evolving Cyber Threats*. Memorandum M-26-14, May 2026.
- Open Cybersecurity Schema Framework project. *OCSF Schema*. Current version.
- Majors, C. et al. *Observability Engineering*, 2nd ed. O’Reilly, 2026.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version. Data sources.
- Australian Signals Directorate’s Australian Cyber Security Centre, CISA and partner agencies. *Implementing SIEM and SOAR Platforms: Executive Guidance* and *Practitioner Guidance*. 2025.

<!-- /library -->

- Section 5.2 in the data trilogy: *Data Engineering Handbook*, [Section 2.5, Schemas and Registries](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch02-data-formats-serialization.md#sec-schemas-registries).
- Section 5.3 in the data trilogy: *Data Engineering Handbook*, [Section 19.5, Cost Control in Code](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.md#sec-cost-control-in-code).
- Section 5.4 in the data trilogy: *Data Architecture Handbook*, [Section 12.1, The Data Lake Idea](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lake-idea) and [Section 13.1, Lakehouse Architecture](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-architecture).
- Section 5.5 in the data trilogy: *Data Governance Handbook*, [Section 16.3, Legal Hold and eDiscovery](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-legal-hold-and-ediscovery) and [Section 16.4, Retention in Backups, Logs and Indexes](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-in-backups-logs-indexes).

---

← [4. Incident Response Readiness](ch04-incident-response-readiness.md) · [Contents](../../README.md) · [6. Detection Engineering](ch06-detection-engineering.md) →
