## Answer
**The win was significant on the last report before rollout. Whether it flickered can't be determined from Redshift, because it is missing runs inside the significant stretch.** On the reports that are in Redshift, the result never lost significance after it first became significant. The two gaps mean flicker cannot be ruled out, so the Redshift flip count is only a lower bound: at least 1 significance flip.

**Anchor (last report before rollout)**
- Rollout time was 2026-10-08 17:00 MST. The stored value is 2026-10-09 00:00:00 UTC, which is a date-only rollout, so the exact time within the MST day is unknown.
- The anchor is report_date **2026-10-07**, which ran (first publish) at **2026-10-07 23:19 MST**. The run before it was 2026-10-06 23:32 MST.
- The anchor run happened before the whole rollout day, so it holds wherever the rollout fell within that day. The next report in Redshift is 2026-10-13, a post-rollout rerun. No report was republished or published late.
- Method at the anchor: frequentist, fixed, alpha 0.1. The same method was used on every report, so there was no method switch.
- Decision metric: `Notification_opt-in_rate_iOS`, treatment arm `on` vs control `off`.

**At the anchor**
- Lift **+3.1%**, p = **0.025** (below alpha 0.1), so **significant**.
- This agrees with the declared result, `win`. Hivemind's automated conclusion is NULL.

**History on the reports available (fixed method, up to the anchor)**
- There are 12 reports labelled 2026-09-25 to 2026-10-07, across 13 calendar days. Label 09-30 is absent; label 09-29 holds a run at 09-30 00:26 MST.
- Reports 09-25, 09-26 and 09-27 were not significant (p = 0.27, 0.24, 0.12).
- The metric **became significant on 2026-09-28** (p = 0.093). It stayed significant on all 9 reports from then to the anchor (p between 0.014 and 0.093).
- Significance flips: at least 1 (not significant to significant on 09-28). No loss of significance is visible in Redshift.
- Sign flips: none. Lift was positive on every report from 09-25 to 10-07, between +3.1% and +6.1%, and drifted down from +6.1% on 09-25 to +3.1% at the anchor.
- **Run gaps inside the significant stretch:**
  - No run in Redshift between 2026-09-28 00:10 and 2026-09-30 00:26 MST (48.3 h).
  - No run in Redshift between 2026-10-02 00:17 and 2026-10-04 00:03 MST (47.8 h).
  - A run in either window may have changed significance. Confirm the full run list with Hivemind `get_experiment_analysis_history`.
- Post-rollout: the 2026-10-13 rerun (+2.3%, p = 0.077, significant) is after the anchor. It is not the "before rollout" answer, and it is not post-rollout measurement.

**Caveats**
- The "before rollout" ordering uses publish time (`insert_utc_ts`) as a stand-in for run time. The anchor ran about 18 hours before the rollout day's 17:00 MST stamp, so this is not a close call.
- Significance is at the experiment's own alpha of 0.1. Several reports (for example 09-28, p = 0.093, and 10-01, p = 0.074) would not be significant at 0.05.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history). Anchor source = rollout (the rollout time is after the first bucket). The answer follows the timezone rule, the date-only rollout rule (step 7) and the flicker / RUN GAP headline rule (step 6). Only Step 1 was run. The Step 2 numbers (report counts, flips, first significant report, values at the anchor) were worked out from Step 1's 13 rows, because there is one metric, one arm and one method.

