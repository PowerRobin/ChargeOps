# Episode 6 — Starting Prompt

Use `/genpage` to build two Fluent UI v9 Generative Pages inside **ChargeOps Atlas**:
1. **Fault Radar (Sitemap Page):** An inline SVG map of Hamburg's 7 districts plotting **only stations currently in `FAULTED` or `UNAVAILABLE` state**, clickable via `Xrm.Navigation.navigateTo` to open the Station record.
2. **Live Plug Telemetry Widget (Form-Embedded Page):** Uses `PageInput.recordId` + `ChargeOpsHamburg.GetSinglePointStatus` to show the live singular status of one charging point next to its stored Dataverse status with a manual refresh button.
