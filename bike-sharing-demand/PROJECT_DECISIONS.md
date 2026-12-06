# Project Decisions — Bike Sharing Demand Prediction

## 1. Business Context

### Original Business Request

We operate a bike-sharing service. Using historical hourly data, build a model that predicts bike rental demand so our operations team can plan bike availability.

### Intended Consumer

The primary intended consumer of the predictions is the operations team, which will use demand estimates to support fleet availability and operational planning.

## 2. Business Objectives

We will investigate two competing operational objectives.

### Scenario A — Fleet Efficiency and Cost Control

Minimise unnecessary fleet allocation, repositioning and associated operational costs while maintaining an acceptable level of bike availability.

- Overprediction may result in excess bikes, unnecessary repositioning and operational costs.
- Underprediction may result in insufficient availability and lost rental opportunities.

### Scenario B — Customer Availability and Service Level

Prioritise bike availability and minimise shortages, accepting potentially higher fleet allocation and operational costs.

- Underprediction may result in stockouts, lost rentals and customer dissatisfaction.
- Overprediction may result in excess bikes and additional operational costs.

## 3. Confirmed Decisions

| ID | Decision | Rationale |
|---|---|---|
| D-01 | Use the hourly dataset (`hour.csv`). | It provides more granular information about demand patterns than daily aggregates. |
| D-02 | Treat rental demand as a numerical prediction problem (regression). | The intended output is an estimate of rental counts rather than a demand category. |
| D-03 | Explore both fleet-efficiency and customer-availability optimization scenarios. | The operational consequences of overprediction and underprediction differ. |

## 4. Working Assumptions

| ID | Assumption | Reason | Revisit when |
|---|---|---|---|
| A-01 | Hourly demand prediction is the initial modelling direction. | The source data provides hourly observations. | Evidence from data investigation or modelling suggests a different prediction granularity is more appropriate. |
| A-02 | Actual rental count (`cnt`) is our initial target variable. | It represents observed total rentals. | We discover that observed rentals do not adequately represent actual demand. |
| A-03 | Weather information is assumed to be available at prediction time through an external forecast source. Historical weather observations will be used as proxies for forecast inputs during initial modelling. | Allows us to investigate the predictive value of weather features without a confirmed operational weather-data source. | Actual forecast availability, timing or data quality is established, or modelling evidence suggests this assumption needs revision. |
| A-04 | The initial model will predict demand one hour ahead. | Provides a clear prediction horizon for hourly demand forecasting. | Business requirements or modelling evidence suggest a different horizon. |
| A-05 | Predictions will initially be assumed to be generated one hour before the target hour. | Provides a simple initial operational lead-time assumption. | Operational requirements or modelling evidence suggest a different lead time.

These assumptions are provisional modelling choices, not confirmed stakeholder requirements.

## 5. Open Business Questions

| ID | Question | Why it matters |
|---|---|---|

## 6. Closed Questions

| ID | Question | Resolution | Reason |
|---|---|---|---|
| Q-01 | Should predictions be hourly, daily or both? | Closed — hourly prediction selected as the initial modelling direction. | The source dataset provides hourly observations. We will proceed with hourly prediction and revisit this direction if data investigation or modelling provides a reason to change it. |
| Q-02 | How far ahead must demand be predicted? | Closed provisionally — one-hour-ahead prediction selected. | Provides a practical initial prediction horizon for hourly demand forecasting. No stakeholder is available to confirm the actual requirement. |
| Q-03 | How much advance notice does the operations team require? | Closed provisionally — assume predictions are generated one hour before the target hour. | Provides an initial operational lead-time assumption. Actual operational requirements are unknown. |
| Q-04 | Is future weather forecast information available at prediction time? | Closed provisionally — assume weather forecast information is available. | No business stakeholder is available to confirm this. Historical weather observations will serve as proxies during initial modelling. This is an experimental assumption, not a confirmed operational capability. |
| Q-05 | Does the business require location-specific predictions? | Closed for this project — assume aggregate system-wide demand prediction. | The available dataset contains no location identifiers or location-specific rental counts. Location-level modelling is therefore outside the scope of this project. |
| Q-06 | What are the relative financial or operational costs of overprediction and underprediction? | Closed — no specific cost assumptions will be made. | There is no business stakeholder to provide actual cost information. Both optimization scenarios can still be investigated using prediction-error metrics and experimental penalty ratios without claiming to represent actual business costs. |
| Q-07 | Does observed rental count adequately represent actual customer demand? | Closed — observed rental count (`cnt`) selected as the initial modelling target. | It is the available measure of rental activity. We will investigate its limitations, particularly whether unavailable bikes result in unmet demand that is not captured by recorded rentals. If evidence indicates that `cnt` inadequately represents demand, we will reconsider the target. |

## 7. Initial Modelling Implications

1. `cnt` is the initial target variable.
2. `casual` and `registered` must not be used as predictors because they directly sum to `cnt` and would not be available before the rentals occur.
3. Weather features will initially be considered as candidate predictors, assuming forecast information is available at prediction time. Historical weather observations will serve as proxies during initial modelling.
4. `atemp` is excluded from the initial candidate feature set due to its very strong linear correlation with `temp` (Pearson correlation: 0.9877) and substantial overlap in temperature-related information. This is an initial feature-selection decision, not evidence that atemp has no independent predictive value.
5. Model validation must reflect the intended prediction scenario. For future-demand prediction, chronological validation should be considered instead of relying on random train/test splitting.
6. Model evaluation must consider both overprediction and underprediction, not just overall prediction accuracy.
7. Actual rental counts may underestimate latent demand when bike availability constrains rentals.
8. The dataset contains 165 fewer hourly records than the expected 17,544. Incomplete coverage occurs across 76 dates, including substantial gaps on some dates. The reasons for missing records are unknown. Missing observations will not be treated as zero demand or imputed without supporting evidence. Their potential impact will be considered during model validation and evaluation.
9. `instant` is a sequential record identifier and will be excluded as a predictor. It may be retained for record traceability or ordering where useful.

## 8. Decision History

| Date | Update |
|---|---|
| 2026-11-08 | Initial business objectives, optimization scenarios, confirmed decisions, working assumptions and open questions documented. |
| 2026-12-06 | Documented incomplete hourly coverage, weather availability assumption, and initial feature considerations following data exploration. |

This document will evolve as data investigation provides evidence and business assumptions are refined.

Decisions should be revisited when new evidence, constraints or requirements justify a change.