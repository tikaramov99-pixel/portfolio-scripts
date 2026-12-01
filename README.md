# Operations work, automated from an operator's seat

I spent 5 years in operations at a law firm: offsites in 4 different countries, hiring for the litigation practice, monthly reporting for clients. Since August 2024, half a year before the practice got its name, "vibe coding", I have used AI to take the routine parts of that work off people's hands, with publicly available tools and a near-zero budget.

I do not write code myself. My part is the process, the rules and the checking: every automation here outputs figures a person can verify, never a black box to be trusted blindly. All data in the samples is fictional.

## Start here: 2 cases, 5 minutes

| Case | What it shows |
| --- | --- |
| [7. An offsite plan re-checked after every change](07-offsite-recheck/) | **Claude Code.** 40 participants, 3 assistants filling in 1 table, flights moved by carriers and changes nobody passed on. The script checks the table against the e-tickets and airline notices and rebuilds transfers, hotel changes and headcounts by my rules from real offsites; what the rules do not cover goes to the coordinator. |
| [9. A hiring pipeline, from the shortlist to the decision](09-zapier-hiring-pipeline/) | **Zapier + ClickUp.** The hiring process I ran at the firm, rebuilt as 1 system of 4 Zaps: the recruiter's only manual step is saving a resume to a folder, and the test assignment, the answers, reminders, a decision in 1 word, the letters and a Monday report follow from it. Every branch tested on fictional candidates. |

## All cases, by process

### Offsites

| Case | The task | Result |
| --- | --- | --- |
| [7. An offsite plan re-checked after every change](07-offsite-recheck/) (November 2026) | Check the assistants' table against the tickets and rebuild transfers, hotel changes and headcounts by my rules | A script written and run by Claude Code to my rules, in 4 rounds of my answers and corrections, with a report in the window, in Excel and in Word |
| [3. A playbook for a person or an AI agent](03-agent-playbook/) (October 2026) | The offsite playbook for a flight moved by the carrier, rewritten so that an AI agent connected to the workbook can follow it, stopping for the coordinator's approval | The playbook, 2 logged runs, and a 5-minute guide to run it yourself |

### Hiring

| Case | The task | Result |
| --- | --- | --- |
| [9. A hiring pipeline, from the shortlist to the decision](09-zapier-hiring-pipeline/) (November 2026) | Candidates from a job board: a test assignment with a deadline, the answers to the recruiter, a decision in 1 word, the letters, reminders and a weekly report, without anyone moving a status by hand | 4 Zaps around 1 ClickUp list (Google Drive, Gmail, ClickUp, Paths, Delay, 4 Python steps), every branch tested, with the Python steps to run yourself |

### Reporting and data checks

| Case | The task | Result |
| --- | --- | --- |
| [4. Confidential data, checked on 1 computer](04-offline-analysis/) (October 2026) | A month of lawyers' time entries checked before billing: duplicates, days over 10 hours, empty descriptions, wrong rates, matters over their cap | A program in 1 file which needs nothing but Python, only reads the file, and can be cut off from the internet with 1 tick box, for files that may not leave the office even in theory |
| [1. Rows grouped by colour](01-group-rows-by-highlight/) (January 2026) | Monthly time entries for the firm's key client: put together the rows of a Word table which are marked with the same colour | 1 script, used for the monthly report |
| [2. Ledger clean-up](02-ledger-cleanup/) (January 2026) | Folders of quarterly VAT ledger exports: delete the empty columns, rebuild the header, add the total, fit the print, then 1 summary table per folder | 2 scripts, used on 2 folders |
| [5. Counterparties checked by tax ID](05-counterparty-check/) (December 2024) | Several hundred counterparties: look each one up by tax ID in a public company-check service and write its current name and status into the table | 1 script which drives the browser, run once on the whole table, with a second pass for the pages which had not loaded |
| [6. A register of acceptance certificates](06-acts-register/) (September 2024) | 1 long document with the text of all the certificates, typos included: a table with the date, the number and the amount of each | 1 script with 2 independent passes, the second one checking the first and printing what it missed |

### My own job search

| Case | The task | Result |
| --- | --- | --- |
| [8. Inbox triage and a weekly digest](08-zapier-inbox-and-digest/) (November 2026) | Replies to several dozen applications in 1 mailbox, mixed with job alerts: sort them into the tracker by type, and once a week say what is waiting and what has gone silent | 2 Zaps (Gmail, Filter, Formatter, Paths, Notion; Schedule, Notion, Python, Gmail), running since 10 November 2026, with the Python step to run yourself |

## How it grew

From August 2024 until I left the firm at the end of June 2026 I had AI write Python scripts for its tasks, about once every month and a half. At the time AI worked in a chat window and could not see my files or run anything: every version travelled from the chat to my computer and back, and the real work was in the checking. Cases 1, 2, 5 and 6 are from that period, simple by today's standards (the very first script, on 7 August 2024, did nothing more than list the files in a folder).

Since then the same work has moved on: to a playbook an AI agent can follow under checkpoints (case 3), to Claude Code, which reads the files, runs the script and sees its own errors while my part stays the rules and the checking (case 7), and to connected services, where several tools work as 1 system (cases 8 and 9). Case 4 is the other end of the scale: the cases where no AI or website may touch the file at all.

## How I worked with the AI

- The input described exactly: which rows and columns hold what, where the colour sits, what may and what may not be deleted, with cell addresses as Excel shows them. When the AI guessed at a web page, the HTML of the actual element copied from the page.
- After every run, what I saw rather than what I guessed ("only the uncoloured rows came together, the coloured ones are still mixed"), and the error message pasted as it was.
- The whole script asked for every time, not a fragment to splice in, so that nothing which already worked got lost on the way.
- Every version checked by eye against the source files, including the parts which had worked before.
- No guessing in the output: a status written only when the source states it, and a name left alone when nothing was read.

## About the code and the data

Each folder has the script, a fictional sample to run it on and a short account of the problems worth knowing about and how each was caught. The real files were confidential and are not published; the scripts processed them on my own machine. The code is the last version I used, cleaned up for publication in October and November 2026: the paths, the client-specific settings and the comments, plus the fixes listed in each folder and marked in the code (3 in case 2, 3 in case 5, 3 in case 6).
