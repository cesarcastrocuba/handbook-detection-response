← [14. Digital Forensics](ch14-digital-forensics.md) · [Contents](../../README.md) · [16. Incident Playbooks](ch16-incident-playbooks.md) →

<a id="sec-containment-eradication-recovery"></a>

# 15. Containment, Eradication and Recovery

Detection and investigation tell responders what is happening; containment, eradication and recovery end it. Containment stops the adversary from doing further harm, eradication removes their access and tools, and recovery returns the business to normal operation with confidence that the adversary is gone. Each stage involves trade-offs between speed and completeness, between evidence and service, and between the security team’s caution and the business’s need to trade. Mistakes here are expensive: containment that tips off the adversary too early, eradication that misses a backdoor, or recovery that restores compromised systems. This chapter describes containment strategies, eradication and rebuild, the recovery of identity systems, restoring services safely and verifying recovery. It builds on the resilience design in [Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience) and the operational practices in [Section 12.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_4), and on the cyber recovery architecture described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Incidents are contained quickly, but the same adversary returns weeks later.
> - Responders disagree with business owners about when to isolate systems that are still trading.
> - The organization has never rebuilt its directory or rotated all privileged credentials.
> - Backups exist, but nobody knows whether they are clean or how long restoration would take.
> - Recovery is declared when systems are back online, without any check that the adversary is gone.

> [!TIP]
>
> ### Key Takeaway
>
> Choose containment by weighing the harm of waiting against the cost of acting and the risk of alerting the adversary; scope fully before eradicating, and prefer rebuilding from trusted sources to cleaning; treat identity systems as the first thing to recover and the last to trust; restore services in business priority order from verified clean restore points; and declare recovery only after defined criteria, heightened monitoring and a hunt show the adversary is gone.

<a id="sec-containment-strategies"></a>

## 15.1 Containment Strategies

Containment limits the damage an incident can cause while the organization prepares a lasting fix. It ranges from disabling a single account to disconnecting every store from the network. The right strategy depends on what the adversary is doing, how much the organization knows, and what containment will cost the business. This section describes choosing a containment strategy, host and network isolation, identity containment, the timing of containment and the authority to contain. <a href="#fig-15-1">Figure 15.1</a> shows containment options from narrow to broad, with their cost and the risk of tipping off the adversary.



<a id="fig-15-1"></a>

![Containment options from narrow to broad, with their cost and the risk of tipping off the adversary](../../assets/diagrams/rendered/ch15-containment.png)

*Figure 15.1: Containment options from narrow to broad, with their cost and the risk of tipping off the adversary*



<a id="sec_15_1_1"></a>

### 15.1.1 Choosing a Containment Strategy

**Definition.** A containment strategy is the planned set of actions that limits an incident’s spread and impact, chosen for the incident’s category, scope and business context.

**Purpose.** It stops the harm from growing while responders prepare eradication and recovery.

**What it includes.** Short-term containment, such as isolating hosts and revoking sessions; longer-term containment, such as segmenting networks or blocking a supplier connection until it is fixed; criteria for choosing between narrow and broad actions; the expected business impact; and the evidence that must be preserved first, as <a href="ch14-digital-forensics.md#sec-digital-forensics">Chapter 14</a> described.

Short-term and longer-term containment do different jobs, as the table compares.

<a id="tbl-15-1"></a>



Table 15.1: Short-term and longer-term containment compared

| Aspect | Short-term containment | Longer-term containment |
|:---|:---|:---|
| Goal | Stop harm now | Hold the adversary out until eradication |
| Examples | Isolate hosts, revoke sessions | Segment networks, block a supplier connection until fixed |
| Speed | Minutes | Hours to days |
| Business impact | Narrow and brief | Broader and sustained |
| Before acting | Preserve volatile evidence | Confirm scope |



**Why it is needed.** Without a strategy, responders either act too narrowly and leave the adversary room to move, or too broadly and cause more disruption than the attacker.

NIST <span data-source="nist-sp-800-61r3">SP 800-61 Revision 3</span> lists criteria for choosing a strategy: potential damage and theft of resources, the need for evidence preservation, service availability, the time and resources needed, the effectiveness of the strategy and its duration. Most incidents need a combination: immediate narrow actions to stop the known harm, followed by broader measures once the scope is understood. Playbooks, as <a href="ch16-incident-playbooks.md#sec-incident-playbooks">Chapter 16</a> describes, should give default containment options for each incident category, so that the incident commander chooses among prepared options rather than designing them under pressure.

<a id="sec_15_1_2"></a>

### 15.1.2 Host and Network Isolation

**Definition.** Host and network isolation is the separation of compromised or suspect systems from the rest of the network while keeping them available for investigation.

**Purpose.** It prevents an adversary from using compromised systems to spread, communicate with command and control or exfiltrate data.

**What it includes.** EDR network isolation that keeps the management channel open; network access control and firewall rules; cloud security groups and network policies; segment isolation for stores, distribution centres or cloud accounts; blocking of command and control domains and addresses; and, in severe cases, disconnection from the internet.

**Why it is needed.** Compromised systems are the adversary’s foothold. Leaving them connected lets the adversary keep working while responders investigate.

EDR isolation has become the default for endpoints and servers because it is fast, reversible and preserves memory. Systems without EDR, such as legacy tills or network devices, need network-based isolation prepared in advance. Broader isolation — cutting a store, a data centre or a cloud account off from the rest — is a powerful tool against fast-moving threats such as ransomware, and the cell design described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-assume-breach-blast-radius) makes it possible to isolate stores without stopping trading entirely, because each store can sell offline for two hours, the impact tolerance of store sales (<a href="ch02-security-operations-operating-model.md#sec-soc-worked-example">Section 2.6</a>).

<a id="sec_15_1_3"></a>

### 15.1.3 Identity Containment

**Definition.** Identity containment is the use of identity controls to cut off an adversary’s access: disabling accounts, revoking sessions and tokens, resetting credentials and removing malicious grants.

**Purpose.** It stops adversaries who operate through stolen identities, which today is most of them.

