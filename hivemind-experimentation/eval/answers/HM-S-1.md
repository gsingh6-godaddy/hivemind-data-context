## Answer
**No. On the last report before rollout the loss was not significant, and it flickered.** The decision metric upgrade_o365_purchase_gcr_amt (arm "variant" vs control) was significant on only 2 of 35 pre-rollout reports. It lost significance two days before the anchor report.

**Anchor**
- Declared result: loss. Automated conclusion: LOSS.
- Rollout: 2026-10-07 17:00 MST. The stored value is 2026-10-08 00:00:00 UTC, which is date-only, so the real time of day is unknown.
- Anchor report: 2026-10-06. It ran at 2026-10-06 21:09 MST, after bucketing ended at 2026-10-06 23:59... and before the rollout time.
- Method: frequentist, sequential. Alpha = 0.20.
- At the anchor: lift −1.6%, p = 0.33, **not significant**. This does not match the declared "loss".
- The run before it, 2026-10-05 (21:24 MST), was also not significant: −2.1%, p = 0.20. Moving the anchor one run earlier would not change the answer.

**History** (sequential method, on the reports available in Redshift)
- 35 reports from 2026-08-28 to 2026-10-06. That spans 40 calendar days, so 5 days have no report in Redshift.
- Significant on 2 reports:
  - 2026-10-03: −2.2%, p = 0.136, "became significant"
  - 2026-10-04: −2.1%, p = 0.175
- Then it lost significance on 2026-10-05 (p = 0.20) and stayed not significant at the anchor (p = 0.33). That is 2 significance flips, and it last lost significance on 2026-10-05.
- Per the corpus, an early sequential "significant" read that later loses significance is a genuine flicker.
- Direction of the lift, from the full daily series:
  - 2026-08-28: negative (−10.2%)
  - 2026-08-29 to 2026-09-07: positive (+6.2% down to +0.5%)
  - 2026-09-08: negative (−0.3%)
  - 2026-09-09 to 2026-09-10: positive (+0.7%, +0.6%)
  - 2026-09-14 to 2026-09-16: negative or flat (−0.9%, 0.0%, −0.4%)
  - 2026-09-17: positive (+0.2%)
  - 2026-09-18 to 2026-10-06: negative throughout (−0.1% to −2.2%)
- That is at least 6 sign flips, all in the near-zero early period.

**Method switch**
After the anchor, Hivemind re-ran the analysis as **fixed** on report 2026-10-07. That run was at 20:51 MST, about 4 hours after the converted 17:00 MST rollout. It shows −1.9%, p = 0.135, **significant** at alpha 0.20. This single fixed-method report is probably the basis of the declared loss, but it is after the anchor and on a different method, so it is not a "before rollout" read. Two cautions:
- The rollout time is date-only. If rollout actually happened after 20:51 MST on 2026-10-07, this fixed report would become the anchor and the answer would change to "significant loss".
- The pre-rollout conclusion is based on publish time. Confirm the run times against Hivemind `get_experiment_analysis_history` `createdAt`.

**Gaps**
No run in Redshift in these windows (MST):
- 2026-08-28 04:39 to 2026-08-30 00:02
- 2026-08-30 23:47 to 2026-09-02 00:07
- 2026-09-06 00:03 to 2026-09-08 00:07
- 2026-09-10 23:39 to 2026-09-14 00:59
- 2026-09-16 00:48 to 2026-09-17 15:39

A run in any of these windows could have changed significance. All of them fall in the early, never-significant stretch. Treat the flip counts as lower bounds: at least 2 significance flips.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history), anchored on rollout. I ran Step 1 (daily detail), aggregated it to get the Step 2 figures, and applied the method-switch rule (n_methods_in_life = 2).

## SQL run
- Path B Step 1 SQL exactly as given in the corpus, with experiment_id = 'agi_plg_email_inline_upgrade_erp'. It returned 36 rows: 35 sequential reports up to the anchor, plus 1 fixed report after the anchor.
- The same Step 1 SQL wrapped as CTE `outp` with `WHERE report_date > '2026-09-21'`, to read the rows past the 20-row preview.
- A metadata lookup:
```sql
SELECT experiment_id, experiment_type_enum, rollout_decision_enum, automated_conclusion_enum, DATEADD(hour,-7,rollout_mst_ts) AS rollout_mst, rollout_mst_ts AS rollout_utc,
       first_user_bucket_mst_ts, last_user_bucket_mst_ts, decision_metric_id_list, sig_lift_decision_metric_id_list, sig_loss_decision_metric_id_list, alpha_value
FROM hivemind_mart.experiment_metadata_snap WHERE experiment_id IN ('agi_plg_email_inline_upgrade_erp','MKT_WA_1249_Msg-Industry-Domain-Match-CM-24029')
```
