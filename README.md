# Deep Learning Learning Journey

This repository contains a collection of Jupyter Notebooks I created while learning Deep Learning. It documents my journey from the fundamental concepts of machine learning and PyTorch, all the way to complex architectures like Convolutional Neural Networks (CNNs),Recurrent Neural Networks (RNNs), LSTMs and Transfer Learning.

## Table of Contents

### 1. Basics & Fundamentals
These notebooks cover the preliminary steps of data preparation, basic model building, and core concepts in PyTorch.
* **[PyTorch Basics](Pytorch%20Basics.ipynb)**: Introduction to tensors, autograd, and the PyTorch framework.
* **[Min-Max Normalization](Min-Max%20Normalization.ipynb)**: Understanding data scaling and preprocessing techniques.
* **[Logistic Regression](Logistic%20Regression.ipynb)**: Building a simple binary classifier from scratch.
* **[Activation Functions](Activation%20Functions.ipynb)**: Exploring various non-linear activation functions (ReLU, Sigmoid, Tanh, etc.).
* **[Loss Functions](Loss%20Functions.ipynb)**: Deep dive into different loss functions used for regression and classification tasks.

### 2. Neural Networks Core Concepts
This section focuses on the inner workings of Multi-Layer Perceptrons and how to train them effectively.
* **[Multi Layer Neural Network](Multi%20Layer%20Neural%20Network.ipynb)**: Building and understanding deep feedforward neural networks.
* **[Weight Initialization Techniques](Weight%20Initialization%20Tecniques.ipynb)**: Methods to properly initialize weights to prevent vanishing/exploding gradients.
* **[Optimizers](Optimizers.ipynb)**: Implementing and comparing different optimization algorithms (SGD, Adam, etc.).
* **[Regularization](Regularization.ipynb)**: Techniques like Dropout and L2 regularization to prevent model overfitting.

### 3. Applied Multi-Layer Perceptrons (MLP)
Practical applications of standard neural networks on different types of data.
* **[Student Marks Prediction](Student%20Marks%20Prediction.ipynb)**: A regression task to predict continuous variables.
* **[Image Classification with MLP](Image%20CLassification%20with%20MLP.ipynb)**: Using basic neural networks for computer vision tasks.
* **[Sentiment Analysis with Neural Bag of Words](Sentiment%20Analysis%20with%20Neural%20Bag%20of%20Words.ipynb)**: An introduction to NLP using a Bag of Words approach with simple neural networks.

### 4. Convolutional Neural Networks (CNN)
Moving beyond basic MLPs to specialized architectures for image and spatial data.
* **[CNN for Image Classification](CNN%20for%20Image%20Classification.ipynb)**: Building CNNs to extract spatial features and classify images accurately.
* **[Transfer Learning in PyTorch](Transfer%20Learning%20in%20Pytorch.ipynb)**: Utilizing pre-trained models for custom tasks to achieve high accuracy with less data.

### 5. Recurrent Neural Networks (RNN) & NLP
Advanced architectures for handling sequential data like text.
* **[Vanilla RNN](Vanilla%20RNN.ipynb)**: Introduction to Recurrent Neural Networks for sequence modeling.
* **[Sentiment Analysis with LSTM](Sentiment%20Analysis%20with%20LSTM.ipynb)**: Implementing Long Short-Term Memory networks to capture long-range dependencies in text for sentiment classification.

## How to Use
To run these notebooks, you will need an environment with Jupyter and PyTorch installed.

```bash
pip install torch torchvision numpy pandas matplotlib jupyter
```

Open Jupyter Notebook and start exploring:
```bash
jupyter notebook
```
