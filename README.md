# BACH Breast Cancer Histology Image Classification

A deep-learning project for classifying breast histopathology images
from the **BACH 2018 (ICIAR 2018)** dataset. The project implements and
compares two approaches based on **EfficientNet-B0**:

-   **Image-level classification** --- classify a resized whole image.
-   **Patch-level classification** --- classify informative image
    patches and aggregate patch evidence to predict the image label.

The notebooks are the primary implementation and experimentation
interface. This repository is intended for research and educational use;
it is **not a medical device** and must not be used to make clinical
decisions.

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Dataset](#dataset)
-   [Methods](#methods)
    -   [Image-level classification](#1-image-level-classification)
    -   [Patch-level classification](#2-patch-level-classification)
-   [Reported Results](#reported-results)
-   [Repository Structure](#repository-structure)
-   [Environment and Installation](#environment-and-installation)
-   [How to Run](#how-to-run)
-   [Configuration Notes](#configuration-notes)
-   [Reproducibility and Limitations](#reproducibility-and-limitations)
-   [Documentation](#documentation)
-   [References](#references)

------------------------------------------------------------------------

## Overview

The goal is to classify breast histology images into four tissue
categories:

1.  Normal
2.  Benign
3.  In Situ
4.  Invasive

The project explores two different levels of visual analysis.
Image-level classification uses the complete image as one model input.
Patch-level classification divides an image into smaller regions,
filters out patches considered uninformative, classifies the remaining
patches, and combines their outputs into an image-level prediction.

Both approaches use an ImageNet-pretrained EfficientNet-B0 backbone with
a four-class classification head.

## Dataset

The project uses **BACH 2018 -- Breast Cancer Histology Images**,
associated with the ICIAR 2018 Grand Challenge.

The report describes the dataset split used in the experiments as
follows:

  Category      Train + Validation     Test     Total
  ----------- -------------------- -------- ---------
  Normal                       100       10       110
  Benign                       100       10       110
  In Situ                      100       10       110
  Invasive                     100       10       110
  **Total**                **400**   **40**   **440**

The report notes that the original test collection contains 100 images,
while 40 labelled test images were available for the reported
evaluation.

### Expected directory layout

The notebooks expect the extracted dataset to have this layout:

``` text
BACH_raw/
└── main_folder/
    ├── train_folder/
    │   ├── <class_1>/
    │   ├── <class_2>/
    │   ├── <class_3>/
    │   └── <class_4>/
    └── testing_folder/
        ├── <class_1>/
        ├── <class_2>/
        ├── <class_3>/
        └── <class_4>/
```

Each class directory contains its corresponding images. The notebooks
enumerate class directories in sorted alphabetical order to create
numeric labels. Therefore:

-   Keep the class folder names identical in training/validation and
    test data.
-   Ensure that the sorted class order is consistent across both splits.
-   Verify that numeric label `0` corresponds to `Normal` before relying
    on the patch-level early-normal rule.
-   The notebooks recognise `.png`, `.jpg`, `.jpeg`, `.tif`, and `.tiff`
    image files.

The dataset is not included in this repository. Obtain it from its
authorised source and follow the dataset's access and licence
conditions. See [`data/README.md`](data/README.md) for local dataset
setup notes.

## Methods

### 1. Image-level classification

The image-level notebook treats each complete histology image as one
training sample.

**Preprocessing**

-   Optional Macenko stain normalization.
-   Resize images to **384 × 384**.
-   Normalize using ImageNet channel statistics:
    -   Mean: `[0.485, 0.456, 0.406]`
    -   Standard deviation: `[0.229, 0.224, 0.225]`
-   Training augmentation includes random horizontal/vertical flips,
    rotation, and color jitter.

**Model and training**

  Setting                                                    Value
  ------------------------- --------------------------------------
  Backbone                    EfficientNet-B0, ImageNet pretrained
  Input size                                             384 × 384
  Number of classes                                              4
  Dropout                                                      0.3
  Batch size                                                     8
  Maximum epochs                                                25
  Learning rate                                             `5e-5`
  Cross-validation                               Stratified 5-fold
  Random state                                                  42
  Early-stopping patience                                        8
  Optimizer                                                   Adam
  Loss                                               Cross-entropy

A separate model is trained for each fold. The best checkpoint for each
fold is saved, and the notebook combines the fold models by averaging
their softmax probability outputs at inference time.

**Evaluation**

The notebook evaluates the ensemble on the test images and reports
accuracy, a confusion matrix, and a classification report.

### 2. Patch-level classification

The patch-level notebook divides each histology image into smaller
regions and uses the selected patches for model training and prediction.

**Patch extraction**

  Setting                        Value
  -------------------- ---------------
  Patch size                 512 × 512
  Overlap                          0.5
  Stride                    256 pixels
  Batch size                        16
  Maximum epochs                    25
  Learning rate                 `3e-5`
  Number of classes                  4
  Early-normal ratio              0.12
  Optimizer                       Adam
  Loss                   Cross-entropy

**Informative-patch filtering**

Patches are filtered using simple image statistics:

-   Mean intensity.
-   Intensity variance.
-   Edge ratio calculated from Canny edges.

The notebook applies heuristic thresholds to select informative patches.
These thresholds are implementation choices and may need adjustment for
other datasets or preprocessing settings.

**Early Normal detection**

The notebook calculates the ratio of informative patches to all
extracted patches. If this ratio is below `0.12`, it assigns numeric
label `0` directly and skips patch-level inference for that image.

This logic assumes that class index `0` is `Normal`. Confirm the
alphabetical class-folder mapping in your dataset before using this
shortcut.

**Model and evidence aggregation**

The patch classifier uses ImageNet-pretrained EfficientNet-B0 with a
dropout layer (`0.3`) and a four-output linear classifier.

At image inference time, the notebook:

1.  Reads the image and optionally applies Macenko normalization.
2.  Extracts overlapping patches.
3.  Selects informative patches.
4.  Applies the early-normal rule when the informative-patch ratio is
    below the configured threshold.
5.  Runs the classifier on each selected patch.
6.  Computes `exp(logits)` for each patch and sums these evidence
    vectors.
7.  Predicts the class with the largest accumulated evidence.

This is evidence accumulation over patch logits as implemented in the
notebook; it is not the same as averaging softmax probabilities.

## Reported Results

The following values are transcribed from the project report. They are
reported experiment results, not a guarantee that a fresh run will
reproduce exactly the same values.

  Metric                       Image-level    Patch-level
  ---------------------- ----------------- --------------
  Validation accuracy      85.50% (±4.33%)         92.50%
  Test accuracy                     97.50%         95.00%
  Patch-level accuracy                 ---         93.58%
  Training time               110 min/fold        150 min
  Inference time               50 ms/image   2--3 s/image

The report describes a 40-image labelled test set. On a test set of this
size, a small number of changed predictions can noticeably affect the
accuracy; interpret the test results accordingly.

### Confusion matrices and training visualizations

The figures below are stored in [`results/figures/`](results/figures/).

#### Image-level confusion matrix

![Image-level confusion
matrix](results/figures/confusion_matrix_image.jpg)

#### Patch-level confusion matrix

![Patch-level confusion
matrix](results/figures/confusion_matrix_patch.jpg)

#### Patch-level training curves

![Patch-level training
curves](results/figures/training_curves_patch.jpg)

#### Prediction distribution example

![Prediction distribution](results/figures/prediction_distribution.jpg)

The prediction-distribution figure is presented as an example
visualization. Do not interpret an illustrative example as an aggregate
test-set statistic.

## Repository Structure

``` text
BACH-BREAST-CANCER-CLASSIFICATION/
│
├── configs/
│   ├── image_config.yaml
│   └── patch_config.yaml
│
├── data/
│   └── README.md
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATASET.md
│   ├── METHODOLOGY.md
│   └── REPRODUCIBILITY.md
│
├── results/
│   └── figures/
│       ├── confusion_matrix_image.jpg
│       ├── confusion_matrix_patch.jpg
│       ├── prediction_distribution.jpg
│       └── training_curves_patch.jpg
│
├── notebooks/
│   ├── BACH_image_level_classification.ipynb
│   └── BACH_patch_level_classification.ipynb
│
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── requirements.txt
```

`configs/` contains YAML configuration reference files. Check the
notebooks before assuming these YAML files are automatically loaded: the
current notebooks define their main configuration values in notebook
code.

## Environment and Installation

The notebooks were developed for a Google Colab-style workflow and use
Google Drive paths for the dataset and model checkpoints. A GPU runtime
is recommended for practical training.

### 1. Clone the repository

``` bash
git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
cd <YOUR-REPOSITORY>
```

Replace the placeholders with your GitHub username and repository name.

### 2. Create and activate a Python environment

For example, with `venv`:

``` bash
python -m venv .venv
```

Activate it:

``` bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

The notebooks use PyTorch, Torchvision, OpenCV, NumPy, Pillow,
scikit-learn, scikit-image, Matplotlib, pandas, tqdm, and
TensorBoard-related utilities. Check `requirements.txt` and the
installation cells in each notebook for the exact package versions and
any additional dependencies.

For GPU training, install a PyTorch build compatible with your CUDA
environment by following the official PyTorch installation instructions.

## How to Run

### Google Colab workflow

The notebooks currently contain Google Drive mounting and archive
extraction cells. To run them in Colab:

1.  Open the selected notebook in Google Colab.
2.  Connect a runtime; select a GPU runtime if available.
3.  Mount Google Drive when prompted.
4.  Place the dataset archive at the path expected by the notebook, or
    update the archive path in the setup cell.
5.  Check the extracted directory structure against the [expected
    layout](#expected-directory-layout).
6.  Run the notebook cells in order.
7.  Check the output paths for saved model checkpoints and evaluation
    figures.

The current notebook setup refers to an archive at:

``` text
/content/drive/MyDrive/BACH/archive.zip
```

The notebooks also use paths under `/content/BACH_raw/` after
extraction. If your Drive folder or archive name differs, update those
paths before running.

### Running locally

Local execution may require adapting the Google Drive mount and
`/content/...` paths in the setup cells. Set the dataset, checkpoint,
and output paths to locations available on your machine before running
the notebooks.

Open the notebooks with Jupyter Lab, Jupyter Notebook, or VS Code:

``` bash
jupyter lab
```

Run cells in order and verify that all required data and checkpoint
paths are set correctly.

## Configuration Notes

-   The principal hyperparameters are currently defined in Python
    `config` classes inside the notebooks.
-   The YAML files in `configs/` are provided as configuration
    references; the notebooks do not currently demonstrate automatic
    loading of these files.
-   The image-level notebook declares `weight_decay = 1e-4` in its
    configuration, but its Adam optimizer call does not pass
    `weight_decay`. Consequently, weight decay is not applied by that
    optimizer call as currently written.
-   The image-level training loop uses the configured maximum epoch
    count and early-stopping patience.
-   The patch-level early-normal shortcut relies on class index `0`
    being Normal. Confirm class ordering before training and inference.

## Reproducibility and Limitations

For a reproducible experiment, record:

-   Dataset source/version and the exact train/test split.
-   Class-folder names and their sorted numeric mapping.
-   Python, PyTorch, Torchvision, CUDA, and other dependency versions.
-   Random seeds and hardware/runtime details.
-   Hyperparameters and any changes made to notebook paths or code.
-   Checkpoint files used for evaluation.

Additional limitations to keep in mind:

-   The labelled test set described in the report is small (40 images).
-   Validation accuracy is reported at image level in the project
    experiments; patch-level training accuracy and image-level
    validation accuracy are different evaluation units and should not be
    compared as if they were the same metric.
-   Patch extraction iterates only over positions where a complete patch
    fits within the image; confirm edge coverage is appropriate for your
    images.
-   The class mapping is derived from sorted directory names. In
    particular, verify that `Normal` maps to index `0` for the
    early-normal logic.
-   Check that image color channel order is consistent across image
    reading, Macenko normalization, and model transforms.
-   Checkpoint paths and output directories are environment-specific and
    may need editing.
-   These experiments are not a substitute for clinical validation,
    expert pathology review, or regulatory approval.

## Documentation

More detailed project notes are available in:

-   [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) --- project
    architecture.
-   [`docs/DATASET.md`](docs/DATASET.md) --- dataset notes and
    organization.
-   [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) --- methodology
    details.
-   [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) ---
    reproducibility notes.
-   [`data/README.md`](data/README.md) --- dataset setup instructions.
-   [`CONTRIBUTING.md`](CONTRIBUTING.md) --- contribution guidelines.

## References

1.  Araújo, T., et al. (2017). *Classification of breast cancer
    histology images using Convolutional Neural Networks*. PLOS ONE,
    12(6), e0177544.
2.  ICIAR 2018 Grand Challenge on Breast Cancer Histology Images. 15th
    International Conference on Image Analysis and Recognition.
3.  Macenko, M., et al. (2009). *A method for normalizing histology
    slides for quantitative analysis*. IEEE International Symposium on
    Biomedical Imaging, 1107--1110.
4.  Ilse, M., Tomczak, J., & Welling, M. (2018). *Attention-based Deep
    Multiple Instance Learning*. ICML.
5.  Sensoy, M., Kaplan, L., & Kandemir, M. (2018). *Evidential Deep
    Learning to Quantify Classification Uncertainty*. NeurIPS.
6.  Selvaraju, R. R., et al. (2017). *Grad-CAM: Visual Explanations from
    Deep Networks via Gradient-based Localization*. ICCV.

------------------------------------------------------------------------

If you use or adapt this repository, please cite the original BACH/ICIAR
dataset and the relevant methods papers, and respect the dataset's terms
of use.
