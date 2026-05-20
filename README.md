# MNIST Digit Classification using Neural Network

## Project Overview

This project focuses on building a basic deep learning model to classify handwritten digits using the MNIST dataset.

The MNIST dataset contains grayscale images of handwritten digits from 0 to 9. Each image has a size of 28x28 pixels. The goal of this project is to train a neural network model that can correctly predict the digit present in an image.

## Dataset

The dataset used in this project is the MNIST handwritten digit dataset, which is available directly through TensorFlow/Keras.

## Dataset Details

- Training images: 60,000
- Testing images: 10,000
- Image size: 28x28 pixels
- Number of classes: 10
- Classes: Digits from 0 to 9

## Technologies Used

- Python
- NumPy
- Matplotlib
- Seaborn
- TensorFlow
- Keras

## Project Workflow

1. Imported the required libraries
2. Loaded the MNIST dataset
3. Checked the shape of training and testing data
4. Visualized sample handwritten digit images
5. Normalized image pixel values
6. Built a neural network model
7. Compiled the model
8. Trained the model
9. Evaluated model performance
10. Made predictions on test data
11. Created a confusion matrix
12. Visualized the confusion matrix using a heatmap

## Model Architecture

The neural network model was built using the Keras Sequential API.

## Layers Used

- Input layer with shape 28x28
- Flatten layer to convert 2D image data into 1D format
- Dense layer with 200 neurons and ReLU activation
- Dense layer with 100 neurons and ReLU activation
- Output Dense layer with 10 neurons and Softmax activation

## Model Compilation

The model was compiled using:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy

## Model Performance

The model was trained for 9 epochs and evaluated on the test dataset.

The model achieved approximately **97.69% accuracy** on the test dataset.

This shows that the neural network was able to classify handwritten digits with good accuracy.

## Prediction

After training the model, predictions were made on the test dataset.

The predicted probability values were converted into class labels using `argmax`. Argmax selects the digit with the highest probability value.

## Confusion Matrix

A confusion matrix was created to compare the actual digit labels with the predicted digit labels.

The confusion matrix helps to understand:

- How many digits were correctly classified
- Which digits were misclassified
- Where the model made prediction errors

The confusion matrix was visualized using a Seaborn heatmap.

## Key Learning Outcomes

Through this project, I practiced and understood:

- How to load image data using TensorFlow/Keras
- How to normalize image pixel values
- How to build a basic neural network model
- How Flatten and Dense layers work
- How ReLU and Softmax activation functions are used
- How to train and evaluate a deep learning model
- How to convert prediction probabilities into class labels
- How to use a confusion matrix for classification evaluation

## Conclusion

This project demonstrates a basic deep learning approach for handwritten digit classification using the MNIST dataset.

A simple neural network model was able to achieve strong accuracy on the test data. This project helped in understanding the basic workflow of deep learning model building, training, prediction, and evaluation.