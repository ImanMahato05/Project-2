# Dated Addendum — S1/S2 Same-Sample Correction

**Date:** 1 December 2026

**Project:** When Does Concentrated Rainfall Sustain Dry-Season Streamflow?

## 1. Reason for this correction

The original Daymet S1 and S2 models were fitted using
different numbers of observations.

S1 initially used 14,863 observations, whereas S2 used
14,862 observations because fixest automatically removed
one fixed-effect singleton.

Following instruction, S1 was refitted using
exactly the observations retained by S2.

## 2. Observation removed by S2

The excluded observation was:

- Catchment: 01073000
- HUC-4: 0106
- Season year: 2014
- Original row: 34

The resulting common sample contains:

- 14,862 catchment-season observations
- 447 catchments
- 112 HUC-4 clusters

## 3. Corrected same-sample model comparison

Both specifications were refitted using the same
14,862 observations.

| Model | Observations | Effect | 95% confidence interval |
|---|---:|---:|---:|
| S1 | 14,862 | -4.041% | [-7.120%, -0.860%] |
| S2 | 14,862 | +1.576% | [-1.195%, +4.425%] |

Additional results:

- S1 p-value: 0.01366
- S2 p-value: 0.26499

The actual estimation row indices were compared.
Both models used exactly the same observations.

## 4. Interpretation

S1 shows a negative association, with its confidence
interval entirely below zero.

S2 does not show a detectable direction because its
confidence interval includes zero.

However, the entire S2 confidence interval lies within
the project's -5% to +5% smallness interval.

Therefore, the negative association observed in S1
is not supported as a negative direction under S2.

The S2 result is classified as small under the
pre-specified criterion.

The corrected S1 estimate is almost unchanged from
the original estimate. The substantive interpretation
therefore remains unchanged.

## 5. Checks completed

- S2-excluded observation identified.
- Corrected common sample prepared.
- No missing values in required model variables.
- S1 refitted on the S2 sample.
- S2 refitted on the same sample.
- Both models retained 14,862 observations.
- Actual estimation rows are identical.
- HUC-4 clustered standard errors retained.
- Corrected estimates and confidence intervals saved.

## 6. Output files

The corrected analysis generated:

- step3_daymet_s1_s2_same_sample_comparison.csv
- step3_daymet_s1_same_sample_model.rds
- step3_daymet_s2_same_sample_model.rds
- step3_daymet_s1_s2_same_sample_rows.csv
- step3_daymet_s2_dropped_rows.csv
- step3_daymet_same_sample_models.R

**Status:** Same-sample S1/S2 model correction completed.
The addendum is ready for repository review and commit.
