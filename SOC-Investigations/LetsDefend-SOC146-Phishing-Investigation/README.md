# SOC146 – Phishing Email Suspicion (LetsDefend)

**Verdict:** True Positive  
**Alert:** SOC146 - Phishing Mail Detected - Excel 4.0 Macros (EventID 93)

## Analysis
An email was received by `lars@letsdefend.io` on 13-06-2021 at 14:13 from `trenton@tritowncomputers.com`. Upon further investigation, it was found that the email contained a malicious attachment (`11f44531fb088d31307d87b01e8eabff.zip`). Proxy log data was analyzed, confirming that the recipient accessed the attachment via `excel.exe` and initiated outbound connections to two C2 URLs: `https://royalpalm.sparkblue.lk/vCNhYrq3Yg8/dot.html` (`188.213.19.81`) and `https://nws.visionconsulting.ro/N1G1KCXA/dot.html` (`192.232.219.67`). After confirming this, the malicious email was deleted and the affected endpoint (`172.16.17.57`) was quarantined from the network.

## Screenshots
![Alert Details](./Screenshot%20(23).jpg)
![Phishing Email](./Screenshot%20(24).png)
![Proxy Raw Log](./Screenshot%20(30).png)
![Host Contained](./Screenshot%20(28).png)
![Closed Alert](./Screenshot%20(32).jpg)
