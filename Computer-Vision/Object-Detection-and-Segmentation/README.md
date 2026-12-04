# Object Detection and Image Segmentation

## Problem Statement

Image classification identifies what is present in an image but does not provide precise object locations or boundaries.

Object detection and image segmentation extend computer vision capabilities by identifying object locations and pixel-level regions.

This project explores several modern computer vision models and evaluates their capabilities and limitations.

## Approach

### YOLO11 Object Detection

Applied pretrained YOLO11 models to identify objects and generate bounding boxes, class labels, and confidence scores.

### Confidence Threshold Experiment

Compared detection outputs at different confidence thresholds to examine how threshold selection affects the number and quality of detected objects.

### Instance Segmentation

Compared bounding-box detection with pixel-level instance segmentation to understand the differences between object localization and boundary identification.

### Segment Anything Model 2 (SAM 2)

Used bounding-box prompts to guide object segmentation and generate detailed object masks.

### YOLO11 Model Comparison

Compared nano and large YOLO11 variants on the same input image.

### YOLO-World

Explored open-vocabulary object detection using text-defined object categories.

## Data Sources

The experiments use sample images, additional selected images, and pretrained models.

Example image sources:

- https://ultralytics.com/images/bus.jpg
- https://ultralytics.com/images/zidane.jpg

Pretrained models are loaded through the corresponding libraries. No large training dataset is included in this repository.

## Results

| Experiment | Observed Outcome |
|---|---|
| YOLO11 Detection | Generated object bounding boxes and confidence scores |
| Confidence Thresholds | Demonstrated changes in detection outputs as thresholds varied |
| Instance Segmentation | Produced pixel-level object masks |
| YOLO and SAM 2 | Demonstrated prompt-guided object segmentation |
| YOLO11 Nano vs. Large | Compared detection confidence and model behavior |
| YOLO-World | Detected text-defined categories but missed several requested objects |

In the YOLO-World experiment, the model detected a clock with 90% confidence and also identified books, a pen, and pencils.

However, several requested objects were missed, and some smaller objects received relatively low confidence scores. One book bounding box also extended beyond the actual object.

Selected visual results are available in the [results folder](./results/).

## Key Findings

- Object detection provides approximate object locations through bounding boxes.
- Segmentation provides more detailed spatial information through pixel-level masks.
- Confidence threshold selection affects detection sensitivity.
- Prompt-based segmentation offers flexibility for object-specific tasks.
- Open-vocabulary detection can identify text-defined categories but remains sensitive to object size and visual complexity.
- Model confidence does not necessarily establish prediction correctness.

These experiments provide qualitative comparisons rather than a comprehensive benchmark using an independently annotated test dataset.

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLO11
- YOLO-World
- Segment Anything Model 2 (SAM 2)
- Matplotlib
- Google Colab

## How to Run

1. Open the notebook in Google Colab.
2. Enable a GPU runtime if available.
3. Run the installation and model-loading cells.
4. Execute the detection and segmentation experiments.
5. Review the generated bounding boxes, masks, and model comparisons.

An internet connection is required to download pretrained models and external sample images.

## Notebook

[Lab 06 — Detection and Segmentation](./Lab06_Detection_and_Segmentation.ipynb)

## Acknowledgments

This project uses course-provided laboratory materials and pretrained models from Ultralytics and the Segment Anything project.

- Ultralytics: https://github.com/ultralytics/ultralytics
- SAM 2: https://github.com/facebookresearch/sam2
