# Screenshot index

This folder holds the retained evidence captures as redacted PNG copies. Unmodified originals stay outside the repository in a private pictures folder; only the copies below are committed.

Redactions applied to the committed copies: account email and tenant name (top bar or left rail), browser tab title / public IP, and the Owner column (student ID). Clean captures are unchanged.

| File | What it shows | Redaction |
|---|---|---|
| `65-vm-accounts-after-cleanup.png` | On `vm-win-lab` after containment: only `azureuser` among the lab accounts remains enabled; `labadmin4` and `labadmin7` are gone from Administrators | Browser tab title with partial public IP blacked out |
| `81-incident-queue-before-triage.png` | Incident queue before triage: 20 open, 20 new, 0 active, all New and Unassigned | None |
| `91-containment-events-local-eventlog.png` | VM local Security log after containment: 4725 disabled, 4733 removed, 4726 deleted; only default accounts remain | None |
| `92-rule2-query-scheduling.png` | Rule 2 query and schedule before the fix: run every 5 minutes, look back 10 minutes | Account email/tenant in top bar blacked out |
| `93-ingestion-status-16dec.png` | Ingestion status query (`SecurityEvent`, `AzureActivity`, `Heartbeat`): time since last event per table | Account email/tenant and workspace-rail tenant name blacked out |
| `94-heartbeat-recovery-16dec.png` | Heartbeat and SecurityEvent recency after the VM start on 16 Dec | Account email/tenant and workspace-rail tenant name blacked out |
| `98-rule2-threshold-grouping-suppression.png` | Rule 2 rule logic before the fix: alert per event, suppression off, threshold greater than 0 | Account email/tenant in top bar blacked out |
| `99-analytics-rule-writes.png` | Azure Activity writes to analytics rules, showing when rules were created or edited | Account email/tenant and workspace-rail tenant name blacked out |
| `124-alert-query-windows.png` | Earlier observation (18 Dec): two alerts for one event, 10:20:51 and 10:25:49 UTC, with overlapping 10-minute query windows | Account email/tenant in top bar blacked out |
| `124-before-alert-windows-and-entities.png` | Earlier observation (18 Dec): entity records for those alerts show only `azureuser` and `vm-win-lab` | Account email/tenant in top bar blacked out |
| `125-retest-alert-windows-and-entities.png` | After the fix (22 Dec): both alerts for `labadmin10` (14:49:05 and 14:54:07 UTC) include the account and its SID, plus `azureuser` and `vm-win-lab` | Account email/tenant in top bar blacked out |
| `126-incident-20-two-alerts.png` | Incident #20 created 22 Dec 14:49:31 UTC with AlertCount 2, showing both alerts in one High incident | Account email/tenant in top bar, and tenant name in left rail, blacked out |
| `127-incident-queue-after-triage.png` | Incident queue after triage: 0 open, 0 new, 0 active | None |
| `129-incidents-closed.png` | Closed incident list, 20 rows, filter range 11/20/2026-12/24/2026 and Status Closed; every row reads Closed | Owner column blacked out (it held the student ID) |
| `130-incident-classification-proof.png` | Classification totals: Closed BenignPositive SuspiciousButExpected High = 9; Medium = 4; Closed FalsePositive IncorrectAlertLogic Low = 7 | None |
| `131a-rule2-mitre-persistence.png` | Rule 2 MITRE ATT&CK mapping under Persistence: T1098 Account Manipulation, T1136 Create Account (T1136.001) | None |
| `131b-rule2-mitre-privesc.png` | Rule 2 MITRE ATT&CK mapping under Privilege Escalation: T1098 Account Manipulation | None |
| `132-inc10-local-events.png` | VM local Security log PowerShell output for INC-10: `labadmin4` RID 1004 and RID 1006, `labadmin5`, `labadmin6`, `labadmin7` lifecycle events | Browser tab title with VM public IP blacked out |
| `133-incident-classification-comments.png` | All 20 incidents with Status, Classification, ClassificationReason and ClassificationComment | None |
| `134-analytics-rules-overview.png` | Analytics rules overview and Rule 2 detail after the fix: active rules, MITRE tactics, Last modified 22 Dec, every 5 min, 10-minute period, alert per event | None |

## Evidence notes

- The seven Low incidents in `129-incidents-closed.png` (#4, #6, #11, #13, #15, #17, #19) are the duplicate incidents, downgraded from High to Low during triage and closed as False Positive / Incorrect alert logic.
- `130-incident-classification-proof.png` is the companion to `129-incidents-closed.png`: 13 Benign Positive (9 High, 4 Medium) and 7 False Positive (7 Low).
- `126-incident-20-two-alerts.png` is the post-fix retest incident; `125-retest-alert-windows-and-entities.png` shows the two alerts and the account entity for `labadmin10` behind it.
- Earlier captures referenced in `incident-reports/INC-10-labadmin4-local-admin.md` (files 62, 64, 66, 67, 82, 83, 89) were not in the local capture archive when this index was assembled. The retained copies for INC-10 are `65`, `91`, `130` and `132`.
- Unredacted originals (including captures with account email, public IP, student ID or subscription ID) are intentionally not committed.
