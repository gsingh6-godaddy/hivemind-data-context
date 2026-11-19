---
type: table
entry_id: hivemind_mart.user_allocation_history
table: hivemind_mart.user_allocation_history
synonyms: [user_allocation_history, UAH, experiment allocations, experiment allocation, hivemind allocation, bucketing history, cohort assignments, cohort assignment, experiment cohort]
status: DETERMINISTIC
lifecycle: active
intents: [schema_lookup, column_lookup, partition_guidance, experiment_denominator, experiment_join]
grain: one row per analyzed user per experiment_id (deduplicated; bucketed_mst_date = first bucket date)
primary_key: [experiment_id, allocation_id]
partition_column: experiment_id
partition_filter_idiom: "experiment_id = '<experiment_id>' (partition key, Glue catalog 2026-11-19); add bucketed_mst_date BETWEEN real start - 1 day AND real end + 1 day as a row filter, not a partition prune"
catalog_source: redshift_svv
column_count: 9
physical_column_count: 20
alation_table_id: 6977902
owner_team: "Hivemind (Experimentation Platform)"
owner_contact: "#hivemind-support"
schema_fetched: 2026-10-22
last_updated: 2026-11-19
verified_on: 2026-11-19
---

# `hivemind_mart.user_allocation_history`

> One row per user that Hivemind analyzed in an experiment, with cohort and bucket date. Used for true per-cohort user counts and real start/end dates.

## Dimensions

| Column | Type | Description | Synonyms | Is Enum | Sample Values |
|--------|------|-------------|----------|---------|---------------|
| `experiment_id` | STRING | **Partition key** (Spectrum). Experiment key; joins `experiment_metadata_snap`. Always filter (exact, case-sensitive); add a `bucketed_mst_date` range as a row filter. Never NULL. | exp id | no | `recore_abn_gdexp_13936` |
| `cohort_id` | STRING | Cohort (arm). `COUNT(*)` per cohort = the Hivemind cohort sample exactly. Control is NOT flagged here — read `experiment_metadata_snap.baseline_cohort_id`; never infer from names like 'default' or 'off'. | arm, variant | no | `control_variant`, `b_variant`, `default`, `variant1` |
| `bucketed_mst_date` | DATE | First bucket date. Not a partition key (the partition is `experiment_id`); use it as a row filter to bound the bucketing window. | bucket date | no | — |
| `bucketed_mst_ts` | TIMESTAMP | Bucket timestamp, true MST (MIN / MAX = real start / end, equal to `experiment_metadata_snap.first/last_user_bucket_mst_ts`). For outcome joins, attribute only outcomes after exposure: `bucketed_mst_ts <= convert_timezone('mst', outcome_utc_ts)`. | real start, real end, allocation timestamp | no | — |
| `allocation_id` | STRING | One id per analysed user per experiment (primary key with experiment_id). `COUNT(*) = COUNT(DISTINCT allocation_id)` — the table is already deduplicated, so no DISTINCT is needed for counts. | allocation | no | — |
| `shopper_id` | STRING | Shopper id; the user key when `experiment_user_identifier = 'shopper_id'`. NULL on every row of visitor-keyed experiments (190,324 of 190,324 on recore_abn_gdexp_13936, 2026-11-19) — check `experiment_user_identifier` before joining on it. | shopper | no | — |
| `visitor_guid` | STRING | Visitor id; the user key on visitor-keyed experiments (filled on every row there). | visitor | no | — |
| `experiment_user_identifier` | STRING | Id TYPE (which column is the user key), not an id. One value per experiment, never NULL; matches `experiment_metadata_snap.traffic_type_enum`. | id type, keyed by | yes | `shopper_id`, `visitor_guid` |
| `scorecard_template_name` | STRING | Scorecard template the users were analysed under; same value as `analysis_result_cln.scorecard_template_name`. Context only — do not filter on it. | scorecard | no | `hp_core_metrics` |

## Facts

| Column | Type | Description | Synonyms | Aggregation | Unit |
|--------|------|-------------|----------|-------------|------|
| (row count) | — | Analyzed users per cohort = `COUNT(*)` per cohort; matches Hivemind cohort sample sizes exactly (verified on 6 experiments, 2026-11-13). One row per user: `COUNT(*) = COUNT(DISTINCT allocation_id)`. | users, sample | COUNT | users |

