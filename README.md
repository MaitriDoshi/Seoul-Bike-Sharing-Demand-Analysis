# Seoul Bike Sharing Demand Analysis

## Project Overview

This project analyzes Seoul's bike-sharing rental data to understand how weather conditions, time of day, and seasonal patterns relate to bicycle rental demand.

The goal is to identify demand patterns and provide actionable insights that can help bike-sharing operations managers improve bike availability, operational planning, and resource allocation.

The analysis covers **8,760 hourly observations** from December 2017 to November 2018.

## Business Objectives

- Understand how weather conditions influence bike rental demand.
- Identify peak rental hours and seasonal demand patterns.
- Examine relationships between temperature, humidity, rainfall, snowfall, and rentals.
- Evaluate differences in demand across weekdays, weekends, and holidays.
- Develop data-driven recommendations for operational planning.

## Project Dataset

The original dataset contains 8,760 hourly observations and 14 variables.

The analysis involved:
- Data cleaning and quality checks.
- Exploratory data analysis (EDA).
- Feature engineering, creating 13 additional variables.
- Statistical hypothesis testing.
- Visualization and business interpretation.

The final analytical dataset contains **8,760 rows and 27 columns**, with no missing cells or duplicate records.

## Tools and Technologies

- **Python** – Data analysis and statistical testing
- **Pandas & NumPy** – Data manipulation and cleaning
- **Matplotlib & Seaborn** – Data visualization
- **SciPy & Statsmodels** – Statistical analysis
- **Jupyter Notebook** – Interactive analysis
- **Tableau** – Interactive dashboard development
- **PowerPoint** – Project presentation

## Project Workflow

1. **Data Understanding:** Reviewed the dataset structure, variables, and data quality.
2. **Data Cleaning:** Checked missing values, duplicate records, and non-functioning hours.
3. **Exploratory Data Analysis:** Examined rental patterns across weather, time, and seasons.
4. **Feature Engineering:** Created 13 additional analytical features.
5. **Statistical Analysis:** Applied correlation analysis, Welch t-tests, Welch ANOVA, and Chi-square tests.
6. **Visualization:** Developed charts and a Tableau dashboard.
7. **Business Recommendations:** Translated analytical findings into operational recommendations.

## Key Findings

### Overall Rental Demand

- Total rentals: **6,172,314**
- Average rentals per operating hour: **729.2**
- Peak rental hour: **6:00 PM**
- Average rentals at the peak hour: **1,554**
- Service availability: **96.63%**

### Seasonal Demand

Average rentals per operating hour varied considerably by season:

| Season | Average Rentals |
|---|---:|
| Summer | 1,034.07 |
| Autumn | 924.11 |
| Spring | 746.25 |
| Winter | 225.54 |

Summer recorded the highest average demand, while winter had the lowest.

### Weather and Rental Demand

The analysis identified several relationships between weather conditions and rental demand:

- Temperature showed a positive correlation with rentals (Pearson r = 0.563).
- Humidity showed a negative correlation (Pearson r = -0.207).
- Solar radiation showed a positive correlation (Pearson r = 0.274).
- Rainy hours had approximately **78.2% fewer rentals** than hours without rain.
- Snow-flagged hours also showed substantially lower rental demand.

These results describe associations and should not be interpreted as proof of causation.

### Time-Based Patterns

Rental demand varied throughout the day, with the strongest average demand occurring around 6:00 PM. The analysis also examined weekday, weekend, and holiday patterns.

## Statistical Methods

The project used several statistical techniques to evaluate relationships and differences in rental demand:

- Pearson correlation
- Spearman correlation
- Welch independent-samples t-tests
- Welch ANOVA
- Chi-square tests
- Effect size analysis
- Bonferroni correction
- Date-clustered sensitivity analysis

Date-clustered sensitivity analysis was used to examine whether some findings remained robust when accounting for dependence between observations from the same dates.

## Tableau Dashboard

The Tableau dashboard contains three sections:

1. **Executive Overview** – Key performance indicators and overall rental trends.
2. **Relationship Analysis** – Relationships between rental demand, weather, and time-related variables.
3. **Insights and Recommendations** – Main findings and operational recommendations.

The Tableau workbook is available in the `tableau/` folder.

## Business Recommendations

Based on the analysis, the following recommendations were developed:

1. **Prepare for peak demand:** Plan bike availability and operational resources ahead of weekday morning and evening peaks, particularly around 8:00 AM and 6:00 PM.
2. **Monitor weekend demand:** Prepare for weekend demand before the afternoon peak, particularly around 5:00 PM.
3. **Adapt to weather conditions:** Monitor rental activity and bike inventory during rainy conditions and adjust redistribution and maintenance plans accordingly.
4. **Evaluate winter operations:** Consider a small operational trial at lower-demand stations and monitor operating costs, bike availability, and stockouts.

## Project Limitations

- The analysis is observational and does not establish causal relationships.
- The dataset covers one seasonal cycle, from December 2017 to November 2018.
- Statistical significance does not necessarily imply practical business importance.
- Date-level dependence may affect some statistical results.
- The analysis does not establish out-of-sample predictive performance.
- Further station-level, operational cost, and capacity information would help refine the recommendations.


## Project Deliverables

- Exploratory Data Analysis notebook
- Statistical Analysis notebook
- Tableau dashboard workbook
- Executive Overview report
- Final PowerPoint presentation
- Final project presentation in PDF format


## Conclusion

This project demonstrates how data analytics and statistical methods can be used to understand bike-sharing demand patterns.

By examining weather conditions, seasonal trends, and hourly rental behavior, the analysis provides insights that can support better operational planning, resource allocation, and bike availability management.

---

**Project:** Seoul Bike Sharing Demand Analysis  
**Focus:** Data Analytics | Exploratory Data Analysis | Statistical Analysis | Tableau Visualization  
**Period Analyzed:** December 2017 – November 2018
