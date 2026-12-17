# Dataset location

Do not commit the image dataset to this repository. Obtain it from an authorized source and arrange it as:

```text
BACH_raw/main_folder/
├── train_folder/<class_name>/*
└── testing_folder/<class_name>/*
```

The supplied notebooks expect the archive at `/content/drive/MyDrive/BACH/archive.zip` in Google Colab and extract it to `/content/BACH_raw`.

Expected class directory names in the project notes: `Normal`, `Benign`, `InSitu`, `Invasive`. The notebooks assign integer labels by sorting directory names alphabetically. Confirm the actual directory names and label mapping before training; patch-level early-Normal logic assumes index `0` means Normal.
