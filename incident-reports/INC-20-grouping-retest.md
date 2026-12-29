# INC-20: Local administrator detection grouping retest

**Scope:** Authorized lab activity. **Severity:** High.

## Timeline (UTC)

| Event | Time, Dec 22 2026 |
|---|---|
| Test account added to Administrators | 14:40:57 |
| First alert | 14:49:05 |
| Incident #20 created | 14:49:31 |
| Second alert grouped into incident | 14:54:07 |

## Investigation and decision

The rule's overlapping execution windows produced two alerts. After the new account entity mapping and five-hour grouping were enabled, both alerts were consolidated into one incident, with the added account and SID visible. The authorized test was correctly suspicious but expected (benign positive). Grouping reduced duplicate incidents, not duplicate alerts. The lab README records subsequent test account removal and VM deallocation.

## Evidence

- [Alert entities and windows](../screenshots/125-retest-alert-windows-and-entities.png)
- [Incident with two alerts](../screenshots/126-incident-20-two-alerts.png)
- [Rule configuration](../screenshots/134-analytics-rules-overview.png)

## Limitations and next step

Single controlled retest; test several distinct account changes to verify they remain separate when appropriate. No claim of production validation.
