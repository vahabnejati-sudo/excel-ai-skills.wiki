# Testing, Validation & Quality Assurance

Excel AI Skills uses automated testing, independent calculation checks and workbook structural validation to improve the reliability of generated Excel reports and enterprise analytics.

## Testing Framework

| Testing Area | Purpose |
|---|---|
| Unit Testing | Validate individual calculation functions |
| Integration Testing | Verify interaction between project components |
| Regression Testing | Prevent previously corrected errors |
| Formula Validation | Detect incorrect formulas and references |
| Workbook Validation | Verify XLSX structure and integrity |
| KPI Validation | Verify definitions and calculation methods |
| Calendar Testing | Validate Jalali and Gregorian conversions |
| Localization Testing | Verify Persian and English compatibility |
| Data Validation | Detect invalid and incomplete input |
| Dependency Validation | Verify software requirements |
| Documentation Audit | Detect broken internal references |
| Release Validation | Verify packaged release files |

## Automated Testing Commands

Install project dependencies:

    python -m pip install -r requirements.txt

Run Python unit tests:

    python -m unittest discover -s tests -v

Run calendar tests:

    node --test tests/calendar.test.mjs

Run the project audit:

    python scripts/audit_project.py

Validate a generated workbook:

    python scripts/audit_xlsx.py enterprise.xlsx

## Independent Calculation Engines

| Script | Application |
|---|---|
| enterprise_math.py | Enterprise KPI calculations and aggregation |
| kpi_math.py | Production performance calculations |
| operations_math.py | Industrial engineering and production planning |
| quality_math.py | Statistical and quality calculations |
| finance_math.py | Financial and manufacturing cost calculations |
| calendar.mjs | Jalali and Gregorian date conversion |
| spec_check.py | Approved specification conformity checks |
| audit_xlsx.py | Excel workbook structural validation |
| audit_project.py | Project integrity and consistency audit |

Independent calculation results should be compared with actual Excel formula results.

## KPI Validation Rules

- Verify numerator and denominator definitions.
- Validate measurement units.
- Check reporting period consistency.
- Prevent duplicate records.
- Distinguish missing values from zero.
- Prevent invalid division by zero.
- Validate weighted aggregation.
- Prevent incorrect averaging of percentages.
- Respect KPI performance direction.
- Separate actual, target and limit values.
- Validate signed and non-negative indicators.
- Prevent aggregation of incompatible metrics.
- Identify incomplete reporting periods.
- Report abnormal values without hiding them.

## Financial Validation

- Reconcile revenue, expenses and profit.
- Verify manufacturing cost calculations.
- Separate COGM from COGS.
- Reconcile opening and closing inventory.
- Prevent duplicate cost allocation.
- Validate currency and reporting scale.
- Separate manufacturing costs from period expenses.
- Validate contribution margin and break-even calculations.
- Verify approved costing assumptions.

## Production Validation

- Reconcile material inputs and outputs.
- Validate physical waste calculations.
- Verify labor time and person-hours.
- Detect overlapping working periods.
- Separate machine time from labor time.
- Validate planned and actual production.
- Verify capacity and equipment calculations.
- Check OEE components independently.
- Distinguish recoverable materials from waste.

## Quality Management Validation

- Verify inspection coverage.
- Detect missing inspection results.
- Validate approved acceptance criteria.
- Verify sampling parameters.
- Validate statistical calculation assumptions.
- Check process stability before interpreting capability.
- Distinguish control limits from specification limits.
- Verify CAPA evidence and approval.
- Identify unresolved critical deviations.
- Prevent unauthorized automatic product release.

## Excel Workbook Validation Checklist

