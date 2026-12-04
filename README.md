# Creator Checker

> This repository is a showcase. It explains what the project does. The source code is not included.

A small tool that checks a list of TikTok creator usernames against TikTok's
**Live Backstage** invite tool and records the result for each one in a
spreadsheet. It does not post, message, or change anything on TikTok. It only
reads what the invite tool says about each name.

![Creator Checker window with the username list hidden, a progress bar and a start button](screenshots/main-window.jpg)

*Usernames are hidden.*

---

## Who it is for

- People who recruit or manage TikTok creators and need to know, for a long
  list of usernames, which ones can be invited to TikTok LIVE programs.
- Anyone who would otherwise check each name by hand, one at a time, in the
  invite popup.

You need a TikTok account that has access to the Live Backstage portal. The
tool works with the account you log into; it cannot see anything you cannot
see yourself.

---

## What it does, in one picture

```mermaid
flowchart LR
    A[List of usernames] --> B[Batches of 30]
    B --> C[Live Backstage invite popup]
    C --> D[Read each result]
    D --> E[Excel and CSV]
```

1. **You give it a list.** Type or paste the usernames.
2. **It opens Chrome** on the TikTok Live Backstage page. You log in and open
   the "Invite creators" popup yourself, so the tool never types your password.
3. **It works in batches of 30.** It pastes 30 usernames into the popup, clicks
   Next, reads the result table, clicks Back, and moves on to the next 30.
4. **It saves the results** to a spreadsheet (`.xlsx`) and a CSV file, one row
   per username.

---

## The output

Each row in the results file has five columns:

| Column          | Meaning                                                         |
|-----------------|-----------------------------------------------------------------|
| `batch_number`  | Which group of 30 the name was in (1, 2, 3, ...)               |
| `username`      | The name as TikTok returned it                                  |
| `status`        | What TikTok said, for example *Available*, *Ineligible*, or *Unsupported region* |
| `reason`        | The explanation TikTok gave, when it gave one                   |
| `checked_at`    | The date and time that row was checked                          |

There is one special status the tool adds itself:

- **`NOT_RETURNED`** means the name was sent but did not appear in TikTok's
  result table. This usually means the page was slow or the name was
  rejected without a row. These names should be checked again by hand.

---

## How it works, step by step

### 1. Preparing the list
Type or paste usernames into the window, one per line or separated by commas or spaces. It counts them and shows how many batches of 30 there are.

### 2. Starting a run
Press **Start check**. A Chrome window opens on the Live Backstage portal.

### 3. Logging in (first run only)
If it is your first time, log in to TikTok in that window. The browser saves
the login in a folder called `tiktok_profile`, so later runs usually skip this
step.

### 4. Opening the invite popup
In the Chrome window, open **Invite creators** (Step 1: Add creators) so the
large text box is visible. Then confirm to continue. This is the
only manual step during a run.

### 5. Checking the batches
For each batch of 30, the tool:
- finds the text box in the popup and fills it with the 30 names,
- clicks **Next** and waits for the result table,
- reads every row of the table,
- notes any name missing from the table as `NOT_RETURNED`,
- clicks **Back** (or **Previous**) to return to the text box.

If the tool cannot find the Back button, it stops and asks you to click it by
hand, then confirm to continue.

### 6. Saving the results
When every batch is done, the tool writes `creator_results.xlsx` and
`creator_results.csv` into the output folder and closes the browser.
**These files replace any earlier results with the same names**, so copy them
somewhere first if you want to keep them.

---

## Your login

You log in to TikTok yourself. The browser keeps that session on your own computer.

## Tools

Python · Playwright · Google Chrome · pandas · openpyxl · Windows