**What it includes.** Disabling or restricting user and service accounts; revoking sessions and refresh tokens per application, as <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> described; resetting passwords and re-registering authenticators; rotating keys and secrets of non-human identities; removing malicious application consents, mailbox rules and federation trusts; and conditional access blocks.

**Why it is needed.** Isolating hosts does nothing against an adversary who holds a valid cloud session or service key. Identity containment is often the decisive action.

Identity containment must be complete to work: revoking a password but not the refresh tokens, or disabling a user but not the access keys they created, leaves the door open. The failure scenario in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a>, where a mobile email refresh token kept access for six hours, is typical. Containment playbooks should list every credential type an identity can hold and every place it can be used. For privileged identities, containment may need to extend to the identity infrastructure itself, which <a href="#sec-recovering-identity">Section 15.3</a> describes.

AI agents need containment actions of their own, prepared before they are needed. Revoking an agent’s credentials stops its calls but may leave queued tasks and stored memory that resume the behaviour later; disabling one tool can stop a harmful action while the rest of the feature keeps serving customers; and switching the feature off at the model gateway stops everything at once. The retailer gives every AI feature a kill switch that the incident commander can use without a release, and its playbooks say which action to take first: the narrowest one that stops the harm, followed by a review of memory and queued tasks before the agent is restarted (<a href="ch21-detection-response-ai.md#sec-detection-response-ai">Chapter 21</a>).

<a id="sec_15_1_4"></a>

### 15.1.4 Timing and Adversary Awareness

**Definition.** Timing of containment is the decision about when to act — immediately, or after more investigation — taking into account whether the adversary will notice and react.

**Purpose.** It balances stopping harm now against the risk that partial containment alerts the adversary, who then changes tactics, accelerates or destroys evidence.

**What it includes.** Assessment of ongoing harm, such as active exfiltration or encryption; the completeness of scope; the adversary’s likely reaction; silent measures that limit harm without signalling; coordinated containment, where all actions happen at once; and pre-agreed triggers for immediate action.

**Why it is needed.** Containing piecemeal as each compromised system is found teaches the adversary which access has been discovered and encourages them to use the access that has not.

When harm is ongoing — data leaving, encryption starting, fraud happening — responders act at once. When the adversary appears to be quiet and the scope is still unclear, a short period of silent monitoring and scoping followed by a coordinated containment at a planned time often works better, as the distribution centre incident in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> showed: silent partial containment at 00:25 and coordinated containment at 03:10. Silent measures include blocking exfiltration destinations at the network edge, restricting the adversary’s accounts in ways that look like ordinary failures, and increasing monitoring. The incident commander decides and records the reasoning in the case.

<a id="sec_15_1_5"></a>

### 15.1.5 Authority to Contain

**Definition.** Authority to contain is the delegated right of named roles to take containment actions without waiting for further approval.

**Purpose.** It ensures containment happens at the speed the threat demands, including at night and at weekends.

**What it includes.** The incident response policy’s delegation of containment by asset class, described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; pre-authorized actions for analysts, the MDR provider and automation, described in Chapters <a href="ch02-security-operations-operating-model.md#sec-soc-operating-model">2</a> and <a href="ch13-automation-orchestration.md#sec-automation-orchestration">13</a>; actions that need the incident commander; actions that need business owners or executives, such as stopping online sales; and records of every decision.

**Why it is needed.** Containment delayed while someone finds an executive to approve it gives the adversary hours. Containment without any limits can cause outages the business never accepted.

The policy should make clear that the incident commander may take containment actions that cause business disruption within defined limits, and that wider actions, such as taking the online store offline or isolating all stores, need a named executive who is reachable at any hour. Business owners should agree these limits in advance, in calm, rather than debate them during an incident. Exercises, as <a href="ch20-exercises-adversary-emulation.md#sec-exercises-emulation">Chapter 20</a> describes, test whether the people with authority can actually be reached.

**Example.** The reference retailer’s containment options are listed per asset class in its playbooks: EDR isolation for laptops and servers, with backup servers excepted; network isolation of a single store through the store gateway; isolation of a whole store region by the incident commander with the retail operations director informed; session and token revocation through automation for non-privileged identities; and taking the online store offline only with the chief digital officer’s approval. All options were exercised at least once in the first year.

> [!WARNING]
>
> ### Common Pitfall
>
> Whack-a-mole containment. Each compromised host or account is contained as soon as it is found. The adversary notices, moves to access the responders have not yet found and may deploy ransomware early. Unless harm is ongoing, scope first, apply silent measures and contain everything known at once at a planned time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when to contain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Immediately, as each item is found | Ongoing harm such as encryption, exfiltration or fraud | Stops harm now; may alert the adversary and leave other access |
> | Coordinated after scoping | Adversary quiet; scope still being established | More complete; risk of harm during the scoping window |
> | Monitor without containing | Law enforcement request or intelligence value, with legal advice | Most insight; accepts continued risk and needs executive approval |

<a id="sec-eradication-rebuild"></a>

## 15.2 Eradication and Rebuild

Eradication removes the adversary’s access, tools and persistence, and fixes the weaknesses that let them in. Incomplete eradication is the main reason adversaries return. This section describes scoping before eradication, choosing between rebuilding and cleaning, rebuilding from trusted sources, removing persistence, remediating root causes and checking systems that were exposed before a patch. <a href="#fig-15-2">Figure 15.2</a> illustrates deciding between rebuilding and cleaning.



<a id="fig-15-2"></a>

![Deciding between rebuilding and cleaning](../../assets/diagrams/rendered/ch15-rebuild-or-clean.png)

*Figure 15.2: Deciding between rebuilding and cleaning*



<a id="sec_15_2_1"></a>

### 15.2.1 Scoping Before Eradication

**Definition.** Scoping before eradication means establishing the full extent of the compromise — systems, identities, persistence and entry points — before removing the adversary.

**Purpose.** It ensures eradication removes all of the adversary’s access at once.

