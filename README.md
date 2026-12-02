# Integrated FP&A | Budgeting, Forecasting & Scenario Planning

![Executive Overview](Images/executive-overview.png)

## Project Overview

An end-to-end Financial Planning and Analysis (FP&A) solution integrating financial modelling, business intelligence, statistical forecasting, workforce budgeting and enterprise risk analysis within a unified decision-support framework.

The system connects historical financial performance, departmental budgets, rolling forecasts, profitability analysis, cash flow management and scenario planning to support evidence-based strategic and operational decisions.

The project is based on Asteria Consumer Group, a fictional enterprise operating across four business units, using synthetic financial and operational datasets to simulate a realistic corporate planning environment.

## Business Problem

Traditional financial planning processes often rely on fragmented spreadsheets, disconnected departmental budgets and static reporting systems. These limitations create challenges in:

- Monitoring financial performance against strategic targets.
- Identifying revenue and expenditure variances.
- Forecasting future financial and operational performance.
- Optimising workforce budgets and resource allocation.
- Managing liquidity and working capital requirements.
- Evaluating financial risks under changing business conditions.

This solution addresses these challenges by integrating financial data, predictive analytics, business intelligence and scenario modelling into a centralised analytical framework.

## Project Objectives

- Develop an integrated enterprise budgeting and forecasting framework.
- Analyse actual financial performance against approved budgets.
- Generate an 18-month rolling financial forecast.
- Evaluate workforce headcount, payroll and operating expenditure.
- Monitor profitability, liquidity and working capital.
- Quantify financial uncertainty through Monte Carlo simulation.
- Deliver actionable management insights through interactive dashboards.
- Establish automated financial validation and data-quality controls.

## Executive Financial Performance

The baseline case study produces the following FY2026 financial outlook:

| Financial KPI | Result |
|---|---:|
| Forecast Revenue | TRY 1.79 billion |
| Revenue Variance vs Budget | -2.6% |
| Forecast EBITDA | TRY 164.4 million |
| EBITDA Variance vs Budget | +3.5% |
| EBITDA Margin | 9.2% |
| Base Scenario Ending Cash | TRY 245.6 million |
| Average Champion Forecast Accuracy | 97.7% |
| Probability of EBITDA Below Budget | 47.6% |

### Key Business Insights

- Revenue is forecast to remain below the approved budget, indicating a commercial performance gap.
- Operating expenditure discipline supports EBITDA performance above budget despite weaker revenue.
- The base-case scenario maintains positive ending cash and liquidity.
- Downside risk remains material, highlighting the importance of continuous financial monitoring.
- Management priorities include revenue recovery, margin protection, working capital optimisation and rolling forecast governance.

## Solution Architecture

![Solution Architecture](Images/solution-architecture.png)

The analytical framework integrates source data, financial transformations, forecasting models, validation controls and executive reporting.

**Financial Data → Data Processing → Financial Modelling → Predictive Analytics → Scenario Simulation → Business Intelligence → Strategic Decisions**

The pipeline generates and validates financial and operational datasets, processes analytical outputs through Python and SQL, and delivers reporting solutions through Excel, Power BI and executive management reports.

## Project Scope

| Component | Coverage |
|---|---|
| Historical Financial Data | 42 months |
| Historical Period | January 2023 – June 2026 |
| Annual Budget | FY2026 |
| Rolling Forecast | 18 months |
| Forecast Period | January 2026 – June 2027 |
| Business Units | 4 |
| Financial Scenarios | 4 |
| Monte Carlo Simulations | 5,000 |
| Automated Financial Controls | 17 |
| Excel Workbook Sheets | 31 |
| Power BI Report Pages | 11 |
| DAX Measures | 40 |
| Power BI Visualisations | 89 |

## Core Analytical Modules

### 1. Financial Planning and Budgeting

Integrates departmental and business-unit budgets with financial performance objectives.

- Revenue and expenditure planning
- Departmental budget allocation
- Operating expenditure analysis
- Capital expenditure planning
- Financial assumptions and budget governance

### 2. Financial Performance and Variance Analysis

Evaluates financial performance against approved budgets to identify underlying business drivers.

- Budget versus actual analysis
- Revenue and profitability assessment
- Gross profit and EBITDA analysis
- Operating expenditure variance
- Departmental performance analysis
- Business-unit financial performance

![Budget vs Forecast](Images/budget-vs-forecast.png)

### 3. Workforce Planning and Financial Analytics

Integrates workforce-related expenditure into the enterprise financial planning process.

- Workforce headcount planning
- Payroll expenditure modelling
- Workforce budgeting
- Employee-related operating expenditure
- Workforce cost implications for financial forecasts

