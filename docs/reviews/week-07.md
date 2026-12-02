# Review: week 07, Archived Web Pages and the Wayback Machine

**What was reviewed:** week 7's lab (`labs/week-07/lab-07.ipynb`, with its key), its deck (`slides/week-07/week-07.tex`), the note on its checkpoints (`labs/week-07/data/README.md`; the folder holds no data yet) and chapter 7's Recommended Exercises, as students meet them.
- **Course repository:** `main` at `5778acb12cfe4dae1ce9b6ee38ff6ee3a0638caa`. Week 7's files last changed in pull request #207 (merged 2026-11-18; its head was `5bcba3e09b8589010cee439ecb8244c5bd5e7056`), which rebuilt the lab and deck in three parts in the incremental style, for the next offering.
- **Textbook:** `ch-07-archives.qmd` and its companion notebook at `main`, `ce786f802929e6b3f05c304849c4f3885a87a654`. The key says it follows the chapter at `3f9cf2c`; the chapter's exercises have since gained the wording #207's fix pass asked for (Exercise Steps 1 and 4).

**When:** 2026-12-02.

**Read this first: most of the week could not be run.** `web.archive.org`, which serves every capture and the CDX Server, reset every connection from the review machine (one try each at its `robots.txt` and the CDX Server, then persona A's three cells; `ConnectionResetError`), as it did for the key on 2026-10-21, 2026-11-17 and 2026-11-18. Nothing was done to get around it. The four checkpoints don't exist either. So:
- **Run live, by every persona:** Step 0; Step 1's four cells that take the address apart; Step 2's `RAW`; all of Step 3 and its microsprint; Step 4; Step 5 up to the raw address; Step 10; Step 11 up to the raw address; all of Step 12 and its after-class microsprint. `archive.org`'s Availability API answered every request (about 45 across the five personas, paced two to three seconds apart, with no 429), and so did `raw.githubusercontent.com` for the stopwords.
- **Read, not run:** the 34 cells the key tags `not-run-live`: Step 1's two redirect cells and its after-class microsprint, Step 2's two requests and its comparison, Step 5 from the capture's fetch on, Steps 6 to 9 but for their given parameters and functions, Step 11 from the page's fetch on, Step 13 and its microsprint. For these, each persona typed its code from the prompt and the slide, and it was compared with the key's cell. The key has no outputs for them, so there was nothing to compare a result with.
- **Run on made-up data, and marked so wherever it is used:** D ran Steps 7, 8 and 13's table and similarity cells on stand-in rows and texts, and E ran Step 11's cache loop with a stub in place of the function, to check what the code does. No stand-in result says anything about the Archive.
- A finding that depends on what `web.archive.org` returns is marked **reported, not verified**. The ratings are provisional for the same reason.

**The two earlier reviews.** `docs/reviews/README.md` said "two of five reviews done (pull request 207)". Those were reviews by personas A and B of the lab before its fix pass (`31cf18cb3f924bac218f4aa5263bb77d57c377da`, 2026-11-17), done on 2026-11-17 and 18. Their texts were not found: not in the repository's history, not in #207's comments or review threads (it has none), and not in the session's files. What survives is the table in #207's description, "Findings, and what I did", which lists their findings as A1–A7 and B1–B7 with two rows of small things, and says each was fixed in `415cc52` to `5bcba3e`, apart from the dates and one Daily-note answer left alone on purpose. That table is used here as the record of what A and B found on that version; it is cited where a finding below touches one of theirs. All five personas were played afresh on `main`, because the lab those two reviews read has since changed.

**Method:** five anonymous composite personas, each a kind of student this course has, reviewed the week one at a time. Each read the chapter and the slides, typed its own code for every typed cell of the students' copy, ran what could run, made the mistakes its background makes, attempted the Recommended Exercises as far as the block allowed, and opened the key only after an honest try. Each review is a **steel man**: it first makes the strongest case for the materials as designed, and only then says where they fall short for that student. This document puts the five together. Every ranked finding was then checked against the repository and the textbook, and is marked **verified** (with how, and whether by a run or by reading) or **reported, not verified**.

## Who reviewed

| | Degree and major | Python and data background | Interest | Skill |
|---|---|---|---|---|
| A | BS senior, Information Science | One intro Python course; spreadsheets | Qualitative and design: online communities, UX | Minimal |
| B | BA junior, Journalism and Communication | No Python before this course; strong with public records and Excel | Data journalism, local government | Minimal |
| C | BS senior, Business Analytics | Excel, some SQL, a little pandas | Quantitative analytics: markets, customer data, dashboards | Minimal to moderate |
| D | MS first year, Data Science (BA in Statistics) | Fluent in R, moderate pandas; regression and sampling | Quantitative: measurement and validity | Moderate |
| E | MS first year, Information Science (BS in Computer Science) | Moderate Python, git; little data analysis | Design and tools: automation, APIs, building things | Moderate |

## What each completed

The lab has Steps 0–14 and six microsprints. Part 1 (Monday) is Steps 0–3, after the deck's concept frames; Part 2 (Wednesday) is Steps 4–8; Part 3 (Friday) is Steps 10–14, then a 15-minute "from the lab to the textbook" block. Step 9 and three microsprints are under "After class". The same cells ran and didn't run for all five (the list above); the table says what each did beyond that.

| | Ran live | Typed and compared with the key, not run | Recommended Exercises | Needed the key for |
|---|---|---|---|---|
| A | The runnable cells. Also sent one request each from cells 10, 40 and the given loop (42), to see what a refused student sees; removed the `#` from the loading cells 43, 57 and 94 | The 34 cells. One difference: in cell 39, A's second `replace()` wasn't assigned back (item 14) | Steps 1–5 written, none run; Step 6 not written | Nothing |
| B | The runnable cells, with a dashed date, a missing `s` in a key and `cnn.com` without `www` on the way; cells 61–62's `strftime` on one made-up date | The 34 cells. One difference: `%M` for `%m` in cell 61 (item 2) | Step 1 written without the retry, Step 2 written, none run; stopped at Step 4 | Cell 66's `resample` was read, not understood |
| C | The runnable cells; the Availability API alone for Step 5's two other dates and the microsprint's site; `get_text()` on a page of its own | The 34 cells. One difference: `pd.DataFrame(terms_rows)` without `[1:]` in cell 56, caught from the slide | Steps 1–5 written, none run; Step 6 drafted from the lab's Discuss boxes | Nothing |
| D | The runnable cells; the Availability API for each of Step 11's ten dates, three seconds apart; Steps 7, 8 and 13's cells on stand-in rows and texts | The 34 cells. One difference: cell 69 without `sort_index()` | Steps 1–5 written; Step 5's similarity run on stand-in texts only | Nothing |
| E | The runnable cells; two mistypes on the Availability API; Step 11's loop with a stub; Step 8's count by year on stand-in rows | The 34 cells. One difference: an f-string in cell 62, which gives the same address | Steps 1–5 written, with chapter 5's retrying session; none run | Nothing |

Every persona answered Step 14's third and fourth questions, and wrote for the first two "what I would have checked, and which cell would have printed it", as the step allows.

**Estimated time for a real student of that background, in minutes, if the Archive answers** (the lab's own minutes in the last rows). No persona could time the cells it only read, so these rest on the typed lines, the waits the cells name, and Parts 1 and 3's runnable halves.

| | Part 1 | Part 2 | Part 3 | Exercises |
|---|---|---|---|---|
| A | 45 | 60 | 40 | 120 |
| B | 50 | 65–70 | 45 | 150, most of it on Steps 1 and 4 |
| C | 40 | 55 | 40 | 100 |
| D | 30 | 45 | 35 | 75 |
| E | 30 | 40 | 30 | 60 |
| **The lab** | **35** (32 in steps, 3 in a microsprint) | **48** (44 in steps, 4 in a microsprint) | **35** (all in steps) | none given |
| **The day** | **50**, which also holds 18 concept frames and a closing activity | **50** | **35**, then the 15-minute block | due Sunday |

## Environment blocks

These come from the review machine, not from the materials. They are kept apart so that none is read as a flaw in the week. Two of them exposed a missing way round, and are ranked below as items 3 and 4.

- **`web.archive.org` reset every connection (all five).** One request each to `/robots.txt` and to the CDX Server with `limit=3`, then A's cells 10 and 40 and one pass of the given loop: five requests, five `ConnectionResetError`s. No proxy, mirror, other User-Agent or other network was tried. The key's note records the same on three earlier dates; whether the Archive or the network path closes the connection isn't known.
- **The checkpoints don't exist (all five).** `labs/week-07/data/` holds only its README, which says so. With the `#` removed, cell 43 stopped with `HTTPError: HTTP Error 404: Not Found` and cells 57 and 94 with `RuntimeError: Got 404, not 200: 404: Not Found` (A's run). So a refused persona had nowhere to go on from: item 3.
- **The key has no outputs for 34 of its 75 code cells,** and Step 14's answers 1 and 2 are a `PLACEHOLDER`. Its opening note says which cells and why. A persona that typed one of those cells could compare code with code, and nothing else.
- **`web.archive.org/robots.txt` couldn't be read.** Step 6's Discuss box sends students to it, and #207 lists reading it as the first laptop item. Nobody on the course's side has yet seen what it says for `/web/` and `/cdx/` (item 13).
- **The course environment on this machine has no gensim.** `/opt/webdata` (Python 3.14.6) raised `ModuleNotFoundError`; the personas used the Python 3.13 environment with gensim 4.4.0, pandas 3.1.1 and BeautifulSoup 4.15.0. The lab's opening cell and Step 10's frame both say what to do, and the chapter's "Common Issues to Debug" names the error.
- **The Availability API's answers moved between requests, as the key note says they do.** `facebook.com/terms` at `20100101` named its capture for all five personas. In D's pass over the ten dates, `20160101` came back with status 200, an empty `archived_snapshots` and an `"error"` whose code was `timeout`. No request was answered 429.
- **No timing, no figure.** No persona saw Step 5's table, Step 8's plot or Step 13's timeline with real data, or waited through the given loops.

## The strongest case for the week as designed

**Every service is first asked a question whose answer the student already holds.** All five named Step 3 first. Step 1 takes `20040212031928` out of an address by hand; Step 3 asks the Availability API for Thefacebook on that day, and the answer's timestamp is the same 14 digits. A: "I knew what 'closest' meant because I had the number in the cell above." D called it "calibrating the instrument on a known value". Then one value changes: an address nobody archived answers 200 with an empty `archived_snapshots`, and a misspelled `timestmp` answers with no error and a capture from 2008. All five reproduced both. C, who builds dashboards from other people's APIs, said the misspelling "is the bug I would ship". Step 6 does the same for the CDX Server with `limit=3`, and Step 12 for the bag of words with three sentences that score 1, 0.816 and 0; D checked the 0.816 by hand (2 over the square root of 6), and E asked for every pair and got the symmetric table.

**The typed cells are small, and the mistakes they invite explain themselves.** Every typed cell is one to four lines; the loops, both functions, the comprehensions, `resample().agg()` and the plots are given, each after one case by hand. The slips the minimal personas made in the cells that ran were caught by the next line of output or a one-line error: a forgotten `[1]` printed a list where a string should be (A); `.json` without brackets gave `'function' object has no attribute 'keys'` (A); `"archived_snapshot"` gave `KeyError: 'archived_snapshot'` (B); a dashed date, `"2004-02-12"`, came back as a 200 with an `"error"` that cell 21 printed before anything read it (B); `doc2bow()` on a sentence said it "expects an array of unicode tokens on input, not a single string" (A). B, with no Python before this course, finished every runnable typed cell without the key.

**The week is honest about its instrument, which is the hardest thing to teach about archives.** The Discuss boxes ask whose behavior a plot measures, "Facebook's, its readers', or the Archive's" (Step 8); what "closest" hides in the week before an event (Step 1); what four copies of one version will do to the timeline (Step 11); and what a saved copy can't tell you (Step 4). B, who works with public records, read these as "the questions I'd ask a clerk about a file: who kept it, how often, and what's missing". D found the confound named before the plot is drawn, not after. The lab also says of itself that `length` is the compressed record, "not for a page's size", that *not* is a stopword (and has students print the two identical token lists), and that numbers are dropped (C's sentence with an age limit and a number of days kept neither).

**A refusal is treated as something to read.** Since the fix pass, both given functions stop with a reason on a non-200, on an answer that names no capture, and on a page too short to be one, and the typed fetches print status and size before parsing, so a refusal page can't become a row of zeros or a ten-word "version". The loading cells check before they parse. A's run of those cells showed the messages as written: "Got 404, not 200: 404: Not Found". The earlier reviews' findings A1, A4, B1 and B2 were about exactly this, and they are fixed.

**Each part starts by itself, and the parts fit their days by the lab's own minutes.** Steps 4 and 10 set up again and need nothing from an earlier day (checked by reading what each later cell uses). The headings add to 35, 48 and 35 minutes against 50, 50 and 35, with what didn't fit moved to "After class" and labeled with its minutes. Step 14 names, for each Recommended Exercise step, the lab step that prepared it, and Step 7 now ends by building one capture's address from a CDX row, which Exercise Step 4 needs twice.

## Where it falls short, ranked

No persona found a privacy problem in what exists: the key's saved outputs and the deck hold no address but the placeholder `your-email@colorado.edu` (verified by searching both), and nothing prints a private person's name. The ten versions' text, which the checkpoint README says to check once for names, doesn't exist yet and could not be checked. The two wrong-result problems come first. After them, items are ranked by how many personas hit each, how badly, and whether it stopped A or B. Cell numbers are positions in `labs/week-07/lab-07-key.ipynb` at `5778acb`, counted from 0; the students' copy has the same numbering, and a fix to the key means remaking it with `labs/tools/make_student_copy.py`.

1. **Step 8's count by year, and the bar chart Step 14 points Exercise Step 3 to, leave out every year that has no rows, so a gap in the record doesn't show.**
   - **Who:** D and E found it; C on what a short year means.
   - **What happened:** cell 69 is `df["timestamp"].dt.year.value_counts().sort_index()`. `value_counts()` returns only the years that occur. On four stand-in rows from 2005, 2006 and 2009 it printed three lines, and its `.plot(kind="bar")`, which Step 14's "Recommended Exercises ahead" names for Exercise Step 3, drew three bars side by side, labeled 2005, 2006, 2009, at positions 0, 1 and 2: no space where 2007 and 2008 belong. Exercise Step 3 then says "Mark any visible gaps", and Step 6 asks "were there gaps — years with few or no captures?". The given quarterly table in cell 66 does keep empty quarters (13 of 16 on the same rows). Separately (C, D): the exercise's query collapses on digest and keeps status 200, so a year with few rows may be a year in which the page didn't change, not one the Archive missed; Step 8's first Discuss question covers the busy end of that and not the quiet end.
   - **Why it matters:** the students' own pages are where gaps are likely (a high school, a small agency), and the route the lab hands them hides the thing the graded interpretation asks about. D: "the chart answers 'were there gaps?' with 'no' by construction."
   - **Proposed fix:** lab key, cell 69: count with the index the step already made, `per_year = df_ok.resample("YS").size()`, which keeps a year with 0 (on the stand-in rows: 1, 1, 0, 0, 2), and say in the prompt that it keeps empty years; or keep the line and add a Discuss question, "Which years between the first and the last are missing from this list?". Step 14's bullet for Exercise Step 3, and the deck's "Step 8: captures by year", follow. Chapter, Exercise Step 6: "under `collapse=digest`, a year with few rows can be a year with no change: say which you think it is, and why."
   - **Status:** verified: cell 69 and Step 14's bullet by reading; the missing years, the bar positions and the `resample("YS")` alternative by E's run on made-up rows; the exercise's wording at `ce786f8`. Whether `facebook.com/terms` itself has an empty year is not verified, so the lab's own Step 8 may show nothing wrong in class.

2. **In Step 7, `strftime()` with `%M` and `%m` exchanged builds a 14-digit address with no error.**
   - **Who:** B.
   - **What happened:** cell 61 writes a row's date back as digits with `.strftime("%Y%m%d%H%M%S")`, and Exercise Step 4 asks for the same twice. B typed `%M` (minutes) where `%m` (month) belongs and the reverse, a slip the format invites. Reading a timestamp with that format stops with a `ValueError` (B's try in Step 1), but writing one doesn't: for a made-up date of November 4, 2005, 23:59:59, the right format gave `20051104235959` and the exchanged one `20055904231159`: fourteen digits, no error. #207's mistype table has the lowercase `%s` case, with the note "worth naming aloud"; this is its neighbor.
   - **Why it matters:** the Wayback Machine redirects a timestamp it doesn't hold to the closest capture (Step 1 teaches this), so a wrong stamp is likely to fetch a different capture than the row's, and the student would compare the wrong two versions with nothing to say so.
   - **Proposed fix:** lab key, cell 61: one more typed line that checks the round trip against the text the CDX Server sent, `print(first_stamp == terms_rows[1][0])`, with the prompt "it should print True". The same sentence in Step 14's bullet for Exercise Step 4, and in the chapter's Exercise Step 4: "check that the digits you wrote match the row's original timestamp."
   - **Status:** verified by B's run on a made-up date (no request), and by reading cells 56 and 61 and the exercise. That the Archive redirects such an address to another capture is **reported, not verified**.

