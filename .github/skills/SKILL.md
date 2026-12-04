---
name: write-help-page
description: Turn transcripts, documents, walkthroughs or training notes into tmrw user guides for StaffXP, EmployeeXP, GrowthXP, ParentXP, LearnerXP, Finance & Operations, HR or Procurement XP. Follow the current GrowthXP writing style, ask specific questions instead of inventing missing details, and flag material left out for clarity. Use when someone asks to write, draft, add or fix user-guide content. Works in VS Code with the help repo open and in the Claude app.
---

# Write user guides from source material

This skill turns **transcripts, documents, walkthroughs and training notes**
into user guides for the tmrw Help site (https://help.tmrw.education), using
the current **GrowthXP (GXP) guides as the style reference**. Apply that writing
style across all supported products; retain the site's product-specific page
types, metadata and folder conventions. Each page is a public Help article and
also the answer Felix, the in-app assistant, gives.

The GXP guides are the best reference for how the finished guide should read.
The older authoring and rationale documents are background only and must not
override current GXP conventions or the user's explicit requirements.

Read these before drafting:

- [references/writing-rules.md](./references/writing-rules.md): the house style,
  front matter, screenshots and what can be published.
- [templates/](./templates/): one starting file per page type. Copy its shape.

---

## Step 0: Confirm the source and audience

Before planning, confirm anything not already clear from the request:

1. **Where are you working?**
   - **VS Code** (Claude Code with the `help` repo open), or
   - **the Claude app** (claude.ai, desktop or mobile).
2. **The source material**, if they haven't given it yet, and **which app** it
   covers (StaffXP, EmployeeXP, GrowthXP, ParentXP, LearnerXP, Finance &
   Operations, HR or Procurement XP). Accept transcripts, documents, notes or
   a combination; don't require a transcript when another source explains the
   process.
3. **Who uses it?**
   - **One type of user**: everyone sees and does the same things, or
   - **Several types**: for example everyone, plus managers or administrators
     who see more. Ask them to name the types.

   If the transcript makes this obvious, suggest the answer, but still ask: one
   type of user changes the layout of several pages (see "One type of user"
   below).

Ask only for details that are actually missing. If the person hasn't provided
source material, ask them to share it. Wait for required answers before
proceeding. In **VS Code**, also follow the extra steps marked **VS Code only**.
In **the Claude app**, skip everything marked **VS Code only** and never mention
it: no repo, folders on disk, git, pushing, builds or GitHub. That person only
needs the guides.

### One type of user

When there's only one type of user, there are no audiences to split by. Don't
invent roles, and don't write "for managers" or "for administrators" anywhere.

| Page | Several types of user | One type of user |
|---|---|---|
| **App home** | `## For everyone` and `## For managers and administrators` | One `## Browse by topic` list |
| **Troubleshooting** | Audience folders (`01-For-everyone/`, `02-For-managers-and-administrators/`), one heading per audience in `index.md` | Problem pages straight in `NN-Troubleshooting/`, no subfolders; `index.md` has one plain list, or a `##` per feature if it runs past about ten |
| **How-it-works page** | A step on who does what, and what each type can and can't do | No roles step. Explain the stages or the rule only |
| **Task pages** | Say which type does it when it isn't everyone | No role wording at all |
| **Screenshots** | Capture as the type the page is for | Note "as any user" or leave the role out |

Templates show the several-types layout. For one type of user, drop the
audience parts as above.

---

## Step 1: Read all source material and check it

Read all the supplied material before planning. Transcripts can be messy:
speakers talk over each other, go back, and demo on test data. Documents may
describe policy rather than the actual screen flow. Pull out:

| Look for | It becomes |
|---|---|
| Each distinct thing a person needs to do | A **task page** |
| How the pieces fit: stages, a cycle, approvals, who does what, what a role can and can't see | A **"how it works" page** (`01-` of the feature) |
| Navigation paths, button and field names **exactly as said or shown** | Bold labels in the steps |
| Rules, limits, defaults, what a setting triggers, who gets notified | Inline facts in the steps |
| Errors, warnings, "if you see this, it's because…", workarounds | **Troubleshooting problem** pages |
| Product or process terms a newcomer wouldn't know | **Glossary** terms |
| Moments where a screen is shown, with the timestamp | The **screenshot plan** (Step 3) |
| Customer-specific examples, repetition and optional detail | A decision about what a first-time user needs; track material omitted in Step 5 |
| Unclear, missing, contradictory or unverified task details | A **specific clarification question**, before drafting that process |

### Source accuracy and clarification

- **Never make anything up or infer a missing step.** Do not guess a field or
  button label, navigation path, decision rule, system result, permission, role,
  timing, notification, exception or workaround. Do not turn a likely outcome
  into a stated fact.
- **Ask before drafting an affected process** whenever a detail needed to
  complete it is missing, unclear, contradictory or not confirmed. Ask specific
  questions that name the gap and the decision needed; avoid a vague request
  for "more detail". Examples: "What is the exact button label after you choose
  a person?" or "Which role can approve this request?"
- **Pause only the affected process.** Continue planning or drafting other
  processes that are independently complete and supported by the source. Do
  not write the unclear process, even as a partial guide, until the user
  clarifies it.
- If an on-screen label is visible, use it rather than a speaker's paraphrase.
  If the label cannot be read or the sources disagree about what happens, ask;
  don't resolve the conflict by guessing.
- **Test data isn't the product.** Leave out names of test users, schools and
  records from the demo. Use a neutral example only if the step needs one.
- Do not document planned, in-testing or unbuilt behaviour as if it exists. If
  it is relevant, omit it from the guide and list it as a source detail needing
  confirmation in Step 5. Do not use a "Claims to check" list to justify
  publishing unsupported instructions.
- Treat the source as evidence, not as permission to include every detail.
  Write for a first-time user: keep the information needed to complete the task,
  understand the result and avoid a consequential mistake. Remove repetition,
  tangents, demo narration and implementation detail that does not help the
  reader.
- Track substantive material left out because it is out of scope or would
  overwhelm a first-time user. In Step 5, name the omitted detail and where it
  came from, then suggest whether it may belong in a note, a separate guide or
  nowhere. Do not silently drop it.

---

## Step 2: Plan the pages and confirm

List the pages you'll write, as a short table: page title, type, and (in VS Code)
the file path. A source set may give:

- one **how-it-works** page, if the feature has stages or roles,
- several **task** pages, one per thing a person does,
- a few **troubleshooting problems**,
- a few **glossary terms**,
- one **bullet for the app home page**.

Use the app's folder for the platform the screen is in (see the table in
writing-rules.md). For HR, a D365 screen goes in `hr/` and an EmployeeXP portal
screen goes in `ess/`, even for HR-only screens.