- [ ] Workbook opens without repair warnings.
- [ ] Original data remains unchanged.
- [ ] Required worksheets are present.
- [ ] Unnecessary worksheets are removed.
- [ ] Formulas reference valid cells and ranges.
- [ ] No unexpected REF, DIV/0, VALUE, NAME or NUM errors.
- [ ] No unintended circular references.
- [ ] Tables and filters function correctly.
- [ ] Charts reference the correct reporting periods.
- [ ] Actual, target and limit series are distinct.
- [ ] Constant thresholds appear as horizontal lines.
- [ ] Missing data is handled correctly.
- [ ] Persian worksheets use appropriate RTL layouts.
- [ ] Dates retain valid calculation keys.
- [ ] Conditional formatting follows approved rules.
- [ ] Column widths and row heights are appropriate.
- [ ] Fonts and colors remain readable.
- [ ] Print settings are correct.
- [ ] Workbook recalculation succeeds in Microsoft Excel.
- [ ] Results match independently verified calculations.

## Edge Case Testing

Test workbooks using:

- Empty input datasets
- Single-record datasets
- Large datasets within supported capacity
- Duplicate identifiers
- Missing values
- Zero denominators
- Negative values
- Invalid dates
- Incorrect measurement units
- Extreme and abnormal values
- Incomplete reporting periods
- Invalid specification limits
- Conflicting targets and limits
- Persian and English mixed text
- Jalali and Gregorian year transitions

The expected behavior must be documented for each test case.

## Continuous Integration

GitHub Actions provides automated project testing and release workflows.

Contributors must:

1. Create a separate development branch.
2. Implement and document changes.
3. Add relevant automated tests.
4. Run project and workbook validation.
5. Submit a Pull Request.
6. Resolve failed checks.
7. Merge only after required checks pass.

The protected main branch must not be bypassed.

## Release Validation

Before publishing a new release:

- Verify the version number.
- Verify release notes.
- Run automated tests.
- Generate supported Excel templates.
- Validate generated XLSX files.
- Verify installation instructions.
- Validate package directory structure.
- Generate SHA-256 checksums.
- Verify downloadable release assets.
- Document known limitations.
- Preserve previously published releases.

## Project Documentation

- [Project Audit](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/project-audit.md)
- [Quality Assurance Guidelines](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/qa.md)
- [Implementation QA](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/implementation-qa.md)
- [Formula Engineering](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/references/formula-engineering.md)
- [Automated Tests](https://github.com/vahabnejati-sudo/excel-ai-skills/tree/main/tests)
- [GitHub Actions](https://github.com/vahabnejati-sudo/excel-ai-skills/actions)
- [Latest Release](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)
- [Report a Bug](https://github.com/vahabnejati-sudo/excel-ai-skills/issues/new/choose)

## Current Validation Status and Limitations

Version 2.0.0 has passed its automated CI and release workflows.

However, automated structural validation does not independently recalculate every Excel formula or verify actual visual rendering.

Complete Microsoft Excel testing with populated workbooks, realistic enterprise datasets and adversarial input scenarios remains necessary.

Passing automated tests does not guarantee the absence of errors or establish regulatory compliance.

## فارسی

این بخش شامل دستورالعمل تست، کنترل کیفیت نرم‌افزار، اعتبارسنجی محاسبات، بررسی ساختار فایل اکسل و کنترل کیفیت خروجی نهایی است.

### اصول الزامی

- حفظ اطلاعات خام
- کنترل صحت فرمول‌ها
- محاسبه مستقل شاخص‌ها
- بررسی مغایرت‌های وزنی و زمانی
- جلوگیری از ثبت اطلاعات تکراری
- کنترل داده‌های ناقص و غیرواقعی
- بررسی صحت تقویم شمسی و میلادی
- کنترل خطوط حد و هدف در نمودارها
- بررسی خوانایی گزارش‌ها
- کنترل خطاهای اکسل
- بررسی عملکرد فیلترها و گزارش‌های پویا
- اجرای تست‌های خودکار پیش از انتشار
- ثبت خطاها و محدودیت‌های شناسایی‌شده
- بررسی نهایی فایل در Microsoft Excel

هیچ فایل اکسل نباید صرفاً به دلیل موفقیت در تست ساختاری، بدون بررسی محاسبات و نتایج واقعی مورد تایید نهایی قرار گیرد.