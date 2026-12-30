# ✈️ SkySatisfy – Airline Passenger Satisfaction Prediction using ANN

<p align="center">
  <b>Predicting Airline Passenger Satisfaction using Artificial Neural Networks</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Deep%20Learning-ANN-orange" />
  <img src="https://img.shields.io/badge/Framework-TensorFlow-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 📌 About the Project

SkySatisfy is a machine learning project that uses an Artificial Neural Network (ANN) to predict airline passenger satisfaction.

The project uses passenger details, travel information, service ratings and flight delay information to predict whether a passenger is satisfied or neutral/dissatisfied with their airline experience.

The main aim of this project is to understand how an ANN model can be built, trained and evaluated using a real-world dataset.

## 🎯 Problem Statement

Airline passenger satisfaction depends on several factors, such as seat comfort, inflight services, travel class, flight distance and delays.

The objective of this project is to build an Artificial Neural Network model that predicts passenger satisfaction based on the available passenger and flight-related information.

This is a **Binary Classification Problem** with two output categories:

- Satisfied
- Neutral or Dissatisfied

## 📂 Dataset

**Dataset Name:** Airline Passenger Satisfaction

**Source:** [Kaggle – Airline Passenger Satisfaction Dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)

The dataset contains information about passengers, their travel details and their ratings of different airline services.

### Dataset Files

| File | Description |
|---|---|
| `train.csv` | Used for model training and validation |
| `test.csv` | Used for final model evaluation |

### Features in the Dataset

Some of the important features include:

- Gender
- Customer Type
- Age
- Type of Travel
- Class
- Flight Distance
- Seat Comfort
- Inflight Wi-Fi Service
- Food and Drink
- Inflight Entertainment
- Leg Room Service
- Departure Delay
- Arrival Delay

**Target Variable:** `satisfaction`

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data handling and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Scikit-learn | Data preprocessing and evaluation |
| TensorFlow / Keras | Building and training ANN |
| Google Colab | Project development and execution |

## ⚙️ Project Workflow

The project was completed through the following steps:

### 1. Data Understanding
- Loaded the training and testing datasets.
- Checked the dataset shape, columns and data types.
- Checked missing values and duplicate records.
- Studied the target variable distribution.

### 2. Data Visualization
Created visualizations to understand the dataset:

- Passenger Satisfaction Count
- Passenger Age Distribution
- Satisfaction by Travel Class
- Correlation Heatmap

### 3. Data Cleaning and Preprocessing

The following steps were performed:

- Removed unnecessary identifier columns.
- Filled missing numerical values using the median.
- Filled missing categorical values using the most frequent value.
- Handled extreme numerical values using the IQR method.
- Converted categorical variables into numerical values using One-Hot Encoding.
- Scaled numerical features using StandardScaler.
- Divided the training data into training and validation sets.

### 4. ANN Model Building

A simple Artificial Neural Network was created using TensorFlow and Keras.

**Model Architecture**

| Layer | Configuration |
|---|---|
| Input Layer | Based on input features |
| Dense Layer 1 | 64 neurons, ReLU |
| Dropout | 20% |
| Dense Layer 2 | 32 neurons, ReLU |
| Dropout | 20% |
| Output Layer | 1 neuron, Sigmoid |

**Model Configuration**

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Maximum Epochs: 20
- Batch Size: 256
- Early Stopping: Used to monitor validation loss.

### 5. Model Training

The ANN model was trained using the training dataset.

A separate validation set was used to monitor model performance during training.

Early Stopping was applied to stop training when validation loss did not improve.

### 6. Model Evaluation

The model was evaluated using the separate test dataset.

The following evaluation metrics were used:

- Accuracy
- Precision
- Recall
- F1-Score

The following visualizations were also generated:

- Confusion Matrix
- Training vs Validation Accuracy
- Training vs Validation Loss

## 📊 Model Performance

The final model performance will be updated after completing the notebook execution.

| Evaluation Metric | Score |
|---|---|
| Accuracy | To be updated |
| Precision | To be updated |
| Recall | To be updated |
| F1-Score | To be updated |

*The scores will represent the actual results obtained from the test dataset.*

## 📁 Project Structure

```text
SkySatisfy-Airline-Passenger-Satisfaction/
│
├── Airline_Passenger_Satisfaction_ANN.ipynb
│
├── Project_Documentation.md
│
├── README.md
│
├── requirements.txt
│
├── .gitignore
│
└── outputs/
    └── airline_satisfaction_ann.keras
```

*The trained model and project documentation are generated after successfully running the notebook. The raw dataset files are downloaded separately from Kaggle.*

## 🚀 How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/SkySatisfy-Airline-Passenger-Satisfaction.git
```

**Step 2:** Open the project notebook in Google Colab.

**Step 3:** Download the dataset from Kaggle.

[Download Airline Passenger Satisfaction Dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)

**Step 4:** Upload `train.csv` and `test.csv` when prompted in the notebook.

**Step 5:** Run all the cells from beginning to end.

**Step 6:** Check the evaluation results and generated project documentation.

## 📌 Key Learnings

Through this project, I got practical experience with:

- Understanding and exploring a real-world dataset.
- Performing data cleaning and preprocessing.
- Creating visualizations using Matplotlib and Seaborn.
- Working with categorical and numerical features.
- Understanding ANN architecture and its working.
- Training a neural network using TensorFlow and Keras.
- Evaluating a classification model using different metrics.

## 🔮 Future Scope

- Experimenting with different ANN architectures.
- Improving model performance through hyperparameter tuning.
- Comparing ANN results with other classification algorithms.
- Developing a simple interface for passenger satisfaction prediction.

## 👩‍💻 Author

**Mrugakshi Harkare**

Electronics and Telecommunication Engineering

Interested in Data Analytics, Machine Learning and Deep Learning.

[GitHub](https://github.com/mrugakshiharkare)

---

<p align="center">
  ⭐ If you find this project interesting, feel free to explore the repository!
</p>
