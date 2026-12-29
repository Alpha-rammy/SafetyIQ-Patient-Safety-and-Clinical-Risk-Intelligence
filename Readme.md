🏥 SafetyIQ — Patient Safety & Clinical Risk 

<p align="center">
  <img src="https://img.shields.io/badge/POWER%20BI-DASHBOARD-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/HEALTHCARE-ANALYTICS-0072CE?style=flat-square" />
  <img src="https://img.shields.io/badge/DATA-NHS%20ENGLAND-005EB8?style=flat-square" />
  <img src="https://img.shields.io/badge/PROJECT-COMPLETED-16865B?style=flat-square" />
</p>

🩺 Introduction: Patient Safety and Clinical Governance

Patient safety is a fundamental component of healthcare quality. Healthcare organisations routinely collect and report patient safety incidents to identify potential weaknesses in care delivery, monitor harm and support continuous improvement.

Understanding these incidents requires more than examining overall reporting volumes. Analysing degrees of harm, monthly reporting patterns, organisational variation and Never Events can provide a broader picture of reported patient safety concerns.

Never Events are serious, largely preventable patient safety incidents that should not occur when the relevant national guidance and safety measures have been implemented.

From a clinical governance perspective, analysing patient safety reporting data can help identify recurring incident categories, highlight patterns requiring further investigation and support evidence-informed quality improvement discussions.

📊 Project Overview

SafetyIQ is a patient safety and clinical risk intelligence project developed using Microsoft Power BI.

The project analyses publicly available NHS England patient safety datasets to examine reported incident volumes, degrees of harm, monthly reporting patterns, organisational variation and Never Events.

Using Power Query, data modelling and DAX, I prepared and analysed the datasets and developed two interactive dashboards to communicate the findings.

The project demonstrates how healthcare data can be transformed into accessible patient safety intelligence to support clinical governance, incident monitoring and quality improvement.

🎯 Business Questions

- How many patient safety incidents were reported between January 2021 and December 2024?
- How are reported incidents distributed across the five degrees of harm?
- How do incident reporting patterns vary from month to month?
- Which NHS organisations record the highest reported incident volumes?
- Which Never Event categories occur most frequently?
- How do reported Never Events vary across providers?
- How can these findings inform patient safety monitoring and quality improvement discussions?

📈 Project Dashboards

1. Patient Safety & Harm Intelligence

This dashboard provides an overview of reported patient safety incidents across NHS organisations.

Key features:

- Total reported incident volume.
- Incident distribution across five degrees of harm.
- Monthly incident reporting trends.
- Monthly breakdown by degree of harm.
- Top 10 NHS organisations by reported incident volume.
- Interactive month and organisation slicers.

Dashboard Preview

"SafetyIQ Patient Safety & Harm Intelligence Dashboard" (images/patient-safety-harm-intelligence.png.png)

2. Never Events Intelligence

This dashboard examines provisional Never Events reported between April and October 2024.

Key features:

- Total reported Never Events.
- Average and highest monthly event counts.
- Number of providers reporting Never Events.
- Never Events by category.
- Monthly Never Events trends.
- Top 10 providers by reported Never Event count.
- Interactive month slicer.

Dashboard Preview

"SafetyIQ Never Events Intelligence Dashboard" (images/never-events-intelligence.png.png)

Both dashboards use a consistent monochrome design to support clear presentation and interpretation.

🛠️ Tools and Technologies

Tool| Purpose
Microsoft Power BI Desktop| Data modelling, analytical reporting and dashboard development
Power Query| Data preparation, cleaning and validation
DAX| Measures, calculations and analytical indicators
Microsoft Excel / CSV| Working with downloaded NHS England datasets
GitHub| Project documentation and version control
AI assistance| Documentation support and technical troubleshooting

📂 Data Sources

The project uses publicly available NHS England patient safety datasets.

1. Monthly Counts of Incidents by NHS Trusts

- Reporting period: January 2021 – December 2024.
- Content: Monthly incident totals by NHS organisation and degree of harm.
- Purpose: Analyse incident volumes, harm distribution and organisational variation.

2. NRLS Monthly Report England

- Reporting period: January 2021 – December 2024.
- Content: Monthly incident reporting figures grouped by degree of physical harm and reporting source.
- Purpose: Examine national patient safety reporting patterns.

3. Provisional Never Events Data

- Reporting period: April – October 2024.
- Content: Reported Never Events by month, category and provider.
- Purpose: Examine recurring Never Event categories and provider-level reporting.

