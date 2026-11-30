---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Master fully managed NoSQL database concepts with Amazon DynamoDB and practice operations via AWS Management Console, AWS CloudShell, and Python (AWS SDK).
* Understand in-memory caching with Amazon ElastiCache (Redis), launch clusters in both modes (Cluster Mode Disabled/Enabled), and read/write data using AWS SDK.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon DynamoDB: Core Components, Primary Key, Secondary Index (GSI), Naming Rules & Data Types, Read Consistency, and Read/Write Capacity Mode <br> - Console Practice: Create access key, create table, perform CRUD, and create/query a Global Secondary Index (GSI) | 16/11/2026 | 16/11/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com) |
| 3 | - Practice DynamoDB with CloudShell & Python SDK: <br>&emsp; + Repeat table creation, CRUD, and GSI queries on AWS CloudShell <br>&emsp; + Configure AWS CLI and use Python (AWS SDK) to create tables, load sample data, perform CRUD, Query, Scan, and delete tables | 17/11/2026 | 17/11/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com) |
| 4 | - Learn Amazon ElastiCache - Redis and prepare environment (Access Key, AWS CLI setup) <br> - Cluster Practice: Create Subnet Group (Console & CLI) and launch Redis Clusters in Cluster Mode Disabled and Cluster Mode Enabled | 18/11/2026 | 18/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |
| 5 | - Practice ElastiCache access & connectivity: <br>&emsp; + Configure cluster access permissions and inspect user groups <br>&emsp; + Connect to cluster nodes in both modes and retrieve Endpoints via AWS CLI | 19/11/2026 | 19/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |
| 6 | - Practice AWS SDK with ElastiCache: Connect and perform Set/Get Strings, multi-field Hash operations, Publish/Subscribe (Pub/Sub), and Stream reads/writes | 20/11/2026 | 20/11/2026 | [ElastiCache - Redis](https://000061.awsfcaj.com) |

### Week 9 Achievements:

* NoSQL database operations with Amazon DynamoDB:
  * Understood core DynamoDB concepts: Primary Key, Global Secondary Index (GSI), data types, naming rules, Read Consistency, and Read/Write Capacity Modes.
  * Performed administration and queries across AWS Management Console, AWS CloudShell, and Python (AWS SDK).
  * Distinguished Query (optimized key/index lookup) vs. Scan (full table scan) and completed CRUD and sample data loading.
* In-memory caching with Amazon ElastiCache (Redis):
  * Provisioned ElastiCache Redis infrastructure (Subnet Groups, access control, CLI Endpoint retrieval) and contrasted Cluster Mode Disabled vs. Enabled.
  * Used AWS SDK with Redis Strings, Hashes, Pub/Sub messaging, and Redis Streams.
