# Air Quality Analysis with K-Means Clustering

Course project for Introduction to Data Science. Team of 5 (2026).
Updated after the course submission, based on instructor feedback.

## Problem
Explore air quality sensor data and find groups of similar hourly measurements (unsupervised learning).

## Data
[UCI Air Quality dataset](https://archive.ics.uci.edu/dataset/360/air+quality): hourly measurements from an Italian city (2004–2005), with 9,357 records and 15 columns.

## Process
- Converted missing values coded as `-200` to NaN and removed 2 empty columns
- Explored distributions, correlations and outliers (IQR method)
- Excluded `NMHC(GT)` (8,443 missing values), then removed incomplete rows
- Scaled 12 variables with `StandardScaler`
- Applied K-Means with k = 3

## Results (6,941 records)
| Group | Records | CO | C6H6 | NOx | Temperature (°C) |
|---|---|---|---|---|---|
| Low pollution | 2,609 | 1.21 | 4.7 | 167 | 11.6 |
| Moderate pollution, warm | 2,490 | 1.84 | 9.8 | 151 | 25.2 |
| High pollution | 1,842 | 4.03 | 19.9 | 503 | 16.4 |

Values are group averages.

## Limitations
The silhouette score is 0.24, so the groups overlap. k = 2 gives a higher score (0.33); we kept k = 3 to describe three levels.

## How to run
1. Open `Caso3_grupo2.ipynb` in Google Colab.
2. Download the dataset from UCI and upload `AirQualityUCI.csv`.
3. Select **Runtime → Run all**.
