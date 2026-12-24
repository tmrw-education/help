---
draft: true
id: check-expiring-documents
summary:
  - "Go to **Human resources ▸ GEMS inquiries** and open **Document expiry**, or **Document expiry unit** for visas your entity sponsors."
  - "Set **Expired or expiring within days**: 90 by default, or 0 to see every employee."
  - "Each document shows **Expired**, **Expiring**, **Valid** or **No expiry date**, and the list is sorted with the most urgent first."
keywords: [document expiry, document expiry unit, expiring documents, expired visa, visa expiry, passport expiry, emirates id expiry, labour card expiry, days remaining, visa issue unit, sponsored visas, pro, gems inquiries, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Check expiring documents

**Document expiry** shows employees whose identity and visa documents have expired or will expire soon, so you can start renewals in time.

1. Choose the view

   Go to **Human resources ▸ GEMS inquiries**, then open one of:

   - **Document expiry**: current employees of the legal entity you're working in.
   - **Document expiry unit**: employees whose visa issue unit is the legal entity you're working in, wherever they're employed. Use it when visas are sponsored by a different entity from the one the employee works for.

   {/* SCREENSHOT: The GEMS inquiries menu. Crop to the menu. Mark Document expiry and Document expiry unit. Source: GEMS HR Custom Reports guide, section 4.1. */}
   ![The GEMS inquiries menu with Document expiry and Document expiry unit](./images/hr-check-expiring-documents-1.png)

2. Set how far ahead to look

   Enter the number of days in **Expired or expiring within days**. It defaults to 90. Enter 0 to see every employee, whatever their expiry dates.

   {/* SCREENSHOT: Document expiry with the days filter. Crop to the filter and the first rows. Mark Expired or expiring within days. Source: GEMS HR Custom Reports guide, section 4.1. */}
   ![Document expiry with the Expired or expiring within days filter](./images/hr-check-expiring-documents-2.png)

3. Read the results

   There's one row per employee, with their position, staff level, category and seniority date. Then each identification type marked as **Visa information** (up to 10 types) has its own set of columns: ID number, expiry date, status and days remaining.

   {/* SCREENSHOT: Document expiry unit results, using demo data. Crop to the employee columns and the first document type's columns. Mark the status and days remaining columns. Source: GEMS HR Custom Reports guide, section 4.1. */}
   ![Document expiry results with a set of columns for each document type](./images/hr-check-expiring-documents-3.png)

4. Read the status

   Each document has a status:

   - **Expired**: the expiry date has passed.
   - **Expiring**: it expires within the days you entered, or within 90 days when you entered 0.
   - **Valid**: it expires later than that.
   - **No expiry date**: no expiry date is recorded.

   The employee's overall status and days remaining are based on the document that expires first. The list is sorted by status, then by soonest expiry.

5. Know which document is shown

   When an employee has several documents of one type, the verified document is shown first, then the primary one, then the one with the latest expiry.

If **Document expiry unit** is empty, check that **Visa issue unit** is filled on the employees' visa information (see [Record visa information](../../04-Visa-Work-Authorisation/06-record-visa-information.md)).
