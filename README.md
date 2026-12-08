# Dental-Patient-Analysis-Dashboard

## 📖 Description

This project demonstrates an end-to-end data analytics workflow, starting from data exploration and preprocessing using Python in Google Colab to data visualization and dashboard development using Microsoft Power BI.

The project aims to transform raw data into meaningful insights through data cleaning, exploratory data analysis (EDA), data processing, and interactive dashboard visualization.

---

## 🧰 Tools & Technologies

- Python – Data processing and analysis
- Google Colab – Data exploration and preprocessing environment
- Pandas – Data manipulation and cleaning
- NumPy – Numerical operations
- Matplotlib & Seaborn – Exploratory data visualization
- Microsoft Excel – Data storage and preparation
- Microsoft Power BI – Interactive dashboard development


---

## 🔄 Project Workflow
1. Data Collection
   - Obtained the dataset from https://www.kaggle.com/datasets/arjunkumarjha1/dental-clinic
   - Reviewed the dataset structure, features, and data types.
2. Data Cleaning & Preprocessing (Google Colab)
   - Checked for missing values and duplicate records.
   - Identified and handled inconsistent or incorrect data.
   - Adjusted data types and standardized column formats.
   - Prepared the cleaned dataset for further analysis.
3. Exploratory Data Analysis (EDA)
   - Performed descriptive statistical analysis.
   - Explored distributions, trends, and relationships between variables.
   - Created visualizations to identify patterns and potential insights.
   - Formulated key business questions to guide the analysis.
4. Data Preparation (Microsoft Excel)
   - Exported the cleaned dataset into Excel format.
   - Reviewed the final dataset structure.
   - Ensured data consistency before importing it into Power BI.
5. Dashboard Development (Microsoft Power BI)
   - Imported the processed dataset into Power BI.
   - Created data models, calculated measures, and KPIs using DAX.
   - Designed interactive visualizations based on business requirements.
   - Added slicers and filters to support dynamic data exploration.
   - Developed dashboard pages to present key findings and performance metrics.
9. Insights & Recommendations
    - Identified important trends and patterns from the analysis.
    - Highlighted key performance indicators and areas requiring attention.
    - Provided data-driven insights to support business decision-making.

## 📊 Dashboard Preview
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/9a09894a-60bf-4afc-b62b-85e466e28cbc" width="100%" alt="Patient Overview Dashboard"/>
      <br/>
      <b>Page 1 - Patient Overview</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/819aac6a-aba2-4c4e-b478-10b8054a3a10" width="100%" alt="Detailed Analysis Dashboard"/>
      <br/>
      <b>Page 2 - Detailed Analysis</b>
    </td>
  </tr>
</table>

## 💡 Key Insights
## Key Business Insights

Based on the analysis of 897 patient records from 2023–2024, several key insights were identified:

### 1. Patient Demographics
- Adult patients represent the largest age group among clinic visitors.
- Gender distribution is relatively balanced, with male patients accounting for approximately 52.2% and female patients 47.8%.
- The average patient age is 42.10 years.

### 2. Treatment Distribution
- The dataset covers 10 different dental treatment types.
- CPR + X-Ray and CPR are among the most frequently recorded treatment categories.
- Treatment preferences vary across different age groups and genders.

### 3. Dentist Workload
- Dr. Kajal handled more patients than Dr. Karan during the analyzed period.
- Treatment distributions also vary between the two dentists, indicating differences in patient handling patterns.

### 4. Healthcare Service Utilization
- Only 97 patients (10.8%) participated in Dental Camp programs.
- A total of 498 patients (55.5%) underwent X-Ray examinations.
- X-Ray utilization rates were relatively similar between Dental Camp participants (55.6%) and non-participants (55.0%).

### 5. Patient Visit Trends
- Monthly patient visits fluctuated throughout 2023–2024.
- Patient visits showed variations between months, highlighting potential seasonal patterns in clinic attendance.
- These trends can support operational planning and resource allocation.

### 6. Business Recommendations
Based on the findings, the following recommendations are proposed:

- **Patient Segmentation:** Evaluate service needs based on patient age groups and demographics.
- **Treatment Planning:** Ensure adequate medical resources for frequently recorded treatment categories.
- **Workload Management:** Review patient distribution and scheduling among dentists.
- **Program Evaluation:** Evaluate Dental Camp outreach strategies to improve patient participation.
- **Operational Planning:** Use monthly visit trends to support staffing and service capacity planning.

*Note: These findings are descriptive and reflect the available records. They do not establish causal relationships.*




## 📂 Repository Structure

```Dental-Patient-Analysis-Dashboard/
│
├── data/
│   ├── raw_data.xlsx
│   └── cleaned_data.xlsx
│
├── notebooks/
│   └── data_analysis.ipynb
│
├── images/
│   └── dashboard-preview.png
│
├── dashboard/
│   └── project-dashboard.pbix
│
└── README.md

```

---

## 📌 Project Outcome

Successfully developed an interactive Power BI dashboard based on 897 dental patient records from 2023–2024. The dashboard provides insights into patient demographics, treatment distribution, dentist workload, healthcare service utilization, and patient visit trends, supporting data-driven analysis and operational decision-making.

---

## 👩‍💻 Author

Evi Afiyatus Solihah

---
