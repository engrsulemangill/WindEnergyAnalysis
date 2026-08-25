# Wind Energy Data Analytics

## Author

**Suleman Anthony Gill**  
M763 Data Science in Python (RES), SS 26  
Instructor: Dr. Brigit Lustermann

## Project Overview

This project analyses historical wind measurements from the German Weather Service (DWD) for station 00161.

The dataset contains wind measurements recorded at 10-minute intervals from 2020 to 2025. The project uses Python-based data analysis and visualization to investigate the wind characteristics of the selected location.

## Research Question

> When, how often, and how strongly does the wind blow at this location, and what does this imply for the wind resource characteristics of the site?

## Objectives

The analysis focuses on:

- Understanding and cleaning the DWD wind dataset
- Assessing data quality and missing measurements
- Analysing wind-speed statistics and distributions
- Investigating monthly and seasonal wind patterns
- Analysing wind-direction characteristics
- Identifying relationships between wind direction and wind speed
- Interpreting the results from a basic wind-energy perspective

## Dataset

- Source: German Weather Service (DWD)
- Station ID: 00161
- Measurement interval: 10 minutes
- Period: 2020–2025
- Variables analysed:
  - Wind speed
  - Wind direction
- Raw observations: 315,648

The original raw dataset is retained separately and is not modified during the analysis.

## Data Cleaning

The following preprocessing steps were performed:

- Removed the embedded header row from the raw data
- Removed the `eor` end-of-record field
- Converted columns to appropriate data types
- Converted timestamps to Pandas datetime format
- Checked timestamp continuity
- Identified DWD `-999` missing-value codes
- Converted missing measurements to `NaN`
- Retained missing timestamps as part of the continuous time series
- Checked for physically invalid wind-speed and wind-direction values

## Analysis

The project includes:

1. Initial data inspection
2. Data-quality assessment
3. Wind-speed descriptive statistics
4. Wind-speed distribution analysis
5. Wind-speed frequency categories
6. Monthly wind-speed analysis
7. Seasonal wind-speed analysis
8. Wind-direction frequency analysis
9. Wind rose visualization
10. Wind speed by wind direction
11. Basic wind-energy interpretation

## Key Findings

The analysis found that:

- Mean wind speed was approximately **2.30 m/s**
- Median wind speed was approximately **1.90 m/s**
- Approximately **51.18%** of valid observations were below 2 m/s
- Approximately **42.07%** were between 2 and 5 m/s
- Approximately **6.75%** were 5 m/s or higher
- Winter had the highest seasonal mean wind speed at approximately **2.50 m/s**
- Autumn had the lowest seasonal mean wind speed at approximately **1.98 m/s**
- Southerly winds were the most frequently observed
- The highest mean wind speed by direction occurred in the southwest sector at approximately **3.16 m/s**

These results indicate a wind regime dominated by relatively low-to-moderate wind speeds with clear seasonal and directional variability.

## Project Structure

```text
Wind-Energy-EDA/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── notebooks/
│
├── figures/
│
├── outputs/
│
└── README.md