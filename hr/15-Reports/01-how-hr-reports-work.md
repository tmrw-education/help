---
draft: true
id: how-hr-reports-work
summary:
  - "The GEMS HR reports are read-only: running one never changes employee data."
  - "Most open on screen, rebuild when you change a filter, and export with **Open in Microsoft Office**."
  - "They show the legal entity you're working in, count only **Employee** employments, and take position details from the primary position."
  - "Each report has its own security privilege. If one is missing from your menu, ask your security administrator."
keywords: [hr reports, gems reports, gems inquiries, custom reports, inquiries, headcount report, staff reports, which report, export to excel, open in microsoft office, report access, report missing from menu, dynamics 365, d365, hr]
video:
  youtube:
  bunny:
---

# How HR reports work

The GEMS HR reports give you workforce, leave, document, pay and questionnaire figures across your school or schools. This page covers the rules that apply to every report, so you can read the figures with confidence and explain them to others. Each report then has its own page.

1. Know what the reports do

   Most reports are **inquiries**: they open on screen and rebuild their rows whenever you change a filter. To take the results into Excel, click **Open in Microsoft Office** in the Action Pane. A few reports are Excel exports or printed reports instead, and their pages say so.

   Nothing you do in a report changes employee data.

   {/* SCREENSHOT: Any GEMS inquiry, for example Basic employee details, with the Action Pane visible. Crop to the Action Pane and the first rows. Mark Open in Microsoft Office. Source: GEMS HR Custom Reports guide. */}
   ![A GEMS inquiry with the Open in Microsoft Office button in the Action Pane](./images/hr-how-hr-reports-work-1.png)

2. Know where to find them

   Most reports are under **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports**. The rest are under **Human resources ▸ GEMS inquiries**, **Time and attendance ▸ Inquiries and reports ▸ Attendance**, **Questionnaire ▸ View and analyze results** or **Human resources ▸ Performance**.

   {/* SCREENSHOT: Human resources ▸ Workers ▸ Inquiries and reports, expanded to show the GEMS reports group. Crop to the menu. Mark the GEMS reports group. Source: GEMS HR Custom Reports guide. */}
   ![The Inquiries and reports menu expanded to show the GEMS reports group](./images/hr-how-hr-reports-work-2.png)

   | Area | Reports |
   |---|---|
   | Workforce | [Active employee count](./02-Workforce/01-check-the-active-employee-count.md), [Employee movement report](./02-Workforce/02-run-the-employee-movement-report.md), [Basic employee details](./02-Workforce/03-view-basic-employee-details.md), [Export staff list](./02-Workforce/04-export-the-staff-list.md) |
   | Attendance and leave | [Attendance and leave inquiry](./03-Attendance-and-leave/01-view-attendance-and-leave-by-day.md), [Leave status report](./03-Attendance-and-leave/02-run-the-leave-status-report.md), [Leave taken summary](./03-Attendance-and-leave/03-view-leave-taken-in-a-period.md), [Leave and attendance calendar](./03-Attendance-and-leave/04-print-the-leave-and-attendance-calendar.md), [100% attendance](./03-Attendance-and-leave/05-find-employees-with-perfect-attendance.md) |
   | Documents and compliance | [Document expiry](./04-Documents/01-check-expiring-documents.md), [Missing documents](./04-Documents/02-find-missing-documents.md), [Health card expiry](./04-Documents/03-track-health-card-expiry.md), [DEWA Ejari report](./04-Documents/04-view-dewa-and-ejari-documents.md) |
   | Pay and benefits | [Reward statement](./05-Pay-and-benefits/01-view-reward-statements-for-all-staff.md), [Employee compensation and benefits inquiry](./05-Pay-and-benefits/02-view-compensation-and-benefits-by-employee.md), [Staff tuition concession report](./05-Pay-and-benefits/03-view-staff-tuition-concessions.md), [Airfare with employee dependent report](./05-Pay-and-benefits/04-export-airfare-with-dependants.md) |
   | Questionnaires | [Questionnaire inquiry](./06-Questionnaires/01-see-who-has-completed-a-questionnaire.md), [Questionnaire response inquiry](./06-Questionnaires/02-view-questionnaire-responses.md) |
   | Performance | [Employee talent mapping](./07-Performance/01-view-the-talent-mapping-report.md), [Worker goals report](./07-Performance/02-run-the-worker-goals-report.md), [Calibration inquiry](../13-Performance/08-monitor-the-calibration-inquiry.md), [Reviews](../13-Performance/07-track-performance-reviews.md), [Probation reviews](../06-Probation/04-monitor-probation-reviews.md) |

3. Know which legal entity you're seeing

   Unless a report says otherwise, it shows employees of the legal entity (company) you're working in. To see another school, switch company, or use the legal entity selection where the report offers one. Reports that cover several legal entities only show the ones you have access to.

4. Know who counts as an employee

   An employee is an employment of type **Employee** that's valid in the legal entity. Contractors aren't included unless the report's page says so.

5. Know where position details come from

   Position, staff level, staff category and department come from the employee's **primary position**. If no primary position is recorded, the newer inquiries use the first position the employee currently holds (the one with the earliest start date). Older reports show only the primary position, so these columns can be blank there.

   The **line manager** is the worker in the position that the employee's position reports to. If that position is vacant, the line manager columns are blank.

6. Know how dates are worked out

   Dates are worked out in the legal entity's own time zone, so a clock-in just after midnight counts on the correct local day.

7. Know who can open each report

   Each report has its own menu item, secured by a view-only privilege grouped in a duty:

   - **TMRW HR reports** role: every report.
   - **TMRW Human resource** role: also **Basic employee details**, **Health card expiry**, **Leave taken summary** and **Employee compensation and benefits inquiry**.
   - **TMRW Questionnaire** role: the two questionnaire inquiries.

   If a report is missing from your menu, ask your security administrator to check your role assignment for that legal entity.

If a figure still looks wrong, check the filters and the as-of date first, then the setup the report's page mentions, such as the position's staff category or the identification type flags. If the data looks right and the result still doesn't, contact the HR systems team with the report name, legal entity, filters used and an example employee.
