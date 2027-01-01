# Cybersecurity Portfolio

Hands-on incident triage write-ups and security lab documentation completed alongside my certifications and self-study. Every repository entry reflects work I have personally executed, verified, and documented.

## Certifications & Training
* **CompTIA Security+ (SY0-701)** – Certified (December 2026)
* **Google Cybersecurity Professional Certificate** – Completed (August 2026)
* **In Progress:** AWS Certified Solutions Architect – Associate (SAA-C03)

## Completed Investigations & Labs

### SOC Alert Triage
* **[SOC146 – Phishing Email Suspicion (LetsDefend)](./SOC-Investigations/LetsDefend-SOC146-Phishing-Investigation/README.md)**  
  Investigated a malicious Excel attachment phishing alert (`True Positive`), analyzed proxy raw logs to confirm payload execution via `excel.exe`, extracted C2 URLs/IPs, and quarantined the affected host.
* **[SOC210 – Possible Brute Force Detected on VPN (LetsDefend)](./SOC-Investigations/LetsDefend-SOC/SOC210-VPN-Brute-Force)**
  Investigated a high-severity VPN brute force alert (True Positive) targeting `mane@letsdefend.io`. Reviewed firewall logs to track repeated failed logins followed by a successful login from `37.19.221.229`, checked IP reputation on AbuseIPDB, confirmed it did not match Mane's internal IP (`172.16.17.210`), and contained the affected device.


### Endpoint Log Analysis
* **[Windows Failed Logon Triage](./Endpoint-Log-Analysis/Windows-Failed-Logon-Triage)**
  Used Windows Event Viewer to filter the Security log for Event IDs `4624` (successful logon) and `4625` (failed logon), verified `Logon Type 2` (interactive logon), and confirmed controlled test login activity.
* **[Windows Scheduled Task Persistence Detection](./Endpoint-Log-Analysis/Windows-Scheduled-Task-Persistence)**
  Turned on the Task Scheduler log in Event Viewer, created a harmless test task (`\Soc-Lab-Test-1`) to open `notepad.exe`, and verified **Event ID `106` (Task registered)** alongside the task's **Actions** tab to confirm how new scheduled tasks are detected.


### Splunk Labs
* **[Failed Login Detection in Splunk](./Splunk-Labs/Splunk-Failed-Login-Detection)**
  Ingested Windows `Security` event logs into Splunk Enterprise (`10.9.0.3`), generated failed logon attempts (`EventCode=4625`) using `runas`, built a detection search grouping failures by host (`stats count by host`), and configured a scheduled alert (`*/5 * * * *`) that triggered automatically under **Triggered Alerts**.
- **[New Local User Creation Detection in Splunk](./Splunk-Labs/Splunk-New-User-Creation-Detection)**
  Created test local Windows accounts (`net user`) to trigger `EventCode=4720`, checked the raw log in Splunk to find the right `Account_Name` field, and set up a scheduled alert (`*/5 * * * *`) that fired automatically under **Triggered Alerts**.
- **[Privileged Group Addition Detection in Splunk](./Splunk-Labs/Splunk-Admin-Group-Addition-Detection)**
  Added a test account to the local `Administrators` group (`net localgroup`) to trigger `EventCode=4732`, saw how it captures all local group changes, narrowed the time window to isolate the event, and set up a **High** severity scheduled alert (`*/5 * * * *`) verified live under **Triggered Alerts**.
- **[Security Log Cleared Detection in Splunk](./Splunk-Labs/Splunk-Security-Log-Cleared-Detection)**
  Cleared the Windows `Security` event log (`wevtutil cl Security`) to trigger `EventCode=1102`, built a table in Splunk showing the host and account (`Account_Name`), and set up a **Critical** severity scheduled alert (`*/5 * * * *`) verified live under **Triggered Alerts**.
- **[Account Lockout Detection in Splunk](./Splunk-Labs/Splunk-Account-Lockout-Detection)**
  Triggered a Windows account lockout (`TestLock`) via failed `runas` attempts to generate `EventCode=4740`, built a table showing `Account_Name` and `Caller_Computer_Name`, and set up a **Medium** severity scheduled alert verified live under **Triggered Alerts**.
- **[SOC Attack Chain Triage Dashboard](./Splunk-Labs/SOC-Attack-Chain-Triage-Dashboard)** — 3-panel Splunk view for `4625` failed-login spikes, `4740` account lockouts (`SOC-LAB$`, `TestLock`), and `4732` group changes.
