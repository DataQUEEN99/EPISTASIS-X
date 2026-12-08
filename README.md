# EPISTASIS-X
### AI-Powered Gene–Gene Interaction Discovery and Analysis

**Discovering hidden genetic interactions through machine learning, statistical analysis, and explainable AI.**

---

## Overview

EPISTASIS-X is a computational biology and machine learning project designed to explore potential interactions between genetic variants and their combined influence on biological outcomes.

Traditional genetic analysis often examines individual genetic features independently. However, biological outcomes can also be influenced by interactions between multiple genes.

EPISTASIS-X explores these relationships by combining statistical genetics, machine learning, feature engineering, and data visualization.

The project compares additive prediction models with pairwise interaction models to investigate whether incorporating gene–gene interactions improves predictive performance.

## Research Objective

The primary objectives are to:

- Identify potential gene–gene interaction patterns.
- Explore combined genetic effects beyond individual features.
- Compare additive and interaction-based ML models.
- Evaluate predictive performance using classification metrics.
- Identify influential interaction features.
- Interpret candidate interactions using statistical testing.

## Key Features

| Module | Description |
|---|---|
| Synthetic Data Generation | Generates genotype-like features for experimentation |
| Data Quality Analysis | Examines missing values, duplicates, and feature distributions |
| Interaction Engineering | Constructs pairwise gene interaction features |
| ML Model Comparison | Compares additive and interaction-based logistic regression |
| Model Evaluation | Calculates Accuracy, Precision, Recall, F1-score, and ROC-AUC |
| Feature Importance | Uses permutation importance to rank influential features |
| Statistical Screening | Performs interaction-term testing with FDR correction |
| Data Visualization | Generates correlation heatmaps, ROC curves, and interaction plots |
| Result Export | Saves datasets, model metrics, and interaction results as CSV files |

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Statistical Analysis:** SciPy, Statsmodels
- **Visualization:** Matplotlib, Seaborn
- **Development Environment:** Jupyter Notebook / Google Colab

## Project Architecture

```text
EPISTASIS-X/
│
├── EPISTASIS_X_Gene_Interaction_Analysis.ipynb
│
├── epistasis_x_outputs/
│   ├── synthetic_genotype_dataset.csv
│   ├── model_comparison.csv
│   ├── permutation_importance.csv
│   └── interaction_screening.csv
│
└── README.md
```

## Methodology

### 1. Data Generation
Creates a synthetic genotype-like dataset containing genetic features represented as dosage values (0, 1, and 2).

### 2. Data Preprocessing
Performs missing-value imputation and basic data quality checks.

### 3. Feature Engineering
Constructs pairwise interaction features using multiplication of genotype dosages.

For example:

`G2 × G3`

### 4. Machine Learning
Develops two logistic regression models:

- Additive model: uses individual genetic features.
- Interaction model: uses individual features and pairwise interaction terms.

### 5. Model Evaluation
Evaluates both models using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### 6. Explainability
Uses permutation feature importance to identify features that contribute to predictive performance.

### 7. Statistical Analysis
Fits logistic regression models for individual variant pairs and applies Benjamini–Hochberg false discovery rate correction.

## Installation

Clone the repository:

```bash
git clone https://github.com/DataQUEEN99/EPISTASIS-X.git
```

Navigate into the project:

```bash
cd EPISTASIS-X
```

Install dependencies:

```bash
pip install numpy pandas scipy scikit-learn statsmodels matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

`EPISTASIS_X_Gene_Interaction_Analysis.ipynb`

Run all notebook cells to reproduce the analysis.

Alternatively, upload the notebook to Google Colab.

## Output and Visualizations

The project generates:

- Genotype distribution plots
- Genetic feature correlation heatmaps
- Model performance comparison tables
- ROC curves
- Confusion matrices
- Permutation importance plots
- Gene–gene interaction screening results
- Genotype combination outcome heatmaps

## Dataset Sources for Future Extensions

The current notebook uses synthetic data. The following public resources can support future research extensions:

- [NCBI Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/)
- [GWAS Catalog](https://www.ebi.ac.uk/gwas/)
- [STRING Database](https://string-db.org/)
- [IntAct Molecular Interaction Database](https://www.ebi.ac.uk/intact/)

These databases contain different types of biological information and require appropriate data integration before analysis.

## Future Scope

- Integration of real genotype and phenotype datasets.
- Advanced interaction detection using XGBoost and ensemble learning.
- Population structure and covariate adjustment.
- Cross-validation and independent cohort validation.
- Gene interaction network visualization.
- Explainable AI using SHAP.
- Interactive Streamlit research dashboard.
- Cloud-based deployment for scalable analysis.

## Scientific Limitations

This project is an educational research prototype using synthetic data.

Its results do not demonstrate real biological gene interactions, establish causality, or provide clinical predictions.

Real-world genetic interaction studies require appropriate quality control, population structure adjustment, multiple-testing correction, sufficient statistical power, and independent replication.

## Author

**Khushi Kumari**

B.Sc. Bioinformatics | AI/ML | Computational Biology | Data Science

GitHub: [DataQUEEN99](https://github.com/DataQUEEN99)

---

**EPISTASIS-X — Exploring the hidden relationships behind genetic complexity.**
