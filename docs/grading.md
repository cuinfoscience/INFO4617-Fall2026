# Grading rules, as applied in Canvas

The rules the instructor set while grading weeks 2–9 on 2026-10-23, the
rubrics set up then for the rest of the semester, and the decisions made in the
weekly grading sweeps through 2026-12-02, so later work is graded the same
way. `course-facts.md` lists where each rule is also
written; when a rule changes, change it here and there in the same pull
request. Canvas comments are one sentence each; where a submission needs more
than one, they're joined into one comment.

Nothing is posted to Canvas until the instructor has seen the scores and the
comments and approved them. After posting, read every grade and comment back
from Canvas to confirm it was saved.

`canvas/grading.ipynb` scores only the plain case of each rule below: a
submission that meets the assignment as written. It prints every other case
for the instructor to decide, such as late work, a missing step, a second
GitHub account, or a note from a personal email. Those rows are left out of
the table it posts, and the instructor enters them in Canvas by hand. It
posts scores (through the rubric where there is one) with no comments, and
applies no penalty or exception itself. When a rule here changes, check the
section's definition of the plain case and its cells that print exceptions.

## Attendance (1 point per class held)

Attendance is the daily note, a Google Form students fill in at the end of
each class. It asks for the date (`Today is`) and a number announced in class.
The notebook reads the form's CSV; the CSV stays out of the repository. This is
how weeks 1–14 were graded in Canvas:

- **One point per class held.** A class is held when it is a scheduled meeting
  day and its number was given. A cancelled class drops out of the week's
  points: week 13 had two classes, because Wednesday Nov 11's was cancelled.
  Before a week is graded, its assignment's points are set to the classes
  held; weeks 11–14 were created at 1 point and raised to 3, 3, 2, and 3.
