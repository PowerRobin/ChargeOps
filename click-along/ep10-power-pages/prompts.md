# Episode 10 — Starting Prompt

Extend **ChargeOps** with anonymous intake table `elbg_DriverFeedback`, then build **ElbGrid Connect** as a **100% unauthenticated (no-login)** Fluent 2 Power Pages SPA:
- **Live Operational Health Map:** Interactive map of Hamburg charging stations color-coded by live operational health (`Available`, `Charging`, `Faulted`, `Unavailable`) with a network health bar, AC/DC filter, and strict column-level Web API site settings for `Anonymous Users` only.
- **Anonymous Incident Logging via Server Logic (`add-server-logic`):** Clicking any station lets drivers submit an anonymous fault report with zero sign-in; Server Logic validates the payload, writes `elbg_DriverFeedback`, and safely creates a linked `elbg_Incident` (`source = Driver`) server-side without exposing `/_api/elbg_incidents`.
- Add **AI Summarization API** (`add-ai-webapi`) for a live operational health summary and **DE / EN localization** (`add-localization`).