3. **The saved copies don't exist, so a student whom the Archive refuses, or who misses a day, cannot go on in Part 2 or Part 3.**
   - **Who:** all five. It stopped A and B.
   - **What happened:** every persona was the refused student. Part 2 stopped at cell 40 and Part 3 at cell 90. The loading cells under the given loops answered 404 (A's run, under "Environment blocks"), and their comment says to "tell the instructor". After that, Step 7's table, Step 8's plot, Step 11's ten versions and Step 13's timeline, which is Friday's result, can't be made. Step 14's line "If the Archive refused you, write what you would have checked" kept the last step answerable, and each persona used it. The key shows no output for these cells either, so "Fall behind? Copy the cell from the key" (the deck) gives code and nothing to check it against.
   - **Why it matters:** the lab's own opening says thirty people share one address and some will be turned away; the chapter says that in September 2026 about half of first requests failed and then succeeded on a retry. The checkpoint is the design's answer, and it isn't there. A and B rate their confidence 2, and both name this.
   - **Proposed fix:** the laptop run that issue #197 collects: run the key with `labs/tools/run_key.py`, make the four files as `labs/week-07/data/README.md` says, request each from `main` and see a 200, read the ten versions once for names, and rewrite the key note and Step 14's answers 1 and 2. Until then the week shouldn't be taught from this lab. Nothing in the lab's code needs to change for this item.
   - **Status:** verified: the folder's contents; the three 404 messages by A's live run; 34 `not-run-live` cells and the `PLACEHOLDER` by reading the key. This is known and waiting; it is ranked because the method ranks a block that leaves a student with no way round.

4. **Even with the four files made, Part 1's two steps on `web.archive.org` and Step 6 have no saved copy, and the deck promises one under every refused request.**
   - **Who:** all five met it; E traced it.
   - **What happened:** the four checkpoints cover Step 5's table, Step 7's rows, Step 9's rows and Step 11's versions. Nothing covers Step 1's redirect (cells 10–11), Step 2's wrapped and raw pages (cells 14, 16, 17) or Step 6's three rows (cells 49–50). Step 2 is where the week shows what `id_` removes, which every later fetch and Exercise Step 4 depend on, and its counts are what its Discuss box asks about. On Monday a refused student has only the deck's screenshot ("Raw or wrapped?"). The opening cell says "Where a step has a saved copy, the cell under it says how to load it", which is accurate; Wednesday's frame "Today: Part 2" says "If the Archive refuses a request, the given cell under it loads a saved answer", which is true of two of Part 2's five requests.
   - **Why it matters:** Monday is the first day the room meets the Archive, with thirty first requests in a few minutes. A, refused at cell 10, got `NameError: name 'by_year' is not defined` in the next cell and had no cell to turn to.
   - **Proposed fix:** `labs/week-07/data/README.md` and the laptop run: add two small files, the raw and wrapped Thefacebook capture's counts (or the two pages themselves; the page is the Archive's public capture of a login page) and Step 6's four rows, with a loading cell under cells 16 and 50. Or, without new files: put the key's printed numbers for cells 14, 16 and 17 in Step 2's Discuss box once they are known, so a refused student can still answer it. Deck, "Today: Part 2": "Steps 5 and 7 have a saved copy under the given cell."
   - **Status:** verified by reading the README's table, the key's cells and the two sentences; the `NameError` is A's run.

