# Dry Bean Classification

This project focuses on the classification of different types of dry beans using various machine learning techniques.

## Dataset

The dataset used is the [Dry Bean Dataset](https://archive.ics.uci.edu/ml/datasets/Dry+Bean+Dataset) from the UCI Machine Learning Repository. It contains 13611 instances of dry beans, each described by 16 numerical features extracted from bean images, and labeled with one of 7 classes:

- Seker
- Barbunya
- Bombay
- Cali
- Horoz
- Sira
- Dermason

The dataset is included as `Dry_Bean_Dataset.csv`.

## Project Structure

- `dry_bean_classification.ipynb`: Main Jupyter notebook with all code, analysis, and results.
- `Dry_Bean_Dataset.csv`: The dataset used for training and evaluation.
- `requirements.txt`: List of required Python packages.

- `Relazione.pdf`: Project report (in Italian).

## Approach

The project workflow includes:

1. **Data Loading & Exploration**: Importing the dataset, checking for missing values, and exploring class distributions and feature statistics.
2. **Data Visualization**: Visualizing class distributions and feature relationships using Seaborn and Matplotlib.
3. **Preprocessing**: Feature scaling, label encoding, and dimensionality reduction (PCA).
4. **Modeling**:
   - Decision Tree Classifier
   - Support Vector Machine (SVM)
   - Neural Network (Keras Sequential)
5. **Evaluation**: Assessing models using accuracy, confusion matrices, classification reports, and ROC curves.

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Usage

Open and run the notebook `dry_bean_classification.ipynb` in Jupyter or VS Code. The notebook is organized in sections:

- Data loading and exploration
- Visualization
- Preprocessing
- Model training and evaluation

## Results

The models are compared based on their accuracy and classification metrics. The neural network achieves the highest accuracy, but all models provide valuable insights into the classification task.
