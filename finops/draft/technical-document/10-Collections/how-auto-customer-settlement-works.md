---
draft: true
id: how-auto-customer-settlement-works
summary:
  - "The task matches open customer credits to open debits for the same customer and FeeHead."
  - "It uses FIFO and applies General, Prepayment and advance tax posting profile rules."
  - "All outstanding transactions are included, with no date filter."
keywords: [how automatic settlement works, FeeHead, FIFO, posting profile, open customer credits, customer settlement]
video:
  youtube:
  bunny:
---

# How automatic customer settlement works

Auto customer settlement by FeeHead settles open customer credits, such as payments, credit notes and eligible prepayment journal vouchers, against open customer debits, such as invoices.

1. It selects the customers

   The task processes the customer range in **Records to include**. Leave the customer account range blank to process all customers in the legal entity.

2. It checks the credit and debit

   A credit must belong to the same customer and have the same FeeHead as the debit.

   The posting profiles must also match the rules for the task:

   - An advance tax voucher settles only with another advance tax voucher.
   - A non-advance-tax voucher settles only on the General or Prepayment posting profile.
   - A voucher on another posting profile is skipped.

3. It applies FIFO

   The task processes credits oldest first. Each credit settles the oldest matching debits first. The credit or debit may remain open if only part of the amount is matched.

4. It processes every outstanding date

   The task does not apply a period or transaction date filter. Every open transaction of the selected customers is eligible, whatever its date.

5. It skips marked or unsupported transactions

   Transactions marked elsewhere, such as on an unposted cashier receipt, are left untouched. Sales order prepayment invoices are not processed. Customer prepayment journal vouchers on an eligible Prepayment posting profile are processed.

6. It records the run

   The task writes the settlement date and each settled voucher to the batch log. A summary shows settled, unmatched, skipped and failed vouchers.

The settlement date is the date the task runs in the company time zone. The task does not change FeeHead values or posting profiles.
