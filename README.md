# Payroll Accuracy & Timesheet Analytics

An analytics project on casual and part-time staff payroll at a university: how reliably timesheets are submitted and approved, how often pay is corrected after the fact, and how staff perceive pay accuracy.

The repository contains eight relational CSV tables covering 250 employees across 8 departments and 30 fortnightly pay periods (May 2025 – June 2026).

> **Note:** This is a practice / simulated dataset. It contains no real personal or payroll information. *(Edit this line if your data source differs.)*

---

## Business Questions

- How timely are timesheet submissions and supervisor approvals relative to each pay period's deadline?
- Which departments, supervisors or award levels have the most late, pending or rejected timesheets?
- How often are payroll corrections needed, and what are the main causes (missed pay runs, underpaid hours, incorrect rates)?
- How do leave patterns (annual, personal, unpaid) vary across departments and pay periods?
- Do staff perceptions of pay accuracy (survey) line up with actual correction rates?
- What data quality issues exist in the source tables, and how should they be handled?

---

## Dataset Overview

| File | Rows | Description |
|---|---|---|
| `departments.csv` | 8 | Departments, flagged as Faculty or Professional Unit |
| `supervisors.csv` | 30 | Supervisors and the department each belongs to |
| `employees.csv` | 250 | Employee, department, supervisor, employment type, award level, start date, status |
| `pay_periods.csv` | 30 | Fortnightly period start/end, submission deadline, pay date |
| `timesheets.csv` | 3,979 | One row per employee per pay period: submission and approval timestamps, status, ordinary/overtime/total hours |
| `leave_requests.csv` | 197 | Leave type and hours by employee and pay period |
| `payroll_corrections.csv` | 256 | Post-pay corrections linked to a timesheet, with reason, hours adjusted, and timestamp |
| `staff_survey.csv` | 230 | Two waves of the "I am paid accurately and on time" question (1–5 scale) |

### Data Dictionary

**departments.csv**
`dept_id`, `dept_name`, `faculty_or_unit`

**supervisors.csv**
`supervisor_id`, `supervisor_name`, `dept_id`

**employees.csv**
`employee_id`, `dept_id`, `supervisor_id`, `employment_type` (Casual / Part-time), `award_level` (Student Rate A/B, HEW 3/4/5), `start_date`, `status`

**pay_periods.csv**
`pay_period_id`, `period_start`, `period_end`, `submission_deadline`, `pay_date`

**timesheets.csv**
`timesheet_id`, `employee_id`, `pay_period_id`, `submitted_at`, `approved_at`, `approved_by` (supervisor_id), `status` (Approved / Pending / Rejected), `ordinary_hours`, `overtime_hours`, `total_hours`

**leave_requests.csv**
`leave_id`, `employee_id`, `pay_period_id`, `leave_type` (Annual / Personal / Unpaid), `leave_hours`

**payroll_corrections.csv**
`correction_id`, `timesheet_id`, `reason`, `hours_adjusted`, `created_at`

**staff_survey.csv**
`response_id`, `employee_id`, `wave` (Wave 1 / Wave 2), `survey_date`, `question`, `score` (1 = strongly disagree, 5 = strongly agree)

### Entity Relationships

```
departments ──< supervisors ──< employees ──< timesheets >── pay_periods
                    │                │             │
                    │                ├──< leave_requests >── pay_periods
                    │                └──< staff_survey
                    └── approves timesheets (approved_by)
                                     timesheets ──< payroll_corrections
```

---

## Data Quality Notes

Profiling the raw files surfaced several issues worth handling before analysis:

- **Missing values:** `supervisor_id` is blank for 7 employees; `submitted_at` is missing on 10 timesheets; `approved_at` is missing on 131 timesheets and `approved_by` on 258.
- **Pending timesheets:** 131 timesheets are still `Pending`, which accounts for the missing approval timestamps.
- **Implausible hours:** `ordinary_hours` ranges from -38.5 to 350 in a single fortnight, so negative and extreme values need review.
- **Duplicate employee-period records:** 8 employee / pay period combinations appear more than once in `timesheets.csv`.
- **Inconsistent totals:** 9 rows where `total_hours` does not equal `ordinary_hours + overtime_hours`.
- **Referential integrity:** all `approved_by` values match `supervisors`, and all `payroll_corrections.timesheet_id` values match `timesheets`.

---

## Tools

SQL · Python (pandas) · Power BI / Tableau *(delete any that don't apply)*

---

## Suggested Project Structure

```
├── data/
│   ├── departments.csv
│   ├── employees.csv
│   ├── leave_requests.csv
│   ├── pay_periods.csv
│   ├── payroll_corrections.csv
│   ├── staff_survey.csv
│   ├── supervisors.csv
│   └── timesheets.csv
├── sql/                 # queries and views
├── notebooks/           # exploratory analysis and cleaning
├── dashboards/          # Power BI / Tableau files and screenshots
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas
```

```python
import pandas as pd

timesheets = pd.read_csv("data/timesheets.csv", parse_dates=["submitted_at", "approved_at"])
pay_periods = pd.read_csv("data/pay_periods.csv", parse_dates=["submission_deadline"])

df = timesheets.merge(pay_periods, on="pay_period_id")
df["late_submission"] = df["submitted_at"] > df["submission_deadline"]
print(df["late_submission"].mean())
```

---

## Key Findings

*(Add your results here once the analysis is complete, for example: late submission rate, correction rate per 100 timesheets, top correction reasons, survey score change between Wave 1 and Wave 2.)*

---

## Author

**Celine Nguyen Tran**
Data Analyst · Bachelor of Applied Data Science & Bachelor of Business (Finance), Western Sydney University

[LinkedIn](#) · [Email](#)
