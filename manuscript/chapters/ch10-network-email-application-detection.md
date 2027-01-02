← [9. Cloud and SaaS Detection](ch09-cloud-saas-detection.md) · [Contents](../../README.md) · [11. Threat Hunting and Deception](ch11-threat-hunting-deception.md) →

<a id="sec-network-email-application-detection"></a>

# 10. Network, Email and Application Detection

Endpoints, identities and cloud control planes are where adversaries act; networks, email and applications are where many of their actions pass or begin. Network telemetry shows connections that no endpoint sensor sees, such as those of unmanaged devices and store equipment. Email remains the most common entry point for phishing and the main channel for business email compromise. The organization’s own applications and APIs are where customers are attacked and where fraud happens, often without any malware or intrusion in the classic sense. And applications that use large language models introduce new kinds of abuse. This chapter describes network security monitoring, DNS and egress analytics, email and business email compromise detection, application, API and fraud detection, and the detection of abuse of AI applications. It builds on the telemetry architecture in [Section 14.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1) and complements the network and application security architecture of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Network logs are collected in volume, but few detections use them.
> - Devices without endpoint sensors, such as store equipment, are visible only on the network.
> - Business email compromise has caused losses, or nearly so, and detection relies on staff vigilance.
> - Customer accounts are attacked by credential stuffing and bots, and the security and fraud teams see different parts of it.
> - Customer-facing AI assistants are being launched without a plan for detecting their misuse.

> [!TIP]
>
> ### Key Takeaway
>
> Use network, DNS and egress telemetry where it sees what other sources cannot; treat email as both an entry point and a fraud channel; instrument applications and APIs to detect abuse of business functions, working jointly with fraud teams; and monitor AI applications for prompt injection, data leakage and cost abuse — covering every channel through which the same attack can arrive.

<a id="sec-network-security-monitoring"></a>

## 10.1 Network Security Monitoring

Network security monitoring is the collection and analysis of network data to detect and investigate intrusions. Its value has changed as traffic has become encrypted and workloads have moved to the cloud, but it remains essential for unmanaged devices, east-west traffic and investigations. This section describes what network monitoring can still see, the types of network data, network detection approaches, encrypted traffic analysis and placement of sensors. <a href="#fig-10-1">Figure 10.1</a> shows network monitoring points across stores, data centres and clouds.



<a id="fig-10-1"></a>

![Network monitoring points across stores, data centres and clouds](../../assets/diagrams/rendered/ch10-network.png)

*Figure 10.1: Network monitoring points across stores, data centres and clouds*



<a id="sec_10_1_1"></a>

### 10.1.1 The Role of Network Monitoring Today

**Definition.** The role of network monitoring is the set of detection and investigation needs that network telemetry serves best, alongside endpoint, identity and cloud telemetry.

**Purpose.** Defining the role avoids both over-investment in network data that duplicates other sources and neglect of what only the network shows.

**What it includes.** Visibility into devices without endpoint sensors, such as store equipment, printers, building systems and appliances; east-west traffic between segments and services; communication with adversary infrastructure; data volumes leaving the organization; protocol misuse; and independent evidence that does not depend on a possibly compromised host.

**Why it is needed.** An adversary who disables the endpoint sensor on a host cannot hide that host’s network connections from a sensor elsewhere.

Richard Bejtlich’s *The Practice of Network Security Monitoring* argued that network data provides independent, comprehensive evidence of intrusions. Encryption has reduced visibility into content, but connection metadata — who talked to whom, when, how much and with which protocol — remains visible and valuable. The question for each environment is which network data adds information that other sources do not provide, and at what cost.

<a id="sec_10_1_2"></a>

### 10.1.2 Types of Network Data

**Definition.** Network data types are the forms in which network activity is recorded, from full packet capture to flow summaries.

**Purpose.** Choosing the right type for each location balances detail, cost and privacy.

**What it includes.** Full packet capture, recording entire packets; protocol metadata, recording parsed details of connections and application protocols, as produced by network security monitors such as Zeek (a labelled example); flow records, summarizing connections by addresses, ports, bytes and times; firewall and proxy logs; and cloud flow logs.

**Why it is needed.** Full capture everywhere is unaffordable; flow alone misses protocol details useful for detection and investigation.

Protocol metadata is usually the best balance for detection: it records connection details, DNS queries, TLS handshake parameters, HTTP requests where visible and file transfers, at a fraction of the volume of full capture. Full packet capture is useful at a few strategic points, such as the internet edge or the cardholder data environment, kept for days rather than months, to support investigation of specific incidents. Flow records and firewall logs give broad coverage cheaply and, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described, can be aggregated in the pipeline.

<a id="sec_10_1_3"></a>

### 10.1.3 Network Detection Approaches

**Definition.** Network detection approaches are the methods used to find malicious activity in network data, such as signatures, behavioural rules, anomaly detection and threat intelligence matching.

**Purpose.** Different approaches catch different threats; combining them gives broader coverage.

**What it includes.** Intrusion detection signatures for known exploits and malware traffic; behavioural rules for patterns such as scanning, beaconing and lateral movement protocols between workstations; anomaly detection on volumes, destinations and timing; threat intelligence matching on addresses and domains; and network detection and response products that combine these.

**Why it is needed.** Each approach has blind spots. Signatures miss novel attacks; anomaly detection is noisy; intelligence matching misses new infrastructure.

Behavioural rules based on segmentation are often the most precise network detections. The segmentation designed in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-segmentation) defines which zones should talk to which. A connection from a store till to anything other than its store server and payment endpoints, or from a workstation segment directly to a database segment, violates the design and deserves attention whether or not it matches a signature. Beaconing detection, which looks for regular connections to the same destination, catches command-and-control channels that blend into normal web traffic.

<a id="sec_10_1_4"></a>

### 10.1.4 Encrypted Traffic Analysis

