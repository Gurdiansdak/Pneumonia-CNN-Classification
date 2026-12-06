# Pneumonia Classification Using CNN


## Project Overview
This Deep Learning laboratory assignment demonstrates
binary classification of chest X-ray images using
a Convolutional Neural Network (CNN).

## Dataset
- Total images: 400
- Classes: Normal and Pneumonia
- Image size: 128 x 128
- Color mode: Grayscale

## Technologies
- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Google Colab
- TensorFlow.js
- Hugging Face Spaces

## Model Performance
- Test Accuracy: 78.33%
- Precision: 74.29%
- Recall: 86.67%
- Specificity: 70.00%
- F1-score: 80.00%
- Training time: 62.71 seconds
- Model parameters: 3,304,193

## Live Application
https://huggingface.co/spaces/Guardiansdak/pneumonia-cnn-classifier

## How to Use
1. Open the live application.
2. Upload a chest X-ray image.
3. Click Classify Image.
4. View the prediction and model scores.

## Testing
The deployed application was tested using Normal
and Pneumonia X-ray images, empty input,
unsupported file formats and unrelated images.

## Limitations
The model cannot reliably classify unrelated images.
The application is intended for educational purposes
only and must not be used for medical diagnosis.

## Conclusion
The CNN model was trained, evaluated and successfully
deployed as an interactive browser-based application.
