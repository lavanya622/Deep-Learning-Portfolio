# Deep Learning Practicals Using Artificial Neural Networks (ANN)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

## Overview

This repository contains two hands-on Deep Learning projects developed using **Artificial Neural Networks (ANNs)** with TensorFlow and Keras.

The projects demonstrate how neural networks can be applied to two different machine learning problems: predicting numerical stock prices and classifying student outcomes.

By working through both practicals, this repository explores the end-to-end ANN workflow, including data preprocessing, feature scaling, model architecture, training, evaluation, visualization, and prediction.

## Projects Included

### 1. NVIDIA Stock Price Prediction Using ANN

**Problem Type:** Regression

Develop an ANN regression model to estimate NVIDIA (NVDA) stock closing prices using historical stock market data.

**Key activities:**
- Explore and preprocess historical stock data.
- Extract date-based features where applicable.
- Separate input features and the closing-price target.
- Apply feature scaling.
- Build and train a fully connected neural network.
- Evaluate predictions using regression metrics.
- Visualize training and validation performance.

**Evaluation metrics:** Mean Squared Error (MSE), Mean Absolute Error (MAE), and R² score.

**Notebook:** `Nvida_Stock_Price_Predcition_ANN.ipynb`

### 2. Student Pass/Fail Prediction Using ANN

**Problem Type:** Binary Classification

Build an ANN classifier using study hours and attendance percentage to predict an illustrative Pass or Fail outcome.

**Key activities:**
- Create a small sample dataset.
- Split the data into training and testing sets.
- Standardize input features using `StandardScaler`.
- Build a fully connected neural network with ReLU and Sigmoid activation functions.
- Train the model using the Adam optimizer.
- Evaluate predictions using classification metrics.
- Visualize the confusion matrix, accuracy, and loss curves.
- Generate a prediction for a new sample.

**Evaluation metrics:** Accuracy, classification report, and confusion matrix.

**Notebook:** `ANN_Student_Pass_Fail_Prediction.ipynb`

> **Dataset note:** The student dataset is synthetic and intended for educational practice. It is not suitable for making real academic decisions.

## Repository Structure

```text
Deep-Learning-ANN-Practicals/
|-- nvda_stock.csv
├── Nvida_Stock_Price_Predcition_ANN.ipynb
├── ANN_Student_Pass_Fail_Prediction.ipynb
├── README.md

```

The structure above is a suggested organization. Place each file in the appropriate location and update notebook dataset paths to match your repository. Include the NVIDIA dataset only if redistribution is permitted.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| TensorFlow | Deep Learning framework |
| Keras | Neural network architecture and training |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Scikit-learn | Data splitting, scaling, and evaluation |
| Matplotlib | Training graphs and visualizations |
| Seaborn | Exploratory data visualization, where used |
| Jupyter Notebook | Interactive development |

## ANN Architecture

Both projects use fully connected neural network layers, but their output layers differ according to the task.

| Component | NVIDIA Stock Prediction | Student Classification |
|---|---|---|
| Task | Regression | Binary classification |
| Output | One numerical value | One probability |
| Output activation | Linear | Sigmoid |
| Loss function | Mean Squared Error | Binary Crossentropy |
| Example evaluation | MSE, MAE, R² | Accuracy, confusion matrix |

The model architecture and training configuration are task-specific. Refer to each notebook for the exact implementation.

## Learning Outcomes

Through these practical projects, I explore:

- Fundamentals of Artificial Neural Networks.
- Input, hidden, and output layers.
- Fully connected Dense layers.
- ReLU, Sigmoid, and Linear activation functions.
- Feature engineering and data preprocessing.
- Feature scaling and dataset splitting.
- Model compilation and training.
- Optimizers, loss functions, and backpropagation.
- Regression versus classification.
- Model evaluation and visualization.
- Prediction on new input samples.

## Getting Started

### Prerequisites

- Python 3.10 or another Python version compatible with your installed TensorFlow release.
- Jupyter Notebook, VS Code, or Google Colab.
- Basic knowledge of Python and machine learning.

### Installation

Install the required packages in your Python environment:

```bash
python -m pip install tensorflow numpy pandas scikit-learn matplotlib seaborn jupyter
```

### Run the Projects

1. Clone or download this repository.
2. Open the repository in VS Code or Jupyter Notebook.
3. Ensure the NVIDIA dataset is available at the path specified in its notebook.
4. Open either notebook.
5. Execute the cells sequentially.
6. Review the model architecture, training output, evaluation metrics, and visualizations.

## Results and Evaluation

Each notebook calculates the appropriate evaluation metrics after model training.

- **NVIDIA Stock Prediction:** Evaluate numerical prediction errors and the R² score.
- **Student Pass/Fail Prediction:** Examine classification accuracy, predicted labels, and the confusion matrix.

Actual results should be documented after successful execution. No unverified performance figures are reported here.

## Limitations and Considerations

- Stock market behavior is affected by many external factors that historical features may not capture.
- Reliable stock forecasting should use chronological evaluation and compare predictions against suitable baselines.
- The student dataset is small and synthetic, so its performance metrics cannot establish real-world predictive ability.
- Model predictions depend on the quality and representativeness of the data used during training.

These projects are intended for educational purposes and should not be used as the sole basis for financial or academic decisions.

## Future Improvements

- Experiment with different ANN architectures and hyperparameters.
- Compare ANN performance with traditional machine learning models.
- Improve stock forecasting through time-aware feature engineering and chronological validation.
- Explore larger, representative datasets.
- Extend image-based learning with Convolutional Neural Networks (CNNs).
- Experiment with model saving, loading, and deployment.

## Acknowledgment

This repository represents my hands-on learning journey in Deep Learning, Artificial Neural Networks, and practical model development using Python.

If you find these projects useful for learning, feel free to explore the notebooks and experiment with the implementations.
