# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

This project forecasts air temperature exactly one elapsed hour ahead at Foster Weather Station and Oak Street Weather Station in Chicago. The frozen release contains 50,895 hourly sensor readings from local January 1, 2022 through December 31, 2024. Each forecast represents one station at one cutoff hour, using measurements available at the hour or earlier.
The selected model was scikit-learn Ridge regression with alpha=10.0 and random_state=217. Across 8,279 test forecasts from July through December 2024, Ridge achieved an MAE of 0.438240°C, compared with 0.506466°C for persistence- a reduction of approximately **0.06823°C(13.4%7)**. The improvement held separately across both staions and all six test months, although its magnitude varied. These results apply to the evaluated stations and period, not nevcessarily to other locations or future years.

## Data and Cleaning

All seven release-audit checks passed: filename, SHA-256, byte size, row count, column count, column names, and source time zone.The file contained 15 columns and 4,731,351 bytes. Checking the fingerprint mattered because the analysis was intended to use one fixed release, not a changing live dataset.

Each station had 26,304 expected elapsed hours. Foster had 25,407 valid source hours, or **96.59%coverage**, leaving 897 missing hours. Oak street had 25,482 valid source hours, or **96.88% coverage**, leaving 822 missing hours. These are source-row coverage measures, not percentages of complete sensor records.

The original timestamps were Chicago wall-clock times without an explicit time zone. They were parsed, localized to 'America/Chicago' with 'ambiguous="NaT"' and 'nonexistent="NaT"', and converted to UTC. Six rows were rejected by the station-time rule, leaving **50,889 cleaned observations**. The assignment identifies these rejected time as ambiguous fall-back hours. Without an offset, the repeated local hour cannot be assigned to one UTC instant reliably. UTC therefore provides a consistent meaning for a one-hour forecast across daylight-saving changes.

Unreadable sensor values are converted to missing, and the specified inclusive ranges and precipitation-code rules were applied. The audit recorded three values set to missing: one interval-rain value, one wind-speed value and onw maximum-wind-speed value. It also recorded **5,044 solar-radiation values between -20 and below 0 changed to zero**. Other sensor rules changed no values. Invalid readings were not used as a reason to discard an otherwise usable row, and the observations were not filled, interpolated, or clipped.

Missingness also reflected differences between stations. Foster's wet-bulb temperature, rain-intensity, total rain, and precipitation-type column were entirely missing in its cleaned observations. This is different from recording zero rainfall. None of these four columns are included in the fixed predictor set.

The complete panel containes **52,608 station-hour rows**, preserving absent observations as gaps. Foster had 422 gap runs and Oak street had 375; the longest run was **104 hours at each station**. This follows an important lession from Lecture 10's Mauna Loa CO2 example:removing missing weeks before shifting can accidently turn a one-week target into a longer forecast. Here, keeping every hour prevents a lag or target from jumping across a sensor outage.


![Release exploration](output/q1_visualizations.png)

## Patterns

All pattern analysis used only eligible training targets before local january 1, 2024. The monthly summary showed a clear seasonal cycle. In 2022, Foster's mean temperature rose from **-5.80°C in January to 23.20°C in July**. Oak Street rose from **-4.40°C to 24.17°C**over the same months. Oak Street was warmer in both comparisons, but these descriptive differences do not identify their cause.
The training-only figure also showed a daily cycle: temperatures were lowest around the early morning and highest around 15:00 local time. Across the hourly groups, Foster's mean ranged from approximately **8.83°C to 12.18°C**, and Oak Street's from **10.44°C to 13.18°C**. These are averages across the training period, not the expected temperature on a particular day.

The current predictor correlation matrix showed a modest positive association between air temperature and solar radiation (**r=.270**) and  a negative association with baromateric pressure (**r = -0.225**). These are training-period patterns, not evidence that either variable causes temperature changes or necessarily improves forecasts. Lecture 10's diabetes example makes a related distinction: an estimated BMI association does not establish the effect of changing a patient's weight. Likewise, descriptive weather associations should not be interpreted as causal effects.

![Training patterns](output/q5_patterns.png) 


## Forecast Design

The target was the station's air temperature at *cutoff plus one elapsed hour**. It was constructed with a station-grouped 'shift(-1)' on the completely hourly panel. A row was eligible only when both its current and next-hour temperatures were available. Missing values in other predictors did not make it ineligible. The persistence baseline predicted the cutoff temperature without adjustment.

The 19 fixed predictors included station identity; seven current sensor readings; sine and cosine of current wind direction; temperature lags of 1, 24, and 168 hours; a 24-hour temperature mean; the one-hour temperature change; and sine/cosine encodings of the target's local hour and day of year. The rolling mean included the cutoff and the previous 23 hours, ignoring missing values. All shifts and rolling calculations were grouped by station. Target calender values are known at forecast time and did not use future sensor measuremnets. The feature manifest documented offsets no later than the cutoff, with the rolling mean covering offsets -23 through 0.

