# Wazuh SIEM Authentication Monitoring & Brute-Force Detection Lab

## Lab Objective
Deploy a local Wazuh SIEM environment in Oracle VirtualBox to ingest host authentication logs, simulate repeated failed login attempts, inspect raw event context and MITRE ATT&CK mappings, and document SOC triage and hardening steps aligned with CompTIA Security+ and entry-level SOC workflows.

## Lab Environment
* **Hypervisor & SIEM:** Oracle VirtualBox running Wazuh v4.14.7 OVA (`wazuh-server` at `192.168.56.102`)
* **Access:** SSH/console access as `wazuh-user` and Wazuh web dashboard access via `https://192.168.56.102`
* **Telemetry Source:** Linux authentication events (`PAM`, `unix_chkpwd`, and UID/password check logs) collected via `journald`

## Hands-On Walkthrough

### 1. Deployment Verification & Baseline Event Inspection
* Verified the Wazuh deployment and reviewed the **Overview** screen (`wazuh-server` monitoring local host telemetry with no external agents enrolled yet).
* Navigated to **Threat Hunting** (`Events`) and opened **Document Details** on a failed authentication alert to inspect `agent.id` (`000`), `agent.name` (`wazuh-server`), `data.srcuser` (`wazuh-user`), `decoder.name` (`unix_chkpwd`), `location` (`journald`), and the raw `full_log` entry (`password check failed for user (wazuh-user)`).

![Wazuh Overview dashboard](../01-wazuh-overview.png)

![Raw authentication event in Document Details showing full_log and journald fields](../02-raw-event-details.png)

### 2. Simulating Burst / Brute-Force Authentication Failures
* Ran repeated failed authentication attempts on `wazuh-server` in a short timeframe to observe how burst activity appears across the dashboard and event timeline.
* Confirmed a sharp spike on the **Threat Hunting** dashboard (`52` total alerts and `30` authentication failures, with MITRE ATT&CK categories `Password Guessing` and `Valid Accounts` visible), followed by a tight cluster of `rule.level` `5` events (`20:08:58`–`20:09:14`) across rules `5301`, `5503`, and `5557`.

![Wazuh Threat Hunting dashboard showing alert and authentication failure spike](../03-dashboard-spike.png)

![Clustered failed login events in the Events table with tight timestamps](../04-clustered-failed-logins.png)

### 3. MITRE ATT&CK Mapping & Event Context
* Opened **Document Details** on a failed PAM login event (`rule.id` `5503`, `rule.level` `5`, `rule.groups`: `pam, syslog, authentication_failed`, `PAM: User login failed.`).
* Documented its MITRE ATT&CK mapping **`T1110.001`** (**Credential Access** — **Password Guessing**) alongside compliance references (`NIST 800-53`, `PCI DSS`, `GDPR`, `HIPAA`).

![Document Details showing rule.id 5503 and MITRE ATT&CK T1110.001](../05-mitre-t1110-001.png)

## Triage, True vs. False Positives & Remediation
* **True Positive vs. False Positive Analysis:** Because these failed password checks were intentionally generated during testing, they are **true positives** for failed authentication activity. In a production SOC, isolated single failures can result from benign user typos or expired service/automation credentials, whereas rapid bursts of failures across short windows or targeting privileged/valid accounts indicate credential guessing or brute-force activity.
* **Defensive & Hardening Recommendations:**
  * Enforce strong password policies and unique credentials across accounts.
  * Configure authentication rate-limiting or account lockout controls (such as PAM lockout policies or `fail2ban` where appropriate) and prefer SSH key-based authentication over password logins.
  * Tune alerting on high-frequency authentication failures from a single source or repeated failures against sensitive accounts, and correlate with source IP/user context during investigation.
