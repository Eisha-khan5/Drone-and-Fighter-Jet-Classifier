# Drone and Fighter Jet Classifier

This repository contains a machine learning project for classifying **drone** and **fighter jet** images using **SIFT feature extraction**, **data augmentation**, and **Support Vector Machine (SVM)** classification.

---

## Project Overview

The project aims to distinguish between drones and fighter jets in images. The workflow includes:

- Loading images from Google Drive.
- Extracting **SIFT features** from images.
- Applying **data augmentation** (horizontal flips and small rotations) to increase training data.
- Training an **SVM classifier** with hyperparameter tuning using GridSearchCV.
- Evaluating the model using accuracy, classification report, and confusion matrix.
- Predicting classes for new images.

---

## Dataset

The dataset contain two folders in Google Drive:

- `Drones` – Images of drones.
- `Fighter_Jet` – Images of fighter jets.

Images are converted to grayscale for feature extraction. More images and diverse angles improve model performance.

