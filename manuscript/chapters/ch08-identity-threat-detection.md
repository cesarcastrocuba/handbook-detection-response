← [7. Endpoint and Workload Detection](ch07-endpoint-workload-detection.md) · [Contents](../../README.md) · [9. Cloud and SaaS Detection](ch09-cloud-saas-detection.md) →

<a id="sec-identity-threat-detection"></a>

# 8. Identity Threat Detection and Response

Identity has become the main battleground of intrusions. Adversaries who can sign in as a legitimate user or service need no malware and no exploit: they inherit that identity’s access and blend into normal activity. Phishing kits that steal session tokens in real time, password spraying against exposed sign-in pages, abuse of consent to third-party applications and theft of service credentials from code and pipelines all target identity directly. Identity threat detection and response (ITDR) is the practice of detecting these attacks in the identity systems themselves and responding with identity controls such as session revocation and step-up authentication. This chapter describes the main identity attack techniques, the telemetry that directories and identity providers produce, detection of session and token abuse, automated identity response and the special challenge of non-human identities. It extends the identity and authentication design in [Section 13.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_2) and complements the identity attack surface work of the *Security Architecture Handbook*, which concentrates on prevention.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Phishing-resistant authentication is being rolled out, and the remaining exceptions are not monitored.
> - Identity provider and directory logs are collected, but few detections use them.
> - An account takeover was discovered only when the adversary used the mailbox for fraud.
> - Session revocation and password resets are manual and slow.
> - Service accounts, workload identities and API keys outnumber people, and nobody watches how they are used.

> [!TIP]
>
> ### Key Takeaway
>
> Treat identity systems as primary detection sources: collect sign-in, token, directory and consent telemetry; detect the techniques adversaries actually use, especially session theft and token replay that bypass multi-factor authentication; automate proportionate responses such as session revocation and step-up; verify that revocation reached every token; and give non-human identities baselines and owners, because they are often the most privileged and least watched accounts.

<a id="sec-identity-attack-techniques"></a>

## 8.1 Identity Attack Techniques

Identity attacks range from crude guessing of passwords to sophisticated theft of session tokens and manipulation of federation trust. Detection begins with understanding which techniques adversaries use against which identity systems. This section describes credential attacks, phishing that defeats multi-factor authentication, attacks on directories and identity providers, consent and application abuse, and help desk social engineering. <a href="#fig-8-1">Figure 8.1</a> shows identity attack techniques across the identity lifecycle.



<a id="fig-8-1"></a>

![Identity attack techniques across the identity lifecycle](../../assets/diagrams/rendered/ch08-techniques.png)

*Figure 8.1: Identity attack techniques across the identity lifecycle*



<a id="sec_8_1_1"></a>

### 8.1.1 Credential Attacks

**Definition.** Credential attacks are attempts to obtain valid credentials by guessing, reusing or stealing passwords, such as password spraying, credential stuffing and brute force.

**Purpose.** Detecting them catches adversaries at the earliest stage of identity-based intrusions.

**What it includes.** Password spraying, in which a few common passwords are tried against many accounts; credential stuffing, in which username and password pairs leaked from other services are tried; brute force against single accounts; and theft of credentials from endpoints, code repositories and configuration files.

The credential attacks differ in pattern and in the signal that reveals them, as the table compares.

<a id="tbl-8-1"></a>



Table 8.1: Credential attacks, their patterns and their signals

| Attack | Pattern | Signal |
|:---|:---|:---|
| Password spraying | A few common passwords against many accounts | Failures across many accounts from shared sources |
| Credential stuffing | Leaked username and password pairs tried at scale | High failure rates with some successes, often from proxies |
| Brute force | Many passwords against one account | Repeated failures for one account |
| Credential theft | Credentials taken from endpoints, repositories or configuration | Valid sign-ins from unusual sources or devices |



**Why it is needed.** Despite progress in multi-factor and passwordless authentication, password-based sign-in remains in use for some users, legacy protocols and customer accounts, and adversaries target those gaps.

Each technique has a distinct signature. Spraying produces failures across many accounts from a few sources, with few attempts per account to avoid lockout. Stuffing produces failures and occasional successes across many accounts, often from many sources such as residential proxy networks. Detecting both requires aggregation across accounts and sources, not just per-account failure counts. Customer account stuffing, which mostly affects the online shop, is covered in <a href="ch10-network-email-application-detection.md#sec-network-email-application-detection">Chapter 10</a>; this chapter concentrates on workforce identity.

<a id="sec_8_1_2"></a>

### 8.1.2 Phishing That Defeats Multi-Factor Authentication

**Definition.** Multi-factor authentication bypass phishing comprises techniques that steal credentials and second factors or session tokens despite multi-factor authentication, such as adversary-in-the-middle phishing, push fatigue and one-time code relay.

**Purpose.** Detecting these techniques addresses the attacks that most often succeed against organizations that have deployed multi-factor authentication without phishing resistance.

**What it includes.** Adversary-in-the-middle (AiTM) phishing kits that proxy the real sign-in page and capture the session cookie after the user completes multi-factor authentication; repeated push notifications until the user approves; social engineering to obtain one-time codes; and device code phishing, in which the user is tricked into authorizing an adversary’s device.

**Why it is needed.** AiTM phishing kits are widely available as services. Against password plus push or one-time code, they succeed whenever the user is deceived.

Phishing-resistant methods, such as passkeys and security keys based on the FIDO2 and <span data-source="webauthn-ctap">WebAuthn</span> standards, bind authentication to the legitimate site and defeat AiTM proxies. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-authentication-assurance) describes their rollout. Detection remains necessary for the accounts and situations not yet covered, and for the session tokens that even phishing-resistant sign-in produces, which can still be stolen from a compromised device. The characteristic signal of AiTM is a successful sign-in followed shortly by use of the same session from a different address, often a hosting provider.

