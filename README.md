# tc-frequency-simulator

**Exploratory analysis of the Île-de-France public transport network using GTFS open data.**

This project investigates temporal and spatial patterns of scheduled transport activity across the Paris region, and uses Metro Lines 1 and 4 as case studies to detect whether a major urban event (Solidays 2026) leaves a measurable footprint in the official scheduled data.

## Key findings

- The Île-de-France network comprises **2,010 lines**, **36,066 stops**, and **8.7 million scheduled departures** over the June 2026 period.
- **Metro and RER** show sharp commuter peaks at 8am and 6pm; **bus and tram** maintain a flatter, more continuous service throughout the day, reflecting their broader ridership base.
- High-frequency stops cluster in central Paris, with activity corridors radiating outward along major metro and RER axes.
- **No detectable service adjustment** was found for Solidays 2026 on Metro Line 4, Metro Line 1, or western Paris Noctilien routes, suggesting IDFM relies on existing network capacity to absorb festival demand, or that reinforcements are handled through private event shuttles not captured in GTFS data.
- This highlights a fundamental **limitation of GTFS for event impact assessment**: scheduled data cannot capture real-time operational adjustments or private transport provision.

## Data sources

| Dataset | Source | Format |
|---------|--------|--------|
| GTFS scheduled timetables (Jun–Jul 2026) | [transport.data.gouv.fr](https://transport.data.gouv.fr/datasets/reseau-urbain-et-interurbain-dile-de-france-mobilites) | GTFS (.zip) |
| Transit line geometries | [data.iledefrance-mobilites.fr](https://data.iledefrance-mobilites.fr) | GeoJSON |

Data files are not included in this repository due to their size. Download them and place them in the `data/` folder before running the notebook.

## Project structure

```
tc-frequency-simulator/
├── data/                        # GTFS zip + GeoJSON (not tracked by git)
│   ├── IDFM-gtfs.zip
│   ├── traces-des-lignes-de-transport-en-commun-idfm.geojson
│   ├── map_stops.html
│   ├── map_network.html
│   ├── map_line4_jenks.html
│   ├── map_line4_dynamic.html
│   ├── map_line4_comparison.html
│   └── map_line1_solidays.html
├── image/
│   ├── line4_map.png
│   └── line1_map.png
├── exploration.ipynb
├── .gitignore
└── README.md
```

## How to run

```bash
git clone https://github.com/lindapop527/tc-frequency-simulator
cd tc-frequency-simulator

python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

pip install pandas matplotlib folium networkx jupyter jenkspy
```

Download the data files and place them in `data/`, then open `exploration.ipynb` in VS Code or Jupyter.

## Methods

GTFS files are loaded directly from the zip archive using `pandas`. The `stop_times.txt` file (~8.7M rows) is the core dataset, joined to `trips.txt` and `routes.txt` to associate each departure with a transport mode and line.

Departure hours are extracted from the `HH:MM:SS` format of GTFS timestamps. Hours above 23 correspond to post-midnight services encoded in GTFS convention (e.g. 25:00 = 01:00 the next day) and are handled explicitly in the Noctilien analysis.

Stop-level frequencies are normalised using a **log1p transformation** to account for the highly skewed distribution of departures. Stops are then classified using **Jenks Natural Breaks**, the standard cartographic classification method used in GIS software, rather than arbitrary equal-interval thresholds.

Three reference days are compared: Tuesday June 9 (regular weekday), Saturday June 13 (regular weekend), and Saturday June 27 (Solidays festival weekend). Service is filtered using `calendar.txt` and `calendar_dates.txt` to correctly handle exceptions.

## Limitations and future work

GTFS is forward-planned, so last-minute frequency increases on event days are not captured in scheduled data. Without passenger counts, departure frequency is a supply-side proxy only. Validated ridership data (AFC/fare gate counts) would be needed to measure actual demand. Future work could integrate AFC data, extend the analysis to RER C (direct Longchamp access), and compare multiple event weekends to isolate systematic patterns.

## Stack

`Python 3.14` · `pandas` · `matplotlib` · `folium` · `networkx` · `jenkspy` · `Jupyter`

*Data: Île-de-France Mobilités open data — Licence ODbL*