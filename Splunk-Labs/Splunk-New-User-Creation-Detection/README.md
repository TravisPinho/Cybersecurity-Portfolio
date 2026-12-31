# New Local User Creation Detection in Splunk (`EventCode=4720`)

In this lab, I used Splunk Enterprise (`10.9.0.3`) on my VirtualBox VM (`SOC-Lab`) to detect when a new local Windows user account is created. I made test accounts, checked the Windows Security log (`EventCode=4720`), made a simple table in Splunk, and set up an alert that fired on its own.

## Goal
- Create a test Windows user account to trigger `EventCode=4720`.
- Find the right field names in Splunk to see who made the account and which account was created.
- Set up a scheduled alert (`*/5 * * * *`) and check that it fires under **Triggered Alerts**.

## Lab Setup
- **VM:** Windows (`SOC-Lab`) on VirtualBox
- **SIEM:** Splunk Enterprise `10.9.0.3` (`http://localhost:8000`)
- **Log Source:** Windows `Security` Event Log (`index=main`)

---

## Steps & Screenshots

### 1. Create a Test User Account
I opened **PowerShell as Administrator** and ran this command to make a test account named `testuser`:

```cmd
net user testuser Password123! /add
```

![Create test user in Administrator PowerShell](./01-create-test-user.png)

### 2. Check the Raw Log (`EventCode=4720`)
I searched `index=main EventCode=4720` in Splunk's **Events** tab to make sure the log came in. At first, `SubjectUserName` and `TargetUserName` showed up blank in my table. Looking at the raw log showed me that Splunk puts both names under `Account_Name`.

![Raw EventCode 4720 event in Splunk](./02-raw-event-4720.png)

### 3. Build the Splunk Table
I updated my search to use `Account_Name`. The table now showed `SOC-Lab`, `Travis` (who ran the command), and `testuser` (the new account):

```spl
index=main EventCode=4720
| table _time, host, Account_Name
```

![SPL table results showing Travis and testuser](./03-spl-table-results.png)

### 4. Set Up the Scheduled Alert
I saved the search as a scheduled alert named **New Local User Created** with these settings:
- **Alert type:** Scheduled (`Run on Cron Schedule`)
- **Time Range:** `Last 5 minutes`
- **Cron Expression:** `*/5 * * * *`
- **Trigger Condition:** `Number of Results` is greater than `0`
- **Action:** `Add to Triggered Alerts` (Severity: `Medium`)

![Scheduled alert configuration](./04-alert-config.png)

### 5. Test the Alert and Check Results
I deleted `testuser` and created `testuser2` inside the next 5-minute window. At `12:20:00`, **New Local User Created** showed up under **Activity > Triggered Alerts**:

![New Local User Created in Triggered Alerts](./05-triggered-alert.png)

When I clicked **View Results**, it confirmed the alert caught `testuser2` created by `Travis` on `SOC-Lab` at `12:17:27.015`:

![Triggered alert search results for testuser2](./06-triggered-alert-results.png)

*(After taking the screenshot, I deleted `testuser2` with `net user testuser2 /delete`.)*

---

## Problems I Ran Into
- **`System error 5: Access is denied`:** I needed to open the terminal as **Administrator** before running `net user`.
- **Blank columns in the table:** `SubjectUserName` and `TargetUserName` were empty, so I checked the **Events** tab and switched to `Account_Name`.

## Note on AI Help
I used an AI assistant for step-by-step help and troubleshooting during this lab. I ran every command, Splunk search, alert setup, screenshot, and cleanup step myself on my `SOC-Lab` VM.
