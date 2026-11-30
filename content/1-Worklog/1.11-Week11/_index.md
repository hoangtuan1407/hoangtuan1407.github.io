---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Master advanced Amazon CloudFront capabilities (combined EC2 & S3 Origins, Invalidations, Custom Error Pages, Origin Failover, Response Headers, Cache Behaviors) and edge computing with Lambda@Edge.
* Learn and practice deploying and connecting to cloud virtual desktops with Amazon WorkSpaces (Windows on AWS).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon CloudFront architecture (Edge Locations, Origin Access Control - OAC, Cache Policy, Metrics & Logs) <br> - Preparation: Create VPC, EC2 Origin, S3 Origin; launch CloudFront Distribution, add EC2 Origin, and test the application | 30/11/2026 | 30/11/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 3 | - Practice advanced CloudFront: <br>&emsp; + Test Distribution Invalidations and configure Custom Error Pages <br>&emsp; + Create Origin Group (Origin Failover), configure Response Headers Policies, and add Cache Behaviors | 01/12/2026 | 01/12/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 4 | - Practice Lambda@Edge: <br>&emsp; + Compare Lambda@Edge vs. CloudFront Functions <br>&emsp; + Create a Lambda@Edge function (in us-east-1), associate it with the CloudFront Distribution, and test execution | 02/12/2026 | 02/12/2026 | [CloudFront Workshop](https://000130.awsfcaj.com) |
| 5 | - Learn Amazon WorkSpaces virtual desktop solution (Windows on AWS) <br> - Deployment practice: Complete prerequisites and provision an Amazon WorkSpaces environment | 03/12/2026 | 03/12/2026 | [Amazon WorkSpaces](https://000093.awsfcaj.com) |
| 6 | - Practice: Test virtual desktop access via Web Browser and WorkSpaces Client application | 04/12/2026 | 04/12/2026 | [Amazon WorkSpaces](https://000093.awsfcaj.com) |

### Week 11 Achievements:

* Amazon CloudFront and Edge Computing (Lambda@Edge):
  * Understood static/dynamic delivery across Edge Locations and secured S3 Origins with Origin Access Control (OAC).
  * Configured a CloudFront Distribution combining EC2 and S3 Origins, practiced Invalidations, Custom Error Pages, Response Headers Policies, and multiple Cache Behaviors.
  * Implemented automatic failover via Origin Groups (Origin Failover) for higher availability.
  * Distinguished Lambda@Edge vs. CloudFront Functions and deployed a working Lambda@Edge function attached to CloudFront events.
  * Reviewed CloudFront observability (Access Logs, Real-time Logs, Edge Function Logs, and CloudTrail).
* Cloud virtual desktops with Amazon WorkSpaces:
  * Understood how Amazon WorkSpaces delivers secure, flexible remote desktops on Windows on AWS.
  * Deployed Amazon WorkSpaces and verified connectivity via both Web Browser and WorkSpaces Client.
