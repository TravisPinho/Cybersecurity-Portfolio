# Security Log Cleared Detection in Splunk (`EventCode=1102`)

In this lab, I used Splunk Enterprise (`10.9.0.3`) on my VirtualBox VM (`SOC-Lab`) to detect when the Windows **Security** event log is cleared. I cleared the log using an Administrator prompt, checked the new `EventCode=1102` event in Splunk, built a simple table, and set up a **Critical** severity alert that fired on its own.

## Goal
- Clear the Windows **Security** event log to trigger `EventCode=1102` ("The audit log was cleared").
- Find the exact fields in Splunk to see which machine and account cleared the log.
- Set up a scheduled **Critical** severity alert (`*/5 * * * *`) and confirm it fires under **Triggered Alerts**.

## Lab Setup
- **VM:** Windows (`SOC-Lab`) on VirtualBox
- **SIEM:** Splunk Enterprise `10.9.0.3` (`http://localhost:8000`)
- **Log Source:** Windows `Security` Event Log (`index=main`)

---

## Steps & Screenshots

### 1. Clear the Windows Security Event Log
I opened **PowerShell as Administrator** and ran this command to clear the Security log and generate `EventCode=1102`:

```cmd
wevtutil cl Security
```

![Clear Windows Security log in PowerShell](./01-clear-security-log.png)

### 2. Check the Raw Log (`EventCode=1102`)
I searched `index=main EventCode=1102` in Splunk's **Events** tab to confirm the log came in and see the message (`The audit log was cleared.`) and field names:

![Raw EventCode 1102 event in Splunk](./02-raw-event-1102.png)

### 3. Build the Splunk Table
I made a simple table showing the time, host, and account name that cleared the log (`Travis` on `SOC-Lab`):

```spl
index=main EventCode=1102
| table _time, host, Account_Name
```

![SPL table results for EventCode 1102](./03-spl-table-results.png)

### 4. Set Up the Scheduled Alert
I saved the search as a scheduled alert named **Windows Security Log Cleared** with these settings:
- **Alert type:** Scheduled (`Run on Cron Schedule`)
- **Time Range:** `Last 5 minutes`
- **Cron Expression:** `*/5 * * * *`
- **Trigger Condition:** `Number of Results` is greater than `0`
- **Action:** `Add to Triggered Alerts` (Severity: `Critical`)

![Scheduled alert configuration](./04-alert-config.png)

### 5. Test the Alert Live
I ran `wevtutil cl Security` again inside the next 5-minute window. At `13:40:00`, **Windows Security Log Cleared** fired under **Activity > Triggered Alerts** with **Critical** severity:

![Windows Security Log Cleared in Triggered Alerts](./05-triggered-alert.png)

---

## Why This Matters
Attackers often clear the Windows Security event log to hide their tracks after logging in or making changes. Setting this alert to **Critical** helps a SOC spot tampering right away.

## Note on AI Help
I used an AI assistant for step-by-step guidance during this lab. I ran every command, Splunk search, alert setup, and screenshot myself on my `SOC-Lab` VM.
