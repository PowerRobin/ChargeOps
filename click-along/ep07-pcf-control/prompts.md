# Episode 7 — Starting Prompt

Scaffold a React + Fluent 9 **Dataset PCF Control** (`ElbGrid.IncidentTriageGrid`) for `elbg_Incident` inside **ChargeOps Atlas**:
- Declare React and Fluent 9 as `platform-library` in `ControlManifest.Input.xml` and inherit `context.fluentDesignLanguage?.tokenTheme`.
- Keep it unmistakably a native-feeling MDA grid, upgraded with a segmented SLA health filter bar (`Breached` / `Due < 2h` / `On Track` / `Resolved`), `Group By` (`Flat` | `Stage` | `Severity`) & `Density` toggle, 3px left severity accent edge, 2-line Ticket + Station/Plug cell, mini 4-step BPF tracker with one-click `Advance →` (+ Undo toast), live SLA countdown bar, and inline `systemuser` technician quick-assign popover.
- Clicking a row opens a right-side Quick-Peek `OverlayDrawer` with Timeline notes and an "Open in MDA" button calling `context.parameters.dataset.openDatasetItem(...)`.
