---
title: "Week 12 Worklog"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Learn and practice deploying and managing enterprise directory services in the cloud using AWS Managed Directory Service (AWS Managed AD) for Windows on AWS.
* Master AWS Service Screener to automatically review AWS account configurations across 5 pillars of the AWS Well-Architected Framework and integrate results into AWS Well-Architected Tool.
* Finalize the 12-week internship worklog and summarize core AWS services learning.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn AWS Managed Directory Service (AWS Managed AD) and migrating Windows Server Active Directory to AWS <br> - Preparation: Deploy AWS Managed Directory Service and launch Windows EC2 instances | 07/12/2026 | 07/12/2026 | [AWS Managed AD](https://000095.awsfcaj.com) |
| 3 | - Practice configuring & testing Managed AD: <br>&emsp; + Configure EC2 servers (rename computer, join AWS Managed AD domain) <br>&emsp; + Test inter-server communication and authentication | 08/12/2026 | 08/12/2026 | [AWS Managed AD](https://000095.awsfcaj.com) |
| 4 | - Learn AWS Service Screener (service-screener-v2) and 5 pillars of the AWS Well-Architected Framework (Security, Reliability, Operational Excellence, Performance Efficiency, Cost Optimization) <br> - Practice: Install Service Screener on AWS CloudShell (Singapore ap-southeast-1), create demo resources, and run a scan | 09/12/2026 | 09/12/2026 | [AWS Service Screener](https://000101.awsfcaj.com) |
| 5 | - Practice report analysis & integration: <br>&emsp; + Download and review the detailed HTML report from Service Screener <br>&emsp; + Integrate scan findings directly into AWS Well-Architected Tool <br>&emsp; + Review Troubleshooting & Best Practices | 10/12/2026 | 10/12/2026 | [AWS Service Screener](https://000101.awsfcaj.com) |
| 6 | - Audit all resources in the AWS account to ensure no billable resources remain running | 11/12/2026 | 11/12/2026 | |

### Week 12 Achievements:

* Deploying and managing AWS Managed Directory Service (Managed AD):
  * Understood how AWS Directory Service simplifies enterprise Windows Server Active Directory operations on AWS.
  * Deployed AWS Managed AD with Windows EC2 servers, joined domain, and verified inter-server communication.
* Automated architecture assessment with AWS Service Screener & Well-Architected Tool:
  * Understood how AWS Service Screener operates safely on AWS CloudShell using read-only API calls (describe, get, list) without modifying live resources.
  * Installed, ran scans, and analyzed HTML recommendation reports across 5 AWS Well-Architected pillars (Security, Reliability, Operational Excellence, Performance Efficiency, and Cost Optimization).
  * Integrated findings directly into AWS Well-Architected Tool for structured continuous improvement.
