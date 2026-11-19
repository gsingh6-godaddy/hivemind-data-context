## Answer
**b_variant is ahead of control_variant by +$0.3074 raw GCR per user. That gap comes from new purchases (+$0.4173/user, 136% of the gap), partly offset by renewals (−$0.1100/user, −36%). The main driver is new 1-year Domain Name Registration (+$0.3902/user, 127% of the gap).**

The data is from experiment_order, partition 2026-10-21 (one partition). The cohorts are b_variant (95,024 users) and control_variant (95,300 users). Per user means all bucketed users in the cohort, buyers and non-buyers. Dividing by buyers instead would give average order value, not GCR per user.

**Top cells by |Δ|** (line × new/renewal × term; 129 cells in total, only the top 8 are shown, so do not sum them):

| # | Product line | New/Renewal | Term | Treatment $/user | Control $/user | Δ $/user | Share of gap | Orders T / C |
|---|---|---|---|---|---|---|---|---|
| 1 | Domain Name Registration | New Purchase | year | 4.6744 | 4.2842 | **+0.3902** | +127% | 11,755 / 11,597 |
| 2 | MS Office 365 | Renewal | year | 0.4823 | 0.6386 | **−0.1563** | −51% | 278 / 348 |
| 3 | Virtual Hosting | Renewal | year | 0.1432 | 0.0127 | +0.1305 | +43% | 5 / 3 (noise-prone) |
| 4 | SSL | New Purchase | year | 0.4276 | 0.3103 | +0.1173 | +38% | 184 / 217 |
| 5 | Domain Name Transfer | New Purchase | year | 0.1826 | 0.2586 | −0.0760 | −25% | 538 / 514 |
| 6 | Domain Name Registration | Renewal | year | 2.2296 | 2.2959 | −0.0663 | −22% | 3,080 / 3,257 |
| 7 | SSL | Renewal | year | 0.2119 | 0.2640 | −0.0521 | −17% | 67 / 81 |
| 8 | Domain Marketplace | New Purchase | onetime | 0.7638 | 0.8148 | −0.0510 | −17% | 187 / 169 |

**New vs renewal** (complete roll-up over all cells):

| Type | Treatment $/user | Control $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|
| New Purchase | 9.9177 | 9.5004 | **+0.4173** | +136% | 26,420 / 26,290 |
| Renewal | 4.0409 | 4.1509 | **−0.1100** | −36% | 5,164 / 5,332 |

**Product-line roll-up** (complete; top lines by |Δ|):

| Line | Δ $/user | Share | Orders T / C |
|---|---|---|---|
| Domain Name Registration | +0.3239 | +105% | 14,835 / 14,855 |
| Virtual Hosting | +0.1728 | +56% | 63 / 61 |
| MS Office 365 | −0.1009 | −33% | 3,594 / 3,529 |
| Domain Name Transfer | −0.0760 | −25% | 538 / 514 |
| SSL | +0.0619 | +20% | 252 / 302 |
| Value Adds | −0.0477 | −16% | 166 / 178 |
| Domain Marketplace | −0.0475 | −16% | 260 / 221 |
| Domain Ownership Protection | +0.0433 | +14% | 2,069 / 1,966 |
| cPanel Business Hosting | −0.0276 | −9% | 38 / 40 |
| Paid IT | +0.0260 | +9% | 37 / 20 |

**Caveats**
- This is raw (unwinsorized) GCR with no significance test. These cells show where the gap sits, not which effects are real.
- The Virtual Hosting renewal cell (5 vs 3 orders) swings on single orders and is noise-prone.
- Renewal Δs in an onsite test mostly reflect customers who happened to renew while bucketed, so they are unlikely to be caused by the treatment.
- This raw total differs from the Hivemind scorecard value, which is winsorized/CUPED and limited to new purchases, and from Commercial OS.

## Path used
experimentation-hm-whats-it-worth.md, Path C (Product-line GCR decomposition): Step 0, Step 1, then Step 2.

## SQL run
- Step 0: SELECT experiment_id, experiment_type_enum, traffic_type_enum, baseline_cohort_id, first/last bucket dates FROM hivemind_mart.experiment_metadata_snap WHERE experiment_id IN ('recore_abn_gdexp_13936', ...). Result: 2026-10-12 → 2026-10-20.
- Step 1: SELECT MAX(record_create_mst_date), COUNT(DISTINCT record_create_mst_date) FROM hivemind_mart.experiment_order WHERE experiment_id = 'recore_abn_gdexp_13936' AND record_create_mst_date >= '2026-10-20'. Result: 2026-10-21, 2 partitions scanned.
- Step 2: the canonical decomposition SQL with experiment_id = 'recore_abn_gdexp_13936' and record_create_mst_date = '2026-10-21', unchanged from the corpus.
