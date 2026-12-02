# Reported kidney disease in older adults with discordant filtration markers

Aggregate results for the manuscript by Xiao Lv, Yuanfang Zou and Liuyi Yang. The tables reproduce the displayed values, units, rounding and disclosure suppressions in the manuscript and its supplement. An em dash denotes a withheld or unavailable value as indicated in the table notes.

## Tables

[Table 1. Age-aligned analytic samples](tables/table_1.csv)

Both samples include participants aged ≥65 years. Estimated glomerular filtration rate (eGFR) is expressed in mL/min/1.73 m². Values <60 are classified as low. Counts refer to the selected samples. A dash indicates that a count and its corresponding percentage were withheld for disclosure control. A positive report means that the participant recalled a previous kidney disease diagnosis.

[Table S1. Participant characteristics](tables/table_S1.csv)

Age ≥65 analytic samples. Groups use eGFR <60. Sex reflects recorded survey coding. IQR, interquartile range. Combined eGFR and outcome counts appear in Table 1.

[Table S2. Missingness after age alignment](tables/table_S2.csv)

Counts refer to participants included in the analysis. Eligibility required complete data on the selection variables, so these variables have no missing values in this table. The Results section describes exclusions from the source samples. The supplementary models specify how each handles missing comorbidity data. A dash marks a withheld count.

[Table S3. Cohort-specific logistic standardisation](tables/table_S3.csv)

All models include participants aged ≥65 years. Within each model, both groups are standardised to the covariate distribution of the pooled sample. The combined model adds a linear term for combined eGFR. The restricted model adjusts for age, sex and combined eGFR among participants with 45 ≤ combined eGFR <60. Differences are in percentage points. Each nominal interval uses 1,000 successful cluster bootstrap fits.

[Table S4. CHARLS comparisons within the common band](tables/table_S4.csv)

Direct standardisation uses the distribution of severity strata across both groups in the band. Overlap weighting gives greater weight to participants whose covariate profiles occur in both groups. We could estimate the difference in all 2,000 community bootstrap samples. In five samples, nobody in the both-low group reported a diagnosis, leaving 1,995 finite ratios per method for the ratio intervals.

[Table S5. Dependence of marginal differences on the severity model in CHARLS](tables/table_S5.csv)

All models include a group indicator, age and sex. Linear and spline models also include combined eGFR. Restricted cubic spline knots were the empirical 10th, 50th and 90th percentiles (full sample: 45.60, 63.51, 74.57; band: 48.17, 54.94, 59.24 mL/min/1.73 m²). Differences are cystatin-only low minus both low. Within each bootstrap fit we used the resampled distribution for standardisation and the original sample-specific knot locations. Random seed 290611. The 2,000-replicate intervals here can differ from the archived 1,000-replicate intervals in Table S3 even when their point estimates coincide.

[Table S6. Influence of individual CHARLS communities in the restricted band](tables/table_S6.csv)

We omitted one community at a time, refitted the group-membership model with the original covariates and recalculated the overlap weights. The range gives the smallest and largest point estimates across these analyses.

[Table S7. One-response sensitivity of the HRS sample bounds](tables/table_S7.csv)

Seven participants in the cystatin-only low group and 19 in the both-low group reported a diagnosis. Each scenario changes one hypothetical response while keeping group membership and the number of participants in each severity stratum fixed. We enumerated all feasible allocations of the group’s report total across strata and standardised to the pooled stratum shares (67/239, 73/239, 99/239). The bounds show how far the sample difference can vary across these allocations. They exclude sampling uncertainty.

[Table S8. HRS age/sex-adjusted weight-source sensitivity](tables/table_S8.csv)

Both analyses used the same age- and sex-adjusted Poisson model, included participants with positive weights and estimated variance from scores across 56 strata and 112 primary sampling units. Under the weighting amendment we changed the source of the weight. Both fits used the 2017 early biomarker release. We withheld the early-release counts to avoid disclosing small differences between releases.

[Table S9. CHARLS repeat classification](tables/table_S9.csv)

Baseline age ≥50 years. The target included documented non-deceased participants with a successful health reinterview. Both positive repeat markers were required for observation. Intervals are nominal cluster-bootstrap intervals.

## Figures

[Figure 1](figures/figure_1.pdf) — Paired filtration estimates and severity in the comparison groups. A, observed CHARLS records at age ≥65 (n = 2,881). Each square counts participants in a 5 × 5 mL/min/1.73 m² cell. Colour uses a logarithmic count scale and white indicates no observations. The dashed thresholds at 60 separate both-low (lower left) from cystatin-only low (lower right) and the two remaining phenotypes. B, median (symbol and label) and interquartile range (line) of combined eGFR among comparison participants aged ≥65 in each cohort. Shading marks the 45 to <60 band. All axes for filtration estimates use mL/min/1.73 m².