<a id="sec_8_1_3"></a>

### 8.1.3 Attacks on Directories and Identity Providers

**Definition.** Directory and identity provider attacks target the systems that store identities and issue authentication, such as on-premises directories, cloud identity providers and federation services.

**Purpose.** Detecting them protects the systems whose compromise gives an adversary control of every identity.

**What it includes.** Directory reconnaissance; Kerberos attacks such as requesting service tickets to crack offline; replication of directory secrets; forging of authentication tickets or federation tokens; addition of federation trusts or identity provider configurations; changes to privileged groups; and manipulation of synchronization between on-premises and cloud directories.

**Why it is needed.** An adversary who controls the directory or identity provider can create, modify and impersonate any account, and can survive password resets.

Several of these techniques, such as forging tokens with a stolen signing key or adding a malicious federation trust, have featured in major espionage campaigns. Detections focus on changes to the identity system’s own configuration — new federation trusts, new signing certificates, changes to synchronization accounts — which are rare and high-signal. The identity provider’s configuration should be treated as a crown jewel, with its changes monitored like changes to production code.

<a id="sec_8_1_4"></a>

### 8.1.4 Consent and Application Abuse

**Definition.** Consent and application abuse is the use of OAuth applications, delegated permissions and application credentials to gain persistent access to data, often without the user’s password.

**Purpose.** Detecting it closes a path that bypasses user sign-in controls entirely.

**What it includes.** Illicit consent grants, in which users are tricked into granting a malicious application access to their mailbox or files; addition of credentials to existing applications or service principals; creation of applications with high privileges; and abuse of legitimate applications’ permissions.

**Why it is needed.** An application granted access to a mailbox continues to read it after the user’s password is changed and sessions are revoked.

Detections watch for consent to new applications, especially those requesting broad permissions such as reading all mail, from unverified publishers; for credentials added to existing applications; and for applications granted privileged roles. Many organizations reduce the risk by restricting user consent to verified publishers and low-risk permissions, with an approval workflow for the rest. Response to application abuse must include removing the grant and the application’s credentials, not only resetting the user.

<a id="sec_8_1_5"></a>

### 8.1.5 Help Desk and Recovery Abuse

**Definition.** Help desk and recovery abuse is the use of social engineering against support staff or self-service recovery processes to reset credentials or enrol new authentication methods.

**Purpose.** Detecting it addresses a technique that bypasses strong authentication by going around it.

**What it includes.** Calls to the help desk impersonating employees to reset passwords or multi-factor methods; abuse of self-service recovery with weak verification; registration of new authentication methods after a reset; and targeting of privileged users and their support staff.

**Why it is needed.** Several high-profile intrusions in recent years, including against retailers and hospitality companies, began with help desk social engineering that gave adversaries a privileged account.

Prevention lies in strong identity verification for resets, as the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-identity-attack-surface) describes. Detection complements it: a method reset followed by registration of a new device, a sign-in from an unusual location and access to privileged functions within hours is a strong pattern. Help desk tickets should be correlated with identity events, so that a reset performed without a matching ticket, or a ticket for a user who is on holiday, raises an alert.

Voice and video cloning make this technique cheaper and more convincing. A caller who sounds like a known director, or who appears on a video call with their face, passes the informal checks that help desks have relied on, and live face swapping defeats a video identity check. The retailer stopped accepting video as proof of identity for resets after such an attempt (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>): a reset now needs the manager’s approval through an authenticated channel or a visit in person, and the detection pattern above applies to every reset regardless of how convincing the request seemed.

**Example.** The reference retailer’s identity rollout had made 93 percent of workforce sign-ins phishing-resistant: administrators used security keys, office staff platform passkeys, and store staff badge and PIN on enrolled shared devices. The remaining 7 percent included about 1,100 store managers and shift leaders who accessed email and the scheduling portal from personal phones with a password and push approval, pending a programme to issue managed phones. The detection engineering team identified these accounts as the main target for AiTM phishing and prioritized identity detections for them.

<a id="sec_8_1_6"></a>

### 8.1.6 Fraudulent Remote Workers

**Definition.** A fraudulent remote worker is a person hired under a false or borrowed identity who uses the legitimate access of the job to earn money for a third party, steal data or extort the employer.

**Purpose.** Detecting such workers early limits the access they gain and the data they take.

**What it includes.** Company laptops kept in “laptop farms” by paid helpers and controlled remotely; hardware devices for remote keyboard, video and mouse access; remote desktop tools installed in the first days; sign-ins through anonymizing services; several accounts on the same device or address; and salary paid to accounts that do not match the person.

**Why it is needed.** The United States Department of Justice announced coordinated actions on 30 June 2025 against schemes run for North Korea. Workers had obtained jobs at more than 100 companies, using more than 80 stolen identities. In one case a worker took controlled defence data. FBI warnings since 2022 describe the same pattern. The worker passes the joiner process and receives normal access, so detection must rely on behaviour.

The signals are mostly technical and appear early. The laptop’s first connection comes from a residential network far from the stated address. Remote-control software, or a hardware device for remote access, is installed within days. Sign-ins come through virtual private network services or proxies that the organization does not use. Activity happens at hours that fit another time zone. Repository access is broad and fast for a new joiner. Several new accounts share a device fingerprint, a delivery address or a bank account. One signal alone proves little. Several together justify a discreet review with human resources and the legal team.

Response is delicate. A worker who notices the review may copy data or demand money. The team should first secure evidence, then revoke all access at once, recover the hardware and check what was read or copied. Prevention belongs to the hiring process: a live identity check and equipment shipped only to the verified address (*Security Architecture Handbook*, [Section 7.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-identity-governance)).

