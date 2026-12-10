# S3 Security & Encryption

## Overview

To protect cloud object storage against unauthorized exposure and accidental data loss, I configured an Amazon S3 bucket enforcing defense-in-depth access controls, server-side encryption, bucket policies, and object versioning.

## Architecture & Security Controls Implemented

* **Block Public Access (Account & Bucket Level):** Enabled all four S3 Block Public Access settings to prevent accidental public exposure via ACLs or misconfigured bucket policies.
* **Server-Side Encryption with AWS KMS (SSE-KMS):** Configured default encryption using a dedicated Customer Managed Key (CMK) in AWS KMS with automatic annual key rotation enabled, enforcing cryptographic protection at rest.
* **Least-Privilege Bucket Policy:** Applied a resource-based S3 bucket policy restricting access exclusively to authorized IAM principals, enforcing HTTPS-only transport (`aws:SecureTransport`), and denying unencrypted object uploads (`s3:x-amz-server-side-encryption`).
* **Data Integrity & Recovery Guardrails:** Enabled S3 Versioning and configured lifecycle rules to transition or expire noncurrent object versions, balancing ransomware/deletion recovery against storage costs.
* **Access Visibility:** Enabled S3 server access logging to record object-level requests for auditing and anomaly review.

## Key Security & FinOps Takeaways

* **Defense in Depth Beyond IAM:** Combining IAM identity policies with S3 bucket policies and Block Public Access ensures a single overly broad IAM permission cannot accidentally expose sensitive buckets to the internet.
* **Transport & Storage Encryption Enforcement:** Using bucket policy conditions (`aws:SecureTransport: false` and explicit KMS encryption header checks) guarantees that data is protected both in transit and at rest.
* **Versioning Requires Lifecycle Hygiene:** While S3 Versioning protects against accidental overwrites and deletions, pairing it with lifecycle expiration rules prevents silent storage cost accumulation from old versions.

## Verification Artifacts

* `s3-block-public-access.png` — S3 bucket permissions tab confirming all Block Public Access guardrails are active.
* `s3-bucket-policy-kms.png` — Bucket policy enforcing TLS and SSE-KMS encryption alongside default KMS key configuration.
* `s3-access-denied-test.png` — Verification test confirming unencrypted or unauthorized upload attempts are explicitly denied.
