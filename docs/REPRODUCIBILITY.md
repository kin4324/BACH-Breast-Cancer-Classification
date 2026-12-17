# Reproducibility and execution guide

## Current execution environment

The notebooks were authored for Google Colab and contain Google Drive mounting, shell-based package installation, and fixed `/content/...` paths. The repository currently preserves the notebook workflows rather than providing a standalone Python training CLI.

## Google Colab steps

1. Upload or open the repository notebooks in Colab.
2. Enable a GPU runtime when available.
3. Put the authorized dataset archive at `MyDrive/BACH/archive.zip`.
4. Run the Drive mount and extraction cells.
5. Confirm extraction produced `BACH_raw/main_folder/train_folder` and `BACH_raw/main_folder/testing_folder`.
6. Confirm that the four class folder names match between train and test and verify the sorted class-to-index mapping.
7. Run the selected notebook from top to bottom.
8. Preserve the output checkpoint directory and record the runtime/library versions for the experiment.

## Checkpoint destinations in the current notebooks

- Patch-level: `/content/drive/MyDrive/model/best_patch_model.pth`.
- Image-level: `/content/drive/MyDrive/my_model_checkpoints/best_fold_<fold_id>.pth`.

These locations are hard-coded in notebook cells. Update save and load locations together if changing them.

## Reproducibility recommendations

- Record Python, PyTorch, Torchvision, CUDA, and GPU versions.
- Record the dataset source/version, file counts, class names, and class-index mapping.
- Set and record random seeds for Python, NumPy, and PyTorch (including CUDA) before training. The image-level fold splitter already uses random state 42; the supplied notebooks do not establish a complete global seed protocol.
- Save the exact config and checkpoint used for each reported result.
- Report mean and standard deviation across folds where applicable, plus held-out test metrics.
- Do not tune against the test set.
