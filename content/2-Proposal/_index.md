---
title: "Proposal"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

<div style="text-align: center; margin: 1.2rem 0 2rem 0;">
  <h2 style="font-size: 2rem; font-weight: 600; color: #232F3E; margin: 0 0 0.5rem 0; letter-spacing: 0.3px;">ProShop v2 — E-Commerce Platform on AWS</h2>
  <p style="font-size: 1.1rem; color: #546E7A; margin: 0; line-height: 1.5;">MERN Stack Deployment on AWS Multi-AZ VPC with EC2, SSM, S3, and SES</p>
</div>

### 1. Executive Summary  
ProShop v2 is a MERN Stack e-commerce platform (MongoDB, Express.js, React 18, Node.js 18) featuring product catalog, PayPal checkout, and admin management. This proposal migrates the application from localhost to AWS Cloud (ap-southeast-1) on a Multi-AZ VPC (10.0.0.0/16), using Amazon EC2 for hosting, AWS SSM Session Manager for secure access without SSH Port 22, Amazon S3 for product images, Amazon SES for order confirmation emails, and IAM Role ProShop-EC2-Role for credential-free permissions. The architecture fits within the AWS Free Tier for the workshop and is structured for future scaling.  

### 2. Problem Statement  
*What’s the Problem?*  
Currently running only on localhost, ProShop v2 lacks 24/7 public availability, stores product images on local server disk (risking data loss when scaling), sends no automated order confirmation emails, and lacks a secure cloud network foundation.  

*The Solution*  
Deploy ProShop v2 on Amazon EC2 (Ubuntu, Node.js, Nginx, PM2) inside a Multi-AZ VPC (10.0.0.0/16) with only Ports 80 and 443 open. Attach IAM Role ProShop-EC2-Role to enable server management via AWS SSM Session Manager (no SSH Port 22), upload product images directly to Amazon S3, send order emails via Amazon SES, and connect to MongoDB Atlas over TLS.  

*Benefits and Return on Investment (ROI)*  
Decouples compute (EC2), image storage (S3 with 99.999999999% durability), and email delivery (SES); eliminates SSH Port 22 exposure and static access keys; prepares a Multi-AZ VPC ready for failover. Estimated cost is $0.00/month during the first 12 months under AWS Free Tier (~$12.36/month afterward), with zero hardware expenses.  

### 3. Solution Architecture  
The AWS Cloud architecture is detailed across three diagrams: system overview, Multi-AZ VPC network design, and IAM Role with AWS SSM access.  

![ProShop v2 - AWS System Architecture](/images/2-Proposal/system_architecture.jpg)

![ProShop v2 - VPC Multi-AZ Network Architecture](/images/2-Proposal/vpc_multi_az_network.jpg)

![ProShop v2 - IAM Role & AWS SSM Access](/images/2-Proposal/iam_ssm_access.jpg)

*AWS Services Used*  
- Amazon VPC & Internet Gateway: Multi-AZ network 10.0.0.0/16 across ap-southeast-1a and ap-southeast-1b with 2 Public Subnets (10.0.1.0/24, 10.0.2.0/24), 2 reserved Private Subnets (10.0.11.0/24, 10.0.12.0/24), Public Route Table (0.0.0.0/0 -> IGW), and Security Group allowing Ports 80 and 443 only.  
- Amazon EC2: Ubuntu t3.micro instance in Public Subnet 1 hosting ProShop (React + Node.js, Nginx Reverse Proxy, PM2).  
- AWS SSM Session Manager: Provides secure remote server management for Admins without opening SSH Port 22.  
- AWS IAM: IAM Role ProShop-EC2-Role attached to EC2 with least-privilege permissions: SSM Access, S3 Upload, and SES Send Email.  
- Amazon S3: Centralized product image storage served directly over public HTTPS URLs.  
- Amazon SES: Sends automated HTML order confirmation emails to customer inboxes.  
- AWS Budgets & CloudWatch: Monitors EC2 resources and triggers automated cost alerts.  

*Component Design*  
- Network Layer: Multi-AZ VPC separating Public and Private Subnets, with AZ2 (10.0.2.0/24) ready for backup expansion.  
- Application Layer: Nginx handles Ports 80/443 and proxies requests to Node.js/Express managed by PM2.  
- Security & Management Layer: Admins connect through AWS SSM Session Manager; EC2 uses ProShop-EC2-Role for S3/SES calls without hardcoded keys.  
- Storage & Database Layer: Product images stored in Amazon S3 (public read only); orders and catalog persisted in MongoDB Atlas over TLS.  
- Notification Layer: Sends HTML order receipts via Amazon SES inside try/catch blocks so email errors never interrupt checkout.  

