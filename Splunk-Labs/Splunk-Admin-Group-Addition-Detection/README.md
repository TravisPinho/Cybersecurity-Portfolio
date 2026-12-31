# Privileged Group Addition Detection in Splunk (`EventCode=4732`)

In this lab, I used Splunk Enterprise (`10.9.0.3`) on my VirtualBox VM (`SOC-Lab`) to detect when a user is added to the local **Administrators** group. I made a test user, added them to Administrators, checked the Windows Security log (`EventCode=4732`), built a table in Splunk, and set up a **High** severity alert that fired on its own.

## Goal
- Add a test user to the local **Administrators** group to trigger `EventCode=4732`.
- Check the Windows Security log in Splunk and see how `EventCode=4732` tracks group changes.
- Set up a scheduled **High** severity alert (`*/5 * * * *`) and confirm it fires under **Triggered Alerts**.

## Lab Setup
- **VM:** Windows (`SOC-Lab`) on VirtualBox
- **SIEM:** Splunk Enterprise `10.9.0.3` (`http://localhost:8000`)
- **Log Source:** Windows `Security` Event Log (`index=main`)

---

## Steps & Screenshots

### 1. Create a Test User and Add Them to Administrators
I opened **PowerShell as Administrator** and ran these commands to make `testadmin` and add them to the local **Administrators** group:

```cmd
net user testadmin Password123! /add
net localgroup Administrators testadmin /add
```

![Add testadmin to Administrators group](./01-add-user-to-admin.png)

### 2. Check the Raw Log (`EventCode=4732`)
I searched `index=main EventCode=4732` in Splunk's **Events** tab to confirm the log came in and check the field names.

![Raw EventCode 4732 event in Splunk](./02-raw-event-4732.png)

### 3. Build the Splunk Table
I made a simple table showing the time, host, group name, and account name:

```spl
index=main EventCode=4732
| table _time, host, Group_Name, Account_Name
```

At first, searching the last 24 hours showed 6 events because `EventCode=4732` fires for *any* local group (like `Users` when a new account is created). Narrowing the search window showed just the `Administrators` event:

![SPL table results for EventCode 4732](./03-spl-table-results.png)

### 4. Set Up the Scheduled Alert
I saved the search as a scheduled alert named **User Added to Administrators Group** with these settings:
- **Alert type:** Scheduled (`Run on Cron Schedule`)
- **Time Range:** `Last 5 minutes`
- **Cron Expression:** `*/5 * * * *`
- **Trigger Condition:** `Number of Results` is greater than `0`
- **Action:** `Add to Triggered Alerts` (Severity: `High`)

![Scheduled alert configuration](./04-alert-config.png)

### 5. Test the Alert and Check Results
I removed `testadmin` from Administrators and added them back inside the next 5-minute window. At `13:05:01`, **User Added to Administrators Group** showed up under **Activity > Triggered Alerts** with **High** severity:

![User Added to Administrators Group in Triggered Alerts](./05-triggered-alert.png)

Clicking **View Results** confirmed the scheduled alert caught the `13:00:38.184` event on `SOC-Lab`:

![Triggered alert search results](./06-triggered-alert-results.png)

*(After taking the screenshot, I deleted `testadmin` with `net user testadmin /delete`.)*

---

## What I Learned
- `EventCode=4732` fires for **every** local group addition—not just **Administrators**. Narrowing the search time window helped isolate my test event.

## Note on AI Help
I used an AI assistant for step-by-step help and troubleshooting during this lab. I ran every command, Splunk search, alert setup, screenshot, and cleanup step myself on my `SOC-Lab` VM.
