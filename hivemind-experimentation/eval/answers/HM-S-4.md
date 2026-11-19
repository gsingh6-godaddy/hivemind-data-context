## Answer
**I can't tell you from this data whether the mobile_ios_contextual_nudges_v2 lift held up after rollout, so I've left that number out.**

- **Why:** the experiment was declared a win and rolled out 2026-10-08 17:00 MST (a date-only rollout value). The Hivemind reports in `analysis_result_cln` after that point are reruns over the original experiment window. They don't measure anything after rollout, so they can't show whether the lift lasted.
- **Where to go instead:** Commercial OS post-rollout durability metrics (`get_commercial_os_post_rollout_metrics`). These show the lift against baseline while active and over 30, 90, 180 and 365 days.
- **Context:**
  - The decision metric is `Notification_opt-in_rate_iOS`, which Hivemind's snapshot lists as a significant lift.
  - The guardrail is `notification_opt-out_rate_iOS`.
  - If you want the pre-rollout verdict or its significance history, I can run Path A or Path B.

## Path used
experimentation-hm-did-it-work.md, Out of scope (decline), Path A/B rule: "Did the lift hold after rollout / durability" goes to Commercial OS `get_commercial_os_post_rollout_metrics`.

## SQL run
```sql
SELECT experiment_id, experiment_type_enum, rollout_decision_enum, automated_conclusion_enum, DATEADD(hour, -7, rollout_mst_ts) AS rollout_mst,
 deciding_cohort_id_text, baseline_cohort_id, annualization_type_enum, annualized_metric_definition_id, ROUND(annualization_value,0) AS annualized_igcr_usd,
 decision_metric_id_list, guardrail_metric_id_list, sig_lift_decision_metric_id_list, team_name, business_unit_name
FROM hivemind_mart.experiment_metadata_snap
WHERE experiment_id IN ('mobile_ios_contextual_nudges_v2', ...)
```
(This query is context only.)
