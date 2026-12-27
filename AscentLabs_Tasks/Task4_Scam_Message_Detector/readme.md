# Scam Message Detector

This is my Task 4 project for the Ascent Labs Data Science Internship. The goal was to build a text classifier that tells scam SMS messages apart from safe ones, and to see why accuracy alone is misleading when the data is imbalanced.

Google Colab Notebook: [Open Notebook](https://colab.research.google.com/drive/1IMB3CriBM3peIGmVf9eeZR-SkwMfC2SG?usp=sharing)

## About the Dataset

The dataset (`scam_messages.csv`) has 6,065 text messages with 3 columns (`message_id`, `text`, and `label`). It mixes public SMS data with Indian-style bank, KYC, UPI, courier, and job texts.

The classes are imbalanced: 5,020 messages are safe (82.8%) and 1,045 are scam (17.2%). Reading through the samples, scams mostly mention blocked KYC, fake prizes, parcel fees, phone numbers, or links. Safe messages are mostly normal chats, except for 146 real bank alerts, EMI reminders, and Ola/Uber or Bank of Baroda OTP texts that share words like "otp", "bank", and "Rs" with scams.

## How I Built It

1. Text cleaning: I lowercased every message, replaced URLs (`http...` / `www...`) with the word `link`, and removed punctuation. I kept digits in the text because scams often have phone numbers, amounts, and time limits like "2 hours".
2. Train-test split and TF-IDF: I did a stratified 80/20 split first (4,852 train / 1,213 test) so both splits keep the 17.2% scam ratio. Then I fit `TfidfVectorizer` (5,000 features, 1-2 word n-grams) on the training text only and transformed the test text so nothing leaked in.
3. Models: I trained `MultinomialNB` and `LogisticRegression` (with `class_weight="balanced"` so it does not ignore the smaller scam class).

## Results on Test Data (1,213 Messages)

A dummy model that always predicts "safe" already gets 82.77% accuracy while catching 0 scams, so I focused on precision and recall for the scam class:

* MultinomialNB: 97.36% accuracy | 99.44% scam precision | 85.17% scam recall | 91.75% scam F1
* Logistic Regression (balanced): 98.10% accuracy | 93.87% scam precision | 95.22% scam recall | 94.54% scam F1

Balanced Logistic Regression caught 199 out of 209 scams, missed 10, and flagged 13 safe messages out of 1,004. Even though Naive Bayes had almost no false alarms, I went with Logistic Regression because letting a scam into someone's inbox is riskier than sending a safe text to spam.

The top scam clues learned by Logistic Regression were `link`, `call`, `rs`, `txt`, `to`, `text`, `your`, `free`, `stop`, and `contact`.

## Mistakes and Custom Check

* The 10 missed scams were mostly joke or chat-style messages without obvious KYC or link wording (like the police station toilet joke or "I've found your number again").
* The 13 safe messages flagged as scam were mostly very short texts that happened to use common spam words like "free", "stop", or "update" (for example, "Can... I'm free..." and "Yup next stop.").
* On 5 new messages I wrote myself, the model got all 5 right: it caught the fake SBI KYC link, KBC lucky draw, and customs parcel fee texts, while keeping a real HDFC Bank UPI OTP and a casual friend text as safe.

## Limits

The model only looks at raw text from this dataset. It does not check sender IDs or live links, so newer scam templates or regional/Hinglish messages not seen in training could still slip through.

## Tools Used

* Python 3
* Google Colab
* Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn