## Answer
**No. Right before rollout the result was not significant.** On the last report before rollout, the decision metric new_purchase_gcr_amt (arm waidm2 vs control) showed a +1.0% lift with sequential p = 0.37. That is not significant at the experiment's alpha of 0.20. The declared "win" is not backed by a significant decision metric at rollout.

**Anchor**
- Declared result: win. Automated conclusion: NULL.
- Hivemind's significant-lift and significant-loss decision-metric lists are both empty, which agrees with the stats.
- Rollout: 2026-10-07 17:00 MST. The stored value is 2026-10-08 00:00:00 UTC, which is date-only, so the real time of day is unknown.
- Anchor report: 2026-10-06, run at 2026-10-06 20:54 MST.
- The run before it, 2026-10-05 (21:09 MST), was also not significant: +0.9%, p = 0.65.
- If rollout happened after the 2026-10-07 20:37 MST run, that run would become the anchor. It was also not significant (+2.1%, p = 0.89).
- Method: frequentist, sequential throughout, with no switch to fixed. Alpha = 0.20.
- Bucketing ran 2026-07-30 00:12 to 2026-10-07 16:11 MST.
- Per the corpus, a high sequential p-value means the boundary was not crossed, which is not the same as "no effect". This matches the known pattern of a test declared a win whose sequential p never crossed the boundary at the end.

**History** (sequential method, on the reports available in Redshift)
- The decision metric changed mid-life:
  - new_purchase_conversion: 3 reports, 2026-07-27 to 07-29. The first two were not tested ("cohorts only have one value"). 07-29 showed +132.8%, p = 0.002, significant.
  - new_purchase_gcr_amt: from 2026-07-30 onward. This is the current decision metric, and the history below is for it.
- new_purchase_gcr_amt had 65 reports from 2026-07-30 to 2026-10-06. That spans 69 calendar days, so 4 days have no report label in Redshift.
- One report (2026-08-26) has a NULL p-value, meaning no test was computed.
- It was significant on only 3 reports, all early:
  - 2026-07-30: +17.5%, p = 0.068
  - 2026-07-31: +41.1%, p = 0.135
  - 2026-08-13: +19.6%, p = 0.197
- It lost significance on 08-01, became significant again on 08-13, and lost it again on 08-14. That is at least 3 significance flips, so it flickered. It then stayed not significant on every available report for about 7.5 weeks, from 2026-08-14 to the anchor.
- Direction of the lift, from the daily series:
  - 2026-07-30 to 08-18: mostly positive, with large early lifts and one negative read on 08-03 (−1.5%)
  - 2026-08-19 to about 09-24: mostly negative (around −1% to −6%), with brief near-zero positives on 08-23 and 08-24
  - 2026-09-25 to 10-06: positive and small (+0.8% to +2.8%)
- At least 6 sign flips up to the anchor.

**Gaps**
No run in Redshift between these times (MST):
- 2026-08-16 23:47 and 2026-08-18 23:39
- 2026-09-10 23:10 and 2026-09-14 00:35
- 2026-09-16 00:20 and 2026-09-17 15:17

A run in any of these windows could have changed significance, so the counts are lower bounds. To get a complete run list, confirm with Hivemind `get_experiment_analysis_history`.

No reports were republished.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history), anchored on rollout. I ran Step 1 (daily detail), then aggregated it to get the Step 2-style summary per metric × arm. I applied the gotchas for a decision metric changing mid-life and for sequential p-values.

## SQL run
- Path B Step 1 SQL exactly as given in the corpus, with experiment_id = 'MKT_WA_1249_Msg-Industry-Domain-Match-CM-24029'. It returned 69 rows.
- An aggregation of the Step 1 logic per metric_base × cohort × method up to the anchor: n_reports, n_sig, significance flips, sign flips, first and last significant report, last lost significance, and run gaps over 36 h.
- Detail pulls of the new_purchase_gcr_amt daily rows (report_date, run_mst_ts from MIN(insert_utc_ts) − 7h, delta, p, flag) to read past the 20-row preview.
- The final reports:
```sql
SELECT report_date, DATEADD(hour,-7,MIN(insert_utc_ts)) AS run_mst, COUNT(DISTINCT insert_utc_ts) n_pub, MAX(metric_relative_delta), MAX(metric_pvalue), BOOL_OR(metric_significance_flag), MAX(analysis_method_used)
FROM hivemind_mart.analysis_result_cln
WHERE experiment_id = 'MKT_WA_1249_Msg-Industry-Domain-Match-CM-24029' AND metric_category = 'decision' AND cohort_id <> control_cohort AND <8 segment cols = 'ALL'> AND report_date >= '2026-10-03'
GROUP BY report_date ORDER BY report_date
```
