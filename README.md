# MNIST Neural Network from Scratch

## 📌 Project Overview
This project implements a simple **Neural Network from scratch (using only NumPy)** to classify handwritten digits from the **MNIST dataset**. It demonstrates the fundamental concepts of forward propagation, backpropagation, gradient descent, and model evaluation without relying on deep learning frameworks like TensorFlow or PyTorch.

## ⚙️ Features
- Loads and preprocesses the MNIST dataset.
- Implements a **fully connected neural network** with one hidden layer.
- Uses **ReLU activation** in the hidden layer and **softmax** in the output layer.
- Implements **cross-entropy loss** for training.
- Optimized using **batch gradient descent**.
- Evaluates model performance on the test dataset.

## 🧑‍💻 Technologies Used
- **Python**
- **NumPy**
- **Matplotlib** (for visualization, if added)

## 📂 File Structure
- `MNIST_NN_scratch.ipynb` → Jupyter notebook containing the full implementation.

## 🚀 How to Run
1. Clone this repository or download the notebook.
2. Install dependencies:
   ```bash
   pip install numpy matplotlib
   ```
3. Open the notebook:
   ```bash
   jupyter notebook MNIST_NN_scratch.ipynb
   ```
4. Run all cells sequentially.

## 📊 Results
- Achieves reasonable accuracy (~85–95%) on MNIST test set depending on hyperparameters.
- Shows the working of a neural network **step by step** without external ML libraries.

## 📝 Future Improvements
- Add support for multiple hidden layers.
- Implement advanced optimization algorithms (Adam, RMSProp).
- Improve visualization of training progress (loss/accuracy curves).
