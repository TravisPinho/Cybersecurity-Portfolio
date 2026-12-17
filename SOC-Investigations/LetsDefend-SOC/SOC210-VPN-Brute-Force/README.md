# SOC210 – Possible Brute Force Detected on VPN

## Goal
Investigate a high-severity VPN brute force alert (`EventID 162`) on LetsDefend to determine whether an attacker successfully logged into a user's account, and take the right action if it was a real attack.

---

## Tools Used
* LetsDefend (Monitoring, Log Management, Endpoint Security)
* AbuseIPDB (IP reputation check)

---

## Alert Details
* **EventID:** 162
* **Rule:** SOC210 - Possible Brute Force Detected on VPN
* **Severity:** High
* **Alert Type:** Brute Force
* **Target Account:** `mane@letsdefend.io`
* **Source IP (Attacker):** `37.19.221.229`
* **Destination:** `33.33.33.33` (`vpn-letsdefend.io`, port `443`)
* **Hostname:** `Mane` (`172.16.17.210`)
* **Verdict:** **True Positive** (Successful Brute Force)

![Alert Details](./Investigation%20Screenshot.png)

---

## Steps Taken

### Step 1: Reviewed the Firewall Logs
In **Log Management**, I filtered for source IP `37.19.221.229` and checked the login attempts to `vpn-letsdefend.io`:
* **12:43:33 – 12:46:45:** 4 failed attempts using usernames that did not exist.
* **12:47:45 – 12:50:53:** 5 failed attempts using `mane@letsdefend.io` with the wrong password.
* **12:51:30:** A **successful login** to `vpn-letsdefend.io` using `mane@letsdefend.io`.

![Firewall Log Timeline](./Firewall%20log%20Screenshot.png)

**Failed Login Raw Log:**
![Failed Login Raw Log](./Failed%20login%20screenshot.png)

**Successful Login Raw Log:**
![Successful Login Raw Log](./Successful%20login%20screenshot.png)

### Step 2: Checked the Attacker's IP Reputation
I searched `37.19.221.229` in Endpoint Security and found nothing, showing it is an external IP address. I then checked it on **AbuseIPDB**, where it had already been reported multiple times for brute force and hacking activity.

![AbuseIPDB Reputation Check](./AbuseIPDB%20screenshot.jpg)

### Step 3: Checked Mane's Device
I searched for **`Mane`** in **Endpoint Security** and confirmed his internal IP address is **`172.16.17.210`**, which does not match the login source IP (`37.19.221.229`).

![Endpoint Security – Host Contained](./Endpoint%20screenshot.png)

---

## Findings & Action Taken
* **What I found:** Repeated failed logins followed by a successful VPN login from a known malicious external IP (`37.19.221.229`) confirmed this was a successful brute force attack.
* **Action taken:** I contained **`Mane`'s computer (`172.16.17.210`)** in Endpoint Security and escalated the alert as a **True Positive** so the `mane@letsdefend.io` password can be reset and `37.19.221.229` can be blocked.

---

## Final Result
* **Verdict:** True Positive
* **Playbook Score:** 15 (100% success rate)

![Closed Alert – 100% Playbook Score](./Closed%20alert%20screenshot.png)