**Example.** The reference retailer added three detections for new joiners in their first 30 days: remote-control tools, sign-ins through anonymizing services and laptops forwarded from the delivery address. In the first year they raised 11 alerts. Ten had innocent explanations, such as a personal virtual private network. One engineer’s laptop was operated through a hardware remote-access device from a network abroad. Access was revoked the same day, and the review found no data taken outside the onboarding repository.

> [!WARNING]
>
> ### Common Pitfall
>
> Multi-factor authentication as the finish line. The organization deploys multi-factor authentication and treats identity attacks as solved. Adversaries switch to AiTM phishing, push fatigue and help desk abuse, and nobody watches for them. Know which accounts still use phishable methods, prioritize detection there, and monitor sessions and recovery as well as sign-in.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where identity detection effort goes first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accounts with phishable methods | Phishing-resistant rollout incomplete | Covers the most likely attacks; gaps elsewhere |
> | Privileged and identity system changes | High-value targets; espionage or ransomware risk | Protects the keys to everything; fewer events |
> | Broad anomaly detection on all sign-ins | Mature identity telemetry and analytics | Wide coverage; risk of noise |

<a id="sec-identity-telemetry"></a>

## 8.2 Directory and Identity Provider Telemetry

Identity systems produce some of the most valuable security telemetry per gigabyte. <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> noted that identity and cloud audit logs supported over a third of the retailer’s detections while making up a small share of volume. This section describes sign-in logs, directory change logs, on-premises directory events, risk signals from identity providers and the context needed to interpret them.

<a id="sec_8_2_1"></a>

### 8.2.1 Sign-In Logs

**Definition.** Sign-in logs record each authentication attempt to the identity provider, with the user, application, result, method, device, location and risk indicators.

**Purpose.** They are the primary source for detecting credential attacks, phishing and anomalous access.

**What it includes.** Interactive and non-interactive sign-ins; service principal and managed identity sign-ins; authentication method and strength; device identity and compliance state; source address and its network owner; client application and protocol; conditional access results; and session identifiers.

**Why it is needed.** Every identity-based intrusion begins with a sign-in or token use that appears in these logs.

Non-interactive sign-ins, such as token refreshes by applications, are often excluded to save volume, but they are where token replay appears. Including them, at least for privileged and high-risk accounts, is important. The network owner of the source address — residential provider, mobile network, hosting provider or anonymizing service — is one of the most useful fields: workforce sign-ins from hosting providers are rare and often indicate an AiTM proxy or a compromised server.

<a id="sec_8_2_2"></a>

### 8.2.2 Directory and Configuration Change Logs

**Definition.** Directory change logs record changes to identities, groups, roles, applications, policies and identity provider configuration.

**Purpose.** They reveal privilege escalation, persistence and tampering with identity controls.

**What it includes.** Account creation, deletion and modification; group and role membership changes; authentication method registration and removal; application and service principal changes including credentials; consent grants; conditional access policy changes; federation and domain configuration; and synchronization settings.

**Why it is needed.** Adversaries who gain an account typically try to escalate privileges, add persistence and weaken controls, all of which appear here.

Some changes deserve near-real-time alerting regardless of who makes them: additions to the most privileged roles, new federation trusts, changes to conditional access policies that exclude users or weaken requirements, and credentials added to applications with high permissions. Others are better handled through risk-based alerting or periodic review. All changes should be correlated with change management records where possible, so that authorized changes can be distinguished from unauthorized ones.

<a id="sec_8_2_3"></a>

### 8.2.3 On-Premises Directory Events

**Definition.** On-premises directory events are the security logs of domain controllers and directory services, such as authentication, ticket requests, replication and object changes.

**Purpose.** They support detection of attacks on the on-premises directory, which remains central for many organizations’ servers, stores and legacy applications.

**What it includes.** Kerberos ticket requests and their encryption types; NTLM authentication; directory replication requests; changes to privileged groups and sensitive objects; group policy changes; and logs from directory synchronization servers.

**Why it is needed.** Many ransomware intrusions pass through the on-premises directory, using it for reconnaissance, credential theft and mass deployment.

Specialized detections for on-premises directory attacks are well documented and include requests for service tickets with weak encryption, replication requests from hosts that are not domain controllers, and changes to the permissions of sensitive objects. Several ITDR products specialize in these detections. Retailers often have large on-premises directories serving stores and distribution centres, and the synchronization servers that connect them to the cloud identity provider are high-value targets deserving crown jewel treatment.

<a id="sec_8_2_4"></a>

### 8.2.4 Identity Provider Risk Signals

**Definition.** Identity provider risk signals are the assessments that identity providers compute for sign-ins and users, such as leaked credentials, impossible travel, anonymous addresses and unfamiliar sign-in properties.

**Purpose.** They add the provider’s global view and machine learning to the organization’s own detections.

**What it includes.** Sign-in risk and user risk levels; specific risk detections and their evidence; leaked credential matches from the provider’s intelligence; and the ability to use risk in conditional access policies.

**Why it is needed.** Identity providers see attacks across millions of tenants and can recognize patterns no single organization can.

Provider risk signals are valuable inputs but should not be the only identity detections. Their logic is opaque, their precision varies by environment and they can be tuned only through the provider’s settings. A balanced approach uses provider risk to drive conditional access, such as requiring step-up for medium risk, and as contributors to the organization’s own risk-based alerting, while writing custom detections for the techniques in the threat profile.

<a id="sec_8_2_5"></a>

### 8.2.5 Identity Context

**Definition.** Identity context is the information about users and identities that makes their activity interpretable, such as role, department, privilege, employment status, normal locations and devices.

**Purpose.** Context separates unusual from suspicious and directs analyst attention to the riskiest identities.

**What it includes.** Human resources data on role, location, manager and employment status including leavers and people on leave; privileged status and roles; normal working patterns; registered devices; travel information where appropriate; and the owners of non-human identities.

**Why it is needed.** A sign-in from another country is routine for a buyer who travels and alarming for a warehouse worker who never has.

