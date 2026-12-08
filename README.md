# Leaf Disease Detection using CNN

A deep learning image classification project that detects and categorizes plant leaf diseases from leaf images using Convolutional Neural Networks (CNN).

## Overview
Early detection of plant diseases helps reduce crop damage and improve agricultural productivity. This project trains a CNN model on labeled leaf images to classify healthy and diseased leaves accurately.

## Tech Stack
- **Language:** Python
- **Deep Learning:** TensorFlow, Keras (CNN)
- **Data & Visualization:** NumPy, Pandas, Matplotlib, Seaborn
- **Environment:** Google Colab

## Workflow
1. **Data Preprocessing:** Resized leaf images, normalized pixel values, and split the dataset into training and validation sets.
2. **Data Augmentation:** Applied rotation, zooming, and flipping to improve model generalization and prevent overfitting.
3. **Model Architecture:** Built a multi-layer Convolutional Neural Network using `Conv2D`, `MaxPooling2D`, `Dropout`, and `Dense` layers.
4. **Evaluation:** Tracked training/validation accuracy and loss curves and evaluated predictions on unseen test images.

## How to Run
1. Click the **Open in Colab** badge at the top of `Leaf_Disease_Detection.ipynb`.
2. Connect to a GPU runtime (**Runtime → Change runtime type → T4 GPU**).
3. Run all cells sequentially to preprocess the images, train the CNN, and view prediction results.

## Author
**Priya Italiya**  
- GitHub: [github.com/italiyapriya](https://github.com/italiyapriya)  
- LinkedIn: [linkedin.com/in/priya-italiya-969249406](https://www.linkedin.com/in/priya-italiya-969249406)
