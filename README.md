# CreditWise Loan System – Loan Approval Prediction

*A machine learning system to predict loan approval decisions using applicant financial and demographic data.*

---

## 📌 Table of Contents

* <a href="#overview">Overview</a>
* <a href="#problem-statement">Problem Statement</a>
* <a href="#dataset">Dataset</a>
* <a href="#tools--technologies">Tools & Technologies</a>
* <a href="#project-structure">Project Structure</a>
* <a href="#methods">Methods</a>
* <a href="#key-insights">Key Insights</a>
* <a href="#modeloutput">Model / Output</a>
* <a href="#how-to-run-this-project">How to Run this Project</a>
* <a href="#results--conclusion">Results & Conclusion</a>
* <a href="#future-work">Future Work</a>
* <a href="#author--contact">Author & Contact</a>

---

<h2 id="overview">Overview</h2>

The CreditWise Loan System is an end-to-end machine learning project designed to automate loan approval decisions. It analyzes applicant data and predicts whether a loan should be approved or rejected, improving decision speed, accuracy, and consistency.

---

<h2 id="problem-statement">Problem Statement</h2>

Traditional loan approval systems rely on manual verification, which is:

* Time-consuming
* Prone to human bias
* Inconsistent in decision-making

This leads to:

* Rejection of eligible applicants
* Approval of high-risk customers

The objective of this project is to build an intelligent system that can learn from historical data and assist in making reliable loan approval decisions.

---

<h2 id="dataset">Dataset</h2>

* File: `loan_approval_data.csv` *(not included in repository — added in .gitignore)*
* Total records: 1000
* Features include:

  * Applicant Income, Coapplicant Income
  * Credit Score, Loan Amount, Loan Term
  * Employment Status, Education, Gender
  * Savings, Collateral Value, DTI Ratio
* Target variable: `Loan_Approved` (Yes/No)

---

<h2 id="tools--technologies">Tools & Technologies</h2>

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Jupyter Notebook
* Git & GitHub

---

<h2 id="project-structure">Project Structure</h2>

```
CreditWiseLoanSystem/
│
├── CreditWise_Loan_System.ipynb   # Main notebook (EDA + ML pipeline)
├── README.md                      # Project documentation
├── .gitignore                     # Contains dataset exclusion
├── loan_approval_data.csv         # Dataset (ignored using .gitignore)
```

---

<h2 id="methods">Methods</h2>

**Data Preprocessing**

* Handled missing values using mean and most frequent strategies
* Removed irrelevant column (Applicant_ID)

**Feature Engineering**

* Created new features such as:

  * DTI Ratio squared
  * Credit Score squared

**Encoding**

* Label Encoding for categorical variables
* One-Hot Encoding for multi-category features

**Modeling**

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Naive Bayes

**Evaluation Metrics**

* Accuracy
* Precision
* Recall
* F1 Score

---

<h2 id="key-insights">Key Insights</h2>

* Credit Score is the most influential factor in loan approval
* Higher DTI Ratio negatively impacts approval chances
* Applicant Income has a moderate positive effect
* Dataset shows class imbalance (more rejections than approvals)
* Feature engineering improved model performance

---

<h2 id="modeloutput">Model / Output</h2>

Model performance comparison:

* Logistic Regression → Accuracy: 87.5%
* KNN → Accuracy: 77%
* Naive Bayes → Accuracy: 88%

After feature engineering:

* Naive Bayes achieved the best performance

  * Accuracy: 88.5%
  * Balanced Precision and Recall

Final Output:

* Predicts whether a loan application will be **Approved or Rejected**

---

<h2 id="how-to-run-this-project">How to Run this Project</h2>

1. Clone the repository:

```bash
git clone https://github.com/your-username/CreditWiseLoanSystem.git
```

2. Navigate to the folder:

```bash
cd CreditWiseLoanSystem
```

3. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Add dataset:

* Place `loan_approval_data.csv` inside the project folder

5. Run the notebook:

```bash
jupyter notebook
```

6. Open:

```
CreditWise_Loan_System.ipynb
```

---

<h2 id="results--conclusion">Results & Conclusion</h2>

The project successfully demonstrates how machine learning can automate loan approval decisions.
Among all models, Naive Bayes performed best, providing a good balance between precision and recall.

The system helps:

* Reduce manual effort
* Improve decision consistency
* Minimize financial risk

---

<h2 id="future-work">Future Work</h2>

* Deploy the model using Flask or Streamlit
* Apply hyperparameter tuning for optimization
* Use advanced models like Random Forest or XGBoost
* Integrate real-time loan processing system

---

<h2 id="author--contact">Author & Contact</h2>

**Kiran Daundkar**
AI/ML & Data Science Enthusiast

📧 Email: [kirandaundkar.career@gmail.com](mailto:kirandaundkar.career@gmail.com)
🔗 LinkedIn: linkedin.com/in/kirandaundkar04