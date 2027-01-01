# SOC Attack Chain Triage Dashboard

I built a 3-panel dashboard in Splunk (`10.9.0.3`) on my `SOC-Lab` VM so I can check Windows security events together instead of one by one.

## What I see on the panels
- The purple line on `4625` goes up to `10` on `SOC-Lab`.
- `4740` lists `SOC-LAB$` and `TestLock` at `2` each from `SOC-LAB`.
- `4732` shows `Users` at `2027-01-01 14:00:55.229`.

## Screenshots
![Dashboard top](./02-triage-dashboard-top.png)
![Dashboard bottom](./02-triage-dashboard-bottom.png)

## Searches I used
```spl
index=main EventCode=4625
| timechart span=15m count by host
```
```spl
index=main EventCode=4740
| stats count by host, Caller_Computer_Name, Account_Name
```
```spl
index=main EventCode IN (4720, 4732)
| stats count by _time, host, EventCode, Group_Name, Account_Name
| sort - _time
```

## Note on AI help
Used an AI assistant to help double-check SPL syntax; I ran the lab, built the panels, and captured the screenshots on `SOC-Lab`.
