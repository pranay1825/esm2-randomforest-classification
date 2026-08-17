# ESM2 Random Forest Classification

Protein family classifier for BLIP / BLIP-I beta-lactamase inhibitory proteins, built on
[ESM2](https://github.com/facebookresearch/esm) (`facebook/esm2_t33_650M_UR50D`) sequence embeddings.

## What this notebook does

- **Embedding**: Parses positive/negative protein sequences from FASTA and embeds them with
  ESM2 (mean-pooled last hidden state), caching embeddings to disk so long runs can resume
  after a Colab disconnect.
- **Classification**: Trains and evaluates two classifiers on the embeddings via
  leave-one-out and stratified k-fold cross-validation:
  - Random Forest (`scikit-learn`)
  - A 3-layer MLP (`PyTorch`)
- **Near-duplicate control**: Uses pairwise sequence identity (Biopython) against known
  reference sequences to exclude near-duplicates from training before sanity-checking the
  model on those references.
- **Weak-hit rescue**: Applies the trained model to a set of "weak hit" candidate sequences,
  ranks them by predicted probability, and exports the ranked list to CSV for manual review.
- **Peptide loop screening**: Scores full-length candidates against individual loop
  fragments to sanity-check whether predictions are being driven by the relevant structural
  loops.

## Results

Dataset: 1,749 sequences (159 positives, 1,590 negatives). Both models were evaluated with
leave-one-out cross-validation (LOOCV) over the full set.

| Model         | LOOCV AUROC | Precision | Recall | F1    |
| ------------- | ----------- | --------- | ------ | ----- |
| Random Forest | 1.000       | 1.000     | 0.956  | 0.977 |
| MLP (3-layer) | 1.000       | 1.000     | 1.000  | 1.000 |

The Random Forest result is stable across resampling: repeated stratified 10-fold CV
(10 seeds) gives a mean AUROC of 1.000 ± 0.000.

Score separation for the MLP is clean — positives average 0.997–1.000 and negatives
0.000–0.144, with no positives below 0.5 and no negatives above it.

**A note on these numbers.** Near-perfect scores on a task like this usually mean the two
classes are trivially separable in ESM2 embedding space rather than that the model is
doing something subtle. The notebook includes a near-duplicate control (sequences ≥95%
identical to the reference are excluded from training before the model is asked to score
those references) to guard against the most obvious form of leakage. Treat the metrics as
evidence that the embedding separates these families well, not as a benchmark against
harder negatives.

## Requirements

```
transformers
torch
numpy
tqdm
scikit-learn
biopython
pandas
matplotlib
```

The notebook was developed in Google Colab and expects input/output paths under Google
Drive (`/content/drive/MyDrive/BLIP_ML/...`); update these paths if running elsewhere.

## Usage

Open `Model_randomforest_esm2.ipynb` in Colab (or Jupyter with a GPU/CPU environment),
mount your data directory, and run the cells top to bottom. Long-running cross-validation
cells checkpoint progress to disk and can be safely resumed.
