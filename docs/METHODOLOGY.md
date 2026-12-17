# Methodology

This document describes the two pipelines as implemented in the supplied notebooks. It is not a claim that the methods are clinically validated.

## Shared components

Both notebooks use an ImageNet-pretrained EfficientNet-B0 and replace the classification head with Dropout (`p=0.3`) followed by a Linear layer with four outputs. Both include an optional Macenko-style stain-normalization function based on optical density (OD), PCA, concentration normalization, and RGB reconstruction. Both use cross-entropy loss and Adam.

## Pipeline A: patch-level

### Tiling and filtering

- Patch size: 512 × 512.
- Overlap: 0.5, giving a stride of 256 pixels.
- A patch is retained when all three heuristic conditions hold: mean intensity < 0.9, intensity variance > 0.005, and Canny edge ratio > 0.02.
- The tiling loop emits only complete patches; edge regions smaller than a full patch may be omitted.

### Early-Normal heuristic

The notebook calculates the ratio of informative patches to all patches. If the ratio is below 0.12, it treats the source image as Normal by returning class index 0 and does not use its patches in the normal patch-training path. This hard-coded class-index assumption must be checked against the alphabetically sorted class folders.

### Training and image inference

The notebook uses batch size 16, up to 25 epochs, learning rate `3e-5`, and two DataLoader workers. The best checkpoint is selected using validation image-level accuracy, although training accuracy is measured over patches. For image inference, it sums `exp(logits)` over informative patches and selects the class with the largest accumulated value.

## Pipeline B: image-level

### Input and augmentation

Whole images are resized to 384 × 384. Training augmentation includes horizontal/vertical flips, rotation up to 20 degrees, and color jitter. Images are converted to tensors and normalized using ImageNet mean/std.

### Cross-validation and training

The notebook uses `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`. Each fold trains a new EfficientNet-B0 with batch size 8, up to 25 epochs, learning rate `5e-5`, and early-stopping patience 8. The best validation-accuracy checkpoint is saved for each fold.

### Ensemble inference

For each test image, each fold model produces softmax probabilities. The notebook averages these probability vectors and selects the class with the largest mean probability.

## Implementation caveats to review

1. The image-level config declares `weight_decay=1e-4`, but the optimizer call does not pass that argument.
2. In the image-level ensemble inference function, a PIL image is converted to a NumPy array and then passed to `cv2.COLOR_BGR2RGB`. Since PIL conversion defaults to RGB, this may reverse channels unexpectedly. Verify and correct the color handling before relying on results.
3. Class labels are independently derived from sorted folder names. Use a single explicit class-to-index mapping when refactoring.
4. The patch-level training accuracy (patch unit) and validation accuracy (image unit) measure different quantities.
5. The Macenko function is implemented in the notebook; its behavior should be independently validated against a trusted reference implementation if used for a formal study.
6. Patch generation is performed while building the Dataset and stores patch arrays in memory, which may be memory-intensive.

## Interpretation

The patch-level and image-level pipelines differ in input granularity and prediction aggregation. Their metrics should be compared only when evaluated on the same held-out images, with the same class mapping and a clearly documented evaluation protocol.
