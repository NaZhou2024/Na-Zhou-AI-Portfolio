# Image Classification — Chihuahua vs. Muffin

## Problem Statement

Image classification can be challenging when different object categories share similar visual features.

This project explores binary image classification using Chihuahua and Muffin images, which may have similar colors, textures, and visual patterns.

## Approach

Two neural network approaches were implemented and evaluated.

### Lab 04 — Traditional Neural Network

- Loaded and preprocessed image data using Torchvision.
- Converted images into tensors.
- Built a traditional neural network classifier.
- Trained the model using supervised learning.
- Evaluated classification performance on validation images.

### Lab 05 — Convolutional Neural Network

- Implemented a CNN to learn spatial image features.
- Applied image transformations and training data augmentation.
- Used cross-entropy loss and the Adam optimizer.
- Monitored training and validation loss and accuracy.
- Visualized classification predictions.

## Dataset

Both experiments use the Chihuahua vs. Muffin workshop dataset.

- Training images: 120
- Validation images: 30
- Classes: Chihuahua and Muffin

Dataset and original workshop:

https://github.com/patitimoner/workshop-chihuahua-vs-muffin

The dataset is obtained from the original repository rather than duplicated in this portfolio.

## Results

| Model | Final Validation Accuracy |
|---|---:|
| Traditional Neural Network | 90.00% |
| Convolutional Neural Network | 80.00% |

The traditional neural network achieved a maximum observed validation accuracy of 93.33% during its 10-epoch training run.

The CNN achieved a final validation accuracy of 80.00%.

Training curves and sample predictions are available in the notebooks and the [results folder](./results/).

## Key Findings

- Both neural network approaches successfully learned to classify images.
- CNNs provide a mechanism for learning spatial features directly from image data.
- A more complex architecture does not necessarily guarantee better performance.
- Dataset size, preprocessing, augmentation, and training configuration can influence model performance.
- The small validation dataset limits conclusions about generalization.

These results represent the recorded experimental runs rather than a controlled benchmark establishing that one architecture is universally superior.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Google Colab

## How to Run

1. Open either notebook in Google Colab.
2. Run the setup cells to obtain the original workshop dataset.
3. Adjust dataset paths if necessary.
4. Execute the data preparation, model training, and evaluation cells in order.
5. Review the training metrics and classification predictions.

A GPU runtime is optional but may accelerate training.

## Notebooks

- [Lab 04 — Traditional Neural Network](./Lab04_NN_Chihuahua_Muffin.ipynb)
- [Lab 05 — Convolutional Neural Network](./Lab05_CNN_Chihuahua_Muffin.ipynb)

## Acknowledgments

The original workshop credits DeepSense.ai and tutorial contributors Jing Zhao, Dylan Wang, Jason Do, Jason Jiang, and Andrew Jong.

This project is based on course-provided instructional materials and completed laboratory exercises.
