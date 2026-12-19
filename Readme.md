
SafetyIQ — Patient Safety & Clinical Risk Intelligence

Project Overview

SafetyIQ is a healthcare analytics project developed in Microsoft Power BI to examine NHS patient safety incident reporting and Never Events.

The project analyses incident volumes, degrees of harm, monthly reporting patterns and organisational variation to identify patient safety concerns and generate insights that can support clinical governance, risk monitoring and quality improvement.


Business Problem

Patient safety incidents provide important information about potential weaknesses in healthcare delivery. However, incident counts alone do not explain the nature, distribution or patterns of reported harm.

Healthcare organisations need clear analytical reporting to:

- Monitor patient safety incident trends over time.
- Understand the distribution of incidents by degree of harm.
- Identify recurring Never Event categories.
- Examine variation in reported incidents across NHS organisations.
- Support clinical governance, safety monitoring and quality improvement.

SafetyIQ addresses these needs through interactive Power BI dashboards that transform NHS incident reporting data into accessible and actionable insights.


Project Objectives

The project was designed to:

- Analyse NHS patient safety incident reporting patterns from January 2021 to December 2024.
- Examine the distribution of reported incidents across different degrees of harm.
- Monitor monthly changes in incident reporting.
- Explore variations in reported incident volumes across NHS organisations.
- Analyse Never Event categories and their reported frequency.
- Identify patterns that may warrant further investigation by patient safety and clinical governance teams.
- Present findings through interactive Power BI dashboards to support evidence-informed decision-making and quality improvement.

Data Sources

SafetyIQ uses publicly available NHS England patient safety datasets.

1. Monthly Counts of Incidents by NHS Trusts

- Source: NHS England
- Period: January 2021 – December 2024
- Content: Monthly reported incident totals by NHS organisation, including breakdowns by degree of harm.
- Purpose: Analyse incident volumes, harm distribution, monthly trends and organisational variation.

2. NRLS Monthly Report England

- Source: NHS England
- Period: January 2021 – December 2024
- Content: Monthly incident records grouped by degree of physical harm and reporting source.
- Purpose: Examine national incident reporting patterns and harm classifications.

3. Provisional Never Events Data

- Source: NHS England
- Reporting period: 1 April – 31 October 2024
- Content: Reported Never Events by month, category and provider.
- Purpose: Examine recurring Never Event categories, monthly patterns and provider-level reporting.

Data interpretation: These datasets have different reporting structures and purposes. They are analysed separately where appropriate. Never Events figures are provisional and should not be interpreted as risk-adjusted measures of provider safety performance.

Tools & Technologies

Tool| Purpose
Microsoft Power BI Desktop| Data modelling, DAX calculations and interactive dashboard development
Power Query| Data import, cleaning, transformation and validation
DAX| Measures, calculations and time-based analysis
Microsoft Excel / CSV| Working with downloaded NHS England datasets
GitHub| Project documentation and version control
AI assistance with  documentation and troubleshooting

The analysis and dashboards were developed in Power BI, with Power Query used for data preparation and DAX used for analytical calculations.


Data Preparation & Validation

Data preparation was carried out in Power Query before loading the datasets into the Power BI data model.

The process included:

- Importing the NHS England datasets into Power BI.
- Assigning appropriate data types to dates, organisation identifiers, text fields and numerical fields.
- Checking column quality to identify missing values and data errors.
- Validating incident totals by comparing monthly totals against the sum of the five harm categories.
- Checking for duplicate records using relevant organisation, month and dataset identifiers.
- Confirming that the reporting periods covered the expected months.
- Reviewing Never Events monthly, category and provider totals for consistency.

These checks helped establish confidence in the data used for the dashboard calculations and visualisations.


Data Model

The SafetyIQ data model was developed in Power BI to organise the datasets and support consistent analysis.

The model includes:

