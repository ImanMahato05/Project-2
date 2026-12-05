# Model Addendum — S1 and S2 Specifications

**Date:** 23 November 2026

**Project:** When Does Concentrated Rainfall Sustain Dry-Season Streamflow?

## 1. Purpose

This document records the two model specifications that will
be used for the analyses from Step 3 onwards.

Every model will be estimated under both S1 and S2, with
standard errors clustered by HUC-4.

The specifications will be used for the Daymet analysis,
the comparison of rainfall products, and the subsequent
explanatory models.

## 2. Model S1 — Baseline specification

ln_qdry ~ Gs + P + P_c2 + T + PE + q_ante
          + P_dry + PE_dry | gauge_id + season_year

S1 includes catchment fixed effects and season-year fixed effects.

## 3. Model S2 — Flexible rainfall and regional-year specification

ln_qdry ~ Gs + P_c2 + T + PE + q_ante
          + P_dry + PE_dry | gauge_id[P] + huc2^season_year

S2 allows the recharge-season precipitation slope to vary
across catchments and includes HUC-2-by-season-year fixed effects.

The HUC-2 code is derived from the first two digits of HUC-4.

## 4. Fixed variable definitions

- Gs = GP / 0.03108 for every rainfall product.
- P_c2 = (Ps - catchment mean of Ps)^2.
- Storage is log-transformed before standardisation.
- Climate descriptors are aridity, mean precipitation,
  and mean wet-day depth.
- Standard errors are clustered by HUC-4.

## 5. Interpretation rules

Direction and smallness are assessed separately.

Direction:
- Negative direction is detected when the 95% interval
  lies entirely below zero.
- Positive direction is detected when the 95% interval
  lies entirely above zero.
- If the interval contains zero, no direction is detected.

Smallness:
- An effect is classified as small when the entire 95%
  interval lies within -5% to +5%.

A finding is reported as supported only if it holds under S2.

## 6. Daymet reference results

S1:
- Effect: -4.04%
- 95% interval: -7.12% to -0.86%

S2:
- Effect: +1.58%
- 95% interval: -1.19% to +4.43%

These values are reference checks for the current Daymet panel.
They are not values to be imposed on the estimated models.

## 7. Estimation sample

The initial Daymet analysis uses the Stage 0 primary
log-linear model panel.

The sample contains:
- 14,863 catchment-season observations
- 447 catchments
- 112 HUC-4 clusters

The same sample must be used for S1 and S2.

## 8. Model sequence

The S1 and S2 specifications will be applied consistently
to the main models and subsequent explanatory analyses.

No interaction model will be fitted until this specification
has been committed to the project repository.
