# Malaysia Labour Market Analytics

![Malaysia Labour Market Analytics Dashboard](Documentation/dashboard_overview.png)

An interactive Power BI dashboard analysing Malaysia's monthly labour market statistics using official data from the Department of Statistics Malaysia (DOSM).

## Project Overview
This project analyses Malaysia's monthly labour market trends from January 2010 to September 2026. It focuses on key indicators related to employment, unemployment and labour force participation.
The dashboard was developed using Microsoft Power BI Desktop, with data preparation performed in Power Query and analytical measures created using DAX.
The objective is to transform official labour market statistics into clear, interactive visualisations that support data exploration and trend analysis.

## Project Objectives

The main objectives of this project are to:

- Analyse long-term unemployment trends in Malaysia.
- Monitor changes in labour force participation rates.
- Examine trends in employed and unemployed persons.
- Present key labour market indicators through an interactive dashboard.
- Enable users to explore monthly statistics using Year, Quarter and Month filters.

## Dataset and Data Source

**Data Source:** Department of Statistics Malaysia (DOSM) – OpenDOSM

**Dataset:** Monthly Principal Labour Force Statistics (`lfs_month`)

**Data Coverage:** January 2010 – September 2026

**Frequency:** Monthly

**Dataset URL:** https://storage.dosm.gov.my/labour/lfs_month.csv

The dataset contains the following key indicators:

| Variable | Description | Unit |
|---|---|---|
| `lf` | Labour force | Thousand persons |
| `lf_employed` | Employed persons | Thousand persons |
| `lf_unemployed` | Unemployed persons | Thousand persons |
| `lf_outside` | Persons outside the labour force | Thousand persons |
| `u_rate` | Unemployment rate | Percentage (%) |
| `p_rate` | Labour force participation rate | Percentage (%) |
| `ep_ratio` | Employment-to-population ratio | Percentage (%) |

## Data Preparation

Data preparation and validation were performed using Power Query in Microsoft Power BI.

The key steps included:

- Imported the official DOSM CSV dataset.
- Reviewed column quality, column distribution and data profiling.
- Verified and assigned appropriate data types.
- Checked for missing values, errors and duplicate dates.
- Confirmed 201 monthly records covering January 2010 to September 2026.

The initial data validation showed:

- 100% valid values across the dataset.
- No empty values detected.
- No data errors detected.
- No duplicate monthly dates identified.

No data-cleaning corrections were required based on the initial validation checks.

## Data Modelling

A dedicated Date Table was created using DAX to support time-based analysis.

The Date Table includes the following attributes:

- Year
- Quarter
- Month
- Month-Year

A one-to-many relationship was established between the Date Table and the monthly labour statistics table.

The Date Table was marked as a date table in Power BI, with the Date column used for time-based filtering and analysis.

## DAX Measures and Dashboard Features

DAX measures were developed to calculate key labour market indicators and support monthly trend analysis.

### Key Performance Indicators (KPIs)

- Unemployment Rate (%)
- Labour Force Participation Rate (%)
- Employed Persons (Million)
- Unemployed Persons (Thousand)

### Interactive Filters

The dashboard includes three interactive slicers:

- Year
- Quarter
- Month

These filters allow users to explore labour market indicators across different time periods.

### Trend Analysis

The dashboard uses DAX measures to present monthly trends in:

- Unemployment rate
- Labour force and employed persons
- Labour force participation rate
- Unemployed persons

## Dashboard Visualisations

The Power BI dashboard consists of four KPI cards and four monthly trend charts.

### KPI Cards

1. Unemployment Rate
2. Labour Force Participation Rate
3. Employed Persons
4. Unemployed Persons

### Monthly Trend Charts

1. Monthly Unemployment Rate Trend
2. Labour Force vs Employed Persons
3. Monthly Labour Force Participation Rate Trend
4. Monthly Unemployed Persons Trend

The dashboard features a clean layout with interactive time-based filters to support exploration of Malaysia's labour market performance.

## Tools and Technologies

The following tools and technologies were used in this project:

- **Microsoft Power BI Desktop** – Dashboard development and data visualisation.
- **Power Query** – Data import, transformation and validation.
- **DAX (Data Analysis Expressions)** – Calculated measures and time-based analysis.
- **CSV** – Source data format.
- **GitHub** – Project documentation and version control.

## Data Notes and Limitations

The dataset is based on DOSM's published monthly labour force statistics.

When interpreting long-term trends, users should consider changes in population estimation methodology:

- Population estimates before 2025 were based on the 2010 Population and Housing Census.
- Population estimates from 2025 onwards are based on the 2020 Population and Housing Census.

This methodological change should be considered when comparing labour market indicators across the periods.

Figures may also differ slightly due to independent rounding.

## Acknowledgement and Licence

The data used in this project was obtained from the Department of Statistics Malaysia (DOSM) through the OpenDOSM platform.

**Dataset:** Monthly Principal Labour Force Statistics (`lfs_month`)

**Source:** https://storage.dosm.gov.my/labour/lfs_month.csv

The dataset is made available under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.

Data users should refer to the original DOSM source for attribution and licensing information.

## Project Status

**Status:** Completed – Initial Dashboard Version

This project was developed as part of a professional data analytics portfolio to demonstrate practical skills in data preparation, data modelling, DAX calculations and interactive dashboard development using Microsoft Power BI.
