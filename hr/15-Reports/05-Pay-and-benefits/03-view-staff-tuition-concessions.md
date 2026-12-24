---
draft: true
id: view-staff-tuition-concessions
summary:
  - "Open **Staff tuition concession report** under **GEMS reports**."
  - "One row per concession in force on the as-of date, with the child, school, grade, approved percentage or amount, yearly fee and concession value."
  - "**Concession value** is the fixed amount if there is one, otherwise the percentage of the yearly fee."
keywords: [staff tuition concession report, tuition concession, fee concession, staff child discount, school fee discount, concession value, yearly fee, approved percentage, children of staff, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View staff tuition concessions

The **Staff tuition concession report** is a read-only view of staff tuition concessions for the employees of your legal entity, as they stand on an as-of date.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Staff tuition concession report**.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Staff tuition concession report. Source: GEMS HR Custom Reports guide, section 5.3. */}
   ![The GEMS reports menu with Staff tuition concession report highlighted](./images/hr-view-staff-tuition-concessions-1.png)

2. Read the results

   There's one row per concession, with:

   - the employee, department, designation and joining date,
   - the child, school, academic year and grade,
   - the concession code, approved percentage or fixed amount, dates, status and approval status,
   - **Yearly fee** and **Concession value**.

   {/* SCREENSHOT: Staff tuition concession report results, using demo data. Crop to the grid. Mark Yearly fee and Concession value. Source: GEMS HR Custom Reports guide, section 5.3. */}
   ![The Staff tuition concession report with Yearly fee and Concession value](./images/hr-view-staff-tuition-concessions-2.png)

3. Know which concessions are included

   A concession is in force when it's effective on or before the as-of date, has no expiry or expires on or after it, and is either **Approved**, or **Cancelled** after it had been approved. A cancelled concession counts up to its last date.

4. Know how the values are worked out

   - **Academic year**: from the child's enrolment on the concession's reference date.
   - **Yearly fee**: the active yearly price of the items that qualify for the concession code, for the child's grade and curriculum, in the company currency. It's worked out the same way as in the [Reward statement](./01-view-reward-statements-for-all-staff.md), so both reports agree.
   - **Concession value**: the fixed amount when one is filled, otherwise the percentage of the yearly fee.

Employees request concessions through EmployeeXP. The approved percentage, amount, dates and schools are locked on the HR screen and on import, so they can't be changed from D365.
