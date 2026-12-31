# Episode 5 — Starting Prompt

Using the existing **ChargeOps** Dataverse schema (`elbg_ChargingStation`, `elbg_ChargingPoint`, `elbg_Incident`, and standard `systemuser`/`team`), use `/app-builder` to build **ChargeOps Atlas**:
- Sitemap groups: **Network** (Stations, Charging Points) and **Operations** (Incidents).
- Station Main Form with Charging Points and Open Incidents subgrids; Incident Main Form with filtered Charging Point lookup, Timeline (Notes/Activities), and a Business Rule (Critical severity requires Assigned Technician).
- Choice-column Charts (*Charging Points by Status*, *Incidents by Severity*) and an **Incident Triage Business Process Flow**: `Reported → Triaged → Dispatched → Resolved`.
