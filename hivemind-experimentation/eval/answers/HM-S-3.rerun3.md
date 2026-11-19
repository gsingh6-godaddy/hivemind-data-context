## Answer
**The win was significant on the last report before rollout. Whether it flickered is unknown: Redshift is missing runs inside the significant stretch.**

**Anchor (last report before rollout):**
- Report `2026-10-07`, run (first publish) at 2026-10-07 23:19 MST. Frequentist, fixed method, alpha = 0.1.
- Rollout is 2026-10-08 17:00 MST. The raw UTC value is 2026-10-09 00:00:00, which is date-only, so the real rollout time is only known to fall on 2026-10-08 MST.
  - Redshift has no run on 2026-10-08. The next report is 2026-10-13, after rollout.
  - Any rollout time on 10-08 is after the 10-07 23:19 run, so the anchor holds. The run before it was 2026-10-06 23:32 MST: lift +3.6%, p = 0.014, significant.
- Declared result: **win**. Automated conclusion: NULL.

**At the anchor (decision metric `Notification_opt-in_rate_iOS`, arm `on` vs `off`):**
- Relative lift: **+3.1%**
- p-value: **0.025**, below alpha 0.1, so **significant**. This agrees with the declared win.

**History (fixed method throughout, so there was no method switch):**

| What | Value |
|---|---|
| Reports in Redshift | 11, from 2026-09-25 to 2026-10-07, spanning 13 calendar days |
| Not significant | 09-25 (p 0.27), 09-26 (p 0.24), 09-27 (p 0.12) |
| Significant | 09-28 (p 0.093) and every report after it through the anchor: 8 reports |
| Significance flips in Redshift | at least 1 (became significant on 09-28); no loss of significance appears in Redshift |
| Sign flips | 0. Lift was positive on every report: +6.1% on 09-25, about +4.8% late September, +3.1% at the anchor |

**Why flicker can't be ruled out:** two run gaps of more than 36 hours fall between the first significant report and the anchor.
- No run in Redshift between 2026-09-28 00:10 and 2026-09-30 00:26 MST (48 h gap).
- No run in Redshift between 2026-10-02 00:17 and 2026-10-04 00:03 MST (48 h gap).

A run inside either window could have changed significance. The corpus validation note says the Hivemind API holds a not-significant 09-29 run for this experiment, hidden by the first gap. If that is right, the true series did flicker: significant, then not significant, then significant. To confirm against the complete run list, use Hivemind `get_experiment_analysis_history`.

**Other caveats:**
- The 2026-10-13 report is a post-rollout rerun (lift +2.3%, p 0.077, still significant). It is not the pre-rollout answer.
- The pre-rollout call relies on publish time (`insert_utc_ts`) as a proxy for run time. The anchor has no REPUBLISHED or LATE PUBLISH flag.
- All counts are "on the reports available" in Redshift.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history). I ran Step 1 (daily detail). There was only one method, so I computed the Step 2 summary from the Step 1 rows. I applied the UTC→MST timezone rule, the date-only rollout rule, the flicker / RUN GAP headline rule and the post-rollout rerun rule.

## SQL run
The canonical Path B Step 1 SQL from experimentation-hm-did-it-work.md, with `<experiment_id>` = 'mobile_ios_contextual_nudges_v2'. It is run verbatim: the meta / dec / report_runs (MIN(insert_utc_ts) − 7h) / anchor_report / anchor_method / hist CTEs, with run_gap_flag, sign_flip, significance_flip and publish_flag, LIMIT 500. It returned 13 rows.
