# Multi-Tier VPC Architecture

## Overview

Before deploying application workloads in AWS, I designed and built a custom multi-tier Virtual Private Cloud (VPC) to enforce network segmentation, isolate internal tiers from direct internet exposure, and control both north/south and east/west traffic flows.

## Architecture & Security Controls Implemented

* **Custom VPC & Multi-AZ Subnet Segmentation:** Created an isolated `10.0.0.0/16` VPC spanning two Availability Zones with three distinct security tiers:
  * **Public Subnets (Web Tier):** `10.0.1.0/24` and `10.0.2.0/24` for internet-facing entry points.
  * **Private App Subnets (Application Tier):** `10.0.11.0/24` and `10.0.12.0/24` for backend compute workloads.
  * **Private Data Subnets (Database Tier):** `10.0.21.0/24` and `10.0.22.0/24` completely isolated from internet routing.
* **Controlled Routing (North/South Traffic):** Attached an Internet Gateway (IGW) to the public route table (`0.0.0.0/0 -> igw`) and provisioned a NAT Gateway in a public subnet for the private application route table (`0.0.0.0/0 -> nat`), enabling outbound package updates without exposing private instances to unsolicited inbound connections. Kept the database route table restricted to local VPC traffic (`10.0.0.0/16`) only.
* **Stateful Security Group Chaining (East/West Traffic):** Configured tiered Security Groups referencing upstream Security Group IDs rather than broad CIDR ranges—allowing HTTP/HTTPS (`80`/`443`) to the Web SG, restricting App SG ingress strictly to the Web SG, and restricting Database SG ingress (`3306`/`5432`) strictly to the App SG.
* **Stateless Subnet Guardrails (NACLs):** Applied a custom Network ACL to the isolated data tier to explicitly block direct external ingress while permitting internal VPC communications and ephemeral return ports (`1024–65535`).
* **Cost-Aware Lab Teardown:** Verified connectivity using temporary `t3.micro` instances and immediately terminated compute instances, deleted the NAT Gateway, and released the Elastic IP after validation to prevent ongoing hourly charges.

## Key Security & FinOps Takeaways

* **Security Group Chaining Enforces Least Privilege:** Referencing Security Group IDs dynamically tracks authorized instances across IP changes and prevents lateral movement between tiers if an internet-facing host is compromised.
* **Defense in Depth at the Network Layer:** Combining stateful Security Groups (instance level) with stateless NACLs (subnet level) and isolated route tables provides overlapping containment boundaries.
* **Managed Gateways Require Immediate Cleanup:** Unlike passive VPC components (subnets, route tables, SGs, NACLs), NAT Gateways and unattached Elastic IPs accrue continuous hourly fees, making post-lab teardown essential for budget hygiene.

## Verification Artifacts

* `vpc-resource-map.png` — VPC Resource Map displaying the public, private app, and private data subnets mapped to their respective route tables, IGW, and NAT Gateway.
* `security-group-chaining.png` — Inbound Security Group rules demonstrating tier-to-tier SG ID referencing.
* `connectivity-validation.png` — Terminal output confirming outbound NAT connectivity from the private app tier and isolation from direct external access.