Joining identity events with human resources data enables some of the most useful detections: activity by accounts of leavers, sign-ins by people on long-term leave and privilege changes that do not match a role change. Such joins need care under data protection law, with a clear purpose and access limits, as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> discussed. The privileged status of accounts should be a first-class attribute in every identity event, because the same anomaly has very different significance for an administrator.

**Example.** The reference retailer collected interactive sign-ins from its identity provider but excluded non-interactive sign-ins and service principal sign-ins to save volume, and did not collect directory synchronization server logs. As part of the telemetry work in <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a>, it added non-interactive sign-ins for all workforce accounts, service principal sign-ins, the synchronization servers’ logs and a daily feed of employment status and role from the human resources system, with access limited to the security operations team under the data protection impact assessment.

> [!WARNING]
>
> ### Common Pitfall
>
> Interactive sign-ins only. To save volume, only interactive sign-ins are collected. Token replay after AiTM phishing appears as non-interactive token use from a new address, and nobody sees it. Collect non-interactive and service principal sign-ins, at least for workforce and privileged identities, and enrich them with the network owner of each address.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far to rely on identity provider risk signals.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider risk only | Small team; little detection engineering | Quick value; opaque logic and limited tuning |
> | Provider risk in policies plus custom detections | Defined threat profile; engineering capacity | Global view and local precision; more work |
> | Custom detections only | Provider signals unavailable or untrusted | Full control; loses provider intelligence |

<a id="sec-session-token-abuse"></a>

## 8.3 Session and Token Abuse

With phishing-resistant authentication making credential theft less useful, adversaries increasingly steal what authentication produces: session cookies, access tokens and refresh tokens. A stolen token lets an adversary act as the user without signing in. This section describes token theft, replay detection, anomalous session behaviour, token protection and continuous access evaluation. <a href="#fig-8-2">Figure 8.2</a> shows token theft and replay, and where it can be detected.



<a id="fig-8-2"></a>

![Token theft and replay, and where it can be detected](../../assets/diagrams/rendered/ch08-token.png)

*Figure 8.2: Token theft and replay, and where it can be detected*



<a id="sec_8_3_1"></a>

### 8.3.1 How Tokens Are Stolen

**Definition.** Token theft is the acquisition by an adversary of session cookies, access tokens or refresh tokens issued to a legitimate user or application.

**Purpose.** Understanding the theft paths guides both detection and prevention.

**What it includes.** AiTM phishing that captures the session cookie; information-stealing malware that extracts browser cookies and tokens from devices; theft of tokens from developer tools, configuration files and caches; interception through malicious browser extensions; and abuse of device code and other authorization flows.

**Why it is needed.** Token theft bypasses multi-factor authentication and, in many cases, phishing-resistant authentication, because the token is issued after authentication succeeds.

Information-stealing malware deserves attention because it harvests tokens at scale from personal and unmanaged devices, and the stolen tokens are sold on criminal markets. Employees who sign in to work services from personal devices are particularly exposed. Endpoint detections for credential and cookie theft, described in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a>, cover managed devices; for unmanaged devices, detection must rely on the identity side.

<a id="sec_8_3_2"></a>

### 8.3.2 Detecting Token Replay

**Definition.** Token replay detection identifies the use of a token from a context different from the one in which it was issued.

**Purpose.** It catches the moment an adversary uses a stolen token.

**What it includes.** Comparison of the address, network owner, device and client of token use with those of the original sign-in; detection of the same session used from two distant locations or networks within a short time; tokens used from hosting providers or anonymizing services; and refresh tokens used by unfamiliar clients.

**Why it is needed.** Replay is the step that turns a stolen token into access. It is visible in identity logs if non-interactive activity is collected.

The signal is strongest shortly after the theft: in AiTM phishing, the user signs in through the proxy, and within minutes the adversary uses the captured session from their own infrastructure. A detection that compares each session’s first use with subsequent uses, focusing on changes of network owner and device, catches many such cases. False positives arise from users switching between office, home and mobile networks, which is why the network owner type, such as hosting provider, matters more than the address itself.

<a id="sec_8_3_3"></a>

### 8.3.3 Anomalous Session Behaviour

**Definition.** Anomalous session behaviour is activity within an authenticated session that differs from the user’s normal patterns or indicates adversary objectives.

**Purpose.** It catches token abuse that replay detection misses and adversaries using legitimately obtained sessions.

**What it includes.** New mailbox rules that forward, delete or hide messages; mass download or search of mail and files; registration of new authentication methods or devices; access to applications the user never uses; changes to payment or banking details in business applications; and creation of OAuth grants.

**Why it is needed.** An adversary with a session pursues goals — fraud, data theft, persistence — that leave traces in the applications they use.

Mailbox rules are among the most reliable indicators of business email compromise: adversaries create rules to hide replies from the people they are defrauding or to forward messages to themselves. Registration of a new authentication method after a risky sign-in is a strong indicator of persistence. These detections depend on audit logs from the email and collaboration platforms, which must be enabled and collected as <a href="ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture">Chapter 5</a> described.

<a id="sec_8_3_4"></a>

### 8.3.4 Token Protection

**Definition.** Token protection comprises mechanisms that bind tokens to the device or client they were issued to, so that a stolen token cannot be used elsewhere.

**Purpose.** It reduces the value of stolen tokens and simplifies detection by making replay fail.

**What it includes.** Device-bound session credentials and token binding mechanisms offered by identity providers and browsers; proof-of-possession tokens; short token lifetimes for sensitive applications; conditional access requiring compliant devices; and restrictions on token use by network location.

**Why it is needed.** Detection of replay is valuable, but prevention is better where it is available.

Token binding is still maturing and its availability varies by identity provider, application and platform. Where it is available for the most sensitive applications, such as email and administrative consoles, it should be used. Where it is not, conditional access requiring managed, compliant devices achieves a similar effect for workforce access, because an adversary’s device will not be compliant. Short token lifetimes help but trade security against user experience and must be balanced with continuous evaluation.