- Fact_Incidents: Monthly incident totals by NHS organisation and degree of harm.
- NRLS_Monthly: Monthly incident records grouped by physical harm category and reporting source.
- Fact_NeverEvents_Monthly: Monthly Never Event counts.
- Fact_NeverEvents_Category: Never Event counts by category.
- Fact_NeverEvents_Provider: Never Event counts by reporting provider.
- Dim_Date: A calendar table used to support date-based analysis and time intelligence.
- Harm_Category: A supporting table used to display all five degrees of harm consistently.
- SafetyIQ_Measures: A dedicated table containing the project's DAX measures.

The date table is connected to the main incident, NRLS and monthly Never Events tables through their respective date fields. The Never Events category and provider tables are analysed separately because they do not share the same monthly date structure.

This structure supports the dashboard calculations while keeping datasets with different reporting structures distinct.


Dashboard Features

SafetyIQ contains two interactive Power BI dashboard pages.

1. Patient Safety & Harm Intelligence

This dashboard provides an overview of reported patient safety incidents across NHS organisations.

Key features include:

- Total reported incident volume.
- Incident counts and percentages across five degrees of harm.
- Monthly patient safety incident trends.
- Monthly incident breakdown by degree of harm.
- Top 10 NHS organisations by reported incident volume.
- Month and organisation slicers for interactive exploration.
- Key insights and interpretation notes.

2. Never Events Intelligence

This dashboard focuses on reported Never Events between April and October 2024.

Key features include:

- Total reported Never Events.
- Average and highest monthly Never Event counts.
- Number of providers reporting Never Events.
- Never Events by category.
- Monthly Never Events trend.
- Top 10 providers by reported Never Event count.
- Month slicer for interactive exploration.

Both dashboards use a consistent monochrome design to support clear presentation and interpretation of the findings.

Dashboard Previews

1. Patient Safety & Harm Intelligence

"SafetyIQ Patient Safety and Harm Intelligence Dashboard" (patient-safety-harm-intelligence.png)

2. Never Events Intelligence

"SafetyIQ Never Events Intelligence Dashboard" (never-events-intelligence.png)

Key Findings

Never Events Analysis (April–October 2024)

The analysis identified 225 provisional Never Events across the reporting period.

The leading categories were:

- Wrong site surgery: 101 events.
- Retained foreign object post procedure: 67 events.

Together, these two categories accounted for most of the reported Never Events, highlighting areas that warrant particular attention in patient safety reviews.

These findings describe reported events and should not be interpreted as risk-adjusted comparisons of provider safety performance.

Key Findings

1. Patient Safety Incident and Harm Analysis (January 2021–December 2024)

The analysis identified approximately 10 million reported patient safety incidents across the reporting period.

The distribution by degree of harm was:

Degree of harm| Reported incidents| Percentage
No harm| 7.0 million| 69%
Low harm| 2.7 million| 27%
Moderate harm| 361,000| 3.53%
Severe harm| 40,000| 0.4%
Fatal| 36,000| 0.4%

Key observation: No-harm incidents represented the largest proportion of reported incidents, followed by low-harm incidents. Severe and fatal incidents represented much smaller proportions of the overall reporting volume but remain important categories for patient safety monitoring and clinical review.

2. Monthly and Annual Incident Trends

The monthly trend analysis identified two of the highest reporting months:

- May 2022: 190,151 reported incidents.
- May 2023: 190,141 reported incidents.

Annual incident reporting also increased over the period:

- 2021: 2,289,400 reported incidents.
- 2024: 2,741,723 reported incidents.

This represents an increase of approximately 19.8% between 2021 and 2024. The change highlights the importance of monitoring reporting patterns over time, while recognising that changes in reporting activity may not necessarily indicate changes in underlying patient harm.

3. Organisational Variation

The dashboard identified the following organisations with the highest reported incident volumes:

- Manchester University: 196,400 incidents.
- University Hospitals Birmingham: 188,186 incidents.

These figures demonstrate variation in reported incident volumes across NHS organisations. However, higher reporting counts should not automatically be interpreted as poorer safety performance, as organisation size, patient activity and reporting practices may influence the figures.

4. Never Events Analysis (April–October 2024)

The analysis identified 225 provisional Never Events across the reporting period.

