# Episode 2 — Build and verify

## 1. Model

> Inspect the four CSVs in this episode's prerequisites. Propose an ER diagram for ChargeOps in the existing elbg solution. Reuse existing components. Use ChargingStation, ChargingPoint, Incident and IncidentStatusUpdate with station → plugs, station → incidents, optional plug → incidents and incident → dated updates. Map all data, using station_code, point_code, demo_reference and update_reference as respective alternate keys. Keep datastream_id for telemetry. Use latest_status for plug readings, operational_status and maintenance_tier for stations, and choices for incident source, category, severity and status. Include an open incident rollup, ticket_number autonumber INC-{SEQNUM:5}, optional assigned_technician lookup to standard users, sla_due_at, root cause, resolution notes and Timeline. Make demo references optional for non-demo tickets. Show mappings first; after approval create the schema via Dataverse MCP in the confirmed dev environment.

## 2. Import

> Build and run a repeatable authenticated CLI seed using the import order and matching rules in the prerequisites. Preserve source times and IDs, allow missing observation times for UNKNOWN readings, bind lookups and leave technicians unset. Report inserted, updated and failed rows per file. Never clear existing data.

## 3. Verify immediately after upload

Use a **fresh chat** without attaching the CSVs or answer key. Send these individually. Check the MCP tool calls for actual query results, not just metadata or a search index hit.

> Use only the Dataverse MCP server, read-only. Discover how ChargeOps is organized in the connected environment. Query the records directly, not local files or search results. Which environment answered? Count distinct charging locations, individual plugs, service tickets and their history entries across all pages. Show one actual example of each. If a read fails, report it instead of guessing.

> Using only fresh, read-only Dataverse MCP queries, brief me on Osakaallee 5 in Hamburg. What did each plug last report and when? Which service issues are still open there? Trace the history of each in chronological order, including times and notes. Separate driver reports from sensor observations.

> Use Dataverse MCP only, read-only, and check the entire ChargeOps import. How many tickets are open versus resolved? Find any plugs without a location, tickets linked to the wrong location for their plug, history entries without a ticket, or tickets whose latest update is missing or disagrees with their current stage. Report totals and affected references. Distinguish zero findings from checks you could not run.
