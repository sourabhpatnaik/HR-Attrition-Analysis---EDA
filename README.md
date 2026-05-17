# 🧠 HR Analytics — Employee Attrition Analysis

A comprehensive Exploratory Data Analysis (EDA) project on the IBM HR Analytics Employee Attrition dataset, aimed at helping HR teams understand workforce trends and build data-driven retention strategies.

---

## 📌 Project Objective

As a **Data Analyst**, the goal of this project is to analyze employee attrition data and answer:

- Why are employees leaving the organization?
- What factors (salary, satisfaction, role, etc.) influence attrition?
- How can employee retention be improved?

---

## 📂 Dataset

- **Name:** WA_Fn-UseC_-HR-Employee-Attrition
- **Source:** [Google Sheets Link](https://docs.google.com/spreadsheets/d/1NDBfzP3CgNCGfRD0qOH5EtCZZVDeo9g2uNazVpF-90o/edit?usp=sharing)
- **Shape:** 1470 rows × 35 columns (32 after cleaning)
- **Target Variable:** `Attrition` (Yes / No)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas | Data manipulation |
| NumPy | Numerical analysis |
| Matplotlib | Visualizations |
| Seaborn | Statistical plots |
| Jupyter Notebook | Development environment |

---

## 📋 Project Structure

```
├── Hr_Data_Analysis.ipynb    # Main analysis notebook
├── HR_Dataset.csv            # Raw dataset
├── Cleaned_HrData.pkl        # Cleaned dataset (pickle)
└── README.md
```

---

## 🔄 Workflow

### Section 1 — Data Cleaning & Preparation

- **Data Understanding** — Checked dtypes, shape (1470 × 35), null values, duplicates
- **Data Type Correction** — Converted ordinal columns (`Education`, `JobSatisfaction`, `WorkLifeBalance`, etc.) to `category` dtype
- **Removed Irrelevant Columns** — Dropped `EmployeeCount`, `EmployeeNumber`, `StandardHours`
- **Categorical Cleaning** — Standardized `BusinessTravel` values (replaced `-` with `_`)
- **Outlier Analysis** — Boxplots across 14 numerical columns; all outliers retained as real HR data
- **Feature Engineering** — Created 4 new meaningful columns:

| Feature | Based On | Values |
|---|---|---|
| `SalaryCategory` | MonthlyIncome | Low / Medium / High |
| `ExperienceLevel` | TotalWorkingYears | Entry / Mid / Senior |
| `WorkLoadLevel` | OverTime + BusinessTravel | Low / Medium / High |
| `TenureRatio` | YearsAtCompany / TotalWorkingYears | Continuous (loyalty indicator) |

---

### Section 2 — Exploratory Data Analysis (EDA)

#### 2.1 Basic Analysis
- Total Employees: **1470**
- Employees Left: **237**
- **Overall Attrition Rate: 16.12%**

#### 2.2 Univariate Analysis
- Salary distribution is **right-skewed** — majority earn ₹2,000–₹6,000/month
- Most employees rate job satisfaction as **3 or 4** out of 4; however 38% fall in low satisfaction range

#### 2.3 Bivariate Analysis
- **Salary vs Attrition** — Employees who left had median salary ~₹3,500 vs ₹5,000 for those who stayed
- **Satisfaction vs Attrition** — Higher satisfaction = lower attrition (strong predictor)
- **Overtime vs Attrition** — Overtime employees are **3x more likely to leave**
- **Age vs Income Scatter** — Young (18–30) + low-income employees show highest attrition risk

#### 2.4 Multivariate Analysis (Correlation Heatmap)

**Strong Positive Correlations:**
- MonthlyIncome & TotalWorkingYears → `0.77`
- YearsAtCompany & YearsWithCurrManager → `0.77`
- Age & TotalWorkingYears → `0.68`

**Strong Negative Correlations:**
- NumCompaniesWorked & TenureRatio → `-0.52`

#### 2.5 Group-Based Analysis

| Segment | Attrition Rate |
|---|---|
| Sales Department | ~20.6% |
| HR Department | ~19.0% |
| R&D Department | ~13.8% |
| Low Salary | ~18.3% |
| Medium Salary | ~14.2% |
| High Salary | ~4.5% |
| Entry Level | ~18.9% |
| Mid Level | ~9.9% |
| Senior Level | ~7.1% |

#### 2.6 High-Risk Employee Identification
Employees matching: **Low Salary + Overtime + Low Satisfaction (≤2) + Entry Level**
- 86 employees identified
- **37 already left (43%)** — validation of the risk profile
- **49 still in company** — immediate HR attention required

---

### Section 3 — Key Insights

#### 🔑 Top Attrition Drivers

1. **Low Salary** — Low-paid employees leave **4x more** than high-paid
2. **Overtime** — Overtime employees leave **3x more** (~30.5% vs ~10.4%)
3. **Low Job Satisfaction** — Rating 1 has **22.8% attrition**
4. **Entry-Level Experience** — Freshers at **18.9% attrition**
5. **No Recent Promotion** — Employees with 0 years since promotion at **22.1% attrition**
6. **Sales Department** — Highest attrition at **20.6%**

#### 🎯 Employee Risk Segmentation

| Risk Group | Profile | Attrition Rate |
|---|---|---|
| 🔴 High Risk | Entry level + Low salary + Overtime + Low satisfaction | ~43% |
| 🟡 Medium Risk | Mid level + Medium salary + Occasional travel | ~9.9% |
| 🟢 Low Risk | Senior level + High salary + No overtime | ~7.1% |

---

## 💡 Business Recommendations

- **Salary Review** — Prioritize salary revision for low-income employees, especially in Sales
- **Overtime Policy** — Cap overtime hours; introduce compensatory benefits for overtime workers
- **Promotion Pipeline** — Create structured promotion timelines to prevent stagnation
- **Fresher Retention** — Design onboarding programs and mentorship for entry-level employees
- **HR Focus on Sales** — Sales has the highest attrition; targeted engagement programs needed
- **Immediate Action** — HR should proactively engage the 49 identified high-risk employees

---

## 📊 Visualizations Included

- Attrition Rate Pie Chart
- Salary Distribution Histogram
- Job Satisfaction Bar Plot
- Salary vs Attrition Box Plot
- Overtime vs Attrition Count Plot
- Age vs Monthly Income Scatter Plot
- Department-wise Attrition Count Plot
- Correlation Heatmap (20 numerical features)
- Salary Category & Experience Level Attrition Bar Plots

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook Hr_Data_Analysis.ipynb
```

---

## 👨‍💻 Author

**Sourabh Patnaik**
Data Science Student | Innomatics Research Labs

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
