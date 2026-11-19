## Answer
**airo-app-builder-multi-tier-credit-pack is not annualized: `annualization_value` is NULL. The only reason the fields support is that the experiment was declared a win, but no decision metric shows a significant lift.**

- **Declared result:** win (no automated conclusion recorded). This is an A/B test, business unit AGI.
- **Decision metric:** `airo_builder_gcr` is the only one, and it is also the deciding metric.
- **Significant lifts:** `sig_lift_decision_metric_id_list` is empty, so Hivemind's snapshot records no significant lift on `airo_builder_gcr`.
- **Annualization fields:** the annualization surface, annualized metric and significance flag are all NULL.
- **Cohorts:** variant vs default.
- **Dates:** the rollout was at 2026-09-28 17:00 MST. That is a date-only rollout, because the UTC value is 00:00:00. Bucketing ended 2026-09-28 00:44 MST.
- **What this implies:** a "win" here is a human rollout call that was not backed by a significant GCR lift on the decision metric. Without a significant GCR-type metric there is nothing to annualize (doc #521 annualizes a significant GCR lift).
- The table does not record any other reason, such as sample size, duration or Finance review, so I am not giving one.
- To see the actual lift and p-value on `airo_builder_gcr`, run the verdict query (experimentation-hm-did-it-work, Path A).

## Path used
experimentation-hm-whats-it-worth.md, Path A (Governed iGCR lookup). The answer follows How-to-answer step 4 (NULL → "not annualized" + `null_reason_from_fields` only).

## SQL run
The canonical Path A SQL on hivemind_mart.experiment_metadata_snap. The filter was widened to `experiment_id IN ('recore_abn_gdexp_13936','productivity_email_users_page','airo-app-builder-multi-tier-credit-pack','serp_precheck_m365_mod_and_non_mod_1col_single_only')`. Columns and CASE expressions are exactly as in the corpus.
