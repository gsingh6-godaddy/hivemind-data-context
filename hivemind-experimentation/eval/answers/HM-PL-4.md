## Answer
**This data can't tell you which product line's lift is statistically significant in recore_abn_gdexp_13936.**

- **Why:** the product-line GCR breakdown (`hivemind_mart.experiment_order`) uses raw, unwinsorized GCR per user. It has no significance test. Those cells show where the GCR gap sits, not which effects are real. Judging significance from how big a cell is would be misleading.
- **Where to go instead:**
  - Check the Hivemind scorecard for product-specific metrics, such as a product GCR metric in `analysis_result_cln`, each with its own p-value.
  - Or use the segmentation results tools.
- **What I can run instead:** the raw product-line decomposition (Path C), described as "where the gap sits", with no significance claim.

## Path used
experimentation-hm-whats-it-worth.md, Out of scope (decline), Path C rule: "Which product line's lift is statistically significant?" means decline and point to Hivemind scorecard product-specific metrics or the segmentation tools.

## SQL run
none