The leading categories were:

- Wrong site surgery: 101 events.
- Retained foreign object post procedure: 67 events.

Together, these two categories accounted for most of the reported Never Events, highlighting areas that warrant particular attention in patient safety reviews.

These findings describe reported events and should not be interpreted as risk-adjusted comparisons of provider safety performance.


Limitations

The findings from SafetyIQ should be interpreted in the context of the following limitations:

1. Incident reporting does not represent all patient harm: The datasets contain reported incidents. Not every incident may be reported, so recorded volumes may differ from the true occurrence of patient harm.

2. Reporting culture and activity: Differences in reporting volumes across NHS organisations may reflect organisation size, patient activity and reporting practices. Higher counts do not necessarily indicate poorer patient safety performance.

3. No risk-adjusted organisational comparisons: The analysis uses reported counts rather than rates based on patient activity or other appropriate denominators. It therefore cannot establish which organisations have higher underlying safety risks.

4. Provisional Never Events data: The Never Events dataset covers April to October 2024 and is provisional. The figures may be subject to review and should not be treated as final annual totals.

5. Different reporting datasets: The main incident dataset, NRLS monthly report and Never Events data have different structures and reporting purposes. Their figures should not be combined as though they represent separate, non-overlapping events.

6. Limited causal interpretation: The dashboards identify patterns and variation in reported incidents but do not establish the causes of incidents or determine whether harm was avoidable.

7. Governance & Ethical Considerations

SafetyIQ uses publicly available, aggregated NHS England data for analytical and educational purposes.

The project follows these principles:

- Data privacy: No patient-identifiable information is used in the analysis.
- Confidentiality: The project does not attempt to identify individual patients or disclose confidential clinical information.
- Responsible interpretation: Reported incident counts are presented with appropriate context and are not treated as definitive measures of patient safety performance.
- Data integrity: Data preparation and validation checks were carried out to support the accuracy and consistency of the analysis.
- Ethical reporting: Findings are presented objectively, avoiding unsupported conclusions about individual NHS organisations or healthcare professionals.
- Transparency: Data sources, reporting periods and analytical limitations are documented to help users understand the scope of the project.

The project is intended to demonstrate responsible healthcare data analysis and support evidence-informed patient safety discussions. 

Business Value

SafetyIQ demonstrates how publicly available healthcare data can be transformed into structured patient safety intelligence through Power BI.

The dashboards provide several potential benefits:

- Improved visibility: Brings incident volumes, harm categories and Never Event patterns into an accessible reporting environment.
- More efficient monitoring: Interactive dashboards allow users to explore reporting trends without manually reviewing multiple datasets.
- Evidence-informed prioritisation: Highlights incident categories and reporting patterns that may warrant further clinical investigation.
- Support for clinical governance: Provides an analytical resource for patient safety discussions, incident reviews and quality improvement planning.
- Organisational insight: Makes variations in reported incident volumes visible while encouraging appropriate interpretation of the figures.

The project demonstrates the potential of business intelligence tools to improve access to healthcare information and support more informed patient safety decisions.

Repository Structure

SafetyIQ-Patient-Safety-and-Clinical-Risk-Intelligence/
│
├── images/
│   ├── patient-safety-harm-intelligence.png
│   └── never-events-intelligence.png
│
├── SafetyIQ.pbix
│
└── README.md

The repository contains the Power BI report, dashboard preview images and project documentation.

Conclusion

SafetyIQ demonstrates the application of Microsoft Power BI to healthcare data analytics, focusing on NHS patient safety incident reporting, degrees of harm, monthly trends, organisational variation and Never Events.

Through data preparation, validation, data modelling, DAX calculations and interactive dashboard development, the project transforms multiple NHS England datasets into an accessible analytical resource.

The project has strengthened my practical understanding of healthcare data analysis and demonstrated how business intelligence can support patient safety monitoring, clinical governance and quality improvement.

SafetyIQ also reinforces the importance of responsible data interpretation, particularly when analysing reported incidents and comparing healthcare organisations.


