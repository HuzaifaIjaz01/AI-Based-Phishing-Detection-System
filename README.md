# AI-Based Phishing Detection System

## Project Overview

The **AI-Based Phishing Detection System** is a machine learning project designed to identify potentially malicious and phishing URLs.

The system analyzes URL characteristics using feature extraction techniques and a Random Forest machine learning classifier to predict whether a URL is legitimate or potentially phishing.

It also provides a simple web interface developed using Flask, allowing users to enter URLs and view prediction results.

## Features

- URL-based phishing detection.
- Automatic URL feature extraction.
- Random Forest machine learning classifier.
- Prediction of legitimate and phishing URLs.
- Prediction confidence display.
- Interactive web interface using Flask.
- Model evaluation using accuracy, precision, recall, and F1-score.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- Joblib
- HTML
- CSS

## Project Structure

```text
AI Phishing Detection/
│
├── dataset/
│   └── PhiUSIIL_Phishing_URL_Dataset.csv
│
├── Models/
│   ├── phishing_model.pkl
│   └── feature_names.pkl
│
├── static/
│
├── templates/
│   └── index.html
│
├── app.py
├── feature_extraction.py
├── train_model.py
├── requirements.txt
└── readme.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd "AI Phishing Detection"
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

## Dataset

This project uses the PhiUSIIL Phishing URL Dataset.

Download the dataset and place the CSV file inside the `dataset/` folder.

Dataset file:

`PhiUSIIL_Phishing_URL_Dataset.csv`

## Model Training

Run the following command to train the machine learning model:

```bash
python train_model.py
```

The trained model will be saved inside the `Models/` directory.

## Run the Web Application

Start the Flask application:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

Enter a URL to check whether it is predicted as legitimate or phishing.

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Actual performance results should be taken from the model training output.

## Disclaimer

This project is developed for educational and academic purposes. Predictions are based on machine learning and URL characteristics. They are not a guarantee that a website is safe or malicious.

## Author

Developed as an academic machine learning project.

**Project:** AI-Based Phishing Detection System

**Language:** Python
