# Computer Vision — ITAI 1378

This folder contains my completed Computer Vision labs and projects from Fall 2026.

## Course Overview

This course explores fundamental and modern computer vision techniques through hands-on implementation and practical experiments.

The coursework progresses from traditional neural networks and convolutional neural networks to object detection, image segmentation, Vision Transformers, and vision-language models.

## Course Topics

- Image processing and preprocessing
- Convolutional Neural Networks (CNNs)
- Image classification
- Object detection
- Image segmentation
- Model evaluation and visualization

## Completed Labs

| Lab | Topic | Key Skills |
|---|---|---|
| Lab 04 | Traditional Neural Networks | Image classification, data loading, model training |
| Lab 05 | Convolutional Neural Networks | Spatial feature extraction, data augmentation, performance evaluation |
| Lab 06 | Object Detection and Segmentation | YOLO11, confidence thresholds, SAM 2, open-vocabulary detection |
| Lab 08 | Vision Transformers and VLMs | Image patches, visual question answering, hallucination analysis, deployment auditing |

## Projects

### Image Classification

Classification of Chihuahua and Muffin images using traditional neural networks and convolutional neural networks.

[View Project](./Image-Classification/)

### Object Detection and Segmentation

Exploration of object localization, instance segmentation, prompt-based segmentation, and open-vocabulary object detection.

[View Project](./Object-Detection-and-Segmentation/)

### Vision-Language Models

Evaluation of a lightweight vision-language model for image understanding, chart reading, accessibility alt text, and model reliability.

[View Project](./Vision-Language-Models/)

## Featured Project

### Automated Neuronal ROI Segmentation in MICrONS Two-Photon Imaging

This project applies a lightweight U-Net to binary neuronal region-of-interest (ROI) segmentation using publicly available MICrONS two-photon functional imaging data.

The workflow includes data exploration, image preprocessing, reference mask preparation, model training, spatial validation, and quantitative performance evaluation.

The project demonstrates a working proof of concept while examining challenges related to limited training data, foreground overprediction, and inaccurate ROI boundaries.

The original performance targets were not achieved, highlighting the importance of baseline comparisons, visual inspection, and honest evaluation.

**Project Repository:** [https://github.com/NaZhou2024/MICrONS_roi_segmentation]

The complete implementation, results, trained models, presentation, and demo resources are maintained in the dedicated project repository.

## Technologies Used

- Python
- PyTorch and Torchvision
- Ultralytics YOLO
- Segment Anything Model 2 (SAM 2)
- Hugging Face Transformers
- NumPy and Matplotlib
- Google Colab and Jupyter Notebook

## Learning Outcomes

Through these projects, I developed practical experience in:

- Preparing image data for deep learning models
- Training and evaluating image classifiers
- Applying pretrained detection and segmentation models
- Understanding transformer-based vision architectures
- Evaluating multimodal AI performance and reliability
- Identifying model limitations through quantitative and qualitative analysis
- Applying computer vision techniques to scientific imaging

## How to Run

Open the corresponding Jupyter notebooks in Google Colab and follow the setup instructions provided in each notebook.

Saved notebook outputs and selected result visualizations are included for review.