**Definition.** Encrypted traffic analysis is the detection of malicious activity in encrypted connections without decrypting them, using metadata such as handshake parameters, certificates, timing and sizes.

**Purpose.** It preserves detection capability as most traffic becomes encrypted, without the cost and privacy implications of decryption.

**What it includes.** TLS client and server fingerprints, such as the JA3 method and its successor JA4 family; certificate attributes such as issuer, validity and subject; server name indication values; connection timing and size patterns; and selective decryption where policy permits.

**Why it is needed.** Most malware command-and-control traffic is encrypted. Without encrypted traffic analysis, network monitoring sees only that a connection happened.

Fingerprints identify client software by the way it negotiates TLS; a fingerprint associated with known malware or with tools unusual in the environment is a useful signal, though adversaries can mimic common browsers. Certificates offer further signals: self-signed or newly issued certificates for domains registered days ago are suspicious. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-egress-control) describes the retailer’s selective TLS inspection, with a bypass list agreed with the works council; detection should make the most of metadata where decryption is not used.

<a id="sec_10_1_5"></a>

### 10.1.5 Sensor Placement

**Definition.** Sensor placement is the choice of where in the network to collect monitoring data.

**Purpose.** Good placement maximizes visibility of relevant traffic for a given cost.

**What it includes.** The internet edge; boundaries between security zones; the cardholder data environment; data centre core and east-west traffic; store gateways; cloud virtual networks through flow logs and traffic mirroring; and remote access gateways.

**Why it is needed.** Sensors in the wrong places see only traffic that other controls already handle, while missing the paths adversaries use.

Placement should follow the threat profile and segmentation. Zone boundaries are high-value points because they see traffic that crosses trust levels. Store gateways give visibility into hundreds of sites from a few aggregation points and are the main source of telemetry for devices that cannot run sensors. In cloud environments, flow logs provide broad metadata cheaply, and traffic mirroring can feed a sensor for selected networks where protocol detail is needed.

**Example.** The reference retailer collected firewall logs in large volume but had no network security monitor. It deployed protocol metadata sensors at the internet edge, the data centre core, the cardholder data environment and the aggregation points for store traffic, and enabled flow logs in all cloud networks. Full packet capture, kept for seven days, was enabled at the internet edge and the cardholder data environment. Detections were written for segmentation violations, beaconing and TLS fingerprints associated with tools in the threat profile.

> [!WARNING]
>
> ### Common Pitfall
>
> Volume without insight. Firewall logs consume the largest share of the SIEM budget, yet only a handful of detections use them. Decide what network data adds that other sources do not — unmanaged devices, east-west traffic, independent evidence — and collect protocol metadata at the points where it shows that.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary form of network telemetry.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Flow and firewall logs | Broad coverage at low cost | Cheap and wide; little protocol detail |
> | Protocol metadata at key points | Detection of beaconing, protocol misuse, unmanaged devices | Rich detection signals; sensors to operate |
> | Full packet capture | Specific high-value zones; short retention | Complete evidence; expensive and privacy-sensitive |

<a id="sec-dns-egress-analytics"></a>

## 10.2 DNS and Egress Analytics

Almost every intrusion needs to communicate outward: to receive commands, download tools or send stolen data. DNS queries and egress traffic are therefore among the most reliable places to detect adversaries, and egress controls are among the most effective ways to stop them. This section describes DNS telemetry, detections for command-and-control and tunnelling, protective DNS, egress control as detection, and exfiltration detection. <a href="#fig-10-2">Figure 10.2</a> shows DNS and egress logs as detection sources.



<a id="fig-10-2"></a>

![DNS and egress logs as detection sources](../../assets/diagrams/rendered/ch10-dns-egress.png)

*Figure 10.2: DNS and egress logs as detection sources*



<a id="sec_10_2_1"></a>

### 10.2.1 DNS Telemetry

**Definition.** DNS telemetry is the record of domain name queries and responses made by devices and workloads.

**Purpose.** It shows which external services every device tries to reach, including those it reaches through encrypted channels.

**What it includes.** Query logs from internal resolvers; cloud DNS query logs; responses with resolved addresses; encrypted DNS settings on devices and browsers that may bypass internal resolvers; and the mapping of queries to devices and users.

**Why it is needed.** DNS is used by nearly all legitimate and malicious traffic. Even when the subsequent connection is encrypted, the DNS query is often visible.

Encrypted DNS protocols, such as DNS over HTTPS, can bypass internal resolvers if devices and browsers are configured to use external services. For managed devices, policy should direct encrypted DNS to the organization’s resolvers, so that visibility is kept. Mapping queries to devices requires resolver logs to record the client address, and in environments with address translation, logs from resolvers placed before translation.

<a id="sec_10_2_2"></a>

### 10.2.2 Detecting Command-and-Control and Tunnelling

**Definition.** DNS-based command-and-control and tunnelling detection identifies malware that communicates through DNS, either by contacting adversary domains or by encoding data in DNS queries.

**Purpose.** It catches communication channels that other controls miss.

**What it includes.** Queries to domains generated by algorithms; queries to newly registered or rarely seen domains; high volumes of queries with long or random subdomains, indicating tunnelling; regular query intervals indicating beaconing; and queries to domains in threat intelligence.

**Why it is needed.** Many malware families rely on DNS for resilience and some use it as a covert channel through networks that block other traffic.

Rarity is one of the most useful signals: a domain queried by one device in the whole organization, registered last week, is worth examining. Rarity needs history, which the security data lake provides, and a list of the organization’s common domains to exclude. <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>’s failure scenario showed the importance of keeping the regular query intervals that beaconing detection needs when DNS data is routed to cheaper storage.

<a id="sec_10_2_3"></a>

### 10.2.3 Protective DNS

**Definition.** Protective DNS is a resolver service that blocks or redirects queries for domains known or suspected to be malicious.

