# Portfolio and interview notes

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
