# Windows Scheduled Task Analysis – Persistence Detection

**Verdict:** Controlled Test (Not Malicious)  
**Log Source:** Windows 11 Task Scheduler & `Microsoft-Windows-TaskScheduler/Operational` (`Event ID 106`)

## Analysis
Enabled the `Microsoft-Windows-TaskScheduler/Operational` log in Event Viewer to track new scheduled tasks, which attackers often use to keep running on a computer. Created a harmless test task (`\Soc-Lab-Test-1`) in Task Scheduler set to open `C:\Windows\System32\notepad.exe` one time. Checking the Operational log immediately showed **Event ID `106` (Task registered)** at `2026-12-17 13:09:20`, confirming the exact moment `\Soc-Lab-Test-1` was created. Matching that log entry with the **Actions** tab in Task Scheduler confirmed it only opens `notepad.exe`. Because the task was created manually for testing and launches a normal Windows app, it was confirmed to be a controlled test and not a real threat.

## Screenshots

### Task Scheduler Entry (`Soc-Lab-Test-1` – Action: `notepad.exe`)
![Task Scheduler Entry](Screenshot%20(41).png)

### Task Registered Log (`Event ID 106` – TaskScheduler/Operational)
![Task Registered Event](Screenshot%20(39).png)
