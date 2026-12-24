---
draft: true
id: view-attendance-and-leave-by-day
summary:
  - "Go to **Time and attendance ▸ Inquiries and reports ▸ Attendance ▸ Attendance and leave inquiry**."
  - "Choose a period of up to 31 days. You get one row per employee per day, with clock in, clock out and any leave."
  - "The data is live from the attendance logs and leave requests, so there's nothing to generate first."
keywords: [attendance and leave inquiry, daily attendance, attendance by day, clock in, clock out, punches, no attendance, who was absent, leave status, attendance report, time and attendance, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View attendance and leave by day

The **Attendance and leave inquiry** shows each employee's attendance and leave day by day, read live from the attendance logs and leave requests. There's no generate or purge job: the data is always current.

1. Open the inquiry

   Go to **Time and attendance ▸ Inquiries and reports ▸ Attendance ▸ Attendance and leave inquiry**.

   {/* SCREENSHOT: Time and attendance ▸ Inquiries and reports ▸ Attendance menu. Crop to the menu. Mark Attendance and leave inquiry. Source: GEMS HR Custom Reports guide, section 3.1. */}
   ![The Attendance menu with Attendance and leave inquiry highlighted](./images/hr-view-attendance-and-leave-by-day-1.png)

2. Choose the period

   Set **From date** and **To date**. The inquiry opens on today, and the period can be up to 31 days: if you move one date past that limit, the other adjusts automatically.

   To narrow the list, filter by staff level, tier or staff category.

3. Read the results

   There's one row per employee for each day they were employed, with the date, position, staff level, tier, category, line manager, attendance type, clock in, clock out, leave request, leave type and leave status.

   {/* SCREENSHOT: Attendance and leave inquiry results for a short period. Crop to the date filters and the grid. Mark the Clock in, Clock out and Leave status columns. Source: GEMS HR Custom Reports guide, section 3.1. */}
   ![The Attendance and leave inquiry with one row per employee per day](./images/hr-view-attendance-and-leave-by-day-2.png)

4. Know how the figures are worked out

   - **Clock in** is the first punch of the day, and **Clock out** is the latest clock-out. A single punch with no clock-out leaves **Clock out** blank.
   - Office and on-duty punches take priority over work-from-home entries on the same day.
   - A day with no punch shows **No attendance**.
   - Leave shows for requests that are **Approved**, **Completed**, **Submitted** or **In review**, and the **Leave status** column tells you which. A completed leave that was later cancelled no longer shows a leave type.
   - Position and line manager are taken as they were during the period, not as they are today.

To change a punch, adjust the attendance record (see [Adjust an attendance record](../../14-Time-and-Attendance/08-adjust-an-attendance-record.md)).
