# Cancer Type Classification from RNA-seq Gene Expression (TCGA)

**Research question:** can bulk RNA-seq gene expression alone identify a tumor's cancer type, and which genes is the model relying on?

This is a personal end-to-end biomedical ML project: data cleaning, feature selection, dimensionality reduction, model comparison, evaluation, and a first look at model interpretability. It started as a 5-cancer baseline and was scaled up to the full TCGA pan-cancer set (33 cancer types).

## Status

| Stage | State |
|---|---|
| 5-class baseline (UCI TCGA subset) | Done, results below |
| Pan-cancer pipeline (UCSC Xena Toil data, 33 classes) | Done, results below |
| Per-cancer gene importance (SHAP) | First pass done; needs filtering of non-coding genes and literature checks |
| With vs. without sex-linked genes comparison | Not run yet |

## Data

- **Expression:** UCSC Xena TCGA Toil recompute (RSEM), ~10.5k samples, gene symbols as features.
- **Labels:** cancer-type acronym (BRCA, LUAD, ...) from the cBioPortal TCGA PanCancer Atlas clinical file, joined on TCGA sample ID.
- **Baseline only:** the UCI "gene expression cancer RNA-Seq" dataset (801 samples, 5 types: BRCA, COAD, KIRC, LUAD, PRAD). Its genes are anonymized (`gene_0` ...), which is why the pipeline moved to the Xena data.

Data files are not stored in this repo; see the notebook config cell for where to point `EXPR_PATH` and `CLINICAL_PATH`.

## Pipeline

1. Load expression, clean gene identifiers, normalize sample IDs, join labels.
2. Check the value scale (log2 vs raw) and drop barely-expressed genes.
3. Drop sex-linked genes (see Findings).
4. Stratified 80/20 train/test split; select the 5,000 most variable genes **on the training set only**.
5. PCA (100 components) and standardization.
6. Train Random Forest, Logistic Regression, and XGBoost; compare accuracy and macro F1.
7. Confusion matrix, PCA plot, and a gene-importance estimate.

## Results: 33-class pan-cancer classification

9,563 samples matched between the Xena expression matrix (10,535 samples) and the cBioPortal labels (10,967 samples), with 33,679 genes left after the expression filter. Stratified 80/20 split (1,913 test samples); the 5,000 most variable genes are chosen on the training set only; 100 PCs explain 75.8% of the variance in those 5,000 genes.

| Model | Input | Accuracy | Macro F1 |
|---|---|---|---|
| Logistic Regression | standardized genes | 0.969 | 0.956 |
| XGBoost | 100 PCs | 0.939 | 0.902 |
| Random Forest | 100 PCs | 0.934 | 0.895 |

Logistic Regression is best on both metrics. The three models also see different inputs (standardized genes vs. PCs), so this compares pipelines, not just algorithms.

**Where it struggles** (Logistic Regression, per-class F1, small test counts in parentheses):
- READ 0.77 (n=17) is the weakest class. The confusion matrix shows COAD and READ being mistaken for each other. Colon and rectal adenocarcinomas are closely related tissues, so this is the kind of error I would expect, though I have not tested why.
- CHOL 0.83 (n=7), with misclassifications into LIHC and PAAD, neighboring bile-duct, liver and pancreas tissues.
- UCEC 0.90, COAD 0.92 and ESCA 0.92 are also below average (ESCA is confused with STAD).

Classes with fewer than ~20 test samples have very noisy F1 scores; one sample moves them by several points.

![Normalized confusion matrix](docs/confusion_matrix.png)

![PCA of training set, first two components](docs/pca_scatter.png)

## Earlier result: 5-class baseline

801 samples, 20,531 genes, stratified 80/20 split (161 test samples).

| Model | Input | Accuracy | Macro F1 |
|---|---|---|---|
| Logistic Regression | standardized genes | 0.988 | 0.98 |
| Random Forest | 100 PCs | 0.980 | 0.98 |
| XGBoost | raw genes | 0.980 | 0.97 |

All three models are close to ceiling. The errors concentrate in COAD and LUAD, both adenocarcinomas. With only 161 test samples, a difference of one or two predictions moves accuracy by about one point, so these models are effectively tied.

## Findings

- **Sex is a shortcut.** With sex-linked genes left in, the top-ranked genes included Y-chromosome genes (`RPS4Y1`, `DDX3Y`, `KDM5D`, `UTY`, ...) and `XIST`. These rank high because sex correlates with cancer type (all prostate samples are male, most breast samples are female), not because they mark a cancer. The notebook drops a list of 15 such genes before the split. I did not run the model both ways, so I cannot say how much accuracy the shortcut was adding.
- **The list is incomplete.** `TTTY14` still appears in the SHAP top genes for CESC, so some Y-linked genes remain. Dropping every chrX and chrY gene would be cleaner.
- **The model mostly learns tissue of origin.** The top genes by the PCA-loading importance method are lineage markers: surfactant proteins and `NKX2-1` (lung), `KRT5`/`KRT14`/`DSG3` (squamous/basal epithelium), `KLK3` (prostate, the PSA gene), `SOX10` (melanocyte lineage), plus cancer-testis antigens `MAGEA3` and `PRAME`.
- **Per-cancer SHAP agrees with tissue biology where the genes are named.** From XGBoost trained on the gene columns, 300 test samples (top 5 genes by mean |SHAP|). Examples: PRAD `NKX3-1, KLK3, KLK2, HOXB13`; LIHC `APOC3, ALB, AMBP, APCS, PLG`; PCPG `TH, CHGA, DBH`; THCA `TG, TSHR, FOXE1`; LGG and GBM `GFAP`; SKCM `TYR, PAX3`; COAD `CLCA1, NOX1, GPA33, MUC2`; LUAD and LUSC `SFTPB, SFTPA1`. These are textbook tissue markers, which is a sanity check on the model, not a new biological finding.
- **Many top genes are uninformative names.** Several cancers (ESCA, OV, STAD, UCS, ...) have top genes that are clone-style non-coding identifiers (`RP11-`, `CTB-`, `CTD-`, `AC0...`). These are probably real signals in this expression matrix, but they cannot be interpreted without annotation. The next step is to restrict to protein-coding genes for the interpretation step.
- The importance scores from the PCA-loading method are nearly flat across the top 25 genes, and the method is approximate. Treat that list as candidates, not a ranking. The SHAP model's own test accuracy was not reported.

## Limitations

- Labels are cancer type, so the task is largely tissue-of-origin classification, which is expected to be easy.
- The per-cancer SHAP table uses a 300-sample subset of the test set and one XGBoost model, and has not been checked against the literature gene by gene.
- No external validation cohort; all results are from a single random split of TCGA.
- The sex-gene list in the notebook is partial (see Findings).
- The models use different inputs (genes vs. PCs), and none were tuned.

## Run it

Open `notebooks/TCGA_cancer_classification.ipynb` in Google Colab (CPU runtime; High-RAM helps because the expression matrix is large), edit the config cell, and run top to bottom. The notebook in the repo includes the outputs from my run. The Colab upload cell is only needed if the clinical file is not already in the working directory. Local dependencies are listed in `requirements.txt`.

## Next steps

- Run the model with and without sex-linked genes (or all chrX/chrY genes) and report the difference.
- Restrict the SHAP interpretation to protein-coding genes and check each cancer's top genes against the literature.
- Report the SHAP model's own test accuracy, and add a COAD vs. READ analysis.
- Survival analysis for one cancer type using the clinical file's survival columns.
- Compare against a small neural network.
