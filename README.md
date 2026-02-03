🐱🐶 Cat vs Dog Image Classification using SVM
📌 Project Overview

This project implements a Cat vs Dog image classification system using Support Vector Machine (SVM). To improve speed and accuracy, Histogram of Oriented Gradients (HOG) feature extraction is used instead of raw pixel values.

The model is trained on the Kaggle Dogs vs Cats dataset and can efficiently classify images into Cat or Dog categories.

🎯 Objective

To build an image classification model using SVM

To preprocess image data and extract meaningful features

To evaluate the performance of the trained model

📂 Dataset

Source: Kaggle – Dogs vs Cats Dataset

Link: https://www.kaggle.com/c/dogs-vs-cats/data

Used File: train.zip

The dataset contains labeled images of cats and dogs in .jpg format

📁 Folder Structure:

SVM(Cat&Dog)/
 ├── train/
 │   ├── cat.0.jpg
 │   ├── dog.0.jpg
 │   └── ...
 └── SVM.ipynb
🧠 Methodology

Load and preprocess images

Resize images to 64×64

Convert images to grayscale

Extract HOG features

Split data into training and testing sets

Train a Linear SVM classifier

Evaluate the model using accuracy

🛠️ Technologies Used

Python

OpenCV

NumPy

scikit-learn

scikit-image

Jupyter Notebook

📊 Results

Model achieves approximately 65–75% accuracy

Efficient training time using HOG + LinearSVC

✅ Conclusion

This project demonstrates how traditional machine learning techniques like SVM, when combined with effective feature extraction methods such as HOG, can successfully perform image classification tasks with good accuracy and efficiency.

🚀 Future Improvements

Use more images for better accuracy

Try different kernels or hyperparameter tuning

Compare results with deep learning models (CNN)
