# 📱 Decoding Social Media Behaviour
### *What Makes Users Tick, Scroll & Stay Hooked?*

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green?style=for-the-badge&logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/ScikitLearn-1.3-orange?style=for-the-badge&logo=scikit-learn)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow?style=for-the-badge&logo=powerbi)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 🎯 Project Overview

A **full end-to-end Data Analysis Pipeline** analysing social media usage patterns across **1,000+ users** on **6 platforms** to uncover insights about addiction, emotional impact, and user behaviour.

> *"Every extra 30 minutes of scrolling pushes addiction score up by +1 point"*

---

## 🔥 Key Findings

| Metric | Value |
|--------|-------|
| 📱 Average Daily Usage | **159 minutes/day** |
| ⚠️ High Risk Users | **58.7%** |
| 📈 Usage-Addiction Correlation | **r = 0.895 (Very Strong)** |
| 😔 Most Common Emotion | **Sadness** |
| 🏆 Most Used Platform | **TikTok** |
| 🧪 ANOVA Result | **p = 0.72 (Platform ≠ Addiction)** |

---

## 📊 Project Pipeline

```
Step 1 ── Problem Statement & Dataset Collection
Step 2 ── Data Cleaning & Preprocessing
Step 3 ── Exploratory Data Analysis (EDA)
Step 4 ── Advanced Visualizations
Step 5 ── Statistical Analysis + ML Clustering
Step 6 ── Power BI Interactive Dashboard
Step 7 ── Storytelling PDF Report
```

---

## 🛠️ Tech Stack

```python
Languages  : Python 3.10
Libraries  : Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-Learn
Dashboard  : Power BI Desktop
Report     : ReportLab (PDF)
Dataset    : Kaggle — Social Media & Mental Health
```

---

## 📁 Project Structure

```
social-media-behaviour-analysis/
│
├── 📂 data/
│   ├── social_media_cleaned.csv       # Cleaned dataset
│   ├── powerbi_main.csv               # Main Power BI data
│   ├── powerbi_platform_summary.csv   # Platform aggregates
│   ├── powerbi_age_summary.csv        # Age group aggregates
│   ├── powerbi_emotion_summary.csv    # Emotion aggregates
│   ├── powerbi_risk_summary.csv       # Risk level breakdown
│   └── powerbi_segment_summary.csv    # User segment data
│
├── 📂 notebooks/
│   ├── 01_data_cleaning.ipynb         # Data cleaning pipeline
│   ├── 02_eda.ipynb                   # Exploratory data analysis
│   ├── 03_visualization.ipynb         # Advanced visualizations
│   └── 04_advanced_analysis.ipynb     # Stats + ML analysis
│
├── 📂 images/
│   ├── addiction_dashboard.png        # Dashboard 1
│   ├── behaviour_deepdive.png         # Dashboard 2
│   ├── mental_health_impact.png       # Dashboard 3
│   ├── advanced_analysis.png          # Dashboard 4
│   └── statistical_findings.png       # Dashboard 5
│
├── 📂 powerbi/
│   └── dashboard.pbix                 # Power BI file
│
├── 📂 report/
│   └── storytelling_report.pdf        # Final PDF report
│
├── requirements.txt                   # Python dependencies
└── README.md                          # This file
```

---

## 📈 Visualizations

### 1️⃣ Addiction Dashboard
> Platform addiction rates • Usage distributions • Emotion breakdown • Age-platform heatmap

### 2️⃣ User Behaviour Deep Dive
> Posts vs Likes bubble chart • Stacked emotion bars • Addiction trend by age • Messages boxplot

### 3️⃣ Mental Health Impact
> Emotion vs addiction • Usage violin plots • Risk category donut

### 4️⃣ Advanced Analysis
> Correlation matrix • Outlier detection • KMeans clustering • Engagement scoring

### 5️⃣ Statistical Findings
> ANOVA results • Pearson correlation scatter • Risk distribution by segment

---

## 🧠 Advanced Techniques Used

| Technique | Tool | Result |
|-----------|------|--------|
| Pearson Correlation | SciPy | r = 0.895 |
| ANOVA Testing | SciPy | p = 0.722 |
| KMeans Clustering | Scikit-Learn | 3 User Personas |
| Z-Score Outlier Detection | SciPy | Clean data confirmed |
| Custom Engagement Score | Pandas | Per-platform metric |
| IQR Outlier Removal | NumPy | Applied in cleaning |

---

## 👥 User Personas (KMeans Clusters)

| Persona | Usage | Addiction | Behaviour |
|---------|-------|-----------|-----------|
| 🟢 Casual Users | Low | Low | Occasional scrollers |
| 🟡 Moderate Users | Average | Average | Daily but controlled |
| 🔴 Power Users | High | High | Compulsive users |

---

## 🚀 How to Run This Project

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/social-media-behaviour-analysis.git
cd social-media-behaviour-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run notebooks in order
```bash
jupyter notebook notebooks/01_data_cleaning.ipynb
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_visualization.ipynb
jupyter notebook notebooks/04_advanced_analysis.ipynb
```

### 4. View the PDF Report
```
Open report/storytelling_report.pdf
```

### 5. Open Power BI Dashboard
```
Open powerbi/dashboard.pbix in Power BI Desktop
Load all CSV files from the data/ folder
```

---

## 📊 Dataset

- **Source:** [Kaggle - Social Media & Mental Health](https://www.kaggle.com/datasets/souvikahmed071/social-media-and-mental-health)
- **Size:** 1,000+ rows × 10 features
- **Features:** Age, Gender, Platform, Daily Usage Time, Posts/Day, Likes, Comments, Messages, Dominant Emotion, Addiction Level

---

## 💡 Key Insights

1. **58.7% of users** are classified as High Risk (addiction score ≥ 7)
2. **Pearson r = 0.895** — extremely strong link between usage time and addiction
3. **Sadness** is the dominant emotion — social media creates a loneliness loop
4. **Platform does NOT predict addiction** (ANOVA p = 0.72) — time does
5. **Age 18–25** is the most vulnerable group across all platforms
6. **TikTok** leads in both daily usage time and engagement scores
7. **3 distinct user personas** were discovered using unsupervised ML

---

## 📄 Report

The project includes an **8-chapter professional storytelling PDF report**:

| Chapter | Content |
|---------|---------|
| 01 | Executive Summary |
| 02 | Problem Statement & Data |
| 03 | Data Cleaning Pipeline |
| 04 | Exploratory Data Analysis |
| 05 | Advanced Analysis |
| 06 | Key Insights & Findings |
| 07 | Recommendations |
| 08 | Conclusion & Next Steps |

---

## 🤝 Connect With Me

If you found this project helpful or interesting, feel free to:

- ⭐ **Star this repository**
- 🍴 **Fork and build on it**
- 💬 **Open an issue or discussion**
- 🔗 **Connect on LinkedIn**

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

*Built with ❤️ as a FAANG-ready Data Analysis Portfolio Project*