This module demonstrates the relationship between workforce planning, operational resource requirements and enterprise financial performance.

### 4. Predictive Analytics and Rolling Forecasting

Statistical forecasting techniques are applied to historical financial data to generate business-unit-level forecasts.

Forecast performance is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)
- Forecast bias
- Combined model governance scoring

#### Champion Forecast Models

| Business Unit | Selected Model | WAPE |
|---|---|---:|
| Digital Commerce | Linear Trend + Seasonality | 1.0% |
| Retail Stores | Linear Trend + Seasonality | 2.8% |
| Subscription Services | Log-Ridge Seasonal | 3.6% |
| Wholesale | Log-Ridge Seasonal | 1.7% |

The champion-model selection framework supports business-unit-specific forecasting rather than applying a single forecasting methodology across all operations.

### 5. Scenario Planning and Sensitivity Analysis

Four integrated financial scenarios are used to evaluate performance under alternative business conditions.

| Scenario | Business Context |
|---|---|
| Upside | Favourable commercial and operational conditions |
| Base | Expected financial performance |
| Downside | Adverse revenue, cost and working capital conditions |
| Stress | Significant financial and operational pressure |

Scenario assumptions incorporate:

- Revenue and pricing changes
- Gross margin fluctuations
- Operating expenditure
- Capital expenditure
- Accounts receivable and payable
- Inventory management
- Cash flow and liquidity

### 6. Monte Carlo Risk Simulation

A 5,000-trial Monte Carlo simulation evaluates financial uncertainty and the probability of adverse outcomes.

The risk framework supports:

- Probability-based financial decision-making
- EBITDA risk assessment
- Downside scenario evaluation
- Financial uncertainty analysis
- Management risk prioritisation

![Scenario and Risk Analysis](Images/scenario-risk.png)

### 7. Cash Flow and Working Capital Management

Analyses financial sustainability through integrated liquidity and working capital modelling.

Key analytical areas include:

- Cash flow forecasting
- Net working capital
- Days Sales Outstanding (DSO)
- Days Inventory Outstanding (DIO)
- Days Payable Outstanding (DPO)
- Capital expenditure and cash requirements
- Scenario-based liquidity analysis

## Business Intelligence and Management Reporting

### Power BI Dashboard

The Power BI solution provides an integrated reporting environment containing 11 report pages, 40 reusable DAX measures, nine semantic model tables and 89 visualisations.

Dashboard pages include:

1. Executive Overview
2. Revenue & Margin
3. P&L Waterfall
4. Budget vs Actual
5. Rolling Forecast
6. Department Performance
7. Business Unit Analysis
8. Cash & Working Capital
9. Operating Expense
10. Long-Range Trends
11. Scenario Planning & Risk

The reporting framework supports financial performance monitoring, management reporting, variance investigation and strategic decision-making.

[Explore Power BI Project](PowerBI/Integrated_FPA_PBIP/)

[View DAX Measure Catalogue](PowerBI/Integrated_FPA_Measures.dax)

[Download Power BI Project](PowerBI/Integrated_FPA_Planning_PBIP.zip)

### Excel Financial Planning Model

The integrated Excel workbook contains 31 worksheets covering financial planning, forecasting, reporting and validation.

![Excel Financial Dashboard](Images/excel-fpa-dashboard.png)

The workbook includes:

- Executive financial dashboard
- Income statement and profitability analysis
- Budget variance reporting
- Rolling financial forecasts
- Revenue and operating expenditure drivers
- Workforce and payroll planning
- Capital expenditure
- Cash flow and working capital
- Scenario controls
- Forecast model performance
- Risk analysis and financial validation

[Explore Excel Financial Model](Excel/Integrated_FP&A_Budgeting_Forecasting_Scenario_Planning_Model.xlsx)

## Data Engineering and Financial Governance

The analytical pipeline uses structured data processing, SQL-based transformations and automated validation to support consistency and reliability across financial outputs.

The original project reports successful completion of all 17 automated financial and data-quality controls.

Validation areas include:

- Historical data and forecast coverage
- Referential integrity
- Financial reconciliation
- Gross profit and EBITDA identities
- Net income calculations
- Cash flow reconciliation
- Working capital integrity
- Forecast model selection
- Scenario consistency
- Budget approval validation
- Monte Carlo simulation integrity

