# GitHub Copilot vs Claude Code: episodes 1 to 4

Both assistants get the same starting prompts from [episode 1](../click-along/ep01-setup/prompts.md), [episode 2](../click-along/ep02-dataverse/prompts.md), [episode 3](../click-along/ep03-code-app/prompts.md) and [episode 4](../click-along/ep04-custom-connector/prompts.md). The Claude Code results are complete. **The GitHub Copilot results will follow.**

## Results

| | Claude Code | GitHub Copilot |
| --- | --- | --- |
| Date | Episodes 1 to 3: 31 December 2026, episode 4: 1 January 2027 | To follow |
| Model | Opus, medium effort | To follow |
| Plan | Pro, counted as €20 per month | To follow |
| Usage, episodes 1 and 2 | 6% of the weekly limit | To follow |
| Usage, episode 3 | 6% of the weekly limit | To follow |
| Usage, episode 4 | About 1% of the weekly limit | To follow |
| Cost, episodes 1 and 2 | About €0.28 | To follow |
| Cost, episode 3 | About €0.28 | To follow |
| Cost, episode 4 | About €0.05 | To follow |
| **Cost in total** | **About €0.60** | To follow |
| Working time, episode 1 | About 19 min | To follow |
| Working time, episode 2 | 26 min 44 s | To follow |
| Working time, episode 3 | 45 min 50 s | To follow |
| Working time, episode 4 | About 15 min | To follow |
| **Working time in total** | **About 107 min** | To follow |
| Data model | 4 tables with 1,287 stations, 2,595 charging points and the incidents with their updates | To follow |
| App | Map, incident list, station list, incident details and a feedback form, deployed as a code app | To follow |
| Live data | Custom connector for Hamburg's open API with two operations, an out-of-service filter on the map and in the station list, and the live status of each charging point | To follow |
| Fixes after the first deployment, episode 3 | The map stayed blank in Power Apps, three forms were too narrow, and the app had to be added to the solution | To follow |

How the Claude Code figures were measured:

- **Cost** is the share of the weekly limit, with €20 × 12 / 52 ≈ €4.62 per week. The total is calculated from 13%, so it differs slightly from the sum of the rounded parts. The display shows whole percents, so the 1% for episode 4 (from 17% to 18%) is a rough value.
- **Working time** runs from a prompt to the finished reply. Waiting for answers is left out. Episode 1 may include short waits for Windows prompts and leaves out the sign-ins and tests. Episode 3 leaves out 7 min 26 s of repeated uploads until the environment accepted code apps.
- Follow-up answers and corrections were needed in addition to the starting prompts, and their working time is included.

## The finished app: Claude Code

The stations are real, the incidents, companies and contact people are invented.

### Map

![Map of Hamburg with charging stations and the list of open incidents](claude-code/map.jpg)

### Incident details

![Details of an incident with its status, contractor and updates](claude-code/incident-details.jpg)

### Incidents

![List of open incidents with severity, status, assignment and due date](claude-code/incidents.jpg)

### Stations

![List of charging stations with address, station code and charging points](claude-code/stations.jpg)

### Out of service on the map (episode 4)

![Map filtered to the charging stations that are out of service](claude-code/out-of-service-map.jpg)

### Live status of a station (episode 4)

![Station details with the live status of each charging point](claude-code/live-status.jpg)

### Out of service in the station list (episode 4)

![Station list filtered to the stations that are out of service](claude-code/out-of-service-stations.jpg)

A station counts as out of service when at least one of its charging points last reported "Faulted" or "Unavailable". The pictures show the live data of 1 January 2027.

### Report a bug

![Form for reporting a bug from inside the app](claude-code/report-a-bug.jpg)

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [Geofabrik](https://download.geofabrik.de/europe/germany/hamburg.html). Station data: [Freie und Hansestadt Hamburg](../click-along/ep02-dataverse/prerequisites/ATTRIBUTION.md).

## The finished app: GitHub Copilot

To follow.

## Adding the GitHub Copilot results

This works from any computer in the browser, signed in to GitHub:

1. Open [this file in the editor](https://github.com/PowerRobin/ChargeOps/edit/main/comparison/README.md) and replace "To follow" in the GitHub Copilot column.
2. [Upload the screenshots](https://github.com/PowerRobin/ChargeOps/upload/main/comparison/github-copilot) to the `github-copilot` folder, with the same names as in `claude-code`.

This repository is public, so leave account names, environment addresses and IDs out of the text and the pictures.
