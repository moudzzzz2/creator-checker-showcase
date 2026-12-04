# Creator Checker

**Checks a long list of TikTok usernames to see which can be invited to TikTok LIVE programs.** A Windows desktop app that works through the Live Backstage invite popup.

> The code is private. The first picture is the real app window with usernames hidden. The other pictures are illustrations with example data.

## The problem

The invite popup takes a limited group of names at a time. Checking a long list by hand means pasting, reading and copying results over and over.

## How it works

```mermaid
flowchart LR
    A[Paste usernames] --> B[Split into batches of 30]
    B --> C[Enter a batch in Backstage]
    C --> D[Read each result]
    D -->|Next batch| C
    D --> E[Excel and CSV]
```

## The app

![Creator Checker window with the username list hidden, a progress bar and a start button](screenshots/main-window.jpg)

1. **Paste the list.** The app counts the names and the batches.
2. **Start the check.** Sign in and open the invite popup yourself.
3. **Collect the results** from the output folder.

## A run, step by step

1. Paste usernames, one per line or separated by commas or spaces. The app shows the count and number of batches.
2. Start the check. Chrome opens on Live Backstage.
3. On the first run you sign in yourself. The browser keeps the session on your computer.
4. Open **Invite creators** so the large text box is visible, then confirm.
5. For each batch the tool fills in 30 names, clicks **Next**, reads every row and goes back.
6. If it cannot find the Back button, it stops and asks you to click it.
7. Results are saved when all batches finish.

![Illustration of a check in progress](screenshots/progress.png)

![Illustration of the results spreadsheet](screenshots/results.png)

| Column | Meaning |
|---|---|
| batch_number | Which group of 30 the name was in |
| username | The name as TikTok returned it |
| status | What the invite tool said |
| reason | TikTok's explanation, when given |
| checked_at | When the row was checked |

Each run replaces the previous results file, so copy anything you want to keep.

## What is automated

| Task | How |
|---|---|
| Batching | 30 names at a time |
| Reading results | Every row of the result table is recorded with the time |
| Missing names | Marked `NOT_RETURNED` instead of being lost |
| Saving | Excel and CSV, one row per username |

## What it does not do

It does not invite, message or post. Your password is typed by you, in the browser.

## When something goes wrong

| What happens | What to do |
|---|---|
| The result table never appears | Check the invite popup was open, then start again |
| Many names show NOT_RETURNED | The page may have been slow; check them by hand |
| It asks you to sign in again | The saved session expired |
| TikTok changes the page | The tool needs updating |

## Tools

Python · Playwright · Google Chrome · pandas · openpyxl · Windows
