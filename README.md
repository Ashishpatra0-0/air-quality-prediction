# Explainable Next-Day Air Quality Prediction for Delhi

Prepared by: **Ashish Patra**  
Samsung Innovation Campus, AI Course: Capstone Project

## Overview
Delhi's air quality changes sharply with the season, but most apps only show today's AQI value. This project uses historical pollution data (2015 to 2020) to **predict the next day's AQI category** in Delhi and to show **which pollutants drive the prediction**. A small web app gives advice for different user types and lets users run a "what-if" test.

AQI categories used: **Good-Satisfactory, Moderate, Poor, Severe** (the six official categories were merged into four because "Good" had only 21 days).

## Features
- Predicts tomorrow's AQI category with a probability for each class
- Feature importance chart that explains what drives the prediction
- Rule-based advice for 5 user types: runner, child or parent, asthma or lung patient, elderly person, office commuter
- What-if slider: reduce today's pollution by up to 50% and see how the prediction changes

## Data
- Source: Kaggle dataset **"Air Quality Data in India (2015 - 2020)"**, file `city_day.csv` (29,531 daily records, 26 cities)
- Only Delhi was used: 2,009 days, of which **1,993** were usable after building the next-day target
- Inputs: PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3 (Benzene, Toluene and Xylene were dropped because of many missing values)
- `delhi_clean.csv` in this repo is the cleaned Delhi table produced by the notebook. Download the original `city_day.csv` from Kaggle to re-run the full pipeline.

## Method
1. Filter Delhi, sort by date, merge categories, fill small gaps (interpolation, then median)
2. Target = AQI category of the **next day**
3. Exploratory data analysis (monthly pattern, correlation heatmap, PM2.5 by category, class balance)
4. Lag features: yesterday's PM2.5, 3-day PM2.5 average, daily change, today's category level
5. Time-based split: earlier 80% of days to train (1,594), latest 20% to test (399)
6. Compare a baseline (tomorrow = today), Logistic Regression and Random Forest
7. Explain with feature importance, then build the Gradio app

## Results (399 unseen test days)
| Model | Accuracy |
|---|---|
| Baseline: tomorrow = today | 71.7% |
| Logistic Regression | 70.2% |
| Random Forest v1 | 76.2% |
| **Random Forest v2 (final, with lag features)** | **77.4%** |

- Severe days: precision 0.85, recall 0.87
- PM2.5 is the strongest driver of tomorrow's category, followed by today's category level, the 3-day PM2.5 average, NOx and PM10

## Screenshots
**Winter day: predicted Severe (72%)**

![Winter](screenshots/app_winter.png)

**Monsoon day: predicted Good-Satisfactory (51%)**

![Monsoon](screenshots/app_monsoon.png)

**What-if: 30% lower pollution changes Severe to Poor**

![What-if](screenshots/app_whatif.png)

**What drives tomorrow's air quality**

![Feature importance](screenshots/importance_v2.png)

**EDA**

![Monthly](screenshots/eda_monthly.png)
![Heatmap](screenshots/eda_heatmap.png)
![Box plot](screenshots/eda_box.png)

## How to run
1. Open the notebook (`.ipynb`) in **Google Colab**
2. Upload `city_day.csv` from Kaggle when asked
3. Run all cells (Runtime, then Run all). The last cell starts the Gradio app and prints a link
4. Or install the libraries locally: `pip install -r requirements.txt`

## Limitations
- Trained on Delhi data from 2015 to 2020 only, and readings are entered by hand
- The advice text is rule-based general guidance, **not medical advice**
- The what-if tool scales today's readings only and shows the model's behaviour, not a proven cause and effect

## Future improvements
Live readings and weather through an API, seasonal event data (stubble burning, festivals), more cities and multi-day forecasts, other models, and advice validated by health experts.
