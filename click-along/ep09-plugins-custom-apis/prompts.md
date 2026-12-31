# Episode 9 — Starting Prompt

Scaffold a C# Dataverse plugin project (`ChargeOps.Plugins`) with unit tests and deploy into **ChargeOps**:
1. **Entity-Bound Custom API `elbg_AutoDispatchIncident` (on `elbg_Incident`):** Accepts optional `forceReassign` (bool); scores active `systemuser` crew by open-incident workload + proximity to the station, atomically updates `elbg_assigned_technician` & `elbg_status` → `Dispatched`, writes a Timeline Note (`annotation`) explaining why that tech was picked, and returns `assignedUserId`, `assignedUserName`, `openTicketCount`, `dispatchReason`, and `slaDueAt`.
2. **PreOperation Plugin on `elbg_Incident` Create:** Auto-sets `elbg_sla_due_at` (Critical 2h, High 6h, Normal 24h) and blocks duplicate open incidents for the same charging point.
