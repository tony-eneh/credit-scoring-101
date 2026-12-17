# Who do we approve? Credit scoring, end to end

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tony-eneh/credit-scoring-101/blob/main/credit_scoring.ipynb)

Companion notebook for **"Predictive Analytics in Fintech: Credit Scoring & Risk Models"**, a DataraFlow webinar by Anthony (Tony) Eneh, 19 December 2026.

You're the first data scientist at a Lagos digital lender, and the CEO asks: *who do we approve?* The notebook follows one applicant, Emeka, from application to a decision you can defend:

1. **Frame** the problem: what default means and what each kind of mistake costs.
2. **Build** your first classifiers (logistic regression, gradient boosting) and see why 70% accuracy can lose money.
3. **Decide** with a cost-based cutoff, and check whether fancier models are worth it.
4. **Defend** the decision: reason codes, a fairness check, and what Nigerian rules expect.

## Run it
Click **Open in Colab**. No login, download or install needed: the data (the public German Credit dataset) loads in one line from OpenML.

Locally: `pip install scikit-learn pandas matplotlib`, then open `credit_scoring.ipynb` in Jupyter.

## Your turn
There is a "Your turn" cell in the Decide section that checks your answer, and three take-home tasks at the end, each with less help than the one before. Write up what you find.

The lender is fictional. Regulatory notes are a summary, not legal advice.

MIT licensed.
