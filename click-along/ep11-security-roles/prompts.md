# Episode 11 — Security Roles — Starting Prompt

Harden **ChargeOps** with least-privilege access and automated AI audits:
1. Create 3 Dataverse Security Roles: **ElbGrid Ops Manager**, **ElbGrid Dispatcher**, and **ElbGrid Field Tech** (read stations, update assigned inspections/incidents, zero delete rights).
2. Run `audit-permissions`, `audit-accessibility` (WCAG 2.2 AA), and `analyze-performance` on **ElbGrid Connect** and fix every major finding.
3. Verify anonymous `/_api/elbg_incidents` returns `403 Forbidden`.
