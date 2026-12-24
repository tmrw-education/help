---
draft: true
id: print-the-leave-and-attendance-calendar
summary:
  - "Run the calendar from **Human resources ▸ GEMS reports** for an Excel file, or **Leave and absence ▸ Manage leave** to print it."
  - "Choose the period and one or more legal entities."
  - "Each day shows a code: a leave type code, **P** present, **W** weekend, **H** holiday, **LOP** loss of pay or **NA** not employed."
keywords: [leave and attendance calendar, attendance calendar, leave calendar, monthly calendar, day codes, LOP, loss of pay, present, public holiday, print calendar, excel calendar, manage leave, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Print the leave and attendance calendar

The leave and attendance calendar is a month-style calendar for each employee, showing every day's status as a code.

1. Open the calendar

   Choose how you want it:

   - **Excel file**: go to **Human resources ▸ GEMS reports**, then the leave and attendance calendar.
   - **Printable report**: go to **Leave and absence ▸ Manage leave**.

   {/* SCREENSHOT: The menu item for the leave and attendance calendar. Crop to the menu. Mark the calendar menu item. Source: GEMS HR Custom Reports guide, section 3.4. */}
   ![The menu item for the leave and attendance calendar](./images/hr-print-the-leave-and-attendance-calendar-1.png)

2. Choose the period and legal entities

   Choose the period, and one or more legal entities you have access to. The legal entity you're working in is selected by default.

   {/* SCREENSHOT: The calendar dialog. Crop to the dialog. Mark the period and legal entity fields. Source: GEMS HR Custom Reports guide, section 3.4. */}
   ![The leave and attendance calendar dialog with the period and legal entities](./images/hr-print-the-leave-and-attendance-calendar-2.png)

3. Read the day codes

   | Code | Meaning |
   |---|---|
   | Leave type code | Leave on that day, approved or pending. Pending leave is coloured differently |
   | **P** | Present |
   | **W** | Weekend, or a closed day in the work calendar |
   | **H** | Public holiday |
   | **LOP** | Loss of pay: a past working day with no attendance and no leave |
   | **NA** | Not employed in the legal entity on that day |

   {/* SCREENSHOT: The calendar output for a month, using demo data. Crop to a few employees. Mark a leave code, a pending leave cell and an LOP cell. Source: GEMS HR Custom Reports guide, section 3.4. */}
   ![The leave and attendance calendar with day codes for each employee](./images/hr-print-the-leave-and-attendance-calendar-3.png)

4. Know how leave is shown

   Approved, completed, submitted and in-review requests are shown. If an employee changed or cancelled leave, the latest request for that employee, leave type and day decides what's shown, and a latest request with zero days means no leave. A day with both approved and pending leave shows as approved.

**LOP** is worked out from what's recorded: if a past working day shows **LOP** wrongly, check the attendance logs and leave requests for that day.
