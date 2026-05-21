# Image-Classification-using-HOG-Features-and-Machine-Learning
This project implements an Image Classification System using HOG (Histogram of Oriented Gradients) feature extraction combined with multiple Machine Learning classification algorithms.  The project compares several classifiers to determine the best-performing model for image recognition tasks.
# Image Classification using HOG Features and Machine Learning

## Overview

This project builds an Image Classification system using HOG (Histogram of Oriented Gradients) feature extraction and multiple Machine Learning classification algorithms.

Different classifiers are trained and evaluated to compare their performance and determine the best model based on classification accuracy.

---

## Features

- Image preprocessing using OpenCV
- HOG feature extraction
- Feature scaling using StandardScaler
- Training multiple classification models
- Accuracy evaluation
- Best model selection

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-image
- Scikit-learn

---

## Machine Learning Models

The following models were implemented and compared:

- SVM (Linear)
- SVM (RBF)
- SVM (Polynomial)
- Logistic Regression
- KNN
- Decision Tree
- Random Forest

---

## Project Workflow

1. Load training and testing images
2. Resize and preprocess images
3. Convert images to grayscale
4. Extract HOG features
5. Scale features
6. Train classification models
7. Evaluate models using accuracy
8. Select the best-performing model

---

## Dataset Structure

```bash
train/
    class1/
    class2/
    ...

test/
    class1/
    class2/
    ...
```

---

## How to Run

Install required libraries:

```bash
pip install numpy opencv-python scikit-image scikit-learn
```

Run the project:

```bash
python image_classification.py
```

---

## Output

The program prints:
- Accuracy of each classifier
- Best-performing model
- Highest achieved accuracy

---

## Project Structure

```bash
├── train/
├── test/
├── image_classification.py
├── README.md
```

---

## Author

Mahmoud Bahaa
