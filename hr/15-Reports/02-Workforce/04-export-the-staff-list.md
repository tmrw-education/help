---
draft: true
id: export-the-staff-list
summary:
  - "Go to **Human resources ▸ GEMS reports ▸ Export staff list** and choose the legal entities."
  - "Leave **Past employees** at **No** for current staff, or set it to **Yes** for leavers. It remembers your last choice."
  - "The Excel file has one row per employee, with personal, employment, position, contact, visa and bank details."
keywords: [export staff list, staff list excel, download staff list, employee export, past employees, leavers list, former staff, ex-employees, PastStaffList, bank details export, visa details export, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Export the staff list

Download a view-only Excel file of your current staff, or of your leavers. It replaces the older, editable staff list export.

1. Open the export

   Go to **Human resources ▸ GEMS reports ▸ Export staff list**.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Export staff list. Source: GEMS HR Custom Reports guide, section 2.5. */}
   ![The GEMS reports menu with Export staff list highlighted](./images/hr-export-the-staff-list-1.png)

2. Choose the legal entities

   In **Legal entities**, choose one or more legal entities you have access to. Leave it blank to export the legal entity you're working in.

3. Choose current staff or leavers

   Leave **Past employees** set to **No** for the current staff list, or set it to **Yes** to list leavers instead.

   The dialog remembers your last choice, so check **Past employees** every time you run the export.

   {/* SCREENSHOT: The Export staff list dialog. Crop to the dialog. Mark Legal entities and Past employees. Source: GEMS HR Custom Reports guide, section 2.5. */}
   ![The Export staff list dialog with Legal entities and Past employees](./images/hr-export-the-staff-list-2.png)

4. Run the export

   Confirm the dialog. The export runs straight away and downloads an Excel file. A leavers file is named `PastStaffList_<date>.xlsx`.

5. Read the file

   There's one row per employee, with 59 standard columns of personal, employment, position, contact, visa and bank details. After those, each identification type has three columns: number, issue date and expiry date.

   {/* SCREENSHOT: The downloaded staff list open in Excel. Crop to the first columns and rows, using demo data only. Source: GEMS HR Custom Reports guide, section 2.5. */}
   ![The exported staff list open in Excel](./images/hr-export-the-staff-list-3.png)

6. Know who's included and which details are used

   - **Current staff**: one row per current employment of type **Employee** in the legal entity.
   - **Past employees**: someone whose latest employment in the legal entity is an **Employee** employment that ended before today. Someone who left and was rehired is current, not past. Each person appears once.
   - **Position for past employees**: the primary position on their last day of employment, or the first position they held that day. The employment end date, last date worked and termination status come from the ended employment.
   - **Bank account**: the verified bank account only.
   - **Documents**: where an employee has several documents of one type, the verified one is used first, then the primary one, then the one with the latest expiry.

The file is view-only: changes you make in it don't go back into Dynamics 365.
