## Answer
**MKT_EM_177_Failed-Billing-Manual-D28_CM-24927 was a 5-arm customer-marketing email A/B test of failed-billing subject lines for Manual Renew customers. It was declared inconclusive, and the automated conclusion is also INCONCLUSIVE. No arm improved the decision metric. One arm (testc) significantly lowered it, which Hivemind scores as significant harm.**

### What
- **Name / ID:** MKT_EM_177_Failed-Billing-Manual-D28_CM-24927. Type A/B, status "rolled out".
- **Hypothesis, change (full text):** "By replacing the billing-failure subject line with copy that accurately reflects the Manual Renew past-due state, tested with and without personalization"
- **Hypothesis, expectation:** "We will see an increase renewal rate of +100bps." (trailing newlines in the source)
- **Hypothesis, reason (full text):** "The current subject line describes a state that does not apply to Manual Renew customers, so they dismiss it as irrelevant or misleading."

### Who
- **Owner:** drathinam (the only entry in `experiment_owner_id_list`).
- **Business unit:** Customer & Site. Team as entered: Retention.

### When
- **Configured start:** 2026-09-10.
- **Real start:** 2026-09-10 09:45:46 MST (first bucket).
- **Real end:** 2026-10-06 09:52:35 MST (last bucket).
- **Real duration:** 26.0 days.
- **Rollout:** 2026-10-06 17:00 MST. This is a date-only rollout; the raw UTC value is 2026-10-07 00:00:00.

### How
- **Scorecard template:** cm-renewals-audience-recording.
- **Analysis:** frequentist, fixed design, alpha = 0.1.
- **Cohorts:** control, testa, testb, testc, testd. The baseline is control. Traffic is shopper_id.

### Outcome
- **Declared result:** inconclusive. **Automated conclusion:** INCONCLUSIVE.
- **Badge:** Platinum, with no unmet badging criteria.
- The stats agree with the declared result. No arm shows a significant improvement on the decision metric, and the only significant decision row is a decline (testc). The shipped arm is not recorded in Redshift.

### Scorecard
The scorecard is from report_date 2026-10-06, frequentist, fixed. This report is dated the rollout day (rollout was 17:00 MST that day). The stats are still computed on the bucketed users.

**Count lines:**

| Category | Metrics × arms = arm-rows | Significant | Not tested (NULL p-value) |
|---|---|---|---|
| Decision | 1 × 4 = 4 | 1 | 0 |
| Guardrail | 3 × 4 = 12 | 0 | 0 |
| Informative | 55 × 4 = 220 | 4 | 28 |

**Decision metric: `email_resource_renewal_rate` (Email Resource Renewal Rate, bigger-is-better).** Control rate is 0.430765%.

| Arm | Treatment | Lift | p-value | Significant at α=0.1 | Read |
|---|---|---|---|---|---|
| testa | 0.397522% | −7.7% | 0.368 | No | not significant |
| testb | 0.368664% | −14.4% | 0.193 | No | not significant |
| testc | 0.337794% | **−21.6%** | **0.045** | **Yes** | **significant harm (per bigger_is_better_flag)** |
| testd | 0.376661% | −12.6% | 0.194 | No | not significant |

All four arms point below control. The relative CIs are degenerate (about ±6.5, i.e. ±650%), so rely on the significance flag rather than the CI. The expected +100bps lift did not appear in any arm.

**Guardrails (all 12 arm-rows not significant):**

| Metric | Direction | Control | Lift by arm (p-value) |
|---|---|---|---|
| `customer_churn_rate` | smaller-is-better | 0.757% | testa −2.8% (p 1.0), testb +3.4% (p 0.75), testc −1.9% (p 1.0), testd −5.1% (p 1.0) |
| `email_resource_renewal_yield` | bigger-is-better | 0.590% | testa −18.4%, testb +8.2%, testc −50.7%, testd −28.3% (all p = 1.0 on the one-sided guardrail test) |
| `two_plus_customer_churn_rate` | smaller-is-better | 0.739% | testa +12.3% (p 0.26), testb +4.4% (p 0.75), testc +3.7% (p 0.75), testd +13.1% (p 0.26) |

**Informative metrics (summary).**
- 4 of 220 arm-rows are significant, all scored as significant harm per bigger_is_better_flag:
  - `email_resource_bill_date_renewal_yield` for testc: −50.7%, p 1.3e-10.
  - `email_resource_bill_date_renewal_yield` for testd: −28.3%, p 0.016.
  - `email_resource_bill_date_send_time_renewal_yield` for testc: −43.2%, p 6.0e-07.
  - `email_resource_send_time_renewal_yield` for testc: −43.2%, p 5.9e-06.
- Note that the renewal-yield guardrail shows the same −50.7% testc lift but p = 1.0. The guardrail and informative versions use different (one-sided vs two-sided) tests. Each row is reported in its own category.
- 28 arm-rows (7 metrics × 4 arms) were not tested ("Analysis skipped: cohorts only have one value"). This is a no-test case, not "not significant". The metrics are `New_customer_new_purchase_gcr`, `new_ox_purchase_gcr_amt`, `new_o365_copilot_addons_purchase_gcr_amt`, `new_o365_copilot_addons_purchase_conversion`, `domain_setup_complete_rate_corporate`, `mobile_android_domains_auto_renew_clicked` and `mobile_ios_domains_auto_renew_click`.
- The remaining 188 informative arm-rows are not significant.

**Caveats**
- Alpha is 0.1, not 0.05.
- `metric_relative_delta` is rounded to 3 dp.
- `metric_value` here is a rate, shown as a percent.
- Money and iGCR are out of scope for a readout; use the iGCR entry.
- Whether to roll out is the owner's decision.
- SRM / sample health is not covered here.

## Path used
experimentation-hm-did-it-work.md, Path C (Readout): Step 1 metadata and Step 2 full scorecard, plus the per-category count query the corpus prescribes.

## SQL run
1. The Path C Step 1 metadata SQL (canonical) WHERE experiment_id = 'MKT_EM_177_Failed-Billing-Manual-D28_CM-24927'.
2. A SUBSTRING read of hypothesis_change_text and hypothesis_reason_text on the same row, to quote the full text because the results preview truncated it.
3. The Path C Step 2 full scorecard SQL (canonical) for the same experiment_id. It returned 236 rows at report_date 2026-10-06.
4. A per-category count query over the same res/latest logic: COUNT(DISTINCT metric_base), COUNT(*), SUM(sig), SUM(pvalue IS NULL) grouped by metric_category.
5. A listing of the significant and NULL-p-value arm-rows (same res/latest/ctrl logic, filtered to metric_significance_flag OR metric_pvalue IS NULL).
6. SELECT DISTINCT metric_base, metric_warning FROM hivemind_mart.analysis_result_cln WHERE experiment_id = 'MKT_EM_177_Failed-Billing-Manual-D28_CM-24927' AND report_date = '2026-10-06' AND metric_category = 'informative' AND metric_pvalue IS NULL AND cohort_id <> control_cohort AND all 8 segment columns = 'ALL'.