Splits were based on target time, using Chicago local-midnight boundaries. Training contained **33,498 rows** before January 1, 2024; validation contained **8,293 rows** from january through June 2024; and test containes **8,279 rows** from July through December 2024. A random split was avoided because it would mix earlier and later weather observations.

The pipeline used  a 'ColumnTransformer' with 'OneHotEncoder*=(handle_unknown="ignore", sparse_output=False)' for station identity and median imputation for numeric predictors, without adding scaling. Two Ridge candidates were fitted on training rows only. Validation MAE was 0.564213°C for alpha 1.0 and 0.564185°C for alpha=10.0, compared with 0.616758°C for persistence. Ridge with 'alpha=10.0' and 'random_state=217' was selected using validation MAE, although the difference between candidates was negligible. Its settings and predictor list were frozen beore the updated test evaluation.

Lecture 10 weekly CO2 bulletin provides useful comparison:repeating the current reading was already a strong baseline, so a fitte dmodel needed to demonstrate added value on later observations. The same principle guided thiis analysis. After Q7, the settings and predictor list were frozen. Q8 rebuilt the same pipeline, fitted it on the train plus validation, and evaluated the held-out test period without using test results to select new settings.


## Model Results

MAE and RMSE are reported in degree celcius. Metrics were calculated from unrounded predictions; values below are rounded for presentation purpose.
| Evaluation set | Model | MAE | RMSE | R2 | n |
| --- | --- | --- | --- | --- | --- |
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | student_model | 0.564 | 0.980 | 0.990 | 8293 |
| Test | persistence_baseline | 0.506 | 0.780 | 0.993 | 8279 |
| Test | student_model | 0.438 | 0.701 | 0.995 | 8279 |


Ridge reduced validation MAE from 0.616758°C to 0.564185°C. On 8,279 test forecasts, it reduced MAE from 0.506466°C ro 0.438240°C, an improvement of approximately 0.06823°C(13.47%). Test RMSE also decreased from 0.779808°C to 0.701002°C. The MAE improvement held at both stations: Foster decreased from 0.520234 ro 0.437057 across 4,153 forecasts, while Oak Street decreased from 0.492608 to 0.439431 across 4,126 forecasts the absolute improvement was larger at Foster. The improvement also held in every test month from July through December 2024. Monthly MAE reductions ranged from 0.03291°C in Sepetember to 0.11915°C in October. Thus, the overall advantage was consistent across both stations an dall six months, although its magnitude varied. These findings described the evaluated stations and period, not guaranteed performance at other locations or in future years.

Validation permutation importance showed the greatest reliance on current air temperature: shuffling it increased MAE by approximately **10.46°C**, indicating that the fitted model relied strongly on that predictor. This measures model reliance under permutation, not a causal effect or the improvement guaranteed by including the feature. Other measured increases included 0.0461°C for the one-hour temperature change and 0.026463°C for the past-24-hour mean. These results described the fitted model's reliance on its inputs. As the lecture's permutation exmple caustions, shiffling related measuremnets break their natural relationships, so these values are not causal effects or guaranteed gains from adding individual deatures,


![Final model results](output/q8_final_visualizations.png)


## Limitations

[Give concrete limitations tied to the two-station release, sensor missingness, predictors, chronological evaluation, or deployment assumptions.]

The release covers only two Chicago beach stations and three years. Results may not transfer to inland locations, other climates, or later years. The test period is one six-month window ranther than a full annual cycle, and no uncertainity interval was estimated for the imporvement over persistence.

Evaluation reuired an observed current temperature and an observed next-hour target. Consequently, the reported errors describe eligible hours, not performance during outages. The 104-hour gap show why this distinction matters. Median imputation allow predictions when other input are missing, but does not recover the actual weather during those missing measurements.

The model assumes that each hour's sesnor readings are available when the forecast is made. We did not test the effcet of reporting delayes, pater corrections, or live sensor failures. The simple Ridge model and calender featues may also miss sudden or complex wether changes. Because the predictors were measured on different scales and were not standardized. Ridge's penaly affected them differently. These results therefore apply to the specific model and preprocessing step used in this project.

The workflow is organized for reproducibility: Q1-Q8 save immediate artifacts, Q7 records the regressor sesttings and preictor order, and Q9 reports the saved metrics. All nine notebooks were run from fresh kernel in order, and their outputs were saved.. The uploaded artifacts alone do not verify that every notebook rerun successfully. Overall the results support a modest improvement over a strong resilient basleine for the evaluated hours, not a claim of deployment readiness.