<a id="sec_8_3_5"></a>

### 8.3.5 Continuous Access Evaluation and Shared Signals

**Definition.** Continuous access evaluation is the near-real-time re-evaluation of sessions when risk changes, using signals shared between identity providers and applications, such as those defined by the OpenID Foundation’s Shared Signals Framework and its Continuous Access Evaluation Profile (CAEP) and Risk Incident Sharing and Coordination (RISC) profiles.

**Purpose.** It allows revocation and policy changes to take effect in applications within minutes instead of waiting for tokens to expire.

**What it includes.** Events such as session revoked, credential changed, device compliance changed and account disabled, sent from the identity provider to applications; events sent from applications or security tools to the identity provider; support in identity providers and major applications; and fallback to short token lifetimes where events are not supported.

**Why it is needed.** Revoking a session in the identity provider does not end it in applications that hold valid access tokens until they expire, which can be an hour or more.

Shared signals turn revocation from a hope into a mechanism. When responders revoke a user’s sessions, applications that support the profiles receive the event and terminate the session immediately. Support across applications is uneven, so responders must know which applications honour revocation events and which require separate action. That knowledge belongs in the revocation runbook and is tested in exercises.

**Example.** The reference retailer’s identity provider offered token protection for some desktop applications and continuous access evaluation for its email and collaboration suite, but neither was configured. The identity team enabled continuous access evaluation for the suite and conditional access requiring compliant devices for administrative consoles. Detection engineers wrote a replay detection comparing each session’s first and later uses, weighted by network owner type, and detections for new mailbox forwarding and hiding rules and for authentication method registration within 24 hours of a risky sign-in.

> [!WARNING]
>
> ### Common Pitfall
>
> Revocation assumed. Responders revoke a user’s sessions and reset the password, and the incident is closed. Some applications hold valid access or refresh tokens and keep the adversary connected for hours. Know which applications honour revocation events, revoke tokens per application where they do not, and verify that the adversary’s sessions have ended.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to limit the value of stolen tokens.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short token lifetimes | Applications without continuous evaluation | Less exposure; more frequent sign-ins |
> | Compliant device requirement | Workforce on managed devices | Stolen tokens fail on adversary devices; excludes personal devices |
> | Token binding and continuous evaluation | Supported by identity provider and applications | Strongest; uneven support across applications |

<a id="sec-automated-identity-response"></a>

## 8.4 Automated Identity Response

Identity attacks move fast: an adversary with a stolen token can set up mailbox rules, register a new device and begin fraud within minutes. Response must be equally fast, which often means automated. This section describes the response actions available in identity systems, risk-based conditional access, automated playbooks, the user’s role and the safeguards automation needs. <a href="#fig-8-3">Figure 8.3</a> shows automated identity response with safeguards.



<a id="fig-8-3"></a>

![Automated identity response with safeguards](../../assets/diagrams/rendered/ch08-identity-response.png)

*Figure 8.3: Automated identity response with safeguards*



<a id="sec_8_4_1"></a>

### 8.4.1 Identity Response Actions

**Definition.** Identity response actions are the containment and remediation steps taken through identity systems, such as revoking sessions, disabling accounts, resetting credentials and removing authentication methods.

**Purpose.** They cut off an adversary’s identity-based access.

**What it includes.** Session and token revocation; account disablement; password reset; removal of suspicious authentication methods and devices; removal of OAuth grants and application credentials; removal from privileged roles; blocking of sign-in from specific sources; and confirmation of compromise to the identity provider’s risk engine.

Identity response actions differ in what they stop and in their side effects, as the table summarizes.

<a id="tbl-8-2"></a>



Table 8.2: Identity response actions, what they stop and their side effects

| Action | Stops | Side effect |
|:---|:---|:---|
| Session and token revocation | Use of stolen sessions | The user signs in again |
| Account disablement | All use of the account | The user cannot work |
| Password reset | Use of a stolen password | Does not end existing sessions by itself |
| Removal of suspicious methods and devices | Persistence through added methods | The user re-registers legitimate methods |
| Removal of OAuth grants and application credentials | Access through applications | Integrations may break |
| Removal from privileged roles | Use of privileges | Administrative work waits |
| Blocking sign-in from specific sources | Further attempts from those sources | Legitimate users there are blocked |



**Why it is needed.** An identity compromise is not contained until every means of access the adversary obtained has been removed.

The order of actions matters, as <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> noted for coordinated response. If the adversary has added persistence — a new authentication method, an OAuth grant, a mailbox rule — removing sessions alone is insufficient, because the adversary returns through the persistence. A complete identity response playbook lists the footholds to check and remove, in order, and verifies each.

<a id="sec_8_4_2"></a>

### 8.4.2 Risk-Based Conditional Access

**Definition.** Risk-based conditional access uses identity provider risk signals and organizational detections to require stronger authentication, block access or limit sessions automatically.

**Purpose.** It responds to risk at the moment of access, before an analyst is involved.

**What it includes.** Policies that require step-up or phishing-resistant authentication for medium-risk sign-ins; block high-risk sign-ins; require password change for users with leaked credentials; limit session capabilities, such as preventing downloads, under elevated risk; and accept risk signals from security tools.

**Why it is needed.** Many identity attacks can be stopped at sign-in by asking for an authentication factor the adversary does not have.

Conditional access is preventive and detective at the same time: a blocked or challenged sign-in is both a control and a signal. Policies should be designed with the identity team and tested carefully, because overly aggressive policies lock out legitimate users and generate help desk load, while lax ones allow attacks through. Feeding the organization’s own detections into the identity provider’s user risk, where supported, allows custom detections to trigger conditional access.

<a id="sec_8_4_3"></a>

### 8.4.3 Automated Playbooks

