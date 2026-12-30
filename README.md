# HUL Capital Budgeting | Scenario & Sensitivity Analysis

**An Excel-Based Capital Investment Appraisal & FP&A Portfolio Project**

> **Disclaimer:** This is an independently developed, illustrative financial modelling project based on a hypothetical manufacturing expansion at Hindustan Unilever Limited (HUL). It is not an actual HUL investment proposal or an HUL-endorsed analysis.

---


## 1. Project Overview

This project presents an Excel-based capital budgeting model developed to evaluate the financial feasibility of a hypothetical automated manufacturing-line expansion at Hindustan Unilever Limited (HUL).

The model integrates operating assumptions, incremental cash flow forecasting, investment appraisal, scenario analysis, and sensitivity testing to support a structured capital allocation decision.

The analysis covers an eight-year investment horizon, evaluating the project's expected financial returns, key value drivers, and potential downside risks. It concludes with an executive investment recommendation supported by financial metrics and sensitivity analysis.


## 2. Business Problem & Objective

### Business Case

The proposed investment involves establishing an automated manufacturing line to expand production capacity and improve operational efficiency. The project is expected to generate incremental revenue through increased production while delivering operating cost savings through automation and process improvements.

The financial feasibility of the investment is assessed by evaluating whether the expected incremental cash flows justify the initial capital expenditure and working capital requirements.

### Investment Decision Assessment

Investment decisions require an assessment of:

1. Initial capital expenditure and working capital requirements.
2. Incremental revenue and operating profitability.
3. Future operating cash flows.
4. Cost of capital and expected investment returns.
5. Financial risks arising from changes in key assumptions.

### Core Investment Question

**Does the proposed investment generate sufficient incremental cash flows to justify its initial investment, considering the cost of capital and potential downside risks?**

The model addresses this question through discounted cash flow analysis and investment appraisal techniques.

---

## 3. Model Architecture

The Excel workbook is organised into eight interconnected worksheets.

| Worksheet | Description |
|---|---|
| `Cover` | Project overview, workbook navigation, and basis of preparation |
| `Control` | Model configuration, reporting timeline, formatting conventions, and named ranges |
| `P_Exec_DashBoard` | Executive investment recommendation, KPIs, and NPV sensitivity chart |
| `I_Inputs` | Historical financial references and project-level assumptions |
| `C_Project_FCF_Model` | Incremental operating cash flows, depreciation, working capital, and UFCF calculations |
| `C_Valuation_Metrics` | Investment appraisal metrics and CapEx/PPE schedule |
| `C_Sensitivity_Scenarios` | Two-way sensitivity analysis and stress scenario evaluation |
| `Model Audit` | Financial model integrity and consistency checks |

### Model Workflow

The model follows a structured financial analysis process, beginning with historical financial references and project-level assumptions. These inputs drive the incremental cash flow forecast, which forms the basis for investment appraisal, scenario analysis, and the executive investment recommendation.

The Model Audit worksheet provides additional consistency checks across the calculations.

<img width="1442" height="245" alt="image" src="https://github.com/user-attachments/assets/6bccb272-5f38-4910-944b-41ccbc3248a1" />


---

## 4. Key Assumptions & Data Sources

The model combines historical financial information from HUL with illustrative project-level assumptions.

### 4.1 Key Financial & Operating Assumptions

| Parameter | Base-Case Assumption | Basis |
|---|---:|---|
| Initial Capital Expenditure | ₹50 Cr | Illustrative assumption |
| Project Economic Life | 8 Years | Illustrative assumption |
| Year 1 Capacity Utilisation | 60% | Illustrative assumption |
| Year 2 Capacity Utilisation | 80% | Illustrative assumption |
| Year 3 Onwards Utilisation | 90% | Illustrative assumption |
| Incremental EBITDA Margin | 23.35% | Based on HUL FY26 operating EBITDA calculation |
| Annual Operating Cost Savings | ₹14 Cr | Illustrative assumption |
| Corporate Tax Rate | 25.17% | Model assumption based on the stated tax regime |
| Weighted Average Cost of Capital | 11.50% | Illustrative placeholder |
| Annual Maintenance CapEx | 5% of Initial Gross Block | Illustrative assumption |
| Terminal / Salvage Value | 0% | Conservative assumption |

### 4.2 Historical Financial References

