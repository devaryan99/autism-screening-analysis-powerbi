# 🧠 Autism Analysis Dashboard — Power BI Project

> **Student:** Aryan Dev | **Roll No:** 23051900 | **Course:** Power BI | **University:** KIIT University

---

## 📌 Project Overview

An interactive **Power BI Dashboard** for analyzing Autism Spectrum Disorder (ASD) patterns in an adult population. The dashboard provides actionable insights across demographics including gender, age group, country, and ethnicity, helping identify trends in ASD screening outcomes.

The project was built using **Microsoft Power BI Desktop** with a real-world clinical dataset of **418 adult patients** screened for ASD using the AQ-10 (Autism Quotient) screening instrument.

---

## 📁 Project Structure

```
AutismAnalysisDashboard/
│
├── Autism Analysis Dashboard.pbix     # Main Power BI report file
├── Autism Analysis Dashboard.png      # Dashboard screenshot
└── Autism-Adult-Data.csv              # Source dataset (418 records, 21 features)
```

---

## 📊 Dashboard Preview

![Autism Analysis Dashboard](Autism%20Analysis%20Dashboard.png)

---

## 📂 Dataset Description

| Attribute | Details |
|-----------|---------|
| **File** | `Autism-Adult-Data.csv` |
| **Records** | 418 patients |
| **Features** | 21 columns |
| **Target Variable** | `Class/ASD` (YES / NO) |
| **ASD Positive** | 177 cases (42.34%) |
| **ASD Negative** | 241 cases (57.66%) |
| **Age Group** | Adults (18+) |
| **Gender** | Male: 222 | Female: 196 |

### Key Columns

| Column | Description |
|--------|-------------|
| `A1_Score` – `A10_Score` | AQ-10 behavioral screening responses (0 or 1) |
| `age` | Patient age in years |
| `gender` | m (Male) / f (Female) |
| `ethnicity` | Ethnic background |
| `jaundice` | Jaundice at birth (yes/no) |
| `autism` | Family history of autism (yes/no) |
| `country_of_res` | Country of residence |
| `result` | Total AQ-10 score (0–10) |
| `Class/ASD` | Final diagnosis label (YES/NO) |

---

## 📈 Dashboard Visuals

| Visual | Type | Insight |
|--------|------|---------|
| Total Patients | KPI Card | 417 patients displayed |
| Autism Cases | KPI Card | 177 diagnosed with ASD |
| Autism % | KPI Card | 42.45% overall prevalence |
| Cases by Gender | Clustered Bar Chart | Male vs Female ASD comparison |
| ASD Overview | Donut Chart | Overall YES/NO split |
| Cases by Country | Horizontal Bar Chart | Top countries by ASD count |
| Cases by Age Group | Column Chart | ASD distribution across age bands |

---

## 🔢 DAX Measures Used

```dax
-- Total Patients
Total Patients = COUNTROWS('Autism-Adult-Data')

-- Autism Cases
Autism Cases = 
    CALCULATE(
        COUNTROWS('Autism-Adult-Data'),
        'Autism-Adult-Data'[Class/ASD] = "YES"
    )

-- Autism Percentage
Autism % = DIVIDE([Autism Cases], [Total Patients], 0) * 100

-- Non-Autism Cases
Non-Autism Cases = 
    CALCULATE(
        COUNTROWS('Autism-Adult-Data'),
        'Autism-Adult-Data'[Class/ASD] = "NO"
    )
```

---

## 🔍 Key Findings

- **42.45%** of screened adults tested positive for ASD
- **Female patients** showed a near 50/50 ASD split, while males had a lower autism rate (~35%)
- **New Zealand** and **United States** contributed the most patients
- **Age 20–30** had the highest volume of ASD cases
- **10.3%** of patients reported jaundice at birth; **17%** had a family history of autism
- **White-European** (174) and **Asian** (73) were the most represented ethnicities

---

## 🛠️ Tools & Technologies

| Component | Technology |
|-----------|------------|
| BI Tool | Microsoft Power BI Desktop |
| Data Source | CSV (Flat File) |
| Query Layer | Power Query (M Language) |
| Measures | DAX (Data Analysis Expressions) |
| Visuals | Bar, Column, Donut, KPI Cards |
| Output | `.pbix` file |

---

## 🚀 How to Open

1. Install **[Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
2. Clone or download this repository
3. Open `Autism Analysis Dashboard.pbix` in Power BI Desktop
4. The dataset (`Autism-Adult-Data.csv`) is embedded — no additional setup needed
5. Use the slicers and cross-filter interactions to explore the dashboard

---

## 📚 References

- Thabtah, F. (2017). *ASD Screening Adult Dataset*. UCI Machine Learning Repository.
- Microsoft Power BI Documentation: https://docs.microsoft.com/power-bi/
- Baron-Cohen et al. (2001). *The Autism-Spectrum Quotient (AQ)*. Journal of Autism and Developmental Disorders.
- American Psychiatric Association (2013). *DSM-5*.

---

## 👤 Author

**Aryan Dev**
- Roll Number: `23051900`
- Course: Power BI
- University: KIIT University
- Submission Date: April 21, 2026

---

> *This project was developed as part of the Power BI coursework at KIIT University. All data is sourced from publicly available clinical research datasets.*
