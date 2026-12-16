# Project documentation

Process artifacts for this repo that aren't course content: after-action
reports, and the plans that come out of them.

**Screenshots and the textbook's tools live in the textbook repo.** On
2026-09-24 the screenshot AAR, the screenshot-toolkit plan, and the chapters
1–5 back-fill plan moved to the textbook repository's
[`docs/`](https://github.com/cuinfoscience/Web-Data-Science-Book/tree/main/docs),
beside the toolkit's code (`tools/shots/`). That folder also holds:
- the AAR on the toolkit sprint for chapters 5, 7, and 8;
- the decision log, `decisions.md`, which records how pull requests merge;
- the hand-off note, `handoff.md`, which says where the screenshot work stands.

Start there for anything about screenshots, including the slide copies of
book figures.

- `aar/` — after-action reports, one file per review, named
  `YYYY-MM-DD-<scope>.md`. Each report compares what the written rules (such as
  `slides/common/AUTHORING.md`) and the shipped work say should happen against
  what actually happened. It root-causes any gap and turns findings into
  concrete revisions with a tracking table. When a finding gets
  resolved, update that report's tracking table and add a dated resolution
  note rather than deleting or rewriting the original findings — the report
  is a record of what was decided and why, and a later AAR checks it to see
  whether a revision actually stopped the pattern from recurring.
- `plans/` — plans for larger pieces of work that an AAR recommends, named
  `YYYY-MM-DD-<topic>.md`. Each plan names the AAR revision it implements. A
  plan records a proposal and the decisions behind it; once work starts,
  progress goes in the AAR's tracking table, not in the plan.
- `reviews/` — reviews of one week's lab, deck and Recommended Exercises as
  five student personas would meet them, one file per week, named
  `week-NN.md`. Each makes the strongest case for the week as designed, then
  ranks where it falls short, with a proposed fix and the file to change.
  [`reviews/README.md`](reviews/README.md) has the method and the list.

The repository root's `AGENTS.md` says how coding agents work here, and
`course-facts.md`, in this folder, lists the facts that are written in more
than one file (grade weights, due dates, the `webdata` command) and every
place each one lives. Both came from the 2026-10-16 AAR.

Current contents (complete on 2026-12-16, when the repository was archived):

| File | What it is |
|---|---|
| [`wrap-up-fall-2026.md`](wrap-up-fall-2026.md) | **Start here.** Where the course stood at the end of fall 2026: what the repository holds, the state of each of the 14 weeks, what happened during the term, where decisions are recorded, and how to start the next offering. |
| [`next-offering.md`](next-offering.md) | Everything still to do, grouped by when it has to happen: dates, Canvas, keys, each week's checks, the instructor's decisions, laptop runs, small fixes by week, the textbook, and tooling. It takes the place of the two issues that were open at archive. |
| [`course-facts.md`](course-facts.md) | Facts written in more than one file, with every place each one lives. Change them all in one pull request. Many rows record a week's lab "for the next offering" and the instructor's decisions. |
| [`grading.md`](grading.md) | The grading rules set while grading weeks 2–9 (2026-10-23) and the decisions made later in the term (to 2026-12-02): attendance, Textbook Revisions credit, the Notebook Labs rubric (in Canvas from week 11), late work and comment wording, commendations, the portfolio checkpoints for weeks 11–13, and the three Final Project rubrics. |
| [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md) | Superseded by the wrap-up; kept as a record. The roadmap for weeks 12–14 (updated 2026-11-01), then where things stood on 2026-10-23 for weeks 11–14 and the Final Project: the Canvas assignments and their rubrics, and how to grade a week. |
| [`aar/2026-09-21-week-06-slides.md`](aar/2026-09-21-week-06-slides.md) | Slide-authoring contract vs. weeks 04–05; week-06 expansion |
| [`aar/2026-10-16-weeks-06-09.md`](aar/2026-10-16-weeks-06-09.md) | Weeks 06–09: facts that drift between syllabus, Canvas, slides, and the textbook; Claude's standing rules with no file of their own; `AUTHORING.md` vs. the new Fridays. Follows up the 09-21 report. |
| [`aar/2026-10-21-live-coding-labs.md`](aar/2026-10-21-live-coding-labs.md) | The live-coding lab sprint (2026-10-19 to 10-22, #99–#135, with notes to 10-23 on #137's doc links and the reruns of weeks 5 and 10): conventions written for the key's run rather than the classroom, so every lab was rewritten after week 10 was taught; a restyle that broke `run_key.py`'s retries; no CI for `labs/`; agents waiting on refusing sites; a container restart. Its list of cells to run from the instructor's laptop is out of date: `next-offering.md` has the current one. Follows up the 10-16 report. |
| [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md) | Chapter 11 and week 11, and week 10's tail (2026-10-23 to 11-01): two sets of rules that disagree about Friday in weeks 11–14 (revision block or portfolio checkpoint); chapter, key and deck drifting apart across two sessions; a week planned for twice the pace the class reached. Proposes a lab check with a chapter pin, which was not built. Follows up the 10-21 and 10-16 reports, and the textbook's 10-06 report. |
| [`plans/2026-09-24-friday-code-review.md`](plans/2026-09-24-friday-code-review.md) | A Friday code-review standup for students' textbook pull requests: preparation, the session, and what follows. The first standup was week 7's Friday, October 2, and that Friday's slides were built from its review table. |
| [`plans/2026-09-24-friday-code-review-table.md`](plans/2026-09-24-friday-code-review-table.md) | That plan's review table: the textbook's 39 open pull requests on 2026-09-24, by chapter, with their checks, conflicts, and overlaps. It was rebuilt the day before class. |
| [`plans/2026-10-02-standup-run-of-show.md`](plans/2026-10-02-standup-run-of-show.md) | Week 7's Friday: the backlog standup, its three activities and handouts, and the steps before and after class. |
| [`plans/2026-10-09-backlog-sprint-run-of-show.md`](plans/2026-10-09-backlog-sprint-run-of-show.md) | Week 8's Friday: the backlog sprint in three groups; the textbook's chapter and status labels; how to make the "Textbook backlog" project; and the queries behind the slides' counts. |
| [`plans/2026-10-21-recommended-exercise-notebooks.md`](plans/2026-10-21-recommended-exercise-notebooks.md) | A recommendation, not built: standalone notebooks of each chapter's Recommended Exercises, generated from the chapter by the textbook's notebook script so they can't drift, and the questions to settle first. |
| [`plans/2026-11-16-incremental-style-revisions.md`](plans/2026-11-16-incremental-style-revisions.md) | The plan, with the instructor's decisions of 2026-11-16, for bringing the labs and decks of weeks 1–13 to the incremental style: a minimal first call to each service, then small typed cells, one case by hand before a given loop. Carried out on 2026-11-16 to 11-18, one pull request a week. |
| [`reviews/README.md`](reviews/README.md) | What the student-persona reviews are, their method, the five personas, how to read a review, and the list of reviews by week. |
| `reviews/week-01.md` to `reviews/week-14.md` | One review for each of the 14 weeks: five personas' reviews of the lab, deck and the chapter's exercises, put together, with ranked findings, each verified or marked as reported. Thirteen were written on 2026-11-17 and 18; week 7's on 2026-12-02, and it read more than it ran. Each describes the version it names in its header; most findings have since been fixed, and `next-offering.md` lists what has not. |

Moved to the textbook repo's `docs/` (2026-09-24):

| File there | What it is |
|---|---|
| [`aar/2026-09-24-screenshots.md`](https://github.com/cuinfoscience/Web-Data-Science-Book/blob/main/docs/aar/2026-09-24-screenshots.md) | Screenshots, editing, and annotation in ch-07–08, weeks 07–08, and the week-06 handout |
| [`plans/2026-09-24-screenshot-toolkit.md`](https://github.com/cuinfoscience/Web-Data-Science-Book/blob/main/docs/plans/2026-09-24-screenshot-toolkit.md) | A screenshot toolkit for the textbook repo (`tools/shots/`) |
| [`plans/2026-09-24-screenshot-backfill-ch01-05.md`](https://github.com/cuinfoscience/Web-Data-Science-Book/blob/main/docs/plans/2026-09-24-screenshot-backfill-ch01-05.md) | Using the toolkit to back-fill chapters 1–5, their slides, and handouts |
