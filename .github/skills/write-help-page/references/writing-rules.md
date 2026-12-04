# Writing rules for tmrw Help pages

The house style for all tmrw user guides, using the current GrowthXP (`gxp/`)
guides as the primary writing reference. Every page is a public Help article
**and** the answer Felix (the in-app assistant) gives, so the front matter
matters as much as the body.

## Products, folders and tier

| Folder | Product name to write | Tier |
|---|---|---|
| `sxp/` | StaffXP | Lean |
| `ess/` | EmployeeXP (never "ESS" or "Employee Self-Service" in prose) | Lean |
| `gxp/` | GrowthXP | Lean |
| `pxp/` | ParentXP | Lean |
| `lxp/` | LearnerXP | Lean |
| `finops/` | Finance & Operations (Dynamics 365) | Thorough |
| `hr/` | Human Resources (Dynamics 365) | Thorough |
| `scm/` | Procurement XP | Thorough |

- **HR splits by platform, not by who uses it.** Done in D365 → `hr/`. Done in
  the EmployeeXP portal → `ess/`, including manager screens and HR-only screens
  inside the portal. One feature often has pages in both; that's expected.
- **Lean** (XP apps label themselves): short steps, 1–2 screenshots per task, no
  markers on screenshots.
- **Thorough** (D365 is hard to find your way around): the full navigation path
  (**Module ▸ Area ▸ Page**), every field that matters, a screenshot per
  meaningful screen with the element marked.
- When a screen still shows an old name (the **ESS System** link), bold it
  exactly as shown: it's a label, not the product name.

## Folder layout

```
gxp/                                   app
  index.md                             app home (no id)
  02-My-learning/                      feature folder = sidebar section
    _category_.json                    { "label": "My learning", "position": 2 }
    01-view-your-courses.md            one task per page
    02-read-a-course-card.md
    images/
      gxp-read-a-course-card-1.png
  15-Troubleshooting/
    _category_.json
    index.md                           list of every problem (no id)
    01-For-everyone/
      _category_.json
      02-account-disabled.md           one problem per page
    02-For-managers-and-administrators/
  16-Glossary.md                       one page, ### per term (no id)
```

- `NN-` sets sidebar order only; it is stripped from the URL.
- Feature folders have no `index.md`. The app home links to their first page.
- Troubleshooting and Glossary are always the last two items.
- **Apps with one type of user** have no audience split: the home page has one
  `## Browse by topic` list, problem pages sit straight in `NN-Troubleshooting/`
  with no audience subfolders, and no page talks about roles.
- A big feature starts with a `01-how-<feature>-works.md` concept page.

## Page types

- **Task page**: someone does something. "Enrol in a course."
- **Concept page**: how a feature fits together, who does what, what you can and
  can't do. "How line manager access works." Same shape as a task page: numbered
  list, each item a thing to know ("Know who's in your team").
- **Troubleshooting problem**: one problem, one Cause, one Fix.
- **Troubleshooting index**, **Glossary**, **app home**: see the templates.

## Front matter

```yaml
---
id: enrol-in-a-course
summary:
  - "Open the course from **Courses** and click **Enrol**."
  - "It moves to **My courses** as **Self-enrolled**."
  - "You can withdraw until you start it."
keywords: [enrol, sign up for a course, join a course, add a course, self-enrol, growthxp]
video:
  youtube:
  bunny:
---
```

- **`id`**: flat kebab-case, verb-first, one task. Concept pages `how-…-works`.
  Troubleshooting `fix-…`. App home, Glossary and Troubleshooting `index.md`
  have no `id`.
  - **No app code in it** (`gxp-…`, `…-sxp`, `ess-…`): the build rejects it.
  - Unique within the app. The same id in two apps is fine.
  - **Never change an existing `id`.** It's the page's URL and Felix's key. To
    retitle, change the H1.
- **`summary`**: 3–4 short lines, the gist, exact labels in bold. Felix shows it
  first. Not the full steps. Troubleshooting: line 1 the cause, line 2 the fix.
- **`keywords`**: what people actually type: synonyms, how they'd ask it, error
  text, and the product name.
- **`video`**: leave blank unless there's a YouTube id.
- **`draft: true`** as the **first** line hides the page from the live site.

## Body

- **One H1, as the reader would say it.** "Enrol in a course", not "Course
  enrolment".
- **No `##` headings** on task, concept or problem pages. Only the app home,
  Troubleshooting index and Glossary use them.
- An optional one- or two-sentence intro, then a numbered list.
- **Each step: a short title line, then the detail indented 3 spaces below.**
- **Bold the exact on-screen label**: **Create notice +**, not "the create button".
- Plain, present tense, second person, contractions are fine ("you'll", "can't").
  British spelling (organisation, catalogue, enrol).
- **Colons and commas, not em dashes**, in prose and lists:
  `- **Overdue**, in red: mandatory learning that's past its due date.`
  The only em dashes are in `**Cause** —` and `**Fix** —` on problem pages.
- Say what the screen doesn't tell you: what a setting triggers, who gets
  notified, what happens next, who can and can't do it. That's the value.