5. **Step 11's first request is the only one of the week that isn't looked at before it's read, and it is the one the key note says came back empty three times running.**
   - **Who:** A and B would be stuck; D and E noticed.
   - **What happened:** cells 21 and 37 print the status and the first 300 characters, and cell 37's prompt adds: An "error" in it? Wait a minute, and run it again. Cell 87 sends `facebook.com/terms` at `20100101` and prints nothing; cell 88 goes straight to `["archived_snapshots"]["closest"]`. The key note records that on 2026-11-18 this request answered with the `timeout` error "three times in a row before naming the capture". On 2026-12-02 it named the capture for all five personas, and D got the same `timeout` answer for `20160101`. On that answer cell 88 stops with `KeyError: 'closest'` (A's and B's runs of the same lines on an empty answer in Step 3), which names neither the cause nor the cure. The frame "Step 11: the terms at the start of 2010" asks "What shape will this one have?" and shows no print.
   - **Why it matters:** it opens Friday, the shortest day. A student who gets the `KeyError` has no line on screen that says "ask again".
   - **Proposed fix:** lab key, cell 87: add cell 37's line and prompt, `print(tos.status_code, tos.text[:300])` and "An "error" in it? Wait a minute, and run it again". The deck frame follows. One line, inside Part 3's typing budget (31 typed lines against about 40).
   - **Status:** verified: cells 21, 37, 87 and 88, the key note and the frame by reading; the `timeout` answer for `20160101` and the `KeyError` by live runs.