**Definition.** Automated identity playbooks are predefined sequences of response actions triggered by high-confidence detections, executed by automation with or without analyst approval.

**Purpose.** They contain identity attacks in minutes, at any hour.

**What it includes.** Triggers from correlated, validated detections; actions such as revoking sessions, removing new authentication methods and disabling forwarding rules; analyst approval steps for higher-impact actions; notification of the user and their manager; case creation with evidence; and verification steps.

**Why it is needed.** Analysts cannot respond in minutes to every identity alert at night. Adversaries act in that window.

<a href="ch13-automation-orchestration.md#sec-automation-orchestration">Chapter 13</a> describes automation design in general. For identity, the main design choice is which actions run automatically and which need approval. Revoking sessions for a non-privileged user after a high-confidence replay detection is low impact and can run automatically; disabling a privileged account or an executive’s account may disrupt critical work and should need approval, though the approval step itself should be fast, such as a single action in a chat or paging tool.

<a id="sec_8_4_4"></a>

### 8.4.4 The User’s Role

**Definition.** The user’s role in identity response is the involvement of the affected person in confirming activity, restoring access and preventing recurrence.

**Purpose.** Users can confirm or deny activity quickly and must be helped back to work safely.

**What it includes.** Notification to the user through a trusted channel; confirmation requests such as “was this you?”; guided re-enrolment of strong authentication; explanation of what happened; and education where appropriate.

**Why it is needed.** Users often know immediately whether a sign-in was theirs, and they need to regain access without creating new weaknesses.

User confirmation must be designed carefully. A confirmation request sent to a compromised mailbox reaches the adversary; a request that a confused user approves can falsely close an incident. Confirmation is best sent through a channel the adversary is unlikely to control, such as the user’s manager or a phone call from the help desk, and should be one input among several rather than the sole basis for closing a case. After an AiTM compromise, re-enrolment is an opportunity to move the user to phishing-resistant authentication.

<a id="sec_8_4_5"></a>

### 8.4.5 Safeguards for Automated Response

**Definition.** Safeguards for automated identity response are the controls that prevent automation from causing more harm than the attack, such as rate limits, exclusions and kill switches.

**Purpose.** They allow automation to act fast without the risk of mass lockouts.

**What it includes.** Rate limits on the number of accounts actioned per period; exclusions for break-glass accounts and critical service accounts; approval for privileged and executive accounts; monitoring of automation actions; a kill switch to stop automation; and regular review of automated decisions.

**Why it is needed.** A faulty detection combined with automated disablement can lock out hundreds of employees, including the responders themselves.

The break-glass accounts described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a> must be excluded from automated response, but their use must still alert. Rate limits protect against a detection error turning into a mass outage: if automation would disable more than a set number of accounts in an hour, it pauses and pages a human. Each automated action should be logged with the detection that triggered it, so that the post-incident review and the detection engineers can see its effects.

**Example.** The reference retailer’s identity response had been manual: analysts raised a ticket for the identity team, who revoked sessions during business hours. The new playbooks automatically revoke sessions and remove forwarding rules for non-privileged accounts on a high-confidence replay or mailbox rule detection, and page the on-call for approval on privileged and executive accounts. Automation pauses and pages if it would act on more than 20 accounts in an hour, and break-glass accounts are excluded. Users are contacted by the help desk by phone, not by email.

> [!WARNING]
>
> ### Common Pitfall
>
> Asking the adversary. After a suspicious sign-in, automation emails the user to ask whether it was them. The adversary, who controls the mailbox, replies yes. Confirm activity through a channel the adversary is unlikely to control, treat confirmation as one input, and never let a user’s answer alone close a high-confidence detection.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which identity response actions run automatically.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All actions need analyst approval | Low detection confidence; small user base | No automated disruption; slow at night |
> | Automatic for non-privileged, approval for privileged | Validated detections; on-call available | Fast for most cases; controlled for high impact |
> | Fully automatic with rate limits | High attack tempo; mature detections | Fastest; risk of disruption if detections fail |

<a id="sec-nonhuman-identity-abuse"></a>

## 8.5 Abuse of Non-Human Identities

Service accounts, workload identities, application credentials, API keys and automation accounts usually outnumber human users, often hold broad privileges and rarely have strong authentication or anyone watching them. Adversaries know this. This section describes the landscape of non-human identities, how they are abused, how to baseline their behaviour, how to detect secret leakage and how to respond. <a href="#fig-8-4">Figure 8.4</a> shows non-human identities and detection by behavioural baseline.



<a id="fig-8-4"></a>

![Non-human identities and detection by behavioural baseline](../../assets/diagrams/rendered/ch08-nhi.png)

*Figure 8.4: Non-human identities and detection by behavioural baseline*



<a id="sec_8_5_1"></a>

### 8.5.1 The Non-Human Identity Landscape

**Definition.** Non-human identities are identities used by software rather than people, such as service accounts, service principals, managed and workload identities, API keys, tokens for automation and AI agents.

**Purpose.** Understanding the landscape is the starting point for detecting their abuse.

**What it includes.** On-premises service accounts in the directory; cloud service principals and managed identities; workload identities federated from build systems and clusters; API keys for SaaS and partner services; tokens used by automation and integration platforms; identities used by AI agents; and their owners, privileges and credentials.

**Why it is needed.** Non-human identities are often the most privileged and least monitored accounts, and many have no owner.

The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity) describes the reduction of long-lived credentials in delivery pipelines through workload identity federation. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-non-human-identity-inventory) describes their governance. For detection, the essential step is an inventory that links each non-human identity to its owner, purpose, expected behaviour and credential type, because detection depends on knowing what normal looks like.

