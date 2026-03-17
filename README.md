# Elevation Profile Analyzer

A **web-based GIS tool** for generating and visualizing terrain elevation profiles from Digital Surface Model (DSM) and Digital Terrain Model (DTM) GeoTIFF files. Draw a line across the map and instantly get an interactive elevation cross-section — showing both surface and bare-earth elevations.

Built for mining, civil engineering, and surveying professionals working with UTM-projected raster data.

## Screenshots

<!-- Add screenshots to the /screenshots folder to display them here -->
![Map View with Profile Line](screenshots/map_profile_line.png)
![Elevation Profile Chart](screenshots/elevation_chart.png)
![DSM vs DTM Comparison](screenshots/dsm_dtm_comparison.png)

> _Place your `.png` screenshots in the `screenshots/` folder and update the filenames above._

---

## Features

- **Dual elevation profiles** — View DSM (surface) and DTM (bare earth) simultaneously on the same chart
- **Interactive crosshair** — Hover on the chart to highlight the corresponding location on the map
- **Multiple basemap options** — Street, Satellite, and Terrain views
- **Automatic data boundary display** — Map zooms to the exact coverage area of your GeoTIFF
- **Large file support** — Handles GeoTIFF files hundreds of megabytes in size
- **Local processing** — All elevation calculations stay on your server; no data leaves your machine
- **High precision** — Sub-meter accuracy with ~15m sampling interval along the profile line

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python ASGI server |
| Frontend | Vanilla JavaScript + HTML/CSS |
| Mapping | Leaflet.js |
| Raster I/O | rasterio / GDAL |
| Coordinate Systems | pyproj (UTM Zone 42N–46N) |

---

## Getting Started

### Prerequisites
- Python 3.9+
- Modern web browser (Chrome, Firefox, Edge)

### Install & Run

```bash
pip install -r requirements.txt
python run_server.py
```

Open the URL shown in terminal output.

---

## How to Use

1. **Upload DSM and DTM files** — Provide both GeoTIFF elevation rasters via the upload panel
2. **View your survey area** — The map auto-zooms to your data's geographic extent
3. **Draw a profile line** — Use the drawing tool to trace across the terrain
4. **Read the chart** — The elevation profile shows both DSM and DTM curves instantly
5. **Toggle layers** — Show/hide DSM or DTM lines to focus on either surface

---

## Data Requirements

| Requirement | Detail |
|-------------|--------|
| File format | GeoTIFF (`.tif`, `.tiff`, `.geotiff`) |
| Coordinate system | UTM Zone 42N–46N (EPSG:32642–32646) |
| Both files required | DSM and DTM must cover the same area and use the same CRS |

---

## Understanding the Output

| Chart Element | Meaning |
|--------------|---------|
| X-axis | Distance along drawn line (meters) |
| Y-axis | Elevation above sea level (meters) |
| Cyan line (DSM) | Surface elevation including buildings and vegetation |
| Red line (DTM) | Bare-earth ground elevation |
| Gap between lines | Height of surface features (trees, structures) |

---

## Project Structure

```
Elevation-Profile-Analyzer/
├── server.py           # ASGI backend server
├── asgi_config.py      # Server configuration
├── run_server.py       # Startup script
├── app.js              # Frontend application logic
├── index.html          # Web UI
├── style.css           # Styling
├── requirements.txt    # Python dependencies
├── Documentation/      # Technical docs & startup guide
├── screenshots/        # Project screenshots (portfolio)
└── README.md
```

---

## License

Internal project — InstaDigIN / UTCL.

---

> **Note:** This repository is a portfolio showcase. Source code is proprietary (InstaDigIN / UTCL internal project). For inquiries, reach out via [planwithdata.github.io](https://planwithdata.github.io).
