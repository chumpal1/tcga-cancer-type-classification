# Cancer Type Classification from RNA-seq Gene Expression (TCGA)

**Research question:** can bulk RNA-seq gene expression alone identify a tumor's cancer type, and which genes is the model relying on?

This is a personal end-to-end biomedical ML project: data cleaning, feature selection, dimensionality reduction, model comparison, evaluation, and a first look at model interpretability. It started as a 5-cancer baseline and is being scaled up to the full TCGA pan-cancer set (~33 cancer types).

## Status

| Stage | State |
|---|---|
| 5-class baseline (UCI TCGA subset) | Done, results below |
| Pan-cancer pipeline (UCSC Xena Toil data, ~33 classes) | Notebook written; evaluation numbers to be added after the final run |
| Per-cancer gene importance (SHAP or one-vs-rest) | Planned |

## Data

- **Expression:** UCSC Xena TCGA Toil recompute (RSEM), ~10.5k samples, gene symbols as features.
- **Labels:** cancer-type acronym (BRCA, LUAD, ...) from the cBioPortal TCGA PanCancer Atlas clinical file, joined on TCGA sample ID.
- **Baseline only:** the UCI "gene expression cancer RNA-Seq" dataset (801 samples, 5 types: BRCA, COAD, KIRC, LUAD, PRAD). Its genes are anonymized (`gene_0` ...), which is why the pipeline moved to the Xena data.

Data files are not stored in this repo; see the notebook config cell for where to point `EXPR_PATH` and `CLINICAL_PATH`.

## Pipeline

1. Load expression, clean gene identifiers, normalize sample IDs, join labels.
2. Check the value scale (log2 vs raw) and drop barely-expressed genes.
3. Optionally drop sex-linked genes (see Findings).
4. Stratified 80/20 train/test split; select the 5,000 most variable genes **on the training set only**.
5. PCA (100 components) and standardization.
6. Train Random Forest, Logistic Regression, and XGBoost; compare accuracy and macro F1.
7. Confusion matrix, PCA plot, and a gene-importance estimate.

## Preliminary results: 5-class baseline

801 samples, 20,531 genes, stratified 80/20 split (161 test samples).

| Model | Input | Accuracy | Macro F1 |
|---|---|---|---|
| Logistic Regression | standardized genes | 0.988 | 0.98 |
| Random Forest | 100 PCs | 0.980 | 0.98 |
| XGBoost | raw genes | 0.980 | 0.97 |

All three models are close to ceiling. The errors concentrate in COAD and LUAD, both adenocarcinomas. With only 161 test samples, a difference of one or two predictions moves accuracy by about one point, so these models are effectively tied.

## Findings so far (pan-cancer data)

- **Sex is a shortcut.** With sex-linked genes left in, the top-ranked genes included Y-chromosome genes (`RPS4Y1`, `DDX3Y`, `KDM5D`, `UTY`, ...) and `XIST`. These rank high because sex correlates with cancer type (all prostate samples are male, most breast samples are female), not because they mark a cancer. The notebook can drop them (`DROP_SEX_GENES`), and the model should be compared with and without them.
- **The model mostly learns tissue of origin.** With sex genes removed, the top-ranked genes are lineage markers: surfactant proteins and `NKX2-1` (lung), `KRT5`/`KRT14`/`DSG3` (squamous/basal epithelium), `KLK3` (prostate, the PSA gene), `SOX10` (melanocyte lineage), plus cancer-testis antigens `MAGEA3` and `PRAME`.
- The importance scores are nearly flat across the top 25 genes, and the method (random-forest PC importances weighted by PCA loadings) is approximate. Treat the list as candidates, not a ranking.

## Limitations

- Labels are cancer type, so the task is largely tissue-of-origin classification, which is expected to be easy.
- Gene importance here is global, not per cancer type.
- No external validation cohort; all results are from a single random split of TCGA.
- The sex-gene list in the notebook is partial.

## Run it

Open `notebooks/TCGA_cancer_classification.ipynb` in Google Colab (CPU runtime; High-RAM helps because the expression matrix is large), edit the config cell, and run top to bottom. Local dependencies are listed in `requirements.txt`.

## Next steps

- Report the full pan-cancer results (accuracy, macro F1, per-class table) with and without sex-linked genes.
- Per-cancer gene importance (SHAP or one-vs-rest coefficients) checked against the literature.
- Compare against a small neural network.
