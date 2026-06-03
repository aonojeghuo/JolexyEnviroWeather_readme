# JolexyEnviroWeather: Advanced Hydrometeorological Dashboard

## Overview
**JolexyEnviroWeather** is a high-performance, interactive web application developed by **Jolexy Environmental**. Designed as a technical showcase, this dashboard demonstrates our firm's advanced capabilities in geospatial analytics, live API integration, and environmental data synthesis.

By seamlessly unifying real-time meteorological forecasting, hydrometric telemetry, and continuous wildfire risk modeling into a single intuitive interface, this application reflects Jolexy Environmental's commitment to building robust, data-driven solutions for complex environmental monitoring challenges. 

## Technical Capabilities Demonstrated

* **Automated Data Pipelines:** Integrates the Open-Meteo API to stitch together 7 days of historical observations and a 3-day forecast window, programmatically categorizing weather conditions using standardized WMO codes.
* **Live Hydrometric Integration:** Tracks real-time and historical daily streamflow data (`m³/s`) sourced directly from Alberta Rivers telemetry networks, demonstrating resilient data handling even during remote sensor downtime.
* **Dynamic Wildfire Risk Modeling:** Features live Fire Weather Index (FWI) mapping and numerical data sourced via Web Map Services (WMS) from Natural Resources Canada (NRCan CWFIS), color-coded to official risk thresholds.
* **Active Alerting Systems:** Pings the Environment and Climate Change Canada (ECCC) MSC GeoMet API to extract and flag active severe weather alerts directly within the interactive data tables.
* **Advanced Spatial Visualization:** Utilizes Leaflet to render interactive maps equipped with official government WMS basemaps (Alberta Provincial Base Map and NRCan CBMT), ensuring highly accurate administrative boundaries and reliable map projections (EPSG:3400).
* **Interactive Analytics:** Features responsive `Plotly` charting for deep-dive analysis into precipitation envelopes, temperature ranges, and wind speed maximums.

## Technical Stack

* **Framework:** R, Shiny, `bslib` (Flatly theme)
* **Geospatial & Mapping:** `leaflet`, `sf`
* **Data Visualization:** `plotly`, `ggplot2`, `DT` (DataTables)
* **Data Acquisition:** `httr2` (REST APIs), `tidyhydat` (HYDAT database extraction), `cffdrs` (fire weather modeling)

## Data Attribution

* **Weather Observations & Forecasts:** Open-Meteo
* **Streamflow Telemetry:** Alberta Rivers (via HYDAT)
* **Fire Weather Index:** Natural Resources Canada (NRCan CWFIS)
* **Severe Weather Alerts:** Environment and Climate Change Canada (ECCC MSC GeoMet API)

## About Jolexy Environmental

**Jolexy Environmental** is an Edmonton-based consulting firm specializing in applied spatial data science, earth observation, and environmental risk intelligence. Led by principal consultants Ajoke and Alex, we engineer dynamic, state-of-the-art decision-support systems—like the JolexyEnviroWeather dashboard—to help organizations navigate complex environmental challenges.

Whether conducting rigorous Hazard, Risk, and Vulnerability Assessments (HRVA), leveraging GeoAI for climate monitoring, or building bespoke visual analytics tools, we transform massive spatial datasets into actionable, science-based insights. 

**Learn More:** [jolexyenviro.com](https://jolexyenviro.com/)
