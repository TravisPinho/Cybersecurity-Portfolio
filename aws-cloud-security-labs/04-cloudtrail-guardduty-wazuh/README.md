# CloudTrail & GuardDuty -> Wazuh SIEM

## Overview

To establish centralized cloud threat detection and security monitoring, I enabled AWS CloudTrail management event logging and Amazon GuardDuty threat intelligence, forwarding telemetry via S3 and SQS into a local Wazuh SIEM instance for real-time alerting.

## Architecture & Security Controls Implemented

* **AWS CloudTrail Audit Logging:** Configured a multi-region trail logging management events across the AWS account into a dedicated, encrypted S3 log bucket with log file validation enabled to detect tampering.
* **Amazon GuardDuty Threat Detection:** Enabled GuardDuty to continuously analyze CloudTrail management events, VPC Flow Logs, and DNS logs for anomalous API activity, reconnaissance, and credential compromise indicators.
* **Event-Driven Log Pipeline (S3 + SQS):** Configured S3 event notifications to publish new log delivery events to an Amazon SQS queue, decoupling log storage from SIEM ingestion and preventing duplicate or missed log reads.
* **Least-Privilege SIEM Ingestion Identity:** Created a scoped IAM policy granting the Wazuh AWS integration (`aws-s3` module) read-only access to the CloudTrail/GuardDuty S3 bucket and permission to poll/delete processed messages from the SQS queue.
* **Wazuh SIEM Rules & Alerting:** Integrated the AWS telemetry feed into Wazuh and verified detection rules surfacing high-severity IAM changes, root activity, and simulated GuardDuty findings.

## Key Security & FinOps Takeaways

* **Immutable Audit Trails Enable Accountability:** Enabling CloudTrail log file integrity validation and isolating logs in a dedicated bucket protects forensic evidence even if an administrative identity is compromised.
* **SQS-Backed Ingestion Scales Cleanly:** Using S3 event notifications with SQS eliminates expensive S3 bucket listing operations (`ListObjects`) and ensures reliable log ingestion into Wazuh.
* **Centralized Visibility Bridges Cloud & Local SOC:** Streaming AWS control-plane logs and GuardDuty findings into Wazuh consolidates cloud telemetry into a single analyst triage workflow.

## Verification Artifacts

* `cloudtrail-guardduty-status.png` — AWS console confirmation showing active multi-region CloudTrail logging with log validation and GuardDuty enabled.
* `s3-sqs-pipeline.png` — S3 event notification and SQS queue configuration feeding the Wazuh AWS integration.
* `wazuh-aws-alerts.png` — Wazuh dashboard displaying ingested CloudTrail events and triggered cloud security alerts.
