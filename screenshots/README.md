# Screenshot index

Blur: subscription ID (also inside playbook comments), school email/tenant name, avatar, public IP (also in the RDP title bar and in `IpAddress` columns).
Keep unredacted originals in `_unblurred/` (git-ignored). README + incident report embed 22; the rest stay in `evidence/`.

## Embed in the main README (14)

| File | Shows | Blur |
|---|---|---|
| 51-playbook-run-success | Playbook run history, 7 successful runs | subscription ID, email |
| 52-incident-playbook-comment | Readable playbook comment (incident #15) | avatar |
| 59-health-check-data-flow | Three tables, last-seen times | none |
| 60-rdp-logon-validation | My RDP login in SecurityEvent | IpAddress |
| 68-analytics-rules-overview | Active rules with MITRE mapping | tenant name, email, avatar |
| 70-rule1-logic-scheduling | Rule 1 query and schedule | none |
| 71-rule2-logic-entity-mapping | Rule 2 query and entity mapping | none |
| 72-rule2-incident-settings-grouping-disabled | Rule 2 incident grouping disabled | none |
| 98-rule2-threshold-grouping-suppression | Rule 2 schedule, alert per event, suppression off | email, avatar |
| 81-incident-queue-before-triage | 15 open incidents before triage | none |
| 74-ingestion-latency-by-day | Ingestion delay per day | none |
| 75-ingestion-delay-23nov | Per-event delay on 23 Nov | none |
| 79-vm-start-failure-activity-log | AllocationFailed error | none |
| 97-password-spray-source | 15 failed logons, 4 users, one source IP (Rule 1) | **IpAddress**, tenant name, email |

## Embed in `incident-reports/INC-10-...md` (8)

82-incident-10-overview, 83-incident-10-activity-log (blur subscription IDs in the comment), 64-vm-accounts-before-cleanup,
66-account-rid-timeline, 62-account-lifecycle-events, 89-no-labadmin-logon-activity (blur email),
91-containment-events-local-eventlog, 65-vm-accounts-after-cleanup (blur the IP in the title bar)

## Keep in `evidence/` only

54, 56, 57, 58, 61, 63, 67, 69, 73, 76, 77, 78, 80, 86, 87, 88, 90, 92 (superseded by 98), 93, 94, 95, 96, plus 91b when it exists

## Still to capture

- 91b-containment-events-sentinel (rerun `queries/11`)
- Rule 3 settings (why #7/#8 had 3 and 18 alerts)
- After the fix: new Rule 2 settings and exactly one incident for one test account
- Incidents closed with classification and comment
- Budget / cost analysis page
