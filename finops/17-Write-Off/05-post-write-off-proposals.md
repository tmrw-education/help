---
draft: true
id: post-write-off-proposals
summary:
  - "Choose selected proposals and enter a posting date."
  - "Create an open write-off journal or post it automatically."
  - "Review posting results and any transaction-level error messages."
keywords: [post write-off proposals, auto post, write-off journal, general journals, settle original voucher]
video:
  youtube:
  bunny:
---

# Post write-off proposals

Use this task to create one write-off journal for selected proposals and optionally post it.

1. Open the posting task

   Go to **Academic management ▸ Write-off ▸ Post Write-off proposals**.

   You can also select one or more proposals in the review form and choose **Post Write-off proposals** on the **Write-off** tab.

   {/* SCREENSHOT: Post Write-off proposals dialog. Mark Posting date, Auto post and Records to include. */}
   ![The Post Write-off proposals dialog](./images/finops-post-write-off-proposals-1.png)

2. Set the posting options

   In **Parameters**, enter:

   - **Posting date**: the transaction date of the write-off journal lines.
   - **Auto post**: select **No** to leave the journal open for review and later posting. Select **Yes** to create and post the journal in one run.

   Under **Records to include**, use filters to select proposals when you open the task outside the review form.

3. Create the journal

   Select **OK**. The task creates one write-off journal for all selected proposals.

   The journal name comes from **Credit and collections ▸ Setup ▸ Accounts receivable parameters ▸ Collections ▸ Write-off journal**.

   The journal contains one line per voucher. Other vouchers continue processing if one voucher fails a validation check.

4. Check the journal lines

   For each line, the system uses:

   - **Account**: the student's customer account.
   - **Posting profile**: the original voucher's posting profile.
   - **Amount**: the open balance. A debit balance is posted as a credit and a credit balance as a debit.
   - **Offset account**: the offset main account next to the default write-off reason.
   - **Reason code**: the default write-off reason.
   - **Description**: the journal name, original description and original voucher number.
   - **Financial dimensions**: from the original voucher first, then the customer, then the write-off journal name defaults for dimensions still empty.
   - **Settlement**: the original voucher is marked for settlement, so posting the journal settles it automatically.

5. Resolve posting checks

   Before a voucher is added to the journal, the system checks that it is still open, the balance has not changed debit to credit or credit to debit, the posting profile is still eligible and it is not marked for settlement elsewhere.

   If a check fails, the line stays **Created** and the reason appears in **Error message**. Remove the line or fix the source issue, then run the task again.

6. Work with an open journal

   When **Auto post** is **No**, open **General ledger ▸ Journal entries ▸ General journals** and find the write-off journal.

   Posting the journal changes eligible lines to **Posted** and settles the original vouchers. The proposal shows **Posting date** and **Posted by**.

   Deleting the journal removes its link from the proposal and its lines, which return to **Created**. Those lines are added to a new journal the next time posting runs.

7. Check the run summary

   The summary shows the number of journals created, journals posted, proposals posted, transactions posted and transactions failed.

   Refresh **Review and process write-off proposals** if a status appears out of date. The form updates proposal and line statuses when opened or refreshed.