The datasets have different reporting structures and purposes. They are analysed separately where appropriate rather than treated as interchangeable or combined event records.

🔍 Analytical Approach

The project followed an end-to-end healthcare analytics workflow:

1. Business understanding and definition of analytical questions.
2. Data understanding and exploration.
3. Importing NHS England datasets into Power BI.
4. Data cleaning, transformation and validation using Power Query.
5. Development of the Power BI data model.
6. Creation of date and supporting dimension tables.
7. Development of DAX measures and analytical calculations.
8. Analysis of incident volumes and degrees of harm.
9. Examination of monthly trends and organisational variation.
10. Analysis of Never Event categories and provider reporting.
11. Development of interactive Power BI dashboards.
12. Interpretation of findings, recommendations and limitations.

🗃️ Data Modelling

The Power BI data model was organised around separate analytical tables to accommodate the different reporting structures.

Key tables:

- "Fact_Incidents"
- "NRLS_Monthly"
- "Fact_NeverEvents_Monthly"
- "Fact_NeverEvents_Category"
- "Fact_NeverEvents_Provider"
- "Dim_Date"
- "Harm_Category"
- "SafetyIQ_Measures"

The date dimension supports time-based analysis of the relevant monthly datasets. Never Events category and provider tables are analysed separately where their reporting structures do not support direct monthly relationships.

📌 Key Findings

### 1. Patient Safety Incident and Harm Analysis (2021–2024)

Approximately 10 million reported patient safety incidents were identified across the reporting period.

| Degree of Harm | Reported Incidents | Percentage |
|:---|---:|---:|
| No harm | 7.0 million | 69% |
| Low harm | 2.7 million | 27% |
| Moderate harm | 361,000 | 3.53% |
| Severe harm | 40,000 | 0.4% |
| Fatal | 36,000 | 0.4% |

No-harm incidents accounted for the largest proportion of reported incidents, followed by low-harm incidents. Severe and fatal incidents represented smaller proportions but remain important categories for patient safety monitoring and clinical review.

No-harm incidents accounted for the largest proportion of reported incidents, followed by low-harm incidents. Severe and fatal incidents represented smaller proportions but remain important categories for patient safety monitoring and clinical review.

Figures are presented as rounded dashboard values; percentages and incident counts may not reconcile exactly due to rounding or aggregation.

2. Monthly and Annual Reporting Trends

The highest monthly reporting volumes included:

Month| Reported Incidents
May 2022| 190,151
May 2023| 190,141

Annual reporting volumes also increased:

Year| Reported Incidents
2021| 2,289,400
2024| 2,741,723

This represents an approximately 19.8% increase between 2021 and 2024.

Changes in reported volumes may reflect reporting activity and practices as well as changes in underlying incident occurrence. They should not automatically be interpreted as evidence of increased patient harm.

3. Organisational Variation

The organisations with the highest reported incident volumes included:

NHS Organisation| Reported Incidents
Manchester University| 196,400
University Hospitals Birmingham| 188,186

These figures demonstrate variation in reported incident volumes across NHS organisations.

However, differences in organisational size, patient activity and reporting culture may influence these figures. Higher reporting volumes do not necessarily indicate poorer patient safety performance.

4. Never Events Analysis (April–October 2024)

The analysis identified 225 provisional Never Events across the reporting period.

The leading categories were:

Never Event Category| Reported Events
Wrong site surgery| 101
Retained foreign object post procedure| 67

These two categories accounted for a substantial proportion of the reported Never Events, highlighting areas that warrant attention in patient safety reviews and quality improvement discussions.

The figures are provisional and should not be interpreted as risk-adjusted comparisons of provider safety performance.

💡 Business Recommendations

- Monitor monthly incident reporting patterns to identify changes that may warrant further investigation.
- Review the distribution of incidents across degrees of harm to support clinical governance discussions.
- Investigate recurring Never Event categories to identify opportunities for reviewing existing safety procedures.
- Examine organisational reporting variation alongside patient activity, organisational size and reporting practices.
- Monitor severe and fatal incident reporting as part of wider patient safety oversight.
- Combine incident reporting information with additional operational and clinical data to support more comprehensive safety analysis.

🧠 Skills Demonstrated

Data Preparation and Quality

- Data import and transformation using Power Query.
- Data type validation and data quality checks.
- Identification of missing values and duplicate records.
- Validation of monthly incident totals.
- Preparation of analysis-ready datasets.

Data Modelling and Analysis