- **Facts go inline, not in Note boxes.** Use `> **Note:**` only when not knowing
  it does damage the reader can't easily undo: data lost, an irreversible choice,
  a real person contacted, or a permission block. Most pages have none.
- Options inside a step: a short bullet list (`- **Label**: what it means.`). A
  small table is fine for "if this, then that".
- A short closing paragraph after the list (not indented) for scope: who sees
  this, what it depends on.
- Link sibling pages with relative `.md` paths: `[Enrol in a course](./06-enrol-in-a-course.md)`.

## Source accuracy and first-time users

- Accept transcripts, documents, walkthroughs and training notes as source
  material. Read all supplied material before planning; use GXP as the reference
  for **writing style**, not as evidence for another product's behaviour.
- **Never invent or infer operational details.** This includes navigation,
  button and field labels, permissions, roles, decision points, outcomes,
  timing, notifications, exceptions and workarounds. Use an exact label only
  when the source provides it. If a necessary detail is missing, unclear,
  contradictory or unverified, ask a specific question before drafting that
  process. Do not paper over a gap with a placeholder instruction or a
  "Claims to check" note.
- Pause only the process that needs clarification. Other processes can proceed
  when their instructions are independently complete and supported by the
  source. Don't publish or present an unresolved process as a finished guide.
- Write for someone completing the task for the first time: include the
  supported actions, choices, requirements, consequential effects and result
  they need to finish successfully. Explain unfamiliar terms and non-obvious
  effects; omit repetition, tangents, test-data names and detail that doesn't
  help the reader. Keep steps concise without skipping a required action.
- Flag substantive details omitted for focus or scope in the hand-back. Identify
  the detail and its source location, and suggest whether it belongs in a note,
  a separate guide or nowhere. Don't silently discard meaningful process
  information.
- Do not describe planned, in-testing or unbuilt functionality as available.
  If relevant, list it separately as something to verify, not as instructions.
- Don't invent screenshot timestamps. Use a timecode only when the source has
  one; otherwise say the timestamp isn't available or omit it.

## Screenshots

**Decide per step whether a screenshot earns its place.** Add one where a reader
could get stuck:

- the first time a new screen, form or dialog appears,
- a control that's hard to find (a small icon, one option among many),
- a screen whose layout matters for understanding (a card, a matrix, a summary),
- a result the reader should check they've reached.

Skip it for self-evident steps ("Click **Save**", "Click **Next**"). Lean apps:
usually 1–2 per task. D365: one per meaningful screen, element marked.

**Every screenshot goes directly under the step it shows**, indented 3 spaces
like the step body, with a capture note above it as a placeholder:

```markdown
2. Choose a channel

   Click a channel tab, such as **Compliance**, or **All courses**.

   {/* SCREENSHOT: Courses page as a learner. Crop to the channel tabs and the first row of cards. Recording ~04:12. */}
   ![The Courses page with channel tabs, the search box and course cards](./images/gxp-browse-the-course-catalogue-2.png)
```

- The `{/* SCREENSHOT: … */}` note doesn't show on the site. It tells whoever
  captures the image: which screen, as which type of user (if the app has more than one), what to crop to, what to mark
  (D365 only) and, when available, roughly where in the source recording it appears.
  Delete the note once the image is in.
- File name: `<app>-<task-file-name-without-number>-N.png`, N in page order, in
  the feature folder's `images/`. Path always `./images/…`, never `../`.
- Alt text describes the screen and what to look at, never a filename.
- Capture spec for whoever takes them: light theme, 2× resolution (about
  2,000–2,600 px wide for a full panel), cropped to the relevant panel, clean
  state, captured as the role the page is written for, on demo or mock data.

## What can be published

- Only describe behaviour supported by the source and confirmed as available.
  No "coming soon", "this is being built", promises or imagined behaviour. If a
  necessary detail cannot be confirmed, ask before drafting that process.
- A page written from a demo or recording isn't verified until someone checks it
  on a real build. Until then it's `draft: true`, with a note at the top of the
  body saying what to check:
  `{/* TO VERIFY BEFORE PUBLISHING: the Send email button was never clicked in the demo. */}`
  The build fails if a live page still has this note. This verification note is
  for build-checking behaviour the source already supports; it is not a
  substitute for asking about missing or ambiguous instructions before drafting.
- A page with screenshot placeholders whose images don't exist yet stays
  `draft: true`: a missing image shows as broken on the live site.
- Part of a live page that isn't ready (a home-page bullet or glossary term for a
  drafted page) is wrapped: `{/* Hidden until <what has to happen>. … */}`. A link
  from a live page to a draft page must be hidden like this.
- Comments are always `{/* … */}`. **Never `<!-- … -->`**: it breaks the build.
  No comment inside another, and none inside a table.
- Pages are read as MDX, so **`<`, `>`, `{` and `}` in ordinary text break the
  build** (`<5 days`, `{name}`). Write them out ("fewer than 5 days") or put them
  in backticks. Inside a `{/* … */}` comment they're fine.
