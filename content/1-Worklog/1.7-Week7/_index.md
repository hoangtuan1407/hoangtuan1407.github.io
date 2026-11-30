---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand and deploy highly available, elastically scalable architectures using Amazon EC2 Auto Scaling Group and Elastic Load Balancing.
* Master centralized monitoring with Amazon CloudWatch (Metrics, Logs, Logs Insights, Alarms with SNS, and Dashboards).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn EC2 Auto Scaling Group and Elastic Load Balancing <br> - Preparation: Set up networking, launch EC2 and RDS database, load data, and deploy the FCAJ Management app | 02/11/2026 | 02/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 3 | - Practice Auto Scaling & ELB: <br>&emsp; + Create Launch Template, Target Group, and Load Balancer, then test routing <br>&emsp; + Create an Auto Scaling Group attached to the Load Balancer | 03/11/2026 | 03/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 4 | - Practice Scaling strategies: <br>&emsp; + Test Manual Scaling, Scheduled Scaling, Dynamic Scaling, and inspect Predictive Scaling metrics | 04/11/2026 | 04/11/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com) |
| 5 | - Learn Amazon CloudWatch and deploy 3 EC2 instances (Amazon Linux 2023) running sample workloads + CloudWatch Agent via CloudFormation <br> - Practice Metrics: Explore metrics with Search expressions, Math expressions, and Dynamic labels | 05/11/2026 | 05/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com) |
| 6 | - Practice Logs, Alarms & Dashboards: <br>&emsp; + Inspect CloudWatch Logs, query with Logs Insights, and convert error lines into metrics using Metric Filters <br>&emsp; + Create a CloudWatch Alarm sending email via Amazon SNS and build a CloudWatch Dashboard | 06/11/2026 | 06/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com) |

### Week 7 Achievements:

* Auto scaling and load balancing with EC2 Auto Scaling Group & ELB:
  * Understood core benefits of ASG + ELB: high availability (auto-replacing unhealthy instances), even load distribution, and cost optimization.
  * Deployed the complete FCAJ Management architecture with Launch Template, Target Group, Load Balancer, and Auto Scaling Group.
  * Tested and distinguished 4 scaling approaches: Manual, Scheduled, Dynamic, and Predictive Scaling metrics.
* Centralized monitoring and alerting with Amazon CloudWatch:
  * Deployed CloudWatch Agent on EC2 using a least-privilege IAM Role.
  * Worked effectively with CloudWatch Metrics using Search expressions, Math expressions, and Dynamic labels.
  * Queried CloudWatch Logs via Logs Insights and extracted error counts with Metric Filters.
  * Configured CloudWatch Alarms with Amazon SNS email alerts and built a CloudWatch Dashboard.
