# Task 5: Placement Predictor

This is my capstone project (Task 5) for the Ascent Labs Data Science Internship. I worked with a dataset of 1,500 final-year engineering students (`placement_profiles.csv`) to see which factors actually relate to campus placements, train a classifier, and test how placement chances change for a sample student profile.

Colab Notebook: [View Notebook](https://colab.research.google.com/drive/1V8tLecaEaQAzX-gS2UOg0JlX9ZN8X3NM?usp=sharing)

## About the Data

The dataset has 1,500 rows and 9 columns, with `placed` (Yes/No) as the target.

* 921 students (61.4%) got placed and 579 (38.6%) did not.
* Only `communication_score` had missing values (49 rows).
* Before modelling, I dropped `student_id` and the target columns from the features, turned `hostel_resident` into 0/1, and used `pd.get_dummies` on `branch` (`drop_first=True`), leaving 11 features.
* I did an 80/20 stratified split (1,200 train, 300 test), filled missing communication scores using the training median (5.8), and scaled the numeric columns with `StandardScaler` fit only on the training set.

## What I Found

### Exploring the Factors

* Placed students had higher average CGPA (7.68 vs 6.56) and communication scores (6.49 vs 5.03).
* Internships made a big difference: placement went from 39.2% with 0 internships to 64.9% with 1, 82.3% with 2, and 96.8% with 3.
* Backlogs hurt placement chances sharply, dropping from 71.9% at 0 backlogs to 52.7% at 1, 32.8% at 2, and 12.8% at 3.
* Hostel status made almost no difference (61.8% for hostel residents vs 61.0% for day scholars). Branch placement rates were also fairly close (58.0% to 65.7%), and projects did not show a clean upward trend.

### Model Results (300 Test Students)

* Logistic Regression: 82.3% test accuracy (82.1% train). It caught 88% of placed students and 74% of not-placed students (30 false positives, 23 false negatives).
* Random Forest (default): 79.0% test accuracy, but 99.9% on train, so it overfit badly.

I used Logistic Regression for the rest of the analysis because it generalized better and its coefficients are easy to read.

### Feature Importance

Both models ranked the exact same four features at the top:

1. `cgpa` (LR coef: 1.222, RF importance: 0.380)
2. `communication_score` (LR coef: 1.039, RF importance: 0.280)
3. `internships` (LR coef: 0.806, RF importance: 0.099)
4. `backlogs` (LR coef: -0.538, RF importance: 0.072)

What surprised me most was that `projects` ended up with a tiny coefficient (0.034) once the top four features were included, and `hostel_resident` barely mattered at all (0.027).

### Testing a New Student Profile

For a sample Computer Science student (7.4 CGPA, 1 internship, 2 projects, 6.5 communication, 0 backlogs, hostel resident), Logistic Regression predicted an 88.1% chance of placement. Changing one thing at a time:

* Internships 1 -> 2: 94.8%
* Communication 6.5 -> 7.5: 93.3%
* CGPA 7.4 -> 7.9: 93.1%
* Projects 2 -> 3: 88.4%
* Hostel Yes -> No: 87.8%
* Branch CS -> Mechanical: 81.6%
* Backlogs 0 -> 1: 79.9%

## Limitations

The model still gets around 18% of test cases wrong, and it misses not-placed students more often than placed ones. Real placements also depend on coding tests, interview performance, project depth, and hiring conditions, none of which are in this dataset. These results only show associations in past data, not guaranteed causes.

## Tools Used

* Python, Google Colab
* pandas, numpy, matplotlib, seaborn, scikit-learn