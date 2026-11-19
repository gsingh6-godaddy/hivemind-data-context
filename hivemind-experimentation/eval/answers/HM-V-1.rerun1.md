## Answer
**Yes. mobile_ios_contextual_nudges_v2 is declared a `win`, and the decision metric is a significant improvement on the latest report.** (Hivemind's automated conclusion is NULL.)

- Experiment: A/B, BU AGI. Decision metric `Notification_opt-in_rate_iOS`. Treatment arm `on` vs control `off`.
- Latest report with decision rows: 2026-10-13, frequentist, fixed method, alpha = 0.1.
- Control opt-in rate 0.0968 (9.68%), treatment 0.0990 (9.90%).
- **Lift +2.3% relative**, relative CI (0.002, 0.044), so about +0.2% to +4.4%.
- **p = 0.077, which is below alpha 0.1, so it is significant** (`metric_significance_flag` = TRUE). Hivemind reads this as a significant improvement. That agrees with the declared `win`, and the metadata lists the same metric in `sig_lift_decision_metric_id_list`.
- Caveats:
  - The result would not pass a 0.05 threshold. It is significant only at the experiment's own alpha of 0.1.
  - The 2026-10-13 report ran after rollout, so it is a post-rollout rerun. Rollout was 2026-10-08 17:00 MST; the stored value is 2026-10-09 00:00 UTC, which is a date-only rollout. The decision stats still come from the originally bucketed users and stand. Any SRM or OverallHealth warning on that report is spurious and should be ignored. For the last report before rollout, use the significance-history path (Path B).
  - The lift is rounded to 3 decimals in Redshift. Computed from the cohort values it is 0.0990405 / 0.0968302 − 1 = +2.28%.
  - A guardrail is configured (`notification_opt-out_rate_iOS`) but this verdict does not cover it. Whether the change should ship is the owner's call, not a stats call.

## Path used
experimentation-hm-did-it-work.md, Path A (Verdict). Includes the post-rollout-rerun rule (step 5) and the timezone rule.

## SQL run
Path A canonical SQL with `<experiment_id>` = 'mobile_ios_contextual_nudges_v2':
```sql
WITH meta AS (
  SELECT experiment_id, experiment_name, experiment_type_enum, business_unit_name, rollout_decision_enum, automated_conclusion_enum,
         sig_lift_decision_metric_id_list, sig_loss_decision_metric_id_list, decision_metric_id_list, guardrail_metric_id_list,
         baseline_cohort_id, alpha_value, first_user_bucket_mst_ts, last_user_bucket_mst_ts, rollout_mst_ts
  FROM hivemind_mart.experiment_metadata_snap
  WHERE experiment_id = 'mobile_ios_contextual_nudges_v2'
),
dec AS (
  SELECT DISTINCT report_date, REGEXP_REPLACE(metric_id, '_[0-9a-f]{32}$', '') AS metric_base, cohort_id, control_cohort,
         analysis_type, analysis_method_used, alpha, bigger_is_better_flag, metric_value, metric_relative_delta,
         relative_confidence_interval, metric_pvalue, metric_significance_flag, metric_pbest, credible_interval, metric_warning
  FROM hivemind_mart.analysis_result_cln
  WHERE experiment_id = 'mobile_ios_contextual_nudges_v2'
    AND metric_category = 'decision'
    AND new_existing_customer_name = 'ALL' AND market_site = 'ALL' AND device_name = 'ALL' AND ip_country_name = 'ALL'
    AND customer_tenure_day_segment = 'ALL' AND domain_ownership_count = 'ALL' AND customer_type = 'ALL' AND market_sub_region = 'ALL'
),
latest AS (SELECT MAX(report_date) AS report_date FROM dec),
ctrl AS (SELECT d.metric_base, d.metric_value AS control_value FROM dec d JOIN latest l ON d.report_date = l.report_date WHERE d.cohort_id = d.control_cohort),
trt AS (
  SELECT d.*, c.control_value,
         CASE WHEN d.analysis_type = 'bayesian' THEN 'bayesian - read metric_pbest and credible_interval'
              WHEN d.metric_pvalue IS NULL THEN 'no test computed - see metric_warning'
              WHEN d.metric_significance_flag AND ((d.metric_relative_delta > 0) = COALESCE(d.bigger_is_better_flag, TRUE)) THEN 'significant improvement'
              WHEN d.metric_significance_flag THEN 'significant harm'
              ELSE 'not significant' END AS stat_read
  FROM dec d JOIN latest l ON d.report_date = l.report_date LEFT JOIN ctrl c ON c.metric_base = d.metric_base
  WHERE d.cohort_id <> d.control_cohort
)
SELECT m.experiment_id, m.experiment_type_enum, m.business_unit_name, m.rollout_decision_enum AS declared_result, m.automated_conclusion_enum AS automated_conclusion,
       m.decision_metric_id_list, m.sig_lift_decision_metric_id_list, m.sig_loss_decision_metric_id_list, m.guardrail_metric_id_list,
       DATEADD(hour, -7, m.rollout_mst_ts) AS rollout_mst,
       CASE WHEN m.rollout_mst_ts IS NOT NULL AND t.report_date >= TO_CHAR(DATEADD(hour, -7, m.rollout_mst_ts), 'YYYY-MM-DD') THEN 'Y' ELSE 'N' END AS latest_report_after_rollout,
       t.report_date, t.metric_base, t.cohort_id AS treatment_cohort, t.control_cohort, t.analysis_type, t.analysis_method_used,
       t.alpha, t.bigger_is_better_flag, t.control_value, t.metric_value AS treatment_value, t.metric_relative_delta,
       t.relative_confidence_interval, t.metric_pvalue, t.metric_significance_flag, t.metric_pbest, t.credible_interval, t.stat_read,
       /* latest_stats_call CASE as in corpus */ t.metric_warning
FROM meta m LEFT JOIN trt t ON 1 = 1
ORDER BY t.metric_base, t.cohort_id
```
(The query was run in full with the corpus's `latest_stats_call` CASE expression, which returned 'at least one arm significantly better'.)
