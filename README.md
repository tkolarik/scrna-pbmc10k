# PBMC 10k single-cell RNA-seq analysis

A reproducible Scanpy analysis of the 10x Genomics PBMC 10k v3 filtered feature-barcode matrix. The workflow performs QC, Scrublet doublet detection, CP10k normalization, highly variable gene selection, PCA, neighbor-graph construction, UMAP, Leiden clustering, marker testing, cell-type annotation, and output validation in a single top-to-bottom notebook.

## Project layout

- `data/raw/filtered_feature_bc_matrix/`: the extracted 10x matrix (`matrix.mtx.gz`, `features.tsv.gz`, `barcodes.tsv.gz`). Not tracked in git — see [Data](#data).
- `notebooks/pbmc10k_analysis_clean.ipynb`: the analysis notebook.
- `src/scrna_pbmc/`: reusable QC, preprocessing, and annotation helpers.
- `results/`: report, figures, and tables produced by the notebook.

## Data

The input is the public 10x Genomics **PBMC 10k v3** dataset. Download the *Feature / cell matrix (filtered)* from the 10x Genomics single-cell gene expression datasets page and extract it so the matrix files land in:

```
data/raw/filtered_feature_bc_matrix/
├── matrix.mtx.gz
├── features.tsv.gz
└── barcodes.tsv.gz
```

The notebook discovers the project root and this matrix automatically.

## Environment

Python 3.11 is recommended. Graph-library versions are pinned because newer igraph/leidenalg releases produce a different (15-cluster) partition instead of the reported 14-cluster result.

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Running

Open `notebooks/pbmc10k_analysis_clean.ipynb` in Jupyter and run all cells from a clean kernel, or execute it headlessly:

```bash
.venv/bin/python -m jupyter nbconvert \
  --to notebook --execute notebooks/pbmc10k_analysis_clean.ipynb \
  --output pbmc10k_analysis_clean.ipynb \
  --output-dir notebooks \
  --ExecutePreprocessor.timeout=1800
```

## Outputs

Running the notebook writes beneath `results/`:

- `pbmc10k_processed.h5ad`
- cluster-marker, cluster-summary, cell-composition, and PC-sensitivity tables in `tables/`
- pre-filter QC, pre-removal Scrublet, UMAP, and canonical-marker figures in `figures/`
- a written report in `report/`

The notebook includes assertions for raw-count preservation, Scrublet ordering, exactly 2,000 mitochondrial/ribosomal-free HVGs, marker-test exclusions, complete cluster annotation, and table totals. It compares clustering with 12, 20, and 30 PCs rather than asserting a dimensionality choice without evidence.

## Validation results and known discrepancies

The run reproduces these values: 11,769 starting barcodes, 11,043 QC-passed cells, 541 predicted doublets, 10,502 retained singlets, 14 Leiden clusters, and 13 cell-type labels.

Against the 30-PC reference, the rare pDC and HSPC populations both had 1.0 precision and recall at 12 PCs, so a claim that they fail to resolve at low PC counts is not supported. The global 12-PC partition is nevertheless different (13 clusters, ARI 0.702, overall reference-cluster recovery 0.862), so 30 PCs remain the documented primary choice.

The QC panel plots the complete pre-removal Scrublet score distribution and uses the term "heterotypic doublets." During validation, igraph 1.0.0 with leidenalg 0.12.0 yielded 15 clusters; pinning igraph 0.11.9 and leidenalg 0.10.2 restored the reported 14-cluster partition.
