# Professional Excel Design System

Excel AI Skills establishes a professional design framework for Excel workbooks, enterprise dashboards, financial reports and operational analytics.

The primary objective is to combine calculation accuracy, usability, visual consistency and professional presentation.

## Design System Components

| Component | Design Requirements |
|---|---|
| Typography | Readable fonts and consistent hierarchy |
| Color System | Semantic and accessible color palettes |
| Layout | Structured and responsive workbook organization |
| Data Tables | Filterable and consistently formatted tables |
| Dashboards | Executive and operational reporting |
| KPI Cards | Actual values, targets and performance status |
| Charts | Accurate and meaningful data visualization |
| Conditional Formatting | Rule-based performance indicators |
| Navigation | Clear worksheet organization |
| Localization | Persian, English and bilingual layouts |
| Accessibility | Readability and sufficient contrast |
| Print Layout | Professional A4 and PDF-ready reports |

## Professional Color Palette

| Purpose | HEX Color |
|---|---|
| Primary Navy | #17365D |
| Secondary Blue | #4472C4 |
| Accent Teal | #008C95 |
| Success Green | #217346 |
| Warning Amber | #D97706 |
| Critical Red | #C00000 |
| Neutral Background | #F3F6FA |
| Primary Text | #1F2937 |
| Secondary Text | #64748B |
| Borders | #D9E2EC |
| Input Cells | #EAF2FF |
| Formula Cells | #F1F5F9 |

This palette is a suggested design convention. Adapt it to organizational branding and accessibility requirements.

Colors must have consistent meanings throughout the workbook.

## Typography

### English Reports

- Aptos
- Calibri
- Segoe UI
- Arial

### Persian Reports

- B Titr for headings, when installed
- B Nazanin for tables and body text, when installed
- Vazirmatn
- Tahoma

Use available and properly licensed fonts.

Maintain clear differences between report titles, section headings, column headers, table values and explanatory notes.

## Workbook Architecture

Select worksheets according to the actual reporting requirements:

| Worksheet | Purpose |
|---|---|
| Dashboard | Management overview |
| Report | Detailed analytical report |
| Data | Original or structured input records |
| Settings | Approved parameters and thresholds |
| Calendar | Reporting periods and date conversion |
| Catalog | KPI definitions and metadata |

Avoid unnecessary, duplicated or empty worksheets.

Preserve source data and separate input cells from calculated results.

## Professional Chart Standards

| Chart Type | Recommended Application |
|---|---|
| Column Chart | Category and period comparison |
| Bar Chart | Ranking and long category labels |
| Line Chart | Time-series trends |
| Combo Chart | Actual, target and limit comparison |
| Pareto Chart | Prioritization of major causes |
| Scatter Chart | Relationship between variables |
| Histogram | Distribution analysis |
| Waterfall Chart | Financial and operational reconciliation |
| Control Chart | Statistical process monitoring |
| Heatmap | Performance comparison matrix |

## KPI Chart Requirements

- Display actual performance clearly.
- Display approved targets independently.
- Display approved acceptance limits independently.
- Use distinct colors and line styles.
- Identify every series in the chart legend.
- Use straight horizontal lines for constant targets and limits.
- Allow changing targets only when approved period-specific values exist.
- Do not combine unrelated thresholds into one series.
- Maintain chronological reporting periods.
- Do not replace missing observations with zero.
- Do not hide abnormal results.
- Avoid misleading axis scaling.
- Avoid unnecessary three-dimensional charts.

## Conditional Formatting

- Green: Approved satisfactory performance
- Amber: Approved warning condition
- Red: Approved critical deviation
- Gray: Missing or unavailable information
- Blue: Informational or user input cells

Status rules must respect the KPI performance direction.

For example, higher productivity may be favorable while higher waste may be unfavorable.

Never use the same performance rule for every KPI.

## Dynamic Reporting

Where applicable, design reports to support:

- Monthly, quarterly and annual reporting
- Jalali and Gregorian date selection
- Department and product filters
- Dynamic chart data ranges
- Automatic KPI calculations
- Approved target and limit selection
- Structured data tables
- Data validation and error detection
- Automatic report updates
- PivotTable and Power Query guidance

Do not require users to manually rebuild charts after every reporting period.

## Persian and Bilingual Excel Standards

- Enable right-to-left layouts for Persian worksheets.
- Use correct Persian characters.
- Maintain consistent number formatting.
- Separate numeric values from measurement units.
- Preserve numeric and date data types.
- Support Jalali calendar presentation.
- Use reliable Gregorian calculation keys.
- Maintain consistent Persian terminology.
- Verify mixed Persian and English text alignment.
- Preserve international compatibility.

## Excel Compatibility

- Generate native XLSX workbooks.
- Prefer standard and supported Excel formulas.
- Avoid unnecessary macros and external connections.
- Validate formulas and chart references.
- Prevent broken links and invalid named ranges.
- Avoid circular references.
- Preserve editable tables and charts.
- Configure appropriate column widths and row heights.
- Configure print areas and page settings.
- Verify workbook opening and recalculation in Microsoft Excel.

## Reference Frameworks

- International Business Communication Standards (IBCS)
- ICAEW Twenty Principles for Good Spreadsheet Practice
- Microsoft Excel documentation
- Professional data visualization principles
- WCAG accessibility principles, where applicable
- ISO 9241 usability principles, where applicable

## Downloads and Documentation

- [Excel Design Guidelines](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/design.md)
- [Formula Engineering](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/formula-engineering.md)
- [Localization Guidelines](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/localization.md)
- [Reporting Playbooks](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/reporting-playbooks.md)
- [Workbook Architecture](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/workbook.md)
- [Quality Assurance Guidelines](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/qa.md)
- [Download Excel Templates](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)

## Current Limitations

Automated structural validation does not guarantee identical rendering across all Excel versions.

Advanced interactive dashboards, Power Query connections and PivotTable automation may require additional implementation.

Actual Microsoft Excel rendering and recalculation must be verified before operational deployment.

## فارسی

سیستم طراحی حرفه‌ای اکسل شامل استانداردهای رنگ‌بندی، فونت، جدول، نمودار، داشبورد، قالب‌بندی شرطی، گزارش‌گیری پویا و سازگاری با زبان فارسی است.

اصول اصلی:

- طراحی راست‌چین برای گزارش فارسی
- استفاده از فونت‌های خوانا و مناسب
- تفکیک سلول‌های ورودی و محاسباتی
- جلوگیری از ایجاد شیت‌های غیرضروری
- نمایش مستقل مقدار واقعی، حد و هدف
- نمایش خطوط ثابت حد و هدف به‌صورت مستقیم
- گزارش‌گیری ماهانه، فصلی و سالانه
- حفظ داده‌های خام
- امکان فیلتر و به‌روزرسانی گزارش
- خوانایی نمودارها و جداول
- جلوگیری از خطاهای فرمول و محاسبات
- سازگاری با Microsoft Excel

زیبایی گزارش نباید باعث کاهش دقت محاسبات، خوانایی یا اعتبار اطلاعات شود.