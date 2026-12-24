# INC-10: New local account added to Administrators

Severity: High. Created: 23 Nov 2026, 09:47 UTC. Host: vm-win-lab. Actor: azureuser.

Finding: The VM's Security log shows azureuser creating labadmin4 and adding it to Administrators twice, at 09:36:14 (SID ending -1004) and 09:38:02 (SID ending -1006). The incident relates to this activity, but the available evidence does not show which addition raised it.

Containment: The first account was deleted at 09:37:42. The second was removed on 16 Dec.

Classification: Benign Positive, authorized lab test.

Limitation: The alert did not map the added account as an entity, and the raw Sentinel events for that time were not available. Event times come from the VM's local log, with the VM clock assumed to be UTC.

---

*The text above the line is the author's incident summary, unchanged. The sections below add detail from the lab. Times are UTC unless stated. Incident list screenshots show PKT (UTC+5).*

## Detection

| Item | Value |
|---|---|
| Rule | LAB - New local account added to Administrators (4720/4732) |
| Type and severity | Scheduled, High |
| Schedule | Every 5 minutes, 10-minute lookback, alert when results > 0, one alert per event |
| MITRE ATT&CK | T1136.001 (Persistence), T1098 (Persistence and Privilege Escalation) |
| Entities mapped at the time | Account (Name from Actor) and Host (HostName from Computer). The added account was not mapped. |

## Incident status

- Incident #10 was created at 09:47 UTC on 23 Nov 2026.
- Incident #9 was created in the same minute. Incident #11 was created at 09:52 UTC. All three are closed.
- Incident #10 stayed New and Unassigned until the triage on 23 Dec 2026.
- Closed on 23 Dec 2026 as Benign Positive, reason Suspicious but expected (confirmed by a `SecurityIncident` summary of all 20 incidents).

## Scope check

A search of 45 days of `SecurityEvent` found no successful logon (4624), failed logon (4625), explicit-credential logon (4648) or privileged-session (4672) event for any `labadmin*` account. Collection of 4624, 4648 and 4672 events was confirmed over the last 7 days (218, 12 and 208 events). This is no evidence of use, not proof that the accounts were never used.

## Response (16 Dec 2026)

Times are from the VM's Security log. The VM clock matched UTC: an older event at 10:21:38 on 23 Nov appears at the same time in the VM log and in Sentinel.

| Time | Action | Event |
|---|---|---|
| 06:00:32 | labadmin4 and labadmin7 disabled | 4725 (two events) |
| 06:00:37 | Both removed from Administrators | 4733 (two events) |
| 06:00:51 | Both deleted | 4726 (two events), plus two more 4733 events |

The whole sequence took 19 seconds. The local Administrators group then listed only azureuser.

## Detection gap and fix

The alert entities showed only azureuser and vm-win-lab, so neither the incident nor the playbook comment named the added account. On 22 Dec 2026 a second Account entity was added (Name from AddedUser, Sid from AddedSid) and incident grouping was turned on (5 hours, all entities match). A retest with a new test account produced one incident (#20) whose entities included the account and its SID.

## Recommendations

1. Keep the account entity mapping and the incident grouping from the 22 Dec fix.
2. Assign an owner and a target time for new incidents. This incident stayed New and Unassigned for 30 days.
3. Track accounts by SID or RID, not by name. The name labadmin4 was used by two different accounts on 23 Nov.

## Evidence

| What | File |
|---|---|
| Incident overview before triage | `82-incident-10-overview.png` |
| Incident activity log and playbook comment | `83-incident-10-activity-log.png` |
| Account events by RID | `66-account-rid-timeline.png` |
| Account events | `62-account-lifecycle-events.png` |
| Incidents #9 to #15 | `67-incidents-9-15-status.png` |
| No activity by any labadmin* account | `89-no-labadmin-logon-activity.png` |
| Accounts before containment | `64-vm-accounts-before-cleanup.png` |
| Containment events in the VM log | `91-containment-events-local-eventlog.png` |
| Accounts after containment | `65-vm-accounts-after-cleanup.png` |
| Final classification of all 20 incidents | `130-incident-classification-proof.png` |
