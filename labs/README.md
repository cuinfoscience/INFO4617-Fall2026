# Lab notebooks

In fall 2026, every class from week 11 was live coding: Monday, Wednesday and Friday were one lab in three parts, one a day, and Friday ended with 15 minutes on the textbook or your project. (In week 10, Monday was a lecture, and the lab ran over Wednesday and Friday.) Every lab below has since been rebuilt for the next time the course runs: weeks 4–13 in three parts, weeks 2, 3 and 14 in two (Wednesday and Friday), and week 1 in one. What you submit is the chapter's Recommended Exercises, in its companion notebook; the lab prepares you for them. Each week has one notebook, in a folder named for the week, as in `slides/` and `handouts/`. Its text explains each step, and its code cells hold only a comment that says what to write. The lab itself isn't submitted.

Fall 2026 began the labs in week 10. The labs for weeks 1–9 were written afterward, for the next time the course runs, and you're welcome to work through them. The term is over; [`docs/wrap-up-fall-2026.md`](../docs/wrap-up-fall-2026.md) says where each lab stands.

| Week | Your copy | Solutions |
| --- | --- | --- |
| 1 · Introduction to web data science (Friday only: Steps 0–3 in class, Steps 4–10 on your own) | [`week-01/lab-01.ipynb`](week-01/lab-01.ipynb) | [`week-01/lab-01-key.ipynb`](week-01/lab-01-key.ipynb) · [PDF](week-01/lab-01-key.pdf) |
| 2 · Ethics, law, and responsible collection (Wednesday and Friday) | [`week-02/lab-02.ipynb`](week-02/lab-02.ipynb) | [`week-02/lab-02-key.ipynb`](week-02/lab-02-key.ipynb) · [PDF](week-02/lab-02-key.pdf) |
| 3 · The post-API age (Wednesday and Friday) | [`week-03/lab-03.ipynb`](week-03/lab-03.ipynb) | [`week-03/lab-03-key.ipynb`](week-03/lab-03-key.ipynb) · [PDF](week-03/lab-03-key.pdf) |
| 4 · Data formats: XML and JSON | [`week-04/lab-04.ipynb`](week-04/lab-04.ipynb) | [`week-04/lab-04-key.ipynb`](week-04/lab-04-key.ipynb) · [PDF](week-04/lab-04-key.pdf) |
| 5 · Web architecture and protocols | [`week-05/lab-05.ipynb`](week-05/lab-05.ipynb) | [`week-05/lab-05-key.ipynb`](week-05/lab-05-key.ipynb) · [PDF](week-05/lab-05-key.pdf) |
| 6 · Parsing static web pages | [`week-06/lab-06.ipynb`](week-06/lab-06.ipynb) | [`week-06/lab-06-key.ipynb`](week-06/lab-06-key.ipynb) · [PDF](week-06/lab-06-key.pdf) |
| 7 · Archived web pages and the Wayback Machine | [`week-07/lab-07.ipynb`](week-07/lab-07.ipynb) | [`week-07/lab-07-key.ipynb`](week-07/lab-07-key.ipynb) · [PDF](week-07/lab-07-key.pdf) |
| 8 · Dynamic web pages with Selenium | [`week-08/lab-08.ipynb`](week-08/lab-08.ipynb) | [`week-08/lab-08-key.ipynb`](week-08/lab-08-key.ipynb) · [PDF](week-08/lab-08-key.pdf) |
| 9 · Extracting data from PDFs | [`week-09/lab-09.ipynb`](week-09/lab-09.ipynb) | [`week-09/lab-09-key.ipynb`](week-09/lab-09-key.ipynb) · [PDF](week-09/lab-09-key.pdf) |
| 10 · Wikipedia's APIs | [`week-10/lab-10.ipynb`](week-10/lab-10.ipynb) | [`week-10/lab-10-key.ipynb`](week-10/lab-10-key.ipynb) · [PDF](week-10/lab-10-key.pdf) |
| 11 · Government data APIs | [`week-11/lab-11.ipynb`](week-11/lab-11.ipynb) | [`week-11/lab-11-key.ipynb`](week-11/lab-11-key.ipynb) · [PDF](week-11/lab-11-key.pdf) |
| 12 · Social and media platform APIs | [`week-12/lab-12.ipynb`](week-12/lab-12.ipynb) | [`week-12/lab-12-key.ipynb`](week-12/lab-12-key.ipynb) · [PDF](week-12/lab-12-key.pdf) |
| 13 · AI APIs as data tools | [`week-13/lab-13.ipynb`](week-13/lab-13.ipynb) | [`week-13/lab-13-key.ipynb`](week-13/lab-13-key.ipynb) · [PDF](week-13/lab-13-key.pdf) |
| 14 · Automating data collection (Wednesday and Friday; the template for your repository is [`week-14/boulder-forecast-template.zip`](week-14/boulder-forecast-template.zip), also on Canvas) | [`week-14/lab-14.ipynb`](week-14/lab-14.ipynb) | [`week-14/lab-14-key.ipynb`](week-14/lab-14-key.ipynb) · [PDF](week-14/lab-14-key.pdf) |

