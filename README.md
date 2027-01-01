<div align="center">

# 🚀 ApexPlanet Deep-Dive Analysis & Interactive Dashboarding

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=2E9EF7&center=true&vCenter=true&multiline=true&repeat=false&width=800&height=100&lines=Deep-Dive+Analysis+%26+Interactive+Dashboarding;Data+Analytics+Internship+%7C+Task+3" alt="Typing SVG" />

[![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![Plotly](https://img.shields.io/badge/Viz-Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com)
[![GitHub](https://img.shields.io/badge/GitHub-ApexPlanet-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vedantkulkarniii/ApexPlanet-Deep-Dive-Analysis)

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700">

### 🎯 ApexPlanet Software Pvt. Ltd. | Data Analytics Internship

**Duration:** 12 Days | **Status:** ✅ Complete | **Commits:** 22

</div>

---

<div align="center">

## 🌟 Project Overview

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="400">

</div>

<table align="center">
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/sales-performance.png" width="60"/>
<br><b>📊 Business Intelligence</b>
<br>5 Critical KPIs Tracked
<br>$4.15M Revenue Analyzed
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/customer-insight.png" width="60"/>
<br><b>👥 Customer Analytics</b>
<br>500 Customers Segmented
<br>9 Customer Segments
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/dashboard.png" width="60"/>
<br><b>📈 Interactive Dashboard</b>
<br>5 Dashboard Pages
<br>Real-time Filters
</td>
</tr>
</table>

---

## 🎨 Dashboard Preview

<div align="center">

### ⚡ Live Interactive Dashboard

```bash
streamlit run dashboard/app.py
```

<img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="500">

**🌐 Dashboard Features:**
- 🏠 Business Overview
- 📈 Sales Analytics  
- 👥 Customer Segmentation
- 🔍 Deep-Dive Cohort Analysis
- 💡 Business Insights

</div>

---

## 📊 Key Performance Indicators

<div align="center">

| 💰 KPI | 📈 Value | 📊 Metric |
|--------|----------|-----------|
| **Total Revenue** | $4,153,318.75 | Σ(Quantity × Price) |
| **Avg Order Value** | $422.86 | Revenue / Orders |
| **Retention Rate** | 100% | Repeat / Total |
| **Customer LTV** | $8,306.64 | Revenue / Customers |
| **Profit Margin** | 40% | (Rev - COGS) / Rev |

</div>

<div align="center">
<img src="https://user-images.githubusercontent.com/74038190/212284136-03988914-d899-44b4-b1d9-4eeccf656e44.gif" width="600">
</div>

---

## 🔥 Deep-Dive Analysis: Cohort Retention

<div align="center">

### 🎯 Industry-Leading Retention Rates

<table>
<tr>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/000000/increase.png" width="50"/>
<br><b>Month 1</b>
<br><h2>89.22%</h2>
<sub>Exceptional</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/000000/rocket.png" width="50"/>
<br><b>Month 3</b>
<br><h2>86.11%</h2>
<sub>Outstanding</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/000000/fire-element.png" width="50"/>
<br><b>Month 6</b>
<br><h2>80.12%</h2>
<sub>Excellent</sub>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/000000/trophy.png" width="50"/>
<br><b>Cohorts</b>
<br><h2>7</h2>
<sub>Analyzed</sub>
</td>
</tr>
</table>

**🏆 Top Cohort:** July 2023 (64.58% avg retention)

</div>

---

## 👥 Customer Segmentation

<div align="center">

### 🎯 RFM Analysis + K-Means Clustering

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="500">

</div>

```mermaid
pie title Customer Segments Distribution
    "Hibernating" : 17.8
    "Potential Loyalists" : 14.2
    "Recent Customers" : 14.0
    "Champions" : 12.8
    "Loyal Customers" : 11.2
    "Need Attention" : 10.6
    "Promising" : 8.8
    "Lost" : 5.8
    "At Risk" : 4.8
```

<div align="center">

| 🏆 Segment | 👥 Customers | 💰 Revenue | 📊 % of Base |
|-----------|-------------|-----------|-------------|
| **Champions** | 64 | $868,755 | 12.8% |
| **Loyal Customers** | 56 | $808,394 | 11.2% |
| **Hibernating** | 89 | $511,225 | 17.8% |
| **At Risk** | 24 | - | 4.8% |

</div>

---

## 🏗️ Project Architecture

<div align="center">

```
📦 ApexPlanet-Deep-Dive-Analysis
├── 📊 dashboard/
│   ├── 🎨 app.py                    # Main dashboard
│   ├── 🛠️ dashboard_utils.py        # Utilities
│   └── 📄 pages/                    # 5 Pages
│       ├── business_overview.py
│       ├── sales_analytics.py
│       ├── customer_analytics.py
│       ├── deep_dive.py
│       └── business_insights.py
├── 🐍 src/
│   ├── data_loader.py               # Data pipeline
│   ├── kpi_calculations.py          # KPI engine
│   ├── customer_segmentation.py     # RFM + Clustering
│   ├── deep_dive_analysis.py        # Cohort analysis
│   └── visualizations.py            # Chart generation
├── 📁 data/
│   ├── raw/                         # Original data
│   └── processed/                   # Clean data
├── 📈 visualizations/               # 9 Interactive charts
├── 🧪 tests/                        # 13 Unit tests
├── 📚 reports/                      # Documentation
└── 📋 requirements.txt
```

</div>

---

## 🚀 Quick Start

<div align="center">

### ⚡ Get Started in 3 Steps

<img src="https://user-images.githubusercontent.com/74038190/212257454-16e3712e-945a-4ca2-b238-408ad0bf87e6.gif" width="100">

</div>

### 1️⃣ Clone Repository

```bash
git clone https://github.com/vedantkulkarniii/ApexPlanet-Deep-Dive-Analysis.git
cd ApexPlanet-Deep-Dive-Analysis
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Launch Dashboard

```bash
streamlit run dashboard/app.py
```

<div align="center">

**🌐 Dashboard URL:** `http://localhost:8501`

<img src="https://user-images.githubusercontent.com/74038190/212257472-08e52665-c503-4bd9-aa20-f5a4dae769b5.gif" width="100">

</div>

---

## 🛠️ Tech Stack

<div align="center">

<table>
<tr>
<td align="center" width="20%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="60"/>
<br><b>Python</b>
</td>
<td align="center" width="20%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="60"/>
<br><b>Pandas</b>
</td>
<td align="center" width="20%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="60"/>
<br><b>NumPy</b>
</td>
<td align="center" width="20%">
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" width="60"/>
<br><b>Scikit-learn</b>
</td>
<td align="center" width="20%">
<img src="https://images.plot.ly/logo/new-branding/plotly-logomark.png" width="60"/>
<br><b>Plotly</b>
</td>
</tr>
</table>

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.29.0-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.18.0-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.1.4-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.26.2-013243?style=flat-square&logo=numpy&logoColor=white)

</div>

---

## 📊 Project Metrics

<div align="center">

| 📈 Metric | 🔢 Value |
|-----------|---------|
| **Lines of Code** | 3,500+ |
| **Dashboard Pages** | 5 |
| **Visualizations** | 9 |
| **Unit Tests** | 13 |
| **Test Coverage** | 85%+ |
| **Git Commits** | 22 |
| **KPIs Tracked** | 5 |
| **Customers Analyzed** | 500 |
| **Revenue Processed** | $4.15M |

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="400">

</div>

---

## 💡 Business Insights & Recommendations

<div align="center">

### 🎯 Strategic Actions

</div>

<table>
<tr>
<td width="50%">

### 🚀 Immediate Actions (0-3 months)
- ✅ Launch loyalty program for Champions
- ✅ Win-back campaign for Hibernating customers
- ✅ Product bundling to increase AOV
- ✅ 90-day customer success program

</td>
<td width="50%">

### 📈 Long-term Strategy (6-12 months)
- ✅ Expand high-margin categories
- ✅ International market expansion
- ✅ Referral program implementation
- ✅ Predictive churn modeling

</td>
</tr>
</table>

---

## 🧪 Testing

<div align="center">

### ✅ Comprehensive Test Suite

```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=src --cov-report=html
```

**Test Results:** ✅ 13/13 Passing | Coverage: 85%+

<img src="https://user-images.githubusercontent.com/74038190/212257465-7ce8d493-cac5-494e-982a-5a9deb852c4b.gif" width="100">

</div>

---

## 📚 Documentation

<div align="center">

| 📄 Document | 📖 Description |
|------------|---------------|
| **KPI_DEFINITIONS.md** | Detailed KPI formulas & calculations |
| **DEEP_DIVE_ANALYSIS.md** | Complete cohort analysis report |
| **DASHBOARD_GUIDE.md** | Dashboard navigation guide |
| **TASK_3_REPORT.md** | Technical project report |

</div>

---

## 🎓 Skills Demonstrated

<div align="center">

<table>
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/code.png" width="60"/>
<br><b>Technical Skills</b>
<br>• Python Programming
<br>• Data Analysis
<br>• Machine Learning
<br>• Dashboard Development
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/business.png" width="60"/>
<br><b>Business Skills</b>
<br>• KPI Tracking
<br>• Customer Segmentation
<br>• Strategic Insights
<br>• Business Intelligence
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/engineering.png" width="60"/>
<br><b>Engineering</b>
<br>• Git Version Control
<br>• Unit Testing
<br>• Documentation
<br>• Code Architecture
</td>
</tr>
</table>

</div>

---

## 📈 Dataset Information

<div align="center">

**Source:** UCI Machine Learning Repository - Online Retail Dataset

<table>
<tr>
<td align="center"><b>📊 Total Transactions</b><br>47,063</td>
<td align="center"><b>✅ Clean Records</b><br>43,590</td>
<td align="center"><b>💰 Revenue</b><br>$4.15M</td>
</tr>
<tr>
<td align="center"><b>👥 Customers</b><br>500</td>
<td align="center"><b>📦 Products</b><br>97</td>
<td align="center"><b>🌍 Countries</b><br>9</td>
</tr>
</table>

**Domain:** UK-based online gift retail (B2C/B2B hybrid)  
**Period:** January 2023 - October 2024

</div>

---

## 🤝 Contributing

<div align="center">

Contributions, issues, and feature requests are welcome!

Feel free to check the [issues page](https://github.com/vedantkulkarniii/ApexPlanet-Deep-Dive-Analysis/issues).

<img src="https://user-images.githubusercontent.com/74038190/212257468-1e9a91f1-b626-4baa-b15d-5c385dfa7ed2.gif" width="100">

</div>

---

## 👨‍💻 Author

<div align="center">

### Vedant Kulkarni

**Data Analytics Intern** | ApexPlanet Software Pvt. Ltd.

[![GitHub](https://img.shields.io/badge/GitHub-vedantkulkarniii-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vedantkulkarniii)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vedantkulkarniii)

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="600">

</div>

---

## 📝 License

<div align="center">

This project is created for educational and portfolio purposes as part of the **ApexPlanet Data Analytics Internship**.

**© 2027 Vedant Kulkarni. All Rights Reserved.**

</div>

---

<div align="center">

## ⭐ Show Your Support

**Give a ⭐ if you found this project interesting!**

<img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="400">

### 📊 Project Status

![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)
![Commits](https://img.shields.io/badge/Commits-22-blue?style=for-the-badge)
![Tests](https://img.shields.io/badge/Tests-Passing-brightgreen?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Dashboard-Live-orange?style=for-the-badge)

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer"/>

**Made with ❤️ and ☕ by Vedant Kulkarni**

</div>
