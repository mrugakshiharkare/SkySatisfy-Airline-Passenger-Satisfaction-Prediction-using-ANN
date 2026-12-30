# ✈️ Airline Satisfaction Predictor

### ANN-Based Passenger Satisfaction Classification

## 📌 About the Project

This project focuses on predicting airline passenger satisfaction using an Artificial Neural Network (ANN).

The model uses passenger details, travel information, service ratings and flight delay information to predict whether a passenger is satisfied or neutral/dissatisfied.

This project was completed as part of the ANN Capstone Project at Innomatics Research Labs.

## 🎯 Problem Statement

Airline passenger satisfaction depends on different factors such as seat comfort, inflight services, travel class, flight distance and delays.

The objective of this project is to build an Artificial Neural Network model that can predict passenger satisfaction based on these factors.

This is a **Binary Classification** problem.

The target variable is `satisfaction`, which contains two categories:
- Satisfied
- Neutral or dissatisfied

## 📂 Dataset

**Dataset Name:** Airline Passenger Satisfaction

**Source:** [Kaggle – Airline Passenger Satisfaction Dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)

The dataset contains information related to:

- Passenger details such as gender, age and customer type.
- Travel details such as travel class and flight distance.
- Inflight services such as Wi-Fi, seat comfort, food and entertainment.
- Departure and arrival delays.
- Overall passenger satisfaction.

The dataset contains two files:

| File | Records |
|---|---:|
| train.csv | 103,904 |
| test.csv | 25,976 |
| **Total** | **129,880** |

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## ⚙️ Project Workflow

### 1. Importing Libraries
Imported the required Python libraries for data handling, visualization, preprocessing and ANN model building.

### 2. Loading the Dataset
Loaded the training and testing datasets using Pandas.

### 3. Understanding the Dataset
Checked:
- Dataset shape
- Column names and data types
- Missing values
- Duplicate records
- Satisfaction category counts

### 4. Problem Statement
Defined the objective as predicting airline passenger satisfaction using an ANN model.

### 5. Exploratory Data Analysis (EDA)

Created the following visualizations:

- Passenger Satisfaction Count
- Passenger Age Distribution
- Satisfaction by Travel Class
- Correlation Heatmap

These visualizations helped in understanding the distribution of passenger data and the relationship between different numerical features.

### 6. Data Cleaning and Preprocessing

The following steps were performed:

- Removed unnecessary identifier columns.
- Handled missing numerical values using the median.
- Handled missing categorical values using the most frequent value.
- Handled extreme numerical values using the IQR method.
- Converted categorical variables into numerical values using One-Hot Encoding.
- Converted target categories into 0 and 1.
- Applied StandardScaler for feature scaling.
- Divided the training data into training and validation sets in an 80:20 ratio.

### 7. ANN Model Building

Built an Artificial Neural Network using TensorFlow and Keras.

**Model Architecture:**

| Layer | Configuration |
|---|---|
| Input Layer | Based on processed features |
| Hidden Layer 1 | 64 neurons, ReLU |
| Dropout | 20% |
| Hidden Layer 2 | 32 neurons, ReLU |
| Dropout | 20% |
| Output Layer | 1 neuron, Sigmoid |

**Model Compilation:**
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy

### 8. Model Training

Trained the ANN model using:
- Maximum Epochs: 20
- Batch Size: 256
- Early Stopping: Used to stop training when validation loss does not improve.

### 9. Model Evaluation

Evaluated the trained model using the testing dataset.

The following evaluation metrics were calculated:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | **0.9593 (95.93%)** |
| Precision | **0.9662 (96.62%)** |
| Recall | **0.9401 (94.01%)** |
| F1-Score | **0.9530 (95.30%)** |

Also generated:
- Classification Report
- Confusion Matrix
- Training and Validation Accuracy Graph
- Training and Validation Loss Graph

## 📊 Results

The ANN model achieved an accuracy of **95.93%** on the test dataset.

- Accuracy: 95.93%
- Precision: 96.62%
- Recall: 94.01%
- F1-Score: 95.30%

The results indicate that the model performed well in predicting passenger satisfaction.

The confusion matrix and training graphs were also used to understand the model's prediction performance.

## 📁 Project Structure

```text
Airline-Satisfaction-Predictor-ANN/
│
├── Airline_Passenger_Satisfaction_ANN.ipynb
│
├── README.md
│
├── requirements.txt
│
├── .gitignore
│
└── outputs/
    ├── airline_satisfaction_ann.keras
    └── Project_Documentation.md
```

*The outputs folder is created after successfully running the notebook. The dataset CSV files are downloaded separately from Kaggle.*

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Download the dataset from Kaggle.
4. Upload `train.csv` and `test.csv` when prompted.
5. Run the notebook cells one by one from beginning to end.
6. Check the model evaluation results.
7. Download the trained model and project documentation from the outputs folder.

## 📌 Conclusion

In this project, an Artificial Neural Network was built to predict airline passenger satisfaction.

The project covered data understanding, visualization, data cleaning, preprocessing, ANN model building, training and evaluation.

The final model achieved 95.93% accuracy on the testing dataset, showing good performance in predicting passenger satisfaction.

---

**Project:** Airline Satisfaction Predictor  
**Domain:** Deep Learning | Artificial Neural Networks  
**Project Type:** Binary Classification  
**Completed as part of:** ANN Capstone Project – Innomatics Research Labs
