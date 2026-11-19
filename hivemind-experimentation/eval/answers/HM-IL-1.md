## Answer
**recore_abn_gdexp_13936 delivered a governed annualized iGCR of $1,790,751. It was annualized on `new_purchase_gcr_amt`, an overall (all-product) new-purchase GCR metric, not a product-level one.**

- **Surface:** site new purchase iGCR (doc #521).
- **Annualized metric:** `new_purchase_gcr_amt`, which is a decision metric of the experiment. The decision metrics are `new_purchase_conversion` and `new_purchase_gcr_amt`, and both show a significant lift (`sig_lift_decision_metric_id_list`). The annualized-metric significance flag is TRUE.
- **Scope:** overall new purchase (all products, new purchase orders).
- **Cohorts:** the deciding cohort is b_variant, compared with control_variant.
- **Decision:** the declared result is win (no automated conclusion recorded). The rollout was at 2026-10-21 07:39 MST. Bucketing ended 2026-10-20 00:32 MST.
- **Type and owner:** this is an A/B test, so the standard methodology applies. Business unit is Customer & Site.
- This is the governed iGCR. The discount factor (≈0.48 for site / in-product / billing, ≈0.335 for customer marketing) is already applied, so do not re-discount it.
- Commercial OS "annualized gcr" is a different, undiscounted, winsorized overall number. It should not be compared with this figure.

## Path used
experimentation-hm-whats-it-worth.md, Path A (Governed iGCR lookup), using the overall vs product-level rule.

## SQL run
The canonical Path A SQL on hivemind_mart.experiment_metadata_snap. The filter was widened to `experiment_id IN ('recore_abn_gdexp_13936','productivity_email_users_page','airo-app-builder-multi-tier-credit-pack','serp_precheck_m365_mod_and_non_mod_1col_single_only')` to batch the lookups. The columns, metric_scope, null_reason_from_fields and annualized_metric_role CASE expressions are exactly as in the corpus.
