# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

A linear regression forecast air temperature one hour ahead more accurately than persistence (repeating the current temperature). On 8,279 test forecasts from July 1 to December 31, 2024 (Chicago time) at the Foster and Oak Street weather stations, it lowered mean absolute error (MAE) from 0.506 °C to 0.438 °C, an improvement of 0.068 °C (13%). The model was more accurate at both stations and in all six test months, but the gain is small in absolute terms because persistence is already very accurate one hour ahead.

## Data and Cleaning

The release matched its manifest on all seven audit checks (file name, SHA-256, 4,731,351 bytes, 50,895 rows, 15 columns, column names and the America/Chicago time zone). Six rows were rejected because their Chicago time was ambiguous (the repeated 01:00 hour from daylight saving time fall-back nights in 2022-2024), which left 50,889 rows. Each station could report 26,304 elapsed hours. Foster recorded 25,407 (96.6%, 897 hours missing in 442 gap runs) and Oak Street 25,482 (96.9%, 822 hours missing in 375 runs). The longest gap at each station was 104 hours.

In cleaning, I set three readings to missing (one interval rain value of -0.9 mm at Oak Street, one wind speed, and one maximum wind speed outside their limits) and changed 5,044 small negative solar readings (-20 to 0 W/m^2) to zero. All other valid readings were kept. The analysis also separates two kinds of missingness. A missing reading stays in the row the station sent, e.g., Foster has no wet-bulb, rain-intensity, total-rain, or precipitation-type sensor, so those fields are 100% missing in its retained rows. A missing hour has no row at all. The hourly panel keeps those hours as rows with `source_observed = False`, so a 1-hour lag always means one elapsed hour.

![Release exploration](output/q1_visualizations.png)

## Patterns

Training targets (2022-2023; 33,498 eligible hours) show a strong seasonal cycle, with the mean temperature rising from -2.3 °C in January to 23.3 °C in July. A smaller daily cycle ran from a low near 06:00 (9.6 °C) to a peak near 15:00 (12.7 °C), and Oak Street ran about 1 °C warmer than Foster at nearly every hour. Among the current readings, temperature correlated most with solar radiation (r = 0.27), so sunnier hours tend to be warmer. This correlation is weak and mixes the daily and seasonal cycles, so it does not show that solar radiation improves a one-hour forecast. 

![Training patterns](output/q5_patterns.png)

## Forecast Design

Each forecast is issued at a cutoff hour and predicts the station's temperature one elapsed hour later. Persistence uses only the current temperature. The model uses 19 predictors available at the cutoff: the station; seven current readings; wind direction as sine and cosine; temperatures 1, 24, and 168 hours earlier; the mean of the cutoff hour and the preceding 23 hours; the one-hour change; and the Chicago target hour and day of year as sine and cosine. The feature manifest confirms that every predictor's latest offset is 0 or earlier. Each row was assigned to a split by its target time using Chicago-midnight boundaries, resulting in 33,498 training rows (2022-2023), 8,293 validation rows (January-June 2024), and 8,279 test rows (July-December 2024). The pipeline learned its median fills and coefficients from training rows only. Linear regression (validation MAE 0.564 °C) narrowly beat a random forest (0.566 °C) and persistence (0.617 °C), and was selected as the simpler model since the two candidates differed by only 0.0015 °C. Its settings were then frozen, refit once on the training and validation rows, and scored on the test period once.

## Model Results

| Evaluation set | Model | MAE | RMSE | R2 | n |
| --- | --- | --- | --- | --- | --- |
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | student_model | 0.564 | 0.980 | 0.990 | 8293 |
| Test | persistence_baseline | 0.506 | 0.780 | 0.993 | 8279 |
| Test | student_model | 0.438 | 0.701 | 0.995 | 8279 |

The model lowered MAE by 0.053 °C on validation and 0.068 °C on test, and its RMSE was lower on both, so it also reduced the larger misses. The test result held at both stations. At Foster, MAE fell from 0.520 to 0.437 °C (-0.083), and at Oak Street it fell from 0.493 to 0.439 °C (-0.053), so the gain was smaller where persistence was already more accurate. The model won in every test month, with the largest gain in October (0.633 to 0.514 °C) and the smallest in September (0.451 to 0.418 °C). Permutation importance shows that the current temperature dominates the model (shuffling it raises MAE by about 10.5 °C), while the one-hour change and day-of-year terms add small corrections. That explains why the model improves on persistence only modestly. 

![Final model results](output/q8_final_visualizations.png)

## Limitations

Both forecasts were scored only on eligible hours, when the current and next-hour temperatures were both recorded. That excludes 897 (Foster) and 822 (Oak Street) hours without records, including gaps up to 104 hours long, so the comparison says nothing about performance during or right after sensor outages, which is exactly when a forecast might be most needed. The test also covers a single July-December period at two lakefront stations, so the 0.07 °C gain may differ in winter and spring months or at inland sites, and a difference this small may not change any practical decision.
