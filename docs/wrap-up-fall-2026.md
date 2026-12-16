# Where the course stands: fall 2026, at archive

Written 2026-12-16. INFO 4617, Web Data Science, ran from August 20 to December 4, 2026, with the Final Project due December 7. The term is over, and this repository is being archived: it becomes read-only, and its issues and pull requests can still be read but not changed.

This page says what the repository holds, what state each week is in, what happened, and how to start again. **What is still to do is in [`next-offering.md`](next-offering.md).** The course's facts (grade weights, due dates, commands) are in [`course-facts.md`](course-facts.md) and are not repeated here.

## What the repository holds

| Folder | What it is | Made from | Start with |
|---|---|---|---|
| `slides/` | One LaTeX deck per teaching week, `week-01` to `week-14`, each with its built PDF | Written by hand and by coding agents. The instructor also edits in Overleaf, which pushes to `main`. | `slides/common/AUTHORING.md` |
| `labs/` | One live-coding lab per week: a key, a students' copy, a PDF of the key, and saved data | **The key is the source.** `labs/tools/run_key.py` runs it against the live sites; `make_student_copy.py` makes the students' copy from it; `make_key_pdf.py` makes the PDF. | `labs/AUTHORING.md` |
| `handouts/` | Reference pages for students: setup, RSS feeds, the revision framework, pull-request walkthroughs | Markdown, LaTeX and one Quarto file | `handouts/README.md` |
| `syllabus/` | The syllabus, in LaTeX, with its PDF | The instructor, in Overleaf | — |
| `canvas/` | Scripts that make the Canvas course match a written spec, and the grading notebook | `course_spec.py` is the source | `canvas/README.md` |
| `docs/` | How the work was done: rules, decisions, after-action reports, plans, reviews | — | [`README.md`](README.md) in this folder |
| `.github/workflows/` | CI that builds the decks and handouts, and week 14's forecast collector (its schedule is off) | — | The comments in each file |

Three things live elsewhere:

- **The textbook** is a separate repository, `cuinfoscience/Web-Data-Science-Book`. Each week teaches one chapter. The decks copy the chapter's code and figures, and the labs are built on the chapter's own example. Students submit the chapter's Recommended Exercises, not the lab.
- **Canvas** holds the assignments, rubrics and grades.
- **Students' work** is not in this repository and must never be: see `AGENTS.md`, "Students' work".

How a week's pieces relate:

```
textbook chapter NN ──► slides/week-NN (copies its code and figures)
        │
        └────────────► labs/week-NN/lab-NN-key.ipynb   (the source)
                              ├─► lab-NN.ipynb          (students' copy: code cells emptied)
                              ├─► lab-NN-key.pdf
                              └─► data/                 (checkpoints: saved answers that a
                                                         student loads when a site refuses)
```

## The fourteen weeks

