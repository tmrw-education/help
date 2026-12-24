---
draft: true
id: run-the-employee-movement-report
summary:
  - "Open **Employee movement report** under **GEMS reports** and set **From date**, **To date** and the legal entities."
  - "It lists every joiner, promotion, transfer, position change, termination and transfer out in the period."
  - "It prints on A3 landscape and ends with a summary by movement type."
keywords: [employee movement report, joiners and leavers, new joiners, starters, promotions, transfers, transfer out, terminations, leavers, position changes, staff turnover, personnel actions, employee movement type, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Run the employee movement report

List every movement of employees in one or more legal entities during a period: new joiners, promotions, transfers, position changes, terminations and transfers out. This is a printed report.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Employee movement report**.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Employee movement report. Source: GEMS HR Custom Reports guide, section 2.3. */}
   ![The GEMS reports menu with Employee movement report highlighted](./images/hr-run-the-employee-movement-report-1.png)

2. Set the period and legal entities

   Enter the **From date** and **To date**, and choose the legal entities to include.

   {/* SCREENSHOT: The Employee movement report dialog. Crop to the dialog. Mark From date, To date and the legal entity selection. Source: GEMS HR Custom Reports guide, section 2.3. */}
   ![The Employee movement report dialog with From date, To date and the legal entity selection](./images/hr-run-the-employee-movement-report-2.png)

3. Read the report

   Each row is one movement, with the employee ID and name, the movement type, action ID and reason, the old and new position details, whether the employee is local or overseas, the last working date and, for transfers out, the legal entity the employee moved to. The report prints on A3 landscape and ends with a summary by movement type.

   {/* SCREENSHOT: The printed Employee movement report. Crop to the first rows and the summary by movement type. Mark the movement type column. Source: GEMS HR Custom Reports guide, section 2.3. */}
   ![The printed Employee movement report, with movement rows and the summary by movement type](./images/hr-run-the-employee-movement-report-3.png)

4. Know where each movement comes from

   Movements come from completed personnel actions, and each one appears once. The movement type is the **Employee movement type** set on the personnel action type, so set it on every personnel action type you want reported (see [Configure personnel action types](../../03-Onboarding/07-configure-personnel-action-types.md)).

   | Movement | When it appears |
   |---|---|
   | **Transfer** | A personnel action changes the employee's legal entity |
   | **Termination** | An employment in a selected legal entity ends in the period, and no new employment starts within one day |
   | **Transfer out** | The employee moves to a legal entity you didn't select. The row appears in the legal entity they left, with **Transfer to LE** filled. If you selected the new legal entity too, you see only the **Transfer** row there |

Dates are shown in the legal entity's time zone, and only primary positions are considered.
