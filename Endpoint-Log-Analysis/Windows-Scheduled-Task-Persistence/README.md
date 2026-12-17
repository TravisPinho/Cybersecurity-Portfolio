# Windows Scheduled Task Analysis – Persistence Detection

**Verdict:** Controlled Test (Not Malicious)  
**Log Source:** Windows 11 Task Scheduler & `Microsoft-Windows-TaskScheduler/Operational` (`Event ID 106`)

## Analysis
I turned on the Task Scheduler log in Event Viewer so I could see when new tasks are created. Attackers sometimes create scheduled tasks so their programs start automatically on a computer. To test this, I created a harmless task (`\Soc-Lab-Test-1`) in Task Scheduler that opens `notepad.exe` one time. In Event Viewer, **Event ID `106` (Task registered)** appeared at `2026-12-17 13:09:20`, showing that the task was created. Checking the **Actions** tab in Task Scheduler confirmed it only opens `C:\Windows\System32\notepad.exe`. Because I created the task myself for testing and it only opens a normal Windows app, it was confirmed to be a controlled test and not a real threat.

## Screenshots

### Task Scheduler Entry (`Soc-Lab-Test-1` – Action: `notepad.exe`)
![Task Scheduler Entry](Screenshot%20(41).png)

### Task Registered Log (`Event ID 106` – TaskScheduler/Operational)
![Task Registered Event](Screenshot%20(39).png)
