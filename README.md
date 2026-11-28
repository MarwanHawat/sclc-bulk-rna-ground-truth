# Normal-tissue RNA in bulk transcriptomic readouts of small cell lung cancer

Analysis code for the manuscript **"Normal-Tissue RNA Confounds Bulk Transcriptomic Readouts in Small Cell Lung Cancer"**
(Marwan Alhawat, Hiba S. Merheb, Lara Hamawy, Firas Zakaria, Ali Hage-Diab and Ahmad Diab; Lebanese International University).
The notebook is Supplementary File S1 of the paper.

## What the study asks

Bulk RNA from a resected SCLC sample mixes cancer cells with normal lung, stroma and immune cells. The notebook measures how much
non-tumour RNA common bulk readouts tolerate, using samples of known composition:

- tumour and adjacent-lung profiles of the same patient mixed in linear expression units at known added fractions;
- cancer-cell-only profiles (two SCLC cell lines, and pseudo-bulk profiles of cells labelled as cancer in two single-cell datasets).

Readouts examined: the neuroendocrine (NE) subtype call, therapy-target RNA (TACSTD2/TROP2, DLL3, CD276 and others), YAP1,
tumour-detection models (AUC and limit of detection), and the bulk NE–immune correlation.

## Repository contents

| Path | Content |
|---|---|
| `notebooks/File_S1_sclc_bulk_rna_ground_truth.ipynb` | The full analysis, from data download to every number, figure and table of the paper |
| `figures/schematics/` | Figures 1 to 4 and the graphical abstract (SVG and PNG) |
| `requirements.txt` | Python packages the notebook imports |

## How to run

1. Open the notebook in Google Colab.
2. Run all cells in order (Runtime > Run all). Cell 00 mounts Google Drive and caches the public raw datasets in
   `MyDrive/SCLC_bulk_RNA/raw`; nothing else is written to Drive.
3. Every result is printed in the notebook. Cell G08 prints Table S1 (every reported number with the cell that produced it) and
   Table S2 (every pre-specified test with its criterion and verdict). Cell G10 reports whether every download-dependent cell ran.

The random seed is fixed (20261111). Cell Q03 prints the software versions of the run.

## Structure of the notebook

| Part | Content |
|---|---|
| A | Data download and quality control |
| B | Primary analysis: known-composition mixtures, lung RNA-fraction estimate, NE call, YAP1, NE–immune association |
| C, M | Exploratory extension: lung-part removal, therapy targets, tumour-detection benchmark (10 models, 4 training designs) |
| D | Confirmation within the cohorts already analysed; the frozen detection model |
| E | Validation: immunostaining, unseen bulk cohort, single-cell exact mixtures |
| F | Sensitivity analyses and single-cell replication |
| P | Post hoc confidence intervals and confusion-matrix counts |
| RV | Stage 8, additional checks with their own pre-specified rules (paired NE evaluation, detection with specificity, threshold and cross-diluent tests, comparison with ESTIMATE, physically mixed RNA from MAQC, estimator by NE subtype, comparison with BayesPrism via InstaPrism, limits of detection on a 1% grid, RNA-to-cell conversion) |
| G | Figures 5 to 9, Figures S1 to S4 and the tables of the paper |
| Q | Calibration of the frozen model, seed variance, software versions |

Each pre-specified test has a numeric pass/fail criterion written into the code before its stage ran. All tests are reported,
including those that were not supported. Cell RV10 installs R and the InstaPrism package (pinned commit) on its first run.

## Data sources (all public)

| Dataset | Source |
|---|---|
| GSE149507, GSE60052, GSE43346 | NCBI GEO |
| George et al. 2015 (sclc_ucologne_2015) | cBioPortal datahub |
| Chan et al. 2021 | CZ CELLxGENE |
| Tian et al. 2022 | NGDC OMIX002441 |
| MAQC (GSE5350, GPL570) | NCBI GEO (Part RV only) |

The notebook downloads each file from its source and records the address and SHA-256 hash of every download.

## Citation

Please cite the paper once it is published. Citation details will be added here.