Show the plan and wait for a yes before writing. If clarification is needed,
ask focused questions for affected processes; other fully supported processes
can continue through the plan and drafting workflow.

> **VS Code only.** List the app folder first so the plan has real paths.
> New task pages go at the end of their feature folder, or where they read best
> in the workflow. A new feature folder goes just before Troubleshooting and
> Glossary, and those two are renumbered (`15-` → `16-`); the number never
> appears in the URL, so that's safe. Grep the app for `^id: <id>$` to make sure
> each new id is unused.

---

## Step 3: Write the guides, with screenshot placeholders

Write each page from its template, following writing-rules.md. The rules people
miss most: one H1 and no `##`; short step title with the detail indented 3
spaces; exact labels in bold; colons, not em dashes; facts inline, not in Note
boxes; no app code in the `id`.

Use a direct, calm and helpful tone. Use plain present-tense language and
British spelling. Address the reader as "you". Assume they are new to the task,
not incapable: explain unfamiliar terms and non-obvious effects, but don't
narrate obvious clicks or repeat the same fact. Give each step a short,
descriptive action title and enough detail to complete that action. Keep one
main action or decision in each step. Put the exact on-screen labels in bold.
Use notes sparingly and only for the consequential cases in writing-rules.md.

**Screenshots: recommend and place them as you write.** For each step, decide
whether a screenshot helps (writing-rules.md, "Screenshots": new screen,
hard-to-find control, a layout that matters, a result to check against). Where
one does, put a placeholder directly under that step:

