# Brain MRI Tumor Segmentation — U-Net

Pixel-wise segmentation of brain tumors from MRI scans using a U-Net trained from scratch.

## Dataset

[LGG MRI Segmentation](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation) — 110 patients, TIFF format MRI images with binary tumor masks.

## Model

Standard U-Net with a symmetric encoder-decoder:

- **Encoder:** 4 downsampling blocks (Conv2D × 2 + BatchNorm + MaxPooling)
- **Bottleneck:** Conv block with Dropout (0.5)
- **Decoder:** 4 upsampling blocks with skip connections from encoder
- **Output:** 1 × 1 Conv with sigmoid activation

## Training

| Parameter | Value |
|---|---|
| Input size | 256 × 256 × 3 |
| Batch size | 4 |
| Epochs | 30 (early stopping) |
| Optimizer | Adam (lr = 1e-4) |
| Loss | BCE + Dice |

**Data augmentation:** random flip, rotation (±18°), zoom (10%), brightness and contrast jitter applied to image and mask simultaneously.

## Setup

```bash
pip install -r requirements.txt
```

Add the dataset as a Kaggle input before running:

1. Open the notebook on Kaggle
2. Click **+ Add Input** → search **lgg-mri-segmentation** → Add
3. Enable GPU: **Session options → Accelerator → GPU T4 x2**

## Results

Training and validation metrics are logged per epoch. Predictions are visualised side-by-side with ground truth masks in the notebook.