**Purpose.** It prevents connections to adversary infrastructure and produces high-signal detection events when it blocks.

**What it includes.** Blocking based on threat intelligence, newly registered domain policies and category policies; logging of blocked queries; integration with the SIEM; and coverage of corporate devices off the network through device-level clients.

**Why it is needed.** Blocking at DNS stops many attacks before a connection is made and is cheap to deploy widely.

Several national cybersecurity agencies offer protective DNS services to public bodies and some private sectors, and many commercial services exist. A blocked query is both a prevention and a detection: the device that tried to reach a malicious domain may be infected and deserves investigation. As with automatic blocking in <a href="ch03-cyber-threat-intelligence.md#sec-cyber-threat-intelligence">Chapter 3</a>, blocking rules must avoid shared infrastructure that the organization’s own services depend on.

<a id="sec_10_2_4"></a>

### 10.2.4 Egress Control as Detection

**Definition.** Egress control as detection is the use of restrictive outbound network policies, such as default-deny egress for servers, both to block unexpected connections and to generate alerts when they are attempted.

**Purpose.** It turns the network design into a precise detection source.

**What it includes.** Default-deny egress from server segments and cloud workloads with explicit allow lists; proxies for allowed destinations; logging of denied connections; and alerts on denials from critical systems.

**Why it is needed.** When servers are allowed to reach only a handful of destinations, any attempt to reach another is suspicious.

The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-egress-control) describes the retailer’s default-deny server egress, with about nine destinations per application. Denied connections from such servers are high-precision signals: either a configuration change that should have updated the allow list, or an adversary trying to reach their infrastructure. Routing denied-connection events from crown jewel segments to the SIEM with high priority, while keeping others in the data lake, is a cheap and effective detection.

<a id="sec_10_2_5"></a>

### 10.2.5 Exfiltration Detection

**Definition.** Exfiltration detection identifies the transfer of data out of the organization by adversaries or insiders.

**Purpose.** It limits data loss and provides evidence for impact assessment and notification.

**What it includes.** Volume anomalies on outbound connections per host and destination; uploads to file-sharing and cloud storage services not used by the organization; data transfers to newly seen destinations; staging of archives before transfer; and correlation with data access logs.

**Why it is needed.** Data theft is the objective of many intrusions, including double-extortion ransomware.

Volume baselines per host are effective for servers, whose outbound traffic is regular; a database server that suddenly sends gigabytes to an unfamiliar destination is a clear signal. For workstations, whose traffic varies, detections focus on destinations: uploads to personal cloud storage or file transfer services not sanctioned by the organization. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-egress-control) described a volume baseline that caught an analytics export to a supplier’s test environment; similar baselines in detection produce precise alerts.

**Example.** The reference retailer’s internal resolvers logged queries but without client addresses for most stores, because store traffic was translated before reaching them. Resolver logging was moved to store gateways, protective DNS was enabled for all corporate and store devices, and denied egress from server segments was routed to the SIEM with crown jewel segments at high priority. In the first quarter, denied egress alerts produced 64 cases, of which 58 were configuration changes that had missed an allow list update and 6 were investigated further; none proved malicious.

> [!WARNING]
>
> ### Common Pitfall
>
> DNS without devices. DNS queries are logged at a central resolver after address translation, so every query appears to come from the same few addresses. When a malicious domain is found, nobody can tell which device queried it. Log DNS where client addresses are still visible, and map queries to devices and users.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how restrictive server egress should be.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open egress with monitoring | Legacy estate; many unknown dependencies | No disruption; adversary traffic blends in |
> | Default deny for crown jewels | Dependencies of critical systems known | Precise detection where it matters; maintenance of allow lists |
> | Default deny everywhere | Mature inventory and change processes | Strong prevention and detection; highest maintenance |

<a id="sec-email-bec"></a>

## 10.3 Email and Business Email Compromise

Email is the most common delivery channel for phishing and malware, and the main channel for business email compromise (BEC), which causes some of the largest financial losses of any cybercrime. This section describes email security telemetry, phishing detection after delivery, BEC patterns, payment fraud controls as detection and user reporting. <a href="#fig-10-3">Figure 10.3</a> shows business email compromise: patterns and detection points.



<a id="fig-10-3"></a>

![Business email compromise: patterns and detection points](../../assets/diagrams/rendered/ch10-bec.png)

*Figure 10.3: Business email compromise: patterns and detection points*



<a id="sec_10_3_1"></a>

### 10.3.1 Email Security Telemetry

**Definition.** Email security telemetry is the record of messages processed by email gateways and platforms, with their authentication results, verdicts, attachments, links and user interactions.

**Purpose.** It supports detection of phishing, malware and fraud, and investigation of which users received and acted on malicious messages.

**What it includes.** Message metadata: sender, recipients, subject, size, authentication results for SPF, DKIM and DMARC; verdicts and actions from filters; attachment and link details; clicks on rewritten links; user reports; and post-delivery actions such as removal of messages.

**Why it is needed.** To respond to a phishing campaign, responders need to know who received it, who clicked and who entered credentials.

Email authentication results matter for both prevention and detection. With the organization’s own domains protected by DMARC at reject, as the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-dns-email-domain) described, spoofing of exact domains fails; adversaries then turn to lookalike domains and compromised supplier accounts. Detections must therefore look beyond authentication: a message that passes DMARC from a supplier’s real domain can still be fraudulent if the supplier’s mailbox has been compromised.

<a id="sec_10_3_2"></a>

### 10.3.2 Detecting Phishing After Delivery

**Definition.** Post-delivery phishing detection identifies malicious messages that passed filters and reached mailboxes, and their effects.

**Purpose.** It limits the damage of phishing that prevention missed.

**What it includes.** Retrospective verdicts when filters later reclassify messages; clicks on links later found malicious; correlation of message delivery with subsequent risky sign-ins, as in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>; detection of campaigns by clustering similar messages; and automated removal of messages from all mailboxes.

