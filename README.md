# EV Charging Infrastructure Accessibility Analytics

### A Nationwide Geospatial Data Engineering & Analytics Platform

**M.S. Data Science Capstone | Rochester Institute of Technology | 2026**

**Author:** Jay Casey

**Technologies:** PostgreSQL, PostGIS, Python, FastAPI, React,
Leaflet, Docker, GeoPandas, SQLAlchemy, Google Gemini API

---

## Project Overview

As electric vehicle adoption accelerates across the United States,
understanding the accessibility and distribution of public charging
infrastructure is increasingly important.

This project addresses that challenge by developing an end-to-end
**geospatial analytics platform** capable of processing, querying,
and visualizing nationwide EV charging infrastructure.

The platform integrates over **91,000 public charging stations**
with **84,000 U.S. Census tracts**, enabling spatial analysis of
charging availability, infrastructure capacity, and geographic
accessibility.

Beyond visualization, the project focuses on three core engineering
challenges:

1. Designing scalable spatial database architectures.
2. Optimizing geospatial queries for interactive analytics.
3. Identifying geographic disparities in charging infrastructure.

The result is a containerized application combining spatial
database engineering, automated ETL pipelines, REST APIs,
interactive mapping, and LLM-powered natural-language queries.

---

## Key Achievements

| Metric | Result |
|--------|--------|
| EV Charging Stations Integrated | 91,071 |
| U.S. Census Tracts Analyzed | 84,415 |
| Spatial Radius Query Improvement | **136.5× faster** |
| National Spatial Aggregation Improvement | **28× faster** |
| Nearest-Neighbor Query Execution | **0.113 ms** |
| Radius Query Latency Reduction | **99.3%** |
| National Aggregation Latency Reduction | **96.4%** |

These improvements were achieved through spatial indexing,
query optimization, and precomputed materialized views.

---

## System Architecture

The platform follows a containerized, multi-service architecture.

### Data Sources

**National Laboratory of the Rockies (NLR)**
- Public EV charging station locations
- Charging connector information
- Station operating characteristics
- Estimated charging capacity

**U.S. Census Bureau**
- TIGER/Line Census tract boundaries
- American Community Survey population estimates
- Geographic and demographic attributes

### Data Processing

Automated Python ETL pipelines:

1. Extract charging station and Census data.
2. Validate coordinates and geographic identifiers.
3. Transform records into standardized spatial geometries.
4. Load data into PostgreSQL/PostGIS.
5. Create spatial indexes and materialized views.
6. Refresh analytical datasets.

### Application Architecture

**Database Layer**
- PostgreSQL 15
- PostGIS 3.4
- GiST spatial indexing
- Materialized views

**Backend Layer**
- Python 3.11
- FastAPI
- SQLAlchemy
- GeoPandas
- REST API endpoints

**Frontend Layer**
- React 18
- Leaflet
- HTML5 Canvas
- Interactive geospatial dashboards

**Infrastructure**
- Docker
- Docker Compose
- Containerized services

**AI Integration**
- Google Gemini 2.5 Flash
- Natural-Language-to-SQL
- Structured response validation
- Read-only SQL enforcement

---

## Spatial Database Engineering

The database integrates two primary geospatial datasets.

### EV Charging Stations

**91,071 public charging locations**

Stored attributes include:

- Station identifiers
- Geographic coordinates
- Charging connector types
- Available charging ports
- Estimated charging capacity
- Operational metadata
- Geographic point geometries

Spatial representation:

`GEOMETRY(Point, 4326)`

### U.S. Census Tracts

**84,415 geographic boundaries**

Stored attributes include:

- Census GEOID
- State and county identifiers
- Population estimates
- Land area
- Geographic multipolygon boundaries

Spatial representation:

`GEOMETRY(MultiPolygon, 4326)`

### Materialized Accessibility Analytics

A precomputed materialized view aggregates charging infrastructure
at the Census tract level.

The resulting dataset supports analysis of:

- Charging station availability
- DC Fast Charging accessibility
- Installed charging capacity
- Population-adjusted infrastructure distribution
- Regional charging infrastructure disparities

---

## Spatial Query Performance Optimization

One of the primary objectives was evaluating how spatial database
optimization techniques improve query execution performance.

Three benchmarking experiments were conducted using PostgreSQL's
`EXPLAIN (ANALYZE, BUFFERS)`.

### 1. Functional GiST Indexing

A 10 km radius search was benchmarked using PostGIS.

**Before Optimization:** 348.611 ms

**After Optimization:** 2.553 ms

**Performance Improvement: 136.5× faster**

**Latency Reduction: 99.3%**

The optimization used a functional GiST index matching the
geography expression used by the query.

```sql
CREATE INDEX idx_charging_stations_geog_gist
ON charging_stations
USING GIST ((geom::geography));
```

This eliminated the expensive sequential scan and enabled
index-assisted spatial filtering.

### 2. k-Nearest Neighbor Queries

Implemented index-assisted nearest-neighbor searches using
PostGIS distance operators.

**GiST Execution Time:** 0.113 ms

**SP-GiST Execution Time:** 0.121 ms

GiST was selected as the primary production indexing strategy
because of its broader compatibility with the platform's
spatial data types.

### 3. Materialized View Optimization

National spatial aggregation was benchmarked across all
84,415 Census tracts.

**Traditional Spatial Join:** 3,514.267 ms

