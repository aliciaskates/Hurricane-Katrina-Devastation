# Hurricane-Katrina-Devastation
For CS7910 - Analytics Project 1. Hurricane Katrina Machine Learning Project Methodology is based off of the Algae Case Study in Data Mining with R: Learning with Case Studies (2nd ed.) by Luís Torgo. Markdown cells reference corresponding chapters.

* **Question:** was Katrina's toll caused by the **storm** (wind, pressure, rain) or by **where it hit** (elevation, population)?
* **Data:** the **50 hurricanes** that hit the US mainland at hurricane strength, 1996 to 2025.
* **Method:** Torgo, *Data Mining with R*, Ch. 3 and the Ch. 4 case study (Predicting Algae Blooms).

**Variables**

| Role | Variable | Meaning |
|---|---|---|
| Target | `TOTAL_CASUALTIES` | deaths + injuries |
| Target | `TOTAL_DAMAGE_USD` | property + crop damage, 2024 dollars |
| Predictor | `MAX_WIND_KT` | peak wind over the storm's life (knots) |
| Predictor | `MIN_PRESSURE_MB` | lowest pressure over the storm's life (lower = stronger) |
| Predictor | `LANDFALL_WIND_KT` | wind at US landfall (knots) |
| Predictor | `RAINFALL_MAX_MM` | storm-total rainfall over US land (mm) |
| Predictor | `LANDFALL_ELEVATION_M` | ground elevation at landfall (m) |
| Predictor | `CITY_POP` | population of the largest city within 150 km |
| Predictor | `CITY_PCT_BELOW_SEA_LEVEL` | % of that city below sea level |

**Data sources**

| Source | Provides |
|---|---|
| NOAA Storm Events Database | deaths, injuries, damage |
| IBTrACS (includes NHC's HURDAT2) | tracks, wind, pressure, landfall points |
| USGS Elevation Point Query Service | elevation at landfall and across each city |
| US top-1,000 cities (~2013 Census) | city population and location |
| Open-Meteo (ERA5 reanalysis) | daily rainfall along each track |
| Consumer Price Index (BLS, via FRED) | inflation adjustment |

**Notebook map**

| Part | Section | Step | Book |
|---|---|---|---|
| 1 | 1 to 6 | Data collection | 3.2, 4.3 |
| 1 | 7 | Data description | 4.2 |
| 1 | 8 | Unknown values, final table | 4.5 |
| 2 | 9 | Transforming variables | 3.3.2 |
| 2 | 10 | Visualization | 4.4 |
| 2 | 11 | Diagnostic analysis | 4.4 |
| 2 | 12 | Neural networks | 3.4.5.4 |
| 2 | 13 | Random forests | 3.4.5.5, 4.7 |
| 2 | 14 | Support vector machines | 3.4.5.3, 4.7 |
| 2 | 15 | Comparing model types | 4.7 |
| 2 | 16 | Predictions and predictive analysis | 4.8 |
| 2 | 17 | Summary | 4.9 |

* **Part 1** downloads and prepares the data (about 15 minutes) and saves `hurricane.csv`. 
* **Part 2** starts from that file (about 5 minutes). See the *Start here* cell.

