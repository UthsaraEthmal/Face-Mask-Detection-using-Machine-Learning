# Face-Mask-Detection-using-Machine-Learning
This project is a Face Mask Detection system built using Deep Learning and Computer Vision. It classifies images into two categories:  Mask detected  No mask detected  The model is trained using a Convolutional Neural Network (CNN) with TensorFlow and Keras and can predict whether a person is wearing a face mask from an input image.


# Project Overview
The system uses image classification to detect face masks.
It follows these main steps:

  1.Image preprocessing and data augmentation
  2.Training a CNN model
  3.Evaluating the model using validation data
  4.Testing the model on unseen images
  
# Dataset Structure
The dataset is organised into directories as follows:

<img width="302" height="417" alt="image" src="https://github.com/user-attachments/assets/fdedad3d-b911-43de-a4bb-3b1b01a8a1d5" />


(Each folder contains face images corresponding to its label.

# Technologies Used
Python//
TensorFlow / Keras//
OpenCV//
NumPy//
Matplotlib

# Model Architecture

The CNN model consists of:

	Multiple Convolutional layers
	MaxPooling layers for feature reduction
	Flatten layer
	Dense layers
	Sigmoid activation for binary classification

The model is compiled using:

	Binary Crossentropy loss
	RMSprop optimizer
	Accuracy as the evaluation metric

# Training Details

Image size: 150 × 150
Batch size: 32
Epochs: 10
Data augmentation techniques used:
	Rotation
	Zoom
	Shear
	Horizontal flip

The model achieves good accuracy on both training and validation datasets.

# Testing and Prediction

After training, the model is tested on unseen images from the testing directory.

For each image:
The image is resized and normalised
The model predicts the class
Output is displayed as:
	“mask detected”
	“NO mask detected”

The image is also displayed using Matplotlib for visual confirmation.

# How to Run the Project
1.Clone this repository
2.Install required libraries:

	pip install tensorflow opencv-python numpy matplotlib


3.Update dataset paths if needed
4.Run the training script
5.Run the testing script to classify new images

# Results

The model successfully detects whether a person is wearing a mask or not on unseen images, showing reliable performance for basic mask detection tasks.

# Future Improvements
Use a larger and more balanced dataset
Increase training epochs
Add real-time mask detection using webcam
Improve model accuracy using transfer learning
