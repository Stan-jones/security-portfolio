# Microsoft Sentinel Incident Investigation

> **Type:** SOC incident investigation (two incidents, one portfolio report)
> 
> **Access:** Microsoft Sentinel Reader on the workspace, Reader on the lab resource group (read-only)
> 
> **Skills:** Microsoft Sentinel, KQL, incident triage, threat hunting, MITRE ATT&CK mapping

---

## Introduction

Two incidents were waiting in the Sentinel queue: a source IP probing disabled accounts, and a beacon to a known Solorigate command-and-control domain. I investigated each, wrote a report for each, 
traced how the second was detected, and ranked them.

---

## Incident 1: Suspicious Authentication Activity

| | |
|---|---|
| **Severity** | **Medium**. The volume was small and I hadn't confirmed any activity after sign-in. I would raise it to High if that review showed suspicious actions. |
| **Classification** | **True positive** |
| **Entities** | IP address (the only entity attached to the incident). |

**What happened:** An analytics rule fired on an IP attempting sign-ins to disabled accounts. The IP made failed attempts against one disabled account, then one successful sign-in
against a different, active account. The IP also geolocated to a foreign country (which is context only, since VPNs and travel exist, but unlikely in this scenario).

<img width="2451" height="1264" alt="image" src="https://github.com/user-attachments/assets/1013302e-8f48-4cc6-8c97-93604efe866e" />
<img width="1573" height="1195" alt="image" src="https://github.com/user-attachments/assets/6adad089-105c-4fc3-955b-340fd9b494b4" />


**Investigation:**

1. **Read the incident's evidence** (Incidents queue: filters cleared, time range widened), which showed a single IP entity with a Suspicious verdict.
2. **Compared successes and failures per account** for that IP in the sign-in table:

```kql
SigninLogs_CL
| where IPAddress == "<source_ip>"
| summarize Successes = countif(ResultType == 0), Failures = countif(ResultType != 0) by UserPrincipalName_s
| sort by Successes desc
```
<img width="1404" height="816" alt="image" src="https://github.com/user-attachments/assets/4fd61c15-d964-49e9-8990-7e557992a95d" />


   Failures landed on the disabled account, and the success landed on exactly one real account.

3. **Confirmed the successful sign-in** (time, account, app) with a second query filtered to `ResultType == 0`.

**What I did not establish:** what the account did after signing in. 

**Recommended actions**:

1. **Revoke the active account's sessions, then reset its credentials.** Revoking first ends any session the attacker holds.
2. **Confirm MFA is registered and enforced** (and check for newly added authentication methods).
3. **Block the source IP and add it to a watchlist.** (This is a stopgap, since attackers rotate IPs.)
4. **Review the account's activity after sign-in** (mailbox, app consents, resource changes).
5. **Follow up:** confirm the disabled account stays disabled. Check if the IP touched other accounts and notify the account owner.

---

## Incident 2: Solorigate Network Beacon

| | |
|---|---|
| **Severity** | **High**. A live C2 beacon plus matching indicators on multiple hosts is a likely active compromise. |
| **Classification** | **True positive** |
| **Entities** | Domain (DNS), IP address. Hosts were identified through the hunting query. |

**What happened:** An analytics rule alerted when DNS activity matched a known Solorigate C2 domain. The match to a known indicator made this a true positive. 
A hunting query then found matching endpoint indicators on multiple hosts, not just the one that beaconed, so this is a likely multi-host compromise.

<img width="1345" height="719" alt="image" src="https://github.com/user-attachments/assets/02a77c0f-1eb5-475f-9e6e-4cf9c33d8117" />

**Investigation:**
  1. **Read the incident's evidence**, which listed a suspicious domain and an IP address.
<img width="1156" height="384" alt="image" src="https://github.com/user-attachments/assets/0983a354-584a-4359-88f5-99a3b1fd60b3" />

  2. **Ran the Solorigate Inventory hunting query** across a 180-day window. It searches endpoint telemetry 
  for a named-pipe indicator associated with the implant. It returned three hosts (one of the columns held too much information to show each host).
