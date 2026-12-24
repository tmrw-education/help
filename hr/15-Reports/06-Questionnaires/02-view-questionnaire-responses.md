---
draft: true
id: view-questionnaire-responses
summary:
  - "Go to **Questionnaire ▸ View and analyze results ▸ Questionnaire response inquiry** and choose a **Questionnaire**."
  - "One row per employee, one column per question (up to 20), and an **All responses** column with every question and answer."
  - "Completed sessions show submitted answers. Scheduled sessions show saved draft answers."
keywords: [questionnaire response inquiry, questionnaire answers, survey responses, survey results, export questionnaire answers, all responses, draft answers, questionnaire to excel, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View questionnaire responses

{/* TO VERIFY BEFORE PUBLISHING: the guide says the All responses column, and answers that carry a comment, can show placeholder codes starting with @TMRWH instead of the text, because some text entries were missing, and that this needed a fix before go-live. Confirm it's fixed before publishing this page. */}

The **Questionnaire response inquiry** shows the answers to one questionnaire, with one row per employee and one column per question, ready to export to Excel.

1. Open the inquiry

   Go to **Questionnaire ▸ View and analyze results ▸ Questionnaire response inquiry**.

   {/* SCREENSHOT: Questionnaire ▸ View and analyze results menu. Crop to the menu. Mark Questionnaire response inquiry. Source: GEMS HR Custom Reports guide, section 6.2. */}
   ![The View and analyze results menu with Questionnaire response inquiry highlighted](./images/hr-view-questionnaire-responses-1.png)

2. Choose the questionnaire

   Choose a questionnaire in **Questionnaire**. This is required: the list stays empty until you choose one, because responses are read one questionnaire at a time to keep the inquiry fast.

   {/* SCREENSHOT: The Questionnaire response inquiry before a questionnaire is chosen. Crop to the filter and the empty grid. Mark Questionnaire. Source: GEMS HR Custom Reports guide, section 6.2. */}
   ![The Questionnaire response inquiry with the Questionnaire filter and an empty list](./images/hr-view-questionnaire-responses-2.png)

3. Read the answers

   Each row starts with the same employee columns as the [Questionnaire inquiry](./01-see-who-has-completed-a-questionnaire.md). Then:

   - one answer column per question, up to 20, with the question text as the column heading,
   - **All responses**, holding every question and answer in question order.

   Unused answer columns are hidden.

   {/* SCREENSHOT: Questionnaire response inquiry results, using demo data. Crop to the employee name and the first few answer columns. Mark a question heading. Source: GEMS HR Custom Reports guide, section 6.2. */}
   ![Questionnaire response inquiry with one answer column per question](./images/hr-view-questionnaire-responses-3.png)

   {/* SCREENSHOT: The All responses column, using demo data. Crop to the column with one cell expanded. Mark All responses. Source: GEMS HR Custom Reports guide, section 6.2. */}
   ![The All responses column with every question and answer in order](./images/hr-view-questionnaire-responses-4.png)

4. Know which answers are shown

   - Rows are completed sessions, plus scheduled sessions where the employee has saved answers but not submitted them. Scheduled sessions with no saved answers are left out.
   - Completed sessions show the submitted answers. Scheduled sessions show the saved draft answers.
   - Questions are numbered by their order in the questionnaire. Several answers to one question (multiple choice) are separated by commas, and a comment entered with an answer is shown with it.
   - A questionnaire with more than 20 questions shows the first 20 in their own columns. **All responses** always holds every question.
   - Answers to a question that has since been removed from the questionnaire aren't shown.

5. Export it

   Click **Open in Microsoft Office** to take the answers into Excel.
