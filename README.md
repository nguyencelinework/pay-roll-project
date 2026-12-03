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

*Analysis run in Python (pandas, SciPy). Exact duplicate timesheets were removed for the headline rates (3,971 unique employee / pay-period records). Negative and extreme hours were left in place and flagged, not corrected.*

### 1. Timesheet submission and approval

| Metric | Result |
|---|---|
| Timesheet status | 94.9% Approved, 3.3% Pending, 1.8% Rejected |
| Late submission rate (submitted after the deadline) | **10.0%** (397 of 3,961 timesheets with a submission time) |
| Median lateness when late | about 15 hours past the deadline |
| Median time from submission to approval | about 21 hours (90th percentile about 37 hours) |
| Approved after the submission deadline | about 45% of approved timesheets |

- All 131 pending timesheets sit in the final pay period (30), so they look like in-progress approvals rather than a backlog.
- Late submission is fairly even across departments (9.0% to 11.2%) but higher at **HEW 5 (13.6%)** and **Student Rate B (12.9%)** than at HEW 3/4 and Student Rate A (about 9%).

### 2. Payroll corrections

| Metric | Result |
|---|---|
| Total corrections | 256 (every correction is on a different timesheet) |
| **Correction rate** | **about 6.4 per 100 timesheets** |
| Total hours adjusted | 1,979 hours (average about 7.7 hours per correction) |

| Reason | Count | Share |
|---|---|---|
| Missed pay run - paid next cycle | 76 | 29.7% |
| Hours underpaid | 72 | 28.1% |
| Missed pay run - off-cycle payment | 60 | 23.4% |
| Incorrect rate applied | 22 | 8.6% |
| Duplicate entry removed | 15 | 5.9% |
| Hours keyed incorrectly | 11 | 4.3% |

- **Late submission is the main driver.** 52% of late timesheets needed a correction, against 1.3% of on-time ones. 206 of the 256 corrections (about 80%) are on late timesheets, covering "missed pay run" and "hours underpaid" (the other 2 missed-pay-run cases have no submission time recorded). The other three reasons (rate, duplicate, keying errors) are all on on-time timesheets.
- **By department:** Student Success (7.6 per 100) and International Student Services (7.5) are highest; School of Health Sciences (4.3) is lowest.
- **By award level:** HEW 5 (9.3 per 100) and Student Rate B (8.0) are highest; Student Rate A (5.6) is lowest.
- **Over time:** the rate peaked early (pay period 7 at 15.0 per 100) and is mostly below 6 in later periods. Recent periods may be understated because corrections are raised after the pay date.

### 3. Staff survey: "I am paid accurately and on time" (1-5)

| | Wave 1 (Aug 2025) | Wave 2 (Jun 2026) |
|---|---|---|
| Responses | 115 | 115 |
| Mean score | 3.16 | **3.53** |
| Favourable (score 4-5) | 38.3% | **49.6%** |

- The average rose by about 0.37 points, which is statistically significant (Welch t-test p = 0.009; Mann-Whitney p = 0.008). Most of the shift is fewer "2" responses (23 down to 8) and more "5" responses (11 up to 26).
- Staff who had at least one correction scored lower on average (3.21) than staff with none (3.49). The relationship is weak (Spearman rho = -0.16, p = 0.035).
- Only 51 employees answered both waves, so the comparison is between two overlapping groups, not a true before/after panel. The result shows association, not cause.

### 4. Leave and hours

- Leave totals 2,041 hours across 197 requests: **unpaid 1,008 h**, annual 736 h, personal 297 h. School of Business and Student Success log the most leave hours.
- Overtime appears on 202 timesheets (5.1%), totalling 465 hours.

### 5. Data quality issues found

- 8 exact duplicate timesheet rows (IDs 3972-3979), removed from headline rates.
- 6 timesheets with negative hours (down to -38.5) and 4 above 100 hours in one fortnight (up to 350); all are marked Approved and should be reviewed at source.
- 14 approved timesheets with an approval time earlier than the submission time.
- 125 approved timesheets have no `approved_by` value.

### Recommendations

1. Focus on reducing late submissions, for example earlier reminders, especially for HEW 5 and Student Rate B staff, since this prevents most corrections.
2. Add validation to timesheet entry to block negative and implausibly large hours.
3. Check the approval workflow so that every approval records an approver and a valid timestamp.
---

## Author

**Celine Nguyen Tran**
Data Analyst · Bachelor of Applied Data Science & Bachelor of Business (Finance), Western Sydney University