6. **A dropped connection is the refusal this lab is most likely to meet, and it is the one the given cells don't explain.**
   - **Who:** A and B; E on the missing `timeout`.
   - **What happened:** the opening cell says "The given cells check what came back, and stop with the reason." When `web.archive.org` reset the connection inside `get_snapshot_stats()`, nothing came back to check: A's cell 42 ended in `ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`, at the bottom of a long traceback through `urllib3`. The deck's "Error flavors" block does name "a dropped connection"; the notebook, which is what a student reads alone, names only the 429 and "No capture". E adds that no request in the lab has a `timeout=`, so a connection that hangs instead of resetting holds the kernel with no message at all; the chapter's CDX request has `timeout=60`.
   - **Why it matters:** the chapter's "Common Issues to Debug" says dropped connections "usually mean the Archive is overloaded", and that half of first requests failed this way in September 2026. A minimal student reads the last line, sees no status code, and can't tell the Archive's refusal from a mistake of their own.
   - **Proposed fix:** lab key, opening cell, after "stop with the reason": "A long error that ends in `ConnectionError` is the Archive dropping us: wait a minute, run the cell once more, then load the saved copy." `labs/AUTHORING.md` rules out `try`/`except` and retries, so the words are the fix. For the hang, the instructor's choice: `timeout=60` in the given functions and given requests, which the rules allow in given cells, or a line in the opening cell on the stop button.
   - **Status:** verified: the opening cell, both functions and the deck block by reading; the traceback's last line by A's live run. How often a classroom meets a reset is the chapter's report.

