---
draft: true
id: view-compensation-and-benefits-by-employee
summary:
  - "Open **Employee compensation and benefits inquiry** under **GEMS reports**."
  - "One row per employee, with every compensation component, benefit and child concession in its own column, ready for Excel."
  - "Its total can differ from the **Reward statement summary**, because it values concessions differently."
keywords: [employee compensation and benefits inquiry, compensation report, salary breakdown, benefits breakdown, package, total package, child concessions, tuition concession, transport concession, compensation export, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View compensation and benefits by employee

The **Employee compensation and benefits inquiry** puts every element of each employee's compensation side by side, one row per employee, without grouping. It's built to be taken into Excel.

1. Open the inquiry

   Go to **Human resources ▸ GEMS reports ▸ Employee compensation and benefits inquiry**. It's after **Reward statement summary** in the menu.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Employee compensation and benefits inquiry. Source: GEMS HR Custom Reports guide, section 5.2 (no image in the guide). */}
   ![The GEMS reports menu with Employee compensation and benefits inquiry highlighted](./images/hr-view-compensation-and-benefits-by-employee-1.png)

2. Read the columns

   Each row starts with **Legal entity**, **Employee Id**, **Name**, **Position description**, **Department** and **Grade**, then:

   - one column for each compensation component, with its amount, not grouped by reward type,
   - benefit columns for **Medical insurance**, **Life insurance**, **Accommodation** and **Air ticket**,
   - for each child (up to 10): the child's name, tuition concession and transport concession,
   - **Total**, **Currency** and **Lines in other currencies**.

   Only components and benefits with an amount appear as columns, up to 50.

   {/* SCREENSHOT: Employee compensation and benefits inquiry results, using demo data. Crop to the employee columns, a few component columns and the child columns. Mark Total. Source: GEMS HR Custom Reports guide, section 5.2 (no image in the guide). */}
   ![The Employee compensation and benefits inquiry with component, benefit and child concession columns](./images/hr-view-compensation-and-benefits-by-employee-2.png)

3. Know how the amounts are worked out

   - Component and benefit amounts come from the same reward lines as the [Reward statement](./01-view-reward-statements-for-all-staff.md) for the as-of date, including payroll disbursements from 1 January to the as-of date. Adding up the component columns of one reward type gives the matching summary column.
   - Concessions are yearly values, worked out the same way as the [Staff tuition concession report](./03-view-staff-tuition-concessions.md): the fixed amount, otherwise the percentage of the yearly fee. A concession is transport when it came from the transport system or uses the bus transport concession code. Otherwise it's tuition. Concessions are included in **Total**.
   - Position is the primary position, or the first current one if none is primary.

4. Export it

   Click **Open in Microsoft Office** to take the inquiry into Excel.

**Total** here can differ from the **Reward statement summary** total. This inquiry counts every concession in force, as the Staff tuition concession report does, while the summary applies the concession engine rule.