Selected financial information from HUL's FY26 Annual Report has been used to establish reference benchmarks for the model. These include revenue from operations, operating EBITDA, net property, plant and equipment, and working capital components such as inventories, trade receivables, and trade payables.

### 4.3 Assumption Classification

The model distinguishes between historical financial information sourced from HUL's published financial statements and illustrative project-level assumptions developed specifically for this case study.

Project-specific assumptions include capital expenditure, manufacturing capacity, utilisation, revenue realisation, operating savings, and asset useful lives. These are independently developed assumptions and do not represent actual HUL project disclosures.

The model also incorporates an illustrative WACC of 11.5%, which serves as a placeholder pending a detailed cost-of-capital calculation.

### Working Capital Approach

The model estimates initial working capital requirements using inventory and trade receivables relative to revenue.

Trade payables are excluded from the project-level working capital assumption as a conservative simplification, recognising that a newly established manufacturing line may not immediately benefit from HUL's existing supplier credit arrangements.

---

## 5. Financial Modelling Methodology

The model estimates incremental unlevered free cash flows over an eight-year operating horizon.

### 5.1 Revenue Forecasting

Incremental revenue is calculated using three primary operating drivers:

- Incremental production capacity
- Capacity utilisation
- Net revenue realisation per unit

**Revenue = Production Capacity × Capacity Utilisation × Net Realisation**

The model incorporates a gradual capacity utilisation ramp-up during the initial operating years.

### 5.2 Operating Profitability

Incremental EBITDA is estimated using the assumed operating EBITDA margin and annual operating cost savings.

**Incremental EBITDA = Incremental Revenue × EBITDA Margin + Operating Cost Savings**

This approach captures both incremental sales profitability and assumed operational efficiencies.

### 5.3 Depreciation

Capital expenditure is allocated across major asset categories:

- Civil works and buildings
- Manufacturing machinery
- Automation and related assets

Depreciation is calculated using the straight-line method over the assumed useful life of each asset category.

Maintenance capital expenditure is also incorporated into the depreciation schedule.

### 5.4 Taxation & NOPAT

Incremental EBIT is calculated after deducting depreciation from EBITDA.

Taxes are calculated using the modelled corporate tax rate.

**NOPAT = EBIT − Taxes on EBIT**

### 5.5 Unlevered Free Cash Flow

The model calculates incremental UFCF using the following approach:

**UFCF = NOPAT + Depreciation − Capital Expenditure − Change in Net Working Capital + After-Tax Salvage Value**

The cash flow forecast includes:

- Initial capital expenditure
- Initial working capital investment
- Incremental operating cash flows
- Annual maintenance capital expenditure
- Working capital recovery at the end of the project
- Terminal value assumptions

### 5.6 Discounted Cash Flow Valuation

Annual unlevered free cash flows are discounted using the assumed weighted average cost of capital.

**NPV = Present Value of Future UFCF − Initial Investment**

The valuation considers both the timing and magnitude of expected cash flows.

### Incremental Free Cash Flow Schedule

<img width="1777" height="492" alt="image" src="https://github.com/user-attachments/assets/3c73482d-d0fc-4b21-ab5b-761d367bfca0" />


<!-- Replace with:
images/ufcf-schedule.png
-->

---

## 6. Investment Appraisal Results

The model evaluates the proposed investment using multiple capital budgeting techniques.

### 6.1 Base-Case Investment Appraisal

| Metric | Base-Case Result |
|---|---:|
| Initial Capital Expenditure | ₹50 Cr |
| Project Economic Life | 8 Years |
| WACC | 11.50% |
| Net Present Value (NPV) | ₹100.10 Cr |
| Internal Rate of Return (IRR) | 46.28% |
| Modified Internal Rate of Return (MIRR) | 25.83% |
| Profitability Index | 2.63x |
| Simple Payback Period | 2.20 Years |
| Discounted Payback Period | 2.63 Years |
| **Investment Decision** | **ACCEPT** |

*Note: These are illustrative model outputs. Initial capital expenditure excludes the separate initial working capital investment included in Year 0 UFCF.*

### 6.2 Interpretation of Results

**Net Present Value**

The project generates a positive NPV of approximately ₹100.10 Cr under the base-case assumptions.

This indicates that the present value of projected incremental cash inflows exceeds the initial investment requirements.

**Internal Rate of Return**

The projected IRR of 46.28% exceeds the assumed WACC of 11.50%.