[Figure 2](figures/figure_2.pdf) — Prior kidney-disease reporting under three standardisation specifications. Symbols show cohort-specific estimates comparing cystatin-only low with both low. Lines give nominal 95% intervals from 1,000 cluster bootstrap samples. The first model includes age and sex, the second adds continuous combined eGFR, and the third refits the second model within 45 to <60 mL/min/1.73 m². The ratio axis is logarithmic. Vertical dashed lines mark equal standardised proportions. Each model uses its own eligible sample as the standard population.

[Figure 3](figures/figure_3.pdf) — Comparisons within the shared severity band. A, CHARLS (n = 385). Direct standardisation assigns the same pooled proportions in three five-unit strata to both groups. Overlap weighting also balances mean continuous eGFR, age and recorded sex. Points and lines give sample differences and nominal 95% intervals from 2,000 community resamples. B, HRS (n = 239). Hatching spans the directly standardised sample differences compatible with the observed stratum sizes and group report totals. The endpoints reflect unknown allocations within fixed margins. Sampling uncertainty is not included.

[Figure S1](figures/figure_S1.png) — Cohort selection and analysis targets. The upper schematic links the paired filtration markers to the questionnaire outcome. Panel A gives observed counts at selected eligibility stages in CHARLS 2011 and HRS 2016. Both groups in the contrast have cystatin C–based eGFR below 60 mL/min/1.73 m². Panel B identifies the additional analyses in the common band. CHARLS repeat measurements use a separate baseline age criterion (≥50 years).

[Figure S2](figures/figure_S2.png) — Continuous severity balance before and after overlap weighting. Empirical cumulative distributions of combined eGFR among 304 cystatin-only low and 81 both-low CHARLS participants in the 45 to <60 band. Curves are evaluated on a 0.1 mL/min/1.73 m² grid. The Kolmogorov–Smirnov (KS) distances shown use the full empirical distributions. Weighted effective sample sizes are 161.5 and 69.0, respectively.

[Figure S3](figures/figure_S3.png) — Selection into repeat measurement by baseline CHARLS phenotype. Each bar totals 100% of its baseline group among the original 7,129 participants aged ≥50. Repeat pairs require two positive follow-up markers within the documented non-deceased, successfully reinterviewed target. White labels show the fraction of each baseline group meeting these conditions. Participants outside this target remain in their recorded status category, including one paired record without a linked health reinterview.

[Figure S4](figures/figure_S4.png) — Repeat classification and sensitivity to missing measurements in CHARLS. A, baseline cystatin-only low participants with a documented health reinterview (target n = 1,247, observed pairs n = 862). Points show observed and observation-weighted estimates for each outcome. The capped analysis limits weights at the 99th percentile. Lines show nominal 95% community-bootstrap intervals. B, the hatched interval assigns all 385 participants lacking a complete repeat pair first to non-low and then to low repeat cystatin-based eGFR. Its endpoints (280/1,247 and 665/1,247) are logical missing-outcome bounds. Changes of classification span different assay waves.

[Figure S5](figures/figure_S5.png) — Observed transitions between paired-marker phenotypes in CHARLS. Rows give baseline classifications and columns give repeat classifications for the 4,527 observed pairs within the reinterview target. Cells show the percentage within each row and the observed count in parentheses. Cutoffs at both visits use eGFR <60 mL/min/1.73 m². Rows may differ slightly from 100% after rounding. Entries describe repeat classifications under the released assays and are unweighted.

[Figure S6](figures/figure_S6.png) — Maximum predicted probabilities in the HRS severity models. Both models used the same 619 participants. The shaded area marks predictions above one. Seven predictions from the Poisson model fell in this area. All predictions from the logistic model were within the probability range. The plot checks the range of predicted values. Assessing calibration or covariate overlap requires separate diagnostics.

## Data sources

Participant records are available separately through the [China Health and Retirement Longitudinal Study](https://charls.pku.edu.cn/en/) and the [Health and Retirement Study](https://hrsdata.isr.umich.edu/). [2016 HRS Venous Blood Study access](https://hrsdata.isr.umich.edu/data-products/2016-venous-blood-study-vbs) requires approval. This repository contains aggregate outputs only.

We thank the China Center for Economic Research, the National School of Development of Peking University for providing the CHARLS data. The Health and Retirement Study is conducted by the University of Michigan and is sponsored by the National Institute on Aging (grant U01AG009740).
