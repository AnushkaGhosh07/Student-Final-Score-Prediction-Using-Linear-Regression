# Student-Final-Score-Prediction-Using-Linear-Regression
A machine learning regression project that predicts students’ final scores using academic and lifestyle-related factors such as study hours, attendance, previous scores, sleep hours, gender, and completed assignments.
[README_Student_Final_Score_Prediction.md](https://github.com/user-attachments/files/36558617/README_Student_Final_Score_Prediction.md)
# Student Final Score Prediction Using Linear Regression

## Project Overview
This project uses **Linear Regression**, a supervised machine learning algorithm, to predict students' final academic scores based on selected academic and lifestyle-related factors.

The objective is to understand how variables such as study time, attendance, previous academic performance, sleep duration, and assignment completion relate to students' final scores, and to build a model that can estimate a student's final score.

## Dataset
- **Dataset name:** Student Academic Performance Dataset
- **File:** `anushka_linear_regression.xlsx`
- **Initial dataset size:** 2,000 student records
- **Initial columns:** 8

### Features
The model uses the following independent variables:
- `gender`
- `study_hours_per_day`
- `attendance_pct`
- `previous_score`
- `sleep_hours`
- `assignments_completed`

The target (dependent) variable is:
- `final_score`

`student_id` is an identifier and is not used as a model feature.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Imported the dataset and explored its structure.
2. Checked and handled missing values using median imputation for numerical columns and mode imputation for gender.
3. Standardized gender labels and encoded the gender variable numerically.
4. Checked for and removed duplicate records.
5. Identified and filtered outliers using the Interquartile Range (IQR) method.
6. Removed the `student_id` identifier column.
7. Performed exploratory data analysis using visualizations, including histograms, boxplots, scatterplots and a correlation heatmap.
8. Selected the independent variables and `final_score` as the target variable.
9. Split the data into training and testing sets using an 80:20 split.
10. Trained a Linear Regression model and evaluated its predictions.

## Model Evaluation
The notebook reports the following test-set results:

| Metric | Result |
|---|---:|
| R² Score | 0.92 |
| Mean Absolute Error (MAE) | 1.64 |
| Mean Squared Error (MSE) | 7.71 |

The R² score indicates that the model explains a substantial proportion of the variation in the test-set final scores. The MAE represents the average absolute prediction error in score units. MSE is calculated using squared errors, so its unit is squared score units and it should not be compared directly with MAE.

## Files in This Repository
- `Anushka_Ghosh_IBM_FINAL_PROJECT.ipynb` — notebook containing the Python code, analysis, visualizations and model evaluation.
- `anushka_linear_regression.xlsx` — dataset used in the notebook.
- `README.md` — project documentation.

## How to Run
1. Download or clone this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
4. Keep `anushka_linear_regression.xlsx` in the same folder as the notebook.
5. Open `Anushka_Ghosh_IBM_FINAL_PROJECT.ipynb` in Jupyter Notebook or Google Colab and run the cells.

## Note
The notebook creates a `StandardScaler`-transformed version of the predictors, but the final Linear Regression model is trained using the original, unscaled predictors. The reported metrics correspond to the model and preprocessing workflow implemented in the notebook.
