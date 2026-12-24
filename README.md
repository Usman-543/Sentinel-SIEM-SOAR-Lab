# Microsoft Sentinel SIEM + SOAR Lab (Azure)

> **Status: Completed.** 20 incidents triaged and closed, the Rule 2 detection gap fixed and retested. All Sentinel timestamps are UTC (PKT = UTC+5).

A small detection-and-response lab built for SOC analyst practice: Windows and Azure logs flow into Microsoft Sentinel, three custom analytics rules detect suspicious activity, a Logic App playbook enriches new incidents, and every incident was investigated with KQL.

## Architecture

```mermaid
flowchart LR
    VM["vm-win-lab<br/>Windows Server 2022"] -->|"Azure Monitor Agent<br/>DCR: dcr-win-security"| LA["law-sentinel-lab<br/>Log Analytics workspace"]
    SUB["Azure subscription activity"] -->|"diagnostic setting"| LA
    LA -->|"3 scheduled analytics rules"| INC["Sentinel incidents"]
    INC -->|"automation rule<br/>auto-triage-comment"| PB["Logic App<br/>pb-incident-enrich-notify"]
    PB -->|"comment"| INC
```

Full diagram: [SVG](architecture/Sentinel-SIEM-SOAR-architecture.svg) | [Mermaid source](architecture/Sentinel-SIEM-SOAR-architecture.mmd)

## Environment

| Item | Value |
|---|---|
| Subscription | Azure for Students (credit-limited) |
| Region | Central India |
| Resource group | `rg-sentinel-lab` |
| Workspace | `law-sentinel-lab` (Sentinel enabled) |
| VM | `vm-win-lab`, Windows Server 2022, Standard_B2als_v2 |
| Log collection | Azure Monitor Agent + `dcr-win-security` (Security Events) |
| Azure logs | Subscription diagnostic setting -> `AzureActivity` |
| Access control | NSG RDP rule limited to my current public IP (my IP rotates, so the rule needs updating) |
| Cost control | Budget alert; VM auto-shutdown scheduled for 23:00 PKT |

## Detections

| Rule | Severity | MITRE ATT&CK | Event source | Notes |
|---|---|---|---|---|
| LAB - Password spraying from single IP (4625) | Medium | Credential Access, T1110.003 | `SecurityEvent` 4625 | Every 5 min, 10 min lookback, incident grouping enabled. KQL: 5+ failed logons from one IP against 3+ usernames on one host per window. Current settings confirmed; rule edited 21 Nov 06:20 UTC, after incidents #1 and #2 |
| LAB - New local account added to Administrators (4720/4732) | High | Persistence, Privilege Escalation; T1136.001, T1098 | `SecurityEvent` 4720, 4732 | Matches Administrators by SID `S-1-5-32-544`. Every 5 min, 10 min lookback, alert per event, suppression off. **After the 22 Dec fix:** second Account entity mapped from `AddedUser` + `AddedSid`, Host from `Computer`, incident grouping enabled (5 h, all entities match, reopen closed incidents off). Grouping was disabled before the fix |
| LAB - Azure role assignment created | Medium | Persistence + one more tactic; T1098 / T1098.003 (Additional Cloud Roles) | `AzureActivity` | Triage comments record a 30-minute lookback and one alert per event (about 6 alerts per event). The query does not include the assigned role or target principal |

Microsoft's built-in **Advanced Multistage Attack Detection** (Fusion) rule is also enabled by default; it is not part of my work.

Queries and rule KQL: [`detections/`](detections/).

## Detection fix and retest (22 Dec 2026)

Rule 2 had two problems: one account change opened two incidents, and the alert did not name the new account as an entity.

| Change | Before | After |
|---|---|---|
| Entity mapping | Account (Name = `Actor`), Host (`Computer`) only. `AddedUser` was resolved in the query but never mapped | Added a second Account entity: Name = `AddedUser`, Sid = `AddedSid`. Original Account and Host mappings kept |
| Incident grouping | Disabled | Enabled: 5-hour time frame, group when all entities match, reopening closed incidents off |