### 4. Technical Implementation  
*Implementation Phases*  
1. AWS Infrastructure Setup: Provision Multi-AZ VPC (10.0.0.0/16), 4 subnets, IGW, Route Table, Security Group (80, 443), IAM Role ProShop-EC2-Role, S3 Bucket, SES Identity, and AWS Budgets.  
2. Backend S3 & SES Integration: Migrate image uploads to Amazon S3, add order confirmation emails via Amazon SES, and make cookie security configurable.  
3. EC2 Deployment: Launch Ubuntu EC2 with ProShop-EC2-Role, connect via SSM Session Manager, configure Node.js, PM2, Nginx, 2 GB Swap, and MongoDB Atlas access.  
4. Testing & Acceptance: Validate SSM access, S3 uploads, checkout with SES emails, and security settings.  

*Technical Requirements*  
- AWS Infrastructure: VPC 10.0.0.0/16, Ubuntu LTS with SSM Agent, ProShop-EC2-Role, and SSH Port 22 closed.  
- Application Stack: Node.js 18, Express, React 18, Multer with 5 MB upload limit, and AWS SDK for S3/SES.  

### 5. Timeline & Milestones  
- *Phase 1 — AWS Foundations (Weeks 1 – 7)*: Complete all 16 *Explore AWS Services* modules (Account, Budgets, Support, IAM, IAM Role, Cloud9, VPC, EC2, AWS CLI, Lightsail, S3, RDS, Auto Scaling, CloudWatch, Route 53, Highly Available Web App).  
- *Phase 2 — Project Preparation & Integration (Weeks 8 – 9)*: Finalize the 5-member team topic, design architecture/ERD, integrate S3 & SES into the backend, complete the 30-product storefront UI, and push code to GitHub Phuc0705/ProShop-v2.  
- *Phase 3 — Live Deployment & E2E Testing (Week 10)*: Provision AWS infrastructure (ap-southeast-1), deploy live on EC2 ([http://13.215.67.95/](http://13.215.67.95/)), migrate all 30/30 product images to S3, and test live SES confirmation emails.  
- *Phase 4 — Finalization, Defense & Cleanup (Weeks 11 – 12, planned)*: Record demo video, monitor operations and costs, rehearse final project defense, and clean up AWS resources after evaluation.  

### 6. Budget Estimation  
Costs are verified using Region ap-southeast-1 (Singapore) pricing on [AWS Pricing Calculator](https://calculator.aws/), assuming 24/7 operation (730 hours/month):  

*Infrastructure Costs*  
- Amazon EC2 (1 × t3.micro, 730 hours/month): $0.00 in Free Tier *(750 free hours)* — post-Free Tier: ~$9.64/month.  
- Amazon EBS (20 GB gp3): $0.00 in Free Tier *(30 GB free)* — post-Free Tier: ~$1.92/month.  
- Amazon S3 (Standard, < 5 GB product images): $0.00 in Free Tier — post-Free Tier: ~$0.30/month.  
- Amazon SES (< 3,000 emails/month): $0.00 in Free Tier — post-Free Tier: ~$0.50/month.  
- IAM / VPC / Security Group / SSM Session Manager / AWS Budgets: $0.00.  
- MongoDB Atlas (M0 Shared Cluster, 512 MB): $0.00 forever.  

*Total*: $0.00/month during the 12-month AWS Free Tier; ~$12.36/month (~$148.32/year) afterward.  

### 7. Risk Assessment  
*Risk Matrix*  
- Amazon SES in Sandbox mode (verified emails only): High impact, high probability.  
- SSM connection failure from missing role policy or outbound HTTPS: High impact, medium probability.  
- EC2 OOM during React build (1 GB RAM) or MongoDB Atlas IP mismatch: Medium impact, medium probability.  
- Free Tier budget overrun or misconfigured S3 public write: High impact, low probability.  

*Mitigation Strategies*  
- Pre-verify demo emails in SES; attach AmazonSSMManagedInstanceCore to ProShop-EC2-Role.  
- Add 2 GB Swap on EC2, allocate an Elastic IP for MongoDB Atlas whitelist, and cap uploads at 5 MB.  
- Block public writes on S3, keep SSH Port 22 closed, and enable an AWS Budgets Alert above $1.00.  

*Contingency Plans*  
- Isolate SES calls in try/catch so orders still save safely to MongoDB Atlas if email delivery fails.  
- In case of an AZ1 outage, deploy a replacement EC2 into Public Subnet 2 (10.0.2.0/24) in AZ2.  
- Build frontend assets locally if EC2 runs out of RAM and keep Nginx configs/scripts for rapid recovery.  

### 8. Expected Outcomes  
*Technical Improvements*: Runs ProShop v2 reliably on AWS Multi-AZ VPC (10.0.0.0/16), secured without SSH Port 22 via AWS SSM Session Manager and ProShop-EC2-Role, with S3 image hosting and automated SES order emails.  
*Long-term Value*: Ready to scale into Application Load Balancer, Auto Scaling Group across AZ2, Private Tier databases, CloudFront CDN, and CI/CD pipelines.
