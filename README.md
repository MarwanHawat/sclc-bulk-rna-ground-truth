# Normal-tissue RNA confounds bulk transcriptomic readouts in small cell lung cancer

Analysis code and results of a known-composition study by Marwan Alhawat, Hiba S. Merheb, Lara Hamawy, Firas Zakaria, Ali Hage-Diab and Ahmad Diab (Lebanese International University, Beirut).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MarwanHawat/sclc-bulk-rna-ground-truth/blob/main/notebooks/File_S1_sclc_bulk_rna_ground_truth.ipynb)
[Read the notebook with all results on nbviewer](https://nbviewer.org/github/MarwanHawat/sclc-bulk-rna-ground-truth/blob/main/notebooks/File_S1_sclc_bulk_rna_ground_truth.ipynb) | [Preprint of the first version](https://doi.org/10.20944/preprints202612.0567.v1)

![Graphical abstract: tumor and lung profiles are mixed in known proportions to measure the errors of bulk RNA readouts](figures/schematics/Graphical_abstract.png)

## The question

A resected small cell lung cancer (SCLC) sample contains cancer cells, normal lung and immune cells. Bulk RNA measures all of them together, yet it is read as if it came from cancer cells only. We asked how large the resulting errors are.

To know the right answer in advance, we built samples of known composition. The tumor profile of each of 17 patients was mixed with the adjacent lung of the same patient in fixed proportions. SCLC cell lines and profiles summed over the cancer cells of single-cell datasets served as references that contain no lung.

## Main results

A published 50-gene score places each tumor on a neuroendocrine (NE) scale; tumors with a score of 0 or more are called NE-high, the others NE-low. Our correction estimates the share of the RNA that comes from lung and subtracts it before the score is computed. BayesPrism is a published deconvolution method that was run for comparison.

| Readout | Result | Notebook cells |
|---|---|---|
| NE call | NE-high calls were lost at a median of 20% added lung RNA. Keeping 90% of them required a tumor RNA fraction of 0.85 (95% confidence interval, CI, 0.72–0.97). | B03, R2-01 |
| NE call after removing the lung part | All 11 NE-high tumors kept the call up to 50% added lung. | RV01 |
| NE-low cancer cells (12 profiles) | False NE-high calls: 11 with BayesPrism, 1 with our correction. With NE-low cells added to the reference of BayesPrism: 7 and 1, in the same order. BayesPrism was the more accurate method for NE-high cancer cells. | R2-04, R2-09, R2-10, R2-12, R2-13; RV10 and RV11 for NE-high cells |
| RNA of drug targets | With one estimate per patient, cancer cells supplied a median of 33–51% of *TACSTD2* (TROP2) transcripts (range 0–100%) and 97–99% of *DLL3* transcripts. | E06, F02, R2-05 |
| Tumor-detection models | Five of ten models trained on undiluted tumors and cell lines had an area under the receiver operating characteristic curve (AUC) above 0.95 but needed at least 61% tumor RNA at the default threshold. Recalibrating the threshold or training on mixtures lowered this to about 10% for most models. The final (“frozen”) model needed 25% (95% CI 15% to not reached) to detect tumor in 90% of patients. | M01, RV03, R2-02, R2-17 |
| NE–immune correlation | Dilution of unchanged cancer cells by non-cancer RNA was enough to produce a negative correlation between NE and immune scores. | F02, R2-06 |

“Not reached” means that no tumor RNA fraction gave detection in 90% of the patients, because two or more of the 17 tumors were missed even undiluted; an upper confidence limit is “not reached” when this was the case in more than 2.5% of the resampled patient groups. Cells R2-02, R2-08 and R2-14 print 1 instead.

The study used 61 tests with criteria written into the code before each stage ran: 40 were supported, 20 were not and 1 was inconclusive. A later stage of additional checks had 10 further tests (5 supported, 2 not supported, 3 inconclusive), which are counted separately. All tests, including the negative ones, are listed in cell G08. Results from cells whose label starts with R2 were added during peer review; they are post hoc and have no criterion. One of them, R2-17, is a stricter sensitivity analysis of the detection models, in which the training mixtures are also selected without the test patient. The main results of the final model are the same. With nested thresholds, it needs 25% instead of 20% tumor RNA to detect tumor in 90% of patients, and with an unseen diluting lung, it classifies 16 instead of 17 lungs correctly. Of the 14 tests that rest on these models, one would change its outcome: the detection certificate of cell E03 is valid in 18 instead of 19 of 23 patients, just below its criterion of 80%.

## Contents

| Path | Content |
|---|---|
| `notebooks/File_S1_sclc_bulk_rna_ground_truth.ipynb` | The complete analysis with all outputs: data download, tests, figures and tables |
| `figures/schematics/` | Figures 1 to 4 and the graphical abstract (SVG and PNG) |
| `requirements.txt` | Python packages, with the versions used in the run shown |
| `CITATION.cff` | Citation details |

The notebook starts with a list of its parts, the terms used, and a table that links the figures and the tables of results in the paper to their cells. The outputs come from one complete run on 22 December 2026. Afterward, only the explanatory text and the comments were edited. Two cells were added later and run separately, outside Colab, with the same package versions: R2-16 (26 December 2026), which repeats the selection of the genes behind the 54-gene panel, and R2-17 (27 December 2026), the stricter post hoc sensitivity analysis of the detection models.

## Running the notebook

1. Open the notebook in Google Colab with the button above.
2. Choose *Runtime > Run all*. A complete run takes about two hours.

Cell 00 asks for access to Google Drive, where it keeps the public raw files in `MyDrive/SCLC_bulk_RNA/raw`, so that they are downloaded only once. Cell 00c also saves a run log and copies of the figures there. If a download fails, the cell says so and the rest still runs. The R packages (InstaPrism, tidyestimate) and the single-cell packages are installed by the cells that need them. The random seed is fixed; two AUC values can still differ in the third decimal between runs.

## Using the lung-fraction estimate on other data

The estimate is computed in cell B02 and the corrected NE score in cell C05. Both need normal-lung profiles from the same platform as the samples and, if possible, from the same laboratory. With a lung reference from another laboratory, the correction called 3 of 4 NE-low cell lines NE-high and gave no score for 21 of 34 NE-high lines at one or more added fractions (cell R2-10). The correction removes RNA that resembles lung tissue. RNA from stromal or epithelial cells is not removed, and RNA from lymphoid cells only in part (cells R2-07 and R2-11). The estimates are meant for research and not for diagnosis.

## Data sources

All data are public. If you use them, please cite the original studies.

| Dataset | Content | Original study |
|---|---|---|
| [GSE149507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE149507) | Tumor and adjacent lung, arrays | [Cai et al. 2021](https://doi.org/10.1038/s42003-021-01842-7) |
| [GSE60052](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE60052) | Tumors and normal lung, RNA-seq | [Jiang et al. 2016](https://doi.org/10.1371/journal.pgen.1005895) |
| [GSE43346](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE43346), [GSE99312](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE99312) | Tumors, cell lines and normal tissues, arrays; chromatin immunoprecipitation sequencing (ChIP-seq) of the histone mark H3K27me3 | [Sato et al. 2013](https://doi.org/10.1038/srep01911) |
| [sclc_ucologne_2015](https://www.cbioportal.org/study/summary?id=sclc_ucologne_2015) (cBioPortal) | Primary tumors, RNA-seq | [George et al. 2015](https://doi.org/10.1038/nature14664) |
| [62e8f058](https://cellxgene.cziscience.com/collections/62e8f058-9c37-48bc-9200-e767f318a8ec) (CZ CELLxGENE) | Single-cell atlas | [Chan et al. 2021](https://doi.org/10.1016/j.ccell.2021.09.008) |
| [OMIX002441](https://ngdc.cncb.ac.cn/omix/release/OMIX002441) | Single cells of tumor and adjacent lung | [Tian et al. 2022](https://doi.org/10.1038/s41392-022-01150-4) |
| [GSE5350](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5350) | Physically mixed reference RNA | [MAQC Consortium 2006](https://doi.org/10.1038/nbt1239) |
| [GSE10841](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE10841) | SCLC cell lines, arrays | [Tse et al. 2008](https://doi.org/10.1158/0008-5472.CAN-07-5836) |
| [GSE7097](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7097) | SCLC cell lines, arrays | [Olejniczak et al. 2007](https://doi.org/10.1158/1541-7786.MCR-06-0367) |
| [GSE15240](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE15240) | SCLC cell lines, arrays | [Daniel et al. 2009](https://doi.org/10.1158/0008-5472.CAN-08-4210) |
| [GSE19188](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE19188) | Normal lung, arrays | [Hou et al. 2010](https://doi.org/10.1371/journal.pone.0010312) |
| [GSE240789](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE240789) | Sorted cancer cells of circulating-tumor-cell-derived explant (CDX) models, RNA-seq | [Pearsall et al. 2023](https://doi.org/10.1016/j.jtho.2023.07.012) |
| [GSE299684](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE299684) | Single cells of relapsed SCLC | [Stewart et al. 2026](https://doi.org/10.1016/j.jtho.2026.103730) |

The methods (among them BayesPrism, InstaPrism and ESTIMATE) are credited with their references at the end of the notebook, which also names the software packages.

## Use of generative AI

Generative AI (Claude, Anthropic) was used to propose analysis designs, to draft and revise the analysis code and its documentation, and to draw the schematic figures, as declared in the paper. The authors directed the analyses, reviewed the code and its outputs, and take responsibility for them.

## Citation

Please cite the paper. Until it is published, the first version is available as a preprint, which has not been peer reviewed and does not contain the analyses added during peer review (Part R2):

> Alhawat, M.; Merheb, H.S.; Hamawy, L.; Zakaria, F.; Hage-Diab, A.; Diab, A. Normal-Tissue RNA Confounds Bulk Transcriptomic Readouts in Small Cell Lung Cancer: A Known-Composition Study. *Preprints* 2026, 2026120567. https://doi.org/10.20944/preprints202612.0567.v1

Please send questions and corrections as issues in this repository.