```markdown
   {/* SCREENSHOT: <screen> as <role>. Crop to <panel>. Mark <element> (D365 only). Recording ~mm:ss, if available. */}
   ![<what the screen shows and what to look at>](./images/<app>-<task-file-name>-1.png)
```

Use a source timestamp, if available, for when that screen is on show, so
whoever captures it can find it. Never invent one. Pages with placeholders
start with `draft: true`, since a missing image shows as broken on the live site.

**Troubleshooting** is always one page per problem. With several types of user,
the pages go in audience folders (`01-For-everyone/`,
`02-For-managers-and-administrators/`, one for a large admin area); with one
type, straight in `NN-Troubleshooting/`. **Glossary** terms are `### Term` headings under their letter, no tables.

> **VS Code only.** Write the files straight into the repo. If the app still has
> a single `NN-Troubleshooting.md` page (StaffXP, EmployeeXP, HR, F&O and
> Procurement XP did at the time of writing), ask before adding to it:
> **convert it to the folder format now** (recommended, it's where every app is
> going), or **add the new problems to the old page for now**, as
> `### Problem` headings with the same **Cause** — / **Fix** — lines. To
> convert: make `NN-Troubleshooting/` with `index.md` (and audience folders if the app has several types of user), give
> every existing problem its own page (`id: fix-…`, summary, keywords), delete
> the old file, and update the links to it (`./NN-Troubleshooting.md` →
> `./NN-Troubleshooting/index.md`; grep for `Troubleshooting.md#` too). The
> section URL stays the same; links to individual problems change.

---

## Step 4: Additions to existing pages

New pages need a way in. Prepare:

- **App home** (`index.md`): a bullet for a new feature, under **For everyone**
  or **For managers and administrators**, or under **Browse by topic** if the app
  has one type of user:
  `- **[Leave](./10-Leave/01-how-leave-works.md)**: requesting leave, your balance and approvals.`
- **Troubleshooting index**: a link for each new problem, under its audience
  heading (or in the one list, for one type of user), using the problem's H1 as the link text.
- **Glossary**: each new term, alphabetically under its letter.

> **VS Code only.** Make these edits in the files directly. If a new page is
> `draft: true`, wrap its bullet or link in `{/* Hidden until <page> is
> published. … */}`; a live page must not link to a draft one.

---

## Step 5: Hand back

**In the Claude app**, give:

1. **The pages.** Each page as its own downloadable `.md` file if you can create
   files, otherwise one code block per page with its file name above it. Say
   where each belongs (for example `gxp/02-My-learning/06-enrol-in-a-course.md`),
   using `NN-` where you don't know the number.
2. **Additions to existing pages**: the home-page bullet, troubleshooting index
   links and glossary terms from Step 4, ready to paste.
3. **Screenshot list**: a table of file name, page, step, what to capture, and
   recording timestamp. Mention once that pages stay `draft: true` until their
   screenshots are in.
4. **Questions and source gaps**: list each clarification still needed and the
   process it blocks. Do not include an affected, unresolved process as a
   finished guide.
5. **Material left out**: list substantive source details omitted to keep the
   guides focused, with their source location and a suggestion: note, separate
   guide or nowhere.
6. **Unverified or unavailable behaviour**: if the source mentions planned,
   demo-only or unconfirmed behaviour, list it separately as something to
   verify; do not describe it as current product behaviour.

If there are no open questions, omitted details or unverified behaviours, say so
briefly. Nothing else.

**In VS Code**, give the same items as a summary (files as paths, not
pasted content), then:

> **VS Code only.**
> - Check what you wrote: every task, concept and problem page has an `id`, none
>   contain an app code, no duplicates in the app (`grep -rh "^id:" <app>/ | sort | uniq -d`);
>   no `##` on task pages; no `<!--` anywhere; every relative link points to a
>   file that exists and isn't a draft (unless the link is inside `Hidden until`);
>   every image path is `./images/…`.
> - **Don't commit or push unless asked.** The repo works straight on `main`, no
>   branches or pull requests, and a push publishes the live site within minutes.
>   Show the changes and wait for a yes. After pushing, check the build went green
>   (`gh run list`, or the repo's **Actions** tab).
> - When a drafted feature is published later, grep the app for `Hidden until`
>   and unhide its bullets and glossary terms too.
