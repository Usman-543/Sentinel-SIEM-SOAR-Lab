# Architecture

![Microsoft Sentinel SIEM + SOAR Lab architecture](Sentinel-SIEM-SOAR-architecture.svg)

Full diagram: [SVG](Sentinel-SIEM-SOAR-architecture.svg) | [Mermaid source](Sentinel-SIEM-SOAR-architecture.mmd)

Data flow:

```
vm-win-lab (Windows Server 2022)
   --Azure Monitor Agent + dcr-win-security-->  law-sentinel-lab (Log Analytics + Microsoft Sentinel)
Azure subscription activity
   --subscription diagnostic setting-->          law-sentinel-lab (AzureActivity)
law-sentinel-lab
   --3 scheduled analytics rules-->              Incidents
Incidents
   --automation rule auto-triage-comment-->      Logic App pb-incident-enrich-notify
Logic App
   --Add comment (V3)-->                         comment on the incident
```

Component notes:
- `law-sentinel-lab` is the single Log Analytics workspace with Microsoft Sentinel enabled; `SecurityEvent`, `AzureActivity` and `Heartbeat` land there.
- `dcr-win-security` collects Windows Security events from `vm-win-lab` through Azure Monitor Agent.
- The subscription-level diagnostic setting sends Azure Activity to the same workspace. It lives on the subscription, not in `rg-sentinel-lab`, so it must be deleted separately during teardown.
- The Logic App uses its managed identity to call the Azure Sentinel connector and add a triage comment to new incidents.