- Power BI data modelling.
- Fact and dimension table organisation.
- Date dimension development.
- Relationship management across analytical tables.
- DAX measures and calculations.
- Time-based and comparative analysis.

Data Visualisation and Reporting

- Interactive Power BI dashboard development.
- KPI reporting and analytical indicators.
- Trend analysis and category breakdowns.
- Organisational comparisons.
- Slicer-based dashboard interaction.
- Communication of analytical findings.

Healthcare and Clinical Governance Analytics

- Patient safety incident reporting analysis.
- Analysis of degrees of harm.
- Never Events reporting analysis.
- Understanding of clinical governance and quality improvement.
- Responsible interpretation of healthcare performance data.
- Awareness of data governance and analytical limitations.

🏥 Business Value

SafetyIQ demonstrates how publicly available NHS patient safety information can be transformed into structured analytical reporting.

The dashboards provide a practical way to explore incident volumes, monitor reported harm, examine recurring Never Event categories and identify reporting patterns that may warrant further investigation.

By bringing these indicators into an interactive reporting environment, the project demonstrates the potential to improve access to patient safety information and support evidence-informed clinical governance and quality improvement discussions.

⚖️ Limitations and Governance

The analysis is descriptive and identifies patterns in reported incidents. It does not establish the causes of incidents or determine whether harm was avoidable.

Important limitations include:

1. Incident reporting: Not all patient safety incidents may be reported. Recorded figures may therefore differ from the true occurrence of harm.
2. Reporting practices: Differences in reporting culture and activity may influence organisational reporting volumes.
3. No risk adjustment: Incident counts are not adjusted for patient activity, admissions or other relevant denominators.
4. Provisional Never Events: The April–October 2024 figures are provisional and may be subject to revision.
5. Different dataset structures: The incident, NRLS and Never Events datasets have different reporting purposes and should not be treated as interchangeable or non-overlapping event records.
6. Limited causal interpretation: The analysis does not establish why incidents occur or determine the effectiveness of individual safety interventions.

The project uses publicly available aggregated NHS England data and does not include patient-identifiable information.

Findings should be interpreted responsibly and should not be used in isolation to judge individual healthcare professionals or rank NHS organisations by patient safety performance.

## 📁 Repository Structure

```text
SafetyIQ-Patient-Safety-and-Clinical-Risk-Intelligence/
│
├── images/
│   ├── patient-safety-harm-intelligence.png.png
│   └── never-events-intelligence.png.png
│
├── SafetyIQ.pbix
│
└── README.md

📚 Project Documentation

- "Patient Safety & Harm Intelligence Dashboard" (images/patient-safety-harm-intelligence.png.png)
- "Never Events Intelligence Dashboard" (images/never-events-intelligence.png.png)
- "Download / View Power BI Report" (SafetyIQ.pbix)

👥 Intended Stakeholders

The analysis is relevant to:

- Patient Safety Teams: To monitor reported incidents and identify patterns requiring further investigation.
- Clinical Governance Teams: To support patient safety reviews and quality improvement discussions.
- NHS Trust Quality Managers: To explore incident reporting patterns and organisational variation.
- Clinical Leads: To examine reported harm categories and recurring Never Event types.
- Healthcare Service Managers: To support discussions about operational safety monitoring and service improvement.

These are the intended users of the analysis; the project does not claim that these stakeholders were directly consulted.

🔐 Data Governance

The analysis should be interpreted and shared in accordance with applicable information governance principles and UK data protection requirements.

- Use data only for its intended analytical purpose.
- Maintain data accuracy, consistency and appropriate documentation.
- Avoid including patient-identifiable or confidential information in published project files.
- Present findings accurately, with limitations clearly stated.
- Do not use descriptive incident patterns alone to make clinical decisions or draw causal conclusions.

The published project focuses on aggregated patient safety information and analytical outputs.

🏁 Conclusion

SafetyIQ demonstrates the application of Microsoft Power BI to patient safety and clinical governance analytics.

Through data preparation, validation, modelling, DAX calculations and interactive dashboard development, the project transforms multiple NHS England datasets into an accessible analytical resource.

By examining incident volumes, degrees of harm, reporting trends, organisational variation and Never Events, the project demonstrates how healthcare analytics can support patient safety monitoring and evidence-informed quality improvement.

It also highlights the importance of responsible data interpretation when analysing reported incidents and examining variation across healthcare organisations.

---

Developed by Alpha-rammy | Healthcare Analytics & Business Intelligence Portfolio
