---
title: "Blog 3"
date: 2026-11-08
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## AWS Cost Optimization – How to Save Money on AWS?

Original post: [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352451235519835)

When using AWS, have you ever wondered why your monthly bill keeps rising even when your application does not have much traffic?

Often the cause is not user volume, but inefficient resource management — such as forgetting to stop EC2 instances, over-provisioning server sizes, or keeping data that is no longer needed.

In this post, I share practical insights I learned about AWS Cost Optimization and how to apply them in real environments.

### FinOps and Common Sources of Waste

FinOps is a cloud financial management discipline built around three phases: Inform (analyze), Optimize (reduce waste), and Operate (continuously improve).

Common reasons AWS bills creep up unnoticed:

* EC2 and RDS instances running 24/7 even when idle.
* Unattached EBS Volumes left behind after terminating EC2 instances.
* NAT Gateways and data transfer charges.
* Load Balancers no longer serving any active application.
* Snapshots and CloudWatch Logs retained indefinitely.
* Resources provisioned larger than actual workload demand.

Notably, many AWS resources continue accruing charges even when nobody is using the application.

### How Do You Know Where Your Money Is Going?

AWS provides several useful tools for cost visibility:

* AWS Cost Explorer: Analyzes spending by service, Region, Account, or project. When bills spike unexpectedly, Cost Explorer pinpoints which service is driving the increase.
* AWS Budgets: Lets you set spending targets and trigger alerts at custom thresholds. For example, on a $100 monthly budget you can configure alerts at 50%, 80%, and 100%. Keep in mind that AWS Budgets is not a hard spending cap — setting $100 does not automatically stop AWS from billing past that amount.
* AWS Cost Anomaly Detection: Uses Machine Learning to catch abnormal spending spikes — for example, a workload that usually costs $5/day suddenly jumping to $30/day after a deployment.

All three tools rely on billing data, so keep in mind that cost figures are not updated instantaneously.

### Rightsizing with Compute Optimizer and Cost Optimization Hub

Suppose an application runs on an EC2 instance with 8 vCPUs and 32 GB RAM, yet uses only a small fraction most of the time. Maintaining that size wastes significant budget.

AWS Compute Optimizer analyzes utilization metrics and recommends right-sized configurations — a practice called Rightsizing. However, never decide solely on average CPU; always evaluate Memory, Network, Disk I/O, and peak traffic windows.

AWS Cost Optimization Hub aggregates and prioritizes savings recommendations across your account, such as:

* Rightsizing over-provisioned resources.
* Stopping idle resources.
* Deleting unused resources.
* Upgrading to newer instance generations.
* Adopting Savings Plans or Reserved Instances.

A major advantage of Cost Optimization Hub is deduplicating overlapping savings. For example, if rightsizing an EC2 saves $20/month while terminating that same EC2 saves $50/month, total potential savings are not counted as $70/month.

### Key AWS Cost Optimization Strategies

*Compute*

* Use On-Demand when demand is unpredictable.
* Consider Savings Plans or Reserved Instances for steady, predictable usage.
* Use Spot Instances for fault-tolerant, interruptible workloads.
* Stop non-production resources outside business hours.
* Rightsize workloads first before committing to long-term discount plans.

*Storage*

* Configure S3 Lifecycle policies.
* Choose the right S3 Storage Class for access patterns.
* Audit and remove unused EBS Volumes and Snapshots.
* Set retention periods on CloudWatch Logs.
* Remember that a lower storage price per GB does not always mean lower total cost once retrieval fees and minimum storage durations are factored in.

*Networking*

* Review NAT Gateway costs carefully.
* Minimize unnecessary Cross-AZ and Cross-Region data transfers.
* Use Amazon CloudFront where appropriate.
* Use Gateway Endpoints for Amazon S3 and DynamoDB.

In addition, Cost Allocation Tags such as Project, Owner, Environment, and CostCenter make it clear which team or project owns each cost line.

### Automating Cost Savings

Instead of logging into the AWS Console daily to manually stop servers, you can automate the workflow.

For instance, a Development environment used only from 8:00 AM to 6:00 PM Monday through Friday needs roughly 50 hours per week rather than 168 hours if left running continuously.

You can pair Amazon EventBridge Scheduler with AWS Lambda to start and stop EC2 instances on a schedule, and use AWS Step Functions to orchestrate multi-step validation and remediation workflows.

Keep in mind that stopping an EC2 instance does not eliminate all associated costs — EBS volumes, snapshots, and certain networking resources still incur charges.

### Architecture Breakdown

![Wrapping HTTPS for EC2 Backend with Amazon CloudFront Custom Origin](/images/3-BlogsPosted/blog3-cloudfront-https.jpg)

In the attached diagram, the architecture is organized into core functional groups:

* Cost Monitoring: Tracks and analyzes spending.
* Cost Optimization: Identifies and prioritizes savings opportunities.
* Automation Workflow: Orchestrates and executes scheduled actions.
* AWS Resources: Target services being optimized.
* Governance & Observability: Access control, monitoring, and auditing.

EventBridge Scheduler triggers scheduled workflows, Step Functions coordinates each step, and Lambda executes authorized actions. Amazon SNS sends email or chat notifications, while IAM, CloudWatch, and CloudTrail handle access control, observability, and change auditing.

For Production environments, any resource modification or deletion should always go through review and approval before execution to avoid disrupting live workloads.

### Conclusion

Saving money on AWS does not have to start with massive re-architecting. Often, simply auditing running resources, rightsizing instances, and scheduling non-production environments already eliminates substantial waste.

What matters most is optimizing intelligently — reducing unnecessary spend without compromising performance, security, or system reliability.

### References

* [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
* [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
* [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
* [AWS Budget Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
* [Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
* [AWS Compute Optimizer](https://aws.amazon.com/compute-optimizer/)
* [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/)
* [Instance Scheduler](https://docs.aws.amazon.com/solutions/latest/instance-scheduler-on-aws/solution-overview.html)
* [Cost Efficiency Metric](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-cost-efficiency.html)
* [AWS Cost Optimization](https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/aws-cost-optimization.html)
* [Cloud Financial Management](https://docs.aws.amazon.com/solutions/cloud-financial-management-on-aws/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)
