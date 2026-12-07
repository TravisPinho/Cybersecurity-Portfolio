# AWS Cloud Security & Architecture Labs

Hands-on AWS cloud infrastructure and security engineering labs built while working through **AWS Solutions Architect Associate (`SAA-C03`)** and **AWS Security Specialty (`SCS-C03`)**, connected with local SIEM log monitoring.

## Lab Tracker

| # | Lab Name | Core AWS / Security Stack | Focus Area | Status |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **Account Hardening & Billing Guardrails** | IAM, MFA, CloudTrail, AWS Budgets | Least privilege, root protection, cost control | In Progress |
| 02 | **Multi-Tier VPC Architecture** | VPC, Subnets, IGW, NAT, SGs, NACLs | Network boundaries and east/west/north/south traffic control | Planned |
| 03 | **S3 Security & Encryption** | S3, Bucket Policies, KMS | Data protection, access restrictions, encryption | Planned |
| 04 | **CloudTrail & GuardDuty -> Wazuh SIEM** | CloudTrail, GuardDuty, S3/SQS, Wazuh | Cloud threat telemetry and SOC detection rules | Planned |

## Standard Write-Up Structure for Each Lab
1. **Architecture & Topology:** Diagram or description of resources and data/traffic flow.
2. **Security Controls Configured:** Exact IAM policies, network rules, or logging settings applied.
3. **Testing & Detection:** Screenshots/logs showing expected behavior or security alerts triggered.
4. **Cleanup & Cost Check:** Verification that active/billable resources were cleaned up after testing.
