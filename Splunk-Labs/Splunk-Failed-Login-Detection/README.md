# Failed login detection in Splunk

## Goal
To detect multiple failed Windows login attempts (Event ID `4625`) on a local lab host using Splunk and turn that search into a scheduled alert that fires automatically.

## Lab setup (VirtualBox, Windows version, Splunk version)
- **Hypervisor:** VirtualBox
- **OS:** Windows 11 Enterprise Evaluation (Build `26100.ge_release.240331-1435`, Command Prompt version `10.0.26300.10251`)
- **Hostname:** `SOC-Lab`
- **SIEM:** Splunk Enterprise `10.9.0.3` (trial license, so alerting remains enabled)

## Steps I took
1. Opened an Administrator Command Prompt and enabled Windows logon auditing (both success and failure):
   ```cmd
   auditpol /set /subcategory:"Logon" /success:enable /failure:enable
   ```
   ![Enabling Logon Auditing](./01-auditpol-logon.png)

2. In Splunk Enterprise, went to **Add Data > Local Event Logs**, selected the **Security** channel, and created the local event log input.
   ![Selecting Security Event Logs](./02-splunk-add-security-logs.png)
   ![Local Event Logs Input Created](./03-splunk-input-created.png)

3. Generated failed login attempts using `runas /user:fakeuser cmd` with a wrong password (producing error `1326: The user name or password is incorrect` on `SOC-LAB\fakeuser`).
   ![Failed Login Attempts via runas](./04-failed-logins-cmd.png)

4. Verified that Event ID `4625` events were arriving in Splunk and displayed key fields in a table.
   ![Event ID 4625 Table Results](./05-spl-table-results.png)

5. Turned the search into a detection query filtering for hosts with 5 or more failed logins.
   ![Detection Query Count Results](./06-spl-detection-count.png)

6. Saved the search as a scheduled alert named **Multiple Failed Logins**:
   - **Alert type:** Scheduled (`Run on Cron Schedule`)
   - **Time Range:** `Last 5 minutes`
   - **Cron Expression:** `*/5 * * * *` (every 5 minutes)
   - **Trigger Condition:** `Number of Results` is greater than `0`
   - **Action:** `Add to Triggered Alerts` (Severity: `Medium`)
   ![Alert Configuration](./07-alert-config.png)

7. Generated 6 more failed login attempts, waited for the next 5-minute scheduled run (`14:05:00 SAST`), and verified the alert fired under **Triggered Alerts**.
   ![Triggered Alert](./08-triggered-alert.png)

## Search used
For inspecting the failed logon events:
```spl
index=main EventCode=4625 | table _time, host, Account_Name, Logon_Type
```

For the detection alert:
```spl
index=main EventCode=4625
| stats count by host
| where count>=5
```

## What the results showed
- The table search returned **7** Event ID `4625` events on `SOC-Lab` with `Logon_Type` `2` (Interactive logon) for `fakeuser` (initiated by `Travis`).
- The detection search grouped the events by `host` and returned `SOC-Lab` with a count of **7**.
- The scheduled alert **Multiple Failed Logins** fired on schedule at **2026-12-30 14:05:01 South Africa Standard Time** with severity **Medium** in **Digest** mode.

## Problems I hit and how I fixed them
- **Missing pipe in Splunk search (`0 events`):** When checking `index=main stats count by source`, I forgot the `|` pipe before `stats`, so Splunk returned `0` results. Adding the pipe fixes the command syntax.
- **Finding where to set "Last 5 minutes":** At first I opened the **Advanced** tab in the Time Range picker. I switched to **Relative**, entered `5`, changed the dropdown from `Seconds Ago` to `Minutes Ago`, left Latest on `Now`, and clicked **Apply**.
- **Cron expression validation error:** Splunk showed a red error border on the Cron Expression box because I accidentally typed a space between `/` and `5` (`*/ 5 * * * *`). Removing the space so it read `*/5 * * * *` (5 fields separated by single spaces) cleared the error.

## What I learned
- How to use SPL commands (`table` and `stats count by`) to inspect and group Windows Event ID `4625` logs in Splunk.
- How to turn a Splunk search into a scheduled alert and verify it fires under **Triggered Alerts**.

## Note
I used AI alongside me to learn this.
