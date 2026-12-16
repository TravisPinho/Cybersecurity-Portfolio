# Lab 01: Windows Security Log Analysis & Failed Logon Investigation

## Goal
Use Windows Event Viewer to filter Security logs, see what a normal user login looks like, and investigate a failed login attempt (`Event ID 4625`).

## Tools Used
* **Operating System:** Windows 11
* **Tool:** Windows Event Viewer
* **Log:** `Windows Logs > Security`

## What I Did

### 1. Filtering the Logs
The Security log had over 25,800 events, which is too many to check one by one. Using **Filter Current Log...**, I narrowed the list down to just two Event IDs:
* `4624` — Successful logon
* `4625` — Failed logon

### Security Log Filter (`Event ID 4624, 4625`)
![Security Log Filter](Filter.jpg)

### 2. Checking Normal Logins (`Event ID 4624`)
Looking through the successful logins showed the difference between background system activity and a real person signing in:
* **Background Noise:** Events with **Logon Type 5** are Windows background services starting up, not a person logging in.
* **Normal User Login:** Finding an event with **Logon Type 2** confirmed a normal local login typed directly at the keyboard.

### Normal User Logon (`Event ID 4624` – Logon Type 2)
![Normal User Logon](4624%20event.jpg)

### 3. Testing & Checking a Failed Login (`Event ID 4625`)
To see how Windows records a wrong password, I locked my screen (`Win + L`), entered an incorrect password, and then signed back in properly. After refreshing Event Viewer, new **Audit Failure** events (`Event ID 4625`) appeared with these details:
* **Logon Type:** `2` (Typed locally at the keyboard)
* **Failure Reason:** `Unknown user name or bad password`
* **Conclusion:** Safe / user mistake. There were only two failed attempts at the keyboard, followed right away by a successful `4624` login.

### Failed Logon Alert (`Event ID 4625` – Logon Type 2)
![Failed Logon Alert](4625%20event.jpg)

## What I Learned
* Filtering by Event ID (`4624` and `4625`) and checking the **Logon Type** makes it much easier to separate normal background activity (`Type 5`) from real user logins (`Type 2`).
* A couple of `4625` failures at the keyboard (`Logon Type 2`) followed by a successful login is usually just a mistyped password, whereas many `4625` failures over a network (`Logon Type 3` or `Type 10`) could be an attacker trying to guess passwords.

