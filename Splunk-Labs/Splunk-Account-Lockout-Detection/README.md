# Account Lockout Detection in Splunk (`EventCode=4740`)

In this lab, I used Splunk Enterprise (`10.9.0.3`) on my VirtualBox VM (`SOC-Lab`) to detect when a Windows user account gets locked out. I triggered a lockout on a test account (`TestLock`), checked the Windows Security log (`EventCode=4740`), built a simple table in Splunk, and set up a **Medium** severity alert that fired on its own.

## Goal
- Lock out a test account (`TestLock`) using failed `runas` attempts to trigger `EventCode=4740` ("A user account was locked out").
- Check the raw event in Splunk and find the exact fields for the locked account and source machine.
- Set up a scheduled **Medium** severity alert and confirm it fires under **Triggered Alerts**.

## Lab Setup
- **VM:** Windows (`SOC-Lab`) on VirtualBox
- **SIEM:** Splunk Enterprise `10.9.0.3` (`http://localhost:8000`)
- **Log Source:** Windows `Security` Event Log (`index=main`)

---

## Steps & Screenshots

### 1. Trigger the Account Lockout
I opened **Command Prompt as Administrator**, Created user account (TestLock) and ran `runas /user:TestLock cmd` with the wrong password repeatedly until Windows locked the account out and returned error `1909`:

```cmd
runas /user:TestLock cmd
```

*(First attempts returned error `1326`: incorrect username or password, followed by `1909`: the referenced account is currently locked out.)*

![Failed runas attempts locking out TestLock](./01-cmd-trigger-lockout.png)

### 2. Check the Raw Log (`EventCode=4740`)
I searched `index=main EventCode=4740` in Splunk's **Events** tab to confirm the log came in and see the message (`A user account was locked out.`):

![Raw EventCode 4740 event in Splunk](./02-raw-event-4740.png)

### 3. Build the Splunk Table
I made a simple table showing the time, host, account name, and caller computer name:

```spl
index=main EventCode=4740
| table _time, host, Account_Name, Caller_Computer_Name
```

This returned the `14:04:47.128` lockout event on `SOC-Lab` showing `SOC-LAB$` and `TestLock`:

![SPL table results for EventCode 4740](./03-splunk-table-4740.png)

### 4. Set Up and Enable the Scheduled Alert
I saved the search as a scheduled alert named **Account Lockout** and confirmed it showed as **Enabled** under **Alerts** (scheduled to run next at `14:15:00`):

![Account Lockout alert enabled in Splunk](./04-all-alerts-enabled.png)

### 5. Test the Alert Live
After triggering the lockout again inside the scheduled window, **Account Lockout** fired at `14:20:00` under **Activity > Triggered Alerts** with **Medium** severity:

![Account Lockout in Triggered Alerts](./05-triggered-alert.png)

---

## What I Learned
- `EventCode=4740` catches the exact moment a Windows account is locked out, and `Caller_Computer_Name` helps show which machine caused it.

## Note on AI Help
I used an AI assistant for step-by-step guidance during this lab. I ran every command, Splunk search, alert setup, and screenshot myself on my `SOC-Lab` VM.
