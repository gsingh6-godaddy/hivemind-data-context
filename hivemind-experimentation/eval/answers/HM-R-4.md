## Answer
**There's no governed dollar figure for MKT_EM_177_Failed-Billing-Manual-D28_CM-24927: it was not annualized. I also can't break the results down by team.**

**Money:**
- A readout can't turn scorecard lifts into dollars. Money comes from the governed iGCR (`annualization_value`), and for this experiment that value is **NULL (not annualized)**.
- The fields give one reason: the declared result (`rollout_decision_enum`) is **inconclusive**, not win. Hivemind's automated conclusion is also INCONCLUSIVE.
- No decision metric shows a significant lift (`sig_lift_decision_metric_id_list` is empty).
- So there is no governed "how much money it made" figure. I have not converted any lift into dollars.
- If you need revenue actually realised, go to Commercial OS post-rollout metrics or Finance.

**Team breakdown:**
- This is out of scope. `team_name` is a single free-text label per experiment, and it's unreliable: often NULL, with spelling drift. So results can't be grouped or ranked by team.
- As entered, the team is **"Retention"** and the business unit is **Customer & Site**.

**Context from metadata:**
- Type: A/B
- Deciding cohort: testa, vs control
- Decision metric: `email_resource_renewal_rate`
- Guardrails: `email_resource_renewal_yield`, `customer_churn_rate`, `two_plus_customer_churn_rate`
- Rollout: 2026-10-06 17:00 MST. This is a date-only rollout value, so the actual time that day isn't recorded.

If you want the full scorecard readout (each metric's lift and p-value), ask for the readout without the money and team parts and I'll run Path C.

## Path used
experimentation-hm-did-it-work.md, Path C (Readout), Out of scope rules: "Money / iGCR / how much did it make" goes to the iGCR entry, and "Team breakdowns" is declined. I used experimentation-hm-whats-it-worth.md Path A fields to give the not-annualized status and its reason.

## SQL run
```sql
SELECT experiment_id, experiment_type_enum, rollout_decision_enum, automated_conclusion_enum, DATEADD(hour, -7, rollout_mst_ts) AS rollout_mst,
 deciding_cohort_id_text, baseline_cohort_id, annualization_type_enum, annualized_metric_definition_id, ROUND(annualization_value,0) AS annualized_igcr_usd,
 decision_metric_id_list, guardrail_metric_id_list, sig_lift_decision_metric_id_list, team_name, business_unit_name
FROM hivemind_mart.experiment_metadata_snap
WHERE experiment_id IN ('MKT_EM_177_Failed-Billing-Manual-D28_CM-24927', ...)
```
