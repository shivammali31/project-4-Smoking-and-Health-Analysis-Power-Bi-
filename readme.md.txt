# Smoking Health Dashboard | Power BI

**Project:** Smoking Health Dashboard  
**Tool Used:** Microsoft Power BI  
**Project Type:** Data Analytics and Data Visualization

---

## 1. Project Overview

The Smoking Health Dashboard is a data analytics project developed using Microsoft Power BI to explore the relationship between smoking habits and different health indicators.

The dashboard provides an interactive view of patient information, smoking status, cigarette consumption, cholesterol levels, blood pressure risk categories, and organ-related health conditions.

The main objective of this project is to transform health-related data into meaningful visual insights that help users understand patterns in smoking behaviour and associated health indicators.

## 2. Dataset

The project uses a healthcare dataset containing patient information, smoking habits, and health-related attributes.

The dataset includes information related to:

- Patient demographics
- Gender and age groups
- Geographical regions
- Smoking status
- Cigarettes consumed per day
- Cholesterol levels
- Blood pressure risk categories
- Organ categories
- Health conditions
- Smoking exposure levels

The original dataset is maintained separately in the `data/` folder.

## 3. Data Preparation

Data preparation was performed to make the dataset suitable for analysis and visualization in Power BI.

The preparation process includes:

- Reviewing the dataset and its column structure.
- Checking data consistency and data types.
- Identifying missing or incomplete values.
- Reviewing duplicate records.
- Organizing categorical and numerical fields for analysis.
- Preparing fields required for age-group and smoking-related analysis.

**Note:** Specific cleaning operations and transformations should be documented according to the actual operations performed on the dataset.

## 4. KPI Definitions

The dashboard presents the following key performance indicators (KPIs):

| KPI | Description |
|---|---|
| Total Patients | Total number of patient records included in the analysis. |
| Current Smokers | Number of patients classified as current smokers. |
| Organ Category | Number of patients represented in the organ category analysis. |
| Health Condition | Number of patients represented in the health condition analysis. |

The dashboard also includes average-based measures for cigarettes consumed per day and cholesterol levels.

All KPI calculations should be based on the corresponding Power BI measures and dataset fields.

## 5. Dashboard Preview

The dashboard provides an interactive visualization of smoking habits and health-related indicators.

![Smoking Health Dashboard](screenshots/dashboard.png)

### Dashboard Visualizations

The dashboard includes:

1. **Smoking Status Distribution:** Displays the distribution of patients across different smoking categories.
2. **Average Cigarettes per Day by Smoking Status:** Compares cigarette consumption across smoking categories.
3. **Average Cholesterol by BP Risk Category:** Displays average cholesterol levels across blood pressure risk categories.
4. **Current Smokers by Age Group:** Shows the distribution of current smokers across different age groups.
5. **Organ-wise Health Condition Distribution:** Presents health conditions across different organ categories.
6. **Health Conditions by Smoking Exposure Level:** Explores the distribution of health conditions across smoking exposure levels.

### Interactive Filters

The dashboard provides three slicers:

- Gender
- Region
- Age Group

These filters allow users to explore different segments of the patient dataset.

## 6. Key Findings

The dashboard is designed to identify the following insights:

1. Distribution of patients across different smoking status categories.
2. Differences in average cigarette consumption among smoking groups.
3. Variations in average cholesterol levels across blood pressure risk categories.
4. Distribution of current smokers across different age groups.
5. Patterns in health conditions across organ categories and smoking exposure levels.

These findings should be supported with actual numerical values from the completed dashboard before final submission.

## 7. Recommendations

Based on the analysis objectives, the following recommendations can be considered:

1. **Smoking Awareness:** Promote smoking awareness and cessation programs to encourage individuals to reduce or quit smoking.

2. **Preventive Health Monitoring:** Encourage regular health check-ups to monitor indicators such as cholesterol levels and blood pressure.

3. **Targeted Health Awareness:** Use age-group and demographic insights to develop targeted health education and preventive awareness programs.

These recommendations are intended to support preventive health awareness and should not be interpreted as medical conclusions.

## 8. How to Use the Dashboard

Users can interact with the dashboard through the available filters and visualizations.

**Step 1:** Open the Power BI dashboard file.

**Step 2:** Use the Gender slicer to filter patient information by gender.

**Step 3:** Use the Region slicer to explore regional differences.

**Step 4:** Use the Age Group slicer to analyze different age categories.

**Step 5:** Observe how the KPI cards and charts respond to the selected filters.

**Step 6:** Compare the visualizations to identify patterns in smoking behaviour and health indicators.

## 9. Limitations

- The analysis depends on the quality and completeness of the available dataset.
- The dashboard identifies patterns and associations but does not establish direct cause-and-effect relationships.
- The findings are limited to the variables available in the dataset.
- The dashboard is intended for educational and analytical purposes and is not a substitute for professional medical advice.

---

## 10. Tools and Technologies

- **Microsoft Power BI:** Dashboard development and data visualization.
- **Power Query:** Data preparation and transformation.
- **DAX:** Calculations and KPI development.
- **Excel / CSV:** Dataset storage and management.

## 11. Repository Structure

```text
smoking-health-dashboard/
│
├── README.md
│
├── data/
│   ├── original_dataset.xlsx
│   └── cleaned_dataset.xlsx
│
├── dashboard/
│   └── Smoking_Health_Dashboard_OnePage.pbix
│
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```

## 12. Conclusion

The Smoking Health Dashboard demonstrates how Microsoft Power BI can be used to analyze healthcare-related data and present information through interactive visualizations.

By combining patient demographics, smoking behaviour, and health indicators, the project provides an organized way to explore patterns within the dataset.

This project helped develop practical skills in data preparation, data visualization, KPI analysis, dashboard development, and presenting analytical insights.

---

**Project Status:** Completed  
**Technology:** Microsoft Power BI  
**Category:** Data Analytics