# Microsoft Sentinel SIEM + SOAR Lab

I built three Microsoft Sentinel rules to detect password spraying, new local administrators, and Azure role assignments. A Logic Apps playbook added triage comments to new incidents. I used KQL to investigate and close **20 lab incidents**.

![Windows and Azure logs flow into Sentinel, where three detection rules trigger incidents for automated triage and analyst review.](architecture/Sentinel-Lab.svg)

## Detection tuning

One local admin change initially opened two incidents. After I updated entity mapping and incident grouping, [the retest](incident-reports/INC-20-grouping-retest.md) showed **one incident with both alerts** and identified the new account.

[Detection queries](detections/) · [Playbook](playbooks/pb-incident-enrich-notify.json) · [Incident reports](incident-reports/) · [Screenshots](screenshots/README.md) · [Full lab notes](LAB-NOTES.md)
