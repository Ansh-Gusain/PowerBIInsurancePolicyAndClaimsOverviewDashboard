# Insurance Policy & Claims Overview Dashboard
<img width="1259" height="800" alt="image" src="https://github.com/user-attachments/assets/a0747ed6-9249-4c03-b7c0-69888278361f" />


An interactive **Power BI dashboard** built to explore insurance policy performance, customer demographics, premium and coverage amounts, and claim activity. The project demonstrates an end-to-end Business Intelligence workflow using **Microsoft SQL Server** as the data source and **Power BI Desktop** for data modelling, analysis, and visualization.

## Project Overview

The objective of this project is to turn raw insurance data into an interactive report that makes key business metrics easier to monitor and compare. The report focuses on understanding the insurance portfolio, customer profile, policy distribution, and claims.

The dashboard supports analysis of:

- **Policy overview:** policy volume and distribution across policy categories.
- **Customer analysis:** customer count, gender distribution, and age-based segmentation.
- **Premium and coverage:** premium collection and coverage amount across relevant categories.
- **Claims analysis:** claim amounts and claim distribution by available claim attributes.
- **Interactive exploration:** filtering and comparing report data using Power BI slicers and visuals.

> The report is intended for analytical exploration. No fixed business conclusions or KPI values are stated here because results depend on the selected filters and the underlying dataset.

## Data Source

The project uses the InsuranceData.csv dataset. The CSV data was first imported into a **Microsoft SQL Server** database. Power BI Desktop was then connected to SQL Server to retrieve the data and build the report.

## Project Workflow

The report was developed through the following steps:

1. **Data preparation:** Started with the raw insurance CSV dataset.
2. **SQL Server import:** Imported the dataset into a table in Microsoft SQL Server.
3. **Power BI connection:** Connected Power BI Desktop to the SQL Server database and loaded the insurance data.
4. **Data preparation in Power BI:** Reviewed the loaded fields and prepared the data for reporting.
5. **DAX calculations:** Created measures and calculated fields for important insurance and customer metrics.
6. **Report development:** Designed visuals and interactive filters to explore policies, customers, premiums, coverage, and claims.
7. **Analysis:** Used the report to compare insurance metrics across the available categories and customer segments.

## Dashboard Highlights

The report brings together the following areas of analysis:

| Analysis area | What it helps understand |
|---|---|
| Policy overview | Overall policy portfolio and policy-type distribution |
| Customer demographics | Customer distribution by gender and age |
| Age segmentation | Comparison of younger and senior customer groups |
| Premium analysis | Premium contribution across policy categories |
| Coverage analysis | Insurance coverage represented in the dataset |
| Claims overview | Claim volume and claim amounts across available categories |

The report is interactive: users can apply slicers and select chart elements to explore how the metrics change across different segments.

## Tools & Technologies

- **Microsoft SQL Server** — storing and managing the source dataset.
- **Microsoft Power BI Desktop** — connecting to SQL Server and building the report.
- **DAX (Data Analysis Expressions)** — creating measures and calculated metrics.
- **Power Query** — data preparation and transformation within Power BI.
- **CSV** — initial source data format.

## Repository Structure

The repository is intended to keep the source dataset, Power BI report, and supporting dashboard images organized:

```text
PowerBIInsurancePolicyAndClaimsOverviewDashboard/
│
└── InsuranceData.csv              # Source insurance dataset
│
└── InsuranceDashboard.pbix        # Power BI report file
│
└── README.md                      # Project documentation
```

*File and folder names above describe the recommended project layout. Update them if your uploaded files use different names.*

## How to View the Report

1. Download or clone this repository.
2. Open the .pbix file in **Power BI Desktop**.
3. If you want to refresh the report, configure the SQL Server data source using your own server and database details.
4. Apply the required filters and interact with the report visuals to explore the insurance data.

**Note:** SQL Server connection details are environment-specific. Do not publish database credentials, passwords, or sensitive connection strings in this repository.

## Key Learning Outcomes

- Importing and managing CSV data in Microsoft SQL Server.
- Connecting Power BI Desktop to a relational database.
- Preparing data for analysis in Power Query.
- Creating analytical measures using DAX.
- Designing interactive dashboards for business reporting.
- Presenting insurance policy, customer, premium, coverage, and claims information in a single report.

---

**Project:** Power BI Insurance Policy & Claims Overview Dashboard  
**Author:** [Ansh Gusain](https://github.com/Ansh-Gusain)
