
# Rainfall-product comparison — progress note

**Date:** 23 November 2026
**Project:** When Does Concentrated Rainfall Sustain Dry-Season Streamflow?

## 1. Work completed

Daily NLDAS and Maurer forcing records were assembled for the 447 catchments
in the primary model sample. Potential evaporation was calculated using
`airGR::PE_Oudin` through R scripts called from Python.

NLDAS daily panel:
- 4,775,748 records
- 447 catchments
- No missing NLDAS forcing dates
- No duplicate daily dates
- PE missing values: 0
- PE negative values: 0

Maurer daily panel:
- 4,653,717 records
- 447 catchments
- No missing Maurer forcing dates
- No duplicate daily dates
- PE missing values: 0
- PE negative values: 0

The daily files with streamflow and PE were saved as:
- `nldas_daily_forcing_flow_pe.parquet`
- `maurer_daily_forcing_flow_pe.parquet`

## 2. Runoff-ratio diagnostics

NLDAS was checked over 1 October 1989 to 30 September 2009:
- Valid CAMELS comparisons: 446
- Pearson correlation: 0.97223
- RMSE: 0.05872
- MAE: 0.03429

The NLDAS correlation exceeds the guide's 0.95 threshold.

Maurer ends on 31 December 2008. Its diagnostic was therefore limited to
1 October 1989 to 31 December 2008:
- Valid CAMELS comparisons: 446
- Pearson correlation: 0.97682
- RMSE: 0.04769
- MAE: 0.02621
- Catchments with complete paired-day coverage: 444 of 447

Three Maurer catchments had incomplete paired-day coverage:
- 03281100: 1,461 missing paired days
- 05062500: 2 missing paired days
- 07373000: 1 missing paired day

## 3. Seasonal metrics and checks

Seasonal metrics were calculated using the original fixed recharge and dry
season definitions. Rainfall below 1 mm was set to zero for GP, dry-day
fraction and wet-day Gini calculations.

Maurer seasonal processing:
- Eligible seasonal observations: 12,125
- Successfully processed: 12,124
- Catchments represented: 447
- Duplicate catchment-season rows: 0
- Maximum absolute GP decomposition error: 3.33e-16

The observation for gauge 10263500, season 1997, had 184 recharge-season
days, 2.88 mm total rainfall and a maximum daily rainfall of 0.93 mm.
All days were below the 1 mm threshold. GP and wet-day Gini were undefined
for this all-zero thresholded series. This observation was excluded from
the GP comparison for all three products; the catchment itself was retained.

## 4. Common three-product sample

The final comparison uses identical catchment-season rows for Daymet,
NLDAS and Maurer:
- 12,124 observations per product
- 447 catchments
- Dry seasons beginning from 1981 through 2008
- No duplicate catchment-season keys
- No missing model variables
- `q_ante` and `ln_qdry` identical across products
- HUC-4 assignments identical across products

The combined long-format dataset contains 36,372 rows.

Fixed model definitions were used:
- `Gs = GP / 0.03108`
- `P_c2 = (P_s - catchment-specific mean P_s)^2`, calculated within the
  final common sample separately for each product.
- S1 includes gauge and season-year fixed effects.
- S2 includes catchment-specific rainfall-total slopes and HUC-2-by-year
  fixed effects.
- Standard errors are clustered by HUC-4.

## 5. Pairwise seasonal GP correlations

| Product pair | Pearson correlation | N |
|---|---:|---:|
| Daymet – NLDAS | 0.86606 | 12,124 |
| Daymet – Maurer | 0.91799 | 12,124 |
| NLDAS – Maurer | 0.89176 | 12,124 |

The products have positive and strong seasonal GP correlations.

## 6. Primary model results

Effects are percentage changes in following dry-season mean flow for a
one-unit increase in Gs. Values in parentheses are 95% confidence
intervals, in percent.

| Product | N | S1 effect (95% CI) | S2 effect (95% CI) |
|---|---:|---:|---:|
| Daymet | 12,124 | -4.92% (-8.22, -1.50) | -0.18% (-3.11, 2.85) |
| NLDAS | 12,124 | -7.24% (-10.68, -3.66) | -2.44% (-5.64, 0.87) |
| Maurer | 12,124 | -7.64% (-10.33, -4.87) | -3.15% (-5.43, -0.81) |

Under S2:
- Daymet: direction not supported; smallness supported.
- NLDAS: direction not supported; smallness not supported.
- Maurer: negative direction supported; smallness not supported.

The negative association is not equally supported across rainfall products
under S2. Maurer is the only product retaining directional support in S2.

## 7. Temperature-anomaly sensitivity

Maurer gauge 04213075 has an extreme temperature anomaly:
- 22 seasonal observations in the common panel
- Mean seasonal temperature: approximately -46.98 degrees C
- Minimum seasonal temperature: -48.51 degrees C
- PE is zero in the affected seasonal observations

All six models were re-estimated after excluding this catchment from all
three product panels:
- Sensitivity sample: 12,102 observations per product
- Catchments: 446

The model effects changed by less than 0.02 percentage points in all six
comparisons. The conclusions about direction and smallness under S2 did
not change. The original Maurer values remain unmodified; the anomaly is
flagged rather than corrected.

## 8. Files produced

Under `outputs/step4_rainfall_products/`:
- `nldas_daily_forcing_flow_pe.parquet`
- `maurer_daily_forcing_flow_pe.parquet`
- `nldas_runoff_ratio_validation.csv`
- `maurer_runoff_ratio_partial_validation_1989_2008.csv`
- `nldas_catchment_season_metrics_1981_2008.csv`
- `maurer_catchment_season_metrics_1981_2008.csv`
- `common_keys_daymet_nldas_maurer_1981_2008.csv`
- `daymet_final_common_panel_1981_2008.csv`
- `nldas_final_common_panel_1981_2008.csv`
- `maurer_final_common_panel_1981_2008.csv`
- `three_product_common_panel_1981_2008.csv`
- `three_product_GP_correlations.csv`
- `three_product_s1_s2_results.csv`
- `three_product_sensitivity_s1_s2_results.csv`
- `three_product_final_comparison_table.csv`
- `three_product_temperature_sensitivity_table.csv`
- `three_product_effect_plot_final.png`
- `three_product_effect_plot_final.pdf`

Relevant scripts are stored under `code/`, including the Maurer and NLDAS
PE scripts and the three-product model scripts.

## 9. Model addendum file check

Model addendum: `model_addendum_s1_s2_2026-11-23.md`
File exists: True

---

**Current conclusion:** The primary three-product rainfall comparison and
temperature-anomaly sensitivity analysis are complete. The GP association
is negative in all products under S1, but only Maurer retains directional
support under S2.