AI agents are the fastest-growing part of this landscape. An agent acting for a user holds delegated tokens, often obtained through token exchange, and may call several APIs and tool servers in one task; a background agent may hold its own workload identity. Detection depends on telling the agent and the person apart: sign-in and API logs should carry both the acting agent and the user on whose behalf it acts, and each agent should be registered with an owner and the tools it may use, so that a call outside that list stands out (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>). Agents also inherit the oldest problem of non-human identities: an agent given a shared service account produces logs that cannot say who asked it to act.

<a id="sec_8_5_2"></a>

### 8.5.2 How Non-Human Identities Are Abused

**Definition.** Non-human identity abuse is the use by adversaries of service accounts, application credentials or workload identities to gain access, escalate privileges or persist.

**Purpose.** Understanding abuse patterns guides detection design.

**What it includes.** Use of leaked secrets from code repositories, logs or configuration; addition of new credentials to existing service principals; abuse of over-privileged service accounts after compromising the host they run on; misuse of federation trust from build systems; and abuse of integration platform tokens to reach connected systems.

**Why it is needed.** Adversaries increasingly target non-human identities because their activity is less scrutinized and their credentials often do not expire.

Several recent campaigns against SaaS platforms used stolen integration tokens to access many customers’ data through a single third-party application. Within the organization, a common pattern is the compromise of a server, theft of the service account credentials stored on it and use of those credentials elsewhere. Detections therefore look for non-human identities used from unexpected sources, at unexpected times or against unexpected resources.

<a id="sec_8_5_3"></a>

### 8.5.3 Behavioural Baselines

**Definition.** A behavioural baseline for a non-human identity is a model of its normal activity: sources, times, resources accessed, operations and volumes.

**Purpose.** Baselines make deviations detectable with high precision, because non-human identities usually behave very regularly.

**What it includes.** Normal source addresses and workloads; normal times and frequencies; resources and operations used; data volumes; and change events, such as deployments, that legitimately alter behaviour.

**Why it is needed.** A service account that runs the same job every night from the same server and suddenly signs in interactively from a workstation is almost certainly misused.

Non-human identities are among the best candidates for baseline detection, because their behaviour is regular and their deviations meaningful. Baselines can be learned from historical data in the security data lake or declared by owners, as the delivery hand-off in <a href="ch07-endpoint-workload-detection.md#sec-endpoint-workload-detection">Chapter 7</a> does for workloads. Interactive sign-in by a service account, use from a new network, access to new resource types and sudden volume increases are the most useful deviation signals.

<a id="sec_8_5_4"></a>

### 8.5.4 Detecting Secret Leakage

**Definition.** Secret leakage detection is the discovery of credentials for non-human identities in places where they should not be, such as public repositories, logs, tickets and chat.

**Purpose.** It allows secrets to be revoked before adversaries use them.

**What it includes.** Secret scanning in internal repositories and pipelines; monitoring of public code platforms and paste sites for the organization’s secrets, including the platforms’ own secret scanning partner programmes; scanning of logs and tickets; and canary tokens planted to detect access to sensitive locations.

**Why it is needed.** Leaked secrets are exploited quickly; automated scanners search public repositories for credentials within minutes of publication.

Secret scanning in the delivery process is covered by the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch07-static-and-composition-analysis.md#sec-secrets-detection). For security operations, the key points are fast alerting when a leaked secret is found, an owner to revoke it and detections for its use. A secret found in a public repository should be treated as compromised and revoked at once, and its recent use investigated. <a href="ch09-cloud-saas-detection.md#sec-cloud-saas-detection">Chapter 9</a>’s worked example follows such a leak through to response.

<a id="sec_8_5_5"></a>

### 8.5.5 Responding to Non-Human Identity Abuse

**Definition.** Response to non-human identity abuse is the containment and remediation of misused service accounts, application credentials and workload identities.

**Purpose.** It removes adversary access while limiting disruption to the services that depend on the identity.

**What it includes.** Credential rotation; disabling of the identity or of specific credentials; removal of added credentials and permissions; investigation of actions taken with the identity; coordination with the owner on service impact; and longer-term replacement of secrets with federated or managed identities.

**Why it is needed.** Disabling a service account can stop a production service; leaving it enabled leaves the adversary in.

The owner is critical. Without one, responders do not know what will break if they rotate a credential, and either hesitate or break production. The inventory should therefore name owners and contacts for every non-human identity with significant privileges, and the response playbook should allow responders to rotate credentials immediately for high-severity cases, accepting some disruption, with the owner engaged in parallel.

**Example.** The reference retailer’s cloud tenants held about 1,900 service principals and managed identities, and its on-premises directory about 640 service accounts. About a third had no recorded owner. The identity team assigned owners through a campaign tied to the delivery teams’ service catalogue, disabling unclaimed identities after a warning period. Detection engineers built baselines for the 300 most privileged non-human identities from 90 days of history, with alerts for interactive sign-in, new source networks and new resource types.

> [!WARNING]
>
> ### Common Pitfall
>
> Ownerless service accounts. A service account with broad privileges is misused, and responders cannot find out what depends on it. They hesitate to disable it, and the adversary keeps access for another day. Give every privileged non-human identity an owner and documented purpose, and authorize responders to rotate credentials first and resolve service impact in parallel.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to detect misuse of non-human identities.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules for known abuse patterns | Few non-human identities; limited history | Simple; misses novel misuse |
> | Learned behavioural baselines | Regular behaviour; data lake history available | High precision for deviations; needs change awareness |
> | Owner-declared expectations | Mature delivery hand-off and inventory | Precise and explainable; depends on owner discipline |

<a id="sec-identity-worked-example"></a>

## 8.6 Worked Example — An Adversary-in-the-Middle Phishing Attack on Store Managers

**Context and constraints.** On a Monday morning in spring, 38 store managers received an email that appeared to come from the retailer’s scheduling portal, asking them to confirm the following week’s rota. The link led to an AiTM phishing kit that proxied the real sign-in page. The store managers were among the roughly 1,100 users still signing in with a password and push approval on personal phones, as section 8.1 described. The adversary’s aim, it later emerged, was to use store managers’ mailboxes to send fraudulent requests to the retailer’s accounts payable team to change supplier bank details.

