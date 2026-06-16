# Car Evaluation Dataset Analysis

**MBAV 443M – Statistical Modeling and AI-Driven Analytics**

## Project Overview

This repository contains the submission files for Assignment 1 of the MBAV 443M course. The project analyzes the Car Evaluation dataset to understand the factors that influence car acceptability and to build machine learning models that classify cars into different acceptability categories.

The dataset classifies cars as:

* `unacc` – Unacceptable
* `acc` – Acceptable
* `good` – Good
* `vgood` – Very Good

The analysis focuses on six vehicle-related input features:

* Buying price
* Maintenance cost
* Number of doors
* Passenger capacity
* Luggage boot size
* Safety level

The target variable is `car_acceptability`.

## Problem Statement

In the automobile market, customer acceptability of a car is influenced by several factors such as buying price, maintenance cost, seating capacity, luggage space, and safety. However, these factors do not contribute equally to the final evaluation of a car.

The objective of this study is to identify which vehicle attributes most strongly influence car acceptability and to determine whether machine learning models can accurately classify cars into their correct acceptability categories. The analysis uses categorical data preprocessing, exploratory data analysis, visualization, and classification models to generate business-relevant insights.

## Dataset Description

The dataset contains:

* **Rows:** 1,728
* **Columns:** 7
* **Input features:** 6
* **Target variable:** 1

### Variables

| Column Name         | Description                        |
| ------------------- | ---------------------------------- |
| `buying_price`      | Buying price of the car            |
| `maintenance_cost`  | Estimated maintenance cost         |
| `doors`             | Number of doors                    |
| `persons`           | Passenger capacity                 |
| `lug_boot`          | Luggage boot size                  |
| `safety`            | Safety rating                      |
| `car_acceptability` | Final acceptability classification |

### Target Class Distribution

| Class   | Count |
| ------- | ----: |
| `unacc` |  1210 |
| `acc`   |   384 |
| `good`  |    69 |
| `vgood` |    65 |

The target variable is imbalanced, with the majority of cars classified as unacceptable.

## Methodology

The following steps were followed in the analysis:

1. Loaded and inspected the dataset.
2. Assigned meaningful column names to the dataset.
3. Checked for missing values, duplicate rows, and categorical distributions.
4. Conducted exploratory data analysis using visualizations.
5. Applied One-Hot Encoding to convert categorical variables into numerical format.
6. Split the dataset into training and testing sets using an 80:20 split.
7. Trained and compared three machine learning models:

   * Decision Tree Classifier
   * Random Forest Classifier
   * Logistic Regression
8. Evaluated model performance using:

   * Accuracy score
   * Classification report
   * Confusion matrix
9. Performed feature importance analysis to identify the most influential variables.

## Model Results

| Model               | Accuracy |
| ------------------- | -------: |
| Decision Tree       | 0.973988 |
| Random Forest       | 0.968208 |
| Logistic Regression | 0.901734 |

The **Decision Tree Classifier** was the best-performing model, achieving an accuracy of approximately **97.4%** on the test dataset.

## Key Findings

The most important original features influencing car acceptability were:

| Feature          | Total Importance |
| ---------------- | ---------------: |
| Safety           |         0.265617 |
| Persons          |         0.226316 |
| Buying Price     |         0.166781 |
| Maintenance Cost |         0.161123 |
| Luggage Boot     |         0.098853 |
| Doors            |         0.081310 |

The analysis shows that **safety** and **passenger capacity** are the strongest predictors of car acceptability. Price-related factors such as buying price and maintenance cost are also important, but they are less influential than safety and seating capacity.

## Visualizations Included

The project includes the following visual outputs:

* Class distribution chart
* Class percentage distribution chart
* Feature-wise distribution charts
* Model accuracy comparison chart
* Confusion matrix
* Feature importance chart
* Grouped feature importance chart

These visualizations support the interpretation of the dataset and help explain the performance of the machine learning models.

## Files Included

The repository contains the following deliverables:

| File                         | Description                                        |
| ---------------------------- | -------------------------------------------------- |
| `A1_2528706_Nareja.pdf`      | Final analytical report                            |
| `A1_2528706_Nareja.ipynb`    | Jupyter Notebook containing full analysis and code |
| `A1_2528706_Nareja_Data.csv` | Cleaned dataset used for the assignment            |
| `car_evaluation.csv`         | Original dataset used for the assignment           |
| `README.md`                  | Project overview and documentation                 |

## Tools and Libraries Used

The analysis was performed using Python in Google Colab.

Main libraries used:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

## How to Run the Notebook

1. Open the notebook file in Google Colab or Jupyter Notebook.
2. Upload the dataset file `car_evaluation.csv`.
3. Run all cells from top to bottom.
4. The notebook will generate:

   * Data summary
   * Visualizations
   * Model accuracy results
   * Confusion matrix
   * Feature importance outputs

## Conclusion

The study demonstrates that car acceptability can be predicted effectively using categorical vehicle attributes. Tree-based models, especially the Decision Tree Classifier, performed strongly because the dataset follows a rule-based classification structure.

The main business insight is that automobile acceptability depends most heavily on safety and passenger capacity, followed by buying price and maintenance cost. This suggests that automotive companies should prioritize safety standards and practical usability when designing and positioning vehicles for customers.

## Academic Integrity Note

AI assistance was used for coding support, structuring the analysis, and improving report clarity. All results, interpretations, and submitted files should be reviewed and understood by the student before final submission.