**Why it is needed.** No filter catches everything. Campaigns that evade filters often reach many users within minutes.

The most important capability is speed of removal: when one user reports a phishing message or a filter reclassifies it, all copies should be removed from all mailboxes within minutes, and recipients who clicked should be identified. Correlation with identity telemetry closes the loop: a user who clicked a phishing link and then shows a sign-in from a hosting provider, as in the worked example of <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>, should be treated as compromised.

<a id="sec_10_3_3"></a>

### 10.3.3 Business Email Compromise Patterns

**Definition.** Business email compromise is fraud in which adversaries use compromised or impersonated email accounts to deceive employees or partners into transferring money, changing payment details or disclosing information.

**Purpose.** Understanding the patterns allows detection of BEC beyond technical indicators.

**What it includes.** Supplier or vendor email compromise, in which the adversary uses a supplier’s real mailbox to request changes to bank details; executive impersonation requesting urgent payments; payroll diversion requests from compromised employee accounts; gift card purchase requests; and invoice manipulation in existing email threads.

Each business email compromise pattern has its own signal and a payment control that stops it, as the table summarizes.

<a id="tbl-10-1"></a>



Table 10.1: Business email compromise patterns, signals and payment controls

| Pattern | Signal | Control |
|:---|:---|:---|
| Supplier email compromise | Request to change bank details from a real supplier mailbox | Call-back to a known contact before changing details |
| Executive impersonation | Urgent payment request from a lookalike or compromised executive account | Approval by a second person through another channel |
| Payroll diversion | Bank detail change from a compromised employee account | Verification through the HR system with step-up authentication |
| Gift card requests | Request to buy gift cards and send their codes | Policy that no one pays by gift card |
| Invoice manipulation | Changed amounts or accounts in an existing email thread | Match invoices against the purchase order and master data |



**Why it is needed.** BEC involves little or no malware and often passes all technical checks. The United States Federal Bureau of Investigation’s annual Internet Crime Report has for years ranked BEC among the costliest categories of cybercrime reported to it.

Detection combines technical and business signals. Technical signals include new mailbox rules, as described in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>; replies directed to a different address than the sender; lookalike domains registered recently; and messages from known suppliers sent from unusual locations or clients. Business signals include requests to change bank details, urgent payment requests outside normal processes and requests that bypass usual approvers. Language analysis can flag messages with urgency and payment themes, but must be tuned to avoid flooding finance teams.

<a id="sec_10_3_4"></a>

### 10.3.4 Payment Controls as Detection

**Definition.** Payment controls as detection are the finance processes, such as call-back verification of bank detail changes, that both prevent BEC losses and generate signals for security operations.

**Purpose.** They make the finance function a detection partner.

**What it includes.** Verification of bank detail changes by calling a known contact; holds on first payments to changed accounts; dual approval for large or unusual payments; reporting of suspicious requests to security operations; and feedback from security operations to finance on active campaigns.

**Why it is needed.** Finance processes are the last line of defence against BEC, and the requests they catch are evidence of compromise somewhere.

A suspicious bank detail change request caught by accounts payable should trigger an investigation: either the supplier’s mailbox is compromised, in which case the supplier must be told, or an internal mailbox is, in which case it must be contained. The worked example in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> showed this working. Security operations should give finance a simple reporting route and should share warnings when campaigns targeting suppliers are active.

<a id="sec_10_3_5"></a>

### 10.3.5 User Reporting

**Definition.** User reporting is the submission of suspicious messages by employees to security operations, usually through a button in the email client.

**Purpose.** It turns employees into sensors and provides early warning of campaigns that evade filters.

**What it includes.** A reporting button; automated analysis of reported messages; feedback to reporters; automatic removal of confirmed malicious messages from all mailboxes; and measures of reporting rates and speed.

**Why it is needed.** Users often notice phishing that filters miss, and the first report of a campaign is valuable.

Reporting works only if it is easy and rewarded. Automated triage of reported messages, with quick feedback, keeps the volume manageable and encourages users. The time from the first report of a campaign to removal of all copies is a useful measure of the whole process. Phishing simulations, if used, should measure reporting as well as clicking, because a high reporting rate is a stronger defence than a low click rate.

**Example.** The reference retailer’s email security gateway blocked most phishing, and user reports went to a shared mailbox reviewed during business hours. The new process automated analysis of reported messages, removed confirmed campaigns from all mailboxes within minutes and correlated recipients who clicked with identity telemetry. Accounts payable gained a direct reporting route for suspicious bank detail change requests, which became cases in security operations; in the first year, it reported 23 such requests, of which 9 came from compromised supplier mailboxes, and the suppliers were notified.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting authenticated mail. A request to change bank details passes SPF, DKIM and DMARC, so it is treated as genuine. The supplier’s real mailbox has been compromised. Treat authentication as evidence of the sending domain, not of the sender’s intent, and verify payment changes through a known contact by phone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how reported phishing is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual review of reports | Low volume; small organization | Simple; slow removal of campaigns |
> | Automated triage with analyst review | Moderate to high volume | Fast feedback and removal; tooling needed |
> | Automated removal on high-confidence verdicts | Mature tooling; clustered campaign detection | Fastest; occasional removal of legitimate mail |

<a id="sec-application-api-fraud-detection"></a>

## 10.4 Application, API and Fraud Detection

For a retailer, the online shop, the loyalty app and the APIs behind them are where customers are attacked and money is lost. Credential stuffing, account takeover, bot-driven scalping, gift card cracking, refund fraud and API abuse are all attacks on business functions rather than on infrastructure. Detecting them requires application telemetry and cooperation between security and fraud teams. This section describes these threats and how to detect them, and how to recognize the agents that shop for genuine customers. <a href="#fig-10-4">Figure 10.4</a> shows application and API abuse signals shared between security and fraud.



