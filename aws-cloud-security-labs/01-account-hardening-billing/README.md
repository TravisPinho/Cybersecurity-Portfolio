# Lab 01: AWS Account Hardening & Billing Guardrails

## Overview
Before provisioning cloud infrastructure for hands-on AWS security and architecture labs, I established identity safeguards and cost-monitoring alerts on a live AWS Free Plan account.

## Architecture & Security Controls Implemented
- **AWS Builder ID MFA:** Enrolled a Time-based One-Time Password (TOTP) authenticator device on the primary AWS Builder ID login profile and configured account recovery settings.
- **Project & Root Access Posture:** Verified how AWS's Builder ID / project-based account structure handles root-level privileged operations and avoids persistent long-term root credentials.
- **Administrative IAM User:** Provisioned an IAM user (`travis-admin`) with `AdministratorAccess` attached directly for lab administration and future programmatic/CLI workflows rather than relying on primary sign-in credentials for routine tasks.
- **Cost & Usage Guardrails:** Configured AWS Budgets with email notifications:
  - **Zero-Spend Budget:** Alerts when actual spend exceeds `$0.01` to catch unintended charges early.
  - **Monthly Cost Budget:** Set to `$5.00` USD as a secondary monitoring threshold.

## Key Security & FinOps Takeaways
- **Defense in Depth on Identity:** Even when platform sign-in flows centralize identity management, enforcing TOTP MFA and separating administrative identities from routine browsing reduces account takeover risk.
- **Budgets Alert, They Do Not Block:** AWS Budgets notify you of threshold breaches rather than forcibly terminating billable resources, making timely lab teardown essential.
- **Cost Spikes as Security Signals:** Unexpected spend or resource usage can indicate misconfiguration or unauthorized access, linking FinOps hygiene directly to cloud security monitoring.

## Verification Artifacts
- `[Add sanitized screenshot of Builder ID MFA / Security page with personal details cropped out]`
- `[Add sanitized screenshot of AWS Budgets overview showing My Zero-Spend Budget and My Monthly Cost Budget in OK state]`

## Next Steps
- Proceed to **Lab 02** (`aws-cloud-security-labs/02-...`) to begin building core AWS identity, network, and logging labs aligned with `SAA-C03` and `SCS-C03`.
