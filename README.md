# Fraud Detection using Machine Learning

A machine learning project that detects fraudulent financial transactions using transaction details such as transaction type, amount, sender balance, and receiver balance.

The model achieves **94% accuracy** and is deployed with a simple **Streamlit web app** for real-time fraud prediction.

## Features

- Fraud detection using ML classification
- Streamlit-based prediction app
- Trained on transaction data from `FraudData.csv`
- Uses a saved ML pipeline: `fraud_detection_pipeline.pkl`
- Predicts whether a transaction is fraudulent or not

## Tech Stack

- Python
- Pandas
- Scikit-learn
- Joblib
- Streamlit
- Jupyter Notebook

## Project Structure

```bash
.
├── FraudData.csv
├── FraudDetect.ipynb
├── fraud_detection.py
├── fraud_detection_pipeline.pkl
└── README.md
```

## How to Run

Install dependencies:
```
pip install pandas scikit-learn joblib streamlit
```

Run the Streamlit app:
```
streamlit run fraud_detection.py
```
## Model Performance

The trained machine learning model achieved:
```
Accuracy: 94%
```

## Input Features

### The app takes the following inputs: 

- Transaction Type
- Amount
- Old Balance of Sender
- New Balance of Sender
- Old Balance of Receiver
- New Balance of Receiver
- Output

### The app predicts whether the transaction is:

- Fraudulent
- Not Fraudulent

# About

This project demonstrates how machine learning can be used to identify suspicious financial transactions and help reduce fraud risk through automated prediction. 
