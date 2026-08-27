# FinSight

**FinSight** is a personal finance management application that uses Machine Learning to automatically categorize transaction descriptions into predefined financial categories.

The project is developed as a monorepo and consists of a web application, backend services, and an AI/ML service for transaction classification.

---

## Project Overview

FinSight aims to simplify personal finance management by automatically identifying the category of a transaction based on its description.

For example:

| Transaction               | Predicted Category |
| ------------------------- | ------------------ |
| `Beli nasi goreng`        | `food`             |
| `Bayar uang sekolah adik` | `education`        |
| `Bayar tagihan listrik`   | `bills`            |
| `Transfer ke Budi`        | `transfer`         |
| `Beli tiket kereta`       | `transport`        |

The Machine Learning service processes the transaction text and returns the predicted financial category through an API.

---

## Machine Learning

The ML component is located in:

```text
apps/ai-service/
```

### Classification Approach

The project uses a supervised text classification pipeline:

```text
Transaction Text
       ↓
Text Preprocessing
       ↓
TF-IDF Vectorization
       ↓
LinearSVC Classifier
       ↓
Predicted Category
```

### Model

* **Algorithm:** Linear Support Vector Classification (LinearSVC)
* **Feature Extraction:** TF-IDF
* **Model Serialization:** Joblib
* **Programming Language:** Python
* **ML Framework:** scikit-learn

The model is trained using transaction descriptions and their corresponding financial categories.

---

## Transaction Categories

The current model supports 15 categories:

```text
shopping
investment
food
travel
loan
transfer
healthcare
education
bills
entertainment
topup
donation
transport
income
fees
```

---

## Dataset

The final training dataset is located at:

```text
apps/ai-service/data/final/merged_dataset.csv
```

The dataset contains transaction descriptions and their corresponding labels.

The project also includes a feedback dataset:

```text
apps/ai-service/data/final/feedback_dataset.csv
```

The feedback mechanism allows incorrect predictions to be corrected and incorporated into the retraining process.

---

## Model Evaluation

The latest model evaluation achieved:

```text
Accuracy: 96.79%
```

### Classification Performance

| Category      | Precision | Recall | F1-Score |
| ------------- | --------: | -----: | -------: |
| bills         |      0.93 |   1.00 |     0.96 |
| donation      |      1.00 |   1.00 |     1.00 |
| education     |      0.97 |   0.98 |     0.98 |
| entertainment |      0.98 |   0.98 |     0.98 |
| fees          |      1.00 |   1.00 |     1.00 |
| food          |      0.97 |   0.95 |     0.96 |
| healthcare    |      1.00 |   0.93 |     0.97 |
| income        |      1.00 |   0.95 |     0.97 |
| investment    |      0.96 |   0.96 |     0.96 |
| loan          |      1.00 |   0.97 |     0.99 |
| shopping      |      0.88 |   0.92 |     0.90 |
| topup         |      0.96 |   1.00 |     0.98 |
| transfer      |      1.00 |   0.99 |     0.99 |
| transport     |      0.98 |   0.91 |     0.94 |
| travel        |      0.97 |   1.00 |     0.98 |

The final evaluation was performed on **809 samples**.

Evaluation script:

```text
apps/ai-service/test_final_evaluation.py
```

---

## Feedback and Retraining

FinSight includes a feedback-based model improvement mechanism.

When a prediction is incorrect, the corrected category can be submitted as feedback.

Example:

```json
{
  "text": "Bayar uang sekolah adik",
  "predicted_label": "education",
  "corrected_label": "bills"
}
```

The feedback data can be incorporated into the training dataset and used for model retraining.

The retraining process compares the newly trained model with the previous model before deciding whether the updated model should be kept.

Current retraining components:

```text
apps/ai-service/app/ml/
├── dataset_updater.py
├── evaluator.py
├── model_manager.py
├── predictor.py
├── retrainer.py
└── trainer.py
```

---

## AI Service

The ML model is exposed through an API service.

Main service location:

```text
apps/ai-service/
```

### Health Check

```http
GET /api/v1/health
```

Example response:

```json
{
  "status": "healthy",
  "service": "ai-service",
  "version": "1.0.0"
}
```

### Transaction Prediction

```http
POST /api/v1/predict
```

Example request:

```json
{
  "text": "Beli nasi goreng"
}
```

Example response:

```json
{
  "text": "Beli nasi goreng",
  "predicted_label": "food"
}
```

### Feedback

```http
POST /api/v1/feedback
```

Example request:

