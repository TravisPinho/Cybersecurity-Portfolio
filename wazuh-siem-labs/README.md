# Wazuh SIEM & Host Detection Labs

Hands-on SIEM monitoring, log ingestion, brute-force and burst detection, MITRE ATT&CK mapping, and SOC triage labs built with Wazuh, aligned with CompTIA Security+ and entry-level SOC workflows.

## Lab Tracker

| # | Lab Name | Core SIEM / Telemetry Stack | Focus Area | Status |
| :--- | :--- | :--- | :--- | :--- |
| 01 | [Authentication Monitoring & Brute-Force Detection](01-authentication-monitoring-brute-force/README.md) | Wazuh SIEM, Linux `journald`, `PAM`, `unix_chkpwd`, MITRE `T1110.001` | Log ingestion, field parsing, failed login burst detection, true/false positive triage, and hardening | Completed |
| 02 | Endpoint Agent Enrollment & Host Telemetry | Wazuh Agent, Linux/Windows endpoints, `ossec.conf`, active response | Expanding from local `wazuh-server` host logs to enrolled remote endpoints and host inventory | Planned |
| 03 | Custom Detection Rules, Alert Tuning & Noise Reduction | Wazuh ruleset (`local_rules.xml`), decoders, `rule.level`, alert thresholds | Reducing false positives, tuning high-signal alerts, and separating benign errors from attacks | Planned |
| 04 | File Integrity Monitoring (FIM) & Vulnerability Detection | Wazuh FIM (`syscheck`), vulnerability scanner, configuration checks | Monitoring critical system files/configs for unauthorized changes and tracking host exposure | Planned |
| 05 | Cloud & Multi-Source Log Correlation (AWS + SIEM) | Wazuh SIEM, AWS CloudTrail, GuardDuty, S3, IAM telemetry | Correlating host-level SIEM alerts with AWS cloud control-plane and threat detection logs | Planned |
