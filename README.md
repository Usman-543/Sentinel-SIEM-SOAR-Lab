# Microsoft Sentinel SIEM + SOAR Lab (Azure)

> **Status: DRAFT.** Anything marked **TODO** or **TBD** is not yet verified. All Sentinel timestamps are UTC (PKT = UTC+5).

A small detection-and-response lab built for SOC analyst practice: Windows and Azure logs flow into Microsoft Sentinel, three custom analytics rules detect suspicious activity, a Logic App playbook enriches new incidents, and every incident was investigated with KQL.

## Architecture

```
vm-win-lab (Windows Server 2022)
   --Azure Monitor Agent + dcr-win-security-->  law-sentinel-lab (Log Analytics + Microsoft Sentinel)
Azure subscription activity
   --diagnostic setting-->                       law-sentinel-lab
law-sentinel-lab --scheduled analytics rules--> Incidents
Incidents --automation rule auto-triage-comment--> Logic App pb-incident-enrich-notify --> comment on incident
```

TODO: replace with a diagram image in `architecture/`.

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
| Cost control | Budget alert, VM auto-shutdown 23:00 PKT (TODO: confirm saved) |

## Detections

| Rule | Severity | MITRE ATT&CK | Event source | Notes |
|---|---|---|---|---|
| LAB - Password spraying from single IP (4625) | Medium | Credential Access, T1110.003 | `SecurityEvent` 4625 | Runs every 5 min, 10 min lookback, alert grouping enabled (current settings; rule was edited 21 Nov 06:20 UTC, after #1 and #2) |
| LAB - New local account added to Administrators (4720/4732) | High | Persistence + 1 more, T1136.001 + 1 more (TODO) | `SecurityEvent` 4720, 4732 | Matches Administrators by SID `S-1-5-32-544`; every 5 min, 10 min lookback, alert per event, suppression off, incident grouping disabled (see findings) |
| LAB - Azure role assignment created | Medium | Persistence, T1098.003 | `AzureActivity` | TODO: schedule and entity mapping |

Microsoft's built-in **Advanced Multistage Attack Detection** (Fusion) rule is also enabled by default; it is not part of my work.

Queries: [`detections/`](detections/) (the three files are PARTIAL until the full KQL is pasted from the portal).

## SOAR

- Automation rule `auto-triage-comment` runs playbook `pb-incident-enrich-notify` (Logic App, Consumption) on new incidents.
- The playbook adds a comment with the title, severity and entities.
- Run history for incidents #9-#15: 7 of 7 runs succeeded, each taking 3.5-4.9 seconds, starting about 4 seconds after incident creation.
- The comment format was improved during the lab (raw entity JSON first, then a readable summary). The new account still does not appear, because it is not an entity.

## Results (measured)

| Metric | Value |
|---|---|
| Incidents total | 15 (Rule 1: 2, Rule 2: 11, Rule 3: 2) |
| Rule 2 incidents vs real events | 11 incidents from 6 events (5 duplicates, about 45%) |
| Detection delay, first incident per event (Rule 2) | 5.6 to 11.7 min, average about 8.8 min. Structural range with no ingestion lag: 5-10 min |
| Ingestion delay | Security events: 0.5-0.9 min on 20-21 Nov, up to 10.5 min on 23 Nov (created shortly after a VM start). Heartbeat delay spiked 2.2-16 min in the hour of each VM start I verified |
| Playbook | 7/7 successful runs |

## Key findings

**Confirmed from the portal and logs**
1. Rule 2 has **alert grouping disabled**, while Rule 1 has it enabled. Re-detections of the same event became separate incidents.
2. Rule 2 maps only the actor and host as entities, so the **newly created account was not an entity** and the playbook comment never named it. The 4732 event carries only a SID, so the rule joins it to the 4720 event and resolves the name into an `AddedUser` column (falling back to the SID if the creation event is older than 1 day), but that column is never mapped.
3. Accounts must be tracked by **RID, not name**: `labadmin4` existed twice (RID 1004 and RID 1006).
4. Two accounts (RID 1004 and 1007) were deleted before their incidents were created, so analysts can lose live evidence to detection delay.
5. **Ingestion lags after every VM start.** Heartbeat delay spiked (2.2-16 min) in the hour of each VM start I could verify in `AzureActivity`. On 23 Nov, heartbeats from 09:33-09:40 arrived together at about 09:41:55 and security events from 09:35-09:38 at about 09:46:30 (VM started 09:31).
6. **A VM start failed with `AllocationFailed`** (insufficient regional capacity for `Standard_B2als_v2` in Central India, 11 Dec). A retry about an hour later succeeded. Deallocating releases the host, so every start needs fresh capacity.
7. **Why Rule 2 produced duplicates.** Sentinel runs scheduled rules on a built-in 5-minute delay, so with "every 5 min, look back 10 min" each run examines events generated 15 to 5 minutes earlier and every event sits in two consecutive windows. With "alert per event" and incident grouping off, the second run opens a second incident. The model reproduces all 11 incident creation times (for example #3 at 19:32:55 and #4 at 19:37:55 for one event). #9 has no duplicate because its event reached the workspace after the first eligible run.
8. **The detection delay has a built-in 5-10 minute range** before any ingestion lag (observed 5.6-11.7 min).
9. **Rule 2 was saved once, on 21 Nov 19:22:40 UTC** (matches its Last modified), so the 20 Nov `labadmin` events predate the rule and raised no incident, and the settings shown here applied to all 11 incidents.
10. **Rule 1 incidents #1/#2:** the incident's first-activity time is the start of the query window (05:43:28), not the first failed logon (05:51:50), so the delay from the first event to #1 is 6.8 min, not 15.1. The rule was edited at 06:20:24 UTC, after both incidents were created (05:58:36 and 06:03:38), so today's grouping setting may not be what produced them.
11. **The playbook comment format changed during the lab.** Early comments (#9-#11, about 14:48-14:53 PKT) contained raw entity JSON including the subscription ID. A later comment (#15, 15:32 PKT) was a readable summary.

**Hypotheses (not yet proven)**
- The agent buffers data while the VM is off: a heartbeat from before the 20 Nov shutdown (592.8 min delay) arrived at roughly the next start. The reason for the post-boot stall itself is unknown.

## Fix and retest

Plan (not yet applied): add `AddedSid = MemberSid` to the query output, map a second Account entity (Name from `AddedUser`, Sid from `AddedSid`), enable incident grouping on matching entities, keep the 5/10 schedule, then create one test account and confirm exactly one incident that names it. Mapping the SID keeps a re-created account name (different RID) as a separate incident. Add before/after screenshots.

## Investigation

See [`incident-reports/`](incident-reports/). TODO: one full report (summary, timeline, evidence, analysis, response, recommendations).

## Troubleshooting log

| Problem | Evidence | Resolution |
|---|---|---|
| `SecurityEvent` showed 0 events | TODO | Resolved, TODO: document the cause |
| RDP blocked after my IP changed | NSG source = old IP | Update the NSG source to the current public IP |
| VM start failed, VM entered Failed state (portal: "Error: error") | Activity log: `ResourceOperationFailure` wrapping `AllocationFailed` (`queries/07`), screenshots 58 and 79 | Azure capacity condition. Retried about 1 h later and it succeeded. If repeated: retry later, or change size (cost impact) |
| Portal and Cloud Shell "Network Error"; a stop request never appeared in the Activity log | Request absent from `AzureActivity` | Separate from the capacity failure. Cause not identified (client side suspected); cleared on retry |
| Auto-shutdown found *Not enabled* | VM Overview | TODO: confirm it is now enabled at 23:00 |
| Duplicate incidents from Rule 2 | `queries/04`, rule settings | Fix pending, see above |
| Slow ingestion after VM starts | `queries/05`, `queries/08`, screenshots 74, 75, 78, 80 | Allow about 20 min after a start before generating test events |

## Cost control and cleanup

- Budget alert plus daily VM auto-shutdown. Deallocate the VM when not in use.
- Before deleting `rg-sentinel-lab`: export evidence (CSV from Logs, rule JSON, playbook JSON, screenshots), because deleting the resource group deletes all logs and incidents.

## Limitations

- Single VM and a self-generated "attacker" (the same admin account), so this shows detection engineering and triage, not real adversary behaviour.
- Small sample (15 incidents), so the latency numbers are indicative only.
- Entra ID sign-in logs: TODO (skipped or added, with the reason).

## Resume bullets (DRAFT, update after the fix is retested)

- Built an end-to-end Microsoft Sentinel SIEM + SOAR lab on Azure: Windows Security Events (AMA/DCR) and Azure Activity ingestion, with 3 custom scheduled analytics rules mapped to MITRE ATT&CK (T1110.003, T1136.001, T1098.003).
- Automated first-line triage with a Logic App playbook and automation rule (7/7 runs successful, 3.5-4.9 s each), adding severity and entities to each incident.
- Investigated 15 incidents, traced 11 Rule 2 incidents to 6 real events, and found alert grouping disabled and the new account unmapped as an entity; measured detection delay (about 8.8 min average) and separated ingestion lag from rule scheduling; the window model I derived reproduces all 11 incident creation times.
- Reconstructed account create, elevate and delete timelines using RIDs to tell apart reused usernames.

## Interview talking points (DRAFT)

1. **Log health first:** an empty alert queue can mean no attacks or no data. I validated the pipeline with my own RDP login (4624, LogonType 10).
2. **SID not name:** the rule matches `S-1-5-32-544`, which is the same on every Windows host, unlike the group name.
3. **Duplicate incidents:** the built-in 5-minute run delay plus a 10-minute lookback puts every event in two runs. Grouping off turns that into two incidents. Grouping on actor and host alone would hide a second malicious account unless the new account is also an entity.
4. **Detection delay has parts:** collection, ingestion, the built-in 5-minute run delay and the 5-minute schedule. The built-in delay and minimum frequency are fixed for scheduled rules, so the structural range is 5-10 minutes. Near-real-time rules are an alternative I did not test.
5. **Short-lived accounts:** two accounts were deleted before their incidents existed, so evidence capture matters.
6. **Cost and exposure:** NSG limited to my IP, auto-shutdown, budget alert.
7. **AllocationFailed is not a misconfiguration:** it is a regional capacity condition, and deallocated VMs can fail to restart. I read the real error from the Activity log instead of trusting the portal's generic message.

## Repository layout

```
architecture/       diagram
detections/         analytics rule KQL (+ exported rule JSON)
playbooks/          Logic App JSON (sanitised)
attack-simulation/  what I ran to trigger each rule
incident-reports/   investigation write-up
queries/            hunting and validation KQL used in this README
evidence/           CSV exports from Logs (sanitised)
screenshots/        numbered screenshots + index
```

## Before you push

Run from the repo root and fix anything it prints (subscription IDs, school email, public IPs):

```bash
grep -rEn "[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}|@students|[0-9]{1,3}(\.[0-9]{1,3}){3}" . --exclude-dir=.git
```

Keep unredacted originals in `screenshots/_unblurred/` (git-ignored).
