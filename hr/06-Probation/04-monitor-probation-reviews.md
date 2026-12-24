---
id: monitor-probation-reviews
summary:
  - "Open the HR **Probation Reviews** form in D365."
  - "Filter by employee and review the status, ratings, comments, and workflow stage."
  - "Use **View History** to trace workflow routing and condition outcomes."
keywords: [monitor probation, HR probation reviews, probation status, review progress, workflow history, probation oversight, stage 2 outcome, outstanding probation reviews, date finished, probation report, manager can't see probation review, 12 months]
video:
  youtube:
  bunny:
---

# Monitor probation reviews

Human Resources (HR) can view all probation reviews — in progress or completed — from a central form in Dynamics 365 (D365), including workflow status, manager ratings, and employee feedback.

1. Open the HR Probation Reviews form

   In D365, go to **Human resources ▸ Probation Management ▸ Probation Reviews**.

   ![Navigating to the HR probation review template](./images/monitor-probation-reviews-1.png)

2. Find the review

   Use the grid filters to narrow the list by employee, review type, status, **Start date**, **End date** or **Date finished**. Filtering on status and dates is the quickest way to find outstanding reviews.

   Each probation review stage is its own record, so an employee can appear more than once. **Start date** and **End date** are the scheduled review period, and **Date finished** is when the review was actually completed.

   To work on the list in Excel, click **Open in Microsoft Office**.

3. Review the record

   For each review, you can see:
   - Employee name and review type (Stage 1 or Stage 2)
   - Manager's competency ratings and comments
   - Employee feedback comments
   - Current workflow status: Processing, Assigned, or Completed
   - For Stage 2 reviews: the **Review Outcome** (Meets Expectations/Performance Concerns)

   Stage 2 records show Stage 1 comments alongside Stage 2 comments for comparison.

   ![The probation review detail record showing manager competency ratings, employee comments, and the Review Outcome field](./images/monitor-probation-reviews-2.png)

4. View workflow history

   Click **View History** to trace the full workflow routing — who took each action, which workflow conditions evaluated to true or false, and when each step completed.

   ![The Review menu expanded to show how to view workflow history](./images/monitor-probation-reviews-3.png)

5. Know how long managers can see a completed review

   A completed probation review stays visible to the line manager in EmployeeXP for 12 months from its **Date finished**. After that it drops out of the manager's view, but the record isn't deleted from D365: you can still see it here.

6. Confirm successful completion

   When a Stage 2 review is completed with "Meets Expectations", HR is notified. Update the employee's **Probation Status** to **Confirmed** on their employee record to finalise the process. Where the outcome is "Performance Concerns", the workflow routes directly to HR only — the employee is not notified of the outcome, and HR takes the appropriate next steps.
