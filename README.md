# Credit Card Fraud Detection Using LSTM Networks

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![LSTM](https://img.shields.io/badge/Model-LSTM-6F42C1)](https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A machine learning-based system for detecting potentially fraudulent credit card transactions using **Long Short-Term Memory (LSTM) neural networks**. The project combines deep learning with a Flask web application for transaction risk assessment and interactive prediction.

## Project Overview

Credit card fraud detection is a challenging classification problem because fraudulent transactions typically represent a small proportion of the available data.

This project explores an LSTM-based approach to identifying potentially fraudulent transactions and provides a web interface for submitting transaction information and viewing model predictions.

The system demonstrates the integration of a PyTorch-based neural network with a web application for fraud detection.

## Application Screenshots

### Fraud Detection Interface

![Fraud Detection Interface](assets/fraud-ui1.png)

*Web interface for submitting transaction information and requesting fraud predictions.*

### Prediction Results

![Fraud Prediction Results](assets/fraud-ui2.png)

*Example of the prediction output displayed by the application.*

## Key Features

- LSTM-based neural network for transaction classification
- Interactive web interface for transaction verification
- Analysis of transaction features to identify potential fraud
- Integration of PyTorch models with a Flask backend
- Support for displaying fraud prediction results
- Python-based data processing and model development

## Methodology

The system follows a machine learning workflow:

1. **Data Preparation:** Load and preprocess transaction data.
2. **Model Development:** Implement an LSTM neural network using PyTorch.
3. **Model Training:** Train the model to distinguish fraudulent and legitimate transactions.
4. **Prediction:** Use the trained model to classify transaction inputs.
5. **Application Integration:** Connect the model to a Flask application for interactive predictions.

### Model Architecture

The project uses a Long Short-Term Memory (LSTM) neural network, a recurrent neural network architecture designed to learn dependencies in sequential data.

LSTM networks use gating mechanisms to regulate the flow of information through their hidden states.

The suitability of an LSTM for fraud detection depends on how transaction sequences are constructed. In particular, meaningful temporal modelling requires ordered transaction histories rather than treating unrelated tabular features as time steps.

## Dataset

The project uses the **Credit Card Fraud Detection** dataset available on Kaggle.

[Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains European cardholder transactions recorded in September 2013.

It is widely used for evaluating fraud detection methods under class imbalance.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Model development and application logic |
| PyTorch | LSTM neural network implementation |
| scikit-learn | Machine learning preprocessing and evaluation |
| Pandas | Dataset handling |
| NumPy | Numerical operations |
| Flask | Web application backend |
| HTML/CSS | User interface |

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/sheikhbadar/credit-fraud-lstm.git
cd credit-fraud-lstm
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

Linux/macOS:

```bash
source venv/bin/activate
```

Windows:

```powershell
venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Train the Model

```bash
python model.py
```

### Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:5000
```

## Project Structure

```text
credit-fraud-lstm/
├── app.py
├── model.py
├── templates/
├── static/
├── assets/
│   ├── fraud-ui1.png
│   └── fraud-ui2.png
├── requirements.txt
└── README.md
```

## Evaluation Considerations

Because fraud detection involves imbalanced classification, useful evaluation measures include:

- Precision and recall for the fraud class
- F1-score
- Precision–recall AUC
- ROC AUC
- Confusion matrix

Evaluation results should be reported on held-out data before making claims about detection accuracy or practical reliability.

## Limitations and Future Work

The current project illustrates an LSTM-based approach to fraud detection. Potential future research directions include:

- Comparing LSTM models with logistic regression, random forests, and gradient-boosted trees
- Investigating class imbalance and threshold selection
- Evaluating probability calibration
- Modelling transaction sequences with temporal information
- Examining model interpretability and uncertainty
- Evaluating robustness under changing transaction distributions

These directions are proposed extensions rather than implemented capabilities.

## Contributing

Contributions and suggestions are welcome. Feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
