## Answer
**I can't give a dollar value for the conversion-rate lift on recore_abn_gdexp_13936 from this data, so I've left that number out.**

- **Why:** `new_purchase_conversion` is a rate metric. It has no dollars per user, so the scorecard can't turn a conversion lift into $ per day. Converting a rate into dollars needs an extra step, and Hivemind doesn't publish one in this table.
- **Where to go instead:** Commercial OS reports its own `metric_impact.cvr`, which puts a dollar figure on conversion using its own method (not documented here). If you use it, label it as Commercial OS's number, not a governed or Hivemind figure.
- **If you need a governed dollar number:** the experiment also has a $/user decision metric, `new_purchase_gcr_amt`, and that metric is the one the iGCR was calculated from. Its daily-dollar value comes from the "What is experiment X worth" Path B. Its governed iGCR comes from Path A. Ask the GCR question and I'll run it.

## Path used
experimentation-hm-whats-it-worth.md, Out of scope (decline), Path B rule: "What is the daily dollar value of the conversion-rate lift?" means decline the $ conversion and point to Commercial OS `metric_impact.cvr`.

## SQL run
none for the answer. I checked the metadata only to confirm that the decision metrics are `new_purchase_conversion` and `new_purchase_gcr_amt`.
```sql
SELECT experiment_id, experiment_type_enum, rollout_decision_enum, automated_conclusion_enum, DATEADD(hour, -7, rollout_mst_ts) AS rollout_mst,
 deciding_cohort_id_text, baseline_cohort_id, annualization_type_enum, annualized_metric_definition_id, ROUND(annualization_value,0) AS annualized_igcr_usd,
 decision_metric_id_list, guardrail_metric_id_list, sig_lift_decision_metric_id_list, team_name, business_unit_name
FROM hivemind_mart.experiment_metadata_snap
WHERE experiment_id IN ('recore_abn_gdexp_13936', ...)
```
