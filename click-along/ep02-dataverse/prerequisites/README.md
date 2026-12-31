# Episode 2 — Load ChargeOps

Use the development solution and Dataverse MCP connection from episode 1. Run the [schema prompt](../prompts.md) before importing. Use UTF-8, comma separators, decimal points and UTC timestamps. Import in this order:

1. [1,287 stations](hamburg-charging-stations.csv) — match by station code, not street address.
2. [2,595 charging points](hamburg-charging-points.csv) — match by point code and resolve the parent station by code. These plug readings power episode 3.
3. [5 fictional incidents](incidents.csv) — match by demo reference, resolve station and point by code. Leave technician blank and let Dataverse assign ticket numbers.
4. [12 fictional status updates](incident-status-updates.csv) — match by update reference; resolve the incident by demo reference, not its generated ticket number.

Wait for alternate keys to become active. Map choice labels and lookups explicitly. Stop on unmatched keys rather than creating placeholder parents. Use upsert on reruns. No user IDs are required. The incidents are not claims about actual equipment. See [Hamburg attribution](ATTRIBUTION.md).

## Answer key for the live reads

Keep this separate from the verification chat. In a clean environment expect 3 open and 2 resolved tickets. Osakaallee 5 has two plugs (01 CHARGING, 02 SUSPENDEDEV). DEMO-001 is a display issue on 02, not a fault inferred from the reading. It progressed from Reported at 17:00 to Triaged at 17:20 UTC on 21 December 2026. No missing parents or mismatched latest states.
