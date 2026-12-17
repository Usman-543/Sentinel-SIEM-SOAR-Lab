# Attack simulation

Document exactly what you ran to trigger each rule, on your own lab VM only.

| Rule | What I did | When (UTC) | Expected event IDs |
|---|---|---|---|
| Password spraying | TODO: confirm how the failed logons were generated. Observed: 15 failed logons from one source (my home IP, redacted) against 4 usernames, 21 Nov 05:51:50-06:01:18 UTC | 21 Nov | 4625 |
| New local admin | Created local accounts and added them to Administrators as `azureuser` | 20-23 Nov | 4720, 4722, 4732 |
| Azure role assignment | TODO | TODO | AzureActivity role assignment |

Notes to add: the aborted creation of `labadmin2` (4720 then 4726 within 2 ms), and whether `labadmin5` (created and deleted without elevation) was a deliberate negative test.
