# FloodSeg: Flood-Aerial Semantic Segmentation

A semantic-segmentation project developed by Team SAGARAS for Dolanan Data Nexus 2026. The work converts post-flood aerial imagery into pixel-level impact maps while treating label quality as a first-class modelling problem.

## Project highlights

- Audited image-mask alignment, EXIF orientation, class presence, and visual label consistency before training.
- Demonstrated overlap between the competition imagery and FloodNet references, then used cleaner manual masks for reliable evaluation.
- Addressed severe pixel-level class imbalance through class-aware loss design, crop strategy, and augmentation.
- Compared U-Net ResNet34 and SegFormer MiT-B4 for ten-class segmentation.
- Achieved **0.7159 test mIoU**, **0.8292 mean Dice**, and **0.9142 pixel accuracy** with SegFormer on 447 FloodNet test images.

## Repository contents

- `floodseg_semantic_segmentation.ipynb` - reproducible notebook for audit, EDA, preprocessing, modelling, evaluation, and recommendations.
- `FloodSeg_Technical_Report.pdf` - final technical report.
- `requirements.txt` - core Python dependencies.

Notebook outputs have been removed from the GitHub copy to keep the repository lightweight and reviewable. The report retains the principal figures and findings.

## Model assets and data

Large datasets and trained checkpoints are not committed to this repository. The competition report documents the data lineage and full experimental setup. Public model assets referenced by the submission are available at:

https://drive.google.com/drive/folders/1OdsA33Wjs-pMSb2RsDwdJ2AMOuyAScbr

## Methods and tools

Python, PyTorch, SegFormer, U-Net, segmentation-models-pytorch, Albumentations, OpenCV, Pillow, NumPy, pandas, and Matplotlib.

## Authors

Team SAGARAS - Institut Teknologi Sepuluh Nopember.

