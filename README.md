# Lateral Lumbar X-ray Segmentation (YOLOv8-seg)

Instance segmentation of vertebrae and surgical implants on lateral lumbar spine X-rays using YOLOv8-seg.

This was developed in parallel with a U-Net model ([Lumbar-XRay-Vertebra-Segmentation-UNet](https://github.com/boeun02/Lumbar-XRay-Vertebra-Segmentation-UNet)) as an alternative approach. Based on a qualitative comparison of the predicted masks, the U-Net approach was selected and deployed.

Developed during a part-time AI developer role at a medical AI startup (Oct 2023 – Feb 2024).

> **Note:** Training images are not included because they are patient X-rays. Only code and setup notes are published.

---

## Overview

| | |
|---|---|
| **Task** | Instance segmentation (19 classes) |
| **Classes** | Vertebrae T5–L5, S1 · latLSpine, latSacrum, Spine · surgical implants: Screw, Cage |
| **Annotations** | labelme polygons, converted to YOLO format with `labelme2yolo` |
| **Model** | YOLOv8m-seg (Ultralytics), fine-tuned from pretrained weights |
| **Environment** | Google Colab (GPU) |

Unlike the U-Net model, this label set includes surgical implants (screws and cages), so postoperative X-rays could be segmented as well.

## Workflow

```
labelme annotations (.json)
        ↓  labelme2yolo
YOLO-format labels + dataset.yaml
        ↓  ultralytics train
yolov8m-seg-custom.pt
        ↓  predict.py
segmented images with class labels and confidence
```

### Training

```bash
pip install labelme2yolo ultralytics
labelme2yolo --json_dir dataset/train
labelme2yolo --json_dir dataset/test

yolo task=segment mode=train epochs=100 data=dataset.yaml model=yolov8m-seg.pt imgsz=416 batch=4
```

`imgsz=416` and `batch=4` were chosen because larger settings exceeded available RAM on Colab.

### Inference

```bash
python predict.py
```

`predict.py` runs the trained model on an image with a confidence threshold of 0.5 and saves the segmented output.

## Files

| File | Description |
|---|---|
| `dataset.yaml` | Dataset paths and the 19 class names |
| `predict.py` | Inference script |
| `docs/setup_notes.md` | Setup notes (Korean, original wording kept): Colab setup, label conversion, training commands |

## Limitations

- The comparison with U-Net was qualitative (visual inspection of predicted masks). Quantitative metrics such as mask mAP or per-class Dice were not recorded.
- Training resolution (416 px) was constrained by memory, which limits boundary precision on high-resolution X-rays.
- Paths in `dataset.yaml` are hard-coded for Google Drive.

## Stack

Python · Ultralytics YOLOv8 · PyTorch · labelme · labelme2yolo · Google Colab


Reference video: https://www.youtube.com/watch?v=DMRlOWfRBKU
