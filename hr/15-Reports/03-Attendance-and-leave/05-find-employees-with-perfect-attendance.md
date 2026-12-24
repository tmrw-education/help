---
draft: true
id: find-employees-with-perfect-attendance
summary:
  - "Go to **Time and attendance ▸ Inquiries and reports ▸ Attendance ▸ 100% attendance**."
  - "An employee qualifies when they have attendance on every working day they were employed in the period."
  - "Leave breaks 100% attendance unless its leave type has **Include in perfect attendance** ticked."
keywords: [100% attendance, perfect attendance, full attendance, attendance award, no absences, include in perfect attendance, attendance recognition, time and attendance, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Find employees with perfect attendance

The **100% attendance** report lists employees who attended every working day in a period, for example to recognise them.

1. Open the report

   Go to **Time and attendance ▸ Inquiries and reports ▸ Attendance ▸ 100% attendance**.

   {/* SCREENSHOT: Time and attendance ▸ Inquiries and reports ▸ Attendance menu. Crop to the menu. Mark 100% attendance. Source: GEMS HR Custom Reports guide, section 3.5. */}
   ![The Attendance menu with 100% attendance highlighted](./images/hr-find-employees-with-perfect-attendance-1.png)

2. Choose the period

   Set the period you want to check, then run the report.

   {/* SCREENSHOT: The 100% attendance report dialog. Crop to the dialog. Mark the period fields. Source: GEMS HR Custom Reports guide, section 3.5. */}
   ![The 100% attendance report dialog with the period](./images/hr-find-employees-with-perfect-attendance-2.png)

3. Read the results

   Each employee listed had perfect attendance in the period. The position shown is their primary position.

   {/* SCREENSHOT: The 100% attendance report output, using demo data. Crop to the first rows. Source: GEMS HR Custom Reports guide, section 3.5. */}
   ![The 100% attendance report listing employees with perfect attendance](./images/hr-find-employees-with-perfect-attendance-3.png)

4. Know who qualifies

   - An employee qualifies when they have attendance on every working day of the period they were employed. A joiner is checked from their joining date.
   - Attendance comes from clock-in records, using the clock-in day in the legal entity's time zone.
   - Leave normally breaks 100% attendance.

5. Let a leave type count as attended

   To stop a leave type breaking perfect attendance, tick **Include in perfect attendance** on the leave type setup (see [Set up leave plans and types](../../11-Leave/01-set-up-leave-plans-and-types.md)). A day of approved or completed leave of that type then counts as attended.

If someone you expected is missing, check their clock-in records for each working day, and whether any leave they took is of a type with **Include in perfect attendance** ticked.
