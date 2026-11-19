## Answer
**productivity_email_users_page has a governed iGCR of $355,164. It was annualized on `new_o365_addons_purchase_gcr_amt`, which is a product-level / scoped metric (Microsoft 365 add-ons new-purchase GCR), not overall GCR.**

- **Surface:** site new purchase iGCR (doc #521).
- **Annualized metric:** `new_o365_addons_purchase_gcr_amt`. Its significance flag is TRUE.
- **Metric role: guardrail.** The experiment's `decision_metric_id_list` is empty. Its guardrails are `new_o365_purchase_gcr_amt` and `new_o365_addons_purchase_gcr_amt`. This is a do-no-harm style test annualized on a guardrail, not on a decision metric.
- **Scope:** product-level / scoped new purchase (M365 add-ons only). It is not an all-product number.
- **Cohorts:** the deciding cohort is Treatment2-Summary-card, compared with Control.
- **Decision:** the declared result is win (no automated conclusion). The rollout was at 2026-10-08 11:18 MST. Bucketing ended 2026-10-07 01:39 MST.
- **Type and owner:** this is an A/B test. Business unit is AGI.
- This is the governed iGCR. The discount factor (≈0.48 for site / in-product / billing, ≈0.335 for customer marketing) is already applied, so do not re-discount it. Commercial OS "annualized gcr" is a different, undiscounted overall number.

## Path used
experimentation-hm-whats-it-worth.md, Path A (Governed iGCR lookup), using the overall vs product-level rule and the guardrail-role instruction.

## SQL run
The canonical Path A SQL on hivemind_mart.experiment_metadata_snap. The filter was widened to `experiment_id IN ('recore_abn_gdexp_13936','productivity_email_users_page','airo-app-builder-multi-tier-credit-pack','serp_precheck_m365_mod_and_non_mod_1col_single_only')`. Columns and CASE expressions are exactly as in the corpus.