**Alternatives considered.** Before the attack, during the prioritization in section 8.1, the retailer had considered three ways to protect these accounts.

<a id="tbl-8-3"></a>



Table 8.3: Options considered for protecting the store managers’ accounts

| Option | Approach | Main drawback |
|:---|:---|:---|
| Accelerate managed phones with passkeys | Issue managed phones to all store managers within three months | Removes AiTM risk; budget and logistics for 1,100 devices took a year |
| Block personal phone access | Allow email and scheduling only from store devices | No phishing via personal phones; managers lose access outside the store |
| Detect and respond automatically | Replay, mailbox rule and payment change detections with automated response, while the managed phone programme proceeds | Residual risk until passkeys; depends on detection quality |



**Outcome.** The retailer had chosen detection and automated response as the interim measure. Six managers entered their credentials and approved the push; the kit captured four sessions. Within 22 minutes of the first capture, the replay detection fired: a session established from a residential network was used from a hosting provider in another country, from a different browser. The correlated detection added a new mailbox rule hiding messages from accounts payable on the same account. Automation revoked the four users’ sessions, removed the rules and blocked the hosting provider’s address range for workforce sign-ins; the on-call incident commander declared a level 2 incident. The email security team removed the phishing message from all mailboxes, and the two users who had entered credentials but whose sessions had not been used had their passwords reset. <a href="#fig-8-5">Figure 8.5</a> shows timeline of the AiTM attack on store managers and the automated response.



<a id="fig-8-5"></a>

![Timeline of the AiTM attack on store managers and the automated response](../../assets/diagrams/rendered/ch08-aitm.png)

*Figure 8.5: Timeline of the AiTM attack on store managers and the automated response*



**Costs and measures.** The response took about six person-days across security operations, identity, email and accounts payable. One fraudulent request to change a supplier’s bank details had been sent from a compromised mailbox before containment; accounts payable’s call-back procedure to a known supplier contact caught it, and no money was lost. The incident led the retailer to bring forward the managed phone programme for store managers by four months, funded from the security budget, and to add a conditional access policy requiring a compliant device for access to accounts payable functions.

**Failure scenario.** The post-incident review found that, for one of the four users, the adversary had kept access to the mailbox for about six more hours after automated revocation. The adversary had signed in to a mobile email client with the stolen session, obtaining a refresh token for an application that did not honour the continuous access evaluation event at the time. The revocation runbook was extended with per-application token revocation for applications that do not support shared signals, the automated playbook now checks for any sign-in activity in the following hour and reopens the case if it finds any, and the list of applications that honour revocation events is reviewed quarterly.

> [!NOTE]
>
> ### Review Checklist — Identity Threat Detection and Response
>
> - □ Accounts still using phishable authentication are known and prioritized for detection.
> - □ Interactive, non-interactive and service principal sign-ins are collected and enriched with network owner type.
> - □ Changes to privileged roles, federation, conditional access and application credentials alert in near real time.
> - □ Help desk resets and method registrations are correlated with identity events and tickets.
> - □ Token replay and anomalous session behaviour, including mailbox rules, are detected.
> - □ Token protection, compliant device requirements or continuous access evaluation limit stolen tokens’ value.
> - □ Identity response playbooks remove every foothold in order and verify that sessions have ended.
> - □ Automated identity response has rate limits, exclusions for break-glass accounts and approval for privileged users.
> - □ Every privileged non-human identity has an owner, a documented purpose and a behavioural baseline.
> - □ Leaked secrets are revoked immediately and their recent use investigated.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Identity attacks range from password guessing to theft of session tokens and manipulation of federation trust.
- Identity systems produce some of the most valuable security telemetry per gigabyte.
- As phishing-resistant authentication spreads, adversaries steal what authentication produces: session cookies and tokens.
- Identity attacks move in minutes, so response often has to be automated, with approval kept for privileged accounts.
- Non-human identities outnumber human users, often hold broad privileges and need detection of their own.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Where should identity detection effort go first (<a href="#sec-identity-attack-techniques">Section 8.1</a>)?
2.  How far should an organization rely on identity provider risk signals (<a href="#sec-identity-telemetry">Section 8.2</a>)?
3.  What are the options for limiting the value of stolen tokens (<a href="#sec-session-token-abuse">Section 8.3</a>)?
4.  Which identity response actions can safely run automatically (<a href="#sec-automated-identity-response">Section 8.4</a>)?
5.  In the adversary-in-the-middle attack on store managers, how did one adversary keep mailbox access after revocation, and how was the runbook extended (<a href="#sec-identity-worked-example">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version. Credential Access, Lateral Movement and Persistence tactics.
- OpenID Foundation. *Shared Signals Framework*, *Continuous Access Evaluation Profile* and *Risk Incident Sharing and Coordination Profile*. Current versions.
- Cybersecurity and Infrastructure Security Agency and National Security Agency. *Identity and Access Management Recommended Best Practices for Administrators*. 2023.
- National Institute of Standards and Technology. *Digital Identity Guidelines*. NIST Special Publication 800-63-4, 2025.
- FIDO Alliance and W3C. *Web Authentication (WebAuthn)* and *Client to Authenticator Protocol (CTAP)*. Current versions.
- United States Department of Justice. “Justice Department Announces Coordinated, Nationwide Actions to Combat North Korean Remote Information Technology Workers’ Illicit Revenue Generation Schemes”. 30 June 2025.

<!-- /library -->

---

← [7. Endpoint and Workload Detection](ch07-endpoint-workload-detection.md) · [Contents](../../README.md) · [9. Cloud and SaaS Detection](ch09-cloud-saas-detection.md) →
