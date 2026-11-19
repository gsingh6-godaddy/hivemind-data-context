## Answer
**Yes. mobile_ios_contextual_nudges_v2 was declared a `win`, and the latest report agrees. The decision metric `Notification_opt-in_rate_iOS` rose by +2.3% relative in the `on` arm vs `off`. That is significant at the experiment's alpha of 0.1 (p = 0.077).**

- Experiment: A/B test, BU AGI. Declared result `win`. There is no automated conclusion (NULL). `sig_lift_decision_metric_id_list` = Notification_opt-in_rate_iOS.
- Latest report with decision rows: report_date 2026-10-13. Analysis is frequentist, fixed method.
- Decision metric `Notification_opt-in_rate_iOS`, treatment `on` vs control `off`:
  - Control 9.68% vs treatment 9.90% (0.0968302 vs 0.0990405).
  - Relative lift +2.3%. Relative CI (0.002, 0.044) at 90%.
  - p = 0.0772 against alpha 0.1, so significant (`metric_significance_flag` = TRUE).
  - stat_read: significant improvement (bigger_is_better = TRUE).
- Stats call ("at least one arm significantly better") agrees with the declared `win`.
- **Caveat: the latest report is a post-rollout rerun.** Rollout was 2026-10-08 17:00 MST. The raw value is a date-only 2026-10-09 00:00 UTC. The 2026-10-13 report ran after rollout:
  - The decision stats still use the originally bucketed users, so they stand.
  - Any SRM or health result on that report is spurious and should be ignored.
- **Last report before rollout** (report_date 2026-10-07, ran 23:19 MST) was stronger: lift +3.1%, p = 0.025, significant.
- One guardrail is configured: `notification_opt-out_rate_iOS`. It is not covered in this verdict; use the full readout (Path C) for guardrail rows.
- Lifts are rounded to 0.1pp in Redshift.

## Path used
experimentation-hm-did-it-work.md, Path A (Verdict), with the Path A step 5 post-rollout-rerun caveat. The pre-rollout figure comes from the Path B anchor.

## SQL run
Path A Verdict SQL from experimentation-hm-did-it-work.md, with experiment_id = 'mobile_ios_contextual_nudges_v2' (the meta / dec / latest / ctrl / trt CTEs, then the final SELECT with stat_read and latest_stats_call, unchanged from the corpus). For the pre-rollout anchor figure I also ran the Path B Step 2 SQL, unchanged, with the same experiment_id.