<img width="2126" height="990" alt="image" src="https://github.com/user-attachments/assets/a83a9ee9-1275-4f61-aff6-76aa570af664" />

  3. **Traced where the DNS data came from** (below).


<img width="2424" height="1110" alt="image" src="https://github.com/user-attachments/assets/9b0abb59-baae-48c8-befb-1f9e501a1827" />

<img width="1154" height="1123" alt="image" src="https://github.com/user-attachments/assets/b0dc7a18-2c03-462e-8fac-7304f29ada2e" />

**Recommended actions:**

1. **Escalate to incident response.** Multiple hosts with indicators plus a C2 beacon is beyond one analyst's containment.
2. **Isolate the affected hosts**, keeping them powered on (if possible) to preserve memory and logs.
3. **Block the C2 domain** at DNS, proxy, and firewall, and search for other hosts that queried it.
4. **Treat credentials used on those hosts as compromised**, especially service and privileged accounts, and reset them after containment.
5. **Check for lateral movement** in the sign-in, security event, and activity tables.
6. **Rebuild the hosts from known-good sources**, since the implant came inside trusted software.

### How the detection worked

- **Where the logs came from:** Microsoft Sentinel alerting to suspicious activity.
- **How they were ingested:** pre-recorded and loaded into a custom log table (`_CL`).
- **How ASIM made one rule possible:** ASIM maps each vendor's DNS fields into a common schema.
- **The analytics rule's role:** it matched DNS queries against known Solorigate C2 domains and turned raw logs into an incident.
- **How the hunt set the scope:** the alert pointed at the domain, but the inventory hunt searched endpoint information across the environment for the implant's indicator and found the other hosts.

---

## MITRE ATT&CK Mapping

| Incident | Technique | Why |
|---|---|---|
| 1 | [T1110.001 Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | Repeated failed attempts against an account |
| 1 | [T1078.00Valid Accounts: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) | A successful sign-in to a real account from the probing source |
| 2 | [T1195.002 Supply Chain Compromise: Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/) | The implant arrived inside trusted software |
| 2 | [T1071.00Application Layer Protocol: DNS](https://attack.mitre.org/techniques/T1071/004/) | The beacon was carried in DNS traffic |
| 2 | [T1568 Dynamic Resolution](https://attack.mitre.org/techniques/T1568/) | Public reporting describes generated subdomains for C2 |

## Threat Background (Incident 2)

Solorigate (also called SUNBURST) was a supply chain attack in which attackers compromised SolarWinds' software build process and distributed a trojanized, 
signed Orion update, giving them a foothold in the networks of organizations that installed it. For defenders, the implant waited before beaconing out over 
DNS and began inside trusted software, so network and host indicators matter as much as the original update. 
Sources: [Microsoft's Solorigate analysis](https://www.microsoft.com/en-us/security/blog/2020/12/18/analyzing-solorigate-the-compromised-dll-file-that-started-a-sophisticated-cyberattack-and-how-microsoft-defender-helps-protect/) and [MITRE's SolarWinds Compromise page](https://attack.mitre.org/campaigns/C0024/).

---

## Recommendations to Improve Detection and Response

1. **Incident automation:** Add an automation rule that assigns new incidents and tags them by type.
Both incidents sat Unassigned and Unclassified, which is the gap this would close. For confirmed compromises, a playbook that revokes the account's sessions (with analyst approval)
would speed up Incident 1's first response.
2. **Detection coverage:** Use Sentinel's MITRE ATT&CK coverage view to find techniques with no rule behind them.
   Neither incident had hosts or accounts attached as assets, so entity mapping would make incidents easier to scope.

---

## Conclusion

**I would prioritize the Solorigate incident first.** The sign-in probe is real, but it involves one account and no confirmed impact, so it needs quick credential 
action rather than a major response. Solorigate is a live C2 channel with matching indicators on multiple hosts, which points to an active compromise spreading through trusted software. 
