## Answer
**No. The lift was not significant. ISC_Legacy_Vs_AWS_DoNoHarm is declared a win, but neither decision metric moved significantly. That is expected for a do-no-harm test, where "win" means no harm was detected rather than a significant lift.**

Latest report 2026-10-05 (before the 2026-10-06 01:37 MST rollout). Arm "on" vs control "off". Frequentist, fixed, alpha = 0.10.

| Decision metric | Control | Treatment | Lift | p | Significant |
|---|---|---|---|---|---|
| conversion | 0.39201 | 0.39246 | +0.1% (CI −0.0% to 0.3%) | 0.32 | No |
| gcr_amt | 58.069 | 58.179 | +0.2% (CI −0.1% to 0.5%) | 0.32 | No |

- Declared result: win. Automated conclusion: NULL.
- Hivemind's significant-lift and significant-loss decision-metric lists are both empty, which is consistent with the stats.
- Stats call: no arm significant. This disagrees with the declared "win" for a known reason: the experiment is a DoNoHarm infra migration (legacy to AWS for in-store credit). Its hypothesis expected "no impact on payment success metrics", so a non-significant result is the outcome it was looking for.
- No guardrails were configured.
- Type: A/B. Business unit: CTO.

**Caveats**
- Not significant is not proof of zero effect. The 90% CIs bound the effect within roughly ±0.5%.
- Lifts are rounded to 3 decimals.

## Path used
experimentation-hm-did-it-work.md, Path A (Verdict). I applied the gotcha "Declared vs stats can legitimately disagree", the DoNoHarm case.

## SQL run
The Path A verdict SQL exactly as given in the corpus, with experiment_id = 'ISC_Legacy_Vs_AWS_DoNoHarm'. It uses the meta / dec / latest / ctrl / trt CTEs, then the final SELECT with stat_read and latest_stats_call. It returned 2 rows (conversion and gcr_amt, on vs off, report 2026-10-05, p 0.320304, not significant; latest_stats_call = 'no arm significant'; latest_report_after_rollout = N).