<a id="fig-10-4"></a>

![Application and API abuse signals shared between security and fraud](../../assets/diagrams/rendered/ch10-app-fraud.png)

*Figure 10.4: Application and API abuse signals shared between security and fraud*



<a id="sec_10_4_1"></a>

### 10.4.1 Automated Threats to Applications

**Definition.** Automated threats are abuses of web applications and APIs by bots, catalogued by the OWASP Automated Threats to Web Applications project, such as credential stuffing, credential cracking, scalping, carding and account creation.

**Purpose.** The catalogue gives a common vocabulary for describing and detecting bot-driven abuse.

**What it includes.** Credential stuffing (OAT-008) and credential cracking (OAT-007); carding and card cracking, testing stolen card data; token cracking, such as guessing gift card numbers; scalping and denial of inventory; account creation for abuse; scraping; and expediting through business processes.

The automated threats most relevant to a retailer differ in target and signal, as the table summarizes using OWASP automated threat names.

<a id="tbl-10-2"></a>



Table 10.2: Automated threats to a retailer’s applications

| Threat | Target | Signal |
|:---|:---|:---|
| Credential stuffing and cracking | Customer accounts | High sign-in failure rates from many sources |
| Carding and card cracking | Payment forms | Many small authorizations and declines |
| Token cracking | Gift cards and voucher codes | Many balance checks with invalid numbers |
| Scalping and denial of inventory | Limited stock | Baskets held or bought faster than people can |
| Account creation | Promotions for new customers | Bursts of sign-ups with similar details |
| Scraping | Prices and product data | High request rates across the catalogue |



**Why it is needed.** These threats use the application’s legitimate functions at scale. Infrastructure security controls do not see them as attacks.

The OWASP catalogue helps security, fraud and product teams agree on what they are seeing. Many automated threats show common signals: high request rates from distributed sources, often residential proxy networks; unusual user agents or client fingerprints; failure rates far above normal; and sequences of requests no human would make. Bot management services at the edge, which the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-edge-protection) describes as part of the web application and API protection layer, detect many of these, and their decisions should flow into the SIEM as detection signals.

<a id="sec_10_4_2"></a>

### 10.4.2 Account Takeover Detection

**Definition.** Account takeover detection identifies the use of customer accounts by someone other than the legitimate customer.

**Purpose.** It protects customers, their stored value and their data, and limits fraud losses.

**What it includes.** Sign-in success after many failures; sign-ins from new devices, networks and locations; changes to email addresses, phone numbers, passwords and delivery addresses soon after sign-in; addition of payment methods; redemption of loyalty points or stored value; and orders to new delivery addresses.

**Why it is needed.** Taken-over accounts are used to steal loyalty points and stored value, place fraudulent orders and harvest personal data.

The strongest signals combine a risky sign-in with a high-risk action shortly afterwards: a sign-in from a new device followed within minutes by a change of email address and a loyalty redemption is far more suspicious than either alone. Passkeys reduce account takeover sharply for customers who adopt them; the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-customer-proofing-recovery) records that 34 percent of the retailer’s active customers had adopted them. Detection must cover the remaining password-based accounts and the recovery processes adversaries use to take over passkey-protected accounts.

<a id="sec_10_4_3"></a>

### 10.4.3 API Abuse

**Definition.** API abuse is the misuse of application programming interfaces, such as broken object-level authorization exploitation, excessive data retrieval, business logic abuse and use of undocumented endpoints.

**Purpose.** Detecting it protects data and functions exposed through APIs, which increasingly carry most application traffic.

**What it includes.** Sequential or enumerated object identifiers in requests; requests for other users’ objects; unusually large responses or result sets; calls to deprecated or undocumented endpoints; abnormal call sequences; and abuse of partner and mobile app APIs.

**Why it is needed.** APIs expose business functions directly. Many breaches have involved APIs returning data to callers who should not see it.

The <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> lists the most common API risks, with broken object-level authorization first. Detection relies on application telemetry that records which user requested which object, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described for application security events. API discovery, which the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-edge-protection) used to find 63 unknown endpoints, is also a detection input: traffic to an endpoint not in the catalogue is a signal of either shadow development or attack.

<a id="sec_10_4_4"></a>

### 10.4.4 Business Logic and Fraud

**Definition.** Business logic abuse exploits the intended functions of an application in unintended ways for gain, such as refund fraud, promotion abuse, gift card fraud and loyalty manipulation.

**Purpose.** Detecting it limits financial losses that often exceed those of conventional intrusions.

**What it includes.** Refund and return abuse; stacking of promotions beyond intended limits; gift card cracking and draining; loyalty point farming and transfer; price manipulation through client-side changes; and collusion between accounts.

**Why it is needed.** These attacks need no vulnerability in the technical sense and are invisible to infrastructure detection.

Fraud teams usually own detection of business abuse, with their own tools and models. Security operations brings complementary signals: bots, compromised accounts, infrastructure used by attackers and links to intrusions. A shared case model, as <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">Chapter 2</a> recommended, lets each team see the other’s signals. The *Secure Software Delivery Handbook*’s “buy three pay two” promotion error illustrates how design flaws become fraud patterns; detection should watch for the abuse patterns that the threat profile’s nine business abuse entries describe.

<a id="sec_10_4_5"></a>

### 10.4.5 Joint Security and Fraud Operations

**Definition.** Joint security and fraud operations is the coordination of security operations and fraud teams through shared data, detections, cases and response.

**Purpose.** It ensures that attacks spanning both domains are seen and handled as a whole.

**What it includes.** Shared telemetry from applications and bot management; joint detections for account takeover and automated abuse; a shared case model with clear ownership; joint response playbooks, such as for credential stuffing; and regular reviews of combined trends.

**Why it is needed.** Credential stuffing appears first in security telemetry; its consequences appear first in fraud systems. Separately, each team sees half.

