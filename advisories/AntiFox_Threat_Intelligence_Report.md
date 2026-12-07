# AntiFox: Agentic Penetration Testing Framework — Threat Intelligence Assessment

## 1. Executive summary

AntiFox is an independently developed derivative of ARTEX, an AI-assisted penetration testing framework. Public reporting associates AntiFox infrastructure with real compromises of internet-facing applications and unauthorized AWS activity. The primary enterprise risk is the compression of the interval between exploitation, credential exposure and cloud compromise, rather than a novel vulnerability or malware mechanism.

**Risk assessment: High** for organizations with exposed applications, weak workload identities or secrets stored in application configuration. This is an analytical assessment, not a CVSS score. Confidence is high in the existence of the framework and reported abuse, moderate in specific version-level differences, and low in attribution to any named threat group.

AntiFox is growing, but available evidence does not establish that most ARTEX operators have migrated. Shadowserver's November snapshot still showed ARTEX as the dominant exposed framework. Defenders should treat both as members of the same behavioral threat family and prioritize web-shell detection, credential protection, cloud audit telemetry and rapid containment.

## 2. Origin, evolution and adoption

| Date | Development |
|---|---|
| July 2026 | Original ARTEX published. |
| 8 October 2026 | Original repository removed, according to public tracking. |
| 9 October 2026 | AntiFox repository created; reportedly derived from ARTEX v0.1.1. |
| 30 October 2026 | AntiFox v2.0.3 reported. |
| 10 November 2026 | Arctic Wolf reporting identifies malicious AntiFox-linked activity. |
| 23 November 2026 | AntiFox v2.1.0 reported by third-party tracking. |
| 6 December 2026 | Tracker reports 1,012 stars and eighth place among 762 tracked ARTEX copies. |

The original ARTEX release line reportedly ended at v0.3.15. A maintained ARTEX fork was reported at v0.3.30 on 14 November. AntiFox uses independent version numbering; a larger version number does not demonstrate technical superiority. Both projects reportedly use AGPL-3.0. 

Shadowserver reported roughly 200 exposed AntiFox instances by late November, up from very few, while ARTEX generally accounted for approximately 70% of exposed agentic frameworks. These are public-console observations, not unique attackers, installations or confirmed attacks. Private deployments are not measured.

## 3. Technical architecture and comparison

AntiFox is an operator-side orchestration platform, not necessarily a binary installed on a victim. Its reported architecture retains a Go backend, embedded Next.js interface and PostgreSQL persistence. ARTEX uses model-driven planning, execution workers and a shared representation of findings. The model and orchestration infrastructure may remain entirely outside the victim network, so endpoint detection must focus on resulting activity. 

| Component | ARTEX baseline | AntiFox assessment |
|---|---|---|
| Backend and UI | Go, Next.js | Same reported stack; rebranded console |
| Persistence | PostgreSQL | Retained according to public descriptions |
| Agent roles | Goal definition, planner, workers, reporting | Planner, workers and operator-facing agent described in secondary reporting; exact role changes unverified |
| Knowledge representation | Shared asset/finding graph | Global and task-level graphs reported; novelty relative to later ARTEX versions unverified |
| Extensibility | External tools and agent skills | MCP and skill extensions reported; no independent feature parity test |
| Traffic evidence | Tool and agent output | Traffic recording reported; implementation not independently verified |
| Reporting | Automated findings and evidence | Revised reporting/documentation described in public coverage |
| Console | ARTEX branding | AntiFox branding; TCP 8787 reported as default, not a unique identifier |
| Release lineage | Original and multiple maintained forks | Separate release history derived from an earlier ARTEX version |

### Security implications

- Model-independent execution means that blocking a particular AI service is insufficient.
- Conventional web and API weaknesses remain relevant: injection, authorization failures, unsafe uploads and exposed management surfaces.
- Credential discovery and cloud access can extend the impact beyond the original application.
- Parallel, adaptive activity can produce unusually dense sequences of endpoint, identity and cloud events.
- No reviewed evidence establishes a unique AntiFox exploit, reliable AntiFox-only evasion mechanism, or superiority over current ARTEX forks.

The comparison is documentation-based. No source-code diff, binary reverse engineering or controlled execution was performed. Features described by maintainers or secondary sources should not be treated as independently validated capabilities.

## 4. Publicly reported attacks

### 4.1 Internet-facing IIS compromise and AWS access

Arctic Wolf reporting describes AntiFox-associated activity against an IIS application, including unauthorized server-side script execution, access to application configuration and attempted database authentication. Subsequent reporting links an IIS compromise hosted on EC2 with use of AWS credentials and access to cloud services. A production secret was retrieved and modified. The initial application vulnerability was not publicly identified in the reviewed material.

