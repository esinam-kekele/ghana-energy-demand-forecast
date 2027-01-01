# Ghana Energy Demand Forecasting

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Energy%20Analytics-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-XGBoost-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Deep%20Learning-LSTM%20%7C%20TFT-purple?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Forecasting-Time%20Series-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge"/>
</p>

<p align="center">
  <b>Data-driven electricity demand forecasting for smarter energy planning and grid operations in Ghana.</b>
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Project Scope](#project-scope)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Data Sources](#data-sources)
- [Data Engineering and Preprocessing](#data-engineering-and-preprocessing)
- [Feature Engineering](#feature-engineering)
- [Forecasting Models](#forecasting-models)
- [Model Evaluation](#model-evaluation)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running the Project](#running-the-project)
- [Dashboard and Visualisation](#dashboard-and-visualisation)
- [Expected Outputs](#expected-outputs)
- [Potential Applications](#potential-applications)
- [Future Improvements](#future-improvements)
- [References](#references)
- [License](#license)
- [System Architecture](docs/system-architecture.md)
- [Data Strategy and Source Selection](docs/data-strategy.md)

---

## Introduction

Electricity demand forecasting is an important component of modern power system planning and operation. Accurate demand predictions enable electricity providers, grid operators and energy planners to anticipate consumption patterns, allocate resources and make informed operational decisions.

**Ghana Energy Demand Forecasting** is a machine learning and deep learning project focused on developing predictive models for electricity demand in Ghana.

The project integrates historical electricity consumption, meteorological variables and calendar-based features to identify temporal patterns and forecast future electricity demand.

It explores statistical forecasting, traditional machine learning and deep learning approaches, evaluating their performance across different forecasting horizons.

The ultimate objective is to investigate how data-driven forecasting techniques can contribute to improved electricity planning, operational efficiency and grid reliability in Ghana.

## Problem Statement

Electricity demand is influenced by several interconnected factors, including:

- **Weather conditions:** Temperature, rainfall and humidity can influence electricity consumption patterns.
- **Temporal patterns:** Hourly, daily, weekly and seasonal variations affect demand.
- **Human activity:** Residential, commercial and industrial activities contribute to changing consumption levels.
- **Economic activity:** Industrial production, population growth and commercial expansion influence electricity requirements.

In Ghana, anticipating these fluctuations is important for electricity generation planning, transmission coordination and distribution management.

Traditional forecasting approaches may not fully capture complex nonlinear relationships and interactions between these variables.

This project investigates statistical, machine learning and deep learning techniques to develop and compare electricity demand forecasting models using historical consumption and relevant external variables.

## Project Objectives

1. Develop a structured dataset integrating electricity demand, weather and calendar information.
2. Identify temporal patterns, seasonal variations and relationships between demand and external variables.
3. Engineer relevant features for time-series forecasting.
4. Develop statistical, machine learning and deep learning forecasting models.
5. Compare model performance across different forecasting horizons.
6. Evaluate model accuracy, generalisation and interpretability.
7. Develop an interactive dashboard for exploring historical demand and forecast results.

## Project Scope

The project focuses on short-term electricity demand forecasting, with the potential to extend to longer forecasting horizons.

| Area | Scope |
|---|---|
| Geographic coverage | Ghana |
| Forecasting target | Electricity demand / system load |
| Input variables | Historical demand, weather and calendar features |
| Forecasting approaches | Statistical, machine learning and deep learning |
| Initial forecasting horizons | 1-hour, 6-hour and 24-hour ahead, subject to data frequency |
| Evaluation | Time-series validation and comparative performance analysis |
| Visualisation | Interactive forecasting dashboard |

## System Architecture

The proposed architecture separates data acquisition, data engineering, model development, evaluation and forecasting outputs into distinct components.

```mermaid
flowchart TB
    subgraph SOURCES["1. DATA SOURCES"]
        E["Electricity Demand Data"]
        W["Weather Data"]
        C["Calendar Data"]
    end

    subgraph INGEST["2. DATA INGESTION"]
        EI["Energy Data Connector"]
        WI["Weather Data Connector"]
        CI["Calendar Feature Generator"]
    end

    subgraph PROCESS["3. DATA ENGINEERING"]
        CLEAN["Data Cleaning & Validation"]
        ALIGN["Temporal Alignment"]
        EDA["Exploratory Data Analysis"]
        FE["Feature Engineering"]
        CLEAN --> ALIGN --> EDA --> FE
    end

    subgraph STORAGE["4. DATA STORAGE"]
        RAW[("Raw Data")]
        PROC[("Processed Data")]
        ART[("Model Artifacts")]
    end

    subgraph MODELS["5. FORECASTING ENGINE"]
        BASE["Baseline Models"]
        ARIMA["ARIMA"]
        XGB["XGBoost"]
        LSTM["LSTM"]
        TFT["Temporal Fusion Transformer"]
    end

    subgraph EVAL["6. MODEL EVALUATION"]
        SPLIT["Chronological Data Splitting"]
        METRIC["Forecasting Metrics"]
        COMPARE["Model Comparison"]
        INTERP["Model Interpretability"]
        SPLIT --> METRIC --> COMPARE --> INTERP
    end

    subgraph OUTPUT["7. FORECASTING OUTPUT"]
        PRED["Demand Predictions"]
        UNC["Prediction Intervals"]
        REPORT["Performance Reports"]
    end

    subgraph DASH["8. PRESENTATION"]
        UI["Interactive Dashboard"]
        CHART["Forecast Visualisations"]
        INSIGHT["Forecast Insights"]
    end

    E --> EI
    W --> WI
    C --> CI

    EI --> RAW
    WI --> RAW
    CI --> CLEAN
    RAW --> CLEAN

    FE --> PROC
    PROC --> SPLIT

    SPLIT --> BASE
    SPLIT --> ARIMA
    SPLIT --> XGB
    SPLIT --> LSTM
    SPLIT --> TFT

    BASE --> METRIC
    ARIMA --> METRIC
    XGB --> METRIC
    LSTM --> METRIC
    TFT --> METRIC

    COMPARE --> ART
    INTERP --> ART
    COMPARE --> PRED

    PRED --> UNC
    PRED --> REPORT
    UNC --> UI
    REPORT --> UI
    UI --> CHART
    UI --> INSIGHT
```

### Architecture Components

| Component | Description |
|---|---|
| Data Sources | Historical electricity demand, weather and calendar information |
| Data Ingestion | Collection and loading of source datasets |
| Data Engineering | Cleaning, validation, temporal alignment and feature engineering |
| Data Storage | Raw datasets, processed datasets and trained model artifacts |
| Forecasting Engine | Statistical, machine learning and deep learning models |
| Model Evaluation | Performance assessment and comparative model analysis |
| Forecasting Output | Predicted demand, uncertainty estimates and performance reports |
| Presentation Layer | Interactive dashboard and forecasting visualisations |

## Technology Stack

| Category | Tools and Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn, Plotly |
| Statistical Forecasting | Statsmodels |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| Advanced Forecasting | PyTorch Forecasting |
| Experiment Tracking | MLflow |
| Dashboard | Streamlit |
| Configuration | YAML |
| Testing | Pytest |
| Version Control | Git, GitHub |

## Data Sources

The forecasting pipeline will integrate data from three primary categories.

### 1. Electricity Demand Data

Historical electricity consumption or system load data will serve as the primary forecasting target.

Potential sources to investigate include:

- Ghana Grid Company (GRIDCo).
- Energy Commission of Ghana.
- Publicly available electricity-sector reports and datasets.

### 2. Weather Data

Meteorological variables will be incorporated to investigate their relationship with electricity consumption.

Potential variables include:

- Temperature.
- Relative humidity.
- Rainfall.
- Wind speed.

Potential data providers include:

- [Open-Meteo](https://open-meteo.com/en/docs).
- [ERA5 / Copernicus Climate Data Store](https://cds.climate.copernicus.eu/).
- Ghana Meteorological Agency, subject to data availability and access.

### 3. Calendar Data

Calendar features will capture recurring temporal patterns, including:

- Hour of the day.
- Day of the week.
- Week of the year.
- Month.
- Weekends.
- Public holidays.
- Seasonal indicators.

*Note: Data sources, licensing conditions, geographical coverage, temporal resolution and historical availability will be verified during data acquisition. No dataset is assumed to be secured at this stage.*

## Data Engineering and Preprocessing

The data engineering pipeline will prepare the source datasets for forecasting.

Key activities include:

- Handling missing and inconsistent observations.
- Detecting duplicate records.
- Identifying abnormal demand values and potential outliers.
- Standardising timestamps and measurement units.
- Aligning electricity demand and weather observations.
- Handling irregular sampling intervals.
- Preparing chronological training, validation and test datasets.

Exploratory Data Analysis (EDA) will investigate demand distributions, trends, seasonal patterns, peak consumption periods and relationships between electricity demand and weather variables.

## Feature Engineering

Feature engineering will focus on extracting useful information from temporal and external variables.

### Temporal Features

- Hour of the day.
- Day of the week.
- Month.
- Weekend indicator.
- Public holiday indicator.
- Seasonal indicators.

### Historical Demand Features

- Lagged demand values.
- Rolling averages.
- Rolling standard deviations.
- Previous-day demand.
- Previous-week demand.
- Peak and off-peak indicators.

### Weather Features

- Temperature.
- Relative humidity.
- Rainfall.
- Wind speed.

Feature availability will be aligned with the forecast issue time to prevent information leakage.

## Forecasting Models

The project will implement and compare five forecasting approaches alongside simple baseline models.

### 1. Baseline Forecasting

Persistence and seasonal-naive models will establish reference performance against which more complex models will be evaluated.

### 2. ARIMA

Autoregressive Integrated Moving Average (ARIMA) will provide a statistical forecasting benchmark based on historical demand patterns.

### 3. XGBoost

Extreme Gradient Boosting will be used to model nonlinear relationships between historical demand, engineered temporal features and external variables.

### 4. LSTM

Long Short-Term Memory networks will be implemented to capture sequential dependencies and temporal patterns in electricity demand.

### 5. Temporal Fusion Transformer (TFT)

The Temporal Fusion Transformer will be investigated for multi-horizon forecasting involving historical demand, known future calendar variables and available external covariates.

Its variable selection and attention mechanisms will also be explored for model interpretability.

## Model Evaluation

Models will be evaluated using chronological validation and appropriate time-series backtesting techniques.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute forecasting error |
| RMSE | Penalises larger forecasting errors |
| MAPE | Measures percentage forecasting error |
| sMAPE | Provides a symmetric percentage-based error measure |

MAPE will be used with appropriate safeguards where actual demand values are zero or close to zero.

### Model Comparison

Model performance will be assessed across:

- Different forecasting horizons.
- Peak and off-peak demand periods.
- Weekday and weekend consumption.
- Seasonal variations.
- Different model configurations.

The final model will be selected based on out-of-sample forecasting performance, reliability, computational requirements and interpretability.

## Project Structure

```text
ghana-energy-forecast/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_baseline_models.ipynb
│   ├── 05_arima_model.ipynb
│   ├── 06_xgboost_model.ipynb
│   ├── 07_lstm_model.ipynb
│   └── 08_tft_model.ipynb
│
├── src/
│   ├── data/
│   │   ├── ingestion.py
│   │   ├── cleaning.py
│   │   └── preprocessing.py
│   │
│   ├── features/
│   │   └── engineering.py
│   │
│   ├── models/
│   │   ├── baseline.py
│   │   ├── arima.py
│   │   ├── xgboost.py
│   │   ├── lstm.py
│   │   └── tft.py
│   │
│   ├── evaluation/
│   │   ├── metrics.py
│   │   └── validation.py
│   │
│   └── visualization/
│       └── plots.py
│
├── models/
├── reports/
│   ├── figures/
│   └── results/
│
├── dashboard/
│   └── app.py
│
├── config/
│   └── config.yaml
│
├── tests/
├── docs/
│   └── system-architecture.md
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Git.
- pip.
- Jupyter Notebook or JupyterLab.

### 1. Clone the Repository

```bash
git clone https://github.com/esinam-kekele/ghana-energy-demand-forecast/
```

```bash
cd ghana-energy-demand-forecast
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks directory to explore the data preparation and model development workflow.

## Running the Project

The project will follow a sequential development and execution workflow:

1. Acquire and load the electricity demand and weather datasets.
2. Clean and validate the source data.
3. Perform exploratory data analysis.
4. Engineer temporal and weather-related features.
5. Train baseline and forecasting models.
6. Evaluate and compare model performance.
7. Generate demand forecasts.
8. Visualise the results through the dashboard.

Execution commands and configuration options will be documented as the implementation develops.

## Dashboard and Visualisation

An interactive dashboard will be developed using Streamlit to provide an accessible view of historical electricity demand and forecasting results.

Planned dashboard components include:

- Historical electricity demand trends.
- Actual versus predicted demand.
- Forecasting across different time horizons.
- Peak and off-peak demand analysis.
- Seasonal consumption patterns.
- Model performance comparison.
- Forecast uncertainty visualisation.
- Feature importance and model interpretability.

## Expected Outputs

The project aims to produce:

- A cleaned and integrated electricity demand dataset.
- An exploratory data analysis report.
- A reusable time-series preprocessing pipeline.
- Trained statistical, machine learning and deep learning models.
- Comparative model evaluation results.
- Short-term electricity demand forecasts.
- An interactive forecasting dashboard.
- Technical documentation of the methodology and findings.

## Potential Applications

Accurate electricity demand forecasting can contribute to:

- **Generation Planning:** Supporting electricity generation scheduling and resource allocation.
- **Grid Operations:** Improving anticipation of changing electricity demand.
- **Energy Distribution:** Informing distribution planning and demand management.
- **Infrastructure Planning:** Supporting decisions regarding future electricity infrastructure requirements.
- **Renewable Energy Integration:** Providing demand forecasts that can complement renewable generation planning.
- **Energy Policy:** Providing analytical insights to support evidence-based energy-sector planning.

## Future Improvements

- Integrate live electricity demand and weather data feeds.
- Develop automated forecasting pipelines.
- Introduce probabilistic forecasting and prediction intervals.
- Extend forecasting to regional and distribution-level demand.
- Explore hybrid statistical and deep learning architectures.
- Deploy forecasting models through an API.
- Develop an interactive dashboard with automated updates.
- Investigate integration with renewable energy generation forecasts.

## References

### Time-Series Forecasting

- [Forecasting: Principles and Practice](https://otexts.com/fpp3/)

### Machine Learning

- [XGBoost Documentation](https://xgboost.readthedocs.io/)

### Deep Learning

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [PyTorch Forecasting Documentation](https://pytorch-forecasting.readthedocs.io/)

### Research Paper

- [Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting](https://arxiv.org/abs/1912.09363)

### Weather Data

- [Open-Meteo Documentation](https://open-meteo.com/en/docs)
- [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/)

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.



## Documentation

- [System Architecture](docs/system-architecture.md)
- [Data Strategy and Source Selection](docs/data-strategy.md)


---

<p align="center">
  <b>Ghana Energy Demand Forecasting</b>
  <br/>
  Applying machine learning and deep learning to energy demand forecasting and smarter grid planning.
</p>
