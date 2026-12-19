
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
