## Answer
**ISC_Legacy_Vs_AWS_DoNoHarm was a do-no-harm infrastructure migration in Payments: in-store credit (ISC) moved from a legacy system to AWS. hmahajan owned it. It ran 69.7 days, from 2026-07-28 to 2026-10-05. It was declared a WIN and rolled out. On the scorecard, no metric moved significantly in either direction.**

**What**
- A/B test, frequentist, fixed design. Status: rolled out.
- Hypothesis, as entered:
  - Change: "Changing the system (legacy --> AWS) that services in store credit (ISC)"
  - Expectation: "We expect this to have no impact on payment success metrics"
  - Reason: "functionality should be replicated"

**Who**
- Owner: hmahajan.
- Business unit: CTO. Team (as entered): Payments.

**When**
- Configured start: 2026-07-26.
- Real start (first bucket): 2026-07-28 00:00:00 MST.
- Real end (last bucket): 2026-10-05 16:59:58 MST.
- Real duration: 69.7 days.
- Rollout: 2026-10-06 01:37:45 MST (2026-10-06 08:37:45 UTC).

**How**
- Scorecard template: wallets-isc.
- Frequentist, fixed, alpha = 0.10.
- Cohorts: on / off, with off as the baseline. Traffic type: shopper_id.

**Outcome**
- Declared result: win.
- Automated conclusion: NULL.
- Badge: Gold. Unmet badging criterion: "has attached experiment duration calculation".

**Scorecard** (latest report 2026-10-05, arm "on" vs "off"; this report precedes the rollout)

Decision metrics:

| Metric | Control | Treatment | Lift | p | Significant |
|---|---|---|---|---|---|
| conversion | 0.39201 | 0.39246 | +0.1% (CI −0.0% to 0.3%) | 0.32 | No |
| gcr_amt | 58.069 | 58.179 | +0.2% (CI −0.1% to 0.5%) | 0.32 | No |

- Guardrails: none configured (guardrail_metric_id_list is empty).
- Informative metrics: all not significant. Examples:
  - new_purchase_gcr_amt +0.2% (p = 0.85)
  - new_web_gcr +0.0% (p = 0.86)
  - New_customer_new_purchase_gcr −0.9% (p = 0.61)
  - new_email_purchase_gcr_amt +0.9% (p = 0.61)
  - ssl_new_gcr +3.5% (p = 0.69)
  - new_ox_purchase_gcr_amt +5.6% (p = 0.85)
- domain_setup_complete_rate_corporate was not tested ("Analysis skipped: cohorts only have one value").

**Count lines** (from the Step 2 rows; one treatment arm):
- Decision: 2 metrics × 1 arm = 2 arm-rows; 0 significant; 0 not tested.
- Guardrail: 0 metrics; none configured.
- Informative: 14 metrics × 1 arm = 14 arm-rows; 0 significant; 1 not tested (NULL p-value).

**Interpretation of "win"**
The declared win does not come from a significant lift. This is a do-no-harm test, so "win" here means no harm was detected on conversion or GCR. The stats show no significant change, and that is the intended outcome.

**Caveats**
- Alpha is 0.10.
- Lifts are rounded to 3 decimals.
- With no guardrails configured, there is no guardrail harm verdict. The informative metrics are not guardrails.

## Path used
experimentation-hm-did-it-work.md, Path C (Readout): Step 1 metadata and Step 2 full scorecard. I also applied the Path A gotcha that a DoNoHarm test declared a win can have no significant decision metric.

## SQL run
Path C Step 1 metadata SELECT on hivemind_mart.experiment_metadata_snap, WHERE experiment_id = 'ISC_Legacy_Vs_AWS_DoNoHarm'. I added LEN() of the hypothesis fields and the sig_lift/sig_loss lists to confirm the text is complete.

Path C Step 2 full-scorecard SQL exactly as given in the corpus (res / latest / scored / ctrl CTEs on hivemind_mart.analysis_result_cln), with experiment_id = 'ISC_Legacy_Vs_AWS_DoNoHarm'. It returned 16 rows: 2 decision and 14 informative.

The category counts were tallied from those 16 rows.