**What it includes.** The scoping practices of <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>; sweeps of the whole estate for indicators and techniques found; review of all identities the adversary used or created; review of persistence mechanisms; threat hunts, as <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> described; and an explicit decision that scope is sufficient.

**Why it is needed.** An adversary with one remaining backdoor can return after eradication, often more carefully than before.

Scoping is never perfect, so the decision to eradicate is a judgement that the known scope is sufficient and that remaining uncertainty is acceptable. Scoping by technique as well as by indicator matters, because adversaries change tools between hosts: the extra host at another distribution centre in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a> was found by tracing the compromised administrator account, not by searching for the remote tool seen elsewhere. Heightened monitoring after eradication, as <a href="#sec-verifying-recovery">Section 15.5</a> describes, catches what scoping missed.

<a id="sec_15_2_2"></a>

### 15.2.2 Rebuild or Clean

**Definition.** The rebuild-or-clean decision chooses between replacing compromised systems from trusted sources and removing malicious artefacts from them in place.

**Purpose.** It determines the confidence with which a system can be returned to service.

**What it includes.** Criteria such as the adversary’s privilege on the system, the sophistication of their tools, the availability of trusted images and configuration, the cost and time of rebuilding, and the system’s criticality.

**Why it is needed.** Cleaning is faster but leaves doubt: an adversary with administrative or kernel access may have left persistence that cleaning misses. Rebuilding removes the doubt but costs time.

For any system where the adversary gained administrative privilege, rebuilding from a trusted source is the safer default. Cleaning may be acceptable for commodity malware on a user laptop with no privilege escalation, where EDR confirms the infection and its removal. Infrastructure as code, golden images and configuration management make rebuilding much cheaper than it once was, which shifts the balance strongly towards rebuilding in cloud and modern server environments.

<a id="sec_15_2_3"></a>

### 15.2.3 Rebuilding from Trusted Sources

**Definition.** Rebuilding from trusted sources means recreating systems from images, code and configuration whose integrity is known and which predate or are independent of the compromise.

**Purpose.** It ensures rebuilt systems do not inherit the adversary’s changes.

**What it includes.** Golden images and container images with verified provenance; infrastructure as code from protected repositories; configuration management; software from verified sources; application data restored from clean restore points, as <a href="#sec-restoring-services">Section 15.4</a> describes; and verification that the build pipeline itself was not compromised.

**Why it is needed.** A system rebuilt from a compromised image or pipeline is compromised again.

The trust in rebuild sources must be established, not assumed. If the adversary had access to the build pipeline, the artefact registry or the infrastructure repositories, those must be verified first; the provenance and signing controls described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch13-build-integrity-and-provenance.md#sec-provenance-attestations) make that verification possible. A copy of images, code and configuration in a separate recovery environment, such as the recovery vault described in the *Security Architecture Handbook*, provides a source that the adversary is unlikely to have reached.

<a id="sec_15_2_4"></a>

### 15.2.4 Removing Persistence

**Definition.** Removing persistence is the elimination of all mechanisms an adversary has set up to regain access: accounts, keys, scheduled tasks, services, web shells, implants, malicious grants and configuration changes.

**Purpose.** It closes the doors the adversary left open for themselves.

**What it includes.** An inventory of persistence found during investigation; sweeps for common persistence techniques across the estate; review of accounts, keys, tokens, application registrations, federation trusts and mailbox rules; review of network and firewall changes; and review of cloud resources and policies created during the incident window.

**Why it is needed.** Modern adversaries rarely depend on a single foothold. Removing the malware while leaving a created account or a federated trust lets them return.

Identity and cloud persistence are often missed because they are configuration rather than malware: an extra application registration with credentials, a new federation trust, an access key on a forgotten user, a role binding in a cluster or an inbox forwarding rule. Comparing the current configuration with infrastructure as code and with snapshots from before the incident window reveals these changes. The <span data-source="mitre-attack">ATT&CK;</span> persistence tactic provides a useful checklist for sweeps.

<a id="sec_15_2_5"></a>

### 15.2.5 Remediating the Root Cause

**Definition.** Remediating the root cause is fixing the weakness that allowed initial access and the weaknesses that allowed the adversary to progress.

**Purpose.** It prevents the same or another adversary from repeating the attack.

**What it includes.** Patching or mitigating the exploited vulnerability; fixing misconfigurations; strengthening authentication; closing exposed services; adding detections for the techniques used; and tracking longer-term improvements through post-incident learning, as <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a> describes.

**Why it is needed.** Eradication without remediation invites a repeat; the entry point is often known to other adversaries too.

Some root-cause fixes can happen during the incident, such as patching an exploited server before it returns to service. Others, such as replacing a legacy system or redesigning network segmentation, take months and become improvement actions with owners and dates. The incident should not be closed until immediate fixes are in place and longer-term actions are recorded, and the detection gaps the incident revealed should be filed as detection requests, as <a href="ch06-detection-engineering.md#sec-detection-engineering">Chapter 6</a> described.

<a id="sec_15_2_6"></a>

### 15.2.6 Systems That Were Exposed Before the Patch

**Definition.** The check of exposed systems examines whether a flaw was used between the first known attacks and the moment when the running service used the corrected version.

**Purpose.** It finds attackers who entered before the door was closed.

**What it includes.** The time window for each system; copies of logs and memory before a rebuild deletes them; a search for new files, jobs, accounts and outbound connections; replacement of all secrets that the affected process could read; and a recorded decision for each system.

<a id="tbl-15-2"></a>



Table 15.2: Actions for systems exposed before the patch

| Situation | Action |
|:---|:---|
| Reachable from the internet, updated after the attacks began | Search, replace secrets, rebuild if in doubt |
| Reachable only internally, updated later | Search in central logs; go deeper after any finding |
| Updated before the attacks began | Record the proof of the time |
| Component present but not affected | Record the reason (VEX) |
| Signs of use found | Open an incident, preserve evidence, rebuild, replace secrets and start the notification assessment (<a href="ch18-regulatory-notification.md#sec-regulatory-notification">Chapter 18</a>) |



