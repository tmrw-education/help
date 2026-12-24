---
draft: true
id: view-reward-statements-for-all-staff
summary:
  - "Open **Reward statement** or **Reward statement summary** under **GEMS reports**, and set the **As-of date**."
  - "The statement lists every reward line per employee. The summary gives one row per employee, grouped into columns by **Reward type**."
  - "Salary is annualised, payroll disbursements are year to date, and benefits need a confirmed enrolment."
keywords: [reward statement, reward statement summary, total reward, total remuneration, salary and allowances, benefits value, medical insurance, life insurance, accommodation, air ticket, tuition concession, transport concession, payroll disbursements, reward type, lines in other currencies, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View reward statements for all staff

The **Reward statement** and **Reward statement summary** show each employee's total reward: salary and allowances, benefits, tuition and transport concessions for their children, and payroll disbursements.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports**, then open:

   - **Reward statement**: every reward line for each employee.
   - **Reward statement summary**: one row per employee, with the amounts grouped into columns.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Reward statement and Reward statement summary. Source: GEMS HR Custom Reports guide, section 5.1. */}
   ![The GEMS reports menu with Reward statement and Reward statement summary](./images/hr-view-reward-statements-for-all-staff-1.png)

2. Set the as-of date

   Both use an **As-of date**, which defaults to today. Amounts are worked out as they stand on that date.

3. Read the reward statement

   Each line is one reward for one employee: the component or benefit, its basis, the period and the annual amount.

   {/* SCREENSHOT: Reward statement results, using demo data. Crop to one employee's lines. Mark the annual amount column. Source: GEMS HR Custom Reports guide, section 5.1. */}
   ![The Reward statement with one line per component or benefit](./images/hr-view-reward-statements-for-all-staff-2.png)

4. Read the summary

   Each row is one employee, with the amounts grouped into columns. A salary component's column is set by the **Reward type** on the component (**Human resources ▸ Setup ▸ Compensation ▸ Components**, see [Configure reward types](../../08-Benefits/01-configure-reward-types.md)):

   | Summary column | Components whose Reward type is |
   |---|---|
   | **Basic salary** | Basic salary |
   | **Living allowance** | Living allowance |
   | **Fixed allowance** | Fixed allowance |
   | **Other allowance** | Other allowance |
   | **Variable pay** | Variable pay |
   | **Other benefit components** | Benefit |
   | **Components without reward type** | Not set |

   Amounts are in the company currency. Lines in another currency are counted in **Lines in other currencies** and aren't added to the totals.

   {/* SCREENSHOT: Reward statement summary results, using demo data. Crop to the grid. Mark the grouped salary columns and Lines in other currencies. Source: GEMS HR Custom Reports guide, section 5.1. */}
   ![The Reward statement summary with one row per employee and grouped columns](./images/hr-view-reward-statements-for-all-staff-3.png)

5. Know how each amount is worked out

   - **Salary components**: the fixed compensation amount valid on the as-of date, annualised (amount × pay frequency factor × 12).
   - **Payroll disbursements**: every disbursement, including those sent by the payroll integration, with an effective date from 1 January of the as-of year up to the as-of date. These are shown as paid, year to date, not annualised. Airfare disbursements are left out because the **Air ticket** column covers them. The **Reward statement** tick box on the disbursement record is no longer used.
   - **Medical insurance**: the annual premium for the employee and every dependant on the confirmed medical enrolment, using the age band rate of the medical category, or the base rate.
   - **Life insurance**: the life insurance rate of the employee's category, or the age band rate where one applies.
   - **Accommodation**: the accommodation rate of the plan's eligibility and coverage, or the override amount set for the employee.
   - **Air ticket**: the latest airfare calculation for the employee and dependants. It needs a confirmed air ticket enrolment.
   - **Tuition concessions**: the concession must be approved, or approved and later cancelled (it then counts up to its last date). Its code must be an active staff concession type in the child's school, and the child must be a current or future student. A fixed amount takes priority over a percentage, and amounts are full-year values.
   - **Transport**: amounts from the transport system are full-year values.

   Benefits only count with an enrolment that has **Enrollment confirmed** set to **Yes** and is valid on the as-of date.

Disbursements are year to date, so early in the year they can look small. That's expected.
