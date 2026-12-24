---
draft: true
id: check-the-active-employee-count
summary:
  - "Open **Active employee count**, or **Active employee count by staff level**, under **GEMS reports**."
  - "Set **As-of date**, and **Compare to date** to compare with another date, such as the same day last year."
  - "Contractors aren't counted, and nor is anyone serving notice after their last working day."
keywords: [active employee count, headcount, staff count, how many employees, number of staff, compare headcount, year on year, staff category, staff level, no staff category, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Check the active employee count

See how many active employees each legal entity has on a date, and compare it with another date, such as this month against the same month last year.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Active employee count**.

   To break the count down by staff level instead of staff category, open **Active employee count by staff level**, a separate menu item next to it. It works the same way.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Active employee count and Active employee count by staff level. Source: GEMS HR Custom Reports guide, sections 2.1 and 2.2. */}
   ![The GEMS reports menu with the two Active employee count items](./images/hr-check-the-active-employee-count-1.png)

2. Set the dates

   - **As-of date**: the date to count on. It defaults to today.
   - **Compare to date**: the date to compare with. It defaults to the same day last year. Leave it empty if you don't need a comparison: the comparison columns are then hidden.

3. Choose the breakdown

   Set **By staff category** (or **By staff level**) to **Yes** for one row per legal entity and category, or **No** for one total row per legal entity.

   {/* SCREENSHOT: Active employee count filters. Crop to the filter area. Mark As-of date, Compare to date and By staff category. Source: GEMS HR Custom Reports guide, section 2.1. */}
   ![The Active employee count filters: As-of date, Compare to date and By staff category](./images/hr-check-the-active-employee-count-2.png)

4. Read the results

   Each row shows the legal entity and its name, the staff category (or staff level) and description, the active employees on the as-of date and on the compare date, the change, and the change %. You see only the legal entities you have access to.

   Staff category and staff level come from the employee's primary position as it stood on each date. Employees with no primary position, or whose position has no category or level, are grouped under **No staff category** or **No staff level**, so each legal entity's rows always add up to its total.

   {/* SCREENSHOT: Active employee count results with By staff category set to Yes and a compare date. Crop to the grid. Mark the change and change % columns. Source: GEMS HR Custom Reports guide, section 2.1. */}
   ![Active employee count results by legal entity and staff category, with the change columns](./images/hr-check-the-active-employee-count-3.png)

5. Know who's counted

   An employee counts on a date when all of these are true:

   - They have an employment of type **Employee** that's valid on that day in the legal entity. Contractors aren't counted.
   - Their worker status isn't **Not on board**.
   - Their last date worked is empty or isn't before that day. They're still counted on their last working day, but someone serving notice after their last working day isn't.

These numbers can differ from the older GEMS staff count batch, because this report leaves out contractors, still counts an employee on their last working day, and covers every legal entity you can access.
