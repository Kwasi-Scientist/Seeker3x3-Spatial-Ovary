# Takara Seeker 3×3 Ovary Spatial Transcriptomics — End-to-End Analysis (Scanpy/Squidpy)

This repository contains an end-to-end analysis of a **single Takara Seeker 3×3 ovary spatial transcriptomics sample**, implemented in a Jupyter notebook. The workflow follows the take-home assignment structure and emphasizes **transparent, auditable preprocessing**, **spatial feature selection**, and **interpretable clustering/cell typing**.

## Assignment Context
- Paper: https://www.pnas.org/doi/10.1073/pnas.2317418121  
- Data: https://console.latch.bio/s/15278299005943478  
- Seeker 3×3 info: https://curiobioscience.com/seeker/

Required steps:
1) Quality Control  
2) Normalization  
3) Feature Selection  
4) Dimensionality Reduction  
5) Clustering  
6) Cell Typing  
7) Differential Expression  

For each step, the notebook includes:
- An implemented method with rationale/assumptions
- A multiple-choice question (MCQ) targeting the *biological* interpretation of that step

---

## Methods Summary (What was implemented)
### 1) Quality Control (QC)
- Computed standard QC metrics (e.g., total counts, detected genes, mitochondrial fraction).
- Visual QC: histograms, violins, and scatter relationships (counts vs genes; counts vs mt%).

### 2) Normalization
- CPM-style library-size normalization (`scanpy.pp.normalize_total`, target sum = 1e4)
- Log transform (`scanpy.pp.log1p`)
- Raw counts preserved in layers for provenance and for methods requiring counts.

### 3) Feature Selection (Spatial)
- **Moran’s I spatial autocorrelation** used to prioritize spatially structured genes.
- Selected top spatially autocorrelated genes for downstream embedding via PCA `mask_var`.

### 4) Dimensionality Reduction
- PCA computed on selected genes (via `mask_var`) and stored in `adata.obsm["X_pca"]`.
- Neighborhood graph computed once from PCA representation.
- UMAP computed from the neighbor graph.

### 5) Clustering
- Leiden clustering performed across a **resolution sweep**.
- Cluster labels stored in `adata.obs` with consistent naming (e.g., `leiden_r0p35`).

### 6) Cell Typing (Marker-based)
- Marker sets derived from the study text and domain knowledge.
- Marker scoring performed and maximum-score assignment used to generate predicted broad/sub cell types.

### 7) Differential Expression (Within-cluster)
- `scanpy.tl.rank_genes_groups` run per Leiden resolution.
- DE tables exported as CSV, sorted by log fold-change and filtered by adjusted p-value cutoff.

---

## Repository Structure (Suggested)
.
├── notebooks/
│ └── seeker_ovary_end_to_end.ipynb
├── tables/
│ └── (exported DE tables by resolution)
├── figures/
│ └── (QC / PCA / UMAP / spatial plots)
├── environment.yml (optional) / requirements.txt
└── README.md


## Key AnnData Conventions Used

This notebook follows standard `AnnData`/Scanpy conventions to keep preprocessing and downstream analysis reproducible and auditable.

- **`adata.X`**
  - Primary working matrix for downstream steps (PCA/UMAP/Leiden, DE), typically **log-normalized** (and optionally scaled).
- **`adata.layers["counts"]`**
  - Raw (unnormalized) count matrix preserved prior to normalization.
- **`adata.layers["counts_lognorm"]`**
  - Log-normalized expression matrix (CP10K/CPM-style normalization + `log1p`).
- **`adata.raw`**
  - Snapshot of the log-normalized (unscaled) data used for reference/plotting when needed.
  - Note: `adata.raw` is intended as a stable “reference layer” and is not modified by scaling.
- **`adata.obs`**
  - Per-cell (per-spot) metadata (e.g., QC metrics, Leiden labels, predicted cell types).
  - Examples: `total_counts`, `n_genes_by_counts`, `pct_counts_mt`, `leiden_r0p35`, `celltype_pred`.
- **`adata.var`**
  - Per-gene metadata (e.g., Moran’s I / spatial autocorrelation statistics, feature flags).
  - Examples: `moran_I`, `pval`, `pval_fdr`, `highly_autocorr` (or analogous boolean flags).
- **`adata.obsm`**
  - Low-dimensional embeddings.
  - Examples: `X_pca`, `X_umap`, and any assay-specific spatial coordinates when present.
- **`adata.uns`**
  - Unstructured results and provenance (parameters used, method metadata, and summary outputs).
  - Examples: `dimred_params`, `leiden_resolutions`, `rank_genes_groups` keys, plotting parameters.

### Provenance and Reproducibility Notes

- **Single source of truth for parameters**: key analysis parameters are stored in `adata.uns` (e.g., normalization, dimensionality reduction, Leiden resolutions, DE settings) to enable consistent reruns.
- **Non-destructive preprocessing**: raw counts are preserved in `adata.layers["counts"]` prior to normalization; log-normalized values are stored in `adata.layers["counts_lognorm"]`.
- **Clear separation of concerns**:
  - Feature selection is performed independently of dimensionality reduction.
  - Dimensionality reduction (PCA/UMAP) uses the selected feature set (e.g., top spatially autocorrelated genes) without permanently subsetting the full object unless explicitly stated.
