# Fireline: Global Wildfire Intelligence Platform

Harmonized multi-sensor satellite fire monitoring and burning activity calendar built for the **2026 NASA Space Apps Challenge** ("Harmonization of MODIS and VIIRS Hot Spots").

Fireline transforms raw NASA FIRMS active-fire detections from **MODIS** (Terra/Aqua, 1 km) and **VIIRS** (Suomi-NPP, NOAA-20, NOAA-21, 375 m) into an interactive, dual-map web platform covering **200 countries/territories**, **887 administrative subdivisions**, and **8 years of observations (2018-2025)**.

---

## Highlights & Numbers

| Metric | Value |
| --- | --- |
| Geographic Coverage | 200 countries and territories |
| Administrative Subdivisions | 887 state, province, and regional boundaries |
| Time Range | 2018-2025 (8 years, 96 monthly intervals) |
| Mapped Hotspot Detections | 663,198 active fire points in `public/global_country_analytics.json` |
| Satellite Instruments | MODIS (Terra, Aqua) and VIIRS (Suomi-NPP, NOAA-20, NOAA-21) |
| Data Processing | Out-of-core DuckDB streaming pipeline (`pipeline/harmonize.py`) |
| Frontend Stack | React 19, Vite 8, MapLibre GL 6 |

---

## Key Features

- **Decoupled Dual-Map Architecture**:
  - **Upper National Map**: Nationwide overview with independent Year (2018-2025), Month, and Sensor (`Both`, `VIIRS`, `MODIS`) filters.
  - **Lower Regional Deep-Dive Map**: Independent viewport filtered by administrative subdivision (state/province) and custom Start/End month-year spans across 2018-2025 without resetting the national map.
- **Interactive Burning Activity Calendar**:
  - Year-by-month thermal heatmap matrix (YlOrRd ramp) where clicking any cell isolates that specific month on the national map.
- **Combustion Thermal Color Scale**:
  - Active fire dots scaled by Fire Radiative Power (FRP, in MW): pale lemon yellow (low/smoldering), golden yellow (moderate agricultural clearings), amber orange (brush/woodland burns), vermilion (severe crown fires), and deep crimson (extreme wildfires).
- **Dynamic Analytical Cards (National and Regional)**:
  - **Burning Pattern**: Identifies the top 3 peak burning months and calculates their share of total fire volume.
  - **Year Comparison**: 8-year annual sparkline bars with clickable year filtering and year-over-year change percentage.
  - **Fire Strength**: Stacked energy spectrum breaking detections into Small & Crop (<25 MW), Medium Brush (25-100 MW), and Large Emergency Wildfires (>100 MW).
- **Side-by-Side Fire Comparison Drawer**:
  - Click any fire dot on either map to pin it with reverse-geocoded location name (via OpenStreetMap Nominatim), date, coordinates (N/S, E/W), FRP (MW), and sensor instrument.
  - Export pinned fires to CSV.
- **Reporting & Data Export**:
  - Export filtered national or regional hotspots to RFC-compliant CSV.
  - Generate printable 1-page National or 2-section National + Regional PDF Incident Briefings featuring a live WebGL map snapshot (with vector SVG fallback), peak month rankings, annual comparisons, top high-heat fires, and operational guidance.
- **Responsive Light & Dark Themes**:
  - Synchronizes UI colors and CartoDB basemaps (`Positron` light / `Dark Matter` dark) with automatic resize handling via `ResizeObserver`.

---

## Architecture

```mermaid
flowchart LR
  A["NASA FIRMS Bulk CSVs<br/>(MODIS + VIIRS)"] --> B["DuckDB Out-of-Core Pipeline<br/>(pipeline/harmonize.py)"]
  B --> C["Schema Normalization &<br/>Confidence Filtering"]
  C --> D["0.05 deg Grid +<br/>Cell-Day Deduplication"]
  D --> E["Pre-Aggregated JSON<br/>(public/*.json)"]
  E --> F["React 19 + Vite 8 Client"]
  F --> G["National MapLibre Map &<br/>Activity Calendar"]
  F --> H["Regional MapLibre Map &<br/>Custom Range Hub"]
  F --> I["Comparison Drawer,<br/>CSV & PDF Reports"]
```

