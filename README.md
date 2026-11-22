# Human Fall Detection System

An AI-based fall detection project exploring two deep learning approaches: a custom CNN using PyTorch and YOLOv8n object detection.

## Technologies
- Python
- PyTorch
- YOLOv8n
- Ultralytics
- Roboflow

## Implementations

### 1. Custom CNN (PyTorch)
- Built a CNN with separate classification and bounding-box regression heads.
- Implemented custom dataset loading and IoU-based bounding-box loss.
- Trained and evaluated the model on the fall detection dataset.

### 2. YOLOv8n
- Fine-tuned pretrained YOLOv8n using the Roboflow dataset.
- Performed object detection and model validation.
- Exported the trained model to ONNX format.

## Dataset

[UR Fall Detection Dataset – Roboflow](https://universe.roboflow.com/ufddfdd/ur-fall-detection-dataset)

## Project Structure

```text
Fall-Detection-System/
├── fall_detection_custom_yolo.py
├── fall_detection_yolov8n.py
└── README.md
