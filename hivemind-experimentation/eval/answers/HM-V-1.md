## Answer
**Yes. mobile_ios_contextual_nudges_v2 was declared a WIN, and the stats agree: the decision metric is significantly better.**

- Declared result: win. Automated conclusion: NULL (none recorded).
- Decision metric: Notification_opt-in_rate_iOS. Arm "on" vs control "off", latest report 2026-10-13.
  - Control 0.09683 vs treatment 0.09904.
  - Lift +2.3% relative (CI 0.2% to 4.4%).
  - p = 0.077 at the experiment's alpha of 0.10, so it is significant ("significant improvement"; the metric is configured bigger-is-better).
  - Method: frequentist, fixed.
- Hivemind's snapshot lists Notification_opt-in_rate_iOS as the significant-lift decision metric, and no significant-loss metric. This is consistent with the stats.

**Caveats**
- The 2026-10-13 report is a post-rollout rerun. Rollout was 2026-10-08 17:00 MST. The stats still use the originally bucketed users, so they are valid for the verdict.
- On the last report before rollout (2026-10-07) the lift was +3.1% with p = 0.025.
- The alpha is 0.10, not 0.05. At 0.05 the latest p of 0.077 would not pass.
- The one guardrail, notification_opt-out_rate_iOS, fell 1.7% (p = 0.028). Hivemind labels that "significant harm" only because the metric is configured bigger-is-better. A lower opt-out rate is usually desirable, so check the metric config.
- Type: A/B. Business unit: AGI.

## Path used
experimentation-hm-did-it-work.md, Path A (Verdict).

## SQL run
The Path A verdict SQL exactly as given in the corpus, with experiment_id = 'mobile_ios_contextual_nudges_v2'. It uses the meta / dec / latest / ctrl / trt CTEs, then the final SELECT with stat_read, latest_stats_call and latest_report_after_rollout. It returned 1 row: report 2026-10-13, Notification_opt-in_rate_iOS, on vs off, delta 0.023, p 0.0771916, significant True, latest_stats_call = 'at least one arm significantly better'.
