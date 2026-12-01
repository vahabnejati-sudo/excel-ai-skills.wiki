# Examples, Tutorials & Practical Workflows

This section provides practical examples for using Excel AI Skills to generate professional Excel workbooks, calculate enterprise KPIs and create management dashboards.

## Available Examples

| Example | Application |
|---|---|
| Enterprise KPI Dashboard | Integrated organizational performance |
| Production Report | Production, waste and labor productivity |
| Production Planning | Capacity, scheduling and plan attainment |
| Quality Dashboard | Inspection, conformity and CAPA |
| Financial Report | Profit, loss and budget analysis |
| Manufacturing Cost | Industrial costing and pricing |
| Supplier Evaluation | Supplier performance indicators |
| Customer Complaints | Complaint trends and corrective actions |
| Inventory Analysis | Inventory and warehouse indicators |
| Workforce Analysis | Person-hours and labor productivity |

The first six examples correspond to available executable workbook families or models. Other examples describe workflows that may require customization.

## Example 1 — Enterprise KPI Dashboard

### Generate the Workbook

    python scripts/build_enterprise.py enterprise.xlsx --lang fa --calendar jalali --year 1405 --scope "Factory" --currency IRR

### Requirements

- Approved KPI definitions
- Monthly input data
- Approved targets and limits
- Reporting periods
- Responsible departments
- Supporting evidence

### Expected Output

- Enterprise scorecard
- Monthly KPI selection
- Annual KPI trend
- Structured input records
- KPI catalogue
- Calendar reference

## Example 2 — Production Performance Report

### Generate the Workbook

    python scripts/build_production.py production.xlsx --lang fa --calendar jalali --year 1405

### Example Input

| Parameter | Value |
|---|---:|
| External Material Input | 500 kg |
| Good Output | 475 kg |
| Physical Waste | 25 kg |
| Direct Labor Time | 40 person-hours |

### Expected Calculations

| Indicator | Result |
|---|---:|
| Waste Rate | 5% |
| Material Yield | 95% |
| Labor Productivity | 11.875 kg/person-hour |
| Labor Time per Good kg | 5.053 person-minutes |

These illustrative calculations assume no opening inventory, closing inventory or other material outputs.

### AI Agent Prompt

    Use the excel-professional-master skill.

    Analyze production input, good output, waste and labor hours.

    Generate a Persian Excel workbook with:
    - Raw data preservation
    - Material reconciliation
    - Waste percentage
    - Labor productivity
    - Monthly and annual reports
    - Approved targets
    - Professional charts
    - Automatic calculations
    - Data validation

## Example 3 — Production Planning

### Generate the Workbook

    python scripts/build_planning.py planning.xlsx --lang fa --calendar jalali --year 1405 --scope "Product A" --unit kg

### Expected Output

- Production plan
- Actual versus planned production
- Capacity analysis
- Standard labor time
- Equipment performance
- OEE calculations
- OPC and FPC process register

## Example 4 — Quality Management

### Generate the Workbook

    python scripts/build_quality.py quality.xlsx --lang fa --calendar jalali --year 1405

### Example Input

| Parameter | Value |
|---|---:|
| Required Checks | 200 |
| Evaluated Checks | 180 |
| Passed Checks | 171 |
| Failed Checks | 9 |
| Pending Checks | 20 |

### Expected Calculations

| Indicator | Result |
|---|---:|
| Inspection Coverage | 90% |
| Conformity Rate | 95% |
| Failure Rate | 5% |
| Pending Checks | 20 |

Pending checks must not be classified as accepted.

Product release requires authorized approval.

## Example 5 — Profit and Loss Report

### Generate the Workbook

    python scripts/build_finance.py financial.xlsx --kind pnl --lang fa --calendar jalali --year 1405 --currency IRR

### Example Input

| Parameter | Value |
|---|---:|
| Net Revenue | 1,000,000,000 IRR |
| Cost of Goods Sold | 650,000,000 IRR |
| Operating Expenses | 200,000,000 IRR |