The boundary between security and fraud should be defined by response ownership rather than by data. Security operations typically owns response to the technical attack — blocking bots, forcing resets, protecting infrastructure — while fraud owns response to the financial consequences — blocking redemptions, cancelling orders, recovering funds. Both act from the same case, and the playbook defines who does what.

<a id="sec_10_4_6"></a>

### 10.4.6 Customers’ Agents in the Traffic

**Definition.** Detection of customers’ agents recognizes software that acts for real customers, and separates it from bots that abuse the shop.

**Purpose.** It protects a new sales channel without opening the door to automated fraud.

**What it includes.** Agents that identify themselves with a signature; agents that only state a name; and agents that look like an ordinary browser. For each order, the link between agent, customer and permission. Limits and detections per operator as well as per customer.

<a id="tbl-10-3"></a>



Table 10.3: Signals of customers’ agents in the traffic

| Signal | Possible meaning |
|:---|:---|
| One operator, many customers, ordinary baskets | A genuine shopping assistant |
| One agent creates accounts and uses each welcome offer once | Abuse of promotions |
| Known agent, new delivery address, goods that are easy to resell | A stolen account or a deceived agent |
| Orders just below the limit, again and again | Limits are being tested |
| The request claims a known agent’s name, but the signature that this operator normally sends is missing or invalid | Someone may be imitating the agent |



**Why it is needed.** If all automated traffic is blocked, the shop loses customers who shop through an assistant. If all of it is trusted, every bot will call itself an assistant. Signatures for agents are still a draft standard, and many genuine agents do not sign. A valid signature shows which published key signed the request. It does not show that the agent is harmless or that the customer allowed the order.

The customer can be honest and the agent deceived. Text or images on a page of another site may have changed its choice. The order is then technically correct, and still not what the customer wanted. Such cases first appear as returns and complaints. Customer service therefore records whether an agent placed the order, and the fraud team looks for clusters by agent and by seller. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-account-takeover) describes the evidence that an order should carry.

**Example.** The reference retailer’s fraud team used a fraud platform with its own rules, and security operations saw only web application firewall alerts. The two teams agreed a shared case model, fed bot management decisions and application sign-in and account change events into both the SIEM and the fraud platform, and wrote joint detections for account takeover: risky sign-in followed by contact detail change or loyalty redemption within 30 minutes. A joint credential stuffing playbook defined security’s and fraud’s actions.

> [!WARNING]
>
> ### Common Pitfall
>
> Half an attack each. Security sees a spike in failed sign-ins and blocks some addresses; fraud sees a spike in loyalty redemptions and blocks some accounts. Neither connects them, and the attack continues through new addresses and accounts. Share application and bot telemetry, write joint detections and run joint playbooks from one case.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how security and fraud teams divide application abuse.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate teams and tools | Little overlap in attacks | Simple ownership; attacks spanning both missed |
> | Shared data, separate cases | Moderate overlap | Better visibility; coordination by hand |
> | Shared cases and joint playbooks | Frequent account takeover and bot abuse | Coordinated response; requires agreed ownership |

<a id="sec-ai-application-abuse"></a>

## 10.5 Abuse of AI Applications

Retailers increasingly deploy applications built on large language models: shopping assistants, customer service chatbots, internal knowledge assistants and agents that take actions. These applications introduce new forms of abuse that need detection. This section describes the threats, the telemetry AI applications should produce, and detection of prompt injection, data leakage, cost abuse and model extraction. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) covers the architecture of AI systems; <a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a> returns to AI in detection and response more broadly.

<a id="sec_10_5_1"></a>

### 10.5.1 Threats to AI Applications

**Definition.** Threats to AI applications are the ways adversaries misuse applications built on large language models, as catalogued by the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026 and <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span>.

**Purpose.** Understanding the threats guides what to log and detect.

**What it includes.** Prompt injection, direct or through content the model reads (LLM01 in the OWASP list); sensitive information disclosure (LLM02); excessive agency, where a model can take harmful actions (LLM03); unbounded consumption, where attackers drive up cost or deny service (LLM06); and hidden context exposure, which includes leakage of the system prompt (LLM08); as well as jailbreaking to produce harmful content and abuse of the application for purposes unrelated to the business.

**Why it is needed.** AI applications accept free-form input and may have access to data and actions. Their failures can expose customer data, damage reputation or incur large costs.

The risks depend on what the application can access and do. A shopping assistant that only answers questions about products from a public catalogue has limited exposure; one that can read order histories, apply discounts or initiate refunds is a high-value target. Detection priorities follow the application’s data access and agency.

<a id="sec_10_5_2"></a>

### 10.5.2 Telemetry for AI Applications

**Definition.** AI application telemetry is the record of prompts, responses, tool calls, retrieved content, safety filter decisions and resource use.

**Purpose.** It makes misuse of AI applications detectable and investigable.

**What it includes.** User prompts and model responses, subject to privacy controls; retrieved documents and their sources; tool or function calls with parameters and results; safety and content filter decisions; token counts and costs per user and session; and identifiers linking sessions to users.

**Why it is needed.** Without telemetry, an organization cannot know whether its assistant disclosed data, took an unauthorized action or was abused at scale.

Prompts and responses can contain personal data, so their logging needs the same privacy treatment as other telemetry described in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>: a lawful basis, minimization, retention limits and access control. Tool calls deserve the most complete logging, because they are where an AI application acts on systems. The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails) recommends that AI agents have their own identities, which makes their actions attributable in telemetry.

<a id="sec_10_5_3"></a>

### 10.5.3 Detecting Prompt Injection

**Definition.** Prompt injection detection identifies attempts to override an AI application’s instructions through user input or content the model processes.

**Purpose.** It catches attempts to make the application disclose data, take actions or behave against its design.