## Get the notebook

1. Click the week's notebook in the table above, or open the week's folder (`week-10`) and click `lab-10.ipynb`.
2. Click **Download raw file** in the file toolbar (the down-arrow icon). If your browser opens the raw JSON instead, right-click the button and choose **Save Link As…**
3. Save it in the folder you use for the course's notebooks, and open it in JupyterLab in the `webdata` environment.

## Use it in class

- Read each step's text, then write the code in the cell under it as we write it together. The comment says what the cell should do.
- After each step, a **💬 Discuss** box holds a few questions we'll talk over before moving on. Click it to open it; there's nothing to write down.
- Put your own email address in the User-Agent in Step 0: every request you send carries it.
- The code is short and plain on purpose: each cell does one thing. The cells you type assume every request works, so when one fails you'll see Python's own error. In labs revised from 2026-11-18, the given cells (the ones you read and run, but don't type) check each answer and stop with a short message, such as "Got 404, not 200", when a request fails. Either way, read the message before running the cell again. A **429** means the site's rate limit: wait the number of seconds it gives, and run the cell again. A Discuss box in each lab asks what else could break, and how the chapter guards against it.
- Fell behind? Copy the cell from the key and keep going.

## Solutions

`week-NN/lab-NN-key.ipynb` is the same notebook with every cell filled in and run. Its first cell gives the date it was run, and its outputs show what yours should print. Open it on GitHub to read it, download it the same way, or read `lab-NN-key.pdf` beside it, the same key as a PDF for reading or printing without Jupyter. Live data changes, so a number that differs a little from the key may be a newer count, not a mistake. A few cells in some keys have code but no output: the site refused the machine the key was run on, or the run had no API key, and the key's first cell says which ones. Your run will fill them in. Week 7's key has the most, and week 12's Friday part has none of its outputs.

## For maintainers

[`AUTHORING.md`](AUTHORING.md) says how to write a lab. From 2026-11-10 its rules are: typed cells of one to four plain lines, one case typed by hand before a given loop or function, the first request to each service printed before it's read, saved checkpoints at the start of each part, and no error handling in typed cells ("Code style", "By hand, then given", "Checkpoints"). All 14 labs were rebuilt to them by 2026-11-18. On 2026-11-18 it added: a status check in given cells, how a part's minutes fit its day, when a request `robots.txt` disallows is allowed, and a checklist of silent traps ("Status checks in given cells", "The time budget", "robots.txt", "Check it against the provider"); each week's fix pass, finished on 2026-12-03, brought its lab to them. What is still owed, week by week (cells no one has run, checkpoints not yet made, decisions), is in [`docs/next-offering.md`](../docs/next-offering.md). In short: each lab lives in `week-NN/`; the key is the source, and `tools/make_student_copy.py` makes the students' copy from it; `tools/run_key.py` runs the key against the live sites, puts the placeholder email back, and refuses to write it if an output holds an API key. `tools/make_key_pdf.py` makes the key's PDF with pandoc; rerun it whenever the key changes.