**Why it is needed.** The update closes the flaw. It does not remove a web shell, a scheduled job or a stolen password. The dashboard turns green while the attacker is still inside. Installing the package is not enough: workers must be restarted, and the version that answers requests must be checked.

The window is often longer than expected. According to a yearly report by an incident response firm, exploitation in 2025 began about seven days before the patch on average. For the PHP flaws of October 2026, the trade press reported attacks on the day of the release. The starting point is therefore not the date of the entry in a list of exploited vulnerabilities, but the first known attack anywhere, with a margin.

A rebuild from trusted sources is often quicker than a proof of absence (<a href="#sec_15_2_2">Section 15.2.2</a>). Replacing the secrets remains necessary all the same, because the rebuilt service would otherwise start with the stolen password.

**Example.** After the distribution centre incident in <a href="ch12-triage-investigation-case-management.md#sec-triage-investigation-case-management">Chapter 12</a>, the retailer rebuilt all ten affected hosts from golden images rather than cleaning them, because the adversary had held administrative rights. The managed file transfer server was rebuilt on a patched version behind the supplier access gateway, both compromised accounts were replaced with new ones, and a sweep of directory and cloud configuration against snapshots from before the intrusion found and removed a scheduled task and a second remote access tool installation.

> [!WARNING]
>
> ### Common Pitfall
>
> Clean and hope. To save time, compromised servers are cleaned in place by deleting known malware. The adversary, who held administrative rights, had left a second implant and a created service account, and returns three weeks later. Rebuild systems where the adversary held privilege, and sweep identity and cloud configuration as carefully as files.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to return compromised systems to service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rebuild from trusted sources | Adversary had privilege; trusted images and code exist | High confidence; needs rebuild capability and time |
> | Clean in place | Commodity malware, no privilege escalation, EDR confirms removal | Fast; residual doubt |
> | Replace and retire | Legacy or unsupported system | Removes the weakness; longest and most costly |

<a id="sec-recovering-identity"></a>

## 15.3 Recovering Identity Systems

Identity systems — directories, identity providers, federation services, certificate authorities and secrets managers — are the foundation of every other system. An adversary who controls them controls everything, and recovery of every other service depends on them. Recovering identity is therefore both the first step and the hardest. This section describes identity compromise scenarios, on-premises directory recovery, resetting privileged credentials, cloud identity provider recovery and rotating non-human credentials. <a href="#fig-15-3">Figure 15.3</a> shows the recovery order for identity systems after a privileged compromise.



<a id="fig-15-3"></a>

![Recovery order for identity systems after a privileged compromise](../../assets/diagrams/rendered/ch15-identity.png)

*Figure 15.3: Recovery order for identity systems after a privileged compromise*



<a id="sec_15_3_1"></a>

### 15.3.1 Identity Compromise Scenarios

**Definition.** Identity compromise scenarios describe the levels of control an adversary can gain over identity systems, from a single user account to full control of the directory or identity provider.

**Purpose.** They help responders choose the right recovery approach for the level of compromise.

**What it includes.** Compromise of individual accounts; compromise of privileged accounts; compromise of identity infrastructure, such as domain controllers, federation servers or the identity provider’s administrative plane; theft of signing keys or certificates that allow forging tokens; and compromise of the synchronization between on-premises and cloud identity.

The deeper the identity compromise, the wider the recovery, as the table summarizes.

<a id="tbl-15-3"></a>



Table 15.3: Identity compromise scenarios and their recovery scope

| Scenario | What the adversary can do | Recovery scope |
|:---|:---|:---|
| Individual accounts | Act as those users | Reset credentials, revoke sessions, remove added methods |
| Privileged accounts | Change systems and identities | Reset all privileged credentials and authenticators |
| Identity infrastructure | Control any account | Rebuild directory or identity provider administration from clean sources |
| Signing keys or certificates | Forge tokens without signing in | Rotate keys twice, revoke trust, review all federations |
| Synchronization between on-premises and cloud | Move from one identity domain to the other | Recover both domains and rebuild synchronization |



**Why it is needed.** Resetting a few passwords is enough for the first level and useless for the last. Misjudging the level leads to recovery that leaves the adversary in control.

Indicators of infrastructure-level compromise include access to domain controller databases, replication requests from unusual hosts, changes to federation trusts or token-signing certificates, and administrative actions in the identity provider from unexpected sources. The identity threat detections of <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> are designed to find these. When infrastructure-level compromise is suspected, the incident is treated as level 1 under the severity scale of <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, and the out-of-band communication tenant becomes essential, because the corporate identity provider can no longer be trusted.

<a id="sec_15_3_2"></a>

### 15.3.2 Directory Recovery

**Definition.** Directory recovery is the restoration of an on-premises directory service to a trusted state after compromise or destruction, up to recovery of the entire forest.

**Purpose.** It re-establishes the trust foundation for systems that depend on the directory.

**What it includes.** Clean backups of directory controllers kept offline or in an isolated vault; documented forest recovery procedures, such as the vendor’s published forest recovery guidance, used here as a labelled example; isolated recovery networks; seizing operations roles; removing compromised controllers; and staged reconnection.

**Why it is needed.** A destroyed or deeply compromised directory stops sign-in, file access and many applications. Without a practised procedure, recovery can take weeks.

Forest recovery is rarely practised because it is disruptive, yet ransomware groups routinely target directory controllers. Organizations should keep clean directory backups outside the directory’s own trust boundary, document the recovery procedure for their environment, and rehearse it in an isolated environment at least yearly. Where the directory has shrunk to support only legacy systems, as at many organizations moving to cloud identity, reducing its footprint further reduces the recovery burden.

<a id="sec_15_3_3"></a>

### 15.3.3 Resetting Privileged Credentials

**Definition.** Resetting privileged credentials is the systematic rotation of all credentials that grant administrative control, including those of built-in and service accounts.

**Purpose.** It removes the adversary’s ability to use stolen privileged credentials or forged tickets.

**What it includes.** Resetting passwords of all privileged accounts; re-registering their authenticators; resetting the directory’s ticket-granting service account twice, with replication between resets, to invalidate forged tickets; rotating token-signing certificates in federation services; rotating keys of privileged service accounts; and verifying that no unknown privileged accounts remain.

