# GridGuard

A dashboard prototype that helps electricity distribution companies (DISCOMs) spot rural transformers at risk of failing and decide which one to fix first.

Built as a team project for a hackathon. It is a front-end prototype: **all the data is simulated, and there is no trained AI model in this repository yet.**

**Live demo:** https://pranathi6093.github.io/Gridguard/

![Predictions page with load history and a predicted failure window](docs/images/predictions.png)

## The problem

A rural transformer can keep supplying power while repeated overloads wear it down. When it finally fails, farmers lose power and irrigation, and the repair is an emergency. A list of risky transformers isn't enough either, because a maintenance team still has to choose where to go first.

## Features

- **Command Center**: headline numbers, a feeder map, the top priority transformer and active alerts
- **Risk Map**: transformers on a map, coloured by risk, with search and filters
- **Predictions**: load history, risk trend and expected failure window for each transformer
- **Network**: a graph of connected transformers, with a simulation of how stress could spread from the riskiest one
- **Priorities**: a ranked maintenance list that can be sorted, searched and filtered
- **Reports**: charts of transformer health, risk and interventions

Clicking a transformer on the map or in the priority list opens a panel with its details.

![Cascade simulation spreading from one transformer to its neighbours](docs/images/network.png)

| Maintenance priorities | Reports |
| --- | --- |
| ![Ranked list of transformers with recommended actions](docs/images/priorities.png) | ![Charts of transformer health and risk](docs/images/reports.png) |

## How the ranking works

The priority score starts from failure risk and goes up with:

- the number of farmers served
- peak irrigation season
- no backup supply
- recent overload events

So a transformer at 63% risk with no backup in peak season can rank above one at 76% that has a backup. The formula is `computePriority` in `script.js`.

## What is simulated

- The 30 transformers, their risk scores and their failure windows are sample values written in `script.js`.
- Load and risk histories are generated in the browser, partly at random, so the charts change on each visit.
- The headline numbers and the impact figures on the Reports page are fixed.
- The cascade simulation adds a set amount of risk to connected transformers. It is not an electrical model.
- The export and download buttons only show a message.

## Tech stack

HTML, CSS and JavaScript with no build step. Leaflet and OpenStreetMap for maps, Chart.js for charts and Lucide for icons, loaded from CDNs.

## Running it locally

```bash
git clone https://github.com/pranathi6093/Gridguard.git
cd Gridguard
```

Open `index.html` in a browser. You need an internet connection for the map, charts, icons and fonts.

## Next steps

- Train an anomaly detection model, such as an LSTM autoencoder, on real load and current data
- Replace the sample risk scores with the model's output
- Add a backend that reads transformer data from a DISCOM
- Make the report export work
