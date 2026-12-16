---
draft: true
id: configure-transfer-credit-settings
summary:
  - "Configure the advance tax posting profile, notification template and FeeHead dimensions."
  - "Set **Auto settle prepayments** to **Yes** and complete the intercompany journal setup."
  - "Add a **Transfer** email address on each destination school that can receive credit."
keywords: [transfer credit setup, advance tax posting profile, auto settle prepayments, feehead dimension, transfer email, intercompany setup]
video:
  youtube:
  bunny:
---

# Configure transfer credit settings

Complete these settings in every school involved in a credit transfer. The system validates the setup when you start or confirm a transfer and stops the process if required configuration is missing.

1. Configure Accounts receivable parameters

   Open **Accounts receivable ▸ Setup ▸ Accounts receivable parameters** and complete the following fields:

   - **Advance tax posting profile**: identifies advance tax invoices and their reversals.
   - **Transfer credit balance to contact**: the email template used for a student or sibling transfer.

   The transfer still completes if the email template or receiving address is missing, but no notification email is sent.

   {/* SCREENSHOT: Accounts receivable parameters. Crop to the advance tax posting profile and transfer credit balance email fields. Mark both fields. */}
   ![Accounts receivable parameters showing the advance tax and transfer notification settings](./images/finops-configure-transfer-credit-settings-1.png)

2. Configure Fee schedule parameters

   Open Fee schedule parameters and complete the following fields:

   - **FeeHead dimension name**: the dimension used to read and post FeeHead values.
   - **Cashflow dimension name**: the dimension used on a new advance tax invoice.
   - **Advance tax invoice template**: the template used to create a new advance tax invoice.
   - **Auto settle prepayments**: set to **Yes** to allow automatic settlement.

   Complete these settings for each receiving school that may create a new advance tax invoice.

   {/* SCREENSHOT: Fee schedule parameters. Crop to the FeeHead, cash flow, advance tax invoice and auto settlement fields. Mark the fields. */}
   ![Fee schedule parameters showing the dimensions, template and automatic settlement settings](./images/finops-configure-transfer-credit-settings-2.png)

3. Configure the intercompany journal

   Open the intercompany journal setup for each school pair. Configure the originating and destination companies, journal names, credit and debit main accounts and posting profiles.

   The configuration must exist for the selected sending and receiving school combination. For setup steps and field values, see [Set Up Intercompany Channel](./set-up-intercompany-channel.md).

4. Configure the receiving school email

   On each destination legal entity, add an email address with purpose **Transfer**.

   The notification template can use **CustomerAccount** and **CustomerName** for the receiving student. If no email address or template is configured, the transfer completes and shows **No email sending due to missing email setup**.

   {/* SCREENSHOT: Destination school email setup. Crop to the email address and purpose field with Transfer selected. Mark both fields. */}
   ![The receiving school email setup showing an address with purpose Transfer](./images/finops-configure-transfer-credit-settings-3.png)