```json
{
  "text": "Bayar uang sekolah adik",
  "predicted_label": "education",
  "corrected_label": "bills"
}
```

---

## Project Structure

```text
ML-Finsight/
│
├── apps/
│   ├── ai-service/
│   │   ├── app/
│   │   │   ├── ml/
│   │   │   │   ├── dataset_updater.py
│   │   │   │   ├── evaluator.py
│   │   │   │   ├── model_manager.py
│   │   │   │   ├── predictor.py
│   │   │   │   ├── retrainer.py
│   │   │   │   └── trainer.py
│   │   │   │
│   │   │   ├── routes/
│   │   │   │   ├── feedback.py
│   │   │   │   ├── health.py
│   │   │   │   └── predict.py
│   │   │   │
│   │   │   └── main.py
│   │   │
│   │   ├── data/
│   │   │   ├── raw/
│   │   │   ├── processed/
│   │   │   └── final/
│   │   │
│   │   ├── models/
│   │   │   ├── model.pkl
│   │   │   ├── vectorizer.pkl
│   │   │   └── label_encoder.pkl
│   │   │
│   │   ├── notebook/
│   │   ├── test/
│   │   ├── test_direct.py
│   │   ├── test_final_evaluation.py
│   │   ├── test_retrain.py
│   │   ├── requirements.txt
│   │   └── README.md
│   │
│   └── ...
│
├── packages/
├── .github/
├── docker-compose.yml
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── SETUP.md
└── README.md
```

---

## Technologies

### Machine Learning

* Python
* Pandas
* NumPy
* scikit-learn
* TF-IDF
* LinearSVC
* Joblib
* Jupyter Notebook

### Backend / API

* FastAPI
* Flask
* Uvicorn
* Pydantic

### Frontend / Monorepo

* Next.js
* React
* TypeScript
* pnpm
* Turborepo

### Development

* Git
* GitHub
* VS Code

---

## Local Setup

### Requirements

Recommended environment:

* Python 3.12+
* Node.js
* pnpm
* Git

### Clone Repository

```bash
git clone https://github.com/emorgency/ML-Finsight.git
cd ML-Finsight
```

### AI Service

Navigate to the AI service:

```bash
cd apps/ai-service
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Run AI Service

Start the API:

```bash
uvicorn app.main:app --reload --port 5000
```

The service will be available at:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/v1/health
```

---

## Testing

### Direct Prediction Test

```bash
python test_direct.py
```

### Model Evaluation

```bash
python test_final_evaluation.py
```

### Model Retraining

```bash
python test_retrain.py
```

---

## Development Workflow

The current ML development workflow is:

```text
Collect Dataset
      ↓
Data Cleaning
      ↓
Dataset Merging
      ↓
Feature Engineering
      ↓
TF-IDF Vectorization
      ↓
Model Training
      ↓
Model Evaluation
      ↓
API Prediction
      ↓
User Feedback
      ↓
Dataset Update
      ↓
Model Retraining
```

This workflow allows the model to be evaluated and improved based on corrected transaction classifications.

---

## Notebooks

The ML experimentation process is documented through Jupyter notebooks:

```text
apps/ai-service/notebook/
```

Available notebooks include:

```text
00_data_preprocessing_experiment.ipynb
01_data_understanding.ipynb
02_data_preprocessing.ipynb
03_merge_and_clean.ipynb
04_feature_engineering_and_training.ipynb
05_prediction_and_feedback.ipynb
06_Test_service.ipynb
```

These notebooks document the data preparation, training, prediction, and evaluation stages of the ML development process.

---

## Current Status

### Machine Learning

* [x] Transaction dataset preparation
* [x] Data preprocessing
* [x] Dataset merging
* [x] TF-IDF feature extraction
* [x] LinearSVC model training
* [x] Model evaluation
* [x] Transaction prediction API
* [x] Feedback mechanism
* [x] Feedback-based retraining
* [x] Model evaluation after retraining
* [x] GitHub repository integration

### Future Development

* [ ] Improve classification of ambiguous transaction descriptions
* [ ] Expand Indonesian transaction examples
* [ ] Add more automated model evaluation
* [ ] Integrate AI service with the complete FinSight application
* [ ] Deploy the AI service for production use
* [ ] Add monitoring for model performance

---

## Repository

GitHub:

https://github.com/emorgency/ML-Finsight

---

## Project Purpose

FinSight is developed as a financial technology project that combines web development and Machine Learning to provide automatic transaction categorization.

The ML component focuses on transforming unstructured transaction descriptions into structured financial categories, making transaction management and analysis easier for users.
