# Face-Mask-Detection-using-CNN
A Deep Learning-based Face Mask Detection project using Python, TensorFlow, Keras, and CNN to classify images into With Mask and Without Mask categories.

## Project Overview
This project uses a Convolutional Neural Network (CNN) to classify images into two categories:
- With Mask
- Without Mask

The model is developed using Python and TensorFlow/Keras.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- CNN (Convolutional Neural Network)

## Dataset
- Total Images: 7,553
- Training Images: 6,042
- Testing Images: 1,511
- Image Size: 128 × 128 × 3

## Model Architecture
- Convolutional Layer (32 filters)
- Max Pooling
- Convolutional Layer (64 filters)
- Max Pooling
- Flatten
- Dense Layer (128 neurons)
- Dropout
- Dense Layer (64 neurons)
- Dropout
- Output Layer (2 classes)

## Project Workflow
1. Dataset collection
2. Image preprocessing
3. Data splitting
4. CNN model creation
5. Model training
6. Model evaluation
7. Prediction

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook to train and test the model.

## Author
Janani S.K.
