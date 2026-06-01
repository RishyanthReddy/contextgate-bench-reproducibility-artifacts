# ContextGate-Bench Anonymous Review Artifacts

This repository branch is a trimmed reviewer-access package for the
ContextGate-Bench manuscript. It contains derived benchmark artifacts,
supplementary tables, final figure exports, and small rebuild scripts needed to
check the manuscript's data/code availability claims during anonymous review.

This branch intentionally excludes the submitted manuscript source, compiled
manuscript PDF, author metadata, internal project-management records,
remediation ledgers, issue trackers, and private execution-dashboard links.

## Contents

- `artifacts/results_reports/`: registered result tables, schemas, summaries,
  and route-decision reports.
- `artifacts/manuscript_tables/`: CSV table exports and the table manifest.
- `artifacts/figures_singles/`: final PDF/PNG figure exports and the figure
  manifest.
- `artifacts/scripts/`: scripts used to rebuild manuscript tables and figure
  exports from registered artifacts.
- `artifacts/supplementary/`: supplementary workbook files and a short index.

## Reproduce Tables And Figures

From the repository root, run:

```bash
python artifacts/scripts/build_contextgate_manuscript_tables.py
python artifacts/scripts/build_contextgate_publication_figures.py
```

The supplementary workbooks are provided directly in
`artifacts/supplementary/`. The figure manifest is
`artifacts/figures_singles/publication_figure_manifest.json`, and the table
manifest is `artifacts/manuscript_tables/manuscript_table_manifest.json`.

## Data Access

This package contains derived benchmark artifacts and validation outputs.
Public spatial transcriptomics datasets should be accessed from their original
public repositories or from source locations described by the dataset manifests
and supplementary tables. Datasets rejected for access or schema reasons are
retained in the rejected registry and are not used for manuscript claims.

## Scope Notes

- The primary executed benchmark covers targeted-panel, imaging-based CosMx and
  Xenium datasets.
- The GSE311609 evidence is bounded marker-derived validation, not full
  41-section validation.
- The LIANA+/COMMOT adapter probe produced no claim-eligible native adapter
  output; mature-adapter confirmation is not claimed.
- Synthetic ladders validate evaluator behavior and detectability under
  registered controls; they do not prove real communication biology in every
  dataset.

No archival DOI is claimed for this anonymous-review snapshot.