7. **Monday holds 18 concept frames, 35 minutes of lab and a closing activity in a 50-minute class.**
   - **Who:** all five; A and B rate pace 3.
   - **What happened:** before "Today: Part 1" the deck has 18 concept frames, from "Link rot" to "Internet Jones and the Echoes of the Lost Trackers", several of them the hand-on-the-calendar material the chapter spends its first half on. Part 1's headings add to 35 minutes. After it comes "Closing activity: time travel with the Wayback Machine", five tasks with a report back. Part 1 fits the 50-minute rule taken alone, and #207 lists "Monday's real time, with the concept frames" under "Unsure".
   - **Why it matters:** Step 3 is the last step of Monday and the one all five called the best of the week; it is what gets cut if the frames run 20 minutes. A and B put Part 1 alone at 45–50 minutes.
   - **Proposed fix:** the instructor's decision. Candidates the personas found: make the closing activity the after-class task it resembles (Step 1's microsprint, already after class, is its first item); move the frames that Part 1's steps repeat ("Moving through time", "The URL is the query", "Raw or wrapped?") next to those steps, as the narration for cells 6–17; or give Monday to concepts and Steps 0–2, and open Wednesday with Step 3, which Step 5 repeats in its first cell.
   - **Status:** verified: the frames counted in `week-07.tex`; the minutes in the key's headings; #207's "Unsure" list. The persona estimates are their own.

