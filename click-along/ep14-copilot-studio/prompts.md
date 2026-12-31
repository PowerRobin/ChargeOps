# Episode 14 — Starting Prompt

Clone our starter agent into `agents/chargeops-assist` and configure **ChargeOps Assist** using our Copilot Studio sub-agents (Advisor → Author → Manage → Test):
- Ground in Dataverse + Ep 9 Entity-Bound Custom API `elbg_AutoDispatchIncident` with strict anti-hallucination instructions.
- Return top 3 nearby chargers in a Fluent **Adaptive Card** and require confirmation before creating an `elbg_Incident`.
- Push draft and run an automated **CSV Evaluation suite** verifying accuracy and safety before publishing.
