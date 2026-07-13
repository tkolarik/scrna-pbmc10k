# Data

This directory is intentionally kept out of version control. Download the public
10x Genomics **PBMC 10k v3** dataset and place the extracted *filtered* feature-barcode
matrix here so the files land at:

```
data/raw/filtered_feature_bc_matrix/
├── matrix.mtx.gz
├── features.tsv.gz
└── barcodes.tsv.gz
```

Get the *Feature / cell matrix (filtered)* from the 10x Genomics single-cell gene
expression datasets page (PBMC from a healthy donor, 10k cells, v3 chemistry). The
notebook locates the matrix automatically once it is extracted here.
