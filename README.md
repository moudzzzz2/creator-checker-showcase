# Creator Checker

**Checks a long list of TikTok usernames to see which can be invited to TikTok LIVE programs.** A Windows desktop app that works through the Live Backstage invite popup.

> The code is private. Usernames in the picture are hidden and the example rows are made up.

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

## What you get (example)

| Username | Status | Reason |
|---|---|---|
| creator.one | Available | |
| creator_two7 | Ineligible | As given by TikTok |
| creator.three | NOT_RETURNED | Check by hand |

## What is automated

| Task | How |
|---|---|
| Batching | 30 names at a time |
| Reading results | Every row of the result table is recorded with the time |
| Missing names | Marked `NOT_RETURNED` instead of being lost |
| Saving | Excel and CSV, one row per username |

## What it does not do

It does not invite, message or post. Your password is typed by you, in the browser.

## Tools

Python · Playwright · Google Chrome · pandas · openpyxl · Windows
