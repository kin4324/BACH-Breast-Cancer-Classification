# Project architecture

The two workflows share image preprocessing concepts and the EfficientNet-B0 backbone, but they are independent experiments with different input units and inference aggregation.

```mermaid
flowchart TD
    A[Authorized BACH image dataset] --> B[Train / validation and held-out test folders]
    B --> C[RGB loading and optional Macenko normalization]
    C --> D{Experiment}
    D --> E[Patch-level pipeline]
    D --> F[Image-level pipeline]
    E --> E1[512x512 overlapping tiling]
    E1 --> E2[Informative patch filtering]
    E2 --> E3[EfficientNet-B0 training]
    E3 --> E4[Aggregate exp logits across patches]
    F --> F1[Resize whole image to 384x384]
    F1 --> F2[Stratified 5-fold training]
    F2 --> F3[Five EfficientNet-B0 checkpoints]
    F3 --> F4[Average softmax probabilities]
    E4 --> G[Four-class prediction and evaluation]
    F4 --> G
    G --> H[Metrics, confusion matrix, documented results]
```

The diagram summarizes the notebook workflows. It does not imply that patch-level and image-level predictions are combined with one another.
