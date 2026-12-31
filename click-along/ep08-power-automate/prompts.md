# Episode 8 — Starting Prompt

Build two Power Automate cloud flows in **ChargeOps** via `flowagent` (using `OpenApiConnection` + Embedded Connection References; no new Dataverse tables needed):
1. **Scheduled Fault Detector:** Pages `ChargeOpsHamburg.GetChargingPoints`, uses an in-memory **Filter array** to keep **only `FAULTED` plugs**, upserts each faulted `elbg_ChargingPoint` via Alternate Key (`elbg_point_code`), checks for an existing open `elbg_Incident`, and raises a new `elbg_Incident` (`source = Auto-Telemetry`) when none exists.
2. **Incident Alert Escalation:** Triggers when a new `elbg_Incident` is created (`elbg_source eq Auto-Telemetry`) and posts an ElbGrid Adaptive Card to the Teams Ops channel.
