# Hyperparameter-Tuning

A Streamlit web application that demonstrates Hyperparameter Tuning using Scikit-Learn's `GridSearchCV`. This project allows users to interactively tune machine learning model parameters and evaluate model performance on popular datasets.

---

## Overview

Hyperparameter tuning is one of the most important steps in building high-performing machine learning models. Instead of manually testing different parameter combinations, this application automates the process using Grid Search and Cross-Validation.

The application provides a simple graphical interface where users can:

- Select a dataset
- Choose a machine learning algorithm
- Configure hyperparameters
- Run Grid Search
- View cross-validation results
- Identify the best model configuration

---

## Features

### Supported Datasets

#### Iris Plants Dataset
- 150 samples
- 4 features
- 3 target classes

#### Wine Recognition Dataset
- 178 samples
- 13 features
- 3 target classes

---

### Supported Algorithms

#### 1. Support Vector Machine (SVM)

Tune:
- Kernel Type
  - Linear
  - RBF
  - Polynomial
- Regularization Parameter (C)

---

#### 2. Random Forest Classifier

Tune:
- Number of Estimators
- Maximum Tree Depth

---

#### 3. Logistic Regression

Tune:
- Regularization Parameter (C)
- Penalty Type (L1 / L2)

---

### Cross Validation

Users can select the number of folds:

- 2-fold
- 3-fold
- 4-fold
- 5-fold

The application uses Scikit-Learn's `GridSearchCV` to evaluate all parameter combinations.

---

## Technologies Used

- Python
- Streamlit
- NumPy
- Pandas
- Scikit-Learn

---

## Project Structure

```text
Hyperparameter-Tuning/
│
├── app.py
├── requirements.txt
├── README.md
└── screenshots/
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/durga-prasad-45/Hyperparameter-Tuning.git

cd Hyperparameter-Tuning
```

### Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate environment:

#### Windows

```bash
venv\Scripts\activate
```

#### macOS/Linux

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## How It Works

### Step 1: Select Dataset

Choose either:

- Iris Plants Dataset
- Wine Recognition Dataset

---

### Step 2: Select Classifier

Choose one of:

- Random Forest
- SVM
- Logistic Regression

---

### Step 3: Configure Hyperparameters

The sidebar dynamically displays parameters based on the selected classifier.

Example:

For Random Forest:

```python
{
    'n_estimators': [5, 50, 100],
    'max_depth': [1, 10, 20]
}
```

For SVM:

```python
{
    'C': [1, 10, 20],
    'kernel': ['linear', 'rbf', 'poly']
}
```

---

### Step 4: Grid Search

The application performs:

```python
GridSearchCV(
    estimator=model,
    param_grid=parameters,
    cv=cv_count
)
```

All parameter combinations are evaluated using cross-validation.

---

### Step 5: View Results

The application displays:

- Fit Time
- Score Time
- Cross-Validation Scores
- Mean Test Score
- Parameter Combinations
- Best Score
- Best Parameters

---

## Example Output

```text
Best Score:
0.9733

Best Parameters:
{
    'C': 10,
    'kernel': 'rbf'
}
```

---

## Learning Objectives

This project helps users understand:

- Hyperparameter Tuning
- Grid Search
- Cross Validation
- Model Selection
- Performance Optimization
- Scikit-Learn Workflows
- Streamlit Application Development

---

## Future Enhancements

Possible improvements include:

- Add K-Nearest Neighbors (KNN)
- Add Decision Trees
- Add XGBoost
- Support RandomizedSearchCV
- Display Confusion Matrix
- Visualize Hyperparameter Performance
- Export Results as CSV
- Upload Custom Datasets

---

## Known Issues

### Logistic Regression

Some combinations of solver and penalty parameters may be incompatible.

For multiclass datasets such as Iris and Wine:

- `liblinear` does not support multinomial classification.
- Use `lbfgs` or `saga` solvers for multiclass problems.

---

## Screenshots

### Home Page

<img width="1440" height="813" alt="Screenshot 2026-06-02 at 4 04 54 PM" src="https://github.com/user-attachments/assets/65eeeb6b-3cbf-4d86-8565-ee9de4a32d7c" />
<img width="1440" height="818" alt="Screenshot 2026-06-02 at 4 05 33 PM" src="https://github.com/user-attachments/assets/e61d9768-de54-4adc-82a0-da23a440d57e" />
<img width="1440" height="811" alt="Screenshot 2026-06-02 at 4 05 52 PM" src="https://github.com/user-attachments/assets/ec30bf32-2377-41ec-b8f1-faacd4e7a240" />





---

## Author

**Durga Prasad**

GitHub:

:contentReference[oaicite:0]{index=0}

Project Repository:

:contentReference[oaicite:1]{index=1}

---

## License

This project is open-source and available under the MIT License.
