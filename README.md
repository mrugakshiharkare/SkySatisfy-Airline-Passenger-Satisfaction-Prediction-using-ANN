# Airline Passenger Satisfaction Prediction using ANN

An ANN binary-classification capstone project using the Kaggle Airline Passenger Satisfaction dataset.

## Dataset
Download `train.csv` and `test.csv` from:
https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

Place both files in the notebook working directory. The dataset contains passenger demographics, travel details, service ratings, delays, and the satisfaction target.

## Run
Recommended: open `Airline_Passenger_Satisfaction_ANN.ipynb` in Google Colab and run all cells. Upload both CSV files when prompted.

## Workflow
1. Understand dataset and target
2. Define binary-classification problem
3. EDA and visualizations
4. Cleaning and preprocessing
5. ANN architecture and training
6. Evaluation using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrix
7. Auto-generate project documentation

## Important
- The provided test file is kept separate for final evaluation.
- Identifier columns (`id`, `Unnamed: 0`) are excluded from model inputs.
- Missing values are imputed inside the preprocessing pipeline.
- Genuine extreme delay values are retained; they are not blindly deleted as outliers.
- Generated documentation contains actual run metrics. Add your chart observations before submission.
- Do not commit dataset CSVs unless the Kaggle dataset licence permits redistribution.

## Repository structure
```text
Airline-Passenger-Satisfaction-ANN/
├── Airline_Passenger_Satisfaction_ANN.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── (place train.csv and test.csv here locally; not committed)
└── outputs/
    └── (generated plots, model, and documentation)
```
