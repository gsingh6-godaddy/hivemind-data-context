## Answer
**The deciding arm (treatment2) is worth about $6,889/day on the pair basis, or about $10,368/day on the all-cohort basis. Both figures are undiscounted. The governed iGCR works out to about $4,483/day ($1,636,432/yr ÷ 365).**

Assumption: the question gives no metric, so I used the governed annualized metric `new_purchase_gcr_amt` (new purchase GCR per user). Report used: 2026-08-25, fixed, **bayesian** analysis.

This is a 3-arm A/B test (CMO). The arms are control1, treatment1 and treatment2. The deciding cohort is treatment2 and the declared result is win. Bucketing lasted 8.47 days (`duration_day_value`). Cohort users on the report total 67,434 across all 3 cohorts. The treatment2 + control1 pair has 44,808.

| Arm vs control1 | Treatment $/user | Control $/user | Δ $/user (unrounded) | metric_delta (3 dp) | Pair users/day | Daily $ (pair basis) | Daily $ (all-cohort basis, 7,961/day) | P(best) | Credible interval |
|---|---|---|---|---|---|---|---|---|---|
| **treatment2 (deciding)** | 27.3208 | 26.0186 | **$1.30225** | 1.302 | 44,808 / 8.47 ≈ 5,290 | **$6,889** | **$10,368** | 0.995 | (0.875, 1.728) |
| treatment1 | 26.4859 | 26.0186 | $0.46729 | 0.467 | 45,004 / 8.47 ≈ 5,313 | $2,483 | $3,720 | 0.828 | (0.052, 0.888) |

- **Which basis to use.** On this multi-arm test the two bases differ. The pair basis (treatment + control users) matches Commercial OS. The all-cohort basis (every bucketed user) matches the governed iGCR methodology (doc #521).
- **Governed iGCR per day = $4,483.** Hivemind's governed figure is $1,636,432/yr for the site new purchase iGCR surface, on `new_purchase_gcr_amt`, which is overall new purchase. It is lower than the daily $ above because it is discounted (≈0.48 site discount factor, already applied) and seasonality-adjusted. The daily $ is neither, so the two numbers are not interchangeable. Daily $ × 365 is not iGCR.
- **Significance.** This is a Bayesian analysis, so p-value and significance flag are NULL/FALSE by design and should not be read as "not significant". For treatment2, P(treatment best) = 0.995 with a credible interval of (0.875, 1.728). For treatment1, P(best) = 0.828 with an interval of (0.052, 0.888).
- **Rounding.** `metric_delta` is stored rounded to 3 dp (1.302 and 0.467). The dollars above use the unrounded treatment − control `metric_value`.
- **Metric role.** `new_purchase_gcr_amt` is an informative / monetization-pair metric here. The only decision metric is `new_purchase_conversion`.
- **What the daily $ means.** It is the incremental $/day if all eligible traffic got the treatment, at the bucketing-period traffic rate, with Hivemind winsorized/CUPED values. It is not realised revenue. The per-user Δ accumulates over the whole observation window.

## Path used
experimentation-hm-whats-it-worth.md, Path B (Daily $ value). The Path A governed iGCR per day is shown beside it.

## SQL run
1) Path A metadata query (governed iGCR lookup) on experiment_metadata_snap, WHERE experiment_id IN ('recore_abn_gdexp_13936','productivity_email_users_page','airo-app-builder-multi-tier-credit-pack','serp_precheck_m365_mod_and_non_mod_1col_single_only'). This is the canonical Path A SQL with the filter widened to batch the lookups.

2) Canonical Path B SQL with experiment_id = 'serp_precheck_m365_mod_and_non_mod_1col_single_only' and metric_id = '' (it defaults to the annualized metric `new_purchase_gcr_amt`). The full CTE chain was exp → overall_rows → target_metric → readout_date → cohort_sample → metric_rows → paired → final SELECT, with no changes from the corpus.