**Why it is needed.** An adversary who stole privileged credentials or forged tickets keeps access through any number of password resets of ordinary users.

The order matters. Resets should begin from a clean administrative workstation, not from systems the adversary may control, and should cover the highest tier first. Resetting the ticket-granting account twice, with an interval long enough for replication and ticket expiry, invalidates tickets forged with the old key. Service accounts often run critical applications, so their rotation must be coordinated with application owners to avoid outages. The retailer’s discovery in <a href="ch08-identity-threat-detection.md#sec-identity-threat-detection">Chapter 8</a> that a third of service accounts had no owner shows why the inventory matters before an incident.

<a id="sec_15_3_4"></a>

### 15.3.4 Cloud Identity Provider Recovery

**Definition.** Cloud identity provider recovery is the restoration of control and trust in a cloud identity service after administrative compromise.

**Purpose.** It removes adversary control from the identity plane on which cloud and SaaS access depend.

**What it includes.** Break-glass accounts outside federation and conditional access dependencies, described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>; review and removal of administrative role assignments; review of federation trusts, application registrations, service principals and consents; revocation of sessions and tokens tenant-wide; review of conditional access and authentication policies; provider support escalation; and configuration backups for comparison.

**Why it is needed.** Cloud identity providers cannot be restored from a backup like a directory controller. Recovery means finding and reversing every malicious change.

Configuration export, kept in the recovery vault and compared regularly with the live tenant, makes this recovery possible: it shows what the tenant should look like. Adversaries who reach the identity provider’s administrative plane commonly add federation trusts or application credentials that let them forge or obtain tokens independently of user passwords; finding these is the priority. Break-glass accounts protected by hardware keys and stored in safes, like the retailer’s four, are what allows responders to regain control when administrator accounts are compromised.

<a id="sec_15_3_5"></a>

### 15.3.5 Rotating Non-Human Credentials

**Definition.** Rotating non-human credentials is the replacement of keys, secrets, certificates and tokens used by services, workloads, pipelines and integrations that may have been exposed.

**Purpose.** It removes adversary access through machine identities, which are numerous and often long-lived.

**What it includes.** An inventory of secrets in the secrets manager and elsewhere; identification of those exposed or possibly exposed; rotation in dependency order; replacing long-lived secrets with workload identity federation where possible; certificate reissue; and verification that old credentials no longer work.

**Why it is needed.** An adversary who dumped a secrets store or a pipeline’s variables may hold hundreds of credentials. Missing one leaves access.

Mass rotation is disruptive and is a reason to minimize long-lived secrets before any incident, as the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-secrets-in-pipelines) describes for pipelines. Rotation runbooks should list dependencies so that rotating a database password does not break the applications that use it in the middle of recovery. Where a secrets manager itself was compromised, recovery of the secrets manager comes before rotation, and its root keys may need to be restored from escrow.

**Example.** The reference retailer’s identity recovery runbook defines three levels — account, privileged account and identity infrastructure — with actions for each. It was exercised in the recovery vault’s clean room with a copy of the directory and the identity provider’s configuration export: the directory recovery took 6 hours, matching the identity stage of the minimum viable company recovery described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company). The exercise also found 14 service accounts whose rotation would break warehouse integrations, which were moved to managed identities over the following quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> Resetting passwords from a compromised workstation. Responders reset privileged passwords from their usual administrative laptops, which the adversary had keylogged. The new passwords are captured within minutes. Recover identity from clean, dedicated workstations or from the out-of-band environment, and assume any system the adversary touched can see what is typed on it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of identity recovery after a privileged compromise.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Targeted reset of affected accounts | Compromise limited to known accounts; no infrastructure access | Fast and low disruption; risky if scope is wrong |
> | Full privileged credential reset | Privileged accounts compromised; infrastructure not reached | Strong; coordinated outage risk for service accounts |
> | Full identity infrastructure recovery | Domain controllers, federation keys or identity admin plane compromised | Removes adversary control; days of disruption |

<a id="sec-restoring-services"></a>

## 15.4 Restoring Services Safely

Recovery returns business services to operation. Doing it safely means restoring in the right order, from restore points that are known to be clean, into environments the adversary cannot reach, with data reconciled and connections re-established in stages. <span data-source="nist-sp-800-184">NIST SP 800-184</span> describes planning for recovery from cybersecurity events, and <span data-source="iso-22301">ISO 22301</span> provides the business continuity framework. This section describes recovery priorities, clean restore points, isolated recovery environments, data reconciliation and staged reconnection. <a href="#fig-15-4">Figure 15.4</a> illustrates restoring a service safely, from priority to staged reconnection.



<a id="fig-15-4"></a>

![Restoring a service safely, from priority to staged reconnection](../../assets/diagrams/rendered/ch15-restore.png)

*Figure 15.4: Restoring a service safely, from priority to staged reconnection*



<a id="sec_15_4_1"></a>

### 15.4.1 Recovery Priorities

**Definition.** Recovery priorities are the order in which business services and their dependencies are restored, derived from business impact.

**Purpose.** They focus scarce recovery effort on what the business needs most.

**What it includes.** The minimum viable company — the smallest set of services the business needs to keep trading — described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company); recovery time and recovery point objectives from business impact analysis under <span data-source="iso-22301">ISO 22301</span>; dependency maps, especially on identity, PKI and secrets; and decision authority for changing priorities during an incident.

**Why it is needed.** In a large incident, everything cannot be restored at once. Without agreed priorities, teams restore what they know best, not what the business needs.

Dependencies decide the real order: almost every service depends on identity, name resolution, certificates and secrets, so these come first whatever the business priority. Priorities should be agreed with business owners before incidents and confirmed by the crisis management team during them, as <a href="ch17-crisis-management-communication.md#sec-crisis-management">Chapter 17</a> describes. Business owners may accept manual workarounds for some services, which can change the order: if stores can take card payments offline, the online store may come first.

