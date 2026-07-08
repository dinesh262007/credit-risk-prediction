# Credit Risk Prediction

This project builds a Machine Learning model to predict the probability of loan defaults based on borrower characteristics. Using historical data, it identifies key risk factors and classifies applicants as high-risk or low-risk to aid in credit decision-making.

## Features

- **Data Preprocessing**: Handles missing values, encodes categorical variables, and scales numerical features.
- **Exploratory Data Analysis (EDA)**: Visualizations to explore feature relationships, correlations, and target class distributions.
- **Model Training**: Implements a **Random Forest Classifier** to model default probability.
- **Model Evaluation**: Assesses performance using metrics such as Accuracy, Confusion Matrix, Classification Report (Precision, Recall, F1-Score), and ROC-AUC curve.

## Tech Stack

- **Language**: Python
- **Libraries**: Scikit-Learn, Pandas, NumPy, Joblib
- **Visualization**: Matplotlib, Seaborn
- **Environment**: Jupyter Notebook

## Project Structure

- `data/` : Directory containing the raw datasets (e.g., `credit_risk_dataset.csv`).
- `notebooks/` : Contains the main Jupyter Notebook (`credit_risk.ipynb`) with data cleaning, EDA, model training, and evaluation steps.

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dinesh262007/credit-risk-prediction.git
   cd credit-risk-prediction
   ```

2. **Set up a virtual environment and activate it:**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install the required libraries:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the Jupyter Notebook environment:**
   ```bash
   jupyter notebook
   ```
   Open `notebooks/credit_risk.ipynb` and run the cells sequentially to see the analysis and results.