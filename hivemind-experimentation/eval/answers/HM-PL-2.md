## Answer
**Both treatments beat control1 on raw GCR per user: treatment1 by +$0.6925 and treatment2 (the deciding arm) by +$0.6661. In both, new purchases drive the gap and renewals pull it down. The products behind it differ by arm.**
- **treatment1:** the gap comes mostly from new 1-year Domain Registration and Domain Transfer.
- **treatment2:** the gap comes mostly from new Microsoft 365, new Domain Registration and Airo, partly offset by lower Domain Registration renewals.

The data is from experiment_order, partition 2026-08-25 (one partition). This is a 3-arm test: control1 has 22,378 users, treatment1 22,626 and treatment2 22,430. Users are visitor_guid-keyed. Per user means all bucketed users in the cohort, buyers and non-buyers. Dividing by buyers instead would give average order value, not GCR per user. There are 67 cells per arm; only the top 8 by |Δ| are shown, so do not sum them.

### treatment2 vs control1 (deciding arm): total Δ +$0.6661/user
| # | Line | New/Renewal | Term | T $/user | C $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|---|---|---|
| 1 | Domain Name Registration | Renewal | year | 0.4282 | 0.8138 | **−0.3856** | −58% | 134 / 168 |
| 2 | Domain Name Registration | New Purchase | year | 20.0178 | 19.7482 | **+0.2696** | +41% | 12,698 / 12,676 |
| 3 | MS Office 365 | New Purchase | year | 4.4098 | 4.1472 | **+0.2626** | +39% | 2,092 / 2,050 |
| 4 | Airo | New Purchase | year | 0.3522 | 0.2200 | +0.1322 | +20% | 72 / 43 |
| 5 | Websites and Marketing | New Purchase | year | 0.3766 | 0.2530 | +0.1236 | +19% | 122 / 115 |
| 6 | Domain Ownership Protection | New Purchase | year | 3.4545 | 3.3447 | +0.1098 | +16% | 3,768 / 3,634 |
| 7 | SSL | New Purchase | year | 0.0936 | 0.0483 | +0.0453 | +7% | 40 / 42 |
| 8 | MS Office 365 | Renewal | year | 0.0467 | 0.0143 | +0.0324 | +5% | 8 / 3 (noise-prone) |

**New vs renewal** (complete roll-up):
- New Purchase: +$1.0161/user (+153%; 31,201 vs 30,959 orders).
- Renewal: −$0.3501/user (−53%; 193 vs 224 orders).

**Line roll-up** (complete; top 8 of 29 lines):

| Line | Δ $/user | Share |
|---|---|---|
| MS Office 365 | +0.3335 | +50% |
| Airo | +0.1520 | +23% |
| Domain Name Registration | −0.1161 | −17% |
| Websites and Marketing | +0.1140 | +17% |
| Domain Ownership Protection | +0.1014 | +15% |
| SSL | +0.0425 | +6% |
| Value Adds | +0.0297 | +4% |
| AI Credit | −0.0270 | −4% |

### treatment1 vs control1: total Δ +$0.6925/user
| # | Line | New/Renewal | Term | T $/user | C $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|---|---|---|
| 1 | Domain Name Registration | New Purchase | year | 20.3539 | 19.7482 | **+0.6057** | +88% | 13,322 / 12,676 |
| 2 | Domain Name Transfer | New Purchase | year | 0.4228 | 0.0795 | **+0.3433** | +50% | 125 / 91 |
| 3 | Domain Marketplace | New Purchase | onetime | 0.7176 | 1.0345 | −0.3169 | −46% | 58 / 65 |
| 4 | Domain Name Registration | Renewal | year | 0.5692 | 0.8138 | −0.2446 | −35% | 200 / 168 |
| 5 | MS Office 365 | New Purchase | year | 3.9128 | 4.1472 | −0.2344 | −34% | 2,012 / 2,050 |
| 6 | Virtual Hosting | New Purchase | year | 0.2351 | 0.0087 | +0.2264 | +33% | 2 / 1 (noise-prone) |
| 7 | Aftermarket Non-Retail | New Purchase | onetime | 0.5963 | 0.4675 | +0.1288 | +19% | 142 / 135 |
| 8 | Airo | New Purchase | year | 0.3419 | 0.2200 | +0.1219 | +18% | 67 / 43 |

**New vs renewal:**
- New Purchase: +$0.9149/user (+132%; 31,733 vs 30,959 orders).
- Renewal: −$0.2223/user (−32%; 275 vs 224 orders).

**Line roll-up** (top 8):

| Line | Δ $/user |
|---|---|
| Domain Name Registration | +0.3610 |
| Domain Name Transfer | +0.3433 |
| Domain Marketplace | −0.2923 |
| MS Office 365 | −0.2453 |
| Virtual Hosting | +0.2352 |
| Aftermarket Non-Retail | +0.1265 |
| Airo | +0.1201 |
| CnP Hosting | +0.0664 |

**How the arms differ:** the Microsoft 365 new-purchase cell moves in opposite directions. It is +$0.2626 in treatment2 and −$0.2344 in treatment1.

**Caveats**
- This is raw (unwinsorized) GCR with no significance test. These cells show where the gap sits, not which effects are real.
- Small cells (Virtual Hosting, MS Office 365 renewal, Domain Marketplace, Domain Transfer) swing on a few high-value orders.
- Renewal Δs in an onsite SERP test mostly reflect customers who happened to renew while bucketed, so they are unlikely to be caused by the treatment.
- Raw totals differ from the Hivemind winsorized/CUPED scorecard (`new_purchase_gcr_amt`, new purchases only) and from Commercial OS.

## Path used
experimentation-hm-whats-it-worth.md, Path C (Product-line GCR decomposition): Step 0, Step 1, then Step 2.

## SQL run
- Step 0: experiment_metadata_snap lookup. Result: bucketing 2026-08-13 → 2026-08-21, baseline control1, visitor_guid.
- Step 1: SELECT MAX(record_create_mst_date), COUNT(DISTINCT record_create_mst_date) FROM hivemind_mart.experiment_order WHERE experiment_id = 'serp_precheck_m365_mod_and_non_mod_1col_single_only' AND record_create_mst_date >= '2026-08-21'. Result: 2026-08-25.
- Step 2: the canonical decomposition SQL with experiment_id = 'serp_precheck_m365_mod_and_non_mod_1col_single_only' and record_create_mst_date = '2026-08-25'. It returned 36 rows; the results preview showed the treatment1 block. I reran the same logic restricted to treatment2, with control1 hard-coded as the control (the same control the canonical CTE resolved) and the same top-8 / complete roll-ups, to read the treatment2 block.
