Deepfake Detection System
Overview
This project is a machine learning system that detects whether an image or video is real or fake (deepfake). It uses a Convolutional Neural Network (CNN) to analyze facial features and classify media as authentic or manipulated.
The goal of this project is to understand how deepfakes are created and how AI can be used to detect them.
Features
Detects real vs deepfake images/videos
Face extraction and preprocessing
CNN-based classification model
Displays prediction result with confidence score
Optional simple web interface for testing
Tech Stack
TensorFlow / PyTorch
OpenCV
NumPy
Matplotlib
Project Structure
deepfake-detection-system/
│
├── dataset/
├── preprocessing/
├── models/
├── training/
├── inference/
├── app/
├── utils/
└── README.md
How It Works
Input image or video is given
Faces are detected and extracted
Data is preprocessed
CNN model predicts real or fake
Output is displayed
Future Improvements
Improve accuracy with better models
Add real-time webcam detection
Use larger datasets
Deploy as a web application
Author
Sameera Fatima
