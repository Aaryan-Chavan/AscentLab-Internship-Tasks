# Scam Message Detector (SMS Text Classification)

This folder contains my work for **Task 4** of the **Ascent Labs Data Science Internship**. The goal of this project is to explore a dataset of 6,065 SMS messages, clean and convert raw text into numerical features, train text classifiers using Python and Scikit-learn, and evaluate them properly on an imbalanced dataset.

**Google Colab Notebook:** [View Public Notebook](https://colab.research.google.com/drive/1IMB3CriBM3peIGmVf9eeZR-SkwMfC2SG?usp=sharing)

## Dataset Overview

The dataset (`scam_messages.csv`) has **6,065 rows and 3 columns** (`message_id`, `text`, `label`), combining public SMS research data with Indian-style bank, KYC, UPI, courier, and job messages.

Before building any model, I checked the data quality and class balance:

* There are **0 missing values** and **0 duplicate messages**.
* The classes are imbalanced: **5,020 `safe` (82.77%)** vs. **1,045 `scam` (17.23%)**. Because of this, a dummy model that predicts "safe" every time already scores **82.77% accuracy** while catching **0% of scams**.
* To prevent data leakage, I ran a **stratified 80/20 train-test split** first (**4,852 train / 1,213 test**), keeping the 17.23% scam ratio in both splits, and fit a **TF-IDF vectorizer** (`ngram_range=(1, 2)`, `min_df=2`, `max_features=10000`) on the training text only.

## Key Observations

### 1. What Separates Scam Texts from Safe Texts

* **Message length:** Scams are noticeably longer on average (**129.5 characters / 21.5 words**) than safe messages (**71.8 characters / 14.4 words**).
* **Strong structural signals:** Scams pack far more digits (**93.21%** vs. **22.39%**), 10+ digit phone/reference numbers (**44.31%** vs. **0.82%**), URLs (**30.24%** vs. **0.24%**), and currency markers (**45.93%** vs. **3.82%**).
* **The tricky overlap:** **161 safe messages (3.21% of safe)** are genuine bank debit/credit alerts, UPI notifications, and OTPs that reuse words like `Rs`, `OTP`, and `account`—making them the main type of safe text that can confuse a filter.
* Instead of deleting numbers during cleaning, I lower-cased the text, stripped extra punctuation, kept short numbers, and replaced URLs, currency symbols (`£`, `$`, `₹`), and 10+ digit numbers with tags (`urltoken`, `currencytoken`, `phonetoken`).

### 2. Model Comparison on Test Data (1,213 Messages)

I trained and compared two text classifiers on the same held-out test set (**1,004 safe / 209 scam**):

* **Logistic Regression (`class_weight="balanced"`) (Best):** Accuracy = **98.60%** | Scam Precision = **96.60%** | Scam Recall = **95.22%** | Scam F1 = **95.90%**
* **Multinomial Naive Bayes:** Scam Precision = **100.00%** | Scam Recall = **87.08%**

While Naive Bayes had zero false alarms, it let **27 out of 209 scams** slip through. Balanced Logistic Regression caught **199 out of 209 scams** (cutting missed scams down to **10**) while flagging only **7 safe messages** out of 1,004. Since letting a scam into someone's inbox is riskier than sending a safe message to a spam folder, Balanced Logistic Regression is the better choice.

### 3. Where Errors Happen

* **Missed scams (10 False Negatives):** Mostly casual or joke-style scams with no links, phone numbers, or currency signs (for example, `MSG6007`).
* **Flagged safe messages (7 False Positives):** Either very short texts containing a trigger word (`MSG1169`: *"Can... I'm free..."*) or real bank/job alerts with amounts and long reference numbers (`MSG1636`: a genuine Union Bank Rs 14,900 refund alert).

### 4. Top Features & Custom Message Check

* The custom text tags became the strongest scam signals in Logistic Regression: `phonetoken`, `urltoken`, `currencytoken`, and `rs` ranked as the top four features.
* On **5 custom test messages** (a mix of scams and real texts), the model scored **5/5**—catching the fake SBI KYC link, KBC prize draw, and Amazon customs parcel scams while keeping both a casual friend text and a real HDFC Bank UPI OTP alert as `safe`.

## Tools Used

* Python 3
* Google Colaboratory
* Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn