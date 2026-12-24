---
draft: true
id: export-airfare-with-dependants
summary:
  - "Open **Airfare with employee dependent report** under **GEMS reports**, then set **Legal entity**, **As-of date** and **Include inactive workers**."
  - "The Excel file has a row for each employee's airfare entitlement and amounts, followed by a row for each dependant."
  - "Amounts come from the latest airfare calculation run."
keywords: [airfare with employee dependent report, airfare report, air ticket report, airfare entitlement, dependants airfare, dependents airfare, eligible tickets, last airfare paid date, ticket amount, airfare export, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Export airfare with dependants

The **Airfare with employee dependent report** is an Excel export showing each employee's airfare entitlement and calculated amounts, followed by a row for each of their dependants.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Airfare with employee dependent report**.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Airfare with employee dependent report. Source: GEMS HR Custom Reports guide, section 5.4. */}
   ![The GEMS reports menu with Airfare with employee dependent report highlighted](./images/hr-export-airfare-with-dependants-1.png)

2. Set the filters

   - **Legal entity**: only the legal entities you can access are offered.
   - **As-of date**: the date the entitlement is worked out on.
   - **Include inactive workers**: set to **Yes** to include employees who left before the as-of date.

   {/* SCREENSHOT: The Airfare with employee dependent report dialog. Crop to the dialog. Mark Legal entity, As-of date and Include inactive workers. Source: GEMS HR Custom Reports guide, section 5.4. */}
   ![The report dialog with Legal entity, As-of date and Include inactive workers](./images/hr-export-airfare-with-dependants-2.png)

3. Know who's included

   - Employees employed in the legal entity on the as-of date, plus leavers when **Include inactive workers** is **Yes**.
   - A rehired employee appears once.
   - Dependants follow the same rule as the airfare disbursement job: people for whom the employee is the parent in the relationship, and who are marked as active dependants (see [Set employee and dependent airfare details](../../12-Airfare/03-set-employee-and-dependent-airfare-details.md)).

4. Read the file

   {/* SCREENSHOT: The exported file open in Excel, using demo data. Crop to one employee row and their dependant rows. Mark Total ticket amount and Eligible tickets. Source: GEMS HR Custom Reports guide, section 5.4. */}
   ![The exported airfare file with an employee row followed by dependant rows](./images/hr-export-airfare-with-dependants-3.png)

   | Column | Where it comes from |
   |---|---|
   | **Last airfare paid date** | The latest effective date, on or before the as-of date, of a payroll disbursement with an amount paid for a component marked **Is airfare** in the component master, such as AIF Airfare Allowance |
   | **Class**, **ticket type**, **frequency** | The employee's selected air ticket benefit enrolment on the as-of date |
   | **Actual tickets** | The coverage option of that enrolment, such as **Employee + 3** |
   | **Per ticket** and **Employee ticket amount** | The employee's own amount from the latest airfare calculation |
   | **Airfare** (dependant rows) | That dependant's own amount from the latest calculation |
   | **Total ticket amount** | The employee's amount plus all listed dependants' amounts |
   | **Eligible tickets** | 1 for the employee, plus 1 for each dependant eligible on the as-of date |
   | **Dependant age** | Completed years on the as-of date |
   | **EID expiry date** | The latest Emirates ID expiry of the person |

Only the latest airfare calculation is kept, so the amounts reflect the most recent run (see [Run the airfare calculation](../../12-Airfare/04-run-the-airfare-calculation.md)). Cells are empty, not zero, when there's no calculated amount or birth date, and dates are real Excel dates you can sort.
