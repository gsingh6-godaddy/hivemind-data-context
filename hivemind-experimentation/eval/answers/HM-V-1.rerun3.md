## Answer
**Yes. mobile_ios_contextual_nudges_v2 is declared a `win`, and the decision metric is a significant improvement on the latest report.**

- Experiment: A/B, BU AGI. Declared result (`rollout_decision_enum`): **win**. Automated conclusion: NULL (not set).
- Decision metric: `Notification_opt-in_rate_iOS` (bigger is better). Hivemind's snapshot also lists it in `sig_lift_decision_metric_id_list`.
- Latest report with decision rows: **2026-10-13**. Frequentist, fixed-horizon method, alpha = **0.1**.
  - Control (`off`): 9.683% opt-in rate
  - Treatment (`on`): 9.904% opt-in rate
  - Relative lift: **+2.3%**, relative CI (0.002, 0.044)
  - p-value: **0.077**, below alpha 0.1, so **significant** (`metric_significance_flag` = TRUE). Read: significant improvement.
- The stats call and the declared result agree: one arm, significantly better.

Caveats:
- **The latest report is a post-rollout rerun.** Rollout was 2026-10-08 17:00 MST, which is a date-only rollout value (00:00 UTC on 10-09). The 2026-10-13 decision stats still use the originally bucketed users, so the verdict stands. Any SRM or OverallHealth warning on that report is not real and should be ignored. For the read on the last report before rollout, and whether significance flickered, see Path B (significance history).
- It is significant at the experiment's own alpha of 0.1, not at 0.05 (p = 0.077).
- The lift is rounded to 3 decimals in Redshift, so quote it to 0.1pp.
- Guardrail `notification_opt-out_rate_iOS` is configured but was not part of this verdict question.
- This is not a ship recommendation, and it gives no dollar impact (for that, see experimentation-hm-whats-it-worth).

## Path used
experimentation-hm-did-it-work.md, Path A (Verdict). I followed the post-rollout-rerun rule (step 5).

## SQL run
The canonical Path A SQL from experimentation-hm-did-it-work.md, with `<experiment_id>` = 'mobile_ios_contextual_nudges_v2'. It is run verbatim: meta CTE on experiment_metadata_snap; dec CTE on analysis_result_cln with metric_category='decision' and all 8 segment columns = 'ALL'; latest = MAX(report_date); ctrl/trt join; stat_read and latest_stats_call; rollout_mst = DATEADD(hour,-7,rollout_mst_ts); latest_report_after_rollout flag.
