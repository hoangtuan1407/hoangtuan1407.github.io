---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Master Amazon S3 object storage, practice static website hosting with Amazon CloudFront, and manage versioning and cross-region replication.
* Understand Amazon RDS managed relational database architecture, provision a DB instance inside a VPC, connect from an EC2 application, and perform backup/restore.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon S3 (Object Storage, 11 nines durability, common use cases) <br> - Practice: Create an S3 Bucket, upload data, enable Static Website Hosting, configure Public Access Block / Public Objects, and test the site | 19/10/2026 | 19/10/2026 | [Amazon S3](https://000057.awsfcaj.com) |
| 3 | - Practice advanced S3: <br>&emsp; + Accelerate and secure static website with Amazon CloudFront (blocking all direct public access to S3) <br>&emsp; + Enable Bucket Versioning, move objects, and configure Cross-Region Replication | 20/10/2026 | 20/10/2026 | [Amazon S3](https://000057.awsfcaj.com) |
| 4 | - Learn Amazon RDS: supported DB Engines, Storage Options (gp3/io1), Multi-AZ, Read Replicas, security, and Backup/Recovery <br> - Preparation: Create VPC, Security Group, and DB Subnet Group | 21/10/2026 | 21/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |
| 5 | - Practice RDS: <br>&emsp; + Create an RDS Database Instance in the DB Subnet Group <br>&emsp; + Launch an EC2 Instance and deploy an app connected to RDS | 22/10/2026 | 22/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |
| 6 | - Practice RDS operations: Perform Backup & Restore (create Manual Snapshot and restore data) | 23/10/2026 | 23/10/2026 | [Amazon RDS](https://000005.awsfcaj.com) |

### Week 5 Achievements:

* Object storage and static website hosting with Amazon S3:
  * Understood Amazon S3 architecture and durability (99.999999999%), created S3 Buckets, and configured Static Website Hosting.
  * Managed public access (Public Access Block, Bucket Policy) and integrated Amazon CloudFront for global distribution while keeping the S3 Bucket private.
  * Practiced Bucket Versioning, object transfers, and Cross-Region Replication for automatic multi-region data replication.
* Relational database deployment and management with Amazon RDS:
  * Understood Amazon RDS for OLTP workloads, supported DB Engines (Aurora, MySQL, PostgreSQL, MariaDB, Oracle, SQL Server), storage options (General Purpose SSD, Provisioned IOPS), Multi-AZ, and Read Replicas.
  * Provisioned isolated database networking (VPC, Security Group, DB Subnet Group) and launched an RDS DB Instance.
  * Deployed an EC2 app connected reliably to RDS and practiced Backup & Restore via snapshots.