For full technical details, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Project Structure

```text
Fireline/
├── public/
│   ├── global_country_analytics.json   # Pre-aggregated 8-year dataset (200 countries, 663,198 hotspots)
│   ├── country_subdivisions.json       # 887 administrative subdivision bounding boxes (201 country keys)
│   ├── analytics_data.json             # Core aggregated indices
│   ├── multi_country_fires.json        # Multi-country fire summary dataset
│   ├── multi_year_analytics.json       # Multi-year analytics summary dataset
│   └── favicon.svg                     # Application branding icon
├── src/
│   ├── main.jsx                        # React 19 UI, dual MapLibre maps, analytics engine, CSV/PDF export
│   └── style.css                       # Responsive Light/Dark theme styles and mobile layouts
├── pipeline/
│   └── harmonize.py                    # DuckDB streaming pipeline for raw NASA FIRMS CSV archives
├── resources/
│   └── challenge_prompt.txt            # NASA Space Apps challenge prompt reference
├── index.html                          # Application entry HTML
├── package.json                        # Scripts and dependencies
├── vite.config.js                      # Vite 8 build configuration
├── .env.example                        # Optional environment variable template
├── ARCHITECTURE.md                     # Technical architecture and rendering design
├── DATA_PROCESSING.md                  # Bulk CSV ingestion, harmonization, and output policy
├── SUBMISSION.md                       # NASA Space Apps submission brief
├── MANUAL.md                           # Detailed harmonization method and pipeline manual
└── README.md                           # Primary repository overview
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+ (tested with Node 24)
- **Python** 3.10+ and **DuckDB** (only required if re-running the data ingestion pipeline)

### Run the Web Application

1. Clone the repository:
   ```bash
   git clone https://github.com/nithyashree-d-n/Fireline.git
   cd Fireline
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the local development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

4. Build for production:
   ```bash
   npm run build
   ```

5. Preview the production build locally:
   ```bash
   npm run preview
   ```

### Optional: Run the Data Ingestion Pipeline

Place raw NASA FIRMS bulk `.csv` archives in `data/`, install DuckDB, and run:

```bash
pip install duckdb
npm run pipeline
```

For full pipeline options (`--input`, `--output`, `--min-confidence`, `--memory-limit`), see [DATA_PROCESSING.md](DATA_PROCESSING.md) and [MANUAL.md](MANUAL.md).

---

## Technology Stack

- **Frontend**: React 19, Vite 8, HTML5 / CSS3 (custom Light & Dark theme variables)
- **Mapping & Cartography**: MapLibre GL JS 6, CartoDB Positron & Dark Matter vector styles
- **Geocoding**: OpenStreetMap Nominatim reverse geocoding (client-side with in-memory caching)
- **Data Engineering**: Python 3.10+, DuckDB (out-of-core SQL processing, Parquet/CSV/JSON export)
- **Reporting**: Client-side RFC-compliant CSV generator and printable HTML-to-PDF briefing engine with WebGL snapshot capture and SVG fallback

---

## Data Attribution & Policies

- **Data Source**: NASA Earthdata FIRMS (Fire Information for Resource Management System) — MODIS (Terra/Aqua) and VIIRS (Suomi-NPP, NOAA-20, NOAA-21).
- **Attribution**: Photo credit: The National Commission on Space Activities of Argentina (CONAE) • Data courtesy of NASA FIRMS.
- **Repository Data Policy**: Raw multi-gigabyte CSV archives, DuckDB databases, and Parquet intermediates are excluded via `.gitignore`.
- **Note on Scope**: Fireline is an exploratory analysis and visualization tool, not an operational emergency alerting service. Always confirm active incidents with official NASA FIRMS feeds and local fire authorities.
