## Answer
**Both treatments beat Control on raw GCR per user: Treatment2-Summary-card (the deciding arm) by +$3.7078 and Treatment1-Show-users-on-overview by +$2.7279. Treatment2's gap is overwhelmingly yearly MS Office 365 renewals (+$3.3593, 91% of the gap). In an onsite test that is most likely renewal timing, not a treatment effect.**

The data is from experiment_order, partition 2026-10-08 (one partition). Users are shopper_id-keyed. Cohorts: Control has 34,215 users, Treatment1 34,447 and Treatment2 34,053. Per user means all bucketed users in the cohort, buyers and non-buyers. Dividing by buyers instead would give average order value, not GCR per user. Only the top 8 cells by |Δ| are shown; do not sum them.

### Treatment2-Summary-card vs Control (deciding arm): total Δ +$3.7078/user
| # | Line | New/Renewal | Term | T $/user | C $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|---|---|---|
| 1 | MS Office 365 | Renewal | year | 42.6133 | 39.2540 | **+3.3593** | +91% | 4,651 / 4,600 |
| 2 | MS Office 365 | New Purchase | year | 28.5430 | 27.6921 | **+0.8509** | +23% | 7,580 / 7,500 |
| 3 | Domain Name Registration | New Purchase | year | 3.5689 | 4.4041 | **−0.8352** | −23% | 1,987 / 2,103 |
| 4 | MS Office 365 | Renewal | month | 7.3400 | 8.1008 | **−0.7608** | −21% | 8,167 / 8,490 |
| 5 | Value Adds | Renewal | month | 7.2883 | 6.7633 | +0.5250 | +14% | 2,922 / 2,836 |
| 6 | Miscellaneous Fees and Other | New Purchase | onetime | 0.9820 | 0.5118 | +0.4702 | +13% | 49 / 24 |
| 7 | Paid IT | New Purchase | year | 0.6594 | 1.0599 | −0.4005 | −11% | 52 / 55 |
| 8 | Value Adds | New Purchase | month | 4.9510 | 4.5976 | +0.3534 | +10% | 1,149 / 1,126 |

The pair has 146 cells. Note that MS Office 365 renewals move in opposite directions by term: the yearly term is +$3.36 and the monthly term is −$0.76. Netting the terms would hide that.

**New vs renewal** (complete roll-up):

| Type | T $/user | C $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|
| Renewal | 72.4351 | 69.4779 | **+2.9572** | +80% | 24,049 / 24,088 |
| New Purchase | 47.7738 | 47.0229 | **+0.7509** | +20% | 20,227 / 20,299 |

**Product-line roll-up** (complete; top 8 of 43 lines):

| Line | Δ $/user | Share |
|---|---|---|
| MS Office 365 | +3.8215 | +103% |
| Domain Name Registration | −0.9339 | −25% |
| Value Adds | +0.8784 | +24% |
| Professional Web Services | −0.4785 | −13% |
| Miscellaneous Fees and Other | +0.4702 | +13% |
| Paid IT | −0.4362 | −12% |
| Virtual Hosting | +0.3955 | +11% |
| WordPress Managed Plans | −0.2462 | −7% |

### Treatment1-Show-users-on-overview vs Control: total Δ +$2.7279/user
| # | Line | New/Renewal | Term | T $/user | C $/user | Δ $/user | Share | Orders T / C |
|---|---|---|---|---|---|---|---|---|
| 1 | MS Office 365 | New Purchase | year | 28.4185 | 27.6921 | +0.7264 | +27% | 7,887 / 7,500 |
| 2 | Domain Name Registration | Renewal | year | 5.7078 | 5.1023 | +0.6055 | +22% | 3,482 / 3,607 |
| 3 | MS Office 365 | Renewal | year | 39.7604 | 39.2540 | +0.5064 | +19% | 4,480 / 4,600 |
| 4 | MS Office 365 | Renewal | month | 7.6602 | 8.1008 | −0.4406 | −16% | 8,040 / 8,490 |
| 5 | Professional Web Services | Renewal | year | 0.0094 | 0.3398 | −0.3304 | −12% | 1 / 11 (noise-prone) |
| 6 | Domain Name Registration | New Purchase | year | 4.0930 | 4.4041 | −0.3111 | −11% | 1,878 / 2,103 |
| 7 | Paid IT | New Purchase | year | 1.3475 | 1.0599 | +0.2876 | +11% | 64 / 55 |
| 8 | Search Engine Visibility | New Purchase | 6-month | 0.2432 | 0.0000 | +0.2432 | +9% | 2 / 0 (noise-prone) |

**New vs renewal:**
- New Purchase: +$1.8523/user (+68%; 20,480 vs 20,299 orders).
- Renewal: +$0.8741/user (+32%; 23,268 vs 24,088 orders).

**Line roll-up** (top 6):

| Line | Δ $/user |
|---|---|
| MS Office 365 | +0.8985 |
| Professional Web Services | −0.4955 |
| Virtual Hosting | +0.4522 |
| Search Engine Visibility | +0.4405 |
| Paid IT | +0.4057 |
| Domain Name Registration | +0.2948 |

**Caveats**
- This is raw (unwinsorized) GCR with no significance test. These cells show where the gap sits, not which effects are real.
- Renewal GCR inside an onsite test is mostly customers who happened to renew while bucketed. Treat the large MS Office 365 yearly-renewal Δ in Treatment2 with caution before attributing it to the summary card.
- Small cells (Search Engine Visibility, Professional Web Services, Miscellaneous Fees) swing on single orders.
- These raw figures differ from Hivemind's winsorized, new-purchase-scoped M365 guardrail metrics and from Commercial OS. The governed iGCR for this experiment ($355,164, on `new_o365_addons_purchase_gcr_amt`) is a separate number (Path A).

## Path used
experimentation-hm-whats-it-worth.md, Path C (Product-line GCR decomposition): Step 0, Step 1, then Step 2.

## SQL run
- Step 0: experiment_metadata_snap lookup. Result: bucketing 2026-09-21 → 2026-10-07, baseline Control, shopper_id.
- Step 1: SELECT MAX(record_create_mst_date), COUNT(DISTINCT record_create_mst_date) FROM hivemind_mart.experiment_order WHERE experiment_id = 'productivity_email_users_page' AND record_create_mst_date >= '2026-10-07'. Result: 2026-10-08.
- Step 2: the canonical decomposition SQL with experiment_id = 'productivity_email_users_page' and record_create_mst_date = '2026-10-08' (101 s, 32 rows). The results preview truncated the Treatment2 block, so I reran the same logic restricted to cohort_id IN ('Control','Treatment2-Summary-card'), with the same per-user denominator, top 8 cells and complete line / new_renewal roll-ups. The total Δ matched (+3.7078).