Additional input controls reject invalid financial observations and ambiguous aggregation dimensions to reduce the risk of unreliable management reporting.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Financial modelling and analytical automation |
| Pandas | Data processing and transformation |
| NumPy | Numerical analysis and simulation |
| Scikit-learn | Predictive modelling |
| Statsmodels | Statistical forecasting |
| SQL | Financial data extraction and transformation |
| SQLite | Relational data management |
| Microsoft Excel | Budgeting and financial modelling |
| Power BI | Business intelligence and reporting |
| DAX | Financial KPI calculations and semantic modelling |
| Jupyter Notebook | Exploratory and reproducible analysis |
| Pytest | Automated testing and validation |
| GitHub Actions | Workflow automation |
| Ruff | Code quality management |
| Microsoft PowerPoint | Executive communication |

## Business Applications

The integrated analytical methodology can be adapted across multiple industries and business functions.

| Domain | Potential Application |
|---|---|
| Banking and Financial Services | Financial forecasting, expense planning and risk analysis |
| FinTech | Revenue modelling and scenario planning |
| Financial Planning & Analysis | Budgeting, profitability and rolling forecasts |
| Human Resources | Workforce budgeting and payroll planning |
| Business Consulting | Enterprise performance and strategic analysis |
| Retail | Revenue forecasting and operational expenditure |
| Corporate Finance | Cash flow, liquidity and capital expenditure |
| Business Intelligence | Management dashboards and performance reporting |

## Executive Reporting

The project includes management-focused deliverables designed to communicate complex analytical findings to business stakeholders.

- [English Executive Presentation](Presentation/Integrated_FPA_Budgeting_Forecasting_Scenario_Planning_Professional_Deck_EN.pptx)
- [Turkish Executive Presentation](Presentation/Entegre_FPA_Butceleme_Tahminleme_Senaryo_Planlama_Profesyonel_Sunum_TR.pptx)
- [Executive Financial Report](Reports/Integrated_FPA_Executive_Report_12_Page_Vector_HD.pdf)

## Repository Structure

| Directory | Description |
|---|---|
| Data/ | Synthetic financial and operational datasets |
| Docs/ | Technical methodology and governance documentation |
| Excel/ | Integrated financial planning workbook |
| Images/ | Dashboard and analytical visualisations |
| Notebooks/ | Reproducible analytical notebooks |
| PowerBI/ | Semantic models, dashboards and DAX measures |
| Presentation/ | Executive management presentations |
| Python/ | Financial modelling and forecasting scripts |
| QA/ | Quality assurance resources |
| Reports/ | Executive financial reports |
| SQL/ | Database schemas, queries and analytical views |
| Tools/ | Reporting and artifact generation tools |

## Installation and Reproducibility

Python 3.12 and Node.js are recommended.

Create a virtual environment:

`python -m venv .venv`

Activate the environment on macOS or Linux:

`source .venv/bin/activate`

Install project dependencies:

`pip install -r requirements.txt`

Execute the analytical pipeline:

`make pipeline`

Run automated validation tests:

`make test`

Optional deliverable generation:

- `make excel`
- `make pbip`
- `make presentations`
- `make report`

## Documentation

- [Executive Summary](Docs/executive_summary.md)
- [Technical Methodology](Docs/methodology.md)
- [Data Dictionary](Docs/data_dictionary.md)
- [KPI Dictionary](Docs/kpi_dictionary.md)
- [Forecast Model Governance](Docs/forecast_model_governance.md)
- [Scenario Methodology](Docs/scenario_methodology.md)
- [Excel User Guide](Docs/excel_guide.md)
- [Power BI User Guide](Docs/power_bi_guide.md)
- [Quality Assurance](Docs/quality_assurance.md)

## Potential Future Enhancements

- Advanced workforce optimisation and resource allocation
- Machine learning-based financial anomaly detection
- Automated financial management commentary
- Dynamic workforce demand forecasting
- Microsoft Fabric integration
- Cloud-based financial data pipelines
- Interactive scenario assumption management
- Automated financial reporting and alerting

## Analytical Competencies Covered

Financial Planning & Analysis • Business Analytics • Financial Modelling • Workforce Budgeting • Predictive Analytics • Statistical Forecasting • Scenario Planning • Risk Analytics • Business Intelligence • Data Engineering • Semantic Modelling • Reporting Automation • Strategic Decision Support

## Data Disclaimer

All financial transactions, company information, operational assumptions and analytical results are based on synthetic data. The project is intended for educational and professional portfolio purposes and does not represent the actual financial performance of a real organisation.

## Attribution and Licence

The baseline project, analytical implementation and original deliverables were developed by Murat Miraç Gedik.

This repository is maintained as an analytical learning and portfolio development project. The reported baseline results are derived from the original implementation.

The project is distributed under the MIT licence. Original copyright and licence notices are retained.

[View MIT Licence](LICENSE)
