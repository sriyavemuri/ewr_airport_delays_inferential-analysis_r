# Drivers of Taxi-Out Delays at EWR (June 2024)

**What operational, congestion, and weather factors influence taxi-out time at Newark Liberty International Airport (EWR)?**

Taxi-out time is the minutes between a plane leaving the gate and taking off. Long taxi-out times lead to missed connections, wasted fuel, and scheduling problems. This team project for Applied Regression Analysis (Rutgers MBS, Spring 2026) uses linear regression in R to explain what drives them.

## Key findings

- **The final model explains about 32% of the variation in taxi-out time** (adjusted R² = 0.322), with an average error of about 8 minutes (MAE) and an RMSE of about 13 minutes. The overall F-test is highly significant.
- **Surface congestion at departure** has a positive effect. When more aircraft are taxiing at once, flights spend longer on the ground.
- **Peak-hour flights** and **rainy conditions** are associated with longer taxi-out times.
- Hour of day, 60-minute congestion, relative congestion, wind speed, temperature, and pressure are also significant. Some congestion variables have negative coefficients once the others are controlled for, so we interpret those carefully.

A moderate R² is expected here. Airport operations depend on many real-time factors that public data doesn't capture.

## Data

| Source | What it provides |
| --- | --- |
| BTS Reporting Carrier On-Time Performance | Flight-level data for EWR departures, including taxi-out time, departure details, delays and distance |
| NOAA Integrated Surface Database | Hourly weather at the airport, including temperature, dew point, pressure, wind, visibility, ceiling and rain |

**Cleaning and merging**
1. Kept EWR departures, and removed cancelled flights and rows with missing data.
2. Created operational variables, such as peak-hour and weekend indicators, flights departing in the previous 15 and 60 minutes, and surface congestion at departure.
3. Matched each flight to the closest hourly weather observation, and created rain, fog, and low-ceiling flags.

The final dataset has **9,327 flights and 28 columns** (`EWR_June24_Dataset.csv`).

## Method

1. Fit a full linear regression model with all research-relevant predictors.
2. Used stepwise selection by AIC to build a simpler final model, which dropped 4 weaker predictors.
3. Checked the model's assumptions with VIF for multicollinearity, residual plots, Cook's distance, and Durbin-Watson for autocorrelation.

The diagnostics showed unequal variance and some autocorrelation. The taxi-out times are right-skewed, with some flights waiting over 100 minutes. We kept these real extreme delays and documented the issues as limitations, rather than removing data to make the model look better.

## Limitations

- Runway and gate assignments aren't publicly available, and both affect taxi-out time.
- The data covers domestic departures only. International flights, which often get priority, aren't included.
- The model identifies major patterns. It isn't built to predict individual flights. For a predictive approach, see my [Predicting Taxi-Out Times at EWR](https://github.com/sriyavemuri/predicting-taxi-out-at-ewr) project.

## Files

| File | Contents |
| --- | --- |
| `RegressionFinalProjectCode.R` | Full analysis, including models, stepwise selection and diagnostics |
| `EWR_June24_Dataset.csv` | Cleaned, merged dataset (9,327 flights) |
| `Regression Group Project Final.pptx` | Final presentation slides |
| `Regression Project Script.pdf` | Presentation script |

To run it, open `RegressionFinalProjectCode.R` in R or RStudio with the CSV in the same folder.

## Team

Built with Matt, Krupali, and Khushi. I led data collection, cleaning, and merging.
