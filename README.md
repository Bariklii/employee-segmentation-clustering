# Project 6 – Employee Segmentation with Clustering

## 📌 Project Overview

This project focuses on **employee segmentation using unsupervised machine learning (clustering)** to help HR teams understand different employee profiles and design **targeted retention and engagement strategies**.

Instead of predicting who will resign, this project answers a different but equally important question:

> *Who are our employees, and how should we treat each group differently?*

The project builds on a clean HR dataset and translates clustering results into **actionable business insights**, making it suitable for **real-world HR decision-making**.

---

## 🎯 Business Objective

Employee attrition is costly, but not all employees leave for the same reason.

**Objective:**

* Segment employees into meaningful groups
* Identify risk profiles and organizational value per segment
* Provide tailored HR recommendations for each cluster

This enables HR teams to:

* Move from one-size-fits-all policies
* Toward **data-driven, targeted workforce strategies**

---

## 📊 Dataset

* **Type:** Public HR Employee Dataset
* **Granularity:** Individual employee records
* **Key Feature Groups:**

  * Job & environment satisfaction
  * Work-life balance
  * Overtime behavior
  * Compensation
  * Tenure & role maturity

Target variable is **not used**, as this is an **unsupervised learning project**.

---

## 🧼 Data Preprocessing

Steps performed:

* Feature selection (HR-relevant variables)
* Handling missing values
* Encoding categorical variables (e.g. `overtime_Yes`)
* Feature scaling using **StandardScaler**

Preprocessing ensures that all features contribute fairly to distance-based clustering.

---

## 🤖 Model & Methodology

**Algorithm Used:** KMeans Clustering

**Why KMeans?**

* Simple and interpretable
* Suitable for numerical, scaled HR features
* Commonly used for employee segmentation

**Model Selection:**

* Elbow Method
* Silhouette Score

The final model uses **k = 3 clusters**, balancing interpretability and separation quality.

---

## 📈 Visualization & Analysis
![Visualization PCA](models/plots/pca_visualization.png)
* **PCA (2D Projection)** used to visualize cluster separation
* Clear and distinct employee segments observed

Cluster profiles were analyzed using **cluster-wise feature averages** to ensure business interpretability.

---

## 🧩 Cluster Interpretation

### 🟣 Cluster 0 – Overworked Early-Career Employees

* Extremely high overtime
* Low income and short tenure
* Moderate satisfaction

**Risk Level:** Medium–High

📌 *Risk driven by workload imbalance and early-career pressure.*

---

### 🟢 Cluster 1 – Low Engagement / At-Risk Employees

* Low satisfaction and engagement
* Lowest tenure
* Weak organizational attachment

**Risk Level:** **Very High**

📌 *Highest priority for attrition prevention.*

---

### 🟡 Cluster 2 – Senior & Stable Employees

* High income
* Long tenure and role maturity
* Balanced work-life conditions

**Risk Level:** Low

📌 *Critical for organizational stability and knowledge retention.*

---

## 🚀 Business Insights

* Attrition risk is **not uniform across employees**
* Overtime is a risk factor, but **engagement matters just as much**
* Senior employees represent **high hidden replacement cost**

Clustering enables HR teams to allocate resources **where they matter most**.

---

## 🎯 HR Action Recommendations

### Cluster 0

* Reduce excessive overtime
* Improve workload distribution
* Clarify career paths

### Cluster 1

* Immediate engagement interventions
* Manager-led check-ins
* Early warning attrition monitoring

### Cluster 2

* Long-term retention programs
* Leadership development
* Mentoring & knowledge sharing

---

## 🧠 Strategic Takeaway

> Employee segmentation using clustering transforms raw HR data into actionable workforce intelligence, enabling proactive and targeted HR strategies.

---

## 📦 Project Structure

```
project_employee_segmentation/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   └── kmeans.pkl
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_clustering.ipynb
│   └── 04_business_insight.ipynb
│
├── src/
│
├── README.md
└── requirements.txt
```

---

## 👤 Author

**MUHAMMAD BARIKLY AL BARI**
Aspiring Data Analyst & Machine Learning Practitioner

---

⭐ *This project is designed to be recruiter-ready, combining technical rigor with real business impact.*
