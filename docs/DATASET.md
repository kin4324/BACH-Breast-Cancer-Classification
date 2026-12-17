# Dataset notes

## Dataset described by the supplied project files

The original `src/README.md` identifies the dataset as Part A of BACH and cites:

> Aresta, Guilherme, et al. “BACH: Grand challenge on breast cancer histology images.” Medical Image Analysis 56 (2019): 122–139.

That project note reports 400 color RGB images for training/validation, four categories (`Normal`, `Benign`, `Insitu`, `Invasive`), image dimensions of 2048 × 1536, and a 40-image labeled test set obtained from Kaggle.

These counts and the test-set provenance are statements from the supplied project note, not independently verified dataset metadata. Check the exact downloaded archive, source page, license, and permitted use before redistribution or publication.

## Expected folder layout

```text
BACH_raw/main_folder/
├── train_folder/
│   ├── Benign/
│   ├── InSitu/
│   ├── Invasive/
│   └── Normal/
└── testing_folder/
    ├── Benign/
    ├── InSitu/
    ├── Invasive/
    └── Normal/
```

Directory names are illustrative and must match the archive exactly. Both notebooks enumerate class folders alphabetically to create integer labels. Ensure train and test have identical class names and ordering. In the patch-level notebook, the early-Normal rule hard-codes class index 0, so confirm that this index maps to `Normal` in the actual sorted order.

## Data handling

- Keep the dataset outside Git history unless its terms explicitly allow redistribution.
- Do not commit patient identifiers, private annotations, or other sensitive data.
- Keep the test set separate from model fitting and hyperparameter selection.
- Record the dataset version/source and any preprocessing applied when publishing results.
