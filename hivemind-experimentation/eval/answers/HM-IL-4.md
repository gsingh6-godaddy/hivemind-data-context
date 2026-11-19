## Answer
**I can't tell you how much of recore_abn_gdexp_13936's iGCR has actually landed since rollout from this data, so I've left that number out.**

- **Why:** `hivemind_mart.experiment_metadata_snap` holds only the governed annualized iGCR, which is a forecast made at rollout. The rollout was 2026-10-21 07:39 MST. The table does not track revenue actually realised after rollout, and the scorecard doesn't either.
- **Where to go instead:**
  - Commercial OS post-rollout durability (`get_commercial_os_post_rollout_metrics`) shows the lift while active and over 30, 90, 180 and 365 days.
  - Finance has the booked revenue.
- **What I can give you:** the governed iGCR value itself, which is a projection and not landed revenue. It is $1,790,751, calculated on `new_purchase_gcr_amt` (overall new purchase), b_variant vs control_variant, surface "site new purchase iGCR". The discount is already applied.

## Path used
experimentation-hm-whats-it-worth.md, Out of scope (decline), Path A rule: "How much of this iGCR has actually landed / been realised since rollout?" goes to Commercial OS post-rollout durability and Finance.

## SQL run
```sql
SELECT experiment_id, experiment_type_enum, rollout_decision_enum, automated_conclusion_enum, DATEADD(hour, -7, rollout_mst_ts) AS rollout_mst,
 deciding_cohort_id_text, baseline_cohort_id, annualization_type_enum, annualized_metric_definition_id, ROUND(annualization_value,0) AS annualized_igcr_usd,
 decision_metric_id_list, guardrail_metric_id_list, sig_lift_decision_metric_id_list, team_name, business_unit_name
FROM hivemind_mart.experiment_metadata_snap
WHERE experiment_id IN ('recore_abn_gdexp_13936', ...)
```
(This query only shows the governed value for context. It does not answer the "landed" question.)