<a id="sec_15_4_2"></a>

### 15.4.2 Clean Restore Points

**Definition.** A clean restore point is a backup, snapshot or copy taken before the compromise or verified to be free of the adversary’s changes, from which a system or dataset can be restored.

**Purpose.** It prevents recovery from restoring the adversary’s access along with the data.

**What it includes.** Immutable backups with retention longer than typical dwell time; knowledge of the compromise window from investigation; scanning of restore points for malware and indicators; integrity checks such as volume and record counts; separation of data from executable content; and choosing the latest restore point that is verified clean.

**Why it is needed.** Adversaries often dwell for weeks before acting, so recent backups may contain their tools or backdoors. Restoring them restores the compromise.

The dwell times found in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> — 11 days and about 7 months — show why backup retention and the investigation’s timeline matter. Data, such as database records, is usually safe to restore from a point inside the compromise window once scanned and checked, provided executables and configuration come from trusted sources instead. Executables, scripts and configuration should come from before the compromise window or from trusted rebuild sources. The choice of restore point trades data loss against confidence, and the incident commander records it.

<a id="sec_15_4_3"></a>

### 15.4.3 Isolated Recovery Environments

**Definition.** An isolated recovery environment, often called a clean room, is a separate environment with its own identity and network where systems are restored and verified before reconnection.

**Purpose.** It lets the organization rebuild while the adversary may still be present in the main environment.

**What it includes.** A separate cloud organization or account set with its own identity provider; network separation from production; pre-staged images, infrastructure as code and tools; access for named recovery custodians; and procedures to promote verified systems back into production or to run from the clean room temporarily.

**Why it is needed.** Restoring into an environment the adversary still controls undoes the recovery. Waiting until the main environment is fully trusted can take days.

The retailer’s recovery vault, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery), includes a clean room that can be built in about two hours. Restoring services into it lets the business resume trading while responders continue to verify the main environment. The trade-off is complexity: services run temporarily from a different environment, integrations must be re-pointed, and the move back must itself be planned.

<a id="sec_15_4_4"></a>

### 15.4.4 Data Reconciliation

**Definition.** Data reconciliation is the process of identifying and recovering data created or changed between the restore point and the incident, and resolving inconsistencies between systems.

**Purpose.** It closes the gap that restoring from an earlier point creates.

**What it includes.** Identifying the data gap; sources for recovering transactions, such as event streams, payment provider records, partner systems and logs; reprocessing procedures; reconciliation between dependent systems; communication with affected customers; and decisions on data that cannot be recovered.

**Why it is needed.** Orders, payments and stock changes made in the gap affect customers and finances; ignoring them creates errors, complaints and financial loss.

Reconciliation is business work as much as technical work and needs the service owners, finance and customer service involved. Event streams and integration logs that retain messages for several days are valuable here, because they allow transactions to be replayed. Reprocessing must avoid side effects, such as sending duplicate customer notifications or charging payments twice, which the worked example in this chapter illustrates.

<a id="sec_15_4_5"></a>

### 15.4.5 Staged Reconnection

**Definition.** Staged reconnection is the gradual return of restored systems to production networks, integrations and users, with monitoring at each stage.

**Purpose.** It limits the impact if a restored system is still compromised or a restored integration misbehaves.

**What it includes.** Reconnection order; verification at each stage; heightened monitoring; outbound integrations disabled until data is reconciled; limited user groups before full opening; and rollback criteria.

**Why it is needed.** Reconnecting everything at once makes it hard to tell what went wrong if something does, and exposes the whole business to any remaining compromise.

A typical sequence is to restore identity and core infrastructure, restore the service in isolation and test it, connect it to dependencies one at a time, open it to internal users, then to a small group of customers or stores, and then to everyone. Each stage has a check: authentication works, no unexpected outbound connections occur, data matches expectations. The incident commander and service owner agree to move to each stage.

**Example.** The retailer’s recovery runbooks follow the minimum viable company order: identity, PKI and secrets, then platforms and data, then applications. Restore points for data are checked for malware and record volumes before use; images and code come from the recovery vault. Every runbook starts with outbound integrations — email, SMS, payment capture and supplier feeds — disabled, and enables them one at a time after reconciliation.

> [!WARNING]
>
> ### Common Pitfall
>
> Restoring the backdoor. The latest backup is restored to get the business running quickly. It was taken two weeks into an adversary’s dwell time and includes their web shell and a created account. The adversary is back the same night. Determine the compromise window, restore executables and configuration from trusted sources, and scan data restore points before use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to restore a critical service while the main environment is not yet trusted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Restore into the main environment after verification | Scope contained; verification can finish quickly | Simplest end state; service waits for verification |
> | Restore into an isolated recovery environment | Main environment untrusted; service is urgent | Trading resumes sooner; temporary complexity and a later move back |
> | Manual workaround until main environment is trusted | Service can be replaced by manual processes for a while | No technical risk; business cost and staff effort |

<a id="sec-verifying-recovery"></a>

## 15.5 Verifying Recovery

Recovery is complete only when the organization is confident that the adversary is gone and the business is operating normally. Verification provides that confidence. This section describes recovery criteria, heightened monitoring, post-recovery hunting, business validation and declaring the end of the incident. <a href="#fig-15-5">Figure 15.5</a> illustrates verifying recovery before declaring the end of the incident.



<a id="fig-15-5"></a>

![Verifying recovery before declaring the end of the incident](../../assets/diagrams/rendered/ch15-verify-recovery.png)

*Figure 15.5: Verifying recovery before declaring the end of the incident*



<a id="sec_15_5_1"></a>

### 15.5.1 Recovery Criteria

**Definition.** Recovery criteria are the explicit conditions that must be met before a service or the organization is declared recovered.

**Purpose.** They make the end of recovery a decision based on evidence rather than on systems being online.

**What it includes.** Technical criteria, such as systems rebuilt or verified, credentials rotated, root cause fixed and no adversary activity for a defined period; business criteria, such as services operating within normal ranges and data reconciled; and governance criteria, such as notifications made and lessons learned scheduled.

