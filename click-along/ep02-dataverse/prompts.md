# Episode 2 — Plan the data model

## 1. Plan

> We want to create a bigger Power Platform project with different experiences for the maintenance of Hamburg's charging infrastructure. First, we want to create a Dataverse data model for the stations and charge points, the incidents, and the incident status updates from our technicians.
>
> Keep these points in mind:
>
> - Every internal user has an account and will connect through Entra ID in the same tenant.
> - We want to use features like row-level security, so use the owner column and don't invent other user-type columns. Don't create any security roles right now.
> - We want to use an activity timeline in a model-driven app later on, so the incident updates need to be an activity table.
> - We want a business process flow on the incidents later.
> - At some point, we also want unauthenticated users to be able to create new incidents via a Power Pages site.
>
> Create a new publisher ("ChargeOps") and a solution with the same name. We will add other solutions later.
>
> Create a plan, and challenge me with some questions about different aspects of how this will evolve. Don't implement anything right now. I want an interactive HTML page with the entity relationship diagram of the database. Mark existing tables and fields.

## 2. Demo data

> You can find some demo data here (real stations, fake incidents): https://github.com/PowerRobin/ChargeOps/tree/main/click-along/ep02-dataverse/prerequisites
>
> Create all the existing IDs and add them as keys.
