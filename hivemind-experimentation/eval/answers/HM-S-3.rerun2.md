## Answer
**The result was significant at the anchor, but whether it flickered is unknown: Redshift is missing runs inside the significant stretch.** The anchor is the last report before rollout: report_date 2026-10-07, run 2026-10-07 23:19 MST. On it, `Notification_opt-in_rate_iOS` (`on` vs `off`) showed a lift of +3.1%, p = 0.025, which is significant at the experiment's alpha of 0.1. That agrees with the declared result `win`. The automated conclusion is NULL.

**Anchor**
- Anchored on rollout at 2026-10-08 17:00 MST. The raw `rollout_mst_ts` is 2026-10-09 00:00:00 UTC, which is date-only, so the exact rollout time within that day is unknown.
- The anchor run was 2026-10-07 23:19 MST. The run before it was 2026-10-06 23:32 MST: lift +3.6%, p = 0.014, also significant.
- The next run in Redshift is not until 2026-10-13 07:32 MST. So the anchor only changes if rollout actually happened before 2026-10-07 23:19 MST. In that case it moves one run earlier, to the 2026-10-06 run, which was also significant.
- Method was frequentist, fixed, at alpha 0.1. The same method was used for the whole life of the experiment (n_methods_in_life = 1).
- Real end (last bucket) was 2026-10-07 23:59 MST.

**History on the reports available in Redshift** (same method, 2026-09-25 to 2026-10-07)
- There are 12 reports across 13 calendar labels.
- The first 3 reports were not significant:

| report_date | Lift | p |
|---|---|---|
| 09-25 | +6.1% | 0.27 |
| 09-26 | +4.5% | 0.24 |
| 09-27 | +4.9% | 0.12 |

- It became significant on report_date 2026-09-28 (+4.8%, p = 0.093). It was significant on all 9 reports from 09-28 through the anchor.
- That gives at least 1 significance flip (became significant on 09-28). No report in Redshift shows a loss of significance after that.
- There were no sign flips. The lift was positive on every report from 2026-09-25 through 2026-10-13, easing from about +6% early on to +3.1% at the anchor.

**Why flicker cannot be ruled out.** There are two run gaps (more than 36 hours between runs) inside the significant stretch:
- There is no run in Redshift between 2026-09-28 00:10 and 2026-09-30 00:26 MST (48.3 h).
- There is no run in Redshift between 2026-10-02 00:17 and 2026-10-04 00:03 MST (47.8 h).

A run in either window may have changed significance. Redshift alone cannot show whether those runs happened or what they said. Confirm with Hivemind `get_experiment_analysis_history` before saying it "stayed significant".

**After rollout.** The 2026-10-13 report is a post-rollout rerun, flagged "after anchor". It still reads significant (+2.3%, p = 0.077). It is not used as the before-rollout answer. Its SRM/health result would be spurious.

Publish flags: no report was republished or published late, so publish time is a fair proxy for run time.

## Path used
experimentation-hm-did-it-work.md, Path B (Significance history): Step 1 daily detail plus Step 2 summary. I applied the timezone rule, the date-only rollout rule (point 7), and the flicker-with-gaps headline rule (point 6).

## SQL run
Path B Step 1 (daily detail) and Path B Step 2 (summary per metric × arm) from experimentation-hm-did-it-work.md, both unchanged, with experiment_id = 'mobile_ios_contextual_nudges_v2'. The only addition is `m.rollout_mst_ts AS rollout_raw_utc`, added to the Step 2 SELECT to check the date-only rollout value.