**Why it is needed.** Without criteria, recovery ends when people are tired, and the adversary’s continued presence or an unreconciled data gap is found later.

Criteria should be defined per incident category in the playbooks and confirmed by the incident commander for each incident. A period without adversary activity, such as 14 or 30 days of heightened monitoring, is a common criterion for severe incidents. The criteria also mark when the incident moves from response to post-incident learning, described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>.

<a id="sec_15_5_2"></a>

### 15.5.2 Heightened Monitoring

**Definition.** Heightened monitoring is a period of increased detection sensitivity and attention on recovered systems, identities and the techniques the adversary used.

**Purpose.** It catches remaining adversary access or a return attempt quickly.

**What it includes.** Specific detections for the adversary’s indicators and techniques; lower thresholds on recovered systems; alerts for use of rotated credentials; monitoring of entry points; increased hunting cadence; and a defined period and owner.

**Why it is needed.** Adversaries who are evicted often try to return, through remaining access or the same entry point. The weeks after recovery are when they are most likely to be caught.

Old credentials make good tripwires: an attempt to use a rotated key or a disabled account is a strong signal that the adversary still holds it. Honeytokens, described in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, can be placed in the recovered environment to detect a returning adversary. The MDR provider should be told which systems are under heightened monitoring so that night alerts are handled with the right urgency.

<a id="sec_15_5_3"></a>

### 15.5.3 Post-Recovery Hunting

**Definition.** Post-recovery hunting is a set of threat hunts run after recovery to look for signs that the adversary remains or has returned.

**Purpose.** It actively tests the assumption that eradication was complete.

**What it includes.** Hunts for the adversary’s techniques across the estate, not just the known scope; review of new accounts, keys and configuration changes since recovery; checks of persistence locations; and, for severe incidents, an independent compromise assessment.

**Why it is needed.** Heightened monitoring waits for the adversary to act; hunting looks for them while they are quiet.

The hunting programme of <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a> provides the method. Hunts should be scheduled at intervals after recovery, for example after one week and after one month. For severe incidents, an independent compromise assessment by the retainer, using the pre-paid hours described in <a href="ch04-incident-response-readiness.md#sec-ir-readiness">Chapter 4</a>, gives an outside view that the internal team, which may have missed the adversary once, cannot.

<a id="sec_15_5_4"></a>

### 15.5.4 Business Validation

**Definition.** Business validation is the confirmation by business owners that restored services work correctly and that data is complete and accurate.

**Purpose.** It ensures recovery meets business needs, not just technical checks.

**What it includes.** Functional testing by business users; checks of key data such as orders, stock and finances; review of performance and error rates against normal ranges; customer-facing checks; and formal sign-off by the service owner.

**Why it is needed.** A service can be technically online but functionally broken: missing data, wrong prices or failed integrations.

Business validation should be planned in the recovery runbooks, with named validators and test scripts, so that it does not wait for people to work out what to check. The service level objectives defined with site reliability engineering give objective measures of normal operation. Sign-off is recorded in the case.

<a id="sec_15_5_5"></a>

### 15.5.5 Declaring the End of the Incident

**Definition.** Declaring the end of the incident is the formal decision that response and recovery are complete and that remaining work moves to normal improvement processes.

**Purpose.** It releases people and resources and starts post-incident learning.

**What it includes.** Confirmation that recovery criteria are met; handover of open actions to owners; communication to stakeholders; closure of the case with its timeline and decisions; scheduling of the post-incident review; and release of crisis arrangements.

**Why it is needed.** Incidents that never formally end keep people in crisis mode, while incidents ended too early leave work undone.

The incident commander declares the end after confirming criteria with the service owners and, for severe incidents, the crisis management team. Communication should state what remains, such as heightened monitoring continuing for 30 days. The post-incident review, described in <a href="ch19-post-incident-learning.md#sec-post-incident-learning">Chapter 19</a>, should take place within a few weeks while memories are fresh.

**Example.** The reference retailer’s recovery criteria for level 1 and level 2 incidents require rebuilt or verified systems, rotated credentials, fixed root cause, business sign-off, 30 days of heightened monitoring with no adversary activity, and hunts after one week and one month. After the acquired estate web shell found in <a href="ch11-threat-hunting-deception.md#sec-threat-hunting-deception">Chapter 11</a>, the retainer’s compromise assessment used 40 of the pre-paid hours and found nothing further, which allowed the incident to be closed.

> [!WARNING]
>
> ### Common Pitfall
>
> Online equals recovered. The service is back, the bridge call ends and everyone goes home. Nobody watches the rotated credentials or hunts for remaining access, and a forgotten access key is used again a fortnight later. Define recovery criteria, keep heightened monitoring for an agreed period and run post-recovery hunts before declaring the end.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to confirm the adversary is gone after a severe incident.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Heightened monitoring only | Contained incident with high confidence in scope | Low effort; relies on the adversary acting |
> | Monitoring plus internal hunts | Most level 1 and level 2 incidents | Active check; uses internal skills and time |
> | Independent compromise assessment | Long dwell, infrastructure compromise or external scrutiny | Outside view and assurance; cost and time |

<a id="sec-recovery-worked-example"></a>

## 15.6 Worked Example — Restoring Click and Collect from the Recovery Vault

**Context and constraints.** At 05:40 on a Sunday, an adversary using a stolen browser session of a platform engineer deleted the database clusters, replicas and in-account snapshots of the click and collect service in its three production accounts in the primary cloud. The session had been stolen by information-stealing malware on the engineer’s laptop, and the engineer held a standing elevated role in the order domain’s accounts that included the right to assign roles. The adversary also tried to delete the central backups and to shorten their retention; organization policies and the two-administrator rule blocked both. A detection for mass deletion of databases alerted at 05:52, the MDR provider paged the incident commander, and the session and the engineer’s accounts were revoked by 06:20. The incident was declared at level 1. Click and collect was suspended on the storefront at 06:30; home delivery, which runs on a separate service, continued. Investigation found two users with access keys created by the adversary in other order domain accounts, and responders could not yet be sure there was no other persistence in the organization.

