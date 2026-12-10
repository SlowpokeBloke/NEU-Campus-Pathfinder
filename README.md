# NEU Campus Pathfinder

NEU Campus Pathfinder is a Python and browser-based project for experimenting with accessible walking routes across Northeastern University's Boston campus. It uses OpenStreetMap walking data, edge attributes such as stairs and covered paths, and several search algorithms to compare routes.

The repository includes a downloaded campus graph and generated outputs, so the route finder can run offline after setup. Internet access is needed to refresh the OpenStreetMap graph or building list and to fetch current weather.

## Features

- Download and process a campus walking network from OpenStreetMap
- Classify paths by stairs, indoor areas, tunnels, crossings, and other tags
- Compare A*, weighted A*, Dijkstra, BFS, and D* Lite
- Apply `fastest` and `step_free` routing profiles
- Demonstrate Husky Card access rules on a small example map
- Generate static and interactive campus maps
- Build a browser route finder with building endpoints, weather, and path closure controls
- Save graph, GeoJSON, CSV, report, PNG, and HTML outputs

## Requirements

Install the Python packages used by the scripts:

```bash
pip install "osmnx>=2.0" networkx matplotlib folium requests
```

No package manifest or automated test suite is currently included.

## Quick Start

The browser route finder is the main interface:

```bash
python web_app.py
```

This generates `data/processed/route_finder.html` and attempts to open it in the default browser. The application currently:

- Uses `data/processed/campus_walk.graphml` when that file is present
- Falls back to a generated test grid if the campus graph is unavailable
- Loads cached building positions from `data/processed/neu_buildings.json`
- Fetches current weather from Open-Meteo
- Runs in the browser with A*, weighted A*, Dijkstra, BFS, and D* Lite

Add `--demo` to show the demo and algorithm-comparison interface:

```bash
python web_app.py --demo
```

## Refresh the Campus Data

Download and process the campus graph with OpenStreetMap:

```bash
python pull_campus_graph.py
```

Optional arguments:

```bash
python pull_campus_graph.py --mode point --dist 700
python pull_campus_graph.py --mode place
```

This writes the GraphML, GeoJSON, annotated segment CSV, validation report, and campus PNG to `data/processed/`.

To refresh the cached campus building locations:

```bash
python neu_buildings.py
```

The building list is saved to `data/processed/neu_buildings.json`. It can also be edited manually with entries containing `name`, `lat`, and `lon`.

## Command-Line Examples

Run both routing profiles and a closure example:

```bash
python campus_search.py
python campus_search.py --start 123 --goal 456
```

Run the separate Husky Card access demonstration:

```bash
python husky_card_demo.py
```

Check current campus-area weather:

```bash
python weather_demo.py
```

Create static and interactive visualizations:

```bash
python visualize_graph.py
python visualize_graph.py --route --map campus --start 200 --goal 219 --profile step_free
python visualize_graph.py --route --map husky --start Dorm --goal Library --card 009876543 --hour 23
```

The visualization script writes PNG and HTML files to `data/processed/`.

## Routing Profiles

| Profile | Behavior |
|---|---|
| `fastest` | Minimizes edge length |
| `step_free` | Blocks edges identified as stairs |

Closures are accepted through the profile and browser components. The existing `data/closures.json` file contains example closure records.

## Repository Contents

| Path | Purpose |
|---|---|
| `algorithms.py` | A*, weighted A*, BFS, D* Lite, and graph search helpers |
| `profiles.py` | Routing cost functions and segment closure handling |
| `campus_search.py` | Command-line campus profile and closure demo |
| `pull_campus_graph.py` | OpenStreetMap download, graph cleaning, and export |
| `neu_buildings.py` | Campus building discovery and coordinate cache |
| `web_app.py` | Generates the browser route-finder page |
| `route_finder_template.html` | Browser UI and JavaScript search implementations |
| `visualize_graph.py` | PNG maps, route comparisons, and Folium maps |
| `husky_card_demo.py` | Small Husky Card access and route demo |
| `weather_demo.py` | Open-Meteo weather lookup |
| `data/closures.json` | Example closure records |
| `data/processed/` | Downloaded graph and generated application outputs |
| `Research Paper/` | Reference PDFs for A* and incremental search algorithms |

## Reference Papers

The `Research Paper/` directory contains background material for:

- A* search
- D* Lite
- Lifelong Planning A*
