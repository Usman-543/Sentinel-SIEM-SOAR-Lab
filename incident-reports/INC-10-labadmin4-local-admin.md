# Incident report: new local administrator `labadmin4` (Sentinel incident #10)

> **Status: DRAFT.** Items marked **PENDING** still need evidence. Times are UTC (PKT = UTC+5).

| Field | Value |
|---|---|
| Incident | #10, rule `LAB - New local account added to Administrators (4720/4732)` |
| State when reviewed | High, New, Unassigned, 1 alert, 1 event |
| Asset | `vm-win-lab` (Windows Server 2022) |
| Actor | `azureuser` (the lab owner's local admin account) |
| Subject account | `labadmin4`, **RID 1006** |
| Planned classification | **Benign Positive: suspicious but expected** (authorized lab test). Not yet closed in Sentinel. |
| MITRE ATT&CK | Persistence + Privilege Escalation. T1136.001 (Create Account: Local Account) + **PENDING** second technique |

## 1. Summary

The rule detected a local account being added to the Administrators group on `vm-win-lab`. The account was created and elevated by the lab owner as a simulation. No logon, failed-logon, explicit-credential or privileged-session event was recorded for any `labadmin*` account, so there is no evidence the account was used. The detection worked, but it fired late (9.9 min), produced a duplicate (#11), and did not name the new account as an entity. The account stayed enabled and privileged until it was contained on 16 Dec.

## 2. Timeline (UTC)

| Time | Event | Source |
|---|---|---|
| 21 Nov 19:22:40 | Rule 2 saved (the only write recorded for it; matches its "Last modified") | `AzureActivity` |
| 23 Nov 09:35:58 | `labadmin4` created, RID **1004** (4720) | `SecurityEvent` |
| 09:36:14 | RID 1004 added to Administrators (4732). This is incident **#9** | `SecurityEvent` |
| 09:37:42 | RID 1004 deleted (4726) | `SecurityEvent` |
| 09:37:56 | `labadmin4` created again, RID **1006** (4720) | `SecurityEvent` |
| 09:38:02 | RID 1006 added to Administrators (4732). **The event behind #10** | `SecurityEvent` |
| about 09:46:40 | Event reaches the workspace (8.6 min ingestion delay) | `ingestion_time()` |
| 09:47:55 | Incident #10 created (the same rule run also created #9) | `SecurityIncident` |
| about 09:48 | Playbook comment added (portal shows minutes only) | Incident activity log |
| 09:52:58 | Incident #11 created: duplicate alert for the same event | `SecurityIncident` |
| 12 Dec | `labadmin4` still enabled and in Administrators | VM PowerShell |
| 16 Dec 06:00:32 | `labadmin4` and `labadmin7` disabled (4725) | VM Security log |
| 06:00:37 | Both removed from Administrators (4733) | VM Security log |
| 06:00:51 | Both deleted (4726); two further 4733 events, most likely removal from Users | VM Security log |

## 3. Evidence

| What | Screenshot / query |
|---|---|
| Incident before triage: High, New, Unassigned, two entities only | `82-incident-10-overview.png` |
| Activity log and playbook comment | `83-incident-10-activity-log.png` |
| Account lifecycle by RID (create, elevate, delete) | `66-account-rid-timeline.png`, `queries/03` |
| Two accounts with the same name, different RIDs | `62-account-lifecycle-events.png` |
| No use of any `labadmin*` account (45 days) | `89-no-labadmin-logon-activity.png` |
| Event collection verified (4624, 4648, 4672) | `evidence/90-event-id-coverage.png` |
| Accounts before containment | `64-vm-accounts-before-cleanup.png` |
| Accounts after containment and deletion | `65-vm-accounts-after-cleanup.png` |
| Containment events in the VM Security log | `91-containment-events-local-eventlog.png` |
| Containment events in Sentinel | **PENDING** (`queries/11`) |

## 4. Analysis

**Why benign.** The actor is the lab owner's own account, the host is the lab VM, and the activity matches the simulation I ran. A search of 45 days for logons (4624), failed logons (4625), explicit credentials (4648) and privileged sessions (4672) by any `labadmin*` account returned nothing. Collection of 4624, 4648 and 4672 was verified over the last 7 days, so the empty result is meaningful. This is "no evidence of use", not proof.

**Why it matters in production.** A new local administrator created and elevated within seconds is a standard persistence step (T1136.001). In a real environment I would treat it as a true positive until the actor and a change record were confirmed.

**Detection quality.**
- *Delay:* 9.9 min from event to incident: 8.6 min ingestion lag, about 1.3 min waiting for the next rule run. Even without ingestion lag the structure imposes 5-10 min (see section 7).
- *Duplicate:* #11 was created 5 min after #10 for the same event, because the rule's lookback overlaps its schedule and incident grouping is disabled.
- *Entities:* the incident lists only `vm-win-lab` and `azureuser`. The new account is not mapped, so neither the incident nor the playbook comment names `labadmin4`.

**Exposure window.** RID 1006 stayed an enabled administrator from 23 Nov 09:38:02 until 16 Dec 06:00:37, about 23 days. That is a lab artifact (the queue was not triaged), not a response-time claim.

## 5. Response

1. **Contain:** disabled both accounts, then removed them from Administrators.
2. **Verify:** `Get-LocalGroupMember Administrators` listed only `azureuser`.
3. **Eradicate:** deleted both accounts. Final `Get-LocalUser` listed only built-in accounts and `azureuser`.
4. **Time:** 19 seconds from first action to deletion (06:00:32 to 06:00:51). Windows logged every step locally.
5. **Evidence order:** logs and screenshots were collected before deletion.

## 6. Related incidents

| Incident | Relation |
|---|---|
| #9 | Different account (RID 1004, same name), created by the same rule run. Deleted before the incident existed. |
| #11 | Duplicate of #10 (same event, next rule run) |

## 7. Why this duplicate happened

Microsoft Sentinel runs scheduled rules on a built-in five-minute delay. With "run every 5 minutes, look back 10 minutes", each run examines events generated between 15 and 5 minutes before it started, so every event falls inside two consecutive windows. The rule triggers an alert per event and incident grouping is disabled, so the second run opens a second incident. All 11 Rule 2 incident creation times fit this model.

## 8. Recommendations

1. **Map the new account as an Account entity** (`AddedUser`, plus its SID) so incidents and the playbook comment name it. The rule already resolves the name; it is just not mapped.
2. **Enable incident grouping on matching entities.** Re-detections of the same account merge, and a different new account still opens its own incident. Caveat: a reused account name within the grouping window would merge into the earlier incident.
3. **Alternative to test:** filter on `ingestion_time()` as in Microsoft's ingestion-delay guidance, instead of relying on grouping.
4. **Retest** with one new test account and confirm exactly one incident.
5. **Triage queue:** assign an owner and a target time. These incidents sat unassigned for 23 days.
6. **Track accounts by RID**, not by name.

## 9. Open items

- Second MITRE technique (hover the info icon in Analytics).
- Sentinel confirmation of the containment events.
- Close the incident with the classification and a comment linking this report.
- Apply and retest the rule fix.
