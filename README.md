# 🛡️ Insurance Risk & Claims Analysis

A Power BI dashboard project analyzing automobile insurance claims, risk patterns, and policyholder demographics using a dataset of **37,542 policies**.

---

## 📊 Project Overview

This project explores an auto insurance dataset to uncover risk factors, claim patterns, and demographic trends that influence claim amounts and frequency. The analysis is built in **Power BI** and backed by a structured Excel dataset.

**Report File:** `Insurance_Claim_and_Risk_Analysis.pbix`  
**Data File:** `insurance_policies_data.xlsx`

---

## 🗂️ Dataset Description

**Sheet:** `insurance_data_car`  
**Total Records:** 37,542 policyholders

| Column | Description |
|---|---|
| `ID` | Unique policyholder identifier |
| `BirthDate` | Date of birth (used to derive age) |
| `Car Color` | Color of the insured vehicle |
| `Car Make` | Manufacturer of the vehicle |
| `Car Model` | Model of the vehicle |
| `Car Use` | Usage type — `Private` or `Commercial` |
| `Car Year` | Year of manufacture |
| `Coverage Zone` | Geographic zone — Highly Urban, Urban, Suburban, Rural, Highly Rural |
| `Education` | Highest education level attained |
| `Gender` | Policyholder gender |
| `Marital Status` | Single, Married, Divorced, Separated |
| `Parent` | Whether the policyholder is a parent (`Yes`/`No`) |
| `Claim Amount` | Total insurance claim amount (USD) |
| `Claim Freq` | Number of claims filed |
| `Household Income` | Annual household income (USD) |
| `Kids Driving` | Number of kids driving under the policy |

---

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total Policies | 37,542 |
| Total Claim Amount | ~$187.8 Million |
| Average Claim Amount | $5,002.85 |
| Total Claim Frequency | 19,158 |
| High-Frequency Claimants (≥3 claims) | 7.9% of policyholders |

---

## 🔍 Key Findings

### Demographics
- Near-equal gender split: **Female 50.1%** vs **Male 49.9%**
- Average policyholder age: **44 years** (range: 18–71)
- Majority education level: **Bachelor's degree (49.8%)**
- Most common marital status: **Single (51.6%)**

### Claim Patterns
- **Urban zone** policyholders have the highest average claim amount (~$5,038), with commercial vehicles in urban areas showing the highest average (~$5,162)
- **Separated** policyholders file claims slightly more frequently (avg 0.53 claims) than other groups
- Claim amounts are relatively consistent across age groups (~$4,963–$5,028), suggesting age alone is not a strong predictor
- **Household income** ranges from ~$45K to ~$250K (mean: $147,247), with a broad distribution across all zones

### Vehicle Insights
- **Top car makes:** Ford (3,302), Chevrolet (2,954), Dodge (1,843), Toyota (1,809), GMC (1,751)
- **Private use** vehicles dominate at 80.1% vs 19.9% Commercial
- **Kids driving** under policy: 71.1% have none; 18.1% have one child driving

### Coverage Zone Distribution
All five zones are nearly equally represented (~7,450–7,590 records each), ensuring balanced geographic analysis.

---

## 📐 Dashboard Structure (Power BI)

The Power BI report (`Insurance_Claim_and_Risk_Analysis.pbix`) contains **1 dashboard page** — *Insurance Risk & Claims Analysis* — featuring:

- **KPI Cards** — Total Policies, Total Claim Amount, Average Claim Amount, Average Claim Frequency
- **Gender Breakdown** — Male vs Female count comparison
- **Claim Amount by Education & Marital Status** — Cross-dimensional analysis
- **Coverage Zone Analysis** — Geographic claim distribution
- **Age Group Analysis** — Claim behavior by age segment
- **Car Use Comparison** — Private vs Commercial risk profiling
- **Claim Frequency Distribution** — Frequency segmentation across demographic groups

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard creation & visual analytics |
| Microsoft Excel | Raw data storage (`insurance_policies_data.xlsx`) |
| DAX | Calculated measures (Total Policies, Avg Claim Amount, etc.) |

---

## 🚀 How to Use

1. **Clone or download** this repository
2. Open `insurance_policies_data.xlsx` to explore the raw dataset
3. Open `Insurance_Claim_and_Risk_Analysis.pbix` in **Power BI Desktop**
4. If prompted, refresh the data source and point it to the local path of `insurance_policies_data.xlsx`
5. Interact with slicers and visuals to explore claims by zone, gender, education, and more

---

## 📌 Requirements

- Power BI Desktop (April 2026 or later recommended — report created in 2026.04 release)
- Microsoft Excel (for viewing raw data)

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome. Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is intended for educational and portfolio purposes. The dataset is synthetic/anonymized.