**What it includes.** Classifiers that score prompts and retrieved content for injection patterns; detection of instructions embedded in documents, product reviews or emails the model reads; detection of responses that reveal system prompts or internal data; tool calls that deviate from the user’s apparent request; and repeated attempts by the same user.

**Why it is needed.** Prompt injection has no complete technical fix. Detection and limiting the application’s privileges are the main defences.

Indirect prompt injection, in which instructions are hidden in content the model retrieves, is particularly relevant to retailers: product reviews, supplier documents and customer emails can all carry injected instructions. Detection is imperfect, so the most important control is architectural — limiting what the application can access and requiring confirmation for consequential actions — with detection providing visibility of attempts and of any that succeed.

<a id="sec_10_5_4"></a>

### 10.5.4 Detecting Data Leakage

**Definition.** AI data leakage detection identifies responses that disclose information the user should not receive, such as other customers’ data, internal documents or credentials.

**Purpose.** It limits harm from AI applications that retrieve or have been trained on sensitive data.

**What it includes.** Scanning of responses for personal data patterns, credentials and internal identifiers; comparison of retrieved documents’ access controls with the user’s permissions; detection of responses containing other customers’ order or account details; and alerting on clusters of such events.

**Why it is needed.** Retrieval-augmented applications can expose any document their retrieval layer can reach, regardless of the requesting user’s permissions, if access controls are not enforced at retrieval.

Prevention is again primary: retrieval should enforce the requesting user’s permissions. Detection checks that it works. A response containing another customer’s address, or an internal document marked confidential delivered to a customer, is a serious incident that may trigger notification obligations, and should be handled as a data exposure through the incident process.

<a id="sec_10_5_5"></a>

### 10.5.5 Detecting Cost and Resource Abuse

**Definition.** Cost and resource abuse detection identifies use of AI applications that drives excessive cost or degrades service, such as automated high-volume queries or use of the application as a free general-purpose model.

**Purpose.** It protects budgets and availability.

**What it includes.** Token usage per user, session and source; rates of requests; prompts unrelated to the application’s purpose, such as code generation in a shopping assistant; automated clients; and spending alerts against budgets.

**Why it is needed.** Public AI applications can be abused by bots to consume expensive model capacity, and costs can rise quickly before anyone notices.

Bot management and rate limits at the edge apply to AI endpoints as to other APIs. Usage anomalies per user and session, together with classifiers that flag off-topic use, reveal abuse that rate limits alone do not. Spending alerts should reach both the product owner and security operations, because a sudden cost spike may be the first sign of abuse.

<a id="sec_10_5_6"></a>

### 10.5.6 Detecting Model Extraction

**Definition.** Detection of model extraction finds customers or groups of accounts that query a model in order to reconstruct its abilities or decision rules.

**Purpose.** It protects models whose abilities or rules are valuable to others.

**What it includes.** Volume per account and per group of related accounts; the variety of the topics; systematic changes of single input values; accounts created at the same time or paid for in the same way; the same prompts from different addresses; and a rapid move of the traffic to a new model version.

**Why it is needed.** Each request on its own looks harmless and is usually paid for. Only the pattern over weeks shows that somebody is not solving tasks but collecting answers.

A provider’s report of February 2026 shows the usual signs: synchronized accounts, very similar prompts, and concentration on a few abilities. When one account was blocked, the next one took over. A limit per account is therefore not enough. Accounts are grouped by payment method, network, device and time, and the limit applies to the group.

For a model that decides about prices, credit or fraud, a different pattern matters. Someone changes one value at a time and notes where the answer turns. A handful of such requests may be curiosity. A systematic series across many values is a map of the rules. The threshold comes from the normal use of the model, not from a fixed number.

The response depends on who is asking. For an identified customer or partner, limit the rate, return less detail, such as a decision without a score, and ask about the purpose. For groups of accounts with false details, keep the evidence and suspend the whole group at once, because blocking single accounts only warns the operator. Reasons that must be given to a person by law remain available.

**Example.** The reference retailer launched a shopping assistant in its app that could answer product questions and, for signed-in customers, show order status. Before launch, the security and product teams agreed telemetry for prompts, retrieved content, tool calls and token use, with prompts pseudonymized and kept for 30 days. Detections covered injection attempts, responses containing personal data patterns not belonging to the requesting customer, order lookups for orders not owned by the customer and token usage anomalies. In the first month, the assistant saw about 4,000 injection attempts, none of which produced unauthorized data access.

> [!WARNING]
>
> ### Common Pitfall
>
> Launching blind. An AI assistant is launched with no logging of tool calls or retrieved content, to protect privacy and save cost. When a customer reports seeing another customer’s order, nobody can investigate. Agree telemetry, privacy controls and detections before launch, with complete logging of tool calls and retrieval.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much AI application interaction to log.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Metadata only | Low-risk assistant with no data access | Privacy-friendly; little investigative value |
> | Tool calls and retrieval in full, prompts pseudonymized | Assistant accesses customer data or acts | Investigation possible; privacy controls needed |
> | Full prompts and responses | High-risk agents; regulatory need | Complete evidence; highest privacy burden |

<a id="sec-network-worked-example"></a>

## 10.6 Worked Example — Credential Stuffing Against Customer Accounts

**Context and constraints.** On a Saturday evening during a promotional weekend, the reference retailer’s customer sign-in service saw a sharp rise in traffic. The retailer had about 7.2 million customer accounts; 34 percent of active customers used passkeys, and the rest signed in with passwords. Bot management at the edge was in place for the website, and the joint security and fraud playbook from section 10.4 had been written but not yet used. This was the incident that, as <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> noted, became the first real use of the new incident response plan.

**Alternatives considered.** The incident commander considered three responses to the attack in progress.

<a id="tbl-10-4"></a>



Table 10.4: Options considered for responding to the credential stuffing attack

