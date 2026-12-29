# INC-07: Azure role assignment alert

**Scope:** Authorized Azure subscription lab. **Severity:** Medium.

## Investigation summary

The scheduled AzureActivity rule detected a role assignment event. The project README records three alerts grouped in incident #7. A role assignment may be legitimate or a privilege escalation indicator; review the actor, target principal, assigned role, change authorization and surrounding Azure Activity telemetry.

## Evidence and limits

- [Azure role assignment detection query](../detections/azure-role-assignment.kql)
- [Published lab findings](../README.md#key-findings)
- [Closed-incident list](../screenshots/129-incidents-closed.png)
- [Classification comments](../screenshots/133-incident-classification-comments.png)

This is an evidence-limited case note, not a full forensic reconstruction. The exact role, target principal and event timestamps are not established by the exported query or case note. No malicious activity is claimed. Reconstruct from retained logs if available and document the individual closure verdict before expanding the report.
