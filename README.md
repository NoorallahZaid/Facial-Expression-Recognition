# Facial Expression Recognition using Convolutional Neural Networks (CNN)

A deep learning project for **Facial Expression Recognition (FER)** that classifies human emotions from grayscale facial images using an optimized **Convolutional Neural Network (CNN)**.

The system was trained on the **FER2013 dataset** and supports emotion prediction from dataset samples, uploaded images, and real-world face images.

---

## Project Overview

Facial Expression Recognition (FER) is a computer vision task that enables machines to understand human emotions from facial cues.

This project builds a CNN-based classification model capable of recognizing seven emotional states from facial images through:

* Image preprocessing
* Class imbalance handling
* Hyperparameter tuning
* Deep CNN training
* Emotion prediction and visualization

The final model produces emotion probabilities and predicts the dominant facial expression.

---

## Dataset

Dataset used:

**FER2013 – Facial Expression Recognition Dataset**

Dataset characteristics:

* Grayscale facial images
* Resolution: **48 × 48**
* 7 emotion classes
* Stored as pixel sequences

Emotion categories:

* Angry
* Disgust
* Fear
* Happy
* Sad
* Surprise
* Neutral

---

## Data Processing Pipeline

### 1. Data Loading

* Loaded FER2013 CSV dataset
* Converted pixel strings into image arrays
* Normalized image values to improve training stability

---

### 2. Preprocessing

Applied preprocessing steps:

* Pixel extraction from CSV format
* Reshaping into **48×48 grayscale images**
* Normalization to `[0,1]`
* One-hot encoding for emotion labels
* Train/test split

Additional handling:

* Class weight computation to reduce class imbalance effects

---

## Model Architecture

A custom **Convolutional Neural Network (CNN)** was built using TensorFlow/Keras.

Architecture includes:

* Convolutional layers
* Batch normalization
* Max pooling
* Dropout regularization
* Fully connected layers
* Softmax output layer

Output classes:

```text
Angry
Disgust
Fear
Happy
Sad
Surprise
Neutral
```

---

## Hyperparameter Optimization

Model tuning was performed using **Keras Tuner Random Search**.

Optimized parameters included:

* Number of filters
* Kernel sizes
* Dropout rates
* Dense layer size
* Learning rate

Training improvements:

* Early stopping
* Learning rate reduction
* Model checkpointing

---

## Training Configuration

Training setup:

* Framework: TensorFlow / Keras
* Batch size: 64
* Maximum epochs: 50
* Validation monitoring
* Class-weighted optimization

Saved outputs:

```text
best_tuned_model.h5
best_fer2013_model.h5
```

---

## Inference and Prediction

The trained model supports prediction from:

### Dataset Images

* Direct prediction from FER2013 samples

### External Images

* Uploaded grayscale images

### Real Images

* Face detection using OpenCV Haar Cascades
* Automatic preprocessing
* Emotion probability visualization

Example prediction output:

```text
Predicted Emotion: Happy
Confidence: 91.2%
```