### 4.2 Valid AWS credential abuse

Reporting also describes cloud access using existing AWS identities, with extensive discovery across multiple services and a successful Secrets Manager read despite many denied requests. The original acquisition mechanism for credentials in the separately described entry path remains uncertain. Do not assume that all reported events belong to a single victim or operator.

### 4.3 Additional observed activity

eSentire reports activity involving both ARTEX and AntiFox, including scanning, password attacks and post-compromise behavior. Its public summary does not assign every observation to one framework.

### Attribution boundaries

No named AntiFox operator or publicly named victim was established in the reviewed sources. The FBI and Microsoft describe separate ARTEX campaigns, including financial-sector and supply-chain incidents. These should not be relabeled as AntiFox attacks without direct evidence. Hosting geography, language and framework choice do not establish nationality or state sponsorship.

## 5. Indicators and hunting artifacts

The following are defensive leads, not an exhaustive IOC feed. Defang network indicators for distribution. Validate provenance, recency and local context before enforcement.

| Indicator | Type | Scope / interpretation |
|---|---|---|
| `47.79.4[.]33` | IPv4 | Secondary AntiFox incident feed; independently unverified here |
| `8.208.101[.]210` | IPv4 | Secondary AntiFox incident feed; independently unverified here |
| `c370d03542ed2ec696f7337940b14652e98e9bab` | SHA-1-length hash | Secondary feed; file role unspecified; validate before blocking |
| `pwn*.aspx` | Filename pattern | Reported IIS incident artifact; not unique |
| `cfg*.txt`, `wc*.txt`, `el*.txt` | Filename patterns | Reported staging artifacts; weak in isolation |
| `spa-api-recon` | HTTP user-agent substring | Shared ARTEX-family fingerprint; not exclusive to AntiFox |
| `artex-enrich/` | HTTP user-agent prefix | ARTEX family hunting lead, not verified AntiFox-specific |
| `norma/` | HTTP user-agent prefix | ARTEX family hunting lead, not verified AntiFox-specific |
| `AntiFox` / TCP 8787 | Console fingerprint | Exposure discovery only; not proof of compromise |

The complete secondary IOC set was not publicly accessible in the retrieved excerpt. Shadowserver offers device-identification and honeypot feeds; keep exposed-console observations separate from observed attack sources.

**TIP handling:** Create separate AntiFox and ARTEX objects with a derived-from relationship. Associate incident-specific indicators with their original source and observation dates. Tag shared signatures as family-level, assign expiration/revalidation dates to IPs, and avoid blanket cloud-provider blocks. Preserve the distinction between an exposed tool and confirmed malicious activity.

## 6. MITRE ATT&CK mapping

| Technique | ID | Evidence / applicability |
|---|---|---|
| Exploit Public-Facing Application | T1190 | Reported IIS compromise; specific flaw unknown |
| Web Shell | T1505.003 | Reported ASPX artifacts |
| Command and Scripting Interpreter | T1059 | Server-side command execution |
| PowerShell | T1059.001 | Configuration inspection reported |
| Credentials in Files | T1552.001 | Application configuration exposure |
| Valid Accounts: Cloud Accounts | T1078.004 | AWS identity abuse |
| Cloud Service Discovery | T1526 | Cloud API enumeration |
| Data from Cloud Storage | T1530 | Investigate where cloud object access is observed |
| Data Staged | T1074 | Reported application-file staging |

This is an analyst mapping, not a vendor-published AntiFox ATT&CK profile. Validate against incident evidence before assigning techniques to individual cases.

## 7. Microsoft Defender detection and defense strategy

| Product | Recommended role |
|---|---|
| Defender for Endpoint (MDE) | Detect server process abuse, web-shell writes, suspicious child processes and outbound connections; isolate supported compromised hosts |
| Defender XDR | Correlate endpoint, identity and cloud alerts; enable supported automatic attack disruption and validate prerequisites |
| Defender for Cloud | Onboard AWS accounts and workloads; assess exposure, permissions and available workload/cloud alerts |
| Defender for Identity | Detect on-premises AD abuse if an intrusion reaches monitored domain infrastructure; not an AWS IAM sensor |
| Defender for Cloud Apps | Monitor supported connected SaaS activity and anomalous sessions; do not assume complete AWS API visibility |
| Defender Vulnerability Management | Prioritize exposed vulnerable software and remediation; supplement with application testing |
| Defender EASM | Identify external assets and unintended management exposure; confirm ownership and coverage |
| Microsoft Sentinel | Ingest AWS CloudTrail, WAF, IIS and other logs; correlate cross-domain activity and run incident playbooks |
| Entra ID Protection | Investigate risky Entra identities if affected; AWS credentials require AWS-side response |

