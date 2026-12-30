# Egypt & Emerging Economies Analysis

## Project Overview

This project explores and compares the economic performance of Egypt and four selected economies using historical data from the World Bank's World Development Indicators (WDI).

The analysis covers the period from 2000 to 2024 and focuses on key macroeconomic indicators, including GDP growth, inflation, GDP per capita, foreign direct investment, and international trade.

Microsoft Power BI was used to transform the raw economic data into an interactive dashboard for exploring historical trends and comparing economic performance across countries.

<p align="center">
  <img src="2-%20Dashboard/final%20data%20with%20dashboard_page-0001.jpg" alt="Dashboard Preview" width="750">
</p>

## Countries Covered

- Egypt
- Morocco
- Türkiye
- Poland
- South Africa

## Dataset Overview

- **Data Source:** World Bank – World Development Indicators (WDI)
- **Time Period:** 2000–2024
- **Countries:** 5
- **Economic Indicators:** 10
- **Total Observations:** 1,250

## Indicators

The analysis uses the following ten World Bank indicators:

| Indicator | WDI Code |
|---|---|
| GDP growth (annual %) | `NY.GDP.MKTP.KD.ZG` |
| GDP per capita (constant 2015 US$) | `NY.GDP.PCAP.KD` |
| GDP (current US$) | `NY.GDP.MKTP.CD` |
| GDP per capita growth (annual %) | `NY.GDP.PCAP.KD.ZG` |
| Inflation, consumer prices (annual %) | `FP.CPI.TOTL.ZG` |
| Exports of goods and services (% of GDP) | `NE.EXP.GNFS.ZS` |
| Imports of goods and services (% of GDP) | `NE.IMP.GNFS.ZS` |
| Foreign direct investment, net inflows (% of GDP) | `BX.KLT.DINV.WD.GD.ZS` |
| Population growth (annual %) | `SP.POP.GROW` |
| GDP per person employed (constant 2021 PPP $) | `SL.GDP.PCAP.EM.KD` |

## Tools & Technologies

- Microsoft Power BI
- Power Query
- Microsoft Excel
- World Bank Open Data

## Data Preparation & Transformation

Data preparation and transformation were performed using Power Query.

Key steps included:

- Importing the original World Bank dataset into Power BI.
- Transforming the dataset from wide format to long format using Unpivot Columns.
- Extracting year values from the original column headers.
- Removing unnecessary formatting from year values.
- Renaming columns and assigning appropriate data types.
- Reviewing column quality, distribution, and profiling across the entire dataset.
- Inspecting negative values while preserving economically meaningful observations.
- Checking potential duplicate records using country, indicator, and year combinations.
- Verifying the expected dataset size of 1,250 observations.

## Dashboard Features

The Power BI dashboard provides an overview of economic performance through the following visualizations:

### Key Performance Indicators (KPIs)

- Average GDP Growth
- Average Inflation
- Average GDP per Capita
- Average Foreign Direct Investment (FDI)

### Economic Trend Analysis

- GDP Growth Trends (2000–2024)
- Inflation Trends (2000–2024)
- Foreign Direct Investment Trends

### International Trade Analysis

- Exports vs. Imports as a percentage of GDP.

### Interactive Filters

- Country selection
- Year selection

These interactive elements allow users to explore economic indicators across different countries and time periods.

## Project Objectives

- Compare economic performance across five selected economies.
- Examine historical trends in GDP growth and inflation.
- Explore differences in investment and international trade.
- Understand how economic indicators vary across countries and over time.
- Develop practical experience in data transformation, data quality assessment, and interactive data visualization.

## Project Files

| Folder / File | Description |
|---|---|
| [`1- Data/1- raw data/`](1-%20Data/1-%20raw%20data/) | Original World Bank data files |
| [`1- Data/2- processed data/`](1-%20Data/2-%20processed%20data/) | Cleaned and transformed dataset |
| [`2- Dashboard/final data with dashboard.pbix`](2-%20Dashboard/final%20data%20with%20dashboard.pbix) | Power BI dashboard file |
| [`2- Dashboard/final data with dashboard.pdf`](2-%20Dashboard/final%20data%20with%20dashboard.pdf) | PDF export of the dashboard |
| [`2- Dashboard/final data with dashboard_page-0001.jpg`](2-%20Dashboard/final%20data%20with%20dashboard_page-0001.jpg) | Dashboard preview image |
| [`3- report/Egypt_Emerging_Economies_Project_Report.pdf`](3-%20report/Egypt_Emerging_Economies_Project_Report.pdf) | Five-page project report covering the scope, indicators, data preparation, quality checks, dashboard, and limitations |

## Data Source

World Bank – World Development Indicators (WDI):

https://databank.worldbank.org/source/world-development-indicators

## Disclaimer

This project is intended for educational and analytical purposes. The analysis is based on publicly available World Bank data. Economic indicators may have different definitions, units, and data availability across countries and years.
