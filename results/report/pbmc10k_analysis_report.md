# PBMC 10k v3 — clean, reproducible scRNA-seq analysis

*10x Genomics PBMC 10k v3 filtered feature-barcode matrix · validated clean rerun · Scanpy 1.11.5*

## Summary

This report documents a clean, top-to-bottom rerun of the PBMC 10k v3 first-pass analysis. Starting from 11,769 filtered barcodes, quality control and Scrublet doublet removal retained **10,502 high-quality singlets**. These cells resolved into **14 Leiden clusters** and **13 marker-supported PBMC cell-type labels**.

The rerun reproduces the major values in the prior project report exactly while correcting two narrative issues: Scrublet detects the resolvable **heterotypic** fraction of doublets, and the data do not support the earlier claim that pDC and HSPC populations fail to resolve with 12 PCs.

## Workflow and validation

| Step | Parameters | Validated result |
|---|---|---:|
| Load | 10x matrix; gene symbols made unique | 11,769 cells × 33,538 genes |
| Cell QC | ≥200 detected genes; <20% mitochondrial counts | 11,043 cells |
| Gene QC | Detected in ≥3 cells | 20,244 genes |
| Doublet detection | Scrublet on QC-passed raw counts | 541 predicted doublets (4.90%); threshold 0.1943 |
| Normalize | CP10k then `log1p` | 10,502 singlets |
| HVG selection | 2,000 from a mitochondrial/ribosomal-free pool | exactly 2,000 HVGs |
| Dimensionality reduction | scaled HVGs; 50-component PCA | 30 PCs used for graph |
| Graph and clustering | 15 neighbors; Leiden resolution 0.4 | 14 clusters |
| Markers | Wilcoxon; MT-/RPS-/RPL- genes excluded | 13 cell-type labels |

The notebook asserts that raw counts are retained before normalization, that Scrublet runs on counts, that the HVG set contains no mitochondrial or ribosomal genes, that marker testing excludes those genes, that every cluster is annotated, and that all table totals equal the retained-cell count.

## Quality control and doublets

Pre-filter QC shows the expected relationship between library complexity and detected genes, with high-mitochondrial outliers removed by the 20% cutoff.

![Pre-filter QC distributions](../figures/qc_pre_filter_distributions.png)

![Pre-filter library complexity](../figures/qc_pre_filter_scatter.png)

Scrublet was run before normalization on QC-passed raw counts. Its automatically selected score threshold was **0.1943**, flagging **541 of 11,043 cells (4.90%)**. This score distribution is shown before removal, including the full range, threshold, and flagged cells.

![Pre-removal Scrublet score distribution](../figures/scrublet_scores_pre_removal.png)

## Clustering and dimensionality

The main analysis uses a 15-nearest-neighbor graph constructed from 30 PCs, followed by UMAP and Leiden clustering at resolution 0.4. The resulting 14 clusters reproduce the prior cluster sizes exactly.

![UMAP colored by Leiden cluster](../figures/umap_clusters.png)

The previous claim that rare populations do not resolve with approximately 12 PCs was tested directly. Each comparison uses the same neighbor count and Leiden settings, and is evaluated against the 30-PC partition.

| PCs | Clusters | ARI versus 30 PCs | Reference-cluster recovery | pDC precision / recall | HSPC precision / recall |
|---:|---:|---:|---:|---:|---:|
| 12 | 13 | 0.702 | 0.862 | 1.00 / 1.00 | 1.00 / 1.00 |
| 20 | 15 | 0.774 | 0.895 | 1.00 / 1.00 | 1.00 / 1.00 |
| 30 | 14 | 1.000 | 1.000 | 1.00 / 1.00 | 1.00 / 1.00 |

Thus, pDC and HSPC populations remain cleanly recovered at 12 PCs by the prespecified precision/recall criterion. The global partition is nevertheless different at 12 PCs, so 30 PCs remain the documented primary setting without an unsupported claim about rare-cell failure. The full comparison is available in [pc_sensitivity.csv](../tables/pc_sensitivity.csv).

## Cell-type annotation

Clusters were annotated from mitochondrial/ribosomal-free Wilcoxon markers and canonical PBMC markers. CD4 naive cells show `CCR7`, `SELL`, `TCF7`, and `LEF1`, whereas memory CD4 cells show `IL7R` and `S100A4`. cDC annotation rests on `FCER1A`, `CD1C`, and `CLEC10A` with low `CD14`, rather than HLA-II genes alone. pDCs are supported by `LILRA4`, `IRF8`, `TCF4`, and `PLD4`; HSPCs by `CD34`, `SOX4`, and `PRSS57`. CD14 and CD16 monocytes are separated by `CD14`/`S100A8/A9` versus `FCGR3A`/`MS4A7`; platelets are supported by `PPBP`, `PF4`, `TUBB1`, and `GNG11`.

![UMAP colored by annotated cell type](../figures/umap_celltypes.png)

