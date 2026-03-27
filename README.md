# 🌸 Image Classification Using Convolutional Neural Networks (CNNs)

**Project 1 — AIML | enginow**

> *Learn Fast, Understand Better.*

---

## 📌 Project Overview

This project introduces Computer Vision fundamentals by building a CNN-based image classifier using **TensorFlow/Keras**. The model classifies flower images into **5 categories**:

- 🌼 Daisy
- 🌻 Sunflower
- 🌹 Rose
- 🌷 Tulip
- 🟡 Dandelion

---

## 🎯 Objective

Build a simple yet effective **Convolutional Neural Network** that learns to differentiate between visual categories automatically from raw pixel data.

---

## 🧠 Key Concepts Covered

| Concept | Details |
|---|---|
| CNN Architecture | Conv2D, MaxPooling2D, Flatten, Dense layers |
| Activation Functions | ReLU (hidden), Softmax (output) |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |
| Regularization | Dropout |
| Data Augmentation | Random flip, rotation, zoom |
| Evaluation | Accuracy, Loss curves, Confusion Matrix |

---

## 📁 Project Structure

```
enginow/
├── image_classification_cnn.ipynb   ← Main Jupyter Notebook
├── flowers_cnn_model.h5             ← Saved trained model (generated after training)
├── requirements.txt                 ← Python dependencies
└── README.md                        ← This file
```

---

## 🚀 Setup & Run

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch Jupyter Notebook

```bash
jupyter notebook image_classification_cnn.ipynb
```

### 3. Run All Cells

Go to **Kernel → Restart & Run All**

The notebook will:
1. Automatically download the Flowers dataset
2. Preprocess images (resize to 128×128, normalize)
3. Build and train the CNN model
4. Display accuracy/loss plots and confusion matrix
5. Save the trained model as `flowers_cnn_model.h5`

---

## 📊 Expected Output

- **Training Accuracy**: ~85–90% after 15 epochs
- **Validation Accuracy**: ~75–85%
- Accuracy & Loss training curves
- Confusion matrix heatmap
- Sample prediction grid

---

## 📦 Dataset

**TensorFlow Flowers Dataset** — automatically downloaded via `tf.keras.utils.get_file`
- ~3,670 images across 5 classes
- Source: `https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz`

---

## 📝 Learning Outcomes

1. Understood how CNNs learn hierarchical visual features through convolutional layers
2. Applied data normalization and augmentation to improve generalization
3. Built a multi-class classifier from scratch using TensorFlow/Keras Sequential API
4. Evaluated model performance using accuracy, loss curves, and confusion matrices
5. Saved and reloaded a trained deep learning model for inference
6. Gained hands-on experience with the full deep learning workflow

---

*enginow — Learn Fast, Understand Better.*