**Alternatives considered.** Three ways to restore click and collect were compared at 07:30.

<a id="tbl-15-4"></a>



Table 15.4: Options considered for restoring click and collect

| Option | Approach | Main drawback |
|:---|:---|:---|
| Restore in the primary cloud from central backups | Wait until the order domain accounts are verified, then restore | Verification estimated at two to three days |
| Restore in the recovery vault’s clean room | Build the service in the clean room from vault images and code with the 02:00 daily copy | About 3 hours 40 minutes of data to reconcile; temporary environment |
| Manual operation in stores | Stores serve collections from order records by hand | Feasible only for orders already placed; no new orders |



**Outcome.** The crisis team chose the clean room, while stores served existing Sunday collections by looking up orders in the order service, which was unaffected. Two of the four recovery custodians approved access to the vault at 07:50. The clean room was built by 09:55, the service was deployed from vault images and infrastructure code, and the database was restored from the 02:00 copy after a malware scan and record-count check against the previous days. The storefront was re-pointed to the clean room through the edge configuration. Orders placed between 02:00 and the deletion — about 1,100 — were reconstructed from the storefront’s order event stream and checked against payment provider records. Outbound integrations were enabled one at a time. Internal users tested the service at 17:00, a store region was opened at 18:30 and click and collect reopened nationally at 19:30, 13 hours 50 minutes after the deletion. The service moved back to the primary cloud nine days later, after the order domain accounts had been verified and a compromise assessment had found no further persistence. <a href="#fig-15-6">Figure 15.6</a> shows timeline of the click and collect recovery from the vault.



<a id="fig-15-6"></a>

![Timeline of the click and collect recovery from the vault](../../assets/diagrams/rendered/ch15-vault.png)

*Figure 15.6: Timeline of the click and collect recovery from the vault*



**Costs and measures.** The response took about 90 person-days over three weeks, including the move back and 30 retainer hours. Lost click and collect sales were estimated at about 0.3 million euros. No data was lost permanently. Standing elevated roles in production accounts were replaced with just-in-time elevation for all platform engineers within six weeks, browser session binding to managed devices was enabled for the cloud console, and the mass deletion detection was extended to trigger automatic suspension of the acting identity after approval by the on-call incident commander.

**Failure scenario.** When the notification integration was enabled at 17:20, the restored service reprocessed its queue of pending messages from the restore point and sent “your order is ready” text messages for about 4,000 orders that had already been collected the previous evening. Customer service received several hundred calls, and some customers came to stores for orders they already had. The integration was disabled within 25 minutes and an apology message was sent. The recovery runbook was changed so that queues restored with a database are drained and checked against order status before any outbound integration is enabled, and reconciliation now includes a dry run that counts the messages each integration would send.

> [!NOTE]
>
> ### Review Checklist — Containment, Eradication and Recovery
>
> - □ Playbooks give default containment options per incident category and asset class, with delegated authority.
> - □ Identity containment covers every credential type: passwords, sessions, refresh tokens, keys and grants.
> - □ Containment timing weighs ongoing harm against adversary awareness, and the reasoning is recorded.
> - □ Eradication follows scoping by indicator and technique, and systems where the adversary held privilege are rebuilt.
> - □ Persistence sweeps cover identity, cloud and network configuration, not only files.
> - □ Identity recovery procedures cover account, privileged and infrastructure levels and are rehearsed yearly.
> - □ Recovery follows business priorities and dependencies, from restore points verified clean.
> - □ An isolated recovery environment can run critical services while the main environment is untrusted.
> - □ Restored outbound integrations stay disabled until data is reconciled and queues are checked.
> - □ Recovery criteria, heightened monitoring and post-recovery hunts are completed before the incident is closed.
> - □ Systems exposed before an emergency patch are searched, and secrets that the process could read are replaced.

*Developed as a case:* [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Containment limits damage while a lasting fix is prepared, and ranges from disabling one account to disconnecting every site.
- Incomplete eradication is the main reason adversaries return, so access, tools, persistence and entry weaknesses must all be removed.
- Identity systems are the foundation of every other system, and their recovery after privileged compromise needs its own plan.
- Safe restoration follows the right order, from restore points known to be clean, into environments that can be trusted.
- Recovery is complete only when the organization is confident that the adversary is gone and the business runs normally.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  When should containment happen, and what does each choice risk (<a href="#sec-containment-strategies">Section 15.1</a>)?
2.  When must compromised systems be rebuilt from trusted sources, and when can they be cleaned in place (<a href="#sec-eradication-rebuild">Section 15.2</a>)?
3.  How broad should identity recovery be after a privileged compromise (<a href="#sec-recovering-identity">Section 15.3</a>)?
4.  When should a critical service be restored into an isolated recovery environment (<a href="#sec-restoring-services">Section 15.4</a>)?
5.  In restoring click and collect, why did customers receive messages for orders already collected, and what does it teach about restoring integrations (<a href="#sec-recovery-worked-example">Section 15.6</a>)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- Nelson, A., Rekhi, S., Souppaya, M. and Scarfone, K. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Revision 3, 2025.
- Bartock, M. et al. *Guide for Cybersecurity Event Recovery*. NIST Special Publication 800-184,
  2016. 
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- Microsoft. *Active Directory Forest Recovery Guide*. Online documentation (labelled example of vendor directory recovery guidance).
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version. Enterprise matrix, Persistence (TA0003).
- Mandiant. *M-Trends 2026*. Google Cloud, 2026.
- Walker, James. “PHP2Shell disclosure unravels after leaks forced early patch drop”. TechTarget, 22 October 2026.

<!-- /library -->

- Section 15.5 in the data trilogy: *Data Architecture Handbook*, [Section 18.4, Consistent Recovery and Point-in-Time Restore](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time); *Data Engineering Handbook*, [Section 18.4, Restore Drills](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills).

---

← [14. Digital Forensics](ch14-digital-forensics.md) · [Contents](../../README.md) · [16. Incident Playbooks](ch16-incident-playbooks.md) →
