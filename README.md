# Body Performance Analysis & Artificial Neural Network

**An Artificial Neural Network (ANN) Classification Project | Advanced Artificial Neural Networks**

## 1. Project Overview

This project was developed as part of the **Advanced Artificial Neural Networks** course. It focuses on analyzing physical fitness data and predicting individuals' body performance categories using an Artificial Neural Network (ANN).

The project includes data cleaning, exploratory data analysis (EDA), statistical analysis, data visualization, and multi-class classification. A neural network model was developed using TensorFlow and Keras to classify individuals into four performance categories: A, B, C, and D.

## 2. Dataset

- **Source:** [Kaggle – Body Performance Data](https://www.kaggle.com/datasets/kukuroo3/body-performance-data)
- **Original Records:** 13,393
- **Input Features:** 11
- **Target Variable:** Body Performance Class (A, B, C, D)
- **Cleaned Records:** 13,392

The dataset contains physical measurements and fitness test results, including:

- Age and gender
- Height and weight
- Body fat percentage
- Systolic and diastolic blood pressure
- Grip force
- Sit-and-bend flexibility test
- Sit-ups count
- Standing broad jump

## 3. Methodology

The project follows these main steps:

1. **Data Cleaning:** Identifying invalid measurements, handling missing values, removing duplicate records, and encoding categorical variables.
2. **Exploratory Data Analysis (EDA):** Examining statistical distributions and relationships between physical characteristics and performance categories.
3. **Data Visualization:** Using histograms, box plots, scatter plots, heatmaps, violin plots, and correlation matrices.
4. **Outlier Analysis:** Applying the Interquartile Range (IQR) method and domain knowledge to identify potential outliers.
5. **Feature Preparation:** Selecting input features and applying Z-score standardization using StandardScaler.
6. **Model Development:** Building and training a multi-class Artificial Neural Network.
7. **Model Evaluation:** Measuring classification performance using accuracy, confusion matrix, precision, recall, and F1-score.
8. **Model Comparison:** Comparing the ANN model with Logistic Regression.

## 4. Artificial Neural Network Architecture

The model was implemented using TensorFlow and Keras with a Sequential architecture.

| Layer | Neurons | Activation Function |
|---|---:|---|
| Hidden Layer 1 | 64 | ReLU |
| Hidden Layer 2 | 32 | ReLU |
| Output Layer | 4 | Softmax |

**Model Configuration:**

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 25
- Batch Size: 32
- Train-Test Split: 80% / 20%
- Validation Split: 20%
- Total Trainable Parameters: 3,044

Standardization parameters were learned exclusively from the training data to prevent data leakage.

## 5. Model Results

The ANN model achieved **75% test accuracy** on previously unseen data.

| Evaluation Metric | Result |
|---|---:|
| ANN Test Accuracy | 75.0% |
| Logistic Regression Accuracy | 62.6% |
| ANN Trainable Parameters | 3,044 |
| Correct Test Predictions | 2,008 / 2,679 |

### Classification Performance

- **Class A:** High recall (0.91).
- **Class B:** The most challenging class to predict (F1-score: 0.63).
- **Class C:** Frequently confused with Class B.
- **Class D:** Best overall classification performance (F1-score: 0.86).

The ANN outperformed Logistic Regression by approximately 12.4 percentage points, demonstrating its ability to learn nonlinear relationships between input features.

## 6. Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## 7. Repository Structure

```text
Body-Performance/
│
├── Body_Performance_Analysis_AIModel.ipynb
├── bodyPerformance.csv
└── README.md
```

## 8. How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Body-Performance.git
```

2. Navigate to the project directory:

```bash
cd Body-Performance
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn tensorflow jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Body_Performance_Analysis_AIModel.ipynb` and run the cells sequentially.

## 9. Key Learning Outcomes

- Data preprocessing and exploratory data analysis.
- Statistical analysis and data visualization.
- Designing and training Artificial Neural Networks.
- Understanding forward propagation and backpropagation.
- Applying ReLU and Softmax activation functions.
- Model evaluation and performance comparison.
- Understanding overfitting and data leakage.

---

**Course:** Advanced Artificial Neural Networks  
**Project:** Body Performance Classification  
**Model:** Artificial Neural Network (ANN)