| Option | Approach | Main drawback |
|:---|:---|:---|
| Block addresses | Block the source addresses at the edge | Familiar; ineffective against residential proxies with many addresses |
| Challenge all sign-ins | Require a challenge for every password sign-in | Stops bots quickly; adds friction for all customers during a sale |
| Targeted challenge plus account protection | Challenge sign-ins matching bot signals, force reset and revoke sessions on compromised accounts, freeze redemptions | Needs joint action by security and fraud; residual successes |



**Outcome.** The retailer chose the targeted response. The detection that fired was a joint detection on the sign-in failure rate combined with bot management scores: failures had risen from a normal 3 percent to about 70 percent, across about 180,000 source addresses, mostly residential proxies. Over six hours, the attack made about 2.3 million sign-in attempts, of which about 2,900 succeeded on password accounts. Security operations tightened bot management to challenge sign-ins matching the attack’s client fingerprints; fraud froze loyalty redemptions and stored-value use on accounts with a successful sign-in from the attack’s infrastructure. Sessions on the 2,900 accounts were revoked and passwords reset, and customers were notified with guidance to set up a passkey. The incident was declared at level 2, and the notification decision — to report to the data protection supervisory authority because personal data in accounts had been accessible, and to inform affected customers — was recorded within six hours. <a href="#fig-10-5">Figure 10.5</a> shows the credential stuffing attack and the joint security and fraud response.



<a id="fig-10-5"></a>

![The credential stuffing attack and the joint security and fraud response](../../assets/diagrams/rendered/ch10-stuffing.png)

*Figure 10.5: The credential stuffing attack and the joint security and fraud response*



**Costs and measures.** The response took about 15 person-days across security operations, fraud, customer service, legal and communications. Of 47 loyalty redemptions attempted from compromised accounts, 31 were blocked by the freeze and 16 had succeeded before it; the points were restored to customers. In the following month, passkey adoption among active customers rose by four percentage points, helped by the notification. The supervisory authority closed its inquiry after the retailer’s report.

**Failure scenario.** About two hours after the website challenge was tightened, the success rate on the website fell, but the attack continued through the mobile app’s sign-in API, which was served through a separate gateway not covered by the bot management configuration for the website. The joint detection had been written against the website’s sign-in events. For about nine hours, the attack continued at lower volume through the app API until a fraud analyst noticed redemptions on accounts without a website sign-in. The retailer inventoried all authentication endpoints — website, app API, the back end for front end and the partner API — brought all of them under the same bot management and telemetry, rewrote the detection to use normalized authentication events from every channel, and added a parity check for authentication endpoints to the coverage report.

> [!NOTE]
>
> ### Review Checklist — Network, Email and Application Detection
>
> - □ Network telemetry is collected where it adds information: unmanaged devices, zone boundaries, east-west traffic.
> - □ Segmentation violations, beaconing and suspicious TLS fingerprints are detected.
> - □ DNS is logged with client identity, protective DNS is enabled, and rare domains are flagged.
> - □ Denied egress from crown jewel segments raises high-priority alerts.
> - □ Phishing campaigns are removed from all mailboxes within minutes and recipients who clicked are checked.
> - □ BEC detection combines mailbox rules, lookalike domains and payment change requests, with finance reporting to security.
> - □ Application sign-in, account change and high-risk transaction events are collected from every channel.
> - □ Security and fraud teams share telemetry, joint detections, cases and playbooks for account takeover and bots.
> - □ Every authentication endpoint — web, app, partner and API — has the same bot protection and telemetry.
> - □ AI applications log tool calls and retrieval, and detections cover injection, data leakage and cost abuse.
> - □ Customers’ agents are distinguished from bots, and orders record whether an agent placed them.
> - □ Queries to valuable models are analysed per group of accounts.

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Network security monitoring remains valuable, but encryption and cloud workloads have changed where and how it is done.
- Almost every intrusion needs to communicate outward, so DNS and egress traffic are among the most reliable places to detect it.
- Email is the main channel for phishing, malware and business email compromise, which causes some of the largest losses.
- For a retailer, the shop, the loyalty app and their APIs are where customers are attacked, and security and fraud teams share the problem.
- AI applications bring new abuse, and logging their interactions must balance investigation needs and privacy.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  What is the right primary form of network telemetry, and when is full packet capture justified (<a href="#sec-network-security-monitoring">Section 10.1</a>)?
2.  How restrictive should server egress be (<a href="#sec-dns-egress-analytics">Section 10.2</a>)?
3.  How should reported phishing be handled (<a href="#sec-email-bec">Section 10.3</a>)?
4.  How should security and fraud teams divide application abuse (<a href="#sec-application-api-fraud-detection">Section 10.4</a>)?
5.  In the credential stuffing case, how did the attack continue after the website was protected, and what did it show about the scope of detection (<a href="#sec-network-worked-example">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Bejtlich, R. *The Practice of Network Security Monitoring*. No Starch Press, 2013.
- OWASP Foundation. *OWASP Automated Threats to Web Applications*. OWASP, current version.
- OWASP Foundation. *OWASP API Security Top 10 2023*. OWASP, 2023.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*.
- Federal Bureau of Investigation. *Internet Crime Report*. Internet Crime Complaint Center, annual report.
- Zeek Project. *Zeek documentation*. Current version (labelled example).
- Collins, M. *Network Security Through Data Analysis*. 2nd edition, O’Reilly, 2017.
- Meunier, T. and Major, S. *HTTP Message Signatures for Automated Traffic*. IETF Internet-Draft draft-ietf-webbotauth-httpsig-protocol-01, October 2026.
- Anthropic. “Detecting and Preventing Distillation Attacks”. 23 February 2026.

<!-- /library -->

---

← [9. Cloud and SaaS Detection](ch09-cloud-saas-detection.md) · [Contents](../../README.md) · [11. Threat Hunting and Deception](ch11-threat-hunting-deception.md) →