## Mandatory Filters

| Filter | Expression | Why | Source |
|--------|------------|-----|--------|
| Date bound | `bucketed_mst_date BETWEEN DATE(first_user_bucket_mst_ts) - 1 AND DATE(last_user_bucket_mst_ts) + 1`, dates taken from `experiment_metadata_snap` for the same experiment | row filter (not a partition key); unbounded scans are ~20× slower and time out. Query one experiment per statement (50–100 s each, close to the 2-min timeout) | user_allocation_history performance rule |
| Experiment | `experiment_id = '<id>'` | scope | user_allocation_history performance rule |

## Omitted Columns

| Column Group | Reason |
|--------------|--------|
| segment copies (`device_breakpoint_name`, `market_site`, `new_existing_customer_name`, `ip_country_name`, `customer_tenure_day_segment`, `domain_ownership_count`, `customer_type`), `visit_count`, `wam_free_trial_flag`, `bucket_session_start_mst_ts`, `cln_create_utc_ts` | not needed for committed use-cases; segment cuts from this table have no significance test |

## Related Tables

| Table | Join Keys | Cardinality | Join Type |
|-------|-----------|-------------|-----------|
| `hivemind_mart.experiment_metadata_snap` | `experiment_id` = `experiment_id` | many_to_one | INNER — source of the control cohort (`baseline_cohort_id`; never infer control from names like 'default', 'off') and of the date bounds |
| `salesforce_lead_cln.opportunity_cln` | `visitor_guid` = `gd_visitor_guid` (or `shopper_id`, per `experiment_user_identifier`) AND `bucketed_mst_ts <= convert_timezone('mst', opp.create_utc_ts)` | many_to_many (one user, several leads) | LEFT |
| `hivemind_mart.experiment_order` | `allocation_id` = `allocation_id` (190,324 of 190,324 join, 0 cohort mismatches on recore_abn_gdexp_13936) | one_to_many | LEFT |

## Never Join

None known.

## Traps

- For triggered experiments this table already IS the triggered/analyzed population (smaller than raw assignments).
- Already deduplicated — cannot be used to measure cross-bucketing.
- **Partition key is `experiment_id`, not `bucketed_mst_date`** (Glue catalog / `svv_external_columns`, re-checked 2026-11-19). Alation Business Context still says `bucketed_mst_date`; that is wrong.
- **`experiment_user_identifier` decides the join key.** `visitor_guid` experiments must join on `visitor_guid`, `shopper_id` experiments on `shopper_id`; the wrong key returns empty or wrong results. Never `COALESCE(shopper_id, visitor_guid)` — logged-in visitors carry both.
- **Time attribution is required for outcome joins**: `bucketed_mst_ts <= convert_timezone('mst', outcome_utc_ts)`, or outcomes from before the experiment get credited to a cohort.

## ⚠️ **OWNER INPUT NEEDED**

These definitions are **not clear** and must be filled in by a Hivemind data owner: `bucket_session_start_mst_ts` (OQ-UA-01); `wam_free_trial_flag` (OQ-UA-02); `device_breakpoint_name, market_site, ip_country_name 'Other' / 'Multiple'` (OQ-UA-03); `customer_tenure_day_segment / domain_ownership_count` (OQ-UA-04); `customer_type / new_existing_customer_name` (OQ-UA-05); `visit_count` (OQ-UA-06); `user key for non-web traffic types` (OQ-UA-07). Each ID is an open question to the Hivemind data owners (#hivemind-support); the full question list is in the PR that added this section. If a question depends on one of them, answer "definition not confirmed by the Hivemind owners" — do not guess.

## Provenance & Gaps

| Field | Source | Status |
|-------|--------|--------|
| columns | redshift_svv (describe_table 2026-10-22); Alation 6977902 | populated |
| partition key | Glue catalog via svv_external_columns 2026-11-19 (experiment_id) | populated |
| dedup / grain | execute_query 2026-11-19, 4 experiments | populated |
| owner | Alation Business Context (Hivemind Team, #hivemind-support) | populated |
