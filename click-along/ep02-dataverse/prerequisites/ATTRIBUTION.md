# Open Data Attribution — Hamburg Public EV Charging Points

The CSV datasets in this folder (`hamburg-charging-points.csv` and `hamburg-charging-stations.csv`) are snapshots of public real-time telemetry from the **Free and Hanseatic City of Hamburg**.

## Source & License
- **Data Owner:** Freie und Hansestadt Hamburg, Behörde für Wirtschaft und Innovation (BWI) / Landesbetrieb Geoinformation und Vermessung (LGV)
- **API Endpoint:** `https://iot.hamburg.de/v1.1/Datastreams` (`serviceName eq 'HH_STA_E-Ladestationen'`)
- **Metadata Registry:** `https://registry.gdi-de.org/id/de.hh/84b8b24e-300d-48d3-a711-aadc472f886d`
- **License:** [Datenlizenz Deutschland – Namensnennung – Version 2.0 (`dl-de/by-2-0`)](https://www.govdata.de/dl-de/by-2-0)

## Required Attribution When Sharing (e.g. GitHub README)
> Datenquelle: Freie und Hansestadt Hamburg, Behörde für Wirtschaft und Innovation / LGV (`HH_STA_E-Ladestationen`), bereitgestellt unter [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0). Snapshot exportiert am 2026-12-21; bearbeitet (als CSV formatiert).

## Notes
- `ElbGrid` / `ChargeOps` is a fictional operations scenario built on top of this real public dataset.
- Missing observations are represented by `UNKNOWN` and an empty timestamp. The incidents and status updates are fictional training data, not Hamburg telemetry.
