---
draft: true
id: see-who-has-completed-a-questionnaire
summary:
  - "Go to **Questionnaire ▸ View and analyze results ▸ Questionnaire inquiry**."
  - "Choose a **Questionnaire**, or leave it empty to see every one."
  - "Each row shows the employee, their position and line manager, the **Status** (**Scheduled** or **Completed**) and whether they've saved answers without submitting."
keywords: [questionnaire inquiry, who completed questionnaire, outstanding questionnaires, questionnaire status, scheduled questionnaire, completed questionnaire, responses saved, chase questionnaire, survey completion, questionnaire report, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# See who has completed a questionnaire

The **Questionnaire inquiry** lists scheduled and completed questionnaires by employee, with their position, line manager and department, so you can see who still has a questionnaire to complete.

1. Open the inquiry

   Go to **Questionnaire ▸ View and analyze results ▸ Questionnaire inquiry**.

   {/* SCREENSHOT: Questionnaire ▸ View and analyze results menu. Crop to the menu. Mark Questionnaire inquiry. Source: GEMS HR Custom Reports guide, section 6.1. */}
   ![The View and analyze results menu with Questionnaire inquiry highlighted](./images/hr-see-who-has-completed-a-questionnaire-1.png)

2. Choose the questionnaire

   Choose a questionnaire in **Questionnaire**, or leave it empty to see every questionnaire. The list refreshes when you change it.

   {/* SCREENSHOT: The Questionnaire filter on the Questionnaire inquiry. Crop to the filter. Mark Questionnaire. Source: GEMS HR Custom Reports guide, section 6.1. */}
   ![The Questionnaire filter on the Questionnaire inquiry](./images/hr-see-who-has-completed-a-questionnaire-2.png)

3. Read the results

   There's one row per questionnaire session, with **Employee Id**, **Name**, the legal entity and its name, **Position description**, **Staff level**, **Tier**, **Line manager name**, **Department**, the questionnaire and its name, **Status** and **Responses saved**.

   - **Scheduled**: the employee hasn't submitted it yet.
   - **Completed**: the employee has submitted it.
   - **Responses saved** is ticked when the employee has saved answers in EmployeeXP but not submitted them.

   {/* SCREENSHOT: Questionnaire inquiry results, using demo data. Crop to the grid. Mark the Status and Responses saved columns. Source: GEMS HR Custom Reports guide, section 6.1. */}
   ![Questionnaire inquiry results with the Status and Responses saved columns](./images/hr-see-who-has-completed-a-questionnaire-3.png)

4. Know which sessions are shown

   - Only sessions in the legal entity you're working in, with the status **Scheduled** or **Completed**.
   - Only sessions where an employee answers about themselves. Anonymous sessions, and sessions about another person such as applicant references, are left out.
   - When an employee has both a scheduled and a completed session of the same questionnaire, only the completed one is shown.

5. Know where the employee details come from

   - **Legal entity**: the employment valid today. If the employee is employed in the legal entity you're working in, that one is used.
   - **Position**: the primary position valid today, or another current position. **Position description**, **Staff level**, **Tier** and **Department** come from that position as it is today.
   - **Line manager**: the worker in the position that the employee's position reports to in the line hierarchy, as of today.

To see what people answered, use the [Questionnaire response inquiry](./02-view-questionnaire-responses.md). To schedule a questionnaire, see [Set up a questionnaire schedule](../../02-Questionnaires/01-set-up-questionnaire-schedule.md).
