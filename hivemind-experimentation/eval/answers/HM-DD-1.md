## Answer
**The GCR lift on recore_abn_gdexp_13936 is worth +$0.469 per user. That comes to about $12,044 per day at full rollout before discounting, or about $4,906 per day as governed iGCR.**

**The lift:**
- Metric: `new_purchase_gcr_amt`, a decision metric and also the one iGCR was calculated from
- Arms: b_variant (deciding arm) vs control_variant
- Report: latest, 2026-10-20 (frequentist, fixed analysis)
- GCR per user: $8.33751 in treatment vs $7.86859 in control
- Lift: **+$0.468921 per user**
- p-value: 0.0150. That is **significant at the experiment's alpha of 0.2**, which is this experiment's own threshold, not 0.05.
- `metric_delta` is stored rounded to 3 decimals (0.469). The dollar figures here use the unrounded treatment − control `metric_value`.

**Per day:**
- Users: 190,324 across both arms. This is a 2-arm test, so the pair and all-cohort counts are the same.
- Bucketing ran for 7.41 days, which is about **25,685 users per day**.
- **Daily $ at full rollout (undiscounted) ≈ $12,044 per day**, which is $0.468921 × 190,324 ÷ 7.41.
- Rough per-user rate: about $0.063 per user per day. Don't multiply this by users again.

**Governed iGCR for comparison:**
- $1,790,751 per year ÷ 365 ≈ **$4,906 per day**
- Surface: site new purchase iGCR. Metric `new_purchase_gcr_amt` is overall new purchase.
- This is the governed iGCR, with the discount factor (≈0.48 for site) and the seasonality adjustment already applied. That's why it's lower than the $12,044 per day figure.

**Caveats:**
- The $12,044 per day is an estimate of extra dollars if the whole eligible audience got the treatment, at the traffic rate seen during bucketing. It is not realised revenue.
- Hivemind values are winsorized/CUPED-adjusted, so they will differ from the Commercial OS and raw order figures.
- The latest report (2026-10-20) comes just before the rollout at 2026-10-21 07:39 MST.

## Path used
experimentation-hm-whats-it-worth.md, Path B (Daily $ value of a lift), with the Path A governed iGCR per day shown beside it.

## SQL run
```sql
WITH exp AS (
    SELECT experiment_id, experiment_type_enum, business_unit_name, deciding_cohort_id_text,
           duration_day_value, annualization_value, annualization_type_enum, annualized_metric_definition_id
    FROM hivemind_mart.experiment_metadata_snap
    WHERE experiment_id = 'recore_abn_gdexp_13936'
),
overall_rows AS (
    SELECT DISTINCT report_date, analysis_method_used, analysis_type,
        REGEXP_REPLACE(metric_id, '_[0-9a-f]{32}$', '') AS metric_id_bare,
        metric_category, label, cohort_id, control_cohort,
        metric_value, metric_delta, metric_pvalue, metric_significance_flag, alpha, metric_pbest, credible_interval
    FROM hivemind_mart.analysis_result_cln
    WHERE experiment_id = 'recore_abn_gdexp_13936'
      AND new_existing_customer_name = 'ALL' AND market_site = 'ALL' AND device_name = 'ALL'
      AND ip_country_name = 'ALL' AND customer_tenure_day_segment = 'ALL' AND domain_ownership_count = 'ALL'
      AND customer_type = 'ALL' AND market_sub_region = 'ALL'
),
target_metric AS (... COALESCE(NULLIF('', ''), e.annualized_metric_definition_id) ...),
readout_date AS (...), cohort_sample AS (...), metric_rows AS (...), paired AS (...)
SELECT ... daily_usd_pair_basis, daily_usd_all_cohort_basis, delta_per_user_per_day_usd, governed_igcr_per_day ...
FROM paired p JOIN cohort_sample ts ... JOIN cohort_sample cs ... CROSS JOIN exp e
ORDER BY p.treatment_cohort LIMIT 20;
```
(This is the Path B SQL from the corpus, unchanged except for the experiment_id. `<metric_id>` was set to '', so it defaulted to the annualized metric.)
