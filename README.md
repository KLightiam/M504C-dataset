# Dataset Overview

## DESCRIPTION

This dataset provides a comprehensive look at the platform efficacy of **Handshake, LinkedIn, and Indeed** for entry-level job seekers.  

It contains **100,000 records** detailing:

- **Student demographics**: Major, University Tier, Region  
- **Academic performance**: GPA, Internships  
- **Application funnel tracking**:  
  - Applications Submitted → First Round → Second Round → Offer  

For students who secure an offer, the dataset also includes:

- Salary  
- Company Size  
- Role Relevance  

This dataset is ideal for:

- Exploratory Data Analysis (EDA)  
- Handling class imbalance  
- Building predictive models such as Logistic Regression, Random Forest, and XGBoost  

---

## USE CASES

### 1. Binary Classification (Predicting Job Offers)

**Goal**  
Predict the `Offer_Received` column based on a student’s academic background and application volume.

**Techniques**
- Logistic Regression  
- Random Forest  
- XGBoost  
- LightGBM  

**Challenge**  
Offers are significantly fewer than rejections, making this dataset ideal for practicing class imbalance techniques such as:
- SMOTE (Synthetic Minority Oversampling Technique)  
- Adjusting class weights  

---

### 2. Feature Importance & "Hidden Gatekeeper" Detection

**Goal**  
Identify what factors truly drive job offers:
- High GPA  
- Number of internships  
- Application volume  

**Techniques**
- SHAP values  
- Permutation Importance  

**Insight**  
Different platforms rely on different "gatekeepers":
- LinkedIn → heavily dependent on prior internships  
- Handshake → influenced by university size  

---

### 3. Multi-Target Regression (Predicting Offer Quality)

**Goal**  
For students who received offers, predict:
- `Offer_Salary`  
- `Role_Relevance`  

**Techniques**
- Linear Regression  
- Ridge/Lasso Regression  
- Support Vector Regression (SVR)  

**Insight**  
Analyze trade-offs:
- Does Indeed lead to lower salaries?  
- Does Handshake provide roles more aligned with a student's major?  

---

### 4. Clustering & Student Persona Generation (Unsupervised Learning)

**Goal**  
Group students into behavioral cohorts without using outcome variables.

**Techniques**
- K-Means Clustering  
- DBSCAN  
- PCA (Principal Component Analysis)  

**Insight**  
Identify personas such as:
- "The Handshake Small-School Specialist"  
- "The LinkedIn STEM High-Achiever"  
- "The Indeed Volume Grinder"  

---

### 5. Advanced EDA & Funnel Visualization

**Goal**  
Visualize the job search journey and hiring funnel.

**Techniques**
- Funnel charts  
- Sankey diagrams  
- Box plots  
- Seaborn / Plotly visualizations  

**Insight**  
Understand drop-offs in the hiring funnel:
- Applications Submitted → First Round  
- First Round → Second Round  
- Second Round → Offer  

Track how many applications are typically required to secure an offer across platforms.

---
