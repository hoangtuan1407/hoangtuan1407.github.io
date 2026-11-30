---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand fixed-price simplified cloud compute and practice deploying and operating web applications on Amazon Lightsail.
* Master building, pushing Docker images, and deploying containerized apps without server or cluster management using Amazon Lightsail Containers and AWS CloudShell.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Lightsail (fixed bundles, OS/Application Blueprints, Managed Database) <br> - Practice: Create a Lightsail managed MySQL database and deploy WordPress (Ubuntu 24.04 OS blueprint, launch script, Static IP, and WordPress setup) | 26/10/2026 | 26/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 3 | - Practice Lightsail: <br>&emsp; + Deploy a PrestaShop online store via application blueprint, attach a Static IP, and configure domain <br>&emsp; + Secure applications with firewall rules | 27/10/2026 | 27/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 4 | - Practice Lightsail operations: <br>&emsp; + Create Snapshots and upgrade/migrate WordPress to a larger instance from a snapshot without data loss <br>&emsp; + Create a CPU Alarm | 28/10/2026 | 28/10/2026 | [Amazon Lightsail](https://000045.awsfcaj.com) |
| 5 | - Learn Amazon Lightsail Containers (power, scale, built-in load balancer with HTTPS public domain) <br> - Practice: Create a Container Service in Singapore region and deploy a public image (nginx from Docker Hub) | 29/10/2026 | 29/10/2026 | [Lightsail Containers](https://000046.awsfcaj.com) |
| 6 | - Practice Lightsail Containers: <br>&emsp; + Use AWS CloudShell (with Docker & AWS CLI) to build a custom Docker image and push it to the container service <br>&emsp; + Deploy the new image (version 2) and test HTTPS access | 30/10/2026 | 30/10/2026 | [Lightsail Containers](https://000046.awsfcaj.com) |

### Week 6 Achievements:

* Fast web application deployment and operations with Amazon Lightsail:
  * Understood Amazon Lightsail benefits for small-to-medium apps: bundled compute, SSD, bandwidth, IPv4, and DNS at predictable monthly pricing without manual VPC/EBS setup.
  * Deployed two real-world apps: WordPress (connected to Lightsail managed MySQL via OS blueprint) and PrestaShop (via application blueprint), with Static IPs and domains.
  * Mastered core operational tasks: firewall rules, Snapshots, scaling up via snapshot migration without data loss, and CPU Alarms.
* Container deployment with Amazon Lightsail Containers:
  * Understood Lightsail Container Service mechanics (power and scale selection, automatic load balancing with public HTTPS domain, zero cluster management).
  * Completed the full container lifecycle: launched public nginx (v1), built and pushed a custom Docker image from AWS CloudShell, and rolled out version 2 smoothly.
