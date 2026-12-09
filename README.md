# NEU Campus Pathfinder

Accessible walking routes across Northeastern's Boston campus. The project
builds a walking network from OpenStreetMap, labels each path with features
that decide whether a route is usable — stairs, tunnels, crossings, indoor
corridors, locked doors — and runs A\* over it with a different cost function
per user profile.

## Setup

```
pip install "osmnx>=2.0" networkx matplotlib folium
```

## Running it

**Download map first.** Requires internet.

```
python pull_campus_graph.py
```

Writes the network to `data/processed/`, along with QGIS-readable copies, a
spreadsheet of every path for fieldwork notes, and a validation summary.

**Find routes.**

```
python campus_search.py
```

Routes one trip under both profiles, then closes a path and routes again.
Reports distance, nodes expanded, and runtime.

**Draw the map.**

```
python visualize_graph.py
```

Writes a PNG with each path type in its own colour, and an interactive HTML
map.

**Interactive campus route finder.**

```
python web_app.py
```

Builds and opens the campus map. Shift-click a path to close or reopen it;
D* Lite repairs the current route using the changed paths rather than searching
the whole map again.

**Husky Card demo.**

```
python husky_card_demo.py
```

Separate example on a hand-made map: one trip, five people, different times of
day. Card numbers are stored as hashes.

## Files

- `pull_campus_graph.py` - downloads campus and labels every path.
- `algorithms.py` - A\*, weighted A\*, BFS, D* Lite.
- `profiles.py` - what each kind of traveller cares about, and closed paths.
- `campus_search.py` - runs the searches and reports results.
- `visualize_graph.py` - draws the maps.
- `husky_card_demo.py` - the card access example.
- `weather_demo.py` - fetches weather data from open meteo
- `neu_buildings.py` - list of NEU buildings used by route finder
- `web_app.py` - builds web app and runs in browser

## Reference papers

In `Research Paper/` — A\* paper by Hart, Nilsson and Raphael, *D\* Lite* by Koenig and Likhachev and *Lifelong Planning A\** by Koenig, Likhachev, and Furcy.
