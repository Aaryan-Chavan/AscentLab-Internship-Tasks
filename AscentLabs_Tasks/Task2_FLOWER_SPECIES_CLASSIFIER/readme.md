# Task 2: Flower Species Classifier

This is my Task 2 submission for the Ascent Labs Data Science Internship. In this notebook, I used the Iris dataset from scikit-learn to train a basic classification model and check how well it predicts flower species on unseen test data.

**Google Colab Notebook:** [Open Notebook](https://colab.research.google.com/drive/166ToIId1GIMitjB2Ff3q_8jZMNHh0-3S?usp=sharing)

## Dataset

The dataset is loaded directly from `sklearn.datasets.load_iris`. It has 150 rows and 4 measurement columns in cm:

* sepal length
* sepal width
* petal length
* petal width

There are 50 flowers for each of the 3 species (`setosa`, `versicolor`, and `virginica`), so the classes are evenly balanced.

## What I did and what I found

1. **Exploration** I checked the species counts and plotted a pairplot coloured by species. Petal length and petal width separate the species much better than sepal measurements. Setosa sits completely on its own in the petal plots, while versicolor and virginica sit close together with a bit of overlap. Sepal measurements are mostly mixed across all three species.

2. **Train/test split** I split the data 80/20 using `test_size=0.2`, `random_state=42`, and `stratify=y`. That gives 120 rows for training and 30 rows kept aside for testing, with 10 flowers per species in the test set.

3. **Model training and evaluation** I trained a `LogisticRegression(max_iter=200)` model on the training set only and tested it on the 30 unseen flowers.

   * Test accuracy: **96.67%** (0.9667, or 29 out of 30 correct).
   * From the confusion matrix, all 10 setosa and all 10 virginica flowers were predicted correctly. The only mistake was 1 versicolor flower predicted as virginica, which matches the overlap seen in the pairplot.

4. **Comparing with another model and another split** I also tried `KNeighborsClassifier(n_neighbors=5)` on the same split (`random_state=42`), and it got **100%** (1.0, or 30/30). Since the test set only has 30 flowers, a 1-flower difference changes accuracy by about 3.3%, so one split isn't enough to say KNN is clearly better. When I changed `random_state` to `15`, Logistic Regression dropped to **93.33%** (28/30) and KNN dropped to **96.67%** (29/30), showing that the score shifts depending on which flowers land in the test set.

## Tools used

* Python 3
* Google Colab
* pandas, numpy, matplotlib, seaborn, scikit-learn