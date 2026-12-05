# Placement Predictor (Student Profiles Dataset)

This folder contains my work for **Task 5 (Capstone)** of the **Ascent Labs Data Science Internship**. The goal of this project is to explore a dataset of 1,500 final-year student profiles, find out which factors are actually linked to campus placement, train classification models using Python and Scikit-learn, and test how placement probabilities change for a new student profile.

**Google Colab Notebook:** [View Public Notebook](https://colab.research.google.com/drive/1V8tLecaEaQAzX-gS2UOg0JlX9ZN8X3NM?usp=sharing)

## Dataset Overview

The dataset (`placement_profiles.csv`) has **1,500 rows and 9 columns** covering final-year engineering student profiles, with `placed` (**Yes / No**) as the target column.

Before training any model, I checked the data quality and class balance:

* Out of 1,500 students, **921 (61.4%)** got placed and **579 (38.6%)** did not.

* Only one column has missing values: `communication_score` (**49 rows, 3.3%**).

* I dropped `student_id` and target columns from the features, converted `hostel_resident` to binary (0/1), and used **One-Hot Encoding** for `branch`, giving **11 features** in total.

* After an **80/20 stratified train-test split** (**1,200 train / 300 test**), I filled missing communication scores using the **training median (5.8)** and applied **StandardScaler** to numeric features using training data only to prevent data leakage.

## Key Observations

### 1. What Affects Placement Most

* **CGPA and communication skills** show the clearest gap between outcomes: placed students average a **7.68 CGPA** (vs **6.56** for not placed) and a **6.49 communication score** (vs **5.03**).

* **Internships** give a massive lift—placement jumps from **39.2%** with 0 internships to **64.9%** with 1, **82.3%** with 2, and **96.8%** with 3.

* **Backlogs** pull placement down sharply—students with 0 backlogs get placed at **71.9%**, compared to **52.7%** with 1 backlog and just **12.8%** with 3.

* **Hostel status** makes almost no difference (**61.8%** for hostel residents vs **61.0%** for day scholars), and **branch** rates stay tightly clustered between **58.0%** (Electronics) and **65.7%** (Computer Science).

### 2. Model Comparison on Test Data (300 Students)

I trained and compared two classifiers on the exact same test set:

* **Logistic Regression (Best):** Test Accuracy = **82.3%** | Train Accuracy = **82.1%** | ROC-AUC = **0.8962**

* **Random Forest Classifier:** Test Accuracy = **81.0%** | Train Accuracy = **90.4%** | ROC-AUC = **0.8924**

Logistic Regression generalized cleanly with zero signs of overfitting, catching **88%** of placed students and **74%** of not-placed students. Random Forest showed mild overfitting on the training set (90.4% train vs 81.0% test).

### 3. Feature Importance & What Surprised Me

* Both models ranked the exact same **top four factors**, matching my Step 1 charts:

  * `cgpa` (LR coef: **+1.222** | RF importance: **0.402**)

  * `communication_score` (LR coef: **+1.039** | RF importance: **0.271**)

  * `internships` (LR coef: **+0.806** | RF importance: **0.119**)

  * `backlogs` (LR coef: **-0.538** | RF importance: **0.088**)

* **What surprised me:** `hostel_resident` ranked dead last in Logistic Regression (**+0.027**), and `projects`—which looked mildly positive on its own—dropped to near zero (**+0.034**) once the top four factors were accounted for.

### 4. Sample Student Prediction & What-If Analysis

Testing a made-up **Computer Science student (7.4 CGPA, 1 internship, 2 projects, 6.5 communication, 0 backlogs, hostel resident)** with Logistic Regression:

* **Base profile:** **88.1%** chance of placement

* **Adding 1 more internship:** **94.8%** (**+6.8 pp**)

* **Improving communication by +1.0 (to 7.5):** **93.3%** (**+5.3 pp**)

* **Raising CGPA by +0.5 (to 7.9):** **93.1%** (**+5.0 pp**)

* **Adding 1 backlog:** **79.9%** (**-8.2 pp**)

* **Switching branch to Mechanical:** **81.6%** (**-6.5 pp**)

* **Adding a 3rd project or moving out of the hostel:** **88.4% (+0.3 pp)** and **87.8% (-0.3 pp)**—barely any movement.

### 5. Limitations

Even at **82.3% accuracy**, roughly **18%** of outcomes remain unexplained. Real campus placements also depend on coding tests, interview performance, project depth, and hiring market conditions—none of which are in this dataset. Also, these results only show statistical **association** in past data, not direct causation.

## Tools Used

* Python 3

* Google Colaboratory

* Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn