---
id: track-performance-reviews
summary:
  - "In D365, go to **Human Resources ▸ Performance ▸ Reviews** to see every review and its current status."
  - "Open a review to read the goals, the employee's comments and the manager's comments side by side."
  - "The **Ratings** tab shows each rating, its weight, and the total and average scores for the cycle."
keywords: [reviews list, performance review status, ready for review, in progress, completed, ratings tab, weightage, total score, average score, manager comments, employee comments, D365, employeexp]
video:
  youtube:
  bunny:
---

# Track performance reviews in D365

The Reviews list is where Human Resources (HR) confirms the batch job worked and follows reviews as employees and managers complete them. Everything submitted from EmployeeXP is visible here, including comments and ratings from both sides.

1. Open the Reviews list

   In Dynamics 365 (D365), go to **Human resources ▸ Performance ▸ Reviews**. If you just ran the batch job, refresh the list to load the new records.

   Filter by performance year, review stage and review status, or by any of the employee columns, to narrow the list.

   ![The Reviews list in D365 showing review records and their statuses](./images/track-performance-reviews-1.png)

2. Check a review's stage and status

   Each review belongs to a stage of the performance cycle:

   - **Goal Setting**: the employee and manager agree the performance objectives. There are no ratings at this stage.
   - **Mid-Year Review**: they review progress against the objectives.
   - **End-of-Year Review**: they assess performance and record ratings. Where calibration applies, the final rating reflects the calibration outcome.

   The status tells you where the review has reached:

   | Status | What it means |
   |---|---|
   | **Not started** | The review has been generated, but the employee has not submitted it |
   | **Ready for review** | The employee has submitted; it is now with the manager |
   | **Completed** | The manager has submitted their feedback and the stage is closed |

   Status changes are driven by the standard workflow engine, so allow a moment after a submission before expecting the list to update.

3. Open a review to see the details

   Open a record to see the goals it carries and the responses against each one. Both sides are visible — the employee's comments and the manager's comments sit together, so you can see the full exchange without switching screens.

   ![An open review showing employee and manager comments against each goal](./images/track-performance-reviews-2.png)

   Manager comments are visible to HR here but are not all exposed to the employee in EmployeeXP.

4. Check the ratings

   Go to the **Ratings** tab to see every rating recorded against the review, along with its weight. Scroll down for the totals — the weightings should sum to 100.

   ![The Ratings tab showing ratings, weightings and the total and average scores](./images/track-performance-reviews-3.png)

   Two things are worth knowing when reading this tab:

   - **PIP and PDP goals carry no rating and no weight.** These are released ad hoc to support an employee's development, so they are deliberately excluded from the scoring.
   - **Total and average scores are calculated on submission.** They show as zero or blank until the manager submits the end-of-year review, so an empty score mid-cycle is expected rather than a fault.

5. Confirm goal setting has no manager rating

   At the goal-setting stage, the manager provides comments only — they do not give a rating. A goal-setting review with no manager ratings recorded is correct.
