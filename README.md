
# CS432 – SMS Spam Detection

## Project Overview
This project develops a machine learning system to automatically classify incoming SMS messages into **Ham** (legitimate messages) or **Spam** (unwanted/promotional/fraudulent messages) using two classification algorithms: **Multinomial Naive Bayes** and **Logistic Regression**.

## Dataset
- **Name:** SMS Spam Collection Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
- **Size:** 5,572 SMS messages (`4,825` Ham and `747` Spam)
- **Columns:** `label` (`ham` / `spam`) and `message` (raw SMS text)

## Project Structure
- AIProject.ipynb – Main Jupyter Notebook containing dataset loading, exploratory data analysis (EDA), preprocessing, model training, and evaluation.
- `naive_bayes_results.csv` – Multinomial Naive Bayes evaluation results (generated after running the notebook).
- `README.md` – Project documentation and setup guide.

## How to Run
- Clone or download this repository.
- Open AIProject.ipynb using Jupyter Notebook.
- Install the required Python libraries:
 ```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
- Ensure an active internet connection to allow the notebook to download the dataset from the UCI repository.
- Run all notebook cells sequentially.
