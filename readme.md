# 🧠 TY Artificial Neural Networks (ANN) Practicals

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue?logo=numpy)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-ANN-green)
![Status](https://img.shields.io/badge/Status-Active-success)

Welcome to my **Third Year Artificial Neural Networks Practicals Repository!**

This repository contains practical implementations of Artificial Neural Network concepts using Python and Jupyter Notebook.

The main objective is to understand the working of neural networks, different activation functions, learning algorithms, and deep learning architectures through hands-on experiments.

The practicals cover McCulloch-Pitts neurons, Perceptron learning, Associative Memory, Forward Propagation, Backpropagation, handwritten digit recognition, and Convolutional Neural Networks.

---

## 📚 Table of Contents

1. [Introduction](#-introduction)
2. [Technologies Used](#-technologies-used)
3. [List of Practicals](#-list-of-practicals)
4. [Practical Details](#-practical-details)
5. [Installation and Setup](#-installation-and-setup)
6. [How to Run](#-how-to-run)
7. [Learning Outcomes](#-learning-outcomes)
8. [Repository Structure](#-repository-structure)
9. [Author](#-author)

---

## 📖 Introduction

Artificial Neural Networks (ANN) are computational models inspired by the structure and functioning of the human brain. They consist of interconnected artificial neurons that learn patterns from data and perform tasks such as classification, prediction, and recognition.

This repository demonstrates important ANN concepts through Python programming.

**Major concepts covered:**

- Artificial Neurons and Neural Networks.
- Activation Functions.
- McCulloch-Pitts Neural Network.
- Perceptron Learning Algorithm.
- Bidirectional Associative Memory (BAM).
- Forward Propagation.
- Backpropagation.
- Handwritten Digit Recognition.
- Convolutional Neural Networks (CNN).
- Object Recognition using CIFAR-10.

---

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Jupyter Notebook | Interactive development environment |
| NumPy | Numerical computations and matrix operations |
| Matplotlib | Data visualization and plotting |
| TensorFlow / Keras | Deep learning model development |
| Scikit-learn | Machine learning utilities |
| MNIST Dataset | Handwritten digit recognition |
| CIFAR-10 Dataset | Object recognition |

---

## 📋 List of Practicals

| Practical No. | Notebook | Experiment |
|---|---|---|
| 01 | [pt1.ipynb](pt1.ipynb) | Visualization of Activation Functions |
| 02 | [pt2.ipynb](pt2.ipynb) | McCulloch-Pitts Neural Network for AND/OR |
| 03 | [pt3.ipynb](pt3.ipynb) | Perceptron Neural Network for Even/Odd Recognition |
| 04 | [pt4.ipynb](pt4.ipynb) | Perceptron Learning Law and Decision Regions |
| 05 | [pt5.ipynb](pt5.ipynb) | Bidirectional Associative Memory (BAM) |
| 06 | [pt7.ipynb](pt7.ipynb) | Handwritten Digit Recognition using ANN and MNIST |
| 07 | [pt9.ipynb](pt9.ipynb) | XOR Function using Backpropagation |
| 08 | [pt12.ipynb](pt12.ipynb) | Object Recognition using CNN and CIFAR-10 |

---

## 🔬 Practical Details

### Practical 01: Visualization of Activation Functions

**Notebook:** [pt1.ipynb](pt1.ipynb)

**Objective:** To write a Python program to plot different activation functions used in Artificial Neural Networks.

**Concepts Covered:**
- Introduction to activation functions.
- Binary Step Function.
- Sigmoid Function.
- Hyperbolic Tangent (Tanh).
- ReLU (Rectified Linear Unit).
- Understanding activation function graphs.
- Importance of activation functions in neural networks.

**Output:** Graphical representation of different activation functions.

### Practical 02: McCulloch-Pitts Neural Network

**Notebook:** [pt2.ipynb](pt2.ipynb)

**Objective:** To implement AND and OR logic gates using the McCulloch-Pitts neural network model.

**Concepts Covered:**
- Introduction to artificial neurons.
- McCulloch-Pitts neuron model.
- Binary inputs and outputs.
- Weights and threshold values.
- AND logic gate.
- OR logic gate.
- Truth table generation.

**Output:** Displays the truth tables for AND and OR logic gates using a McCulloch-Pitts neuron.

### Practical 03: Perceptron Neural Network for Even/Odd Recognition

**Notebook:** [pt3.ipynb](pt3.ipynb)

**Objective:** To implement a Perceptron Neural Network to recognize even and odd numbers using their ASCII representations from 0 to 9.

**Concepts Covered:**
- Perceptron model.
- ASCII representation of digits.
- Input feature representation.
- Weight initialization.
- Threshold and activation function.
- Even and odd classification.

**Output:** Predicts whether the given digit is even or odd.

### Practical 04: Perceptron Learning Law and Decision Regions

**Notebook:** [pt4.ipynb](pt4.ipynb)

**Objective:** To demonstrate the Perceptron Learning Law with a suitable example and visualize its decision regions using Python.

**Concepts Covered:**
- Perceptron learning algorithm.
- Weight adjustment.
- Learning rate.
- Error calculation.
- Training epochs.
- Decision boundaries.
- Classification regions.
- Graphical visualization.

**Output:** Displays the learning process and graphical representation of decision regions.

### Practical 05: Bidirectional Associative Memory (BAM)

**Notebook:** [pt5.ipynb](pt5.ipynb)

**Objective:** To implement Bidirectional Associative Memory using two pairs of input and output vectors.

**Concepts Covered:**
- Introduction to Associative Memory.
- Bidirectional Associative Memory.
- Bipolar vector representation.
- Weight matrix calculation.
- Hebbian learning rule.
- Forward association.
- Backward association.
- Pattern recall.

**Output:** Demonstrates bidirectional association and retrieval of stored patterns.

### Practical 06: Handwritten Digit Recognition using ANN and MNIST

**Notebook:** [pt7.ipynb](pt7.ipynb)

**Objective:** To implement an Artificial Neural Network using Forward Propagation and Backpropagation for handwritten digit recognition using the MNIST dataset.

**Concepts Covered:**
- Introduction to Artificial Neural Networks.
- Three-layer neural network architecture.
- Input, hidden, and output layers.
- Forward Propagation.
- Backpropagation.
- Activation functions such as Sigmoid, ReLU, and Tanh.
- MNIST dataset.
- Classification of handwritten digits from 0 to 9.
- Model training and prediction.

**Output:** Trains a neural network to recognize handwritten digits and predict their corresponding numerical classes.

### Practical 07: XOR Function using Backpropagation

**Notebook:** [pt9.ipynb](pt9.ipynb)

**Objective:** To implement a Backpropagation Network for the XOR function using binary inputs and outputs.

**Concepts Covered:**
- XOR logic gate.
- Multi-layer neural network.
- Input and output layers.
- Hidden layer.
- Forward Propagation.
- Backpropagation algorithm.
- Weight and bias updates.
- Error calculation.
- Neural network training.

**Output:** Predicts the XOR function output for binary input combinations after training the neural network.

### Practical 08: Object Recognition using CNN and CIFAR-10

**Notebook:** [pt12.ipynb](pt12.ipynb)

**Objective:** To train a Convolutional Neural Network (CNN) model to classify images into 10 different object categories using the CIFAR-10 dataset.

**Concepts Covered:**
- Introduction to Convolutional Neural Networks.
- CIFAR-10 dataset.
- Image preprocessing.
- Convolutional layers.
- Pooling layers.
- Fully Connected layers.
- Data Augmentation.
- Batch Normalization.
- Dropout.
- Model training and evaluation.
- Comparison of model performance with and without Batch Normalization and Dropout.

**Output:** Classifies images into 10 object categories, such as airplanes, cars, cats, dogs, and other objects.

---

## 💻 Installation and Setup

Follow these steps to run the practicals on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Pruthviraj2411/TY-ANN.git
```

### Step 2: Navigate to the Repository

```bash
cd TY-ANN
```

### Step 3: Install Required Libraries

```bash
pip install numpy matplotlib pandas scikit-learn jupyter tensorflow
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required practical notebook and execute the cells sequentially.

**Note:** TensorFlow is mainly required for deep learning experiments. Some practicals may use additional libraries depending on their implementation.

---

## ▶️ How to Run

1. Clone or download the repository.
2. Install Python 3 on your computer.
3. Install the required Python libraries.
4. Open the repository using Jupyter Notebook.
5. Select the practical you want to execute.
6. Run the notebook cells sequentially.
7. Observe the output, graphs, predictions, and model performance.

**Dataset Information:**

- MNIST: Used for handwritten digit recognition.
- CIFAR-10: Used for image classification and object recognition.

These datasets can be loaded through their respective dataset-loading utilities in supported deep learning libraries.

---

## 🎯 Learning Outcomes

After completing these practicals, students will be able to:

- Understand the fundamentals of Artificial Neural Networks.
- Understand artificial neurons and activation functions.
- Implement McCulloch-Pitts neural networks.
- Apply Perceptron learning algorithms.
- Understand decision boundaries and classification.
- Implement Bidirectional Associative Memory.
- Understand Forward Propagation and Backpropagation.
- Develop neural networks for handwritten digit recognition.
- Implement XOR classification using neural networks.
- Understand Convolutional Neural Networks.
- Perform image classification using the CIFAR-10 dataset.
- Understand the importance of Data Augmentation, Batch Normalization, and Dropout.

---

## 📁 Repository Structure

```text
TY-ANN/
│
├── pt1.ipynb
├── pt2.ipynb
├── pt3.ipynb
├── pt4.ipynb
├── pt5.ipynb
├── pt7.ipynb
├── pt9.ipynb
├── pt12.ipynb
│
└── README.md
```

---

## 👨‍💻 Author

**Pruthviraj Deshmukh**

Third Year – Data Science

GitHub: [@Pruthviraj2411](https://github.com/Pruthviraj2411)

Repository: [TY-ANN](https://github.com/Pruthviraj2411/TY-ANN)

---

## ⭐ Support

If you find this repository helpful for understanding Artificial Neural Networks and preparing for practical examinations, consider giving it a ⭐ on GitHub.

**Thank you for visiting this repository!**

Happy Learning and Happy Coding! 🚀
