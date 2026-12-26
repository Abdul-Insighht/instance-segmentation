# Multi-Class Instance Segmentation (Mask R-CNN ResNet-50 FPN)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Mask%20R--CNN-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)


Modular **PyTorch / Torchvision** instance segmentation pipeline built on **Mask R-CNN (`maskrcnn_resnet50_fpn`)**, trained and evaluated in COCO format across **8 object categories (+ background)** at `512x512` resolution with **Albumentations** augmentations and `pycocotools` evaluation.

## Key Features
- **Mask R-CNN ResNet-50 FPN Backbone**: Pretrained Feature Pyramid Network with joint bounding-box regression, classification, and pixel-level mask heads.
- **COCO-Format Pipeline**: Clean dataset loader, Albumentations geometric/photometric augmentations, modular training/inference scripts, and YAML-driven configuration.

![Demo](./demo_video.gif)

## System Pipeline
```mermaid
flowchart LR
  A["COCO Images & Annotations"] --> B["Albumentations Augmentation (512x512)"]
  B --> C["Mask R-CNN ResNet-50 FPN"]
  C --> D["Bounding Boxes + Pixel Masks"]
  D --> E["COCO mAP Evaluation & Video Inference"]
```

## Project Structure
```
instance-segmentation/
├── configs/mask_rcnn_config.yaml   # Model, categories, and training hyperparameters
├── data/coco_dataset.py            # COCO dataset loader & Albumentations transforms
├── models/                         # Model wrapper & checkpoints
├── training/                       # Training loop
├── inference/                      # Image/video inference scripts
├── results/                        # Saved evaluation outputs
├── demo_video.gif                  # Visual segmentation demo
└── requirements.txt
```

## Tech Stack
Python · PyTorch · Torchvision · Albumentations · `pycocotools` · OpenCV · Scikit-image · PyYAML

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/instance-segmentation.git
cd instance-segmentation
pip install -r requirements.txt
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
