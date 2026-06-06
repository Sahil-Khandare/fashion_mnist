# Fashion MNIST Image Classification using CNN

## Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify clothing images from the Fashion MNIST dataset. The model learns to recognize different categories of fashion products from grayscale images.

## Dataset

The Fashion MNIST dataset contains:

- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels (grayscale)
- 10 clothing categories
  
### Classes

| Label | Category |
|---------|----------|
| 0 | T-shirt/Top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle Boot |

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Model Performance

| Model | Test Accuracy |
|---------|-------------|
| Basic ANN | ~84% |
| ANN with Hidden Layer | ~89% |
| CNN Model | ~91% |

## Evaluation

The model was evaluated using:

- Accuracy Score
- Confusion Matrix
- Prediction Visualization
- Test Dataset Evaluation

Confusion Matrix was visualized using Seaborn heatmaps to analyze class-wise performance.

## Results

- Successfully classified fashion products into 10 categories.
- Achieved approximately 91% test accuracy using CNN.
- Demonstrated the effectiveness of Convolutional Neural Networks for image classification tasks.