8. **Step 13 plots three of its nine points at one date, and the first of the ten "versions" was captured 1,739 days after the date it stands for.**
   - **Who:** D; C on the labels.
   - **What happened:** the lab knows that the API names one capture, `20101006200541`, for 2006, 2008, 2010 and 2012 (Step 11's Discuss, Step 13's first Discuss, the key's Step 14 answer), and D confirmed it live for all four dates on 2026-12-02. Cell 109 then plots each change score "against the later capture's date". On stand-in texts with four identical versions, its nine points fell on seven x positions: three zeros share October 6, 2010, and its printed series has three rows labeled `2010-10-06`. The frame "Step 13: one change score" says "Versions 0 and 1 are the dates 2006 and 2008". Cell 95 prints the date asked for beside the capture, and leaves the distance to the reader: by D's run, 1,739, 1,009, 278 and −452 days for the first four, then 189, −8, 1, 1 and 0 (2016 not counted; it answered `timeout`).
   - **Why it matters:** the zeros are the Archive's record, not Facebook's quiet years, and the lab says so in words. The picture doesn't: a student who reads the plot, as most will in an exercise write-up, sees a flat start. The Friday block already asks whether `get_wayback_content()` should "report how far each capture is from the date asked for".
   - **Proposed fix:** lab key, cell 95 (given): print the gap in days as a third column (two more lines: read the capture's timestamp with `pd.to_datetime(..., format="%Y%m%d%H%M%S")`, subtract `dates[i]`). Cell 109: a comment that points sharing a date are one capture met more than once. The deck's Step 13 frame: "the dates 2006 and 2008, which got one capture".
   - **Status:** verified: the four dates' capture and the gaps by D's live run of the Availability API alone; the seven positions by D's run on made-up texts; cells 95 and 109 and the frame by reading. What the real timeline looks like is not verified.

9. **The exercises ask for three things the lab points to and never does.**
   - **Who:** A, B, C.
   - **What happened:**
     - Exercise Step 1: "treat that as a result to handle, not a crash, by waiting and asking again." The lab's rules keep retries out of its cells, so Step 14 links chapter 5's retrying session (its `status_forcelist` includes 429). B, who has never written a loop that waits, stopped here; A copied the session without knowing which line waits.
     - Exercise Step 4: "cache both pages to local files as you did in @sec-static-pages". In the lab, the only code that writes a file is inside Step 11's given loop, and it writes a dictionary as JSON, not a page. A wrote `json.dump()` of the whole response and got stuck on what to dump.
     - Exercise Step 3: "page size over time". Step 8 says `length` is the compressed record and "not for a page's size", and the chapter's exercise still calls it page size. C would have to pick one in a caption.
     - The exercise says nothing about a student whom `web.archive.org` refuses outright. Step 1 can't finish, and every later step needs it. The lab's Step 14 has a line for that case; the exercise has none.
   - **Why it matters:** the exercises are the graded part, done at home with the lab closed. A, B and C each needed more than their time estimate allows for Steps 1 and 4.
   - **Proposed fix:** lab key: one typed cell at the end of Step 11's by-hand part that saves `tos_page.text` to a file and prints its size (`with open(...)`, two lines), so "cache a page" has been done once by hand; this needs the Friday minutes checked. Chapter, Exercise Step 1: show the two lines that mount the retrying session, or say "copy the session from chapter 5 as it is"; Exercise Step 3: "the size of the archived record (`length`)"; and one sentence on what to submit if the Archive refuses for a whole evening (what was tried, when, and what came back).
   - **Status:** verified: the exercises' text at `ce786f8`, chapter 5's section, Step 14's bullets, and that no typed cell opens a file. Where each persona stopped is its own report; none of this code was run.

10. **Step 11's cache is named by date alone, in the folder the chapter's own cached function uses, and a file already there is read back as a version without the 50-word check.**
    - **Who:** E.
    - **What happened:** cell 92 skips any date that already has `wayback_cache/<date>.json`, and cell 93 reads the ten files back. The chapter's `get_wayback_content_cached()` writes the same folder and the same names, and its quarterly dates include all ten of the lab's. The chapter's function has no refusal check; its "Common Issues to Debug" says to delete a cached file of "a handful of words". E put one four-word file in the folder and ran the lab's loop with a stub in place of the function: nine dates were asked for, not ten, and the four-word file came back as the 2008 version. Step 11's Discuss box asks the neighboring question (the same dates for another site), and the Friday block asks whether the date-only name is a bug.
    - **Why it matters:** a student who works through the companion notebook in the same folder before Friday, as the "before class" reading invites, carries its files into the lab, and Step 13 scores them.
    - **Proposed fix:** lab key, cells 92–93: name the folder for the lab, `wayback_cache_lab07`, with the deck's two frames. That costs no typing, since both cells are given.
    - **Status:** verified: cells 92–93 and the chapter's function by reading; the reuse by E's run with a stub and a made-up file (no request).

11. **The deck's "Lab: work these" frame and the instructor's CDX frame don't match the chapter or the lab.**
    - **Who:** A, C, D.
    - **What happened:** "Lab: work these, then show-and-tell" lists six Additional Exercises. The chapter at `ce786f8` has five: the deck's item 5 ("Compare the earliest snapshot with the most recent snapshot. Write 200 words") isn't among them, and reads like the Recommended Exercises' Steps 4–6; the graduate item is numbered 6 where the chapter's is 5, and gives one of its two paths. The lab's microsprints cite Additional Exercises 2, 3 and 4 by the chapter's numbers. "The whole history --- the CDX Server API", which a comment says the instructor reworked and is left as it is, shows the query with `timeout=60`, no `to`, and timestamps read without `utc=True`, one frame before Step 6 builds the same query with none of those and Step 7 adds `to` and `utc=True`.
    - **Why it matters:** C planned from the frame and would have written the 200 words as an extra. D, comparing a date typed by hand with the lab's UTC timestamps, got `TypeError: Cannot compare tz-naive and tz-aware timestamps`, the difference between the two frames.
    - **Proposed fix:** deck, the instructor's frames: renumber the list to the chapter's five and drop or relabel item 5; on the CDX frame, a line that Steps 6–7 build this query up, with an end date so a rerun gives the same rows. Chapter, Exercise Step 2: say whether to read the timestamps with `utc=True`.
    - **Status:** verified: both frames, the chapter's list and the microsprints' numbers by reading; the `TypeError` by D's run on a made-up row.

12. **The user's email goes in three given cells, and the two later ones are easy to run as they are.**
    - **Who:** A, B.
    - **What happened:** Steps 0, 4 and 10 each define `HEADERS` with `your-email@colorado.edu`. Their comments say "put your email in it, as in Step 0", and the frames say so too. A student who starts Wednesday at Step 4, as told, and runs the given cell without reading its comment sends the placeholder with every request that day; nothing prints the User-Agent or checks it.
    - **Why it matters:** the User-Agent is the week's politeness lesson, to a nonprofit that has started refusing anonymous bulk traffic. Thirty requests a minute from one address with one made-up contact is how the room looks if half forget.
    - **Proposed fix:** lab key, cells 34 and 84: a last line, `print(HEADERS["User-Agent"])`, with the comment "Is that your address?". No check that branches; the student reads it.
    - **Status:** verified by reading the three cells.

13. **Step 6 sends students to read `web.archive.org/robots.txt`, which nobody on the course's side has read.**
    - **Who:** B asked; all five were blocked from reading it.
    - **What happened:** Step 6's Discuss box says to open the file and asks "What does it say for `/cdx/`?". #207's table marks both `web.archive.org` rows "Couldn't read it" and makes reading it the first laptop item, because `labs/AUTHORING.md` forbids requesting a page that `robots.txt` disallows, and Steps 1, 2, 5 and 11 request pages under `/web/`.
    - **Why it matters:** if the file disallows `/web/` for generic clients, those steps "need another design" (#207's words), and B, who takes week 2 at its word, would stop at Step 1.
    - **Proposed fix:** the laptop run: read the file, state what it says for `/cdx/` in Step 6's box, and decide Steps 1, 2, 5 and 11 from what it says for `/web/`.
    - **Status:** reported, not verified: the file could not be read from the review machine. The Discuss box and #207's table verified by reading.

14. **Two small silent slips in typed cells.**
    - **Who:** A (the first), B (the second).
    - **What happened:** in cell 39, A typed the second line as `cnn_raw.replace("http:", "https:", 1)` without assigning it; the cell printed the `http://` address, with no error, and the next cell would fetch over plain http (the same in cell 89). In cell 99, B left out a comma between the second and third sentences; Python joined them, the given cell printed two token lists, and the scores were `[1. 0.577]` where the step promises 0.816 and 0.
    - **Why it matters:** each prints something plausible. The first matters only if http is refused where https isn't; the second leaves a student sure the measure is broken.
    - **Proposed fix:** lab key, cell 39's prompt: "the printed address should start `https://`". Cell 99's prompt: "then print `len(sentences)`: 3".
    - **Status:** verified by A's and B's runs (cell 39 live up to the print; cell 99 offline). What the Archive does with the http address is not verified.

### Corrections

Claims in the reviews, or in the notes this review started from, that turned out wrong, out of date, or inexact:
- **"Two of five reviews done (pull request 207)" (`docs/reviews/README.md`).** What exists is a table of A's and B's findings in #207's description, on the lab before its fix pass. No review text was found. This document doesn't build on those two reviews; it cites the table.
- **"`get_text()` counts the code inside `<script>` and `<style>`, so `text_length` and the word counts are mostly JavaScript on a modern page" (C, D).** It doesn't. On a page of C's own with a script, a style block and two words, BeautifulSoup 4.15.0's `get_text()` returned only the visible text. Dropped.
- **"Four identical versions could print a change of `-0.0`" (D).** On stand-in texts the difference was `5.96e-08`, and every rounded print showed `0.0` or `0.000`. Dropped.
- **"`cnn.com` without `www` names a different capture" (B).** On 2026-12-02 it named the same one, `20000815052826`. #207's table found the same for a full `https://` address.
- **"Part 2 runs over its day by the lab's minutes" (A).** Its headings add to 48 (44 in steps, 4 in the microsprint) against 50. A's own estimate, 60, stands as an estimate.
- **"`pd.to_datetime()` fails without `format`" (A).** It read the 14 digits correctly without it (pandas 3.1.1). The format is still what the step teaches, and what `strftime()` needs later. C's variant, the stamp as a number, silently gave a date in 1970; the CDX Server sends strings, so the lab never meets it.
- **"Removing the `#` gives a `JSONDecodeError`" (the earlier reviews' A1 and B2).** Pull request 207 changed this: the cells now stop with "Got 404, not 200" (A's run).
- **"`replace()` without the `1` breaks the address" (B).** It also changes the inner address's scheme (`…id_/https://www.cnn.com:80/`). #207 calls that "probably harmless; check on the laptop". Not verified either way; left with the laptop items.
- **The key note's counts.** "34 code cells are tagged `not-run-live`" and "35, 48 and 35 minutes" were both recounted and hold.

## Disagreements

- **Is a lab that can be refused a good lab?** A and B would rather Monday's requests came from saved pages, with one live request at the end: "I spent the part of the week I could run waiting to see if I'd be let in" (A). D and E think the refusals are the subject: "where a study runs from is part of its method" is the key's own Step 14 answer. The chapter sides with D and E, and the checkpoints are meant to serve A and B. That only works once the files exist (items 3 and 4).
- **How much the given functions hide.** E read both functions and found only the student's own cells plus three checks, and would have liked to write the loop. B found `get_snapshot_stats()` "five of my lines and nine I can't read", mostly the f-strings in the error messages, and didn't open it again. The deck's three frames for the function help B; the notebook's one cell doesn't.
- **"Use a different network".** Friday's "Daily note questions" answers "Best ways to get around 429 errors?" with "Slow down, try a different time of day, use a different network". B reads the last as the kind of getting-around weeks 2 and 5 warn against; E reads it as "go home, where you aren't sharing an address with thirty people". #207 left the frame alone as the instructor's answer to a student. A clause would settle it: "your own, not a way to hide".
- **Whether Step 13's zeros are a flaw or the lesson.** D wants duplicates removed before scoring, since "a measurement repeated four times isn't four measurements". C and B think seeing the zeros and being asked what they measure is the most memorable minute of Friday. Item 8 proposes showing the distance and keeping the zeros.
- **Difficulty.** D and E rate it 2 and wanted to type one loop. A rates it 3 and B 4, and for both the hard part isn't Python: it is the number of new names in one week (capture, wrapper, `id_`, digest, collapse, resample, token, stopword, bag, cosine).

## Ratings

Each on a scale of 1 to 5. For difficulty, 5 is hardest for that persona's background. **These are provisional:** each persona ran Part 1's second half and Part 3's middle, and read the rest. "How much I learned" and "confidence" would move with a run that reaches the Archive.

| | A | B | C | D | E | Mean |
|---|---|---|---|---|---|---|
| Clarity of motivation | 5 | 5 | 4 | 4 | 4 | 4.4 |
| Pace | 3 | 3 | 3 | 4 | 4 | 3.4 |
| Difficulty for my background | 3 | 4 | 3 | 2 | 2 | 2.8 |
| How much I learned | 4 | 4 | 4 | 4 | 3 | 3.8 |
| Confidence I could do this on my project | 2 | 2 | 3 | 3 | 4 | 2.8 |

What holds the confidence down: A and B never saw a capture or a CDX row come back, and had no saved copy to go on from (items 3 and 4); both also stopped at the exercises' retry and cache (item 9). C and D don't yet trust a count by year or a timeline they would have to caption (items 1 and 8). E's 4 rests on having read every given cell and found them sound.

## Small things

Lab (`labs/week-07/lab-07-key.ipynb`):
- Opening cell: "Check that `import gensim` runs" comes before any cell that could run it; Step 10 is the first import, on Friday. A one-line given cell in Step 0 would move the surprise to Monday (A, E).
- Step 1, cell 8: the prompt says "everything from character 15 on"; the frame adds why ("Character 14 is the slash"). A typed `[14:]` and got a leading slash; D, from R, typed `[1:14]` and lost the first digit. The frame's clause belongs in the prompt (A, D).
- Step 1's Discuss: `when.tz_convert("America/New_York")` ran and gave 22:19 on February 11, the day before; the question could say "which day?" (B).
- Step 3's Discuss, "two small ways": they are `http` for `https` on the Archive's own address and `:80` on the original (C checked: with both undone the strings are equal). Worth one line in the key's notes for whoever leads the room.
- Step 3: with `params` left out altogether the API answers 200 with the plain text "Error: no url parameter", and `.json()` would raise; #207's table has the `"URL"` case. A capture's whole address passed as `url` names a capture of that address (E). Neither needs a change.
- Step 5, cell 41: the comment says the function "stops with the reason"; see item 6 for the one case where it can't.
- Step 7, cell 56: `pd.DataFrame(terms_rows)` without `[1:]` and `columns=` makes a table whose first row is the header, and the next cell's `KeyError: 'timestamp'` is the only sign (C, by reading; not run). The frame "Row 0 names the columns" covers it in class.
- Step 7, cell 58 can be run twice without harm (D, on stand-in rows).
- Step 9 is "After class" and needs `cdx_url` from Step 6; its heading says so. Its saved copy is the only one of the four whose step isn't done in class.
- Step 12: a word the dictionary has never seen is dropped by `doc2bow()` without a word (E: "We sell your data." kept only *data*). In Step 13 all ten versions share one dictionary, so it doesn't arise; an exercise that builds the dictionary from one capture and scores the other would meet it.
- Step 12's text says similarity is "1 for the same words in the same proportions"; a sentence and the same sentence three times scored 0.99999994 (D). Rounded prints hide it, which is fine.
- `labs/week-07/data/README.md`: the lines to add use `json.dump(..., open(..., "w"))`, which leaves the file open; the lab's own cell 92 uses `with` (E).

Deck (`slides/week-07/week-07.tex`):
- "Internet Jones…" and the closing activity include `slides/week-07/img/…`; every other frame uses `img/…`. The header says the deck builds from its own folder (not built here).
- The title's dates and "Due Sunday, Oct 4" are fall 2026's; #207 lists them for the next offering.
- "Step 13: one change score" is covered in item 8.
- "This week, every class is live coding" tells students to copy a cell from the key when behind; for 34 cells the key has code and no output (item 3).

Chapter and companion notebook (`ch-07-archives.qmd` at `ce786f8`):
- "Comparing Multiple Snapshots" prints an illustrative table (150, 450 and 800 links); the lab's Friday block already asks whether it should be real output with a date.
- The loop's comment "Retrieved 68 snapshots from 77 time points" hasn't been rechecked (#207's L7; laptop).
- The exercises begin with no setup cell; a student who opens the notebook at "Recommended Exercises" has no `HEADERS`, `requests` or `pd` until they scroll up. Exercise Step 1 does say "Define your `HEADERS`".

## Suggested next step

**First, the laptop run (issue #197), in this order.** Nothing else on this list can be finished without it:
1. Read `web.archive.org/robots.txt` for `/web/` and `/cdx/` (item 13). What it says decides whether Steps 1, 2, 5 and 11 stand.
2. Run the 34 `not-run-live` cells, make the four checkpoints, request each from `main`, and rewrite the key note and Step 14's answers 1 and 2 (item 3).
3. While there: look at Step 8's count by year for a missing year (item 1), at Step 13's plot for the stacked points (item 8), and at whether every one of the ten versions passes the 50-word check.

**Small fixes to the key that need no run,** for one pull request, with the students' copy, the PDF and the deck frames remade:
1. **Item 5:** print the status and text in cell 87, with cell 37's prompt.
2. **Item 2:** the round-trip check after cell 61.
3. **Item 1:** count by year with `resample("YS").size()`, or add the Discuss question.
4. **Item 6:** the `ConnectionError` sentence in the opening cell.
5. **Items 10, 12 and 14:** the cache folder's name, `print(HEADERS["User-Agent"])` in Steps 4 and 10, and the two prompt clauses.
6. **Item 8:** the gap in days in cell 95.

**Needs the instructor's decision:**
- **Monday** (item 7): what gives way among the 18 concept frames, Part 1 and the closing activity.
- **Saved copies for Part 1 and Step 6** (item 4): two more files, or the key's numbers in the Discuss boxes.
- **`timeout=` in given cells** (item 6), and a typed cell that saves a page to a file (item 9), which adds minutes to Friday.
- **The deck's two frames** (item 11) and the Daily-note answer ("Disagreements"): they are the instructor's frames.
- **The textbook's exercises** (items 1, 2, 9 and 11), for a chapter pull request: what a quiet year means under `collapse=digest`, the round-trip check in Step 4, the retrying session and "page size" wording, what to submit after a refusal, and `utc=True`.

**A second review pass.** This one read more than it ran. Once the checkpoints are on `main`, a short pass by A and B over Parts 2 and 3 from the saved copies would turn the "reported, not verified" items into verified ones and settle the provisional ratings.
