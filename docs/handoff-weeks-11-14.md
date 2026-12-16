# Hand-off: weeks 11–14 and the Final Project

> **Superseded (note added 2026-12-16).** This hand-off was written on 2026-10-23 and updated on 2026-11-01, mid-term. It is kept as a record and is not updated. Where the course stood at the end of the term is in [`wrap-up-fall-2026.md`](wrap-up-fall-2026.md), and what is still open, including this file's open items that were never closed, is in [`next-offering.md`](next-offering.md). In particular, the "49 cells to run from the instructor's laptop" below became 86 cells in 8 keys by the end of the term, and pull request #140 was merged on 2026-10-23.

## Roadmap for weeks 12–14 (updated 2026-11-01)

**Done:**
- **Week 11.** It was taught as a three-part live-coding lab on the Census and FRED (#153, #154). Chapter 11 is on the textbook's `main` (#289–#297).
- **The sprint's review.** It is [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md). P0-1 was decided on 2026-11-02: in weeks 11–14, Friday's last 15 minutes go to the portfolio checkpoint (applied in #156). Its other revisions are proposed, not applied.

**Each remaining week needs, in this order:**
1. **The chapter.** A sprint in the textbook, audited against what chapters 10 and 11 now do (a tour from the website to the API, live outputs, sourced Social History, 5–7 Recommended Exercises steps), with its plan in the textbook's `docs/plans/`. The lab's scope is settled first (AAR P0-3).
2. **The lab.** `labs/week-NN/`, three parts, written after the chapter merges (`labs/AUTHORING.md`), with steps for about half each part's minutes.
3. **The deck.** Weeks 12–14 still have the old shape: Monday concepts, a Wednesday notebook lab, and a Friday for textbook revisions. Each needs:
   - the three-part lab's frames;
   - Friday's last 15 minutes as AAR P0-1 settles them;
   - the week's portfolio checkpoint.
4. **The checks.** `check_deck_readiness.py`, `check_daily_questions.py`, and `make_student_copy.py --check`, plus `check_lab.py` once it exists (AAR P0-2).

| Week | Dates | Chapter | Portfolio checkpoint (due) | State on 2026-11-01 |
|---|---|---|---|---|
| 12 | Nov 2–6 | 12, social and media platform APIs | Collect and clean your data (Sun Nov 8) | Planned 2026-11-02 (textbook `docs/plans/2026-11-02-ch12-social-platforms.md`, textbook #300): Bluesky Monday and Wednesday, YouTube Friday, with Reddit after Pushshift and Spotify in the chapter only. Lab Part 1 and Monday's frames built and run (#156). Next: chapter PR A (Bluesky), then Part 2 by Wednesday; PR B, then Part 3 by Friday. |
| 13 | Nov 9–13 | 13, AI APIs as data tools | Analyze your data (Sun Nov 15) | Planned 2026-11-07 in an AMA (textbook `docs/plans/2026-11-07-ch13-ai-apis.md`): one pipeline on chapter 9's Boulder revenue reports, Datalab Monday, OpenRouter structured output Wednesday, OpenRouter embeddings with retrieval-as-JSON, MCP and a skill Friday; two keys, `DATALAB_KEY` and `OPENROUTER_KEY`, free tiers only. The lab (all three parts, run live) and the deck were built before Monday; the chapter rewrite is the textbook PR, which must merge before Wednesday, since Parts 2 and 3 read its `data/ch-13/`. Rescheduled 2026-11-12, after Wednesday Nov 11's class was cancelled (the instructor's decision): Part 2 on Friday Nov 13, whose last 15 minutes still go to the checkpoint, and Part 3 on Monday Nov 16; the lab is due Sun Nov 22, and the checkpoint stays on Nov 15. Moved again on 2026-11-13 (week 13's check-in frame, and Canvas): the lab is due Wed Nov 18. |
| 14 | Nov 16–20 | 14, automating data collection | None: deleted from Canvas on 2026-11-13; Friday's 15 minutes go to the presentation slides, due Sun Nov 29 | No graded lab (deleted from Canvas on 2026-11-13); class still runs the automation lab. From 2026-11-12, Monday Nov 16 runs week 13's Part 3, and automation runs Wednesday and Friday |
| — | Nov 23–27 | Fall Break | — | — |
| Final | Nov 30–Dec 4 | — | Presentation; repository and write-up due Mon Dec 7 | — |

**Still open from before:**
- **Week 11's Daily-note-questions frame** is missing; that frame is the instructor's.
- **Cells to run from the instructor's laptop:** 49, listed in `aar/2026-10-21-live-coding-labs.md`, §9.
- **The syllabus edits** below, and publishing on Canvas.

## As written on 2026-10-23

Written 2026-10-23, at the end of the session that graded weeks 2–9 and set
up Canvas for the rest of the semester. It's for the next agent or person who
grades, publishes, or edits anything from week 11 on. The rules themselves are
in [`grading.md`](grading.md); the facts written in more than one place are in
[`course-facts.md`](course-facts.md). The repository changes are in pull
request #140 (`claude/inspiring-cerf-wi8l7e`), which was open, not merged,
when this was written.

## What Canvas holds now

Course 143304. Everything below is unpublished except the proposal; the
instructor publishes each week.

| Canvas id | Assignment | Points | Due (Mountain) | Rubric |
|---|---|---|---|---|
| 2852043 | Week 11 Lab — Government data APIs | 10 | Sun Nov 1 | Notebook Lab |
| 2852044 | Week 12 Lab — Social & media platform APIs | 10 | Sun Nov 8 | Notebook Lab |
| 2852045 | Week 13 Lab — AI & language-model APIs | 10 | Wed Nov 18 (moved from Nov 15 to Nov 22 on 2026-11-12, then to Nov 18 on 2026-11-13; Canvas matches) | Notebook Lab |
| 2852046 | Week 14 Lab — Automating data collection | — | deleted 2026-11-13 | — |
| 2852056 | Week 11 Portfolio — Set up your project repo | 2 | Sun Nov 1 | Week 11 Portfolio |
| 2852057 | Week 12 Portfolio — Collect and clean your data | 2 | Sun Nov 8 | Week 12 Portfolio |
| 2852058 | Week 13 Portfolio — Analyze your data | 2 | Sun Nov 15 | Week 13 Portfolio |
| 2852059 | Week 14 Portfolio — Draft your write-up | — | deleted 2026-11-13 | — |
| 2852060 | Final Project — Proposal (published) | 30 | Sun Oct 25 | Proposal |
| 2852061 | Final Project — Presentation | 60 | Sun Nov 29 (slides; presented in the final week) | Presentation |
| 2852062 | Final Project — Repository & Write-up | 150 | Mon Dec 7 | Repository & Write-up |

- **Week 10 has no lab or revision assignment.** The instructor decided this;
  don't create them or ask again. `NO_ASSIGNMENT_WEEKS` in
  `canvas/course_spec.py` keeps `migrate.py build` from creating them.
- **The portfolio checkpoints replace textbook pull requests in weeks 11–13** (week 14's was deleted on 2026-11-13).
  Each student builds one public repository on their own GitHub account and
  submits its URL each week. There is no starter template.
- **Weights.** Canvas weights a group's assignments by their points:
  - The Final Project's 30 / 60 / 150 points give the syllabus's 5% / 10% / 25%.
    Change all three together or not at all.
  - In Textbook Revisions (15%), each checkpoint is about 1.9% of the course
    grade and each week 2–9 revision about 0.9%.
- **Every rubric is in `RUBRICS` in `canvas/course_spec.py`** and matches
  Canvas criterion by criterion. Each is attached for grading, and each total
  equals its assignment's points.

## Grading a week

`canvas/grading.ipynb` does steps 1, 2, and 4 for attendance, Textbook
Revisions, the portfolio checkpoints, and labs. In step 2 it scores only the
plain cases and prints the rest for you to grade by hand. Use it, and keep its
outputs out of the repository.

1. Download the submissions from Canvas, and keep the files in their own
   folder (they're untrusted; read them with `python -I`).
2. Score them by `grading.md`.
   - **Labs** use the five-criterion rubric. A blank scaffold or late work
     overrides its total.
   - **A portfolio checkpoint** is graded on what was pushed by the deadline.
     The repos are public on students' own accounts, so the GitHub tools in a
     session may not reach them. Clone anonymously instead, and check the
     state at the due time with `git rev-list -1 --before=<due> HEAD`.
3. Show the instructor the scores and every comment, and wait for an explicit
   approval before posting anything. List anything ambiguous separately,
   such as a link to someone else's work, a second GitHub account, or
   content that looks generated.
4. Post. For a rubric-graded assignment, prefer posting a
   `rubric_assessment` (points per criterion), so students see the
   breakdown; a bare `posted_grade` sets the score without filling in the
   rubric. Then read every grade and comment back from Canvas.

Don't put students' names, or anything that identifies their work, in this
repository.

## Open items

- **Proposals:** due Sunday, October 25. Grade them with the proposal rubric
  after the deadline. One had been submitted by October 23.
- **Labs held for the instructor:** two week 8–9 labs were held for the
  instructor to inspect. A third, week 8, waits on a resubmission once its
  author's Selenium driver works. One week 3 lab was resubmitted after it was
  graded. All four show as needing grading in Canvas's gradebook.
- **Slides:** `slides/week-11` to `week-14` still have Friday frames for
  textbook revisions. They should describe that week's portfolio checkpoint
  instead.
- **Syllabus:** `syllabus/syllabus.tex`, which the instructor edits in
  Overleaf, says three things Canvas no longer does:
  - that every week has textbook pull requests;
  - that revision credit reflects the substance of the revisions and the
    peer reviews;
  - nothing about late labs (its 1%-a-day rule covers revisions and the
    Final Project only).

  Propose those edits; don't make them unasked.
- **Publishing:** the week 11–14 labs and checkpoints, the presentation, and
  the write-up are unpublished. Publish only when the instructor says.
- **Drift that `build` reports but leaves alone:**
  - Attendance points: weeks 2–10 are 2–3 points in Canvas against the spec's 1.
  - Week 8's revision description, which `relabel_labs.py` flags.
  - Two typos on the proposal page, kept so the spec matches Canvas: "is is
    short" and "Is your collection is allowed?".
- **Pull request #140:** merge only when the instructor asks (see
  `AGENTS.md`, "Merging"). If it's merged before more changes, start a new
  branch from `main`.
