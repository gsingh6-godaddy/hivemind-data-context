## Answer
**mobile_ios_contextual_nudges_v2 ("Notifications Contextual Nudges - ios V2") was declared a WIN and has been rolled out. Its single decision metric, iOS notification opt-in rate, rose +2.3% relative (p = 0.077, significant at the experiment's alpha of 0.10). Its one guardrail, iOS opt-out rate, is flagged "significant harm" only because Hivemind has the metric configured as bigger-is-better. See the note on the guardrail below.**

**What**
- Type: A/B (frequentist, fixed design). Status: rolled out.
- Hypothesis, quoted in full as entered:
  - Change: "Introduce contextual notification nudges within high-intent product surfaces (Conversations, 2FA/Security) instead of relying solely on the native notification permission prompt."
  - Expectation: "Notification opt-in rate ↑ / Push-targetable user base ↑ / Notification CTR ↑ / Downstream engagement within supported product surfaces ↑"
  - Reason: "Users are more likely to grant notification permissions when they clearly understand the value they will receive. Surfacing the permission request at moments where notifications directly support the task a user is performing provides better context than requesting permission during onboarding or at arbitrary points in the journey."

**Who**
- Owners: asharma11, fbarchiwale.
- Business unit: AGI. Team (as entered): Nexus.

**When**
- Configured start: 2026-09-23.
- Real start (first bucket): 2026-09-23 05:02:35 MST.
- Real end (last bucket): 2026-10-07 23:59:56 MST.
- Real duration: 14.8 days.
- Rollout: 2026-10-08 17:00 MST. The stored value is 2026-10-09 00:00:00 UTC, which is date-only, so the exact time of day is not known.

**How**
- Scorecard template: iOS_contextual_nudges.
- Frequentist, fixed method, alpha = 0.10.
- Cohorts: on / off, with off as the baseline. Traffic type: shopper_id.

**Outcome**
- Declared result: win.
- Automated conclusion: NULL.
- Badge: Gold. Unmet badging criterion: "has attached experiment duration calculation".

**Scorecard** (latest report, 2026-10-13, arm "on" vs "off")

The latest report is a post-rollout rerun. Its stats still use the original bucketed users, but health/SRM on that report is not meaningful.

| Category | Metric | Control | Treatment | Lift | p | Significant | Hivemind's read |
|---|---|---|---|---|---|---|---|
| Decision | Notification_opt-in_rate_iOS | 0.09683 | 0.09904 | +2.3% (CI 0.2% to 4.4%) | 0.077 | Yes | significant improvement |
| Guardrail | notification_opt-out_rate_iOS | 0.17458 | 0.17153 | −1.7% (CI −inf to −0.6%) | 0.028 | Yes | significant harm (per bigger_is_better_flag) |

- **Guardrail note:** Hivemind scores this as significant harm because the metric is configured bigger-is-better. A lower opt-out rate is usually desirable, so check the metric config.

**Informative metrics (21):**
- Only one is significant: device_settings_push_notifications_enabled_iOS went from 0.0040 to 0.0080, +97.8%, p ≈ 1e-32, significant improvement.
- 15 are not significant. These include:
  - gcr_amt +0.2% (p = 0.98)
  - new_purchase_gcr_amt +0.5% (p = 0.98)
  - conversion −0.1% (p = 0.98)
  - new_web_gcr +2.5% (p = 0.95)
  - new_domain_purchase_gcr_amt +5.9% (p = 0.29)
  - new_wam_gcr −15.1% (p = 0.29)
  - ssl_new_gcr +17.4% (p = 0.98)
  - system_prompt_push_notifications_enabled_iOS −1.8% (p = 0.68)
  - Commerce_RAC_lead_generated +8.1% (p = 0.98)
- 5 were not tested ("Analysis skipped: cohorts only have one value"): app_settings_push_notifications_enabled_iOS, domain_setup_complete_rate_corporate, mobile_ios_2fa_push_optin_nudge_clicked, mobile_ios_2fa_push_optin_nudge_seen, new_ox_purchase_gcr_amt.

**Count lines** (from the Step 2 rows; one treatment arm):
- Decision: 1 metric × 1 arm = 1 arm-row; 1 significant; 0 not tested.
- Guardrail: 1 metric × 1 arm = 1 arm-row; 1 significant; 0 not tested.
- Informative: 21 metrics × 1 arm = 21 arm-rows; 1 significant; 5 not tested (NULL p-value).

**Caveats**
- Lifts are rounded to 3 decimals in Redshift.
- Alpha is 0.10, not 0.05.
- Whether the result was significant before rollout is a separate question (Path B). On the last report before rollout (2026-10-07) it was significant at +3.1%, p = 0.025.

## Path used
experimentation-hm-did-it-work.md, Path C (Readout): Step 1 metadata and Step 2 full scorecard at the latest report, plus the category count query.

## SQL run
Path C Step 1 (metadata SELECT from hivemind_mart.experiment_metadata_snap WHERE experiment_id = 'mobile_ios_contextual_nudges_v2'), run as given.

Path C Step 2 (full scorecard CTE res/latest/scored/ctrl on hivemind_mart.analysis_result_cln), run as given for 'mobile_ios_contextual_nudges_v2'.

Supporting queries:
- Full hypothesis text via SUBSTRING chunks from experiment_metadata_snap.
- Remaining scorecard rows (OFFSET 20) for report_date '2026-10-13'.
- Count per category:
```sql
SELECT metric_category, COUNT(DISTINCT metric_base), COUNT(*), SUM(CASE WHEN metric_significance_flag THEN 1 ELSE 0 END), SUM(CASE WHEN metric_pvalue IS NULL THEN 1 ELSE 0 END)
FROM (Step-2 res rows at report_date '2026-10-13', cohort_id <> control_cohort) GROUP BY metric_category
```
