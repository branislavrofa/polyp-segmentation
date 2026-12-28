# Polyp segmentation in colonoscopy images

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/branislavrofa/polyp-segmentation/blob/main/polyp_segmentation_kvasir.ipynb) &nbsp; [View the notebook with saved results](./polyp_segmentation_kvasir.ipynb)

For my bachelor's thesis at the University of Novi Sad, I compared **U-Net** and **DeepLabV3+** on the task of outlining colorectal polyps. I trained both networks on Kvasir-SEG and tested them on CVC-ClinicDB to see how well they generalized to images from a different source.

![CVC-ClinicDB image, reference mask, U-Net prediction and DeepLabV3+ prediction](./segmentation_example.png)

*One example from the CVC-ClinicDB test split. White pixels mark the polyp. Both predictions use the same 0.5 probability threshold.*

## Results

Each score is the mean of the per-image scores. The external evaluation covers all 612 CVC-ClinicDB images, with no additional training.

| Dataset | Images | Model | Mean Dice | Mean IoU |
|---|---:|---|---:|---:|
| Kvasir-SEG test | 100 | U-Net | 0.8841 | 0.8117 |
| Kvasir-SEG test | 100 | DeepLabV3+ | **0.8892** | **0.8169** |
| CVC-ClinicDB | 612 | U-Net | **0.8015** | **0.7191** |
| CVC-ClinicDB | 612 | DeepLabV3+ | 0.8003 | 0.7089 |

The two models differed by just 0.0051 in mean Dice on the Kvasir-SEG test set. Moving to the external dataset had a larger effect. Mean Dice fell by 0.0826 for U-Net and 0.0889 for DeepLabV3+.

These figures come from a [saved Colab rerun](https://github.com/branislavrofa/polyp-segmentation/blob/2b8b665b1b4fda1581e6265c923d1d103a246b85/polyp_segmentation_kvasir.ipynb) after the thesis experiments. They differ slightly from the values in the thesis. The notebook also examines polyp size, segmentation errors, mask binarization and prediction thresholds.

## Experimental setup

- **Data** — [Kvasir-SEG](https://datasets.simula.no/kvasir-seg/) with 800 training, 100 validation and 100 test images. [CVC-ClinicDB](https://huggingface.co/datasets/Aeoo/CVC-ClinicDB) was used only for external evaluation.
- **Models** — U-Net and DeepLabV3+ in PyTorch, each with a trainable ResNet-34 encoder initialized from ImageNet weights.
- **Preprocessing** — 256 × 256 inputs, ImageNet normalization and binary reference masks. Training included flips, rotations in 90° increments and color jitter.
- **Training** — Adam, learning rate 0.0001, batch size 16, 20 epochs. I selected each checkpoint by the lowest combined validation loss (binary cross-entropy plus Dice loss).

## Explore or reproduce

Open the [notebook](./polyp_segmentation_kvasir.ipynb) to inspect the saved figures and results without running any cells.

To repeat the experiments, open a copy in Colab, choose a GPU runtime and run sections 1–5 in order. If the Kvasir-SEG download fails, upload the original archive to `/content/kvasir-seg.zip` and retry the data-loading cell. Section 6 examines errors, section 7 trains additional configurations and section 8 exports CSV tables.

The repository contains no trained checkpoints. A fresh runtime needs to train the models to generate new predictions.

## Limitations

The split is image-level, so patient overlap cannot be ruled out. Each configuration was trained once. The small differences between architectures do not establish a reliable winner. This is a research project for educational use.

**Branislav Rofa** · Faculty of Technical Sciences, University of Novi Sad