| Measure | Before fix (`labadmin9`) | After fix (`labadmin10`) |
|---|---|---|
| Added to Administrators (about) | 22 Dec, 13:22 UTC | 22 Dec, 14:40:57 UTC |
| Alerts created | Two (times not captured) | Two: 14:49:05 and 14:54:07 UTC |
| Incidents created | Two separate incidents (#18 and #19) | One High incident (#20) holding both alerts |
| Added account shown in entities | No. Only `azureuser` and `vm-win-lab` | Yes. `labadmin10` with its SID ending `-1014` |

An earlier observation on 18 Dec also showed two alerts for one event (10:20:51 and 10:25:49 UTC), with entities showing only `azureuser` and `vm-win-lab`.

What the retest proves and what it does not:
- The new Account entity puts the created account into the alert; incident grouping puts both alerts into one incident.
- Two alerts per event still occur. With a 5-minute schedule and 10-minute lookback, every event sits in two overlapping windows, and one-alert-per-event emits one alert per run. Grouping keeps them in one incident; it does not remove the second alert.
- The rule's 10-minute lookback limits the search for the 4720 creation event, even though the query says `ago(1d)`. If the account was created earlier, `AddedUser` falls back to the SID.
- `labadmin9` and `labadmin10` were removed and the VM was deallocated after the tests.

The full test write-up is in the lab report (kept outside this repo until its figure placeholders are filled).

## SOAR

- Automation rule `auto-triage-comment` runs playbook `pb-incident-enrich-notify` (Logic App, Consumption) on new incidents.
- The playbook adds a comment with the title, severity, host and account entities.
- Run history for incidents #9-#15: 7 of 7 runs succeeded, each taking 3.5-4.9 seconds, starting about 4 seconds after incident creation.
- The comment format was improved during the lab (raw entity JSON first, then a readable summary). Early comments (#9-#11) contained raw entity JSON including the subscription ID; later comments show the readable summary.
- Before the fix the comment never named the added account, because it was not an entity. After the fix the account is an entity and appears in the comment.
- The exported playbook JSON is in [`playbooks/pb-incident-enrich-notify.json`](playbooks/pb-incident-enrich-notify.json). Subscription ID, tenant ID and principal ID are redacted.

## Results (measured)

| Metric | Value |
|---|---|
| Incidents total | 20 (Rule 1: 2, Rule 2: 16, Rule 3: 2) |
| Incident status | All 20 closed on 23 Dec 2026 between 18:44 and 18:50 PKT |
| Classification | 13 Benign Positive (9 High, 4 Medium), 7 False Positive (7 Low) |
| Rule 2 original wave | 11 incidents from 6 real events (5 duplicates, about 45%) |
| Rule 2 test incidents | 4 before the fix (#16-#19), 1 after the fix (#20) |
| Detection delay, first incident per event (Rule 2, original wave) | 5.6 to 11.7 min, average about 8.8 min. Structural range with no ingestion lag: 5-10 min |
| Ingestion delay | Security events: 0.5-0.9 min on 20-21 Nov, up to 10.5 min on 23 Nov (created shortly after a VM start). Heartbeat delay spiked 2.2-16 min in the hour of each VM start I verified |
| Playbook | 7/7 successful runs |

Triage outcome:

| Classification | Reason | Severity | Incidents |
|---|---|---|---|
| Benign Positive | Suspicious but expected (authorized lab tests) | High | 9 |
| Benign Positive | Suspicious but expected (authorized lab tests) | Medium | 4 |
| False Positive | Incorrect alert logic (duplicate incidents) | Low | 7 |

The seven duplicates, incidents #4, #6, #11, #13, #15, #17 and #19, were downgraded to Low during triage and closed as False Positive with reason Incorrect alert logic. Before the fix they were opened at High severity by Rule 2.

Evidence: closed queue [`screenshots/129-incidents-closed.png`](screenshots/129-incidents-closed.png), classification proof [`screenshots/130-incident-classification-proof.png`](screenshots/130-incident-classification-proof.png), full list of classification comments [`screenshots/133-incident-classification-comments.png`](screenshots/133-incident-classification-comments.png). The screenshot index is in [`screenshots/README.md`](screenshots/README.md).

## Key findings

**Confirmed from the portal and logs**
1. Before the fix, Rule 2 had **incident grouping disabled**, while Rule 1 had it enabled. Re-detections of the same event became separate incidents.
2. Before the fix, Rule 2 mapped only the actor and host as entities, so the **newly created account was not an entity** and the playbook comment never named it. The 4732 event carries only a SID, so the rule joins it to the 4720 event and resolves the name into an `AddedUser` column (within the rule's 10-minute lookback), but that column was not mapped.
3. Accounts must be tracked by **RID, not name**: `labadmin4` existed twice (RID 1004 and RID 1006).
4. Two accounts (RID 1004 and 1007) were deleted before their incidents were created, so analysts can lose live evidence to detection delay.
5. **Ingestion lags after every VM start.** Heartbeat delay spiked (2.2-16 min) in the hour of each VM start I could verify in `AzureActivity`. On 23 Nov, heartbeats from 09:33-09:40 arrived together at about 09:41:55 and security events from 09:35-09:38 at about 09:46:30 (VM started 09:31).
6. **A VM start failed with `AllocationFailed`** (insufficient regional capacity for `Standard_B2als_v2` in Central India, 11 Dec). A retry about an hour later succeeded. Deallocating releases the host, so every start needs fresh capacity.
7. **Why Rule 2 produced duplicates.** Sentinel runs scheduled rules on a built-in 5-minute delay, so with "every 5 min, look back 10 min" each run examines events generated 15 to 5 minutes earlier and every event sits in two consecutive windows. With "alert per event" and incident grouping off, the second run opens a second incident. The model reproduces all 11 incident creation times (for example #3 at 19:32:55 and #4 at 19:37:55 for one event). #9 has no duplicate because its event reached the workspace after the first eligible run.
8. **The detection delay has a built-in 5-10 minute range** before any ingestion lag (observed 5.6-11.7 min).
9. **Rule 2 was saved once, on 21 Nov 19:22:40 UTC** (matches its Last modified), so the 20 Nov `labadmin` events predate the rule and raised no incident, and the settings shown before the fix applied to all 11 original incidents.
10. **Rule 1 incidents #1/#2:** the incident's first-activity time is the start of the query window (05:43:28), not the first failed logon (05:51:50), so the delay from the first event to #1 is 6.8 min, not 15.1. The rule was edited at 06:20:24 UTC, after both incidents were created (05:58:36 and 06:03:38), so today's grouping setting may not be what produced them.
11. **The playbook comment format changed during the lab.** Early comments (#9-#11, about 14:48-14:53 PKT) contained raw entity JSON including the subscription ID. A later comment (#15, 15:32 PKT) was a readable summary.
12. **Incident #8 merged three events** (18 alerts) while #7 produced 3 alerts for one event, because Rule 3 uses a 30-minute lookback with one alert per event and grouping on the Account entity (`azureuser`).

**Hypotheses (not yet proven)**
- The agent buffers data while the VM is off: a heartbeat from before the 20 Nov shutdown (592.8 min delay) arrived at roughly the next start. The reason for the post-boot stall itself is unknown.

## Investigation

See [`incident-reports/`](incident-reports/). One full report is included: [INC-10 - new local account added to Administrators](incident-reports/INC-10-labadmin4-local-admin.md). It covers the two `labadmin4` accounts (RID 1004 and 1006), the detection gap, the 16 Dec containment and the 22 Dec fix and retest.

## Troubleshooting log

| Problem | Evidence | Resolution |
|---|---|---|
| RDP blocked after my IP changed | NSG source = old IP | Update the NSG source to the current public IP |
| VM start failed, VM entered Failed state (portal: "Error: error") | Activity log: `ResourceOperationFailure` wrapping `AllocationFailed` (`queries/07`), screenshots 58 and 79 | Azure capacity condition. Retried about 1 h later and it succeeded. If repeated: retry later, or change size (cost impact) |
| Portal and Cloud Shell "Network Error"; a stop request never appeared in the Activity log | Request absent from `AzureActivity` | Separate from the capacity failure. Cause not identified (client side suspected); cleared on retry |
| Duplicate incidents from Rule 2 | `queries/04`, rule settings | Fixed 22 Dec: second Account entity mapped from `AddedUser`/`AddedSid` and incident grouping enabled (5 h, all entities match). Retest #20 held two alerts in one incident and named `labadmin10` |
| Alert and playbook comment did not name the new account | Incident #10 entities, playbook comment | Fixed with the second Account entity; retest #20 shows `labadmin10` with its SID |
| Slow ingestion after VM starts | `queries/05`, `queries/08`, screenshots 74, 75, 78, 80 | Allow about 20 min after a start before generating test events |

## Cost control and cleanup

- Budget alert plus daily VM auto-shutdown. Deallocate the VM when not in use.
- Before deleting `rg-sentinel-lab`: export evidence (CSV from Logs, rule JSON, playbook JSON, screenshots), because deleting the resource group deletes all logs and incidents.
- Teardown order: delete the subscription-level diagnostic setting first (subscription -> Monitor -> Activity log -> Export Activity logs). It lives on the subscription, not in the resource group, so deleting `rg-sentinel-lab` would leave it pointing at a workspace that no longer exists. Then delete `rg-test-roles` and `rg-sentinel-lab`. Check remaining resource groups and recheck the budget the next day, because charges can appear 24 to 48 hours late.

## Limitations

- Single VM and a self-generated "attacker" (the same admin account), so this shows detection engineering and triage, not real adversary behaviour.
- Small sample (20 incidents across two detection waves), so the latency numbers are indicative only.
- Rule 3 rule settings were not captured in full: the 30-minute lookback and alert behaviour come from incident comments and alert counts, not a settings screenshot.
- Rule 2 still emits two alerts per event by design. Incident grouping puts them in one incident; it does not reduce the alert count.
- Entra ID sign-in logs were not part of this lab.

## Resume bullets

- Built an end-to-end Microsoft Sentinel SIEM + SOAR lab on Azure: Windows Security Events (AMA/DCR) and Azure Activity ingestion, with 3 custom scheduled analytics rules mapped to MITRE ATT&CK (T1110.003, T1136.001, T1098, T1098.003).
- Automated first-line triage with a Logic App playbook and automation rule (7/7 runs successful, 3.5-4.9 s each), adding severity and entities to each incident.
- Triaged and closed 20 incidents: 13 Benign Positive and 7 False Positive. Traced Rule 2 duplicates to the 5-minute schedule plus 10-minute lookback overlap and downgraded the 7 duplicates to Low.
- Fixed Rule 2 by mapping the added account (`AddedUser`/`AddedSid`) as a second Account entity and enabling incident grouping; retest produced one High incident with two alerts and the new account named with its SID.
- Measured detection delay (about 8.8 min average) and separated ingestion lag from rule scheduling; built a window model that reproduces all 11 original Rule 2 incident creation times.
- Reconstructed account create, elevate and delete timelines using RIDs to tell apart reused usernames.

## Interview talking points

1. **Log health first:** an empty alert queue can mean no attacks or no data. I validated the pipeline with my own RDP login (4624, LogonType 10).
2. **SID not name:** the rule matches `S-1-5-32-544`, which is the same on every Windows host, unlike the group name.
3. **Duplicate incidents:** the built-in 5-minute run delay plus a 10-minute lookback puts every event in two runs. Grouping off turns that into two incidents. Grouping on actor and host alone would hide a second malicious account unless the new account is also an entity.
4. **Detection delay has parts:** collection, ingestion, the built-in 5-minute run delay and the 5-minute schedule. The built-in delay and minimum frequency are fixed for scheduled rules, so the structural range is 5-10 minutes. Near-real-time rules are an alternative I did not test.
5. **Short-lived accounts:** two accounts were deleted before their incidents existed, so evidence capture matters.
6. **Cost and exposure:** NSG limited to my IP, auto-shutdown, budget alert.
7. **AllocationFailed is not a misconfiguration:** it is a regional capacity condition, and deallocated VMs can fail to restart. I read the real error from the Activity log instead of trusting the portal's generic message.

## Repository layout

```
architecture/       data-flow diagram and component notes
detections/         analytics rule KQL
playbooks/          Logic App JSON (sanitised) and notes
attack-simulation/  what I ran to trigger each rule
incident-reports/   investigation write-up and template
queries/            hunting and validation KQL used in this README
evidence/           placeholder for sanitised CSV exports
screenshots/        numbered screenshots and index (redacted copies)
```
