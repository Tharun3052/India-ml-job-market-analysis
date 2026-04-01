# 🧠 India ML & AI Job Market Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2ECC71?style=for-the-badge)

**A data-driven segmentation study of India's Machine Learning & Data Science job market — uncovering the best companies, skills, and cities for ML professionals.**

[📊 View Notebook](#-notebook) • [📈 Key Findings](#-key-findings) • [🚀 Getting Started](#-getting-started) • [📂 Project Structure](#-project-structure)

</div>

---

## 📌 Overview

This project analyzes **885 AI/ML job listings across India** to help ML Engineers and Data Analysts identify the most strategic companies to target in their job search. Using **segmentation analysis and cluster-based profiling**, it maps the landscape of India's data-driven hiring ecosystem.

> 💡 **Core Question:** *Which companies are most likely to hire an ML Engineer or Data Analyst — and what skills do they actually demand?*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Objectives](#-objectives)
- [Tech Stack](#-tech-stack)
- [Key Findings](#-key-findings)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Notebook](#-notebook)
- [Acknowledgements](#-acknowledgements)

---

## 📦 Dataset

| Property | Detail |
|---|---|
| **Domain** | AI/ML Jobs in India |
| **Rows** | 885 job listings |
| **Columns** | 19 attributes |
| **Source** | Glassdoor-style scraped job data |

### Key Attributes

| Column | Description |
|---|---|
| `Job.Title` | Role (Data Scientist, ML Engineer, Data Analyst, Data Engineer) |
| `Company.Name` | Hiring company |
| `Location` | City of the job posting |
| `Industry` / `Sector` | Business domain |
| `Size` | Company employee headcount |
| `Rating` | Company rating (Glassdoor-style) |
| `Revenue` | Annual company revenue range |
| `Python`, `R Prog`, `SQL`, `Excel`, `SAS`, `Hadoop` | Required skill flags (binary) |
| `Founded` | Year company was established |

---

## 🎯 Objectives

1. **Skill-Based Hiring** — Map which skills (Python, SQL, R, Hadoop, Excel) are most in-demand per role
2. **Market Segmentation** — Cluster companies by their hiring profile to surface optimal application targets
3. **Industry Alignment** — Identify which industries are most active in ML hiring
4. **Geographic Insights** — Pinpoint the top cities for ML/Data Science roles in India
5. **Trend Identification** — Spot emerging patterns in skill demand across market segments
6. **Strategic Guidance** — Give job seekers a data-backed edge in targeting companies and upskilling

---

## 🛠 Tech Stack

```
Python 3.8+
├── pandas          → Data wrangling & transformation
├── numpy           → Numerical operations
├── matplotlib      → Visualization
├── seaborn         → Statistical plots
└── scikit-learn    → Segmentation & clustering
```

**Development Environment:** Jupyter Notebook / Google Colab

---

## 📈 Key Findings

### 🏙️ Top Cities for Data Science Roles

| City | Data Scientist Vacancies |
|---|---|
| 🥇 Bengaluru | **258** |
| 🥈 Mumbai | **87** |
| 🥉 Hyderabad | **45** |

### 🏢 Most Active Hiring Companies
- **Sanofi** — 12 Data Scientist openings
- **Citi** — 12 Data Analyst openings
- **Amazon**, **EY** — Large-scale ML hiring (10,000+ employee companies)

### 📏 Company Size Distribution
- **226** companies hire fewer than 50 employees → Startups & niche ML firms
- **168** companies have 10,000+ employees → Enterprise-scale hiring

### 🔑 Key Takeaways
- Bengaluru dominates — over **3× more** Data Science vacancies than Mumbai
- Enterprise companies (Sanofi, Citi, Amazon, EY) concentrate the most openings
- Skill flags (Python, SQL, R) were used to segment companies by technical requirement profiles

---

## 📂 Project Structure

```
📁 india-ml-job-market-analysis/
│
├── 📓 Job_Market_Analysis.ipynb       ← Main analysis notebook
├── 📊 JOB_MARKET_ANALYSIS.pptx        ← Presentation deck
├── 📄 README.md                        ← You are here
├── 📄 requirements.txt                 ← Python dependencies
├── 📄 .gitignore                       ← Git ignore rules
│
└── 📁 data/
    └── cleaned_job_dataset.csv         ← Cleaned dataset (add manually)
```

> ⚠️ **Note:** The raw dataset (`cleaned_job_dataset.csv`) is not included in this repo due to size. See [Getting Started](#-getting-started) for setup instructions.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Tharun3052/india-ml-job-market-analysis.git
cd india-ml-job-market-analysis
```

### 2. Set Up a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset

Place your `cleaned_job_dataset.csv` file inside a `/data` folder:

```
data/
└── cleaned_job_dataset.csv
```

> Update the file path in the notebook's data-loading cell if needed.

### 5. Launch the Notebook

```bash
jupyter notebook Job_Market_Analysis.ipynb
```

Or open in **Google Colab** by uploading the `.ipynb` file and mounting your Drive.

---

## 📓 Notebook

The notebook is organized into the following sections:

| Section | Description |
|---|---|
| **1. Data Loading** | Import dataset, inspect shape and dtypes |
| **2. Data Cleaning** | Handle `-1` sentinel values, dtype corrections |
| **3. EDA** | Job title distribution, city-wise analysis, company size profiling |
| **4. Skill Analysis** | Frequency of Python, SQL, R, Excel, Hadoop across roles |
| **5. Segmentation** | Cluster companies by hiring profile |
| **6. Insights** | Strategic recommendations for job seekers |

---

## 🙏 Acknowledgements

| | |
|---|---|
| **Author** | Tharun Reddy M (20BCN7061) |
| **Guided By** | Prof. Nandha Kumar R |
| **Tools** | Python, Jupyter Notebook, Scikit-Learn |
| **Presentation** | Included as `JOB_MARKET_ANALYSIS.pptx` |

---

<div align="center">

⭐ **If this project helped you, give it a star!** ⭐

Made with ❤️ by [Tharun Reddy](https://github.com/Tharun3052)

</div>
