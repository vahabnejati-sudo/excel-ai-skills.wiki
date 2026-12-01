# AI Agent Integration

Excel AI Skills is designed as a reusable professional skill for compatible AI agents, enabling structured Excel automation, enterprise analytics, KPI calculation and workbook generation.

## AI Agent Compatibility

| Platform | Integration Method |
|---|---|
| OpenAI Codex | Agent Skills and repository integration |
| GitHub Copilot | Compatible Agent Skills environments |
| Cursor | Compatible skills or project instructions |
| Gemini CLI | Compatible skills or instruction integration |
| Google AI Studio | Manual instruction and reference integration |
| ChatGPT | Uploaded instructions and supported file tools |
| Other AI Agents | Agent Skills or custom instruction integration |

Compatibility depends on the client version, available tools, permissions and execution environment.

## Skill Architecture

| Component | Purpose |
|---|---|
| SKILL.md | Primary agent instructions |
| references/ | Professional knowledge and technical guidance |
| assets/ | KPI catalogues and structured registers |
| scripts/ | Workbook generation and calculation tools |
| tests/ | Automated validation |
| INSTALL.md | English installation documentation |
| INSTALL.fa.md | Persian installation documentation |
| README.md | English project overview |
| README.fa.md | Persian project overview |

## Stable Skill Identifier

The public repository is named:

`excel-ai-skills`

The internal skill identifier remains:

`excel-professional-master`

Preserve the internal identifier to maintain compatibility with existing installations and automated tests.

## OpenAI Codex Integration

Download or clone the complete skill directory.

For compatible Codex installations, the user-level skill path is:

`~/.agents/skills/excel-professional-master/`

The project-level skill path is:

`.agents/skills/excel-professional-master/`

Install the complete directory, including references, assets and scripts.

Installing SKILL.md alone does not provide the complete executable functionality.

## Cloud Development Workflow

1. Connect the GitHub repository.
2. Select the appropriate branch.
3. Configure Python and Node.js.
4. Install project dependencies.
5. Read SKILL.md and relevant references.
6. Implement changes in a separate branch.
7. Execute automated tests.
8. Review generated workbooks.
9. Submit a Pull Request.
10. Merge only after required checks pass.

## Environment Setup

Recommended development environment:

- Python 3.12
- Node.js 22
- Git
- XlsxWriter

Install dependencies:

    python -m pip install -r requirements.txt

Run project validation:

    python scripts/audit_project.py

Run Python tests:

    python -m unittest discover -s tests -v

Run calendar tests:

    node --test tests/calendar.test.mjs

## Example Agent Instructions

### Enterprise Dashboard

    Use the excel-professional-master skill.

    Read the enterprise KPI catalogue and relevant references.

    Generate an enterprise KPI dashboard with:
    - Persian right-to-left layout
    - Jalali calendar
    - Monthly and annual reporting
    - Independent actual, target and limit values
    - Weighted KPI aggregation
    - Editable Excel charts
    - Source data preservation
    - Formula and workbook validation

### Production Report

    Use the excel-professional-master skill.

    Analyze production input, output, waste and labor hours.

    Calculate material reconciliation, waste percentage,
    person-hours and labor productivity.

    Generate a professional Persian Excel workbook.

    Preserve original data and report inconsistencies.

### Quality Management Report

    Use the excel-professional-master skill.

    Create a quality management workbook using approved
    specifications, inspection results and CAPA records.

    Distinguish specification limits, control limits
    and management targets.

    Never approve product release automatically.

## AI Agent Execution Rules

- Read the relevant skill instructions before execution.
- Preserve original source data.
- Identify missing information.
- Never fabricate business records.
- Validate formulas and measurement units.
- Apply approved KPI definitions.
- Separate actual values, targets and limits.
- Respect Persian and bilingual requirements.
- Use native editable Excel workbooks.
- Avoid unnecessary worksheets.
- Report calculation inconsistencies.
- Validate generated files before delivery.
- Clearly disclose implementation limitations.
- Preserve existing identifiers and compatibility.

## Security and Privacy

- Never expose API keys or passwords.
- Never upload confidential enterprise data without authorization.
- Protect financial and employee information.
- Review generated scripts before execution.
- Avoid unauthorized external connections.
- Use least-privilege repository permissions.
- Respect branch protection rules.
- Do not execute untrusted spreadsheet macros.
- Review external dependencies and licenses.

## GitHub Integration

The main branch is protected.

Contributors should use feature branches and Pull Requests.

Required automated checks must pass before merging.

Do not bypass branch protection or overwrite published releases.

## Downloads and Documentation

- [Master Skill](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/SKILL.md)
- [Installation Guide](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/INSTALL.md)
- [Persian Installation Guide](https://github.com/vahabnejati-sudo/excel-ai-skills/blob/main/INSTALL.fa.md)
- [GitHub Repository](https://github.com/vahabnejati-sudo/excel-ai-skills)
- [GitHub Actions](https://github.com/vahabnejati-sudo/excel-ai-skills/actions)
- [Download Latest Release](https://github.com/vahabnejati-sudo/excel-ai-skills/releases/latest)
- [Development Roadmap](https://github.com/vahabnejati-sudo/excel-ai-skills/discussions/2)

## Current Limitations

Not every AI platform supports native Agent Skills installation.

Some environments require manual instruction loading, file uploads or custom configuration.

Workbook generation requires an execution environment with the appropriate dependencies.

Native integrations with external ERP, CRM and accounting systems are not currently implemented.

AI-generated calculations and workbooks require independent validation before operational use.

## فارسی

این اسکیل برای استفاده در عامل‌های هوش مصنوعی سازگار، طراحی و تولید حرفه‌ای فایل‌های اکسل، تحلیل داده، محاسبه شاخص‌های سازمانی و ایجاد داشبوردهای مدیریتی توسعه یافته است.

### اصول استفاده

- مطالعه دستورالعمل اصلی اسکیل
- استفاده از منابع تخصصی مرتبط
- حفظ اطلاعات و داده‌های خام
- محاسبه دقیق شاخص‌ها
- رعایت استانداردهای طراحی اکسل
- پشتیبانی از تقویم شمسی
- کنترل فرمول‌ها و نمودارها
- جلوگیری از تولید اطلاعات غیرواقعی
- حفظ محرمانگی اطلاعات سازمانی
- اعتبارسنجی فایل نهایی

توسعه پروژه از طریق GitHub و محیط‌های ابری امکان‌پذیر است و الزاماً به نصب ابزار روی ویندوز نیاز ندارد.

شناسه داخلی اسکیل نباید بدون برنامه مهاجرت و اعتبارسنجی تغییر کند.