# Air Quality Analysis with K-Means Clustering

Course project for Introduction to Data Science. Team of 5 (2026).

## Problem
Explore air quality sensor data and find groups of similar hourly measurements (unsupervised learning).

## Data
[UCI Air Quality dataset](https://archive.ics.uci.edu/dataset/360/air+quality): hourly measurements from an Italian city (2004–2005), with 9,357 records and 15 variables.

## Process
- Converted missing values coded as `-200` to NaN and removed 2 empty columns
- Explored the data with histograms, boxplots and a correlation heatmap
- Used 13 numeric variables, removed rows with missing values and applied `StandardScaler`
- Chose k = 3 with the elbow method and applied K-Means

## Results
| Group (average values) | Records | CO | C6H6 | NOx | NO2 |
|---|---|---|---|---|---|
| Low pollution | 319 | 1.11 | 4.0 | 72 | 71 |
| Medium pollution | 345 | 2.44 | 11.4 | 151 | 109 |
| High pollution | 163 | 4.59 | 22.6 | 268 | 139 |

- Strongest correlation: 0.98 between `PT08.S2(NMHC)` and `C6H6(GT)`
- Silhouette score: 0.31, so the groups overlap

## Limitations
Clustering used only **827 of the 9,357 records**, mainly because `NMHC(GT)` is missing in 8,443 rows. The groups may not represent the full period.

## How to run
1. Open `Caso3_grupo2.ipynb` in Google Colab.
2. Download the dataset from UCI and upload `AirQualityUCI.csv`.
3. Select **Runtime → Run all**.
