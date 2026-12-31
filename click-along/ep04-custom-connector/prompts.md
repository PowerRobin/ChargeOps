# Episode 4 — Starting Prompt

Build and import the **ChargeOpsHamburg** OpenAPI 2.0 Custom Connector into solution **ChargeOps** (host `iot.hamburg.de`, basePath `/v1.1`, no auth):
1. `GetChargingPoints` (`GET /Datastreams`) with separate query params (`$filter`, `$select`, `$expand`, `$count`, `$top`, `$skip`, `$orderby`, `$skipFilter`) for outer `@iot.nextLink` pagination.
2. `GetSinglePointStatus` (`GET /Datastreams({id})/Observations`) returning the single latest observation (`$orderby=phenomenonTime desc&$top=1`).
Test both operations live against Hamburg and verify `@iot.count`.

Upgrade the existing **Episode 3 ChargeOps Control** map, not a new app. Keep Dataverse for inventory and incidents. Fetch every page of charging streams, match by `elbg_datastream_id`, and group by station. Surface unmatched streams and incomplete coverage.

Add an **Out of service now** filter counting distinct stations, not plugs. Require at least one expected plug and fresh `FAULTED` or `UNAVAILABLE` readings for every plug. Show partial outages separately. Missing, unknown or stale observations cannot confirm an outage. Show observation times and the freshness rule. Never treat charging or suspended plugs as faults.

Show the last successful refresh time. On failure, flag stale results and preserve the snapshot view. Test complete, partial, unknown, empty and failed refresh cases. Demonstrate the difference between the imported snapshot and live results; do not create incidents automatically yet.