### Expected Calculations

| Indicator | Result |
|---|---:|
| Gross Profit | 350,000,000 IRR |
| Gross Margin | 35% |
| Operating Profit | 150,000,000 IRR |
| Operating Margin | 15% |

These simplified calculations assume no additional operating income or expenses.

## Example 6 — Manufacturing Cost

### Generate the Workbook

    python scripts/build_finance.py costing.xlsx --kind cost --lang fa --calendar jalali --year 1405 --currency IRR

### Example Input

| Parameter | Value |
|---|---:|
| Direct Materials | 300,000,000 IRR |
| Direct Labor | 100,000,000 IRR |
| Eligible Manufacturing Overhead | 100,000,000 IRR |
| Good Production Output | 1,000 units |

### Expected Calculations

| Indicator | Result |
|---|---:|
| Manufacturing Cost | 500,000,000 IRR |
| Manufacturing Cost per Unit | 500,000 IRR |
| Target Gross Margin | 25% |
| Suggested Selling Price per Unit | 666,666.67 IRR |

This example assumes no work-in-progress adjustments, abnormal losses or recoverable by-products.

Selling prices exclude taxes and additional commercial expenses.

## Example 7 — Supplier Performance

### AI Agent Prompt

    Use the excel-professional-master skill.

    Create a supplier performance evaluation workbook.

    Include:
    - Supplier identification
    - Delivery performance
    - Incoming material quality
    - Rejected batches
    - Customer and supplier complaints
    - Approved evaluation criteria
    - Independent targets and limits
    - Monthly and quarterly reporting
    - Dynamic charts
    - Persian right-to-left layout

    Do not invent evaluation weights or acceptance limits.

## Example 8 — Dynamic Persian Excel Dashboard

### AI Agent Prompt

    Use the excel-professional-master skill.

    Generate a native XLSX dashboard that updates
    when new raw data is entered.

    Requirements:
    - Persian right-to-left layout
    - Jalali calendar
    - Monthly, quarterly and annual reporting
    - Filterable raw data
    - Automatic KPI calculations
    - Independent actual, target and limit series
    - Horizontal lines for constant thresholds
    - Editable Excel charts
    - Professional typography and color system
    - Missing data detection
    - Formula validation
    - No unnecessary worksheets

## Workbook Validation

Run the structural workbook audit:

    python scripts/audit_xlsx.py enterprise.xlsx

Run the complete project audit:

    python scripts/audit_project.py

Run Python tests:

    python -m unittest discover -s tests -v

Run calendar tests:

    node --test tests/calendar.test.mjs

Automated validation must be supplemented by opening,
recalculating and reviewing the workbook in Microsoft Excel.

## Download Ready-to-Use Templates

The Enterprise Edition v2.0.0 release includes 18 editable Excel templates across five workbook families.

- Enterprise KPI workbooks
- Production workbooks
- Planning workbooks
- Quality management workbooks
- Financial workbooks

[Download Latest Release](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)

## Additional Documentation

- [Master Skill](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/SKILL.md)
- [Installation Guide](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/INSTALL.md)
- [Reporting Playbooks](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/reporting-playbooks.md)
- [Excel Design Guidelines](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/design.md)
- [Enterprise KPI Catalog](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/assets/enterprise-kpis.csv)
- [Community Showcase](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions/5)

## فارسی

این بخش شامل نمونه‌های کاربردی و آموزش تولید فایل اکسل برای گزارش‌های مدیریتی، تولید، برنامه‌ریزی، کنترل کیفیت، حسابداری، بهای تمام‌شده، ارزیابی تامین‌کنندگان و منابع انسانی است.

تمام داده‌های عددی این صفحه نمونه آموزشی هستند.

برای استفاده عملیاتی باید داده‌های واقعی سازمان، اهداف مصوب، حدود پذیرش معتبر و روش‌های محاسباتی تاییدشده جایگزین شوند.