This indicates that the modelled investment return exceeds the illustrative hurdle rate.

**Profitability Index**

A profitability index of 2.63x indicates that the present value of future cash inflows is approximately 2.63 times the initial cash outflow.

**Payback Period**

The project achieves:

- Simple payback in approximately 2.20 years.
- Discounted payback in approximately 2.63 years.

### Investment Recommendation

**ACCEPT: Based on the Illustrative Base-Case Assumptions**

The investment demonstrates positive financial returns under the modelled assumptions.


---

## 7. Scenario & Sensitivity Analysis

Capital investment decisions are sensitive to changes in operating performance, project costs, and the discount rate.

The model incorporates both sensitivity analysis and scenario-based stress testing.

### 7.1 Two-Way Sensitivity Analysis

A two-variable sensitivity matrix evaluates the impact of changes in:

1. Weighted Average Cost of Capital (WACC)
2. Incremental EBITDA Margin

The analysis demonstrates how changes in these assumptions affect the project's Net Present Value.

The sensitivity matrix helps identify the relationship between operating profitability, the cost of capital, and investment value.

### Sensitivity Matrix

<img width="1667" height="442" alt="image" src="https://github.com/user-attachments/assets/05809b2e-25a9-424c-86ae-1cf50457262a" />




### 7.2 Scenario Analysis

The model evaluates selected operating and financial stress scenarios.

| Scenario | NPV (₹ Cr) | Change vs Base (₹ Cr) |
|---|---:|---:|
| Base Case | 100.10 | 0.00 |
| Faster Capacity Ramp (70% in Year 1) | 101.35 | +1.25 |
| CapEx Overrun (+20%) | 88.83 | -11.27 |
| Six-Month Launch Delay | 91.55 | -8.56 |
| EBITDA Margin Compression (-300 bps) | 85.95 | -14.15 |

### 7.3 Key Findings

The scenario analysis highlights the project's exposure to operating profitability, capital expenditure, and execution delays.

**EBITDA margin compression represents the largest downside risk among the selected scenarios**, with a 300-basis-point reduction decreasing NPV by approximately ₹14.15 Cr. A 20% capital expenditure overrun reduces NPV by ₹11.27 Cr, while a six-month project delay results in an estimated reduction of ₹8.56 Cr.

Conversely, increasing Year 1 capacity utilisation from 60% to 70% improves NPV by approximately ₹1.25 Cr, indicating a relatively modest benefit from faster initial capacity ramp-up under the modelled assumptions.

Despite these downside scenarios, the project maintains a positive NPV across all selected cases, suggesting financial resilience within the tested assumptions.

### Scenario Analysis Screenshot

<img width="1370" height="471" alt="image" src="https://github.com/user-attachments/assets/cfb1be56-ffa5-4792-b22a-23ce64bd0e4b" />



### Scenario Analysis Limitations

Certain scenario outputs are based on manually executed model runs.

These results must be refreshed when the underlying assumptions change.

Additionally, the six-month launch delay is modelled using an approximate cash flow timing adjustment rather than a complete revision of the operating forecast.

Accordingly, IRR and payback metrics are not calculated for the delayed scenario.

---

## 8. Executive Dashboard & Investment Recommendation

The executive dashboard consolidates the investment appraisal results, key valuation sensitivities, and principal execution risks into a one-page investment committee summary. It provides a decision-oriented view of the project's expected financial returns and the factors most likely to influence investment performance.

### Executive Dashboard
<img width="1707" height="772" alt="image" src="https://github.com/user-attachments/assets/9fef5d60-e5b1-44ef-bced-a3669af333a7" />


### Investment Decision Summary

The model indicates that the proposed investment generates positive value under the illustrative base-case assumptions.

The selected downside scenarios also retain positive NPVs.

However, investment performance remains dependent on:

- Achieving the assumed capacity utilisation ramp.
- Realising projected operating margins.
- Maintaining capital expenditure discipline.
- Avoiding significant project implementation delays.

**Overall Recommendation: ACCEPT, subject to validation of assumptions and further project-level due diligence.**

---

## 9. Excel & FP&A Skills Demonstrated

This project demonstrates the practical application of Excel-based financial modelling and FP&A techniques.

### Financial Modelling

- Driver-based revenue forecasting
- Incremental operating profitability analysis
- Depreciation forecasting
- Net working capital modelling
- Unlevered free cash flow forecasting
- Discounted cash flow valuation
- Capital expenditure and PPE roll-forward schedules

