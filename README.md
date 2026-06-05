# tc-frequency-simulator

**Exploratory analysis of the Île-de-France public transport network using GTFS open data.**

This project investigates temporal and spatial patterns of scheduled transport activity across the Paris region — and uses Metro Lines 1 and 4 as case studies to detect whether a major urban event (Solidays 2026) leaves a measurable footprint in the official scheduled data.

---

## Key findings

- The Île-de-France network comprises **2,010 lines**, **36,066 stops**, and **8.7 million scheduled departures** over the June 2026 period.
- **Metro and RER** show sharp commuter peaks at 8am and 6pm; **bus and tram** maintain a flatter, more continuous service throughout the day — reflecting their broader ridership base.
- High-frequency stops cluster in central Paris, with activity corridors radiating outward along major metro and RER axes.
- **No detectable service adjustment** was found for Solidays 2026 on Metro Line 4, Metro Line 1, or western Paris Noctilien routes — suggesting IDFM relies on existing network capacity to absorb festival demand, or that reinforcements are handled through private event shuttles not captured in GTFS data.
- This highlights a fundamental **limitation of GTFS for event impact assessment**: scheduled data cannot capture real-time operational adjustments or private transport provision.

---

## Data sources

| Dataset | Source | Format |
|---------|--------|--------|
| GTFS scheduled timetables (Jun–Jul 2026) | [transport.data.gouv.fr](https://transport.data.gouv.fr/datasets/reseau-urbain-et-interurbain-dile-de-france-mobilites) | GTFS (.zip) |
| Transit line geometries | [data.iledefrance-mobilites.fr](https://data.iledefrance-mobilites.fr) | GeoJSON |

> Data files are not included in this repository (too large). Download them and place them in the `data/` folder before running the notebook.

---

## Project structure

```
tc-frequency-simulator/
├── data/                        # GTFS zip + GeoJSON (not tracked by git)
│   ├── IDFM-gtfs.zip
│   ├── traces-des-lignes-de-transport-en-commun-idfm.geojson
│   ├── map_stops.html           # Interactive stop frequency map
│   ├── map_network.html         # Network lines + stops map
│   ├── map_line4_jenks.html     # Line 4 Jenks classification map
│   ├── map_line4_dynamic.html   # Line 4 hourly slider map (Tuesday)
│   ├── map_line4_comparison.html # Line 4 weekday vs weekend comparison
│   └── map_line1_solidays.html  # Line 1 Solidays impact map
├── exploration.ipynb            # Main analysis notebook
├── .gitignore
└── README.md
```

---

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/lindapop527/tc-frequency-simulator
cd tc-frequency-simulator

# 2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install pandas matplotlib folium networkx jupyter jenkspy

# 4. Download data files and place them in data/

# 5. Open the notebook
jupyter notebook exploration.ipynb
```

---

## Methods

### Data processing
GTFS files are loaded directly from the zip archive using `pandas` and `zipfile`. The `stop_times.txt` file (~8.7M rows) is the core dataset, joined to `trips.txt` and `routes.txt` to associate each departure with a transport mode and line.

### Temporal analysis
Departure hours are extracted from the `HH:MM:SS` format of GTFS timestamps. Hours > 23 correspond to post-midnight services encoded in GTFS convention (e.g. 25:00 = 01:00 the next day) and are handled explicitly in the Noctilien analysis.

### Spatial visualisation
Stop-level frequencies are normalised using a **log1p transformation** to account for the highly skewed distribution of departures across the network. Stops are then classified using **Jenks Natural Breaks** — the standard cartographic classification method used in GIS software — rather than arbitrary equal-interval thresholds.

### Event impact analysis
Three reference days are compared: Tuesday June 9 (regular weekday), Saturday June 13 (regular weekend), and Saturday June 27 (Solidays festival weekend). Service is filtered using `calendar.txt` and `calendar_dates.txt` to correctly handle exceptions.

---

## Limitations & future work

- **GTFS is forward-planned**: last-minute frequency increases on event days are not captured in scheduled data.
- **No passenger counts**: departure frequency is a supply-side proxy. Validated ridership data (AFC/fare gate counts) would be needed to measure actual demand.
- **Direction 0 only**: analyses focus on one direction per line to reduce data volume. Both directions are approximately symmetric (~99% balance on Line 4).
- **Future work**: integrate AFC data, extend to RER C (direct Longchamp access), and compare multiple event weekends to isolate systematic patterns.

---

## Stack

`Python 3.14` · `pandas` · `matplotlib` · `folium` · `networkx` · `jenkspy` · `Jupyter`

---

*Data: Île-de-France Mobilités open data — Licence ODbL*

