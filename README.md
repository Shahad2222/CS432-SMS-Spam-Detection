
# CS432 – SMS Spam Detection

## Project Overview
This project develops a machine learning system to automatically classify incoming SMS messages into **Ham** (legitimate messages) or **Spam** (unwanted/promotional/fraudulent messages) using two classification algorithms: **Multinomial Naive Bayes** and **Logistic Regression**.

## Dataset
- **Name:** SMS Spam Collection Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
- **Size:** 5,572 SMS messages (`4,825` Ham and `747` Spam)
- **Columns:** `label` (`ham` / `spam`) and `message` (raw SMS text)

## Project Structure
- `SMS_Spam_Detection.ipynb` – Main Jupyter Notebook containing data loading, exploratory data analysis (EDA), preprocessing, model training, and evaluation.
- `SMSSpamCollection` / `sms+spam+collection.zip` – Dataset file used in the notebook.
- `README.md` – Project documentation and setup guide.

## How to Run
1. Clone or download this repository, or open `SMS_Spam_Detection.ipynb` directly in **Google Colab** or **Jupyter Notebook**.
2. Ensure the required Python libraries are installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