Microsoft's published ARTEX guidance supports behavioral detection and automatic attack disruption. This does not establish a dedicated AntiFox signature or guarantee that every listed product will generate an alert. Coverage depends on licensing, onboarding, platform and configuration.

## 8. Advanced Hunting and Sentinel analytics

These are original defensive hunting queries, not Microsoft-published AntiFox signatures. They have not been executed in a production tenant. Tune lookback periods, exclusions and thresholds against normal activity. Start in hunting mode before creating custom detections.

### 8.1 MDE: IIS worker launching interpreters

```
DeviceProcessEvents
| where Timestamp > ago(7d)
| where InitiatingProcessFileName =~ "w3wp.exe"
| where FileName in~ ("cmd.exe", "powershell.exe", "pwsh.exe", "cscript.exe", "wscript.exe")
| project Timestamp, DeviceId, DeviceName, ReportId, AccountName,
          FileName, ProcessCommandLine, InitiatingProcessCommandLine
```

Investigate unexpected application-pool execution. Legitimate applications may launch helper processes; baseline by application and server role.

### 8.2 MDE: IIS writing suspicious scripts or staged files

```
DeviceFileEvents
| where Timestamp > ago(7d)
| where InitiatingProcessFileName =~ "w3wp.exe"
| where ActionType in~ ("FileCreated", "FileModified", "FileRenamed")
| where FileName endswith ".aspx"
    or FileName matches regex @"(?i)^(cfg|wc|el).*\.txt$"
| project Timestamp, DeviceId, DeviceName, ReportId, ActionType,
          FileName, FolderPath, SHA1, InitiatingProcessCommandLine
```

Unexpected executable content in upload directories deserves immediate review. Deployment activity and legitimate generated files can trigger this query.

### 8.3 MDE: Known incident IP leads

```
DeviceNetworkEvents
| where Timestamp > ago(30d)
| where RemoteIP in ("47.79.4.33", "8.208.101.210")
| project Timestamp, DeviceId, DeviceName, ReportId, RemoteIP,
          RemotePort, RemoteUrl, InitiatingProcessFileName, ActionType
```

These are secondary-source leads, not validated blocklist entries. Endpoint telemetry may not expose all inbound HTTP clients; search WAF and reverse-proxy logs as well.

### 8.4 Sentinel: AWS secret access and modification

```
AWSCloudTrail
| where TimeGenerated > ago(7d)
| where EventSource =~ "secretsmanager.amazonaws.com"
| where EventName in~ ("GetSecretValue", "PutSecretValue", "UpdateSecret")
| where isempty(ErrorCode)
| project TimeGenerated, EventName, SourceIpAddress,
          UserIdentityArn, UserAgent, AWSRegion
```

Compare with approved workload identities, expected regions and normal access patterns. Unexpected successful secret modifications are particularly urgent.

### 8.5 Sentinel: Cross-service AWS discovery bursts

```
AWSCloudTrail
| where TimeGenerated > ago(24h)
| where EventName startswith "List" or EventName startswith "Describe"
    or EventName startswith "Get"
| summarize Calls=count(), Services=dcount(EventSource),
    Denied=countif(isnotempty(ErrorCode)),
    Successful=countif(isempty(ErrorCode)),
    Operations=make_set(EventName, 30)
    by bin(TimeGenerated, 5m), SourceIpAddress, UserIdentityArn
| where Calls >= 30 and Services >= 5
| order by Calls desc
```

Thresholds are illustrative, not observed AntiFox constants. ErrorCode can represent failures other than authorization denial; the Denied field is a broad error count and should be refined for production. Correlate successful sensitive operations even when most requests fail. Validate AWSCloudTrail table and column names against the connector schema in use.

### 8.6 WAF and reverse-proxy hunting

Search raw HTTP logs for the user-agent substrings in section 5, unusually rapid changes in requested paths, repeated rejected requests followed by successful access, and requests to newly created server-side scripts. Preserve original client IP information through trusted proxy headers. A user agent is neither necessary nor sufficient for attribution.

## 9. Prevention and hardening