![Canonical marker dotplot](../figures/canonical_marker_dotplot.png)

| Cluster | Cell type | Cells | Defining markers | Top differential markers |
|---:|---|---:|---|---|
| 0 | CD8 T cell | 780 | CD8A, CD8B, CD3D, TRAC | CD8B, CD8A, CD3D, CD3E, TRAC |
| 1 | cDC | 173 | FCER1A, CD1C, CLEC10A; HLA-II high, CD14 low | HLA-DPB1, HLA-DPA1, HLA-DRA, HLA-DRB1, CD74 |
| 2 | CD14 Monocyte | 1,948 | CD14, LYZ, S100A8/9, VCAN | S100A8, S100A9, S100A12, VCAN, MNDA |
| 3 | NK cell | 591 | GNLY, NKG7, KLRD1, KLRF1 | NKG7, GNLY, PRF1, KLRD1, CTSW |
| 4 | B cell (naive) | 978 | CD79A, MS4A1, IGHM, IGHD, TCL1A | IGHM, IGHD, CD79A, CD37, TCL1A |
| 5 | CD4 T cell (memory) | 1,832 | IL7R, TRAC, S100A4 | IL7R, TRAC, IL32, LDHB, CD3D |
| 6 | CD4 T cell (naive) | 1,178 | CCR7, SELL, TCF7, LEF1 | TPT1, EEF1A1, LDHB, TCF7, EEF1B2 |
| 7 | pDC | 71 | LILRA4, IRF8, TCF4, PLD4 | CCDC50, UGCG, IRF8, PLD4, TCF4 |
| 8 | CD8 T cell (effector/memory) | 775 | CD8A, GZMK, NKG7, KLRB1 | KLRB1, GZMK, NKG7, KLRG1, GZMA |
| 9 | CD16 Monocyte | 346 | FCGR3A, LST1, MS4A7, CDKN1C | LST1, FCGR3A, AIF1, SMIM25, COTL1 |
| 10 | Platelet | 165 | PPBP, PF4, TUBB1, GNG11 | PF4, NRGN, PPBP, TUBB1, CAVIN2 |
| 11 | CD14 Monocyte | 1,152 | CD14, LYZ, S100A8/9 | CPVL, LGALS2, PSAP, FGL2, NEAT1 |
| 12 | B cell | 485 | MS4A1, CD79A, BANK1 | CD79A, MS4A1, BANK1, CD74, HLA-DQA1 |
| 13 | HSPC | 28 | CD34, SOX4, PRSS57 | SOX4, CD34, PRSS57, CDK6, NPM1 |

## Composition

| Cell type | Cells | % of singlets |
|---|---:|---:|
| CD14 Monocyte | 3,100 | 29.5 |
| CD4 T cell (memory) | 1,832 | 17.4 |
| CD4 T cell (naive) | 1,178 | 11.2 |
| B cell (naive) | 978 | 9.3 |
| CD8 T cell | 780 | 7.4 |
| CD8 T cell (effector/memory) | 775 | 7.4 |
| NK cell | 591 | 5.6 |
| B cell | 485 | 4.6 |
| CD16 Monocyte | 346 | 3.3 |
| cDC | 173 | 1.6 |
| Platelet | 165 | 1.6 |
| pDC | 71 | 0.7 |
| HSPC | 28 | 0.3 |

The composition is consistent with a broad PBMC mixture dominated by CD14 monocytes and T-cell populations, with B cells, NK cells, dendritic-cell populations, platelets, and a small HSPC population all represented. The two CD14-monocyte clusters are merged only at the cell-type level and may represent within-lineage state or subset structure.

## Reproducibility and deliverables

The notebook consolidates the full computational path into a reproducible, top-to-bottom workflow. Results, annotations, and narrative claims were reviewed and validated.

- [Analysis notebook](../../notebooks/pbmc10k_analysis_clean.ipynb)
- Processed AnnData object (`results/pbmc10k_processed.h5ad`, generated when the notebook is run)
- [Cluster markers](../tables/cluster_markers.csv)
- [Cluster summary](../tables/cluster_summary.csv)
- [Cell-type composition](../tables/celltype_composition.csv)

The validated environment used Python 3.11.11, Scanpy 1.11.5, AnnData 0.12.19, NumPy 2.4.6, pandas 2.3.3, SciPy 1.17.1, scikit-learn 1.9.0, igraph 0.11.9, and leidenalg 0.10.2. The graph-library versions are pinned because newer igraph/leidenalg releases yielded a different 15-cluster partition.

## Limitations

- This is a first-pass, marker-based annotation rather than reference-mapped label transfer.
- No ambient-RNA correction was applied; shared lineage genes can therefore be affected by ambient signal.
- Scrublet does not reliably identify homotypic doublets.
- The data support stable recovery of pDC and HSPC groups across the tested PC settings, but the global cluster partition varies with PC count.
