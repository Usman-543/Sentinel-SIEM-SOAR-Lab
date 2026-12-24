# Attack simulation

What I ran to trigger each rule on my own lab VM only (authorized self-test).

| Rule | What I did | When (UTC) | Expected event IDs |
|---|---|---|---|
| Password spraying | Authorized password-spray simulation by the lab owner: 15 failed logons from one source (home IP, redacted) against 4 usernames on `vm-win-lab`; the tool used was not recorded | 21 Nov 2026, 05:51:50-06:01:18 | 4625 |
| New local admin | As `azureuser`, created local accounts and added them to Administrators. `labadmin4` was created and elevated twice (RID 1004 at 09:36:14 UTC, RID 1006 at 09:38:02 UTC), then removed on 16 Dec. `labadmin9` and `labadmin10` were used for the 22 Dec fix retest and removed after the test | 20-23 Nov; retests 18 and 22 Dec | 4720, 4722, 4732 (containment: 4725, 4733, 4726) |
| Azure role assignment | The lab owner's own account (`azureuser`) made four Azure role-assignment write events; each was checked and closed Benign Positive. The exact command and timing were not recorded | 21-22 Nov 2026 | `AzureActivity` `MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE` |

Notes:
- `queries/03-account-lifecycle-by-rid.kql` rebuilds the local account lifecycle by RID from `SecurityEvent`; screenshot `132-inc10-local-events.png` shows the raw local Security log for the `labadmin` accounts.
- Containment for `labadmin4` and `labadmin7` is recorded in `screenshots/91-containment-events-local-eventlog.png` and `65-vm-accounts-after-cleanup.png`.
- The post-fix retest added `labadmin10` to Administrators at about 14:40:57 UTC on 22 Dec; it produced two alerts in one incident (#20) and was removed after the test.