- **The number is the presence check.** Each day's number is the answer most
  of that day's responses give. A response with another number earns nothing,
  except that a number off by an obvious typo, such as a dropped digit, counts
  (the instructor's decision, 2026-11-07).
- **The day the form was sent decides the class.** A wrong `Today is`, such as
  the wrong year, doesn't matter when the form was sent that day.
- **Late notes earn nothing.** A late note is sent on a later day but gives an
  earlier class's date and number.
- **One response per student per class counts.**
- **A response from an address other than `identikey@colorado.edu` counts once
  the instructor matches it to a student.** Students used personal and school
  addresses for about one response in eight in weeks 1–10. The notebook prints
  these responses and doesn't match them. The instructor confirmed six such
  matches this semester; they are student data, so they stay out of the
  repository.
- **Excused absences and accommodations are entered by hand.** An excused week
  is posted at full credit, and the instructor raised some earlier weeks by hand
  in Canvas. Those grades stand: a later check against the daily note lists
  only new differences.
- **Every earlier week is checked again.** Each grading pass compares every
  posted week with the current daily note and lists any note added late,
  edited, or removed, for the instructor to decide.

## Textbook Revisions, weeks 2–9 (1 point a week)

Week 10 has no revision (or lab) assignment. Weeks 11–14 are portfolio
checkpoints, below.

Credit or no credit. A submission earns 1 when its URL points at an issue, a
pull request, or a comment that the student made on GitHub. Any class
repository counts: the book, this repo, or the Missing Manual. So do a commit, a
compare page, or a pull request inside the student's own fork.

- A link to someone else's issue, where the student's work is a comment on it,
  earns 1, with this comment: "Full credit this week, but next time please
  submit the link to your own comment (click its timestamp to copy a URL ending
  in #issuecomment-…) rather than the link to the whole issue."
- The same work submitted for two weeks earns credit once, in the week it was
  made; the other week earns 0.
- No submission earns 0.

Match GitHub accounts to Canvas students by the author of the linked item (or
of the linked comment or review), and list any mismatch for the instructor
before scoring.

## Notebook Labs (10 points)

Students submit the chapter's companion notebook as HTML. Only its
Recommended Exercises section is graded; the Additional Exercises are
optional.

From week 11 the labs are graded with the "Notebook Lab (10 points)" rubric
attached in Canvas (`LAB_RUBRIC` in `canvas/course_spec.py`): five criteria,
each Met 2, Partly met 1, or Not met 0.

| Criterion | Met (2) | Partly met (1) | Not met (0) |
|---|---|---|---|
| Valid notebook HTML | An HTML file of the notebook, in any layout | | Missing or unreadable |
| Every required step attempted | Every code step has the student's own code; steps announced as optional count as done | At least half the steps | Fewer than half, or the blank scaffold |
| Run, with output visible | The student's code cells are run and their output shows; errors left visible still count | Some cells with the student's code are unrun | None was run |
| Interpretation in their own words | About the requested length and about their own results, in the prompt cell, comments, a Markdown cell, or a `print()` | Thin (one to three sentences) or generic | Missing, or the placeholder left as is |
| Each step does its task | Each attempted step does what it asks, with the student's own choices | Some steps substitute something else, such as the chapter's own example | Unrelated to the steps |

A blank scaffold and late work are applied by overriding the rubric's total, as
below.

Weeks 4–9 were graded before the rubric existed, with the same five elements
but one difference: unrun code got full credit and a reminder comment. Weeks 2
and 3 kept the instructor's own scores. None of weeks 2–9 has a rubric in
Canvas.

- **Optional steps**, done or not: week 5 Step 2; week 7 Steps 4 and 5. The
  instructor told students to skip them.
- **A blank scaffold** (no student code, no interpretation) earns 0, with: "This
  upload was the blank exercise scaffold, so please save your notebook after
  completing the exercises, export it to HTML, and upload that completed file."
- **Late work:** 24 hours' grace, then 1 point for every started day since the
  deadline, at most 5. Comment: "This lab was submitted N days late, past the
  24-hour grace period, so N points were deducted." Add "(the late penalty is
  capped at 5 points)" past five days. Week 13's lab is due Wednesday, Nov 18,
  at 11:59 p.m., not Nov 15 (the instructor moved it after Wednesday Nov 11's
  class was cancelled: to Nov 22 on 2026-11-12, then to Nov 18 on 2026-11-13),
  so count its lateness from Nov 18. Week 14 has no graded lab.
- **No submission** earns 0, with no comment.

One-sentence comments, added where they apply:

- Code not run: "Please run every cell before exporting so that both your code
  and its output appear in the HTML you submit."
- A traceback in the student's own cells: "When you hit a traceback, check that
  the libraries you need are imported and that the cells defining your
  variables have been run first, in order."
- An interpretation citing results the notebook doesn't show: "Your
  interpretation reports results that don't appear in your notebook's output,
  so please run every cell before exporting so the evidence for your claims is
  visible." This replaces the "not run" comment.
- Week 9, the chapter's own PDFs instead of new ones: full credit, with "Full
  credit this week, but remember that Step 1 asks you to find three new PDFs
  from a government source rather than reusing the chapter's own files."

### Decisions from week 11 on

- **The rubric, biased toward full credit** (the instructor's rule,
  2026-11-07): each criterion earns 2 unless there is unambiguous evidence it
  was missed entirely, and then 0; partial work earns 2. This replaced the
  practice of 2026-11-02, full credit with a comment for any incomplete lab.
  Weeks 11–13 were graded this way, and so were the late and held labs of
  weeks 5–9 graded after the rubric existed.
- **The wrong notebook, or blank Recommended Exercises**, earns 0 with a
  comment asking for the textbook's exercises:
  - "Please resubmit the chapter N textbook exercises, the Recommended
    Exercises at the end of the companion notebook ch-NN-name.ipynb exported
    to HTML, rather than the in-class lab notebook."
  - "The Recommended Exercises in this upload are still blank, so please
    complete them in ch-NN-name.ipynb, export the notebook to HTML, and
    resubmit it here."
  A notebook that has the exercises' work inside the in-class notebook was
  graded on that work (2026-11-07). A resubmission is graded against the rubric
  when it arrives.
- **An interpretation that is an unfilled template or code-generated prose**
  (bracketed blanks left in, a note telling the reader to rewrite it, or text
  built by code that never ran) earns 0 for the interpretation criterion, and
  a lab whose code was mostly never run earns 0 for running it too: 6 of 10
  (the instructor's decision, 2026-12-02). These are held for the instructor
  first, as below.
- **A setup failure the student couldn't fix**, such as a browser driver that
  never started, earns full credit when the student ran what they could and
  explained the rest (2026-12-02).
- **Late labs.** A lab uploaded within 24 hours after the deadline counts as on
  time, even when a 0 for no submission was already posted; regrade it. Labs
  uploaded a few days late, after a 0 was posted, were credited in full without
  the penalty (the instructor's decision, 2026-12-02); labs four to eight weeks
  late got the capped 5-point penalty and its comment.

Hold a submission for the instructor, ungraded, when it looks produced by an
AI agent (notes addressed to a reader, results quoted that no output shows,
template blanks left in) or when a setup failure stopped the work. The
instructor then decides it, under the rules above.

## Portfolio checkpoints, weeks 11–13 (2 points a week)

In weeks 11–13 the Textbook Revisions assignments build each student's Final
Project as a public portfolio: one repository on the student's own GitHub
account, updated weekly, graded on what is pushed by the deadline. Each has a
rubric in Canvas (`PORTFOLIO_RUBRICS` in `canvas/course_spec.py`) with two
criteria, each Met 1 or Not met 0:

| Week, due | Criterion 1 | Criterion 2 |
|---|---|---|
| 11, Sun Nov 1: set up the repo | A public repo with a README | A proposal document: `proposal.md`, or the proposal as a PDF |
| 12, Sun Nov 8: collect and clean | Collection code that runs politely and saves raw data, and a cleaning step that produces a tidy dataset | A data sample with a dictionary, and the README's Data section (source, date, count, what was kept out and why) |
| 13, Sun Nov 15: analyze | A notebook that runs top to bottom with output, with results that answer part of the question | A figure with title, axes, and caption, and the README's Methods and preliminary Findings |

Week 14's checkpoint (draft the write-up, Nov 29) was deleted from Canvas with
week 14's lab on 2026-11-13, so there is nothing to grade for week 14.

Week 11 was graded on the README and the proposal alone, as the instructor
decided on 2026-11-02; the Canvas rubric's longer wording (title, name, summary,
placeholder sections, and placeholders for the notebook, report, and `data/`)
was left as it was.

Weeks 12 and 13 were graded by reading each repository against the rubric with
the same bias as the labs: 1 per criterion unless it is unambiguously missing.
The notebook's automatic checks, which look for particular files, folders, and
headings, are a first pass; a README that writes its sections as `Data:` lines,
or keeps data outside `data/`, still meets the criterion.

- **Graded as pushed by the deadline.** A link submitted after the deadline is
  listed for the instructor, and the repository is graded as it stood at the
  deadline. A link a few seconds late was not treated as late.
- **Late pushes** are listed for the instructor. A push 9.5 hours late was
  counted (2026-12-02); a repository created a week after week 11's deadline
  earned 1, for its README, with no proposal.
- **One repository submitted by two students**, project partners, earns each
  of them the repository's score.
- **A link to something other than the student's project**, such as a textbook
  pull request, earns 0 until the student submits the project's link.

Repos hold code and a small sample of the data; the full raw data stays out
where terms of service, size, or personal information make sharing unwise, and
the README says so. There is no starter template.

## Commendations

Particularly strong work gets a short comment naming what was strong, at most
two or three per student across the semester. Commend only work whose code and
output are in the submission.

## Final Project: proposal (30 points)

Graded with the "Final Project Proposal (30 points)" rubric attached to the
Canvas assignment, which is `PROPOSAL_RUBRIC` in `canvas/course_spec.py`: one criterion per bullet of the
assignment page, each Full 3, Mostly 2, Attempted 1, or Missing 0, with no
half points. Parts 1–3 are worth 9, 9, and 12.

## Final Project: presentation (60 points) and repository and write-up (150 points)

Both are graded with rubrics attached in Canvas (`PRESENTATION_RUBRIC` and
`WRITEUP_RUBRIC`). Each criterion is Full, Mostly, Attempted, or Missing, at
about 100, 67, 33, and 0 percent of its points, in whole points.

| Presentation (about five minutes plus questions) | Points |
|---|---|
| Question and who cares | 10 |
| Data and method | 10 |
| Findings that carry an argument (one or two visualizations) | 15 |
| Surprises and limitations | 10 |
| Delivery | 10 |
| Questions | 5 |

| Repository and write-up | Points |
|---|---|
| Required files: `README.md`, `proposal.md`, at least one `.ipynb`, and `report.md` or `report.pdf` | 10 |
| Reproducibility | 20 |
| Collection and cleaning | 20 |
| Analysis | 25 |
| The written report (about 2,000–3,000 words) | 30 |
| Claims match the evidence | 20 |
| Ethics | 15 |
| Portfolio practice (layout, commits through weeks 11–14, AI disclosure) | 10 |

The proposal, presentation, and write-up are 30, 60, and 150 points, the
ratio 5 : 10 : 25 that the syllabus's weights need.
