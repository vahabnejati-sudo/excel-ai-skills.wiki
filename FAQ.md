# Frequently Asked Questions (FAQ)

## General Questions

### What is Excel AI Skills?

Excel AI Skills is an open-source professional Agent Skill for Excel automation, enterprise KPI engineering, financial modeling, production planning, quality management and business analytics.

### Is Excel AI Skills free?

Yes. The project is distributed under the MIT License.

You may use, modify and distribute the project according to the license terms, including commercial use.

### What does Enterprise Edition v2.0.0 include?

- 158 KPI definitions
- 20 organizational departments
- 18 editable Excel templates
- Five executable workbook families
- Persian and English documentation
- Jalali and Gregorian calendar support
- Independent calculation engines
- Automated testing and validation tools
- Professional Excel design guidelines

### Is this a Microsoft Excel add-in?

No. Excel AI Skills is an AI Agent Skill and workbook generation toolkit, not a native Microsoft Excel add-in.

## Installation and Compatibility

### Which AI platforms can use this skill?

The project is designed for Agent Skills-compatible environments, including compatible Codex, GitHub Copilot, Cursor and Gemini CLI installations.

Other AI platforms may require manual instruction loading or custom configuration.

### Can I use it with ChatGPT?

Yes, through manual instruction and file integration where supported.

Native installation and executable capabilities depend on the available ChatGPT environment and tools.

### Can I use it with Google AI Studio?

The instructions and reference documents can be provided to Google AI Studio.

Executable workbook generation requires an appropriate execution environment.

### Do I need Windows?

No. Project development, testing and workbook generation can be performed in compatible cloud or Linux environments.

Final Microsoft Excel compatibility should still be verified.

### Do I need Python?

Python is required for the provided workbook generation and calculation scripts.

It is not required when only reading the skill documentation.

### Why is the internal skill name different from the repository name?

The public repository name is:

`excel-ai-skills`

The stable internal skill identifier is:

`excel-professional-master`

The internal identifier is preserved for compatibility with existing installations and automated tests.

## Excel Workbooks

### Can I download ready-to-use Excel templates?

Yes. Editable XLSX templates are available in the release assets.

[Download Excel Templates](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)

### Are the generated Excel files editable?

Yes. The provided workbook generators create native XLSX files.

### Does the project support Persian?

Yes. Persian, English and bilingual reporting are supported by the project's localization framework and available templates.

### Does it support the Jalali calendar?

Yes. Jalali and Gregorian calendar support is included.

Date conversion and reporting periods should be independently verified for operational use.

### Can reports update automatically?

Supported templates contain formulas and reporting structures that update when valid input values change.

Advanced automatic data imports, Power Query integration and external database synchronization may require customization.

### Can I customize colors and fonts?

Yes. The design framework supports organizational branding, professional typography and customizable layouts.

Required fonts must be available and properly licensed.

### Can I define separate targets and acceptance limits?

Yes. The enterprise reporting framework distinguishes actual values, management targets and acceptance limits.

The available configuration depends on the workbook family.

### Are macros required?

The provided workbook generators do not require VBA macros.

Custom implementations may introduce additional requirements.

## KPI and Calculation Questions

### Can I add my own KPIs?

Yes. Custom KPI definitions can be added with appropriate formulas, measurement units, aggregation rules and validation tests.

### Are all 158 KPIs implemented as standalone applications?

No. The enterprise KPI catalogue contains 158 definitions.

Dedicated executable workbook families are currently available for enterprise reporting, production, planning, quality and finance.

Other departments are supported through the KPI catalogue and professional guidance.

### Can I calculate waste and labor productivity?

Yes. Production calculation tools support material reconciliation, waste indicators, labor hours and productivity analysis.

### Can I calculate OEE?

Yes. The production planning and industrial engineering tools include OEE calculation support.

Valid availability, performance and quality data are required.

### Can I use the project for financial accounting?

Yes, for supported financial reporting, profit and loss, budget comparison and manufacturing cost analysis.

It does not replace an official accounting system.

### Can I use the project for quality control?

Yes. Quality management tools support inspection reporting, CAPA, statistical calculations and approved specification checks.

They do not independently authorize product release.

### Are KPI targets automatically defined?

No. Targets and acceptance limits must be established using approved organizational objectives, specifications and applicable requirements.

## Standards and Compliance

### Does the project reference ISO standards?

Yes. The documentation includes relevant international standards and professional reference frameworks.

