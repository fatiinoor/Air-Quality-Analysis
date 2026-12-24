# Air Quality Data Analysis
**Student:** Fatima Noor  
**Class/Section:** BSAI-A  
**Dataset:** Air Quality Data in India (2015–2020) — `city_day.csv`

## Project overview
This project uses Python, Pandas, NumPy, Matplotlib and Scikit-learn to inspect and analyze air-quality readings, visualize pollution patterns, and build a Linear Regression model to predict PM2.5.

## Tasks completed
1. Loaded the CSV and inspected its shape, columns, data types, first/last rows and descriptive statistics.
2. Checked missing values and percentages. Dropped pollutant columns with more than 50% missing values, while keeping PM2.5 and the predictors needed for regression. Filled missing PM2.5 values with its median.
3. Used NumPy to calculate mean, maximum, standard deviation, count values above 100 and perform min-max scaling.
4. Used Pandas to calculate city averages, identify the city with the highest average PM2.5, filter readings above 100, assign simple pollution categories and sort readings.
5. Created four charts: Delhi daily PM2.5 in 2019, top five cities by average PM2.5, PM2.5 vs PM10 scatter plot, and PM2.5 histogram.
6. Trained a Linear Regression model using PM10, NO2, CO, SO2 and O3 to predict PM2.5. Reported R², MAE and the predictor with the largest absolute coefficient.

## Selected results from this dataset
- Original dataset shape: 29531 rows × 16 columns.
- Column(s) removed for more than 50% missing data: Xylene.
- City with highest average PM2.5: **Delhi** (117.13).
- NumPy PM2.5 mean: **64.51**; maximum: **949.99**; standard deviation: **59.81**.
- PM2.5 readings above 100: **4417**.
- Regression records after dropping rows missing any selected feature/target: **16916**.
- Test R²: **0.7367**; MAE: **15.6726**.
- Largest absolute regression coefficient: **PM10** (0.4710).

**Note:** The pollution labels Good, Moderate and Hazardous are simple categories defined for this assignment; they are not official AQI categories. Comparing raw regression coefficient magnitudes is limited because predictors use different units and scales.

## Graph findings
- Delhi 2019 daily PM2.5 chart contains 365 daily records; it shows how PM2.5 changed across the year.
- Delhi has the highest average PM2.5 among the five cities shown.
- PM2.5 and PM10 have a correlation of 0.816 in the available paired readings.
- The histogram shows the frequency distribution of PM2.5 values and whether readings cluster in lower or higher ranges.

## How to run in Google Colab
1. Open Google Colab and upload `Air_Quality_Analysis.ipynb`.
2. Upload `city_day.csv` when the first code cell asks for it (or place it in the same Colab session).
3. Run the notebook from top to bottom.

## Dataset source
Kaggle: https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

## Repository commit suggestions
- Add dataset inspection and missing-value handling
- Add NumPy/Pandas analysis and visualizations
- Add Linear Regression model and README