**Materialized View Query:** 125.530 ms

**Performance Improvement: 28× faster**

**Latency Reduction: 96.4%**

Precomputing spatial relationships substantially improved
analytical query responsiveness.

### Benchmark Summary

| Operation | Baseline | Optimized | Improvement |
|-----------|----------|-----------|-------------|
| 10 km Radius Search | 348.611 ms | 2.553 ms | 136.5× |
| National Spatial Aggregation | 3,514.267 ms | 125.530 ms | 28× |
| k-NN Search (GiST) | N/A | 0.113 ms | Sub-millisecond |

*Results represent measured execution times from the capstone
benchmark environment and are not general performance guarantees.*

---

## Interactive Geospatial Dashboard

The application includes an interactive React and Leaflet
dashboard designed for nationwide infrastructure exploration.

### Features

**National Charging Station Map**
- Interactive charging station visualization
- Geographic filtering
- Charging infrastructure exploration
- Location-based station discovery

**Dynamic Analytics**
- Visible charging station counts
- DC Fast Charging share
- Estimated installed power capacity
- Average charging capacity per station
- Regional infrastructure comparisons

**High-Performance Rendering**

A custom HTML5 Canvas rendering layer was implemented to
efficiently display large volumes of charging stations.

Rather than rendering thousands of individual DOM elements,
the application uses batched Canvas rendering to improve
interactive map responsiveness.

---

## AI-Powered Spatial Queries

The platform integrates **Google Gemini 2.5 Flash** to enable
natural-language interaction with the spatial database.

Users can describe geographic questions without manually
writing complex PostGIS queries.

### Example Questions

- Find charging stations within 10 km of a location.
- Identify the nearest charging stations.
- Compare charging infrastructure across states.
- Find Census tracts with limited charging availability.

### Technical Implementation

The natural-language query interface combines:

- Gemini API integration
- Structured JSON response validation
- Text-to-PostGIS query generation
- SQL sanitization
- Read-only query enforcement

This architecture allows natural-language analytics while
restricting generated queries from modifying database records.

---

## Research Findings

Nationwide analysis revealed significant geographic disparities
in public EV charging infrastructure.

### National Results

**67.93% of U.S. Census tracts contained zero public EV
charging stations within their geographic boundaries.**

**87.61% of Census tracts lacked DC Fast Charging infrastructure.**

These results highlight the uneven geographic distribution
of charging infrastructure.

### Regional Disparities

| State | Census Tracts Without Stations |
|-------|-------------------------------|
| Louisiana | 85.81% |
| Mississippi | 84.97% |
| Kentucky | 80.02% |
| Alabama | 79.40% |
| Oklahoma | 79.17% |

The analysis identified particularly limited geographic coverage
across portions of the Deep South and rural United States.

### Important Interpretation

A Census tract containing zero charging stations does not
necessarily mean residents lack access to nearby chargers.

Charging stations located outside tract boundaries may still
be accessible.

The results measure infrastructure distribution within
administrative geographic boundaries rather than actual
driving-time accessibility.

---

## Research Objectives

The capstone investigated three primary research questions.

### RQ1: Spatial Database Architecture

How can spatial database technologies improve the storage,
retrieval, and analysis of nationwide EV charging infrastructure?

### RQ2: Query Optimization

What impact do spatial indexing and query optimization
techniques have on geospatial analytical performance?

### RQ3: Infrastructure Accessibility

How effectively is public EV charging infrastructure
distributed across the United States, and which regions
appear underserved?

---

## Future Improvements

Potential extensions include:

**Road-Network Accessibility**
- Integrate OpenStreetMap roadway data.
- Implement pgRouting.
- Evaluate charging accessibility using driving time.

**Advanced Accessibility Modeling**
- Implement Two-Step Floating Catchment Area analysis.
- Evaluate infrastructure coverage across geographic boundaries.
- Incorporate population-adjusted accessibility metrics.

**Real-Time Infrastructure Monitoring**
- Integrate charging station availability data.
- Track operational status and utilization.
- Evaluate charging infrastructure reliability.

**Expanded AI Analytics**
- Improve natural-language spatial query capabilities.
- Extend query validation and evaluation.
- Support more complex geographic analytics.

---

## Data Sources

- [Alternative Fuels Data Center](https://afdc.energy.gov/fuels/electricity-stations)
- [National Laboratory of the Rockies Developer Network](https://developer.nlr.gov/docs/transportation/alt-fuel-stations-v1/all/)
- [U.S. Census Bureau TIGER/Line](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)
- [American Community Survey](https://api.census.gov/data/2023/acs/acs5)

---

## Author

**Jay Casey**

M.S. Data Science  
Rochester Institute of Technology

Specializing in:

- Data Engineering
- Database Architecture
- Geospatial Analytics
- SQL Query Optimization
- Applied AI & LLM Integration

**GitHub:** [JayCaseyAnalyst](https://github.com/JayCaseyAnalyst)

**Email:** [Jay.W.Casey@gmail.com](mailto:Jay.W.Casey@gmail.com)

---

### Project Summary

This project demonstrates how modern spatial database
engineering, automated data pipelines, and intelligent
application development can transform large-scale
geographic datasets into actionable infrastructure insights.

**91K+ Charging Stations | 84K+ Census Tracts |
136.5× Faster Spatial Queries | 28× Faster Aggregations**
