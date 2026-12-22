# Bike Rental Demand Modeling & Forecasting

[Access the Full Report Here](Bike-Rental-Report.pdf)

[View the Knitted R Script Here (HTML)](Bike-Rental-Demand.html)

## Summary

This project investigates how time and weather variables are associated with demand for registered and non-registered users of Capital Bikeshare's bike rental system in Washington D.C.

**Research Questions:**
1.	How do hour of day, day of year, working day, and long-term trend relate to hourly demand?
2.  After accounting for RQ1 factors, how do weather conditions relate to demand?
3.	Does the weather association differ between working and non-working days?
4.  Do registered and casual riders differ in their responses to working day, weather, and trend?
5.  How well can next week's hourly demand be predicted, and does adding weather information improve prediction accuracy?

**Key Findings & Recommendations:**
-	Holding the cycles and weather fixed, hourly rentals were about 1.71 times higher each year (95% CI 1.66–1.76), or roughly 2.9 times higher over the two years. Demand growth is unlikely to continue at this magnitude indefinitely, so expect a flattening of the growth rate over time.
-	Expect lower demand in severely inclement weather. Mist/light precipitation was associated with about 4% fewer rentals (ratio 0.96, CI 0.95–0.98); heavier rain or snow with about 18% fewer (ratio 0.82, CI 0.81–0.84). 
-	There was not significant evidence that weather effects differ between working days and non-working days (interaction p = 0.90).
-	Registered and casual riders behave very differently and require separate planning. Registered users show an increase in demand on working days by about 15% over non-working days, and clear peaks in demand around the normal commuting hours. Demand from casual users is about half as much on working days as it is on non-working days, and usage is spread smoothly across the day from around 10:00 AM to 7:00 PM.
- Casual riders react more to rain and grew more slowly (1.49× vs 1.72× per year).
- Overnight hours from midnight to 5:00 AM consistently show very low usage for all days and user types. This is the best time to perform maintenance and rebalancing of bikes across stations.
-	Compared to a simple forecast using the total users from the same hour one week prior, the XGBoost prediction model improved by 25-30%. Use weather forecasts to predict demand one week ahead, and update the model and accuracy measures as new data arrives.


-------------------------------------------------------------

## Data Structure & Background

### Data Dictionary

The data are hourly Capital Bikeshare rentals from January 1, 2011 to December 31, 2012 combined with weather and calendar information. Each row is one hour, and there are **n = 17,737** hours of data. The outcome is the total count, which is the sum of registered and casual riders. 

[View Variable Descriptions Here](Data%20Dictionary%20-%20Bike%20Rentals.pdf)

Some hours are absent from the file. Several of the longest gaps overlap with major storms in the D.C. area (e.g., a 12-hour gap during Hurricane Irene, August 2011). These gaps were flagged so that autocorrelation is not carried across them (AR(1) time series restarts). The gaps were not treated as having zero rentals, because there was no explanation in the dataset documentation about why all of these hours were missing.

### Access

Download the 2 csv files in this repository to your working directory:
- [Hourly Data](hour.csv) - used for main analysis
- [Daily Aggregated Data](day.csv) - used for explanatory analysis only

### Data Sources
Fanaee-T, H. (2013). Bike Sharing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894.

---------------------------------------------------------------------------------
## Running the Script

**Requirements:**
- R 4.3 or later
- Packages: tidyr, dplyr, lubridate, ggplot2, patchwork, astsa, mgcv, DescTools, xgboost, itsadug, rsample, purrr

Run all chunks of the project [R markdown file](Bike-Rental-Demand.Rmd) in order, or knit the document. 

Running the full script can take upwards of 7 hours. Chunks 1 - 19 (up to the XGBoost models in RQ5) can be run in minutes. 


--------------------------------------------------------

## Methodology & Modeling Notes

Hourly counts are over-dispersed, and have smooth, nonlinear patterns in hour and season. There is temporal autocorrelation that must be accounted for, and interpretability is important for answering research questions 1-4. Therefore, we fit negative binomial GAMs with a log link using the `mgcv` package for RQ1 – RQ4. GAMs let the data determine the shape of the cycles without choosing a polynomial form in advance, and the log link gives easily explained multiplicative effects

Cyclic cubic splines were used for hour of day (separately for working and non-working days) and day of year so that 23:00 connects to 00:00 and December 31st to January 1st, with a linear day index for the long-term trend, and a linear working-day status effect. 

Temperature and humidity tensor interaction terms were dropped because of concurvity with time of year.

To compare effects for the two different user groups, the full model was re-fit separately for each group, and effect sizes were informally compared.

Three predictive models were compared: The full GAM model, BAM with AR(1) errors, and an XGBoost model. Each of the models were fit using two different methods of calculating total users: summing the predictions for separate registered and non-registered user models, and a pooled model with user type as a factor which interacted with all other terms in the model. All models and specifications were compared to a simple baseline model which predicted the total users from the same time one week prior.

---------------------------------------------------------------------------------
## Limitations: 

-	All results are associations, not causal effects.
-	AR(1) with non-Gaussian BAM gives approximate p-values; small autocorrelation remains at lags 2 and 24.
-	Seasonal and trend estimates rely on only two years of data. Findings cannot be generalized to other years.
-	With 17,000+ hours, tiny effects are statistically significant but small in practice.
- Observed weather was used, and rare events (i.e. Hurricane Sandy) were missed. Archived weather forecasts from one week prior to the date should be used to determine true forecasting model accuracy based on data available at the time of forecasting.

