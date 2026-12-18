# Find the Anomaly

> **Type:** SOC ticket (log hunt, then detection audit)
> 
> **Access:** Reader, Log Analytics Reader on the lab workspace (read-only)
> 
> **Skills:** Log Analytics, KQL (search, filter, group, count, sort), Entra sign-in error codes, AzureActivity, diagnostic settings, alert rule review, Workbooks

---

## The Ticket

Ticket SOC-1058 arrived with almost no context: an account is misbehaving somewhere in a Log Analytics workspace holding a week of sign-in, audit, and resource activity data. 
I didn't know the schema, the table names, or the account..

---

## The Hunt

### Orienting in an unknown workspace

With no table names to start from, I ran a global `search` on the ticket number with no table specified, doing so scans every column of every table. 
I had to widen the time range to cover the dates of the data, or it returned nothing. Two results came back, one of which was `LabShiftHandoff_CL` 
that I might not have thought to open..

<img width="1597" height="870" alt="image" src="https://github.com/user-attachments/assets/7aff6378-908a-4330-8adf-b0c36a1e79d8" />


### Narrowing to one account

I moved to the sign-in table (`LabSigninLogs_CL`) and followed the funnel: **filter** to failed sign-ins, **group** by user, **count**, **sort** descending. 
This is the group-and-count pattern behind most detection rules.

```kql
LabSigninLogs_CL
| where TimeGenerated > ago(730d)
| where ResultType_d != 0
| summarize FailedSignins = count() by UserPrincipalName_s
| sort by FailedSignins desc
| take 10
```
<img width="1290" height="986" alt="image" src="https://github.com/user-attachments/assets/89bf0e04-fc99-46f8-bb43-1b78a017e083" />

One account floated to the top with about **60 failures, against about 20 for the next account**. 
Then I pulled that single account's timeline in time order (time, result code, source IP, app) and saw the signature of a brute-force attack:

- _Lots of failures in a single hour.. nearly all with the same error code_
- _from a non-corporate/external source IP_
- _followed by one successful sign-in from the same source_
  
<img width="1554" height="1175" alt="image" src="https://github.com/user-attachments/assets/0599caed-96a5-4f76-b982-cdf04157852a" />

---

## The Gap
`
 (The Hunt answers what the account did. The Gap explains why nobody was paged. Both findings are detection failures.) `

### Gap 1: Logging was turned off on the storage account

Before asking what the account touched, I checked whether the data existed at all. Unfortunately, the **Diagnostic settings** blade on the storage account was 'disabled'. 
Deleting a diagnostic setting is a control-plane operation, so it left a trail I can follow in `AzureActivity`, even though the storage logs themselves are gone:

```kql
AzureActivity
| where TimeGenerated > ago(730d)
| where OperationNameValue endswith "DIAGNOSTICSETTINGS/DELETE"
```
<img width="1607" height="1117" alt="image" src="https://github.com/user-attachments/assets/431b0251-0b6a-400d-a4e6-d838bb088c98" />

The delete happened **about 16 hours after** the suspicious successful sign-in. It was performed by a **different account from a different source IP**. 

Disabling logging is a recognized defense-evasion technique ([MITRE ATT&CK T1685.002, Disable or Modify Cloud Log](https://attack.mitre.org/techniques/T1685/002/)), not necessarily a mistake.

**Impact (per this scenario):** with that setting gone, the security team loses storage read, write, and delete logs. That means no visibility into:

- who is downloading blobs, which files, and how much data leaves
- who is uploading or deleting files
- the source IPs touching the data
- whether access used a leaked SAS token or stolen Entra credentials

An attacker could then take the contents of a container in the dark.

<img width="1323" height="611" alt="image" src="https://github.com/user-attachments/assets/2f4e7444-ce31-4c51-973a-a275afecefa7" />

### Gap 2: The alert rule was tuned too high to 'fire'

The sign-in data was being collected but the alert rule `alert-failed-signins` never fired. 
Reading its KQL, it counts failed sign-ins **per user** and only returns an account when its failure count reaches a fixed number of failed attempts. 
The threshold was set too high; so this pattern could never trigger it.

` (The data existed but the detection didn't work, and that gap between them is the finding.) `

<img width="2512" height="851" alt="image" src="https://github.com/user-attachments/assets/8979da91-a415-43be-ad79-5e1494c136e5" />

### The backup: a Workbook

Alerts with badly tuned thresholds fail silently, but the data is still logged. I opened the **Sign-Ins Anomaly** workbook, which charts authentication results over time. 
The brute-force spike towers over normal traffic, so an analyst looking at the dashboard would have seen what the rule missed.

<img width="2496" height="987" alt="image" src="https://github.com/user-attachments/assets/ffc8aa1d-eab2-471d-8f55-2bab631222e3" />

---

## What I Would Do

1. **Re-enable the diagnostic setting**
2. **Enforce it with Azure Policy**
4. **Retune the sign-in alert.** Lower the per-user threshold.
