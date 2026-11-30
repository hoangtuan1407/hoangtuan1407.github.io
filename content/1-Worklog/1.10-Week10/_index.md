---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Dive deep into enterprise AWS networking through AWS Networking and Content Delivery labs (VPC, Transit Gateway, Site-to-Site VPN, Route 53 Internal Hosted Zones, VPC Endpoints, VPC Peering, and Network Manager).
* Master fast, secure static content delivery with Amazon CloudFront and S3 Bucket Origin following the AWS Well-Architected Framework.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Deep dive into AWS networking (Region, AZ, Edge Locations, VPC, Subnet, Route Table, ENI, EIP, SG, NACL, Direct Connect, NLB) <br> - Practice: Deploy VPC, configure Cisco CSR Agreement, and complete VPC Components Deep Dive | 23/11/2026 | 23/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 3 | - Practice Transit Gateway & VPN: Deploy Datacenter Router and Transit Gateway, access Cisco CSR via Cloud9, configure Site-to-Site VPN and ECMP Paths <br> - Practice DNS: Deploy and test Route 53 DNS Endpoints & Internal Hosted Zones | 24/11/2026 | 24/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 4 | - Practice private connectivity & governance: <br>&emsp; + Deploy and test VPC Endpoints (Gateway/Interface) and VPC Endpoint Services <br>&emsp; + Configure VPC Peering (Request, Routing, Testing) and set up Transit Gateway Network Manager (Network Insights) | 25/11/2026 | 25/11/2026 | [AWS Networking](https://000092.awsfcaj.com) |
| 5 | - Learn CloudFront with S3 Bucket Origin and its performance and security benefits <br> - Practice: Create an S3 Bucket, upload index.html, and configure Amazon CloudFront for content delivery | 26/11/2026 | 26/11/2026 | [CloudFront & S3](https://000094.awsfcaj.com) |
| 6 | - Practice: Test static website access via CloudFront and review security principles against the AWS Well-Architected Framework | 27/11/2026 | 27/11/2026 | [CloudFront & S3](https://000094.awsfcaj.com) |

### Week 10 Achievements:

* Advanced AWS Networking architecture:
  * Deepened understanding of core networking components (CIDR, 5 reserved IPs per subnet, ENI, EIP, IGW, NAT Gateway, SG, NACL, NLB, and AWS Direct Connect).
  * Built centralized connectivity using AWS Transit Gateway with Site-to-Site VPN (Cisco CSR Router and ECMP Paths).
  * Deployed and verified Route 53 DNS Endpoints & Internal Hosted Zones.
  * Practiced private access via VPC Endpoints (Gateway & Interface), VPC Endpoint Services, VPC Peering, and Transit Gateway Network Manager.
* Static content delivery and security with Amazon CloudFront & S3:
  * Hosted a static website on Amazon S3 distributed globally via Amazon CloudFront.
  * Applied CloudFront + S3 Origin patterns to reduce end-user latency, harden storage security, and align with AWS Well-Architected best practices.