### Does the project guarantee ISO compliance?

No. Reference-based guidance does not constitute certification or guaranteed regulatory compliance.

### Does it support Iranian standards?

The project includes Iranian localization and guidance for applicable national standards, accounting requirements, food safety and organizational regulations.

Current legal and regulatory requirements must be verified against official sources.

## Testing and Troubleshooting

### How do I run the automated tests?

    python -m unittest discover -s tests -v

    node --test tests/calendar.test.mjs

### How do I validate the project?

    python scripts/audit_project.py

### How do I validate a generated Excel file?

    python scripts/audit_xlsx.py workbook.xlsx

Replace workbook.xlsx with your generated file name.

### Why are some KPI values empty?

A missing value may indicate incomplete information, an invalid denominator or insufficient evidence.

Missing values must not automatically be replaced with zero.

### Does passing automated tests guarantee an error-free workbook?

No. Automated testing reduces risk but does not replace actual Microsoft Excel recalculation, visual review and independent verification.

### What should I do if Excel reports a file error?

- Preserve the original workbook.
- Record the error message.
- Identify the project version.
- Run workbook structural validation.
- Reproduce the issue with non-confidential sample data.
- Submit a bug report.

[Report a Bug](https://github.com/vahabnejati-sudo/excel-ai-skills/issues/new/choose)

## Security and Privacy

### Can I use confidential company information?

Only within an authorized and appropriately secured environment.

Do not publish confidential enterprise, financial, customer or employee information in public GitHub issues or discussions.

### Does the project connect automatically to ERP systems?

No. Live ERP, CRM, WMS and accounting system integrations require additional implementation.

### Can AI-generated reports be used without review?

No. All operational reports require appropriate data verification, formula validation and authorized review.

## Contribution and Development

### Can I contribute to the project?

Yes. Contributions, bug reports, documentation improvements and new templates are welcome.

### Can I modify the main branch directly?

Contributors should use development branches and Pull Requests while respecting branch protection and required automated checks.

### Where can I request a new feature?

[Feature Requests and Discussions](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions)

### Where can I see the development roadmap?

[Development Roadmap](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions/2)

### Where can I share my Excel dashboards?

[Community Showcase](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions/5)

## Quick Links

- [GitHub Repository](https://github.com/vahabnejati-sudo/excel-ai-skills)
- [Latest Release](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)
- [Installation Guide](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/INSTALL.md)
- [Persian Documentation](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/README.fa.md)
- [Community Discussions](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions)
- [GitHub Issues](https://github.com/vahabnejati-sudo/excel-ai-skills/issues)

## سوالات متداول فارسی

### آیا استفاده از اسکیل رایگان است؟

بله. پروژه تحت مجوز MIT منتشر شده و استفاده شخصی و تجاری مطابق شرایط مجوز امکان‌پذیر است.

### آیا برای استفاده باید ویندوز داشته باشم؟

خیر. توسعه و اجرای ابزارهای پروژه در محیط‌های ابری سازگار نیز امکان‌پذیر است.

### آیا تقویم شمسی پشتیبانی می‌شود؟

بله. تقویم شمسی و میلادی در چارچوب گزارش‌گیری پروژه پشتیبانی می‌شوند.

### آیا می‌توان فایل اکسل فارسی تولید کرد؟

بله. گزارش‌های فارسی، انگلیسی و دوزبانه با قابلیت راست‌چین و قالب‌بندی حرفه‌ای پشتیبانی می‌شوند.

### آیا شاخص‌های اختصاصی سازمان قابل اضافه شدن هستند؟

بله. شاخص جدید باید دارای تعریف، فرمول، واحد سنجش، روش تجمیع و تست معتبر باشد.

### آیا فایل‌ها بدون خطا هستند؟

تست‌های خودکار و ابزارهای اعتبارسنجی برای کاهش خطا وجود دارند؛ اما بررسی نهایی محاسبات و فایل در Microsoft Excel الزامی است.

### آیا اسکیل جایگزین نرم‌افزار حسابداری یا ERP است؟

خیر. این پروژه ابزار تحلیل، محاسبه شاخص و تولید گزارش حرفه‌ای است.

### چگونه خطا یا پیشنهاد جدید ثبت کنیم؟

از بخش Issues برای گزارش خطا و از Discussions برای پیشنهاد، سوال و تبادل تجربه استفاده کنید.

---

Excel AI Skills — Enterprise Edition v2.0.0

Open Source | MIT License