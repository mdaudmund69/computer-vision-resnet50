# Multi-Class Image Classification with ResNet50

An experimental TensorFlow/Keras notebook using an ImageNet-pretrained ResNet50 backbone for an 11-class image classification task.

[View the notebook](CV_ResNet50.ipynb)

## Approach

- Resize input images to 224 × 224 pixels.
- Apply image augmentation with rotation, shifts, shear, zoom, and horizontal flips.
- Combine ResNet50 with global average pooling, batch normalization, dropout, and dense layers.
- Configure Adam optimization, early stopping, learning-rate reduction, and model checkpointing.
- Generate test predictions and export image identifiers and predicted labels to CSV.

## Current status

This is an incomplete experiment notebook, not a reproducible validated benchmark. The checked-in source references `val_generator` without defining it. Saved training outputs warn that `val_loss` is missing, so validation-dependent callbacks cannot be assessed from those outputs. There is no verified 92% validation accuracy in this public notebook.

The code marks the last 30 backbone layers trainable but does not first freeze the remaining layers. It therefore does not demonstrate that only those last layers were fine-tuned.

## Data and environment

The notebook expects training and test folders in Google Drive at `TRAIN_DIR` and `TEST_DIR`. Training data should contain one subdirectory per class; the code assumes 11 classes. The dataset and its class definitions are not provided, so users must supply suitable data and confirm their rights to use it.

Dependencies include TensorFlow/Keras, NumPy, pandas, Matplotlib, and Pillow, plus Google Colab Drive integration. The original runtime versions are not pinned.

## Reproduction checklist

Before attempting an end-to-end run:

1. Configure the dataset paths and document the dataset source and class mapping.
2. Create an independent validation split and define `val_generator`.
3. Explicitly configure which ResNet50 layers are frozen and trainable.
4. Review input preprocessing against the selected pretrained model.
5. Confirm callback metrics exist and use model-save paths compatible with the chosen Keras version.
6. Train, evaluate on held-out labels, and record the environment and split seed.

The saved outputs are retained as experiment history. They should not be presented as independent validation or test results. No model training was performed for this documentation update.
