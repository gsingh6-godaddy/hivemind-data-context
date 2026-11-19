## Answer
**Yes. The win was still significant on the last report before rollout. On the reports available in Redshift it never flickered (it never lost significance and the lift never changed sign), but gaps in the run history mean flicker cannot be fully ruled out.**

**Anchor**
- Rollout: 2026-10-08 17:00 MST. The stored value is 2026-10-09 00:00:00 UTC, which is date-only, so the actual time of day is unknown.
- Anchor report: 2026-10-07. It ran at 2026-10-07 23:19 MST, which is after the real end of bucketing (2026-10-07 23:59 MST is the last bucket) and before rollout.
- The run before it, 2026-10-06 (23:32 MST), was also significant: +3.6%, p = 0.014. So even if the anchor moved one run earlier, the answer would not change.
- Method: frequentist, fixed (no method switch in the experiment's life). Alpha = 0.10.

**At the anchor (arm "on" vs "off", decision metric Notification_opt-in_rate_iOS)**
- Lift +3.1%, p = 0.025, significant. This agrees with the declared result (win).

**History** (same method; the experiment's own alpha of 0.10)
- 12 reports before rollout, labelled 2026-09-25 through 2026-10-07. That window spans 13 calendar days, and label 2026-09-30 is absent.
- 9 of 12 reports were significant. The first significant report was 2026-09-28 (p = 0.093).
- The three earlier reports (09-25 to 09-27) were not significant: p = 0.27, 0.24, 0.12.
- 1 significance flip ("became significant" on 09-28). It never lost significance afterwards on the reports available.
- 0 sign flips. The lift was positive on every report from 2026-09-25 to 2026-10-07, ranging from +3.1% to +6.1%, and drifted down from +6.1% to about +3.5% as data accumulated.
- Post-rollout rerun (2026-10-13, after the anchor): still significant, +2.3%, p = 0.077. This is not a "before rollout" read.

**Flicker caveat**
These are "on the reports available". Redshift has two run gaps before the anchor:
- No run in Redshift between 2026-09-28 00:10 and 2026-09-30 00:26 MST (48 h).
- No run in Redshift between 2026-10-02 00:17 and 2026-10-04 00:03 MST (48 h).

Some of these days may never have run. A run in either window could have changed significance. Both gaps fall inside the significant stretch, so a hidden flip is possible. Read the result as "no flicker on the 12 reports in Redshift, at least 0 significance losses". To rule flicker out, confirm with Hivemind `get_experiment_analysis_history`.

No reports were republished or published late.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history), anchored on rollout. I ran Step 1 (daily detail); the Step 2 summary figures were aggregated from the Step 1 rows, because there is a single method, a single arm and a single metric.

## SQL run
Path B Step 1 (daily detail, all methods, flagged) exactly as given in the corpus, with experiment_id = 'mobile_ios_contextual_nudges_v2'. The query uses the meta / dec / report_runs (MIN(insert_utc_ts) − 7h) / anchor_report / anchor_method / hist CTEs, then the final SELECT with the anchor_flag, missing_days_before, run_gap_flag, sign_flip and significance_flip columns, ORDER BY metric_base, cohort_id, report_date LIMIT 500. It returned 13 rows: 12 up to and including the anchor plus 1 after it.
