# Fleet map rendering

A real-time fleet monitoring dashboard used to compare map rendering approaches while vehicle positions update continuously.

Requires Node.js 24 or newer.

```sh
npm install
npm test
```

## Running the pipeline

Install [Eclipse Mosquitto](https://mosquitto.org/download/), then start the broker:

```sh
npm run broker
```

In a second terminal, publish a simulated fleet (`--vehicles`, `--interval` in ms, `--seed`):

```sh
npm run simulator -- --vehicles 1000 --interval 1000
```

In a third terminal, start the server that pushes updates over WebSocket (`--port`, `--flush` in ms):

```sh
npm run server
```

In a fourth terminal, start the dashboard and open the URL it prints:

```sh
npm run dashboard
```

Choose the map renderer with `?renderer=dom`, `?renderer=canvas` or `?renderer=webgl`. For overhead checks only, `?panels=off` leaves the side panel empty.

## Running the benchmark

Install the browser once, then run the scenario matrix. The benchmark starts every component itself, so stop any pipeline you started by hand. See `bench/src/run.ts` for all options.

```sh
npx playwright install chromium
npm run bench -- --out results/raw/my-run
```

## Analyzing the results

The analysis reads one benchmark output folder and writes per-run and per-scenario tables (CSV), a markdown report with threshold crossings and data-quality checks, and one SVG figure per metric. A second folder with the same scenarios, for example runs in a visible browser window, can be compared with `--compare`.

```sh
npm run analyze -- --runs results/raw/my-run --out results/analysis/my-run
npm run analyze -- --runs results/raw/my-run --compare results/raw/my-headed-run --out results/analysis/compare
```

## Data used in the thesis

This repository accompanies the master's thesis "Design and Evaluation of a Web-Based Dashboard for Real-Time Logistics Data Visualization" (Tampere University, 2026). The measurements reported in the thesis are in `results/`.

| Folder | Content |
|---|---|
| `results/raw/2026-11-18-headless-main` | Main dataset: 180 runs (3 renderers, 6 fleet sizes from 100 to 10,000 vehicles, update intervals of 1 s and 5 s, 5 repetitions), headless browser |
| `results/raw/2026-11-18-headed-dom` | Supplementary dataset: 30 runs of the DOM renderer in a visible browser window (2,000, 5,000 and 10,000 vehicles, both intervals, 5 repetitions) |
| `results/raw/collection-2026-11-18.log` | Log of the collection run (local paths removed) |
| `results/analysis` | Tables (CSV), report and figures produced by the analysis scripts |

Each run is one file named `<renderer>-<vehicles>v-<interval>ms-r<repetition>.json`. Each folder has a `manifest.json` with the scenario matrix, the browser flags and the environment.

- Measured at commit `c53e173`. The analysis scripts are at commit `3ca894c`.
- Environment: Windows 11, Intel Core i7-9700K, 16 GB RAM, NVIDIA RTX 2070, Chromium 156 through Playwright 1.64.1 (see the manifests for all package versions). Vehicles are drawn on a plain background, without a base map.
- Commands (from the repository root, with the broker installed):

```sh
npm run bench -- --out results/raw/2026-11-18-headless-main
npm run bench -- --out results/raw/2026-11-18-headed-dom --renderers dom --vehicles 2000,5000,10000 --intervals 1000,5000 --repetitions 5 --headed
```

## License and credits

The code is released under the MIT License (see `LICENSE`). The simulated vehicles follow routes computed with OSRM on road data from OpenStreetMap, © OpenStreetMap contributors, available under the [ODbL](https://www.openstreetmap.org/copyright).
