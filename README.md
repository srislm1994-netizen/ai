In this project, your goal is to **predict which telecom customers are likely to leave (churn)** using a strong machine-learning model like XGBoost. But that’s not enough — you must also clearly **explain WHY** those customers might leave.

To do this, you will use **SHAP**, a powerful tool that shows how each feature (like contract type, monthly charges, customer tenure, etc.) affects the model’s decision.

You will:

What you will do:

* Build a churn prediction model with **very good performance** (AUC of at least 0.85)
* Find out which features have the **biggest impact** on churn using SHAP plots
* Pick **three customers**:

  * One very likely to churn
  * One not likely to churn
  * One in-between
* Examine their SHAP results to explain why the model gives them that churn probability
* Look for **non-linear feature interactions**, like:

  > “When monthly charges go higher **and** tenure is low, churn risk rises sharply.”
* Use these insights to give **real business suggestions** to keep customers from leaving




