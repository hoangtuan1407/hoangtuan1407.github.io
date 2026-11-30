---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand Hybrid DNS architecture and practice integrating on-premises DNS with Amazon Route 53 Resolver.
* Master configuring and using AWS CLI to manage and provision AWS resources directly from the command line (S3, SNS, IAM, VPC, EC2).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Route 53 and Route 53 Resolver (Outbound Endpoints, Inbound Endpoints, Resolver Rules) <br> - Preparation: Create Key Pair, deploy CloudFormation template, configure Security Group, connect to RDGW, and deploy Microsoft AD | 09/11/2026 | 09/11/2026 | [Route 53 Hybrid DNS](https://000010.awsfcaj.com) |
| 3 | - Practice Hybrid DNS configuration: <br>&emsp; + Create Route 53 Outbound Endpoint, configure Resolver Rules, and create Route 53 Inbound Endpoints <br>&emsp; + Test bidirectional DNS resolution | 10/11/2026 | 10/11/2026 | [Route 53 Hybrid DNS](https://000010.awsfcaj.com) |
| 4 | - Learn AWS CLI: supported environments, profile management (--profile, AWS_PROFILE), Credentials, Default Region, and Output Formats (json, yaml, text, table) <br> - Practice: Install AWS CLI, run aws configure, and inspect AWS resources via CLI | 11/11/2026 | 11/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |
| 5 | - Practice AWS CLI with core services: <br>&emsp; + Work with Amazon S3 (manage buckets, sync, and upload data) <br>&emsp; + Manage Amazon SNS and AWS IAM resources from the command line | 12/11/2026 | 12/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |
| 6 | - Practice AWS CLI with Networking & Compute: <br>&emsp; + Provision networking (VPC, Subnet, Internet Gateway, Route Table) and launch an EC2 instance entirely via AWS CLI <br>&emsp; + Practice Troubleshooting | 13/11/2026 | 13/11/2026 | [AWS CLI](https://000011.awsfcaj.com) |

### Week 8 Achievements:

* Hybrid DNS architecture with Amazon Route 53 Resolver:
  * Understood the 3 core components of Route 53 Resolver: Outbound Endpoints (AWS to on-premises), Inbound Endpoints (on-premises to AWS), and Resolver Rules (domain-based forwarding).
  * Deployed the lab via CloudFormation, connected via RDGW, configured Microsoft AD, and verified bidirectional DNS resolution.
* Resource administration and provisioning with AWS CLI:
  * Understood AWS CLI configuration structure (config/credentials files, named profiles, region selection, and json/yaml/text/table outputs).
  * Installed and configured aws configure and managed Amazon S3, Amazon SNS, and AWS IAM via CLI.
  * Provisioned a full VPC network and launched EC2 instances purely through AWS CLI with troubleshooting practice.