Every lab was rebuilt for the next offering in November 2026, to rules written that month for students with little Python. Each was then audited (run live and checked against the provider's documentation), reviewed (worked through as five kinds of student would), and fixed.

- A number under "Rebuilt" or "Later fixes" is a pull request of this repository, at `https://github.com/cuinfoscience/INFO4617-Fall2026/pull/N`. A number under "Audit" is an issue, at `.../issues/N`.
- "Cells not run" counts the key's cells tagged `not-run-live`: cells the course's cloud machine could not run. They were counted from each key's JSON on 2026-12-16. The reasons are in [`next-offering.md`](next-offering.md), group F.

| Week | Chapter and topic | Lab form | Rebuilt | Audit | Review | Later fixes | Cells not run | What is owed |
|---|---|---|---|---|---|---|---|---|
| 1 | Introduction to web data science | One day (Friday; the rest after class) | 217 | 238 | [`week-01`](reviews/week-01.md) | 242, 247 | 0 | Two cells to rerun; decisions about the one-day Friday |
| 2 | Ethics, law, responsible collection | Two parts (Wednesday, Friday) | 214 | 236 | [`week-02`](reviews/week-02.md) | 241, 242, 243 | 0 | Decisions about time; nothing to run |
| 3 | The post-API age | Two parts (Wednesday, Friday) | 212 | 237 | [`week-03`](reviews/week-03.md) | 242, 244 | 8 | A laptop run. By decision, it sends Reddit nothing |
| 4 | Data formats: XML and JSON | Three parts | 208 | 178 | [`week-04`](reviews/week-04.md) | 242 | 3 | A plan for Labor Day; the saved House roster is dated |
| 5 | Web architecture and protocols | Three parts | 211 | 179 | [`week-05`](reviews/week-05.md) | 241, 242 | 2 | A laptop run; one placeholder image |
| 6 | Parsing static web pages | Three parts | 206 | 180 | [`week-06`](reviews/week-06.md) | 241, 242 | 0 | Check one site's terms before class |
| 7 | Archived web pages, the Wayback Machine | Three parts | 207 | 176 | [`week-07`](reviews/week-07.md) (read more than run) | — | 34 | **The most.** No checkpoints, no outputs for most of the lab, and its review's findings are not fixed |
| 8 | Dynamic web pages with Selenium | Three parts | 203 | 174 | [`week-08`](reviews/week-08.md) | 242 | 3 | A run with a browser window; old Friday frames |
| 9 | Extracting data from PDFs | Three parts | 204 | 175 | [`week-09`](reviews/week-09.md) | 242 | 0 | A check under a newer Tesseract |
| 10 | Wikipedia's APIs | Three parts | 173, 205 | 169 | [`week-10`](reviews/week-10.md) | 242 | 3 | One full rerun, for numbers from one day |
| 11 | Government data APIs | Three parts | 171, 201 | 167 | [`week-11`](reviews/week-11.md) | 242 | 0 | Little: one deck sentence to decide |
| 12 | Social and media platform APIs | Three parts | 172, 199 | 168 | [`week-12`](reviews/week-12.md) | 231 | 23 | Part 3 has never run for the key: it needs a YouTube key |
| 13 | AI APIs as data tools | Three parts | 162, 195, 202 | 165 | [`week-13`](reviews/week-13.md) | 232, 241, 242 | 10 | A Datalab key; the deck keeps fall 2026's shifted days |
| 14 | Automating data collection | Two parts (Wednesday, Friday) | 186, 187, 213 | 235 | [`week-14`](reviews/week-14.md) | 230, 242, 245, 246, 248 | 0 | Two screenshots; the GitHub steps never clicked through; the collector is off |

Week 14's row describes it after pull request 248, which was open on the day this was written. That pull request makes the forecast series final (its last run was December 7, 2026) and reruns the whole key.

How the weeks were taught in fall 2026 differs from how the labs now read:

| Weeks | As taught in fall 2026 | As the lab now stands |
|---|---|---|
| 1–9 | Monday lecture, Wednesday notebook lab from the chapter's own notebook, Friday textbook-revision workshop. No live-coding lab. | A live-coding lab for each week, **never taught in this form** |
| 10 | Monday lecture; the first live-coding lab, over Wednesday and Friday | Rebuilt in three parts |
| 11–13 | One lab in three parts, a day each; Friday's last 15 minutes on the project-portfolio checkpoint | Rebuilt to the smaller-cell rules after being taught |
| 14 | Wednesday and Friday (Monday ran week 13's last part); no graded lab | Two parts |

## What happened this term

| When | What |
|---|---|
| July–August | The repository, syllabus, decks and Canvas tooling were built. Class began Thursday, August 20; week 1 met on Friday only. |
| Weeks 2–9, to mid-October | Lectures, Wednesday notebook labs, and Friday workshops in which students proposed and reviewed revisions to the textbook. Week 4 lost its Monday to Labor Day. |
| September 21 | First after-action report, on the slide-authoring rules ([`aar/2026-09-21-week-06-slides.md`](aar/2026-09-21-week-06-slides.md)). |
| September 24 | Screenshot tooling and its documents moved to the textbook repository. A Friday code-review standup of students' textbook pull requests was planned; the first ran October 2, and a backlog sprint followed on October 9. |
| October 16 | Second report ([`aar/2026-10-16-weeks-06-09.md`](aar/2026-10-16-weeks-06-09.md)): facts drifting between files. It produced `AGENTS.md` and [`course-facts.md`](course-facts.md). |
| October 19–23 | **The move to live coding.** Students asked to code with the instructor. Week 10 piloted it; labs for eleven weeks were written in four days, then restyled after week 10 was taught ([`aar/2026-10-21-live-coding-labs.md`](aar/2026-10-21-live-coding-labs.md)). Notebook Labs (30%) became the chapter's Recommended Exercises. |
| October 23 | Weeks 2–9 graded; Canvas set up for weeks 11–14; [`grading.md`](grading.md) written. The Final Project's proposal was due October 25. |
| October 26–30 | Week 11: the first week of three lab parts, one a day. It was rebuilt during the week to match the pace the class reached ([`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md)). |
| November 2 | Decided: in weeks 11–13, Friday's last 15 minutes go to a project-portfolio checkpoint, which replaced textbook revisions. |
| November 9–16 | Week 13 (AI APIs). Wednesday, November 11 was cancelled, so its parts shifted by a class. Week 14's graded lab and checkpoint were dropped on November 13. |
| November 10 | After audits of weeks 10–13, the lab rules were rewritten for students with little Python: typed cells of one to four lines, one case by hand before a given loop, saved checkpoints. |
| November 13 | The course's own forecast collector began running on GitHub Actions, as week 14's example. |
| November 16–18 | **The rebuild.** A plan ([`plans/2026-11-16-incremental-style-revisions.md`](plans/2026-11-16-incremental-style-revisions.md)), then every lab rebuilt to the new rules, a student-persona review of 13 weeks, four more lab rules, and a fix pass for each week. Week 14 was taught November 18 and 20. |
| November 23–December 4 | Fall Break, then the Final Project presentations. |
| December 2–3 | The last sprint: the review of week 7; a check of every review finding against `main` (issue 239); fixes for what needed no decision; live audits of weeks 1, 2, 3 and 14 and their fixes; and three decisions by the instructor (week 3 sends Reddit nothing; week 6 keeps its sites and reads one's terms; the collector stops). |
| December 7 | The Final Project was due. The collector's schedule was turned off; its last run was that morning. |
| December 16 | Week 14's key rerun on the final series; this wrap-up. |

By the numbers, counted with GitHub's API on 2026-12-16: 230 pull requests, 221 of them merged, and 17 issues. The busiest month was October (81 merged), then November (64).

## Decisions, and where they are recorded

| Kind of decision | Where |
|---|---|
| Anything written in more than one file: grade weights, due dates, the `webdata` command, API key names, each week's lab form, the three decisions of December 2 | [`course-facts.md`](course-facts.md). Each row lists every file that holds the fact. |
| How work is graded, late work, comment wording, and the term's grading decisions | [`grading.md`](grading.md) |
| How coding agents work here: branches, merging, students' work, privacy | `AGENTS.md`, at the repository's root |
| How a lab is written | `labs/AUTHORING.md` |
| How a deck is written | `slides/common/AUTHORING.md` |
| Why a rule exists | The four after-action reports in [`aar/`](aar/). Each ends with a tracking table. |
| What a pull request left alone, and why | Its description. Most have a "left alone on purpose" section. |

## What is deliberately unfinished

All of it is itemized in [`next-offering.md`](next-offering.md): 144 items in ten groups. In short:

- **Laptop runs.** 86 cells in 8 keys are tagged `not-run-live`, because the course's cloud machine was refused by a site or had no key. Week 7 has 34 of them and no checkpoints.
- **Decisions.** 39 items wait for the instructor, from "a new repository or this one?" down to single frames.
- **Dates.** Every date is fall 2026's. Nothing was moved to a future calendar, because there isn't one yet.
- **The textbook.** Notes for most chapters were written into pull-request descriptions and not filed there.
- **Tooling.** A checker for `labs/`, proposed by two after-action reports, was never built. Nothing in CI covers `labs/` or `canvas/`.
- **Weeks 1–9 as labs.** They were written, audited and reviewed, not taught.

Two issues were open when this was written, and `next-offering.md` takes their place: issue 197 (laptop runs) and issue 239 (review findings not fixed). One issue opened by a student was also open; it is the instructor's to answer.

## How to start the next offering

1. **Read, in this order:** `AGENTS.md`; this page; [`next-offering.md`](next-offering.md); [`course-facts.md`](course-facts.md).
2. **Decide the frame** (group E, "Course-wide"): a new repository or this one unarchived; which weeks are live-coding labs; what is graded each week.
3. **Set the calendar** (group A): `canvas/course_spec.py`, the syllabus, then each deck's dates. Check where Labor Day and the term's first day fall, because weeks 1 and 4 were shaped by fall 2026's.
4. **Build Canvas** from the spec, as dry runs first (group B). Tell students which API keys they will need, and when (group C).
5. **Do the laptop runs** (group F), starting with week 7. Each ends by rewriting the key note and remaking the students' copy and the PDF.
6. **Work through a week's decisions and small fixes** (groups E and G) a week or two before it is taught, then run the week's checks (group D).
7. **File the textbook's notes** in the textbook repository (group H), and read its own hand-off note.
8. **Write a new hand-off note** when work begins, and an after-action report after the first sprint. [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md) is fall 2026's and is kept as a record.
