# JolexyEnviroWeather: Advanced Hydrometeorological Dashboard

## Overview
**JolexyEnviroWeather** is a high-performance, interactive web application developed by **Jolexy Environmental Services**. Designed as a technical showcase, this dashboard demonstrates our firm's advanced capabilities in geospatial analytics, live API integration, and environmental data synthesis.

By seamlessly unifying real-time meteorological forecasting, hydrometric telemetry, and continuous wildfire risk modeling into a single intuitive interface, this application reflects our commitment to building robust, data-driven solutions for complex environmental monitoring challenges. 

## Technical Capabilities Demonstrated

*   **Dual Automated Data Pipelines:** The architecture integrates both the Open-Meteo Weather and Air Quality APIs to seamlessly stitch together 7 days of historical observations and a 3-day forecast window. This pipeline programmatically categorizes weather conditions using standardized WMO codes and delivers continuous, modeled atmospheric data (US AQI and PM2.5) across all coordinates.
*   **Live Hydrometric Integration:** The system tracks real-time streamflow metrics (m³/s) sourced directly from Alberta Rivers telemetry networks via `tidyhydat::realtime_ws()`. By bypassing standard CSV pathways, it ensures resilient data handling and zero dashboard downtime even during remote physical sensor maintenance.
*   **Dynamic Fire & Thermal Stress Modeling:** The mapping interface displays a live Fire Weather Index (FWI) layer sourced via Web Map Services (WMS) from Natural Resources Canada (NRCan CWFIS). Concurrently, the server calculates local Humidex values on the fly using a vectorized Environment Canada vapor pressure formula, color-coding both indices to official hazard thresholds.
*   **Active Environmental Alerting Systems:** The application queries the Environment and Climate Change Canada (ECCC) MSC GeoMet API to extract and flag active severe weather alerts. It cross-references incoming text strings against community location vectors to embed responsive alert pills directly within the data matrix, allowing users to trigger deep-dive modal windows.
*   **Natively Embedded Air Quality Analytics:** Powered by European CAMS satellite modeling, the dashboard features a robust, data-driven table matrix that extracts live US AQI and PM2.5 (µg/m³) concentrations for 100% of defined locations. Cell blocks are dynamically formatted to match official air quality risk categories (Good, Moderate, Unhealthy, Hazardous) using a custom DT styling architecture.
*   **Advanced Spatial Visualization:** The user interface features an interactive Leaflet map centered on Alberta with dynamic layer toggling and automated legend injection. It supports responsive, keyless basemaps and viewport configuration optimized for regional monitoring.
*   **Interactive Predictive Analytics:** The lower dashboard panel utilizes responsive Plotly charting configured with a sleek, global *Inter* typography scheme. This provides clean data visualizations into 10-day precipitation envelopes, temperature ranges, and wind speed horizons for any community selected from the dynamic control panel.

## Technical Stack

* **Framework:** R, Shiny, `bslib` (Yeti theme, Inter font)
* **Geospatial & Mapping:** `leaflet`, `sf`
* **Data Visualization:** `plotly`, `ggplot2`, `DT` (DataTables)
* **Data Acquisition:** `httr2` (REST APIs), `tidyhydat` (HYDAT database extraction), `cffdrs` (fire weather modeling)

## Data Attribution

* **Weather Observations & Forecasts:** Open-Meteo Weather API
* **Air Quality & PM2.5 Modeling:** Open-Meteo Air Quality API (European CAMS)
* **Streamflow Telemetry:** Alberta Rivers (via HYDAT)
* **Fire Weather Index:** Natural Resources Canada (NRCan CWFIS)
* **Severe Weather Alerts:** Environment and Climate Change Canada (ECCC MSC GeoMet API)

## About Jolexy Environmental Services

**Jolexy Environmental Services** is an Edmonton-based geospatial and ecological analytics firm specializing in spatial data science, remote sensing, and GeoAI. Led by Principal Consultant Ajoke R. Onojeghuo, PhD, alongside a collaborative network of subject matter experts, the firm provides rigorous, evidence-based analysis for complex environmental challenges.

Our work combines satellite data, climate projections, real-time environmental indicators, and spatial risk modeling to help organizations understand changing conditions and their implications for people, infrastructure, and ecosystems. We support clients who require defensible, data-driven insight for HRVAs, emergency planning, and climate adaptation. Furthermore, our firm aligns its work with the Sendai Gender Action Plan (GAP), ensuring that our environmental strategies and risk assessments are inclusive and gender-responsive.

Whether assessing exposure, modeling cascading impacts, or translating technical findings for mixed audiences, Jolexy Environmental Services delivers the analytical depth and practical clarity needed to strengthen community resilience and inform strategic decision-making.

**Learn More:** [jolexyenviro.com](https://jolexyenviro.com/)
