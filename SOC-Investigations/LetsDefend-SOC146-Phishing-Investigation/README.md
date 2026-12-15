# SOC146 – Phishing Email Suspicion (LetsDefend)

**Verdict:** True Positive  
**Alert:** SOC146 - Phishing Mail Detected - Excel 4.0 Macros (EventID 93)

## Analysis
An email was received by `lars@letsdefend.io` on 13-06-2021 at 14:13 from `trenton@tritowncomputers.com`. Upon checking the email, I found a malicious attachment (`11f44531fb088d31307d87b01e8eabff.zip`) and deleted the email early on during triage. Looking at the proxy logs, I confirmed that the user opened the attachment through `excel.exe` and made outbound connections to two C2 URLs: `https://royalpalm.sparkblue.lk/vCNhYrq3Yg8/dot.html` (`188.213.19.81`) and `https://nws.visionconsulting.ro/N1G1KCXA/dot.html` (`192.232.219.67`). After confirming that activity, I quarantined the affected endpoint (`172.16.17.57`) from the network and closed the alert as a True Positive.

## Screenshots
![Alert Details](./Screenshot%20(23).png)
![Phishing Email](./Screenshot%20(24).png)
![Proxy Raw Log](./Screenshot%20(30).png)
![Host Contained](./Screenshot%20(28).png)
![Closed Alert](./Screenshot%20(32).png)
