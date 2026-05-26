# Road Accident Severity Prediction

This project explores a road accident dataset and builds machine learning models to predict accident severity. The work is organized in a single Jupyter notebook that covers data loading, cleaning, exploratory data analysis, feature encoding, model training, and performance comparison.

## Project Highlights

- Loads accident data from `Road.csv`
- Cleans missing values and standardizes categorical placeholders such as `na`
- Extracts `Hour_of_Day` from the `Time` column for time-based analysis
- Performs exploratory visualizations for severity, road surface conditions, casualty counts, driver age, and accident timing
- Compares three classification models:
  - Random Forest
  - Decision Tree
  - Logistic Regression

## Dataset

The notebook works with a tabular road accident dataset containing 12,316 rows and 32 columns before preprocessing. After cleaning, the notebook converts categorical values into numeric form for modeling and splits the data into train and test sets.

## Model Results

The notebook reports the following test accuracies:

| Model | Accuracy |
| --- | ---: |
| Random Forest | 0.8393 |
| Decision Tree | 0.7480 |
| Logistic Regression | 0.4399 |

Random Forest performs best among the evaluated models in the current notebook run.

## Repository Contents

- `Road_Accident_Prediction.ipynb` - main notebook with preprocessing, EDA, and classification
- `Road.csv` - expected dataset file used by the notebook
- `README.md` - project overview and usage instructions

## Requirements

Install the following Python packages:

- pandas
- numpy
- matplotlib
- seaborn
- wordcloud
- scikit-learn

Example installation:

```bash
pip install pandas numpy matplotlib seaborn wordcloud scikit-learn
```

## How To Run

1. Place `Road.csv` in the same folder as the notebook.
2. Open `Road_Accident_Prediction.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
3. Run the cells from top to bottom.
4. Review the generated charts, confusion matrices, and model comparison table.

## Workflow Summary

1. Load the dataset and inspect structure, missing values, and duplicates.
2. Clean the data by handling missing values and converting time information into a usable hour feature.
3. Encode categorical variables.
4. Split the data into training and testing sets.
5. Train and evaluate classification models.
6. Compare model accuracy and visualize the confusion matrices.

## Notes

- The notebook uses `class_weight='balanced'` for Random Forest, Decision Tree, and Logistic Regression to reduce bias toward majority classes.
- If you add new experiments or new datasets, update this README with the latest results and file names.