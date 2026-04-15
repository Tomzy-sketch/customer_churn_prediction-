# 🛒 Customer Churn Prediction — E-Commerce Intelligence System

> *"It costs 5x more to acquire a new customer than to retain an existing one."*  
> This project exists to solve that problem.

---

## 👨‍💻 About the Author

**Owoeye Tomiwa Ezekiel**  
AI/ML Engineer  
Passionate about building intelligent systems that solve real business problems.

---

## 📌 Project Overview

This project builds a **Machine Learning model that predicts which e-commerce customers are at risk of churning** — that is, stopping their purchases entirely. By identifying these customers early, businesses can take proactive retention actions such as targeted discounts, personalized outreach, or loyalty rewards — **before it's too late.**

---

## 💼 Why This Matters to Your Business

Customer churn is one of the most expensive problems in e-commerce. Every lost customer represents not just one lost sale, but a lifetime of lost revenue. This system gives your business:

- 🔍 **Early warning** — detect at-risk customers before they leave
- 💰 **Cost savings** — retaining customers is cheaper than acquiring new ones
- 🎯 **Actionable insights** — understand exactly what drives customers away
- 📊 **Data-driven decisions** — replace guesswork with machine learning

---

## 📂 Dataset

| Property | Detail |
|---|---|
| Source | Kaggle — E-Commerce Customer Dataset |
| Rows | 6,000 customers |
| Features | 14 behavioural attributes |
| Target | Churn (1 = churned, 0 = active) |
| Class Distribution | 279 churned / 5,721 active |

**Key Features Used:**
- `engagement_score` — how actively a customer interacts with the platform
- `browsing_frequency_per_week` — how often they visit
- `avg_order_value` — average spend per order
- `satisfaction_score` — customer satisfaction rating
- `cart_abandonment_rate` — frequency of abandoned carts
- `return_rate`, `total_orders`, `loyalty_member` and more

---

## ⚙️ Technical Approach

### 1. Data Preprocessing
- Created churn labels using business logic (inactive > 90 days = churned)
- Encoded categorical variables using `LabelEncoder`
- Removed non-predictive identifiers (`Customer_ID`)
- Removed data leakage columns (`days_since_last_purchase`)
- Applied `StandardScaler` for feature normalization

### 2. Model Training
- Algorithm: **Random Forest Classifier**
- 100 decision trees (n_estimators=100)
- 80/20 train-test split
- random_state=42 for reproducibility

### 3. Evaluation

| Metric | Score |
|---|---|
| Overall Accuracy | **98%** |
| Precision (Active) | 0.98 |
| Precision (Churned) | 0.83 |
| Recall (Churned) | 0.68 |
| F1-Score (Churned) | 0.75 |

### 4. Key Finding
> **Engagement score** is the single most powerful predictor of churn, followed by browsing frequency and average order value. Customers who disengage from the platform are the highest churn risk.

---

## 📊 Visualizations

### Confusion Matrix
Shows the breakdown of correct and incorrect predictions across both classes.

### Feature Importance Chart
Reveals which customer behaviours matter most in predicting churn — giving businesses clear targets for intervention.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | ML model & preprocessing |
| Matplotlib & Seaborn | Data visualization |
| Joblib | Model serialization |
| Jupyter Notebook | Development environment |

---

## 🚀 How to Run This Project

```bash
# 1. Clone the repository
git clone https://github.com/Tomzy-sketch/customer-churn-prediction.git

# 2. Navigate to the project folder
cd customer-churn-prediction

# 3. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn joblib

# 4. Open the notebook
jupyter notebook churn_prediction.ipynb
```

---

## 📁 Project Structure

```
customer-churn-prediction/
│
├── churn_prediction.ipynb     # Main notebook with full code
├── ecommerce_customer_features.csv  # Dataset
├── churn_model.pkl            # Saved trained model
└── README.md                  # Project documentation
```

---

## 🔮 Future Improvements

- Handle class imbalance using **SMOTE** oversampling
- Test additional algorithms (XGBoost, Neural Networks)
- Build an interactive **Streamlit dashboard** for live predictions
- Deploy model as a **REST API** for business integration

---

## 📬 Connect With Me

If you're a business looking to reduce customer churn or a recruiter looking for an ML engineer who builds real solutions — let's talk.

**Owoeye Tomiwa Ezekiel**  
📧 owoeyetomiwa356@gmail.com  
🔗 LinkedIn: https://www.linkedin.com/in/owoeye-tomiwa-7362362a8  
🐙 GitHub: https://github.com/Tomzy-sketch

---

*Built with purpose. Designed for impact.* 🚀
