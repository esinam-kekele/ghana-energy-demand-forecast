# Data Strategy and Source Selection

## 1. Objective

The objective of this project is to develop and evaluate short-term electricity demand forecasting models using historical Ghanaian electricity demand data and relevant meteorological variables.

Dataset selection will prioritise data authenticity, temporal resolution, historical coverage, completeness, accessibility and reproducibility.

The primary forecasting target is **national electricity system demand, measured in megawatts (MW)**.

## 2. Dataset Selection

The project will prioritise actual historical electricity demand records from the Ghana Grid Company (GRIDCo), with the Energy Commission serving as an alternative source of national electricity statistics and demand data.

### Candidate Data Sources

| Source | Dataset | Temporal Resolution | Coverage | Intended Use |
|---|---|---|---|---|
| GRIDCo | Historical system-load records | Hourly | 2016 and 2018 records referenced in official planning documentation; broader availability to be confirmed | Primary forecasting dataset |
| Energy Commission | Power Peak Load Hourly | Hourly by dataset title; observations and date range pending verification | National; exact period unverified | Alternative primary dataset |
| Ghana Open Data Initiative | Grid Installed Capacity, Dependable Capacity and Peak Load | Annual | 2008–2017 | Historical trend analysis |
| World Bank | National Daily Peak Demand for Electricity | Daily | 2009–2010 | Supplementary daily forecasting experiments |
| Zenodo | Ghana Nodal Demand Profile 2024 | Hourly | 8,760 synthetic observations across 107 network buses | Pipeline development and experimental modelling |

**Source references:**

- [GRIDCo historical load data reference – Ghana Integrated Power System Master Plan](https://www.energycom.gov.gh/)
- [Energy Commission Ghana Energy Database](https://energycom.gov.gh/)
- [Ghana Open Data Initiative](https://data.gov.gh/)
- [World Bank Open Data](https://data.worldbank.org/)
- [Zenodo – Ghana Nodal Demand Profile 2024](https://zenodo.org/)

## 3. Selected Approach

GRIDCo historical hourly system-load data is the preferred primary dataset because it represents actual electricity demand and provides the temporal resolution required for short-term forecasting.

The Energy Commission's Power Peak Load Hourly dataset will be investigated as an alternative, subject to verification of its underlying observations, historical coverage and measurement definitions.

The Zenodo synthetic demand profile will serve as a development dataset where actual historical records are not immediately available. It will allow the data processing and modelling pipeline to be implemented and tested without presenting simulated observations as actual national electricity demand.

Annual and daily peak-demand datasets will be retained for supplementary analysis rather than combined indiscriminately with hourly observations.

## 4. Data Acquisition Requirements

The preferred primary dataset should contain:

| Field | Description |
|---|---|
| timestamp | Date and time of each observation |
| demand_mw | Recorded electricity system demand in megawatts |
| geographic_scope | National system or documented network coverage |
| measurement_type | System load, domestic peak load or another clearly defined measure |
| data_source | Original data provider |
| quality_flag | Missing, corrected or abnormal observations, where available |

The following information must also be established:

- Historical start and end dates.
- Sampling frequency and timestamp conventions.
- Treatment of missing observations.
- Treatment of generation outages and transmission constraints.
- Whether export demand is included.
- Whether the data represents actual demand, metered load or a derived estimate.
- Data ownership, licensing and redistribution permissions.

## 5. Data Quality and Validation

Before model development, the selected dataset will undergo:

1. Timestamp validation and chronological ordering.
2. Duplicate observation detection.
3. Missing interval identification.
4. Demand range and outlier analysis.
5. Sampling frequency verification.
6. Consistency checks against published national peak-demand statistics.
7. Documentation of data corrections and assumptions.

Historical demand and system peak-demand statistics will not be treated as interchangeable measurements. Their definitions and geographic coverage must be established before comparison.

## 6. Weather Data Integration

Historical meteorological observations will be investigated through Open-Meteo and other suitable sources.

The initial variables will include:

- Temperature.
- Relative humidity.
- Precipitation.
- Wind speed.

Weather observations will be aligned with electricity demand timestamps. The geographical coverage and method of aggregating weather observations will be documented.

For operational forecasting experiments, only weather information available at the forecast issue time will be used to avoid data leakage.

## 7. Forecasting Data Strategy

The initial forecasting horizons will be:

- 1-hour ahead.
- 6-hour ahead.
- 24-hour ahead.

These horizons will be implemented only where the selected dataset's temporal resolution and historical coverage support them.

Model development will begin with persistence and seasonal-naive baselines, followed by ARIMA, XGBoost, LSTM and Temporal Fusion Transformer.

All models will be evaluated using chronological data splitting and time-series backtesting.

## 8. Current Data Acquisition Status

| Activity | Status |
|---|---|
| Identify official Ghana electricity data sources | Completed |
| Identify GRIDCo hourly historical data reference | Completed |
| Verify downloadable hourly observations | Pending |
| Obtain historical GRIDCo system-load records | Pending |
| Verify Energy Commission hourly dataset contents | Pending |
| Identify and assess weather data sources | Pending |
| Establish final dataset schema | Pending |
| Implement data ingestion pipeline | Pending |

## 9. Decision

The project will use actual historical Ghanaian electricity system-load data as its primary forecasting target wherever access and data quality permit.

Synthetic demand data may be used for development and pipeline testing, but all experiments using synthetic observations will be explicitly labelled.

The final dataset selection will be documented with its source, historical coverage, temporal resolution, measurement definitions and licensing conditions to ensure reproducibility and transparency.