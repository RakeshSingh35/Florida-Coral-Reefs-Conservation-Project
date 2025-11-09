# Florida Coral Reefs Conservation Project

## 🪸 Overview

This project investigates the long-term ecological health of coral reefs in the **Florida Keys National Marine Sanctuary** using data from the **Coral Reef Evaluation and Monitoring Project (CREMP)**.  
The goal is to understand how environmental and anthropogenic factors — such as sea temperature changes and habitat characteristics — influence coral cover and biodiversity trends over time.

By integrating **panel data analysis**, **machine learning models**, and **spatial-temporal visualization**, this study aims to uncover lagged relationships between climate variables and coral health indicators.  
Insights from this project can support conservation planning, inform policymakers, and guide proactive interventions to preserve reef ecosystems under changing environmental conditions.

---

## 📚 Table of Contents
- [Introduction](#introduction)
- [Data Description](#data-description)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Visualization](#visualization)
- [Correlation Analysis](#correlation-analysis)
- [Modeling](#modeling)
- [Results & Discussion](#results--discussion)
- [Installation & Requirements](#installation--requirements)
- [Usage](#usage)
- [References & Credits](#references--credits)

---

## 🌊 Introduction

Coral reefs are among the most biologically diverse and economically valuable ecosystems on Earth.  
In Florida, the coral reef tract stretching from Dry Tortugas through the Florida Keys provides critical habitat for marine life, supports fisheries, and protects coastlines from erosion.

However, over recent decades, these reefs have experienced **significant decline** due to rising ocean temperatures, coral bleaching, pollution, and other human-driven stressors.

To address these challenges, CREMP has collected long-term ecological data across multiple **stations, subregions, and habitats** within the sanctuary.  
This project explores how environmental variables — such as sea temperature — affect coral health over time using **hierarchical panel data models** and **lagged correlation analysis**.

---

## 🧭 Data Description

### 📘 1. Coral Reef Evaluation and Monitoring Project (CREMP)
- **Source:** [Florida Fish and Wildlife Research Institute (FWRI)](https://myfwc.com/research/habitat/coral/cremp/)
- **Coverage:** 2002–2023  
- **Scope:** 3 subregions, 5 multiple habitats, 150+ monitoring stations.

| Variable | Description | Units |
|-----------|--------------|-------|
| `Subregion` | Geographic subregion within the Florida Keys | — |
| `Habitat` | Habitat type where observations were taken | — |
| `SiteID` | Unique identifier for monitoring site | — |
| `StationID` | Unique station within a site | — |
| `Year` | Observation year | YYYY |
| `Mean_Temperature` | Annual mean sea temperature | °C |
| `Stony_Coral_Cover` | Percent cover of live stony coral | % |
| `Latitude`, `Longitude` | Station coordinates | Decimal degrees |


### 🧹 2. Data Cleaning & Transformation
- Interpolated missing data per `StationID`
- Dropped correlated variables to reduce multicollinearity
- Standardized variables (`temp_std`, `coral_std`)
- Created lagged temperature features (`temp_lag1`, `temp_lag2`, …)
- Found **delayed ecological response** (~7–8 months lag) between temperature rise and coral decline  
- Final dataset: ~2,700 yearly observations across all stations

---

## 📊 Exploratory Data Analysis

Key insights:
- Mean sea temperature **increased** from 2002 to 2024  
- Live stony coral cover **declined** steadily over the same period  
- Strong **seasonal patterns** in temperature data  
- Coral species richness varies significantly by **habitat and subregion**  
- Habitat **P** shows multiple outliers in coral cover  
- Coral cover is generally **higher at lower and middle depths**  
- Net change (1996–2023):  
  - Mean coral cover: **−0.05 %**  
  - Median coral cover: **−0.03 %**  
  - Mean species richness: **−0.12 %**

---

## 🎨 Visualization

### Changes in Stony Corals Percent Cover Over Time

![Changes in stony corals percent cover over time by mean and median](images/Changes_in_stony_corals_percent_cover_over_time_by_mean_and_median.png)

> *Figure:* The mean series shows interannual fluctuations with an overall gradual decline (~0.05 %) from 1996 to 2023.  
> The median shows smaller fluctuations with a ~0.03 % decline, reflecting a persistent downward trend in live stony coral cover.
![Changes in richness of stony corals over time by mean and median](images/Changes_in_stony_corals_species_richness_over_years_by_mean_median.png)
> There was sharp decrease and increase and then again decrease in richness of Stony coral cover.
![Regression plot of temperature vs stony coral by habitat](images/temp_vs_stony_coral_by_habitat.png)
> *Figure:* Relationship between mean temperature and stony coral cover varies by habitat.
> There is negetive impact of rise in temperture to stony coral by habitat except one habitat **BCP**.
---

## 🔗 Correlation Analysis

### Partial correlation of different taxa groups with Stony coral.
- There is statistically significant positive correlation of other, Octocoral, Proifera with Stony coral.
- There is statistically significant negetive correlation of Macroalgae and Substrate with Stony coral.
- Other taxa groups has mixed effect on Stony coral with no statistical significance.

|    | species       |    n |          r | CI95%         |       p-val |
|---:|:--------------|-----:|-----------:|:--------------|------------:|
|  0 | Cyanobacteria | 2171 | -0.0232544 | [-0.07  0.02] | 0.309738    |
|  1 | Macroalgae    | 3918 | -0.0717974 | [-0.1  -0.04] | 1.3868e-05  |
|  2 | Octocoral     | 3918 |  0.0569047 | [0.02 0.09]   | 0.000575688 |
|  3 | Others        | 3918 |  0.0590979 | [0.03 0.09]   | 0.000349238 |
|  4 | Porifera      | 3918 |  0.0546851 | [0.02 0.09]   | 0.000938551 |
|  5 | Seagrass      | 3918 |  0.0131829 | [-0.02  0.05] | 0.425467    |
|  6 | Substrate     | 3918 | -0.170277  | [-0.2  -0.14] | 3.41319e-25 |
|  7 | Zoanthidea    | 3918 |  0.0100014 | [-0.02  0.04] | 0.545429    |
|  8 | temp_mean     | 2069 | -0.0109675 | [-0.06  0.04] | 0.641189    |
- Temperature changes **precede coral decline** by ~7–8 months
- Varying lag effects across subregions and habitats indicate **localized sensitivity** to heat stress

---

## 🤖 Modeling

- **Techniques:** Panel regression, xgboost ,NHiTSModel for backcasting mean temperature data.
- **Feature Engineering:** Summarised Stony coral by SiteID, removed correlated feature from Station dataset, One hot encoding, Robust scaling.
- **Validation:** 80/20 split by time for forward-only evaluation  
- **Metrics:** MAE  
- **Goal:** Identify predictive relationships between environmental factors and coral percentage cover

---

## 📈 Results & Discussion

- Taxa species, location, temperature are significant predictor of coral cover decline  
- Some Habitats like P, shows **partial resilience**, possibly due to local hydrodynamics or depth  
- cross correlation confirms **delayed negative response** of coral cover to thermal stress  
- Emphasizes need for **site-specific conservation strategies**

---

## ⚙️ Installation & Requirements

**Dependencies:**
```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn linearmodels pingouin feature-engine darts optuna
