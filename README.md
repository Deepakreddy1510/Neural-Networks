# Neural-Networks

# Neural Network Classifier (MNIST)

This project is a simple feed-forward neural network built from scratch to classify handwritten digits from the MNIST dataset.  
The goal of the project was to understand the internal mechanics of neural networks—forward propagation, backpropagation, gradient descent, loss functions, and evaluation—without using high-level machine learning frameworks.

---

##  Overview

This classifier:
- Uses a **3-layer fully connected neural network**  
  (Input → Hidden → Output)
- Implements **ReLU / Sigmoid activations**
- Uses **cross-entropy loss**
- Performs **gradient descent optimization**
- Trains on the **MNIST dataset (60,000 handwritten digits)**
- Evaluates performance on the **10,000 test samples**


---

##  What I Did in This Project

- Loaded and preprocessed the MNIST dataset (normalization + reshaping).
- Implemented forward propagation manually.
- Computed loss and accuracy metrics.
- Implemented full **backpropagation** using analytical gradients.
- Updated weights using **gradient descent**.
- Tuned hyperparameters such as learning rate, epochs, and hidden layer size.
- Generated prediction plots and evaluated the final accuracy.

This project helped strengthen my understanding of:
- Matrix calculus  
- Optimization  
- Numerical stability  
- Neural network training dynamics

---

## 🛠 Technologies Used

- Python 3  
- NumPy  
- Matplotlib  
- Jupyter Notebook

This project is a strong foundation for more advanced deep learning architectures such as CNNs, RNNs, and Transformers.
