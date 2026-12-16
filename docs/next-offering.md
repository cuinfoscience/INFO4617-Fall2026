# To do for the next offering

Written 2026-12-16, at the end of fall 2026, just before this repository was archived. An archived repository is read-only: its issues and pull requests can still be read, but nobody can update them. So everything that was still open is collected here. Where the course stood at that point is in [`wrap-up-fall-2026.md`](wrap-up-fall-2026.md).

## How to read this list

- Items are grouped by **when** they have to happen. Each has an ID (such as `A3`), so a later note can point at it.
- Each item says what to do, where, why, and where the detail is.
- **Source** says where the item came from. The sources are linked at the bottom of this file. "Counted" or "checked" means it was checked against `main` on 2026-12-16 (commit `953278a`), and how.
- An item is here only if it was still open on `main` on that date. Items that had been fixed were dropped. Items that could not be checked are under [Not verified](#j-not-verified), with what was checked.
- **Week 14 is described as it stands after its final correction.** The course's forecast collector last ran on December 7, 2026. A separate change ([pull request 248][p248], open on the day this was written) corrects the files that said "December 11" and reruns the whole key on the final series. If `docs/course-facts.md` still says the collector ran "through December 11", that change did not land: see `J8`.

Words used below:

| Word | Meaning |
|---|---|
| Key | `labs/week-NN/lab-NN-key.ipynb`: the lab notebook with every cell filled in and run. It is the source; the students' copy and the PDF are made from it. |
| Key note | The "Instructor key" paragraph in a key's opening cell. It says when the key was run and which cells did not run. |
| `not-run-live` | A tag on a key's cell that the course's cloud machine could not run, because the site refused it or a key was missing. |
| Checkpoint | A saved copy of a request's answer, in `labs/week-NN/data/`. A student whose request is refused loads it and goes on. |
| Laptop run | Running a key from the instructor's laptop, on the campus network, where the sites answer. |
| Fix pass | The round of edits a week's lab and deck got after its student-persona review (2026-11-18 and 2026-12-02). |
| Typed cell, given cell | A typed cell is written live by students. A given cell is already written; the class reads and runs it. |

## Counts

| Group | Items |
|---|---|
| A. Before the term: dates and calendar | 12 |
| B. Before the term: Canvas | 8 |
| C. Before the term: accounts, keys and software | 6 |
| D. Before each week | 8 |
| E. Decisions only the instructor can make | 39 |
| F. Work a laptop on campus has to do | 14 |
| G. Small fixes to labs and decks, by week | 22 |
| H. Work for the textbook repository | 14 |
| I. Tooling and documentation | 13 |
| J. Not verified | 8 |
| **Total** | **144** |

---

## A. Before the term: dates and calendar

Every date in the repository is fall 2026's. Start here, because the weeks' decks and Canvas follow from the calendar.

| ID | What to do | Where | Why | Source |
|---|---|---|---|---|
| A1 | Set the term: `TERM`, `FIRST_DAY`, `LAST_DAY`, `LABOR_DAY`, `FALL_BREAK`, `FINAL_DUE`, `WEEKS`, `ROOM`, `MEETING`, `REPO_URL`, the two Canvas course ids, and `OFFICE_HOURS` (still "TBD"). Remove fall 2026's one-off entries: `LAB_DUE = {13: ...}` and week 14 in `NO_ASSIGNMENT_WEEKS` (see `E3`). | `canvas/course_spec.py`, lines 20–47, 56, 104 and 162 | The Canvas tooling builds the modules, due dates and syllabus page from these. | Checked by reading the file |
| A2 | Update the syllabus's dates: the course outline table, Labor Day (September 7), Fall Break (November 23–27), the last day (December 4), and the Final Project's dates. The instructor edits the syllabus in Overleaf, which pushes to `main`. | `syllabus/syllabus.tex` (lines 359–434 hold the outline) | Students read the syllabus first. | Checked with `grep` |
| A3 | Make the three syllabus edits that were proposed in October and never made: (1) it says every week has textbook pull requests, but weeks 11–13 were portfolio checkpoints; (2) it says revision credit reflects "the substance of the revisions" and "the quality of the peer reviews", but credit was 1 point, credit or no credit; (3) it says nothing about late labs. | `syllabus/syllabus.tex`, Evaluation (line 251) | Canvas and `docs/grading.md` say one thing and the syllabus another. Sentence (2) is still there. | [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md), "Open items"; [`course-facts.md`](course-facts.md), "Not yet changed"; checked with `grep` |
| A4 | Change the title date of every deck. Thirteen decks carry a 2026 `\date`; week 4's says only "Monday, Wednesday & Friday". | `slides/week-NN/week-NN.tex`, the `\date` line | Each title slide shows fall 2026's days. | Counted with `grep "^\\date"` |
| A5 | Change the dates inside the decks. Lines that name a month and a day, by deck: week 1, 19; week 7, 18; week 9, 20; week 10, 23; week 13, 31; week 14, 18; the other eight decks have 1 to 7 each. Most are due dates ("Due Sunday, Oct 4"), the course outline in week 1, and the Final Project frames in weeks 9, 10, 13 and 14. | The same files | These are the dates students act on. | Counted with a `grep` for month names followed by a day; the count includes comments |
| A6 | Week 1: change "The semester starts Thursday", the course outline's dates, and the header comment's "Thursday, Aug 20". Week 1 met on Friday only because the term began on a Thursday. If the next term begins on a Monday, week 1 has three days and its one-day lab needs a plan (see `E4`). | `slides/week-01/week-01.tex`; `labs/week-01/lab-01-key.ipynb` | The lab was built as "Friday only: Steps 0–3 in class, Steps 4–10 on your own". | [PR 217][p217], "Dates to change"; [`course-facts.md`](course-facts.md), "Week 1's lab" |
| A7 | Week 4: plan for Labor Day. In fall 2026, week 4's Monday was Labor Day, so the week had two days. The lab now needs three. | `labs/week-04/`, `slides/week-04/` | See `E5` for the choice. | [PR 208][p208], "Two things for you to decide" |
| A8 | Week 13: rewrite the deck's days. The deck keeps fall 2026's shifted schedule (Wednesday, November 11 was cancelled, so Part 2 ran on Friday and Part 3 on the next Monday). The lab was rewritten for a standard Monday, Wednesday, Friday week. | `slides/week-13/week-13.tex`: the `\date`, the at-a-glance day bands (lines 54–65), the check-in frame (lines 612–616) and the section "Monday, Nov 16" | The deck and the lab disagree about which day each part runs. | [Issue 239][i239], "Worth fixing first"; [PR 241][p241]; checked with `grep` |
| A9 | Week 14: change the days in the lab and deck. The lab is written for a Wednesday (50 minutes) and a Friday (35), because Monday ran week 13's Part 3. | `labs/week-14/lab-14-key.ipynb` (the opening cell, the part headings, the last cell, Step 12's "Canvas says whether they are graded this term"); `slides/week-14/week-14.tex` (the title date and the presentation frames); `labs/README.md`, week 14's row | See `E6` for the choice between two parts and three. | [PR 245][p245], "Left for the instructor" |
| A10 | Update every dated row of the register of repeated facts, and change every copy each row lists in the same pull request. | [`course-facts.md`](course-facts.md) | The register names every file each date is written in. It is the fastest way to find the copies. | `AGENTS.md`, "Facts that live in more than one place" |
| A11 | Update the dates on the front pages. | `README.md` (the "Meets" line), `slides/README.md`, `canvas/README.md` (line 78) | They describe fall 2026. | Checked by reading |
| A12 | Decide where the next offering lives, then update every address that names this repository. Each lab key names `INFO4617-Fall2026` 2 to 4 times (the address its checkpoints load from), and 13 of the 14 decks name it 2 to 4 times. | Every `labs/week-NN/lab-NN-key.ipynb`; `slides/week-NN/week-NN.tex`; `handouts/week-01/setup.md`; `syllabus/syllabus.tex`; `canvas/course_spec.py` | An archived repository still serves its files, so the old checkpoints keep loading. But a checkpoint made next term would be saved in the new repository, and the loaders would not find it. See `E1`. | Counted with `grep -o INFO4617-Fall2026` on each key and deck |

## B. Before the term: Canvas

