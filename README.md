# Polyp Segmentation in Colonoscopy Images

Bachelor’s thesis project comparing **U-Net** and **DeepLabV3+**, both with an ImageNet-pretrained ResNet-34 encoder.

## Data
- [Kvasir-SEG](https://datasets.simula.no/kvasir-seg/): 800 training, 100 validation and 100 test images
- CVC-ClinicDB: 612 images, used only for external evaluation

## Setup
256×256 input, BCE + Dice loss, Adam (lr 1e-4), batch size 16, 20 epochs, flips, 90° rotations and color jitter (p = 0.5). The checkpoint with the lowest validation loss is evaluated.

## Results

| Test set | Model | Dice | IoU |
|---|---|---|---|
| Kvasir-SEG (100) | U-Net | 0.884 | 0.812 |
| Kvasir-SEG (100) | DeepLabV3+ | 0.889 | 0.817 |
| CVC-ClinicDB (612) | U-Net | 0.802 | 0.719 |
| CVC-ClinicDB (612) | DeepLabV3+ | 0.800 | 0.709 |

These numbers come from a rerun of the cleaned notebook and differ slightly from those in the thesis.

## Limitations
- Kvasir-SEG has no patient IDs, so images from one patient may appear in both training and test sets.
- A single run per configuration; small differences between models are not conclusive.

## How to run
Open `polyp_segmentation_kvasir.ipynb` in Google Colab, select a GPU runtime and run all cells.