- **Internet edge:** Inventory public applications, prioritize known exploited vulnerabilities, restrict administrative interfaces, apply managed WAF protections and tune rate limits to application behavior. Do not rely on WAF alone.
- **IIS:** Remove unnecessary write permissions from application pools, prevent script execution in upload directories, restrict application identities and monitor web-root changes.
- **Endpoints:** Enable supported EDR, cloud-delivered protection, tamper protection and applicable attack surface reduction policies. Test server workload compatibility before enforcement.
- **AWS:** Use narrowly scoped temporary workload credentials, require IMDSv2 where applicable, remove static keys from application files, constrain secret access and modifications, and enable CloudTrail and GuardDuty. Configure relevant data-event logging where needed.
- **Identity:** Apply least privilege, phishing-resistant MFA for human identities, conditional access where supported, and separate administrative accounts.
- **Segmentation:** Restrict application-to-database and outbound connectivity to necessary services. Protect backup and management networks.
- **Deception:** Consider monitored decoys and honeytokens in controlled environments. Never use real production secrets as bait.
- **Telemetry:** Centralize WAF, IIS, endpoint, identity and AWS audit records. Alert on ingestion failures and retain logs according to incident-response and regulatory requirements.

## 10. Incident response priorities

| Priority | Action |
|---|---|
| Immediate | Triage suspicious web-server execution and cloud secret access together. Preserve evidence and contain compromised workloads using supported mechanisms. |
| Immediate | Disable or revoke affected AWS credentials and sessions using AWS controls; rotate exposed secrets and downstream credentials. Coordinate to avoid uncontrolled production outages. |
| First hour | Identify affected identities, resources, secret versions and successful API calls. Review application logs and endpoint process/file history. |
| Same day | Determine initial access, persistence and data impact; inspect connected databases, storage and identity systems. |
| Recovery | Rebuild or remediate affected systems, validate permissions, restore trusted secret versions, and monitor for renewed activity. |

A secret read is not proof that every downstream system was compromised. A failed API request does not prove the incident was contained. Establish scope from successful operations and corroborating evidence.

## 11. Recommended CTI and SOC deliverables

1. Publish an AntiFox activity profile linked to ARTEX rather than duplicating all family-level indicators.
2. Run retrospective hunts for IIS process abuse, suspicious file writes and unusual AWS activity.
3. Validate Defender for Endpoint coverage of public-facing workloads and CloudTrail ingestion into Sentinel.
4. Create a joint cloud/endpoint escalation playbook with explicit ownership for credential revocation.
5. Test detection coverage using benign, authorized simulations of relevant telemetry; measure alert latency and containment readiness.
6. Reassess adoption and IOC freshness weekly while public reporting evolves.

## 12. Intelligence gaps and limitations

- No direct repository diff or runtime validation was conducted; feature comparison is not exhaustive.
- Full primary incident IOC lists and artifact samples were not retrieved. The two IPs and hash are secondary-source leads.
- No named AntiFox threat actor, named victim, or confirmed migration majority was established.
- No tenant-specific Defender configuration or detection results were available; KQL and recommendations require local validation.
- Public infrastructure counts have different collection windows and cannot be compared as if they were installation or attack totals.

## 13. References

1. Microsoft Threat Intelligence, 25 Nov 2026, [ARTEX architecture and defensive guidance](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).
2. Cloud Security Alliance, 12 Nov 2026, [AntiFox in the Wild](https://labs.cloudsecurityalliance.org/research/csa-research-note-antifox-agentic-cloud-intrusions-20261112/).
3. Shadowserver, 25 Nov 2026, [Agentic AI Attack Frameworks in the Wild](https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/).
4. ARTEX.sh, [AntiFox comparison](https://www.artex.sh/compare/antifox-vs-artex) (third-party tracker; November snapshot).
5. ARTEX.sh, [AntiFox tracking profile](https://www.artex.sh/forks/antifox-ai-antifox) (data dated 6 Dec 2026).
6. Maltiverse, [AntiFox threat profile](https://maltiverse.com/threat-observatory/malware/antifox) (secondary source).
7. Threadlinqs, [AntiFox IIS Webshells and AWS Key Theft](https://intel.threadlinqs.com/threat/TL-2026-5777) (secondary source, partial public IOC set).
8. Arctic Wolf, [Agentic Intrusions in the Wild](https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/) (December follow-up).
9. eSentire, [Increase in ARTEX and Other Autonomous Penetration Testing Framework Usage](https://www.esentire.com/security-advisories/increase-in-artex-and-other-autonomous-penetration-testing-framework-usage).
10. FBI, 13 Nov 2026, [FLASH-20261113-001](https://www.ic3.gov/CSA/2026/261113.Pdf).
11. Microsoft, 29 Nov 2026, [Defending against ARTEX with Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/).
12. MITRE, [ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/).
13. Microsoft Learn, [Advanced hunting schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables) and [AWSCloudTrail table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/awscloudtrail).
