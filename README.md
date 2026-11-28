# CodeAlpha_HandwrittenCharacterRecognition
## Project Overview
A deep learning classification model built using a Convolutional Neural Network (CNN) to recognize and classify handwritten digits (0–9) from grayscale images.

## Dataset
* **Source:** MNIST Handwritten Digits Dataset (`mnist_train_small.csv` with 19,999 samples & `mnist_test.csv` with 9,999 samples)
* **Input Shape:** `28 x 28 x 1` normalized pixel arrays (scaled to `[0, 1]`) with one-hot encoded target labels

## Model Architecture
Built using TensorFlow/Keras `Sequential` API:
* **Conv2D (32 filters, 3x3, ReLU)** + **MaxPooling2D (2x2)**
* **Conv2D (64 filters, 3x3, ReLU)** + **MaxPooling2D (2x2)**
* **Flatten** + **Dense (128 units, ReLU)**
* **Output Layer:** Dense (10 units, Softmax)
* **Training Setup:** Adam optimizer, Categorical Crossentropy loss, 10 epochs, batch size 64 (20% validation split)

## Results
* **Test Accuracy:** **98.06%**
* **Validation Accuracy:** **98.52%**
* Saved trained model as `handwritten_character_model.h5`
