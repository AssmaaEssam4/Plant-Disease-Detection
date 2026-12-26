# 🌿 AI Plant Disease Detection

## About The Project
An Artificial Intelligence project designed to detect and classify plant diseases using Deep Learning techniques.

The project uses the PlantVillage dataset and MobileNetV2 to classify plant leaf images.

## Technologies Used
- Python
- TensorFlow
- TensorFlow Datasets
- MobileNetV2
- NumPy
- Matplotlib
- PIL (Pillow)
- Google Colab

## Dataset
PlantVillage Dataset.

The dataset is loaded using TensorFlow Datasets (TFDS).

## Model Architecture
- MobileNetV2 (Pre-trained on ImageNet)
- Image Size: 224 × 224
- Batch Size: 32
- Training Epochs: 8
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy

## Project Features
- Plant leaf image classification.
- Plant disease detection.
- Model training and evaluation.
- Accuracy and Loss visualization.
- Prediction on new uploaded images.
- Confidence score for predictions.

## Model Output
The trained model is saved as:
- `plant_disease_model.keras`
- `class_names.json`

## How to Run
1. Open the notebook using Google Colab.
2. Run the notebook cells.
3. Wait for the dataset to download and the model to train.
4. Upload a plant leaf image to test the model.
5. View the prediction result and confidence score.

## Disclaimer
This project provides AI-based predictions for educational purposes and does not replace professional agricultural diagnosis.

---
**AI Plant Disease Detection Project**
