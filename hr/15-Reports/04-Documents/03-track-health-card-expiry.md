---
draft: true
id: track-health-card-expiry
summary:
  - "Set **Expiry tracking** to **Yes** on each identification type to track, such as Health card and RTA permit."
  - "Go to **Human resources ▸ GEMS inquiries ▸ Health card expiry**."
  - "Set **Expired or expiring within days**: 90 by default, or 0 to see every current employee."
keywords: [health card expiry, health card, rta permit, expiry tracking, expiring health card, non-visa documents, document reminders, identification types, gems inquiries, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Track health card expiry

**Health card expiry** tracks health cards, RTA permits and similar documents that need an expiry reminder, separately from visa documents. You choose which document types it tracks.

1. Turn on expiry tracking

   Go to **Human resources ▸ Setup ▸ Identification types**. On each type you want to track, such as **Health card** and **RTA permit**, set **Expiry tracking** to **Yes**. You can track up to 10 types.

   {/* SCREENSHOT: The Identification types form with a Health card type selected. Crop to the type list and its details. Mark Expiry tracking. Source: GEMS HR Custom Reports guide, section 4.3. */}
   ![The Identification types form with Expiry tracking set to Yes on Health card](./images/hr-track-health-card-expiry-1.png)

2. Open the inquiry

   Go to **Human resources ▸ GEMS inquiries ▸ Health card expiry**. It's after **Document expiry** in the menu.

   {/* SCREENSHOT: The GEMS inquiries menu. Crop to the menu. Mark Health card expiry. Source: GEMS HR Custom Reports guide, section 4.3. */}
   ![The GEMS inquiries menu with Health card expiry highlighted](./images/hr-track-health-card-expiry-2.png)

3. Set how far ahead to look

   Enter the number of days in **Expired or expiring within days**. It defaults to 90. Enter 0 to see every current employee.

4. Read the results

   There's one row per current **Employee** employment in the legal entity, with **Legal entity**, **Employee Id**, **Name**, **Category**, **Position description** and an expiry date column for each tracked type. The soonest expiry comes first. Employees without the document have a blank date and appear last.

   When an employee has several documents of one type, the verified document is used first, then the primary one, then the one with the latest expiry.

   {/* SCREENSHOT: Health card expiry results, using demo data. Crop to the filter and the grid. Mark Expired or expiring within days and the tracked type columns. Source: GEMS HR Custom Reports guide, section 4.3. */}
   ![Health card expiry results with an expiry date column for each tracked document type](./images/hr-track-health-card-expiry-3.png)

If the inquiry shows no expiry columns, no identification type has **Expiry tracking** set to **Yes** yet.
