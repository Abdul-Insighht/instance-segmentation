<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Instance%20Segmentation%20with%20Mask%20R-CNN&fontSize=32&fontColor=ffffff&animation=twinkling&fontAlignY=35"/>
</div>

# Project 4.2 — Instance Segmentation with Mask R-CNN

> Research-quality instance segmentation system built on **Mask R-CNN** (ResNet-50 + FPN), fine-tuned on a COCO subset across 8 categories, achieving **AP50 = 52.3%** and **mAP = 25.2%**.

## Project Status: COMPLETE & READY FOR DEPLOYMENT

![GitHub stars](https://img.shields.io/github/stars/Abdul-Insighht/instance-segmentation?style=social)
![GitHub forks](https://img.shields.io/github/forks/Abdul-Insighht/instance-segmentation?style=social)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange)
![Platform](https://img.shields.io/badge/Platform-macOS%20M1-lightgrey)
![AP50](https://img.shields.io/badge/AP50-52.3%25-brightgreen)
![mAP](https://img.shields.io/badge/mAP-25.2%25-green)

A research-quality instance segmentation system built on **Mask R-CNN**
(ResNet-50 + FPN), fine-tuned on a COCO subset across 8 categories.
Each detected object is segmented at the pixel level and rendered with
a unique color — in real time via webcam and on video files.

---

## Demo

### Video Inference
<p align="center">
  <img src="demo_video.gif" alt="Video Demo" width="800">
</p>


---

## Results

| Metric        | Score   |
|---------------|---------|
| AP50          | 52.3%   |
| AP75          | 22.0%   |
| mAP@[.5:.95]  | 25.2%   |
| AR@100        | 83.1%   |

### Per-Category AP50

| Category | AP50  |
|----------|-------|
| bicycle  | 82.1% |
| cat      | 71.1% |
| laptop   | 59.3% |
| dog      | 57.0% |
| person   | 55.1% |
| car      | 40.5% |
| chair    | 35.6% |
| bottle   | 29.8% |

---

## Architecture
```
Input Image
    │
    ▼
ResNet-50 + FPN Backbone   ← pretrained ImageNet weights
    │
    ▼
Region Proposal Network (RPN)
    │
    ▼
RoI Align
    │
    ├──► Box Head (FastRCNNPredictor)  → class + bounding box
    │
    └──► Mask Head (MaskRCNNPredictor) → 28×28 binary mask per instance
```

**Training strategy:**
- Phase A (epochs 1–5): frozen backbone, heads only
- Phase B (epochs 6–15): full fine-tune with reduced LR
- Dataset: COCO 2017 subset — 2000 train / 500 val images, 8 categories
- Hardware: Multi-platform (CUDA GPU / Apple MPS / CPU training)

---

## Setup
```bash
git clone https://github.com/tajwarchy/instance-segmentation.git
cd instance-segmentation

python3.10 -m venv instance-seg
source instance-seg/bin/activate
pip install -r requirements.txt
```

---

## Dataset Preparation
```bash
# Download COCO annotations + val images
bash data/download_data.sh

# Build filtered subset (2000 train / 500 val, 8 categories)
python data/prepare_coco.py

# Verify dataset visually
python data/verify_dataset.py
```

---

## Training
```bash
# Full training run
python training/train.py

# Resume from checkpoint
python training/train.py --resume results/model_checkpoints/epoch_06.pth
```

---

## Evaluation & Metrics
```bash
# Plot training curves and AP metrics
python results/metrics/plot_metrics.py

# Box AP vs Mask AP comparison
python results/metrics/compare_box_vs_mask.py
```

---

## Inference

### Single image or folder
```bash
python inference/predict.py --input path/to/image.jpg
python inference/predict.py --input path/to/folder/ --threshold 0.6
```

### Video file
```bash
python inference/video_inference.py --input path/to/video.mp4
python inference/video_inference.py --input path/to/video.mp4 --skip 2
```

### Real-time webcam
```bash
python inference/webcam_segmenter.py
```

**Webcam controls:**

| Key | Action |
|-----|--------|
| `Q` | Quit |
| `S` | Screenshot |
| `T` | Toggle mask / box-only mode |
| `R` | Toggle report overlay |
| `+` / `-` | Raise / lower score threshold |

---

## Project Structure
```
instance-segmentation/
├── data/
│   ├── coco_dataset.py       # Dataset class + transforms
│   ├── prepare_coco.py       # Filter + download COCO subset
│   └── download_data.sh      # Download annotations + val images
├── models/
│   ├── mask_rcnn.py          # Model builder + checkpoint utils
│   ├── backbone_selection.py # ResNet-50 + FPN backbone
│   └── heads.py              # Box + mask head replacements
├── training/
│   ├── train.py              # Two-phase training loop
│   ├── evaluate.py           # Validation inference
│   ├── metrics.py            # Custom AP/AR implementation
│   └── visualization.py      # Instance rendering utilities
├── inference/
│   ├── predict.py            # Image / folder inference
│   ├── webcam_segmenter.py   # Real-time webcam pipeline
│   ├── video_inference.py    # Video file inference
│   └── postprocess.py        # NMS + mask postprocessing
├── configs/
│   └── mask_rcnn_config.yaml
├── results/
│   ├── metrics/              # AP curves, training report, JSON
│   └── visualizations/       # Prediction grids, GIF demos
└── weights/
    └── mask_rcnn_best.pth    # Best checkpoint (AP50=52.3%)
```

---

## Free Resources

- [Mask R-CNN Paper](https://arxiv.org/abs/1703.06870)
- [torchvision Mask R-CNN](https://pytorch.org/vision/stable/models/mask_rcnn.html)
- [COCO Dataset](https://cocodataset.org/)

---

## Quick Links

[⭐ Star this repo](https://github.com/Abdul-Insighht/instance-segmentation)  &nbsp;|&nbsp;  [🐛 Report Bug](https://github.com/Abdul-Insighht/instance-segmentation/issues)  &nbsp;|&nbsp;  [✨ Request Feature](https://github.com/Abdul-Insighht/instance-segmentation/issues)

---

## Author

<table>
<tr>
<td>

**Hafiz Abdul Rehman**  
[Abdul-Insighht](https://github.com/Abdul-Insighht) · he/him  
**Data Science Specialist | AI Agent & Agentic AI Developer**

[![GitHub](https://img.shields.io/badge/GitHub-Abdul--Insighht-181717?style=flat-square&logo=github)](https://github.com/Abdul-Insighht)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

</td>
</tr>
</table>

---

## License

This project is licensed under the **MIT License**.

---

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>
</div>

<div align="center">
  <sub>Made with ❤️ using Python & AI Technologies &nbsp;|&nbsp; From <a href="https://github.com/Abdul-Insighht">Abdul-Insighht</a> — Passionate about AI, ML, and solving real-world problems</sub>
</div>