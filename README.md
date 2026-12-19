# Who do we approve? Credit scoring, end to end

Companion notebooks for **"Predictive Analytics in Fintech: Credit Scoring & Risk Models"**, a DataraFlow webinar by Anthony (Tony) Eneh, 19 December 2026.

You're the first data scientist at a Lagos digital lender, and the CEO asks: *who do we approve?* We follow one applicant, Emeka, from application to a decision you can defend. Three notebooks, each giving you a little less help than the one before:

| Round | Notebook | What you do |
|---|---|---|
| 1. Train | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tony-eneh/credit-scoring-101/blob/main/1_run_all.ipynb) `1_run_all.ipynb` | Click **Runtime > Run all**. See why 70% accuracy can lose money, then train logistic regression and gradient boosting. |
| 2. Measure and decide | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tony-eneh/credit-scoring-101/blob/main/2_fill_blanks.ipynb) `2_fill_blanks.ipynb` | Fill in the blanks: AUC, a cost-based cutoff, and decisions for Emeka and Funmi. A checker tells you if you're right. |
| 3. Explain and defend | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tony-eneh/credit-scoring-101/blob/main/3_write_it.ipynb) `3_write_it.ipynb` | Write it yourself: explain Funmi's decision with SHAP and draft her decline letter. Then the fairness check and what Nigerian rules expect. |

Each notebook runs on its own: the top part repeats what earlier rounds built.

## Run it
Click a badge. The data (the public German Credit dataset) loads in one line from OpenML.

Locally: `pip install scikit-learn pandas matplotlib shap`, then open a notebook in Jupyter.

## Take it home
Notebook 3 ends with three take-home tasks, each with less help than the one before. Write up what you find.

The lender is fictional. Regulatory notes are a summary, not legal advice.

MIT licensed.