## SQL run
Path B Step 1 canonical SQL with `<experiment_id>` = 'mobile_ios_contextual_nudges_v2':
```sql
WITH meta AS (
  SELECT experiment_id, rollout_decision_enum, rollout_mst_ts, first_user_bucket_mst_ts, last_user_bucket_mst_ts,
         CASE WHEN rollout_mst_ts IS NULL OR rollout_mst_ts < first_user_bucket_mst_ts THEN 'real_end' ELSE 'rollout' END AS anchor_source
  FROM hivemind_mart.experiment_metadata_snap
  WHERE experiment_id = 'mobile_ios_contextual_nudges_v2'
),
dec AS (
  SELECT DISTINCT report_date, REGEXP_REPLACE(metric_id, '_[0-9a-f]{32}$', '') AS metric_base, cohort_id, control_cohort,
         analysis_type, analysis_method_used, alpha, metric_relative_delta, metric_pvalue, metric_significance_flag, metric_pbest, metric_warning
  FROM hivemind_mart.analysis_result_cln
  WHERE experiment_id = 'mobile_ios_contextual_nudges_v2'
    AND metric_category = 'decision'
    AND new_existing_customer_name = 'ALL' AND market_site = 'ALL' AND device_name = 'ALL' AND ip_country_name = 'ALL'
    AND customer_tenure_day_segment = 'ALL' AND domain_ownership_count = 'ALL' AND customer_type = 'ALL' AND market_sub_region = 'ALL'
),
report_runs AS (
  SELECT report_date,
         COALESCE(DATEADD(hour, -7, MIN(insert_utc_ts)), TO_DATE(report_date, 'YYYY-MM-DD')) AS run_mst_ts,
         COUNT(DISTINCT insert_utc_ts) AS n_publishes,
         CASE WHEN COUNT(DISTINCT insert_utc_ts) > 1 THEN 'REPUBLISHED'
              WHEN DATEADD(hour, -7, MIN(insert_utc_ts)) > DATEADD(hour, 36, TO_DATE(report_date, 'YYYY-MM-DD')) THEN 'LATE PUBLISH'
              ELSE '' END AS publish_flag
  FROM hivemind_mart.analysis_result_cln
  WHERE experiment_id = 'mobile_ios_contextual_nudges_v2' AND metric_category = 'decision'
  GROUP BY report_date
),
anchor_report AS (
  SELECT MAX(r.report_date) AS anchor_report_date
  FROM report_runs r CROSS JOIN meta m
  WHERE (m.anchor_source = 'rollout' AND r.run_mst_ts <= DATEADD(hour, -7, m.rollout_mst_ts))
     OR (m.anchor_source = 'real_end' AND r.report_date <= TO_CHAR(DATEADD(day, 1, m.last_user_bucket_mst_ts), 'YYYY-MM-DD'))
),
anchor_method AS (
  SELECT MIN(d.analysis_type) AS anchor_analysis_type, MIN(d.analysis_method_used) AS anchor_method
  FROM dec d JOIN anchor_report a ON d.report_date = a.anchor_report_date
),
hist AS (
  SELECT d.report_date, r.run_mst_ts, d.metric_base, d.cohort_id, d.analysis_type, d.analysis_method_used, d.alpha,
         d.metric_relative_delta, d.metric_pvalue, d.metric_significance_flag, d.metric_pbest, d.metric_warning,
         LAG(SIGN(d.metric_relative_delta)) OVER (PARTITION BY d.metric_base, d.cohort_id, d.analysis_type, d.analysis_method_used ORDER BY d.report_date) AS prev_sign,
         LAG(d.metric_significance_flag) OVER (PARTITION BY d.metric_base, d.cohort_id, d.analysis_type, d.analysis_method_used ORDER BY d.report_date) AS prev_sig,
         LAG(d.report_date) OVER (PARTITION BY d.metric_base, d.cohort_id, d.analysis_type, d.analysis_method_used ORDER BY d.report_date) AS prev_report_date,
         LAG(r.run_mst_ts) OVER (PARTITION BY d.metric_base, d.cohort_id, d.analysis_type, d.analysis_method_used ORDER BY d.report_date) AS prev_run_mst_ts,
         r.publish_flag
  FROM dec d LEFT JOIN report_runs r ON r.report_date = d.report_date
  WHERE d.cohort_id <> d.control_cohort
)
SELECT h.report_date, h.run_mst_ts, h.metric_base, h.cohort_id, h.analysis_type, h.analysis_method_used,
       CASE WHEN h.analysis_type = am.anchor_analysis_type AND h.analysis_method_used = am.anchor_method THEN 'Y' ELSE 'N' END AS same_method_as_anchor,
       CASE WHEN h.report_date = a.anchor_report_date THEN 'ANCHOR' WHEN h.report_date > a.anchor_report_date THEN 'after anchor' ELSE '' END AS anchor_flag,
       h.alpha, h.metric_relative_delta, h.metric_pvalue, h.metric_significance_flag,
       DATEDIFF(day, TO_DATE(h.prev_report_date, 'YYYY-MM-DD'), TO_DATE(h.report_date, 'YYYY-MM-DD')) - 1 AS missing_days_before,
       h.prev_run_mst_ts,
       ROUND(DATEDIFF(minute, h.prev_run_mst_ts, h.run_mst_ts) / 60.0, 1) AS hours_since_prev_run,
       CASE WHEN DATEDIFF(minute, h.prev_run_mst_ts, h.run_mst_ts) > 36 * 60 THEN 'RUN GAP' ELSE '' END AS run_gap_flag,
       CASE WHEN h.prev_sign IS NOT NULL AND h.prev_sign <> 0 AND SIGN(h.metric_relative_delta) <> 0 AND SIGN(h.metric_relative_delta) <> h.prev_sign THEN 'SIGN FLIP' ELSE '' END AS sign_flip,
       CASE WHEN h.prev_sig IS NOT NULL AND h.metric_significance_flag <> h.prev_sig THEN CASE WHEN h.metric_significance_flag THEN 'became significant' ELSE 'lost significance' END ELSE '' END AS significance_flip,
       h.publish_flag, h.metric_warning
FROM hist h CROSS JOIN anchor_report a CROSS JOIN anchor_method am
ORDER BY h.metric_base, h.cohort_id, h.report_date
LIMIT 500
```
