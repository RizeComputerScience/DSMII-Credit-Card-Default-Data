# Unit 3 Practice: Decision Trees and Random Forests

This folder contains practice notebooks for learning how to implement and compare Decision Trees and Random Forests for credit card default prediction.

## Dataset

**UCI Credit Card Dataset** (`data/UCI_Credit_Card.csv`)
- 30,000 credit card customers
- 23 features including payment history, demographics, and billing information
- Target: `default.payment.next.month` (1 = default, 0 = no default)
- Default rate: ~22%

## Files

### 1. `decision_tree.ipynb`
Introduction to Decision Trees for binary classification.

**What you'll learn:**
- Loading and preparing data for machine learning
- Creating a Decision Tree Classifier with scikit-learn
- Understanding key hyperparameters (`max_depth`, `min_samples_split`, `random_state`)
- Evaluating model performance with accuracy scores
- Extracting and interpreting feature importances
- Making predictions for new customers

**Key concepts:**
- Train/test split with stratification
- Model overfitting prevention
- Feature importance analysis

### 2. `random_forest.ipynb`
Advanced ensemble learning with Random Forests.

**What you'll learn:**
- Building a baseline Decision Tree for comparison
- Creating an optimized Random Forest with multiple hyperparameters
- Understanding ensemble methods (combining multiple trees)
- Adjusting prediction thresholds for better recall
- Comparing metrics: accuracy, precision, and recall
- Visualizing feature importances
- Comparing Decision Tree vs Random Forest performance

**Key concepts:**
- Ensemble learning
- Hyperparameter tuning (`n_estimators`, `max_features`, `class_weight`)
- Probability thresholds
- Model comparison and evaluation

## How to Run

### Prerequisites
Make sure you have the required libraries installed:

```bash
pip install pandas numpy scikit-learn matplotlib
```

### Running the Notebooks

1. **Open in Jupyter or VS Code**
   - Open the notebook files (`.ipynb`) in Jupyter Notebook, JupyterLab, or VS Code
   
2. **Run cells sequentially**
   - Start from the top and run each cell in order
   - Each cell builds on the previous ones
   
3. **Follow the instructions**
   - Read the markdown cells for guidance on what each step does
   - Modify parameters and experiment with different values

### Suggested Learning Path

1. **Start with `decision_tree.ipynb`**
   - Understand the basics of tree-based models
   - Learn how to evaluate a single model
   
2. **Move to `random_forest.ipynb`**
   - See how ensemble methods improve performance
   - Compare multiple models
   - Learn about different evaluation metrics

## Assignment Tips

- Run all cells in order before making modifications
- Experiment with different hyperparameter values
- Compare training vs test accuracy to detect overfitting
- Pay attention to feature importances - they tell a story about credit risk
- Use visualizations to better understand your results