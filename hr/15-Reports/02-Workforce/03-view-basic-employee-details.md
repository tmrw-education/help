---
draft: true
id: view-basic-employee-details
summary:
  - "Go to **Human resources ▸ GEMS inquiries ▸ Basic employee details**."
  - "One row per current employee of your legal entity: contact details, line manager, join dates, category, department, position and title."
  - "**Email** shows only a business email: it's blank when the primary email is personal or missing."
keywords: [basic employee details, staff contact list, employee list, staff list, line manager, reports to, date of joining, group doj, email address, user id, department, gems inquiries, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View basic employee details

**Basic employee details** is a one-line-per-employee contact and job sheet for the legal entity you're working in.

1. Open the inquiry

   Go to **Human resources ▸ GEMS inquiries ▸ Basic employee details**.

   {/* SCREENSHOT: The GEMS inquiries menu. Crop to the menu. Mark Basic employee details. Source: GEMS HR Custom Reports guide, section 2.4. */}
   ![The GEMS inquiries menu with Basic employee details highlighted](./images/hr-view-basic-employee-details-1.png)

2. Read the columns

   There's one row for each current **Employee** employment in the legal entity.

   | Column | Where it comes from |
   |---|---|
   | **Legal entity** | The legal entity of the employment |
   | **Employee Id** | The personnel number |
   | **Name**, **First name**, **Middle name**, **Last name** | The employee's person record |
   | **Reports to Id** and **Reports to** | The line manager's personnel number and name. Blank when the manager's position is vacant |
   | **Group DOJ** | The employee's seniority date |
   | **Legal entity date of join** | The start date of the current employment in this legal entity |
   | **Category** | The description of the staff category on the position |
   | **Department** | The department of the position |
   | **Position description** | The primary position, or the first active position if there's no primary |
   | **Title** | The job title of the job linked to the position |
   | **Email** | The primary email address with the **Business** purpose. Blank when the primary email is personal or missing |
   | **User id** | The system user linked to the employee |

   {/* SCREENSHOT: Basic employee details grid. Crop to the grid and first rows. Mark the Reports to and Email columns. Source: GEMS HR Custom Reports guide, section 2.4. */}
   ![The Basic employee details grid with the Reports to and Email columns](./images/hr-view-basic-employee-details-2.png)

3. Export it

   Click **Open in Microsoft Office** to take the list into Excel.

To see another school's employees, switch to that legal entity.