### Investment Appraisal

- Net Present Value (NPV)
- Internal Rate of Return (IRR)
- Modified Internal Rate of Return (MIRR)
- Profitability Index
- Simple Payback Period
- Discounted Payback Period

### Scenario Planning & Analysis

- Two-variable sensitivity analysis
- What-If Analysis Data Tables
- Capital expenditure stress testing
- Operating margin sensitivity
- Project delay analysis
- Investment risk assessment


### Model Integrity & Controls

The workbook includes 12 financial model checks covering selected areas such as:

- Capital expenditure reconciliation
- Working capital assumptions
- Initial cash flow calculations
- NPV reconciliation
- Base-case consistency
- Discounted payback
- Depreciation limits
- Sensitivity analysis relationships
- Delayed project valuation

These checks support model consistency but do not replace a comprehensive independent model review.
<img width="1282" height="857" alt="image" src="https://github.com/user-attachments/assets/bec34e0e-e9d4-4785-9d17-c4cced9bcbc7" />


---

## 10. How to Use the Model

### Step 1: Download & Open the Workbook

Download `HUL_Capital_Budgeting_V1.xlsx` from the repository and open it using Microsoft Excel desktop, which is recommended for the two-variable What-If Data Table.

### Step 2: Review Model Configuration & Assumptions

Begin with the `Cover` and `Control` worksheets to understand the model structure, reporting conventions, and navigation.

Navigate to `I_Inputs` to review the project assumptions, including capital expenditure, capacity utilisation, EBITDA margin, operating savings, working capital, and WACC.

### Step 3: Analyse Cash Flows & Investment Returns

The `C_Project_FCF_Model` worksheet presents the eight-year incremental cash flow forecast, including depreciation, capital expenditure, and working capital movements.

The `C_Valuation_Metrics` worksheet summarises the investment appraisal results, including NPV, IRR, MIRR, profitability index, and payback periods.

### Step 4: Review Scenarios & Executive Dashboard

Use `C_Sensitivity_Scenarios` to assess the impact of changes in WACC, EBITDA margin, and selected stress scenarios.

The `P_Exec_DashBoard` worksheet consolidates the key financial results, investment recommendation, and principal risks.

**Note:** Manually recorded scenario results must be refreshed when underlying assumptions change.

### Step 5: Review Model Integrity

The `Model Audit` worksheet contains formula-based consistency checks designed to identify selected calculation and reconciliation issues.

---

## 11. Model Limitations & Disclaimer

This project is an independently developed financial modelling case study intended for educational and portfolio demonstration purposes. The proposed manufacturing expansion is hypothetical, and project-specific assumptions relating to capital expenditure, production capacity, utilisation, operating savings, and asset lives do not represent actual HUL investment disclosures.

The model incorporates an illustrative WACC of 11.5% rather than a fully derived cost-of-capital estimate. Working capital and tax depreciation calculations also involve simplifying assumptions. Additionally, certain scenario results require manual recalculation, while the six-month project delay is assessed using an approximate cash flow timing adjustment.

Although the workbook includes financial model integrity checks, these cover selected calculations and do not constitute a comprehensive independent model review.

All financial figures are expressed in **₹ Crores**, unless otherwise specified.

**This model should not be interpreted as investment advice or as a recommendation concerning Hindustan Unilever Limited securities.**

---

## 12. References

**Hindustan Unilever Limited — FY26 Annual Report**

The model references HUL's published consolidated financial statements for revenue, operating EBITDA, depreciation, property, plant and equipment, and working capital components.

**Additional References:** The corporate tax assumption is based on the stated Section 115BAA regime. Project-specific operating and investment assumptions are independently developed and documented within the Excel workbook.

---

## 13. About the Author

### CA Geeta Krishna V

**Chartered Accountant | Financial Modelling & FP&A Portfolio Projects**

A qualified Chartered Accountant with a professional background in audit and financial reporting, developing practical financial modelling and FP&A capabilities through independently built projects.

This project was developed to apply capital budgeting, investment appraisal, scenario planning, and financial analysis concepts to a practical business case.

**Connect with me:**

- [LinkedIn](https://www.linkedin.com/in/cageetakrishnav/)
- cageetakrishna@gmail.com
---

*Developed as an independent FP&A and financial modelling portfolio project.*