`canvas/README.md` says how the tooling works. It was written as a migration from the fall 2024 course into the fall 2026 course, so read it as an example, not a script. Every command is a dry run unless `--apply` is added.

| ID | What to do | Where | Why | Source |
|---|---|---|---|---|
| B1 | Make the new Canvas course, get a token, and set the two course ids (`OLD_COURSE_ID` becomes fall 2026's, 143304). Run `migrate.py plan`, then `inspect`, `copy` and `build` as dry runs before applying. | `canvas/course_spec.py`, `canvas/migrate.py`, `canvas/README.md` | The spec is the source; Canvas is made to match it. | Checked by reading |
| B2 | Bring the spec in line with how the course ran by the end. Not yet changed: the week modules' Wednesday and Friday headers, the `GROUPS` blurbs ("Wednesday labs, due the following Sunday"), and the syllabus page's rhythm table. | `canvas/course_spec.py` (line 124 and the module layout) | From week 11, every class was one lab in three parts. The spec still describes the Wednesday-lab rhythm. | [`course-facts.md`](course-facts.md), "The week, and what Notebook Labs grade", "Not yet changed"; checked with `grep` |
| B3 | Attach the rubrics. Every rubric is in `RUBRICS` in the spec and matched Canvas criterion by criterion on 2026-10-23. The Notebook Lab rubric was attached only from week 11. | `canvas/course_spec.py` (`LAB_RUBRIC`, `PORTFOLIO_RUBRICS`, `PROPOSAL_RUBRIC`, `PRESENTATION_RUBRIC`, `WRITEUP_RUBRIC`); [`grading.md`](grading.md) | Students see the breakdown only if the rubric is attached. | [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md), "What Canvas holds now" |
| B4 | Keep the Final Project's three assignments in the ratio 5 : 10 : 25 (30, 60 and 150 points). Change all three together or not at all. | Canvas; `canvas/course_spec.py` (`FINAL_PARTS`) | Canvas weights a group's assignments by their points. | [`course-facts.md`](course-facts.md), "Final Project parts" |
| B5 | Upload week 14's template zip to that week's module, after remaking it if the template changed. The repository never showed that it was uploaded. | `labs/week-14/boulder-forecast-template.zip`; the command to remake it is in [`course-facts.md`](course-facts.md), "Week 14's collector template" | Students start their own collector from it. A copy uploaded before 2026-12-03 is out of date. | [PR 245][p245]; [issue 239][i239], week 14, finding 10 |
| B6 | Set up the daily note (a Google Form) and the attendance assignments. Attendance was one point per class held, from the form's responses. | `canvas/create_attendance.py`; `canvas/grading.ipynb`; [`grading.md`](grading.md), "Attendance" | The form is outside the repository and is the instructor's. | [`course-facts.md`](course-facts.md), "Attendance credit" |
| B7 | Clear the drift that `migrate.py build` reports and leaves alone: attendance points (2–3 in Canvas against the spec's 1), week 8's revision description, and two typos on the proposal page ("is is short", "Is your collection is allowed?"). | `canvas/course_spec.py`; Canvas | They were kept so that the spec matched Canvas in fall 2026. A new course can start clean. | [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md), "Open items" |
| B8 | Publish each week by hand. Everything the tooling builds is unpublished until the instructor publishes it. | Canvas | The instructor's standing rule. | [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md) |

## C. Before the term: accounts, keys and software

| ID | What to do | Where | Why | Source |
|---|---|---|---|---|
| C1 | Tell students which API keys they need, a week ahead of each: `CENSUS_KEY` and `FRED_KEY` (week 11); `YOUTUBE_KEY` (week 12, Friday's part); `DATALAB_KEY` and `OPENROUTER_KEY` (week 13); week 13's Step 14 reuses `CENSUS_KEY`. Chapter 11 also uses `EIA_KEY`, which the lab doesn't. All were free tiers in fall 2026. | [`course-facts.md`](course-facts.md), "API key environment variables", "How to set an API key safely", "How to get a YouTube Data API key" | A student without a key can't do that day's part. Getting a YouTube key takes seven steps in Google's console. | Counted: the names appear in the keys of weeks 11, 12 and 13 only |
| C2 | Check that each free tier still exists and what it allows. In fall 2026, OpenRouter's free models allowed 20 requests a minute and 50 a day, and week 13's lab sent about 30. | Each provider's site; `labs/week-13/lab-13-key.ipynb`, opening cell | A changed limit breaks a lab partway through. | [Issue 239][i239], week 13, S6 |
| C3 | Get the instructor's own keys onto the laptop that runs the keys: the five above, and a Canvas token. Never put a key in a cell or a file in the repository. `run_key.py` refuses to write a key whose output holds an API key. | The laptop's environment | The cloud machine had no `DATALAB_KEY` or YouTube key, so 29 cells in weeks 12 and 13 have never been run for the key. | [Issue 197][i197] |
| C4 | Check the `webdata` environment command still installs. It pins `python=3.14`. Week 2's answers depend on the Python version (3.14.5 or later, or 3.13.14 or later). Week 9 expects Tesseract 5.5; week 8 needs Chrome, Selenium and Playwright; week 7 needs gensim. | `handouts/week-01/setup.md`; [`course-facts.md`](course-facts.md), "The `webdata` environment command" (it lists the textbook's four copies too) | The command is written in five places and must change in all of them together. | [`course-facts.md`](course-facts.md) |
| C5 | Plan on a laptop on campus for anything that sends requests. The course's cloud machine was refused by Wikipedia and Wikimedia (429), by the Internet Archive's `web.archive.org` (connection reset), and by some sites' terms pages. A coding agent in the cloud can write and check a lab, but it cannot run all of it. | — | Group F exists because of this. | [Issue 197][i197]; [`aar/2026-10-21-live-coding-labs.md`](aar/2026-10-21-live-coding-labs.md), §5.3 |
| C6 | For new screenshots, use the textbook repository's screenshot toolkit (`tools/shots/`). The slides copy the book's figures; each week's `img/shots.json` and `IMAGES.md` record what was copied. | The textbook repository, `docs/` and `tools/shots/` | Screenshots must be real captures (`AGENTS.md`, "Images and privacy"). | [`README.md`](README.md) in this folder |

## D. Before each week

| ID | What to do | Where | Why | Source |
|---|---|---|---|---|
| D1 | Run the two deck checks. On 2026-12-16 they reported the table under this one. | From `slides/common/`: `python3 check_daily_questions.py week-NN` and `python3 check_deck_readiness.py week-NN` | They report a missing Daily-note-questions frame, placeholder images, and two standing course-operations items. CI runs both as information only. | Run for all 14 weeks on 2026-12-16 |
| D2 | Write the week's Daily-note-questions frame from that week's real questions. Eight decks (weeks 2, 3, 4, 7, 8, 9, 10 and 12) still hold fall 2026's questions and answers: delete or replace them. Week 4's frame answers week 3's questions, and week 12's two answers are about keys. | Each deck's "Daily note questions" frame | The frame can't be written ahead: it answers what students asked. It is the instructor's frame. | [Issue 239][i239]; [PR 241][p241]; checked by reading week 4's and week 12's frames |
| D3 | Replace the three placeholder images with real captures: `img/pr_review.png` (week 5), and `img/run-workflow.png` and `img/failed-run.png` (week 14). Week 14's need a signed-in capture of the **Run workflow** menu and a failed run in a public repository. | `slides/week-05/img/`, `slides/week-14/img/`; each folder's `IMAGES.md` says what belongs there | A gray box reaches class otherwise. | D1's run; [PR 230][p230], "Laptop and instructor items" |
| D4 | Rerun the week's key from a laptop within a few days of class: commit the key first, run `labs/tools/run_key.py`, compare the cells it tags `not-run-live` with the ones the key had, write the key note last, then remake the students' copy (`make_student_copy.py`) and the PDF (`make_key_pdf.py`). | `labs/AUTHORING.md`, "The key" and "Before the pull request" | Live data changes. Every key's outputs are from October to December 2026. | `AGENTS.md`, "The week, and its lab" |
| D5 | Remake the week's checkpoints from that run, and change the date in each loader's comment and in the folder's README. The table "Checkpoints and their dates" below lists them. After merging, open each file's raw address on `main` and check for a 200. | `labs/week-NN/data/` | A checkpoint is read from `main`. Until it is there, the loader stops with a 404. | [PR 206][p206], "Right after merging"; `labs/AUTHORING.md`, "Checkpoints" |
| D6 | Check the provider facts the week depends on. The table "Provider facts that go stale" below lists them. | — | Terms, versions and limits changed during fall 2026 and will again. | See the table |
| D7 | Check every request against the provider's current documentation, and try the likely mistypes live. | `labs/AUTHORING.md`, "Check it against the provider, not only the run" | The audits of November and December found requests that ran but did something other than what the text said. | The audit issues, listed under Sources |
| D8 | When a chapter changes, check the deck frames and lab cells that copy it. A comment above each deck's lab frames names the chapter and the textbook pull request the code came from. | `slides/week-NN/week-NN.tex`; [`course-facts.md`](course-facts.md), "Code copied from a chapter onto slides" | The chapter, the key and the deck drifted apart across sessions in weeks 10 and 11. | [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md), §5.2 |

### What the deck checks reported on 2026-12-16

| Week | Daily-note-questions frame | Deck readiness |
|---|---|---|
| 1 | Missing | No "good-faith attempt" sentence; no Error flavors block |
| 2 | OK (21 questions) | OK |
| 3 | OK (10) | OK |
| 4 | OK (4; they are week 3's) | OK |
| 5 | Missing | Placeholder: `img/pr_review.png` |
| 6 | Missing | OK |
| 7 | OK (5) | OK |
| 8 | OK (9) | OK |
| 9 | OK (10) | OK |
| 10 | OK (4) | OK |
| 11 | Missing | OK |
| 12 | OK (2; both about keys) | OK |
| 13 | Missing | No Error flavors block |
| 14 | Missing (a placeholder comment is in the source) | Placeholders: `img/run-workflow.png`, `img/failed-run.png`; no "good-faith attempt" sentence (the week had no graded lab) |

### Cells tagged `not-run-live`, by week

Counted on 2026-12-16 by reading each key's JSON for the tag. 86 cells in 8 keys.

| Week | Tagged cells | With no output | What they need |
|---|---|---|---|
| 1 | 0 | — | Two untagged cells have older outputs: see `F1` |
| 2 | 0 | — | — |
| 3 | 8 | 8 | A laptop: sites whose `robots.txt` disallows automated clients (`F3`) |
| 4 | 3 | 0 | A laptop: three NASA POWER requests; outputs are 2026-11-17's (`F4`) |
| 5 | 2 | 2 | A laptop: the `ping` cell and Step 11's loop (`F5`) |
| 6 | 0 | — | — |
| 7 | 34 | 34 | A laptop: `web.archive.org` (`F7`) |
| 8 | 3 | 3 | A person at a browser window: the by-hand login (`F8`) |
| 9 | 0 | — | One cell is commented out on purpose and tagged `skip-execution` (`F9`) |
| 10 | 3 | 0 | A laptop: Wikipedia refused them; outputs are older (`F10`) |
| 11 | 0 | — | — |
| 12 | 23 | 23 | A YouTube key (`F12`) |
| 13 | 10 | 10 | A Datalab key (6 cells) and Wikipedia (4 cells) (`F13`) |
| 14 | 0 | — | — |

### Outputs known to be older than their code

A rerun fixes each. Until then the key note of that week says so.

| Week | Cell | What the output shows |
|---|---|---|
| 1 | `w01-s9-error` (Step 9's last cell) | The function's earlier message, "Got 404, not 200. A 429 asks you to wait…". The code now stops with `Got 404, not 200:`. Checked in the key. |
| 3 | `2109948a` (Step 5's loop), `8d119673` (the "two identities" loop), `d910bfba` (the Mastodon loop) | Runs of 2026-10-21. Step 5's loop has since stopped asking Reddit. |
| 4 | `d55ebd56`, `692b7d2f`, `775c71b1` | The run of 2026-11-17, before the status check was added. |
| 5 | Step 2's last cell; Step 12's typed cell and given loop | Runs of 2026-11-17 and 18, printing the full User-Agent with the placeholder address. The code now prints header names only, or `(your User-Agent)`. |
| 9 | Step 6's last cell (tagged `skip-execution`) | The run of 2026-11-18, when its code was live. It is commented out now, on purpose. |
| 10 | `w10-s5-a`, `w10-s5-g2` | The run of 2026-11-10, before the status checks. Steps 9–13's pageview numbers come from three different days. |
| 10 | `w10-s15-g3` | Written from the checkpoint file, not from a request. |

### Checkpoints and their dates

Read from each week's `data/` folder and each key's loader comments on 2026-12-16.

| Week | Files in `labs/week-NN/data/` | Dated |
|---|---|---|
| 1 | `jan2026.json`, `universities-2025.csv` | 2026-11-18. The windows (January 2026, the year 2025) are fixed past dates and can stay. |
| 2 | `allowed.csv`, `nytimes-robots.txt` | 2026-11-18 |
| 3 | `access.csv`, `servers.csv`, `wayback.json`, `reddit-answer.json` | 2026-10-21. Remake the first two in the laptop run. **Do not remake `reddit-answer.json`** (`E12`). |
| 4 | `MemberData-2026-11-03.xml`, `power-boulder-2025.json` | The House roster the Clerk published November 3, 2026, saved 2026-11-17. A new Congress is seated in January 2027, so Monday's counts will change. |
| 5 | `curl-v-2026-11-17.txt`, two pageviews files for January 2026 | 2026-11-17 |
| 6 | `films.csv`, `oscars-2024-2026.csv`, two saved HTML pages | 2026-11-17. The Oscars file covers the 2024–2026 ceremonies. |
| 7 | None: only a README that says how to make four | Not made (`F7`) |
| 8 | `api_quotes.csv`, `scroll-page.html` | 2026-11-17 |
| 9 | `summary.csv`, `totals.csv`, `exhibit-3-ocr.txt` | 2026-11-17 |
| 10 | `revisions.csv`, `links.csv`, `backlinks.csv`, `by-agent.csv`, `daily-views.csv` | 2026-11-10 and 2026-11-18 |
| 11 | Four `lab11_*.csv` files | 2026-11-10 |
| 12 | `accounts.csv`, `nws_posts.csv` | 2026-11-10. No `videos.csv` yet (`F12`). |
| 13 | Folders `openrouter/`, `wikipedia/`, `census-mcp/` | 2026-11-07 and 2026-11-09 |
| 14 | `forecasts.csv` | The course's own series: 69 runs from 2026-11-13 to 2026-12-07, by pull request 248's count. Final. |

### Provider facts that go stale

Each was true when last checked in fall 2026. Check each again before its week.

| Week | Fact | Where it is written | Last checked |
|---|---|---|---|
| 1, 5, 6, 10 | Wikimedia's rate limits. From the cloud machine, refusals said `Retry-After: 1` and the next try was refused again. Whether a classroom behind one campus address shares one allowance is not known. | The keys' text; week 1's Step 2 links Wikimedia's "Rate limits" page | 2026-12-03 ([PR 247][p247]) |
| 2 | The New York Times's `robots.txt` disallows every path for the AI agents it names. The lab sends the Times no page request; it reads a saved copy. | `labs/week-02/data/nytimes-robots.txt` | 2026-11-18 |
| 2 | `httpbin.org` limits requests from a shared address; it answered the audit with one 429. | Step 1 of week 2's lab | 2026-12-03 ([PR 243][p243]) |
| 3 | Reddit's Data API Terms, "last revised July 20, 2026", section 2.8: access only with the credentials Reddit provides. Its `robots.txt` disallows every path. The lab sends Reddit nothing and loads a saved 403. | `labs/week-03/lab-03-key.ipynb`, Step 2; [`course-facts.md`](course-facts.md), "Week 3's lab sends Reddit nothing" | 2026-12-02 |
| 3 | Two Reddit events of 2026 on the timeline rest on press reports only (TechCrunch, September 30, 2026, and reports of a May announcement). Nobody read Reddit's own posts. They are marked as press reports. | The key's `EVENTS` cell | 2026-12-03 ([PR 244][p244]) |
| 3 | The Meta Graph API address is `v20.0`. Meta's versions table gave v20.0 an expiration date of September 24, 2026. | The key's `TARGETS` cell (`graph.facebook.com/v20.0/me`); the chapter | 2026-12-03 ([PR 244][p244]) |
| 3 | Mastodon's documentation marks the lab's endpoint version deprecated; servers still answered it. | The Mastodon step | 2026-11-18 |
| 6 | The Numbers' Terms of Service, section 4: 4.1 prohibits scraping; 4.4 asks a bot to say "bot" in its User-Agent. Read on 2026-11-11 in a browser; the page refused the cloud machine. The lab's Discuss question and Step 14's answer quote it. | `labs/week-06/lab-06-key.ipynb`, Step 1 and the key note | 2026-11-11 |
| 6 | The Oscars page is the 98th ceremony (2026), and a given loop covers 2024–2026. | Steps 11–12 | 2026-11-17 |
| 7 | `web.archive.org/robots.txt` for `/web/` and `/cdx/` was never read: the Archive reset every connection. What it says decides whether Steps 1, 2, 5 and 11 stand. | [`reviews/week-07.md`](reviews/week-07.md), item 13 | Never |
| 9 | The lab's OCR outputs came from Tesseract 5.3.4; the course environment had 5.5. | Step 12 | 2026-11-18 |
| 10 | Step 16 ran on mwclient 0.11.0; students may have 0.10.1. | Step 16 | 2026-11-18 |
| 12 | The seven steps for a YouTube key, with four screenshots of Google's console taken in Firefox on 2026-11-06. Consoles change. | [`course-facts.md`](course-facts.md), "How to get a YouTube Data API key" | 2026-11-06 |
| 13 | OpenRouter's free models and limits; which free model answers changes from run to run. Datalab's own documentation calls its key `DATALAB_API_KEY`; the course uses `DATALAB_KEY`. | The key's opening cell and Parts 1–2 | 2026-11-18 |
| 14 | The NWS's OpenAPI file marks today's `temperature` and `windSpeed` as deprecated; a new form sends each as a dictionary. The template's collector stops with a message if it meets the new form. | `labs/week-14/template/collector.py`; [`course-facts.md`](course-facts.md), "Week 14's collector template" | 2026-12-03 ([PR 245][p245]) |
| 14 | GitHub runs an hourly schedule far less often than hourly: a few times a day in the course's series. The template's workflow uses `actions/checkout@v7` and `setup-python@v7`. | The template's workflow file and the lab's text | 2026-12-03 |

---

## E. Decisions only the instructor can make

None of these can be settled by reading the repository. Each was left open on purpose by the pull request or review named. Decide the course-wide ones first: they change the most.

### Course-wide

| ID | Decision | What it changes | Source |
|---|---|---|---|
| E1 | A new repository for the next offering, or this one unarchived? | Every checkpoint address (`A12`), `REPO_URL`, the workflow, and where week 14's series lives. | [PR 245][p245], "Left for the instructor" |
| E2 | Which weeks are live-coding labs from day one? In fall 2026, labs began in week 10. All 14 labs are now written, but weeks 1–9 were never taught in this form. The instructor said on 2026-11-16 that weeks 1–4 may stay lecture-heavy. | The syllabus, the decks' at-a-glance frames, Canvas. | [`course-facts.md`](course-facts.md), "The week, and what Notebook Labs grade" |
| E3 | What is graded each week? Fall 2026 ended with: textbook revisions in weeks 2–9; no lab or revision assignment in week 10; portfolio checkpoints in weeks 11–13; no graded lab or checkpoint in week 14. The last two were decisions made during the term, not the course's design. | `canvas/course_spec.py` (`NO_ASSIGNMENT_WEEKS`, `PORTFOLIO_WEEKS`), the syllabus, and every lab's last cell, which says what Friday's last 15 minutes are for. | [`course-facts.md`](course-facts.md), "Weeks 10–14 of Textbook Revisions"; [`grading.md`](grading.md) |
| E4 | If the term starts on a Monday, what does week 1 do with three days? | `labs/week-01/`, `slides/week-01/`. | [`course-facts.md`](course-facts.md), "Week 1's lab" |
| E5 | Labor Day. It took week 4's Monday in fall 2026. Options written down: Part 1 on Wednesday with the concept frames, Part 2 on Friday, Part 3 as a take-home read from the key; or trade weeks with a neighbor. | `labs/week-04/`, `slides/week-04/`, the syllabus. | [PR 208][p208] |
| E6 | Week 14 in two parts or three? Three parts means renumbering the steps, giving Step 4 (making the repository on GitHub) a day, and bringing Step 2's microsprint, Step 6 and Step 9 back into class. | `labs/week-14/`, `slides/week-14/`. | [PR 245][p245]; [issue 239][i239], week 14, finding 6 |
| E7 | Say yes or no to the "After class" moves. The fix passes moved steps and microsprints under an "After class" heading so that each part fits its day (50, 50 and 35 minutes). They did this on their own reading. Weeks 6, 8 and 9 name it; weeks 2, 3, 10 and 12 now have days with no in-class microsprint. | Each key's part headings. | [Issue 239][i239], weeks 6, 8, 9; [PR 231][p231]; [PR 243][p243]; [PR 244][p244] |
| E8 | How many typed cells should give only a goal, not the line to type? Most prompts still hold the expression. The reviews called these cells "transcription". | The keys of weeks 3, 4, 8 and 10 especially. | [Issue 239][i239], week 3 (16), week 4 (7), week 10 (14) |
| E9 | How much code do the slides show? Most decks print each typed cell's answer; week 8 holds two back behind `\pause`. | Every deck's lab frames. | [Issue 239][i239], week 8 (14), week 11 (13) |
| E10 | Keep or drop "Graded on good-faith attempt…"? It is in the week 11 deck (two frames) and the week 12 deck (one). From week 11, labs were graded on a 10-point rubric. `slides/common/AUTHORING.md` still asks for the sentence, and the readiness check reports a deck without it. | `slides/week-11/week-11.tex` (lines 62 and 1900), `slides/week-12/week-12.tex` (line 58); `slides/common/AUTHORING.md` | [Issue 239][i239], weeks 11 and 12; checked with `grep` |
| E11 | Step texts over about 80 words: split, trim or accept? For weeks 2 and 3 the answer was "split" (2026-12-03). Week 13's Steps 8, 11, 12 and 14 run 226 to 346 words by the count in issue 239. Weeks 2 and 3 still have a few steps just over 80. | `labs/AUTHORING.md`, "A step"; the keys. | [PR 242][p242]; [PR 243][p243]; [PR 244][p244] |

### By week

| ID | Week | Decision | Source |
|---|---|---|---|
| E12 | 3 | **Decided, and it must be carried forward:** the lab sends Reddit nothing. Students read Reddit's `robots.txt` and terms in a browser; Step 2 loads a saved 403. Don't make `reddit-answer.json` again. Check each term that the terms still say what the lab quotes. | [`course-facts.md`](course-facts.md), "Week 3's lab sends Reddit nothing" |
| E13 | 3 | Is X the same case as Reddit? The lab asks `api.twitter.com` once in each of Steps 3, 5 and 9, under the rule for an official API. Nobody read X's Developer Agreement through for a clause like Reddit's 2.8. | [PR 244][p244], "Left for you" |
| E14 | 3 | Give Wednesday one microsprint back (four of Step 6's 11 minutes), or leave it. | [PR 244][p244] |
| E15 | 3 | The "two identities" microsprint sends Wikipedia a request with no User-Agent twice. One would do if the microsprint were redesigned. | [PR 244][p244] |
| E16 | 3 | Three lecture frames now disagree with the lab: "Pressure 1 — Enclosure" and "Popular web data sources" say Reddit's JSON was free "2008–2023"; "Three ways web data dies" says CrowdTangle "does not resolve at all". They are the instructor's frames. | [PR 244][p244]; checked with `grep` (lines 154, 1071, 1239) |
| E17 | 1 | Which lecture frames give way on a one-day Friday? The lab's in-class part is 35 minutes, and the deck's "Your turn" activity adds to 20 minutes where the lab's last cell says 15. | [Issue 239][i239], week 1 (7); checked in the deck (lines 826–830) |
| E18 | 1 | Reorder the after-class steps so Steps 5 and 6, which the exercises need, come first? It renumbers six steps. For now the opening cell says a student can go straight to them. | [PR 247][p247] |
| E19 | 1 | Thirteen Discuss questions in 32 minutes: mark one a box to ask aloud, or cut each box to two. Also: lighten Step 2 further; keep or drop Step 1's microsprint request; and where a student with a broken setup goes (a hosted notebook?). | [PR 247][p247] |
| E20 | 2 | Time: bring one microsprint a day back into class; give Step 14 more than 4 minutes or move it; make Step 15's 2 minutes honest. Discuss boxes: two questions or three. Three suggested cuts (Step 2's one request, the `addheaders` cell in Step 7, Step 11's plot). Whether to add the *Sun*'s `Google-Extended` question to Step 9. | [PR 243][p243], "Left for you to decide" |
| E21 | 4 | The deck's size. It grew from 34 pages to more than 100 (116 on 2026-12-02) by following one frame per cell. A shorter deck, with frames only for the first calls and the by-hand cells, is a cut and not a rewrite. | [PR 208][p208]; page count from [PR 241][p241] |
| E22 | 4 | NASA POWER's `robots.txt` disallows AI crawlers. Should its cells be rerun only from a laptop? | [Issue 197][i197], comment of 2026-11-18 |
| E23 | 5 | The deck's "Closing activity" overlaps Step 2's microsprint: trim or keep. | [Issue 239][i239], week 5 (S4) |
| E24 | 6 | **Decided, and it must be carried forward:** the lab keeps The Numbers, oscars.org and Rotten Tomatoes, though their terms restrict what their `robots.txt` allows; students read section 4 of The Numbers' terms; nobody sends a request meant to be refused. Open: Part 1 is exactly 50 of 50 minutes with nothing marked "if time". | [`course-facts.md`](course-facts.md), "Week 6's sites, their terms…"; [PR 242][p242] |
| E25 | 6 | The closing frame asks for a pull request and two peer reviews in 15 minutes; the lab's block is a discussion. | [Issue 239][i239], week 6 (4); checked in the deck (line 2081) |
| E26 | 7 | Monday: what gives way among the 18 concept frames, Part 1 and the closing activity. Saved copies for Part 1 and Step 6: two more files, or the key's numbers in the Discuss boxes. `timeout=` in given cells. A typed cell that saves a page to a file. Two deck frames and a Daily-note answer. | [`reviews/week-07.md`](reviews/week-07.md), "Suggested next step" |
| E27 | 8 | The deck ends Friday with 16 frames from fall 2026's backlog sprint ("Since last Friday" to "A revision menu for Chapter 8"). Keep, cut, or replace. | [Issue 239][i239], "Worth fixing first"; counted from the deck's frame titles |
| E28 | 9 | Monday is about 55 minutes with the concept frames and the exercise by hand. Friday's Part 3 and revision block fill the class, so the deck's Final Project frames don't fit; they could move to week 10's Monday. | [PR 204][p204], "For your decision" |
| E29 | 10 | Should a student be able to read what an editor wrote (edit summaries)? Printing them would put an editor's account name in the key. A framing sentence and a Step 17 question need no names. | [Issue 239][i239], week 10 (15) |
| E30 | 10 | Step 3 (the tour of refusals) was moved out of Monday to fit the day; Part 3 has two spare minutes and no in-class microsprint. | [PR 205][p205], "Unsure" |
| E31 | 12 | The Daily-note frame holds two answers about keys: keep as a standing frame for this week, or replace. | [Issue 239][i239], week 12 |
| E32 | 13 | Does a `.py` script meet the Final Project's "at least one notebook" requirement? The deck's "Final project" frame allows it; `docs/course-facts.md` says the repository must hold at least one `.ipynb`. | [Issue 239][i239], week 13; checked in the deck (line 675) |
| E33 | 13 | "(final project, week 17)" in the "Final project presentation" frame: what should it say? | [Issue 239][i239], week 13; checked (line 655) |
| E34 | 13 | The "Week 13 Portfolio" frame and the lab's last cell word the checkpoint differently ("a caption with an interpretation" against "a one-sentence caption"). Pick one wording. | [Issue 239][i239], week 13; checked (line 637) |
| E35 | 14 | `LAST_DAY` each term: the lab says "the last day of this term's finals, unless your instructor names another". Tell students the date. | [PR 245][p245] |
| E36 | 14 | Run a course collector again? If so: put the two `schedule:` lines back in the workflow (its comment says how), set the last day in its "Collect the forecast" step, and decide whether the series lives in the course repository or one of its own. The lab and chapter read fall 2026's series from this repository's address, which still works after archiving. | `.github/workflows/collect-boulder-forecast.yml`; [PR 245][p245]; [PR 246][p246] |
| E37 | 14 | The course workflow's User-Agent contact is the instructor's email address, written in the workflow file of a public repository. The template's own form, the repository's address, would also work and publishes no address. | [PR 245][p245] |
| E38 | 14 | Step 4 keeps 12 minutes, where three review personas put Steps 4 and 5 at 25–30 for a first-timer. A GitHub template repository ("Use this template") could replace most of Step 4. A saved hourly answer as Part 1's checkpoint. Something that bridges to sources that aren't JSON. | [PR 230][p230]; [PR 245][p245]; [issue 239][i239], week 14 (6, 16) |
| E39 | All | Whether the divider slides count in the page total. They don't now: week 11 ends "88 of 88" in a 92-page PDF. Counting them is a one-line change. | [PR 241][p241] |

---

## F. Work a laptop on campus has to do

These need the instructor's laptop, the campus network, a browser window, an API key, or another operating system. [Issue 197][i197] is the full record; its later comments correct its earlier ones, and the list below already applies those corrections. After each run: rewrite the key note, then remake the students' copy and the PDF.

| ID | Week | What to do | Detail |
|---|---|---|---|
| F1 | 1 | Rerun `w01-s8-loop` and `w01-s9-error`. Wikimedia refused both for half an hour on 2026-12-03, so they keep outputs from 2026-11-18; the second no longer matches its code. From campus Wi-Fi with several laptops: is Step 2's one-day request refused with a 429, and what `Retry-After` comes with it? | [Issue 197][i197], comment of 2026-12-07 |
| F2 | 2 | No laptop run is needed: the key ran top to bottom on 2026-12-03. One thing to try from campus: Step 1's two requests to `httpbin.org`. **Don't run the three Times cells an earlier comment lists; they no longer exist.** | [Issue 197][i197], correction of 2026-12-07 |
| F3 | 3 | Run the seven typed cells tagged `not-run-live`, and four given loops: `2109948a` (Step 5), `8d119673` (run it once only), `1afed8a6` (Step 9, no output; its code changed), `d910bfba` (Mastodon). Then the two save cells, `w03-s4-save` and `w03-s9-save`; replace `access.csv` and `servers.csv` and their dates. Send three single requests that settle claims the lab words as open. **Send Reddit nothing.** Then rewrite the key note and Step 11's answers. | [Issue 197][i197], comment of 2026-12-07, which replaces the list of nine cells |
| F4 | 4 | Rerun the three tagged POWER cells. Open the House roster in Chrome's tree view and POWER's JSON with Pretty-print, as the lab tells students to; no browser was opened for the key. Try Step 15's loop from campus: about 90 POWER requests a minute from one address with 30 students. Try Windows and macOS. | [Issue 197][i197], comments of 2026-11-18 |
| F5 | 5 | Run `w05-039` (the `ping` cell) and `w05-088` (Step 11's loop). Rerun Steps 2, 4, 5 and 12: Steps 4 and 5 show the cloud machine's proxy, not a student's address, and three cells show the earlier code's output. Take Step 2's counts from a real browser with **Disable cache** ticked, and add Safari's filter names beside Firefox's. Check **Copy selector** in Chrome, Firefox and Safari; `curl -v` on Windows and macOS; `socket.gethostbyname(socket.gethostname())` on a Mac on campus Wi-Fi; DNS answers from the campus resolvers; and whether Wikimedia counts its allowance per address. | [Issue 197][i197]; [PR 211][p211], "Laptop items" |
| F6 | 6 | No cell is tagged. Run the key once from campus Wi-Fi: what do 30 requests a minute from one address get from Wikipedia (Steps 4, 8 and 9) and from oscars.org? Check the Inspector steps and the handout's figures. Check `read_html()` given a bare string on Windows and macOS. Open The Numbers' terms and confirm sections 4.1 and 4.4. | [Issue 197][i197], comment of 2026-11-18; [PR 242][p242] |
| F7 | 7 | **The largest.** First read `web.archive.org/robots.txt`. Then run the 34 tagged cells, make the four checkpoints as `labs/week-07/data/README.md` says, and uncomment the four loaders. Rewrite the key note and Step 14's answers 1 and 2, which still hold the word `PLACEHOLDER`. Check four claims the lab makes that nobody could verify, try the CDX mistypes, and check whether an `http://` capture address redirects and whether the CDX rows include a status of `-`. (The issue's first list names 30 cells; the fix pass added four.) | [Issue 197][i197]; [`reviews/week-07.md`](reviews/week-07.md); `labs/week-07/data/README.md`; counted: 34 tagged cells, one `PLACEHOLDER` |
| F8 | 8 | Run Step 11's three tagged cells with a browser window (delete `--headless=new` in Step 9's options cell): the by-hand login, the logged-in count, the cookie names. Time Step 5's first browser start. Try Step 12's `!{sys.executable} …` lines on Windows with a space in the user folder. Try the conda installs of Selenium and Playwright on macOS and Windows. Try Step 7's Wikipedia search from campus. | [Issue 197][i197]; [PR 203][p203], "Laptop items" |
| F9 | 9 | With Tesseract 5.5, check Step 12's crop and counts. Check the slide's Tesseract install line. On Windows: `TesseractNotFoundError` when Jupyter starts outside the environment. Step 6 is the instructor's alone: to show it, remove the "# " from the last ten lines of its last cell. | [Issue 197][i197]; [PR 204][p204]; [PR 242][p242] |
| F10 | 10 | Remove the tags from `w10-s5-a`, `w10-s5-g2` and `w10-s15-g3` and run them. Run Steps 9–13 once, so the key has one day's pageview numbers. Run Step 16 on mwclient 0.10.1. Try the three Action API mistypes. From campus: does the course's User-Agent get more from Wikimedia than an empty one? | [Issue 197][i197]; [PR 205][p205], "Laptop items" |
| F11 | 11 | No cell is tagged. Untested on a student's machine: the `getpass()` path for a missing key. | [Issue 239][i239], week 11 (16) |
| F12 | 12 | With a YouTube key, run Part 3's 23 tagged cells. Save `labs/week-12/data/videos.csv` (agencies' videos only) and add a commented loader after `w12-s10-save`. Check Step 8's sentence against a real key's failures (a key not yet enabled; one restricted to another API). Try the mistypes `forhandle`, `NOAA` without `@`, and `maxResults` 51. Rewrite Step 10's answers 2 and 4. | [Issue 197][i197]; [PR 231][p231] |
| F13 | 13 | With a Datalab key, run the six tagged cells of Steps 1 and 2; note what the page marker reads under `page_range`, and the one-page cost. Run Step 11's four tagged Wikipedia cells. | [Issue 197][i197]; [PR 232][p232] |
| F14 | 14 | Click through Steps 4, 5 and 11 once in a new repository made from the current template. Include one run with `REPOSITORY` and `LAST_DAY` unset (it should stop with a plain message) and one with `LAST_DAY` in the past. Paste `collect.yml` from the notebook's output into GitHub's editor and check the indentation survives. Take the deck's two screenshots (`D3`). These GitHub steps have never been clicked through. | [Issue 197][i197], comment of 2026-12-07; [PR 248][p248] |

---

## G. Small fixes to labs and decks, by week

These need no decision and no laptop. Several are in frames the instructor wrote; `slides/common/AUTHORING.md` ("Working alongside the instructor") says to ask before changing those, so each is marked.

| ID | Week | What to do | Where | Source |
|---|---|---|---|---|
| G1 | 1 | Reword "Notebooks might have errors for you to fix or that the repo needs to fix". Proposed: "Notebooks may have errors: report them as issues, or fix them with a pull request." (Instructor's frame.) | `slides/week-01/week-01.tex`, line 503 | [Issue 239][i239], week 1 (S10); checked |
| G2 | 2 | "Activity: survey a sector" sits unmarked in Wednesday's section, though the lab's steps fill the 50 minutes. Title it "After class" or move it to Monday. (Instructor's frame.) | `slides/week-02/week-02.tex`, line 900 | [Issue 239][i239], week 2 (6); checked |
| G3 | 2 | "Which AI crawlers does this site block?" lists `Applebot-Extended` and `Meta-ExternalAgent`, which the lab doesn't ask about. Add "the lab asks about five of these", or drop the two names. | The same deck, line 1018 | [Issue 239][i239], week 2 (S8); checked |
| G4 | 3 | Steps 5 and 6 and Part 1's "After class" are a little over 80 words; Step 10's microsprint points one clause ahead, to chapter 7. | `labs/week-03/lab-03-key.ipynb` | [PR 244][p244], "Left alone on purpose" |
| G5 | 4 | Step 14's Discuss gives only "some 150 m above the town" to size the grid-cell caveat. Add one weather station's count of freezing nights for Boulder in 2025, once checked against NOAA. | `labs/week-04/lab-04-key.ipynb`, Step 14 | [Issue 239][i239], week 4 (16); checked |
| G6 | 5 | "ARPANET and the bomb" says Paul Baran proposed packet-switching to survive a nuclear attack; the chapter calls the ARPANET version a false rumor. Add the half-line "Baran, yes; ARPANET, no". (Instructor's frame.) | `slides/week-05/week-05.tex`, line 76 | [Issue 239][i239], week 5 (S2); checked |
| G7 | 5 | The status-code list's "403 forbidden — often a missing User-Agent" is a general statement the lab has since made more exact (`requests` sends its own name). | The same deck | [PR 241][p241], "Your frames" |
| G8 | 6 | "Strategy 8" still describes a `requests.get()` to an IMDb page, which the lab never sends; "Strategy 1" still shows a Box Office Mojo address. One line on each. (Instructor's frames.) | `slides/week-06/week-06.tex`, line 1870 | [PR 241][p241]; checked |
| G9 | 6 | When there is a 2027 ceremony, move the Oscars steps forward a year (the 98th ceremony, the years 2024–2026 in the given loop, and `oscars-2024-2026.csv`). | `labs/week-06/lab-06-key.ipynb`, Steps 11–12 | [PR 206][p206], "Dates and data" |
| G10 | 7 | Six small fixes to the key that need no run: print the status and text in Step 11's first request; a round-trip check after the `strftime()` cell (a swapped `%M` and `%m` builds a wrong address with no error); count by year so that a year with no rows shows; a sentence on `ConnectionError`; the cache folder's name and two prompt clauses; the gap in days. | `labs/week-07/lab-07-key.ipynb`; [`reviews/week-07.md`](reviews/week-07.md), "Suggested next step", has the cell numbers | [PR 240][p240] |
| G11 | 8 | Three frames include `slides/week-08/img/...` where the deck's other images say `img/...`. Both build. Twenty-three more such paths are reported in other decks. Change them only if the instructor says so. | `slides/week-08/week-08.tex` | [PR 241][p241]; the three counted with `grep` |
| G12 | 8, 9 | Checkpoint loaders say "saved on 2026-11-17". Change the date when the files are remade (`D5`). | The keys of weeks 8 and 9 | [Issue 239][i239]; checked |
| G13 | 10 | Change "Due Sunday, Oct 25" and "Proposal due Sunday, October 25" with the calendar. The lab's last cell says only "Canvas has its due date". | `slides/week-10/week-10.tex`, lines 57, 1417, 1954, 1965 | [Issue 239][i239], week 10; checked |
| G14 | 11 | Week 11's deck has no Daily-note-questions frame. It was missing all term. | `slides/week-11/week-11.tex` | [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md); D1's run |
| G15 | 12 | Optional: a Discuss line to try `includePins`, since nothing in the lab prints a pinned post. | `labs/week-12/lab-12-key.ipynb` | [Issue 239][i239], week 12 |
| G16 | 13 | Shorten the long step texts by moving reference links and asides into the cells' comments or the Discuss boxes (after `E11`). | `labs/week-13/lab-13-key.ipynb`, Steps 8, 11, 12 and 14 | [Issue 239][i239], week 13 |
| G17 | 13 | Add the two standing items the readiness check reports missing, if they stay standing rules: a Daily-note-questions frame and an Error flavors block. | `slides/week-13/week-13.tex` | D1's run |
| G18 | 14 | The deck's `collect.yml` frames don't show the template's `concurrency` lines, added on 2026-12-03. | `slides/week-14/week-14.tex` | [PR 245][p245] |
| G19 | 14 | Remove the Daily-note placeholder comment or write the frame. | `slides/week-14/week-14.tex` (near line 86) | [Issue 239][i239], week 14 |
| G20 | 1, 5, 6 | These three decks have no Daily-note-questions frame. | The decks | D1's run |
| G21 | 2–14 | When a lab's steps are renumbered or moved, change the deck frames that copy its cells in the same pull request. The deck frames' titles carry the step numbers. | Each deck's lab frames | [PR 241][p241], "Second pass"; [PR 243][p243] |
| G22 | All | After any change to a key, remake the students' copy and the PDF, and run `make_student_copy.py --check`. | `labs/tools/` | `labs/AUTHORING.md`, "Before the pull request" |

---

## H. Work for the textbook repository

The textbook is a separate repository, `cuinfoscience/Web-Data-Science-Book`. It could not be read when this list was made, so **none of these was checked against the book**. Each was true of the book at commit `ce786f8` (2026-12-02) by the pull request named. None was filed as an issue there.

| ID | Chapter | What to do | Source |
|---|---|---|---|
| H1 | 1 | Print the status before `.json()` in "Calling Your First API", as the chapter's own exercise asks. Say what the letters of `format="%Y%m%d00"` mean: a capital `%M` is accepted and puts every row in January. "Saving Your Work" reloads the file into `df`, so the dates become text. Exercise Step 3: choose a month that has ended; a 404 can mean zero views; titles are case-sensitive. Consider one day before one month. | [PR 247][p247], "For the textbook repository" |
| H2 | 2 | The comparison loop and Exercise Step 4 check only the status, so a 200 challenge page counts as a rules file with no rules. Exercise Steps 2 and 3 use Wikipedia's file, which is why the lab's polite loop moved to `docs.python.org`. Say whose rule "treat a file you can't read as a no" is (RFC 9309 lets a crawler go on after a 4xx). Common Issues: at least four more answers depend on the Python version. `responsible_get()` never reads `robots.txt`. The rate-limiting example requests `example.com`. | [PR 243][p243], "For the textbook repository" |
| H3 | 3 | The chapter's audit still requests Reddit's `hot.json` with no credentials, which Reddit's terms no longer allow; its Reddit paragraphs stop at 2023. `RETIRED` asks CrowdTangle's API address where the chapter's own exercises say to ask for `robots.txt`. The Meta address's version (v20.0) has expired. Four smaller claims to source or correct. | [PR 244][p244], "For the textbook repository" |
| H4 | 4 | The chapter's Open-Meteo example calls `requests.get(url, params=params)` with no headers. Add `headers=HEADERS`. | [Issue 239][i239], week 4 (3) |
| H5 | 6 | The Numbers' printed header and gross are undated and stale: reprint Strategy 2's output from a current run. Strategies 2, 6 and 7 scrape three sites without a word on their terms. Both are recorded in the textbook's issue 324. | [Issue 239][i239], week 6 (9); [`course-facts.md`](course-facts.md), "Week 6's sites…" |
| H6 | 7 | For a chapter pull request: what a quiet year means under `collapse=digest`; the round-trip check in Exercise Step 4; the retrying session and "page size" wording; what to submit after a refusal; `utc=True`. | [`reviews/week-07.md`](reviews/week-07.md), "Suggested next step" |
| H7 | 13 | The chapter's Census request in "Running the Call Yourself" sends the key in the URL and calls `raise_for_status()`, against the course's rule for given cells. The chapter sends `tool_choice` `"required"` where the lab sends `"auto"`; the lab now says why. | [`course-facts.md`](course-facts.md), "How a lab treats a failed request"; [PR 242][p242] |
| H8 | 14 | Bring the chapter's listings of `collector.py` and `collect.yml` up to the template: the two settings (`REPOSITORY`, `LAST_DAY`), the stop when they are unset, the format check, the `concurrency` lines, and the reworded comments. The chapter prints an email address in `HEADERS`; the template names the repository instead. | [PR 245][p245], "For the textbook repository" |
| H9 | 14 | Correct the sentences about the course's own series. It is final: the collector last ran on December 7, 2026, not December 11, and the chapter still reads the series at 18 runs. "The course's own file keeps growing" is no longer true. Exercise Step 4's address names the fall 2026 repository. Three gaps in the series were longer than the chapter's 12-hour limit in a collector that was working. Nothing says the NWS marks `temperature` and `windSpeed` as deprecated. | [PR 245][p245]; [PR 248][p248]; the last collection commit on `main` is dated 2026-12-07 |
| H10 | 4, 5, 7, 8, 9, 10, 11, 13 | Each of these weeks' audits and reviews produced "notes for the textbook, as one issue to file". Whether each was filed could not be seen. The notes are in each review's "Small things" and "Suggested next step", and in each audit issue. | [Issue 239][i239] (rows marked "Can't tell" and "Textbook": 50 findings counted there as the textbook's); the closing comments of the audit issues |
| H11 | All | Build standalone notebooks of each chapter's Recommended Exercises, generated from the chapter by the textbook's own notebook script, so that students don't download a whole chapter to fill in its last cells. Recommended on 2026-10-21 and not built. Three questions for the instructor are in the plan. | [`plans/2026-10-21-recommended-exercise-notebooks.md`](plans/2026-10-21-recommended-exercise-notebooks.md) |
| H12 | All | The textbook's `robots.txt` rule (its `docs/decisions.md`) reads the file for the course's User-Agent only. The course's rule for web pages, from 2026-11-18, also counts groups that name AI clients. The two cover different requests, but the instructor may want them to agree. | [PR 229][p229], "Left alone on purpose" |
| H13 | All | The other chapters' exercises and functions have not been brought to the lab rule on failed requests (a status check, not `raise_for_status()`). | [`course-facts.md`](course-facts.md), "How a lab treats a failed request", "Not yet changed" |
| H14 | All | The textbook has its own decision log and hand-off note (`docs/decisions.md`, `docs/handoff.md`), and students' open pull requests. Read its newest plan and hand-off before building a week. | [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md), P1-2 |

---

## I. Tooling and documentation

| ID | What to do | Where | Why | Source |
|---|---|---|---|---|
| I1 | Build the lab checker and its CI workflow. Two after-action reports proposed it and it was never built. It should check: the students' copy matches the key; no secret or real email in any output; the key note isn't a placeholder; the style rules; link anchors; a pin to the chapter's commit; and `run_key.py`'s retry test. | `labs/tools/check_lab.py` and `.github/workflows/check-labs.yml` (neither exists) | Nothing in CI covers `labs/` or `canvas/`, so "merge once CI passes" can't be met for a lab pull request. | [`aar/2026-10-21-live-coding-labs.md`](aar/2026-10-21-live-coding-labs.md), P0-2; [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md), P0-2; checked: `labs/tools/` holds three scripts and `.github/workflows/` three workflows, none for labs |
| I2 | Decide on the five revisions the 2026-11-01 report proposed for `AGENTS.md` and `labs/AUTHORING.md`, which were never applied: plan a week at the pace the class reaches (P0-3); "change every copy" covers instructions to students (P1-1); read the textbook's newest plan and hand-off before building a week (P1-2); record a week's format as a dated decision, not as course design (P2-1); after a compaction, read a file before editing it (P2-2). | `AGENTS.md`, `labs/AUTHORING.md` | Each came from a pattern that cost the instructor a second request. | [`aar/2026-11-01-weeks-10-11.md`](aar/2026-11-01-weeks-10-11.md), §8; checked: `AGENTS.md` holds none of the four sentences |
| I3 | The after-action-review skill's session collector misses messages sent mid-turn. This is outside the repository. | The AAR skill | It counted 0 of 86 mid-turn messages. | The same report, P1-3 |
| I4 | Proposed change to `labs/AUTHORING.md`, opening paragraph: it still says "the labs for weeks 1–9, and weeks 10–13 until each is rebuilt, were written to the earlier rules". All 14 labs were rebuilt to the current rules by 2026-11-18 and brought to the rules of that date by 2026-12-03. | `labs/AUTHORING.md`, line 3 | A new author would think most labs are old-style. The file's rules were left alone in the wrap-up on purpose. | [PR 242][p242], "Also noticed"; checked |
| I5 | Proposed change to `labs/AUTHORING.md`, "The week": it describes fall 2026's calendar (labs from week 11, week 10's two-day form). Rewrite it for the next term once `E2` and `E3` are decided. | `labs/AUTHORING.md`, "The week" | It mixes rules with one term's history. | Checked by reading |
| I6 | Proposed change to `slides/common/AUTHORING.md`: settle whether "Graded on good-faith attempt" and "Error flavors" stay standing rules (`E10`), and whether the image-path rule ("two dialects") stays (`G11`). | `slides/common/AUTHORING.md`; `slides/common/check_deck_readiness.py` | The check reports four decks for rules the later weeks stopped following. | D1's run |
| I7 | Know `run_key.py`'s limits. It does not run a cell tagged `skip-execution` (every `not-run-live` cell is), and raises nothing for it; a later cell that depends on one runs on stale state or fails for that reason alone. It has no check that the key note is still a placeholder. Comparing a rerun's tagged cells with the key's is done by hand. It does not write the Python version into the notebook's metadata: week 14's key says 3.11.18 there, though it ran on 3.13.18. | `labs/tools/run_key.py`; `labs/AUTHORING.md`, "Check it against the provider" | A key with tagged cells has not been run top to bottom, whatever the report says. | `labs/AUTHORING.md`, line 278; [`aar/2026-10-21-live-coding-labs.md`](aar/2026-10-21-live-coding-labs.md), P1-2 and P2-2; [PR 248][p248] |
| I8 | `slides/README.md` still says the `img/*.png` files are placeholders. Three are (`D3`); the rest are real captures. | `slides/README.md`, "Images" | Stale since the screenshots were made. | D1's run; checked by reading |
| I9 | `canvas/README.md` opens as a migration from the fall 2024 course to the fall 2026 course. Rewrite its opening for the next term's two course ids. | `canvas/README.md` | It names two course ids that will both be old. | Checked by reading |
| I10 | The register's row "How a lab treats a failed request, and `robots.txt`" ends with "Not yet changed: the lab keys and decks of the other weeks (each week's fix pass)". The fix passes are done; whether every key and deck now follows the rule was not checked cell by cell. | [`course-facts.md`](course-facts.md) | The row can be closed once someone checks. | [PR 232][p232]; see `J4` |
| I11 | Merge commits written by hand carry the attribution lines; two on a week 9 branch ended with git's "# Conflicts" lines after them. Check a hand-written merge message before pushing. | — | Small, and it recurred. | [PR 204][p204], "Also found" |
| I12 | For a new term, start a new register: copy `course-facts.md`, keep the rows that are rules (the `webdata` command, how to set a key, how a lab treats a failed request), and rewrite the rows that are one term's dates. | [`course-facts.md`](course-facts.md) | About half its rows are fall 2026's decisions "for the next offering". | Checked by reading |
| I13 | Write a new hand-off note when the next term's work begins, and a new after-action report after its first sprint. The four reports here each check the one before. | `docs/aar/`, [`README.md`](README.md) in this folder | Each report's "Evidence to check next time" column says what to measure. | The four reports' tracking tables |

---

## J. Not verified

Each of these may be open or done. What was checked is stated.

| ID | Item | What was checked, and what wasn't |
|---|---|---|
| J1 | Everything in group H. | The textbook repository could not be read on 2026-12-16. The items are as the pull requests described the book at `ce786f8`. |
| J2 | Whether week 14's zip is on Canvas, and which version. | The repository can't show it. `docs/course-facts.md` says "not yet done, as far as the repository shows". |
| J3 | Canvas itself: what is published, what is graded, and four labs that the hand-off of 2026-10-23 said were held for the instructor or waiting on a resubmission. | Canvas was not read. `docs/grading.md` records decisions of 2026-12-02 about late labs, but not these four. |
| J4 | The "leftovers" of the audits of weeks 4–13. Each audit's closing comment (2026-11-18) marks rows "Leftover: carried into the week's fix pass". Each fix-pass pull request has an "Audit leftovers" section saying what was done. | The closing comments were read. The fix passes' sections were not checked row by row against the keys. Audit issues: [165][i165], [167][i167], [168][i168], [169][i169], [174][i174], [175][i175], [176][i176], [178][i178], [179][i179], [180][i180]. Fix passes: [PR 201][p201], [203][p203], [204][p204], [205][p205], [206][p206], [207][p207], [208][p208], [211][p211], [231][p231], [232][p232]. |
| J5 | Week 13: "Chart 9's total is $1 off" in chapter 13. | No one has checked it against the source PDF. |
| J6 | Week 10: whether the *Marshall Fire* article was moved (a claim in the lab). | The two requests for its move log were refused on 2026-11-18. |
| J7 | Week 1: "your Step 1 request is itself a page view". | The audit couldn't confirm it in the data, and the lab doesn't say it. |
| J8 | Week 14's final correction: the series ended December 7, 2026 (69 runs, 10,764 rows, from 2026-11-13 to 2026-12-07), the files that said "December 11" corrected, and the whole key rerun live on 2026-12-16. | This list assumes it landed. On 2026-12-16 it was open as [pull request 248][p248] and not yet merged, so `main` still said "December 11". The numbers here are that pull request's; they were not recounted. If `docs/course-facts.md` still says the collector ran "through December 11", merge or redo that change first. |

---

## Sources

Read on 2026-12-16 with GitHub's REST API. Issues and pull requests stay readable after archiving.

- **Open issues at archive:** [issue 197][i197] (laptop runs; 7 comments, the last three of 2026-12-07 correct earlier ones) and [issue 239][i239] (student-review findings not fixed, as of 2026-12-02; later pull requests fixed many of its rows, and those were dropped here).
- **Audit issues, all closed:** weeks 1 ([238][i238]), 2 ([236][i236]), 3 ([237][i237]), 4 ([178][i178]), 5 ([179][i179]), 6 ([180][i180]), 7 ([176][i176]), 8 ([174][i174]), 9 ([175][i175]), 10 ([169][i169]), 11 ([167][i167]), 12 ([168][i168]), 13 ([165][i165]), 14 ([235][i235]).
- **Pull requests whose "left for the instructor" sections were read:** the rebuilds and fix passes [199][p199], [201][p201], [202][p202], [203][p203], [204][p204], [205][p205], [206][p206], [207][p207], [208][p208], [211][p211], [212][p212], [213][p213], [214][p214], [217][p217], [229][p229], [230][p230], [231][p231], [232][p232]; and the December sprint, [240][p240] to [247][p247]. [Pull request 248][p248] (week 14's final series) was open, and its description was not read; its facts here came from its author's summary.
- **In this folder:** the four after-action reports' tracking tables, [`handoff-weeks-11-14.md`](handoff-weeks-11-14.md), [`plans/2026-10-21-recommended-exercise-notebooks.md`](plans/2026-10-21-recommended-exercise-notebooks.md), [`course-facts.md`](course-facts.md), and [`reviews/README.md`](reviews/README.md). The reviews themselves were used only through issue 239's summary, except week 7's, which issue 239 does not cover.

[i165]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/165
[i167]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/167
[i168]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/168
[i169]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/169
[i174]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/174
[i175]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/175
[i176]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/176
[i178]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/178
[i179]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/179
[i180]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/180
[i197]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/197
[i235]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/235
[i236]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/236
[i237]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/237
[i238]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/238
[i239]: https://github.com/cuinfoscience/INFO4617-Fall2026/issues/239
[p199]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/199
[p201]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/201
[p202]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/202
[p203]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/203
[p204]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/204
[p205]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/205
[p206]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/206
[p207]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/207
[p208]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/208
[p211]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/211
[p212]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/212
[p213]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/213
[p214]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/214
[p217]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/217
[p229]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/229
[p230]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/230
[p231]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/231
[p232]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/232
[p240]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/240
[p241]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/241
[p242]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/242
[p243]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/243
[p244]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/244
[p245]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/245
[p246]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/246
[p247]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/247
[p248]: https://github.com/cuinfoscience/INFO4617-Fall2026/pull/248
