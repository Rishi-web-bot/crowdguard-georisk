# CrowdGuard & GeoRisk Analytics

Client-side spatial risk and crowd safety telemetry dashboard designed to inspect, filter, and export location-risk CSV/Excel logs generated from YOLO/PyTorch crowd detection pipelines.

**Live App:** [https://crowdguard-georisk.vercel.app/](https://crowdguard-georisk.vercel.app/)

## Key Features

- **CSV / Excel Telemetry Import:** Drag-and-drop `.csv`, `.xlsx`, `.xls`, or `.tsv` files with automatic column mapping for Zone ID, Location, Crowd Count, Density, Unattended Baggage flags, and `Risk_Level`.
- **Real-Time KPI Metrics:** Instant calculation of Monitored Zones, High-Risk (Critical) alerts, Medium-Risk watchlist zones, Low-Risk safe zones, and Peak Detected Headcount.
- **Interactive Filtering & Search:** One-click severity filtering (`All`, `High Risk`, `Medium`, `Low`), live text search across sectors, and a visual severity distribution bar.
- **Report Export:** Exports filtered risk views directly to `.xlsx` spreadsheets.

## Classification Thresholds

- **High Risk (Score ≥ 75):** Crowd density > 4.0 persons/m², rapid bottleneck surge, or unattended baggage flagged > 30s.
- **Medium Risk (Score 40–74):** Moderate congestion (2.0–4.0 persons/m²) near transit gates or entry choke points.
- **Low Risk (Score < 40):** Steady pedestrian flow (< 2.0 persons/m²) with zero stationary anomalies.
