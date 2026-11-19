## Answer
**The productivity_email_users_page test is worth about $2,149 per day at full rollout before discounting. Its governed iGCR is about $973 per day ($355,164 per year).** Both figures are for the deciding arm, Treatment2-Summary-card, vs Control.

Assumption: I measured the dollar value on the metric iGCR was calculated from, `new_o365_addons_purchase_gcr_amt`. This experiment has **no decision metrics configured** (`decision_metric_id_list` is empty). The iGCR was calculated on a **guardrail** metric, so it is a do-no-harm style test annualized on a guardrail, not on a decision metric.

**Inputs (latest report, 2026-10-07):**
- Analysis: frequentist, sequential
- Alpha: 0.2
- Days bucketed: 15.74
- Users: 102,715 across all 3 cohorts

| Arm | Control $/user | Treatment $/user | Δ $/user | p-value | Significant at alpha 0.2? | Users in this arm + control | Daily $, this arm + control | Daily $, all-cohort |
|---|---|---|---|---|---|---|---|---|
| **Treatment2-Summary-card** (deciding) | 4.03117 | 4.36044 | **+$0.329268** | 0.186 | Yes | 68,268 | $1,428 | **$2,149** |
| Treatment1-Show-users-on-overview | 4.03117 | 4.23125 | +$0.200073 | 0.186 | Yes | 68,662 | $873 | $1,306 |

**Which basis I used:** this is a 3-arm test. The headline uses the **all-cohort** basis (102,715 users ÷ 15.74 days ≈ 6,526 users per day), because that matches how governed iGCR is calculated. On the pair basis (this arm plus control), Treatment2 is about $1,428 per day, which matches Commercial OS.

**Governed iGCR:**
- $355,164 per year ÷ 365 ≈ **$973 per day**
- Surface: site new purchase iGCR, which is product-level / scoped (O365 add-ons)
- The discount (≈0.48 for site) and the seasonality adjustment are already applied, which explains most of the gap from the $2,149 per day figure.

**Caveats:**
- The two arms have the same p-value, which is expected when p-values are adjusted for multiple arms.
- `metric_delta` is stored rounded to 3 decimals (0.329 / 0.2). The dollars use the unrounded treatment − control `metric_value`.
- The daily $ is not realised revenue, and it has no significance test of its own.
- Hivemind values are winsorized/CUPED-adjusted.
- The latest report (2026-10-07) comes before the rollout at 2026-10-08 11:18 MST.

## Path used
experimentation-hm-whats-it-worth.md, Path B (Daily $ value of a lift). The metric defaulted to the annualized metric, the guardrail row was used because there is no decision configuration, and the Path A governed iGCR per day is shown beside it.

## SQL run
```sql
WITH exp AS (
    SELECT experiment_id, experiment_type_enum, business_unit_name, deciding_cohort_id_text,
           duration_day_value, annualization_value, annualization_type_enum, annualized_metric_definition_id
    FROM hivemind_mart.experiment_metadata_snap
    WHERE experiment_id = 'productivity_email_users_page'
),
overall_rows AS (
    SELECT DISTINCT report_date, analysis_method_used, analysis_type,
        REGEXP_REPLACE(metric_id, '_[0-9a-f]{32}$', '') AS metric_id_bare,
        metric_category, label, cohort_id, control_cohort,
        metric_value, metric_delta, metric_pvalue, metric_significance_flag, alpha, metric_pbest, credible_interval
    FROM hivemind_mart.analysis_result_cln
    WHERE experiment_id = 'productivity_email_users_page'
      AND new_existing_customer_name = 'ALL' AND market_site = 'ALL' AND device_name = 'ALL'
      AND ip_country_name = 'ALL' AND customer_tenure_day_segment = 'ALL' AND domain_ownership_count = 'ALL'
      AND customer_type = 'ALL' AND market_sub_region = 'ALL'
),
target_metric AS (...), readout_date AS (...), cohort_sample AS (...), metric_rows AS (...), paired AS (...)
SELECT ... daily_usd_pair_basis, daily_usd_all_cohort_basis, delta_per_user_per_day_usd, governed_igcr_per_day ...
ORDER BY p.treatment_cohort LIMIT 20;
```
(This is the Path B SQL from the corpus, unchanged except for the experiment_id, with `<metric_id>` set to ''.) I also ran the metadata lookup on experiment_metadata_snap to check the decision and guardrail lists.
