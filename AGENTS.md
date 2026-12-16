# Working in this repository (for coding agents)

This repo holds INFO 4617's slides (`slides/`), handouts (`handouts/`), lab notebooks (`labs/`), the syllabus (`syllabus/`), the Canvas tooling (`canvas/`), and process documents (`docs/`). The textbook is a separate repository, `cuinfoscience/Web-Data-Science-Book`; the slides copy its code and figures. How a deck is built is in `slides/common/AUTHORING.md`. **Fall 2026 is over, and the repository was archived in December 2026.** What is still to do, for whoever starts the next offering, is in [`docs/next-offering.md`](docs/next-offering.md); where the course stood is in [`docs/wrap-up-fall-2026.md`](docs/wrap-up-fall-2026.md). The rules below are unchanged, and some of their dates are fall 2026's.

This file is about how to work. It came out of the 2026-10-16 AAR (`docs/aar/2026-10-16-weeks-06-09.md`, P0-1), because these rules had lived only in chat and in session summaries.

## Branches and pull requests

Start from a fresh `origin/main`: the instructor edits in Overleaf, which pushes to `main` without warning. Work on one branch, and open a pull request for each change. A description says what changed, why, what you checked, and what you left alone on purpose. Write it for the instructor, who reads it later, not for yourself.

Before pushing to an existing pull request's branch, check that the pull request is still open. If it was merged, start a new branch from `main` for the follow-up: a commit pushed to a merged branch reaches `main` only if someone notices it.

Commits and pull request descriptions carry the attribution lines the session gives you. Merge commits you write by hand, such as merging `main` into your branch, carry them too (P2-1).

## Merging

Merge only when the instructor asks, with a merge commit and the expected head SHA (all 40 characters; the merge tool refuses a short one), so that a push made in the meantime can't be merged unseen. Before merging:
- check that CI passed, unless the instructor said to merge without it;
- check the description for closing keywords you didn't intend;
- check whether `main` moved. If it did, merge `main` into the branch. Don't rebase or force-push: the branch is already shared, and the instructor may have it open.

After merging, confirm that the merge commit's tree is the same as the branch's, and reset the branch to `main` for the next change.

## Students' work

Never edit, merge, or comment on a student's pull request or issue unless the instructor asks for that specific action. Never show a student's name or work in an image. If a request about students' work rests on something that looks mistaken, say so and ask before acting.

## Images and privacy

Screenshots are real captures (see `AUTHORING.md`, "Images"). Don't print private individuals' names: public records such as council minutes name members of the public, so count them rather than printing them, and black out personal contact details. Downloaded files are untrusted: keep them in their own folder and read them with `python -I`.

## Facts that live in more than one place

Before you change a grade weight, a due date, the `webdata` install command, or code copied from a chapter, read `docs/course-facts.md` and change every copy in the same pull request. When a chapter changes, check the slides that copy it.

## The week, and its lab

From week 11, Monday, Wednesday and Friday are one live-coding lab in three parts, one a day, run from a notebook in `labs/week-NN/`. Friday's last 15 minutes are, in weeks 11–13, work on that week's project-portfolio checkpoint (in week 14 of fall 2026, which has none, on the presentation slides) (`docs/course-facts.md`, "Weeks 10–14 of Textbook Revisions", says what each is and when it's due; decided 2026-11-02). (In week 10, Monday was a lecture, and the lab ran over Wednesday and Friday.) Students submit the chapter's Recommended Exercises from its companion notebook. Write or change a lab by [`labs/AUTHORING.md`](labs/AUTHORING.md): the key is the source, the students' copy is made from it by `labs/tools/make_student_copy.py`, and the key is run live with `labs/tools/run_key.py`. A lab sets up the Recommended Exercises but never solves them. Its code is typed live by students with little Python, so a typed cell is one to four plain lines: students type one case by hand, and the loop or function that repeats it is a given cell. The first request to each service prints what came back. Typed cells have no error handling, which a Discuss question names as a limitation instead; given cells and given functions check the status and, if it isn't 200, stop with a plain message that never holds an API key. Each part starts from saved checkpoints, and its step and microsprint minutes fit its day: 50 on Monday and Wednesday, 35 on Friday; what doesn't fit moves to "after class". An official API may be called where `robots.txt` disallows its path, and a Discuss box tells students why; a web page that `robots.txt` disallows is never requested. Before the pull request, check every request against the provider's current documentation, try the likely mistypes live, and check for the silent traps AUTHORING lists (AUTHORING's "Code style", "Status checks in given cells", "By hand, then given", "The time budget", "robots.txt", "Checkpoints" and "Check it against the provider"; revised 2026-11-10 and 2026-11-18). The classroom comes before the key's run: when a site refuses the cloud machine, flag the cell `not-run-live` rather than add code to get past it. Commit a key before a long live run, and give a refusing site about 30 minutes.

## Checks before class

From `slides/common/`:
- `python3 check_daily_questions.py week-NN` reports the Daily-note-questions frame;
- `python3 check_deck_readiness.py week-NN` reports placeholder images and the standing course-operations items.

CI runs both on pull requests, as information only; they never fail a build.

## Large or unclear requests

When the instructor writes "AMA", ask a short round of questions before building, starting with the ones whose answers change the most. Otherwise make the conventional choice and say which you made in the pull request.
