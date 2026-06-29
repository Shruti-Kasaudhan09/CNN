# 🧠 Handwritten Digit Recognition using Convolutional Neural Networks (CNN)

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to recognize handwritten digits from the **MNIST dataset**. CNNs are widely used in computer vision because they automatically learn important image features and achieve high accuracy in image classification tasks.

---

## 📊 Dataset

The project uses the **MNIST Handwritten Digits Dataset**, containing grayscale images of handwritten digits (0–9).

* **Training Images:** 60,000
* **Testing Images:** 10,000
* **Image Size:** 28 × 28 pixels
* **Number of Classes:** 10 (Digits 0–9)

---

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib

---

## 📂 Project Workflow

1. Import required libraries
2. Load the MNIST dataset
3. Visualize sample handwritten digits
4. Normalize pixel values (0–255 → 0–1)
5. Reshape images for CNN input
6. Build a CNN model using:

   * Convolution Layer (Conv2D)
   * Pooling Layer (MaxPooling2D)
   * Flatten Layer
   * Dense Layers
7. Train the model
8. Evaluate model performance
9. Predict handwritten digits on test images

---

## 🧠 CNN Architecture

* Input Layer (28 × 28 × 1)
* Convolutional Layer (ReLU Activation)
* Max Pooling Layer
* Flatten Layer
* Fully Connected (Dense) Layer
* Output Layer (Softmax – 10 Classes)

---

## 📈 Model Evaluation

The model is evaluated using:

* Test Accuracy
* Loss Function
* Predictions on unseen handwritten digit images

---

## 🚀 Future Improvements

* Add multiple convolutional layers for improved feature extraction.
* Apply Dropout to reduce overfitting.
* Tune hyperparameters such as learning rate and batch size.
* Deploy the trained model using Streamlit or Flask.
* Train the model on custom handwritten digit images.

---

## 🎯 Learning Outcomes

Through this project, I learned:

* Fundamentals of Convolutional Neural Networks (CNNs)
* Image preprocessing and normalization
* Deep learning model development with TensorFlow/Keras
* Model training and evaluation
* Image classification using CNNs

---

## 📬 Author

**Shruti Kasaudhan**

Feel free to explore the project, provide feedback, or connect with me to discuss Machine Learning and Deep Learning.
