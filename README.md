# Drivers of Taxi-Out Delays at EWR (June 2024)

**What operational, congestion, and weather factors influence taxi-out time at Newark Liberty International Airport (EWR)?**

Taxi-out time is the minutes between a plane leaving the gate and taking off. Long taxi-out times lead to missed connections, wasted fuel, and scheduling problems. This project joins public flight and weather records for 10,285 domestic departures and uses linear regression in R to explain what drives the wait.

## Key findings

- **Planes already taxiing matter most.** Each additional plane on the taxiway goes with about 2.3 more minutes of taxi-out time, holding the other factors constant.
- **Peak hours add about 3.4 minutes.** Median taxi-out time rises to 30 minutes for flights leaving between 8 and 9 p.m., from 17 minutes around noon.
- **Rain is not a clear driver in this data.** Rainy flights averaged 50 minutes and dry ones 25, but the 116 rainy flights come from only 17 hourly weather reports. With so few separate rain periods, the effect is not statistically significant.
- **The model explains about 40% of the variation in taxi-out time.** Much of the rest likely depends on things public data doesn't include, such as runway and gate assignments.

![Median taxi-out time rises from 16 minutes with 0 to 2 planes taxiing to 62 minutes with 21 or more](figures/taxi_out_by_planes_taxiing.png)

![Median taxi-out time by hour, lowest at 5 a.m. at 16 minutes and highest at 8 p.m. at 30 minutes](figures/taxi_out_by_hour.png)

## Results

| Model fit | |
| --- | --- |
| Adjusted R² | 0.398 |
| Average error (MAE) | 7.4 minutes |
| RMSE | 12.2 minutes |
| Flights | 10,285 |

These figures are measured on the same flights used to fit the model.

| Factor | Change in taxi-out time | 95% interval | p-value |
| --- | --- | --- | --- |
| Each additional plane already taxiing | +2.33 min | 2.02 to 2.64 | < 0.001 |
| Peak hour (6 to 10 a.m. and 4 to 8 p.m.) | +3.39 min | 1.60 to 5.18 | < 0.001 |
| Each later hour of the day | +0.32 min | 0.20 to 0.44 | < 0.001 |
| Rain | +14.21 min | -4.43 to 32.85 | 0.135 |
| Each additional 1 m/s of wind | -0.23 min | -0.66 to 0.19 | 0.282 |

The intervals and p-values use Newey-West standard errors, which allow for unequal variance and for flights close in time being alike. The 15- and 60-minute congestion counts, relative congestion, distance, temperature, dew point, and pressure are also significant at the 5% level. Some congestion variables have negative coefficients once the others are controlled for, so I interpret those carefully.

## Data

| Source | What it provides |
| --- | --- |
| BTS Reporting Carrier On-Time Performance | Flight-level data for EWR departures, including taxi-out time, departure details, delays and distance |
| NOAA Integrated Surface Database | Hourly readings from the airport's surface weather station, including temperature, dew point, pressure, wind, visibility, ceiling and rain |

**Cleaning and merging**

1. Kept EWR departures, and removed cancelled and diverted flights and rows with missing data.
2. Created operational variables, such as peak-hour and weekend indicators, flights departing in the previous 15 and 60 minutes, and the number of planes already taxiing at departure.
3. Matched each flight to the closest routine hourly weather report, converting between local time and UTC, and created rain, fog, and low-ceiling flags.

## Method

1. Fit a full linear regression model with all research-relevant predictors.
2. Used stepwise selection by AIC to build a simpler final model.
3. Checked the model's assumptions with VIF for multicollinearity, residual plots, Cook's distance, and Durbin-Watson for autocorrelation.
4. Reported Newey-West results, because the diagnostics showed unequal variance and autocorrelation (Durbin-Watson 1.12).

Taxi-out times are right-skewed, with some flights waiting over 100 minutes. These are real delays, so they stay in the data.

## Limitations

- Runway and gate assignments aren't publicly available, and both affect taxi-out time.
- The data covers domestic departures only. International flights share the same taxiways but aren't included.
- One month of data holds few rain periods, so it can't settle how much rain matters.
- The model explains patterns. It isn't built to predict individual flights. For that, see [Predicting Taxi-Out Times at EWR](https://github.com/sriyavemuri/predicting-taxi-out-at-ewr).

## Files

| File | Contents |
| --- | --- |
| `RegressionFinalProjectCode.R` | Full analysis, including models, stepwise selection, diagnostics and robust results |
| `EWR_June24_Dataset.csv` | Cleaned, merged dataset (10,285 flights, 28 columns) |
| `figures/` | Charts used on this page |

To run it, open `RegressionFinalProjectCode.R` in R or RStudio with the CSV in the same folder. It needs the MASS, car, lmtest, and sandwich packages.

## Background

This began as a team project with Matt, Krupali, and Khushi for Applied Regression Analysis (Rutgers MBS, Spring 2026), where I prrimarily worked on data collection, cleaning, and merging. I have continued developing it on my own since, including the current dataset, the robust tests, and the charts.
