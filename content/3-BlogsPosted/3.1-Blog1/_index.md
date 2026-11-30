---
title: "Blog 1"
date: 2026-10-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## We Closed Port 22 and Still Access Our Server Smoothly

Original post: [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352733262158299&hoisted_section_header_type=recently_seen)

When our team first started working on our group project, all 5 of us shared a single EC2 instance. I created a key pair, downloaded the .pem file, and dropped it into our group chat. Sound familiar? One teammate left it sitting in Downloads, another forwarded it along, and someone else lost it after switching laptops. Looking at a Security Group with port 22 open to "every IP for easy demos" felt pretty unsettling.

That was when I started reading seriously about AWS Systems Manager Session Manager. What I like most is how it reverses the connection direction. Normally, you open a door and let outsiders knock. Here, the EC2 instance initiates the call out to AWS (the SSM Agent connects outbound to Systems Manager endpoints over HTTPS), and I simply open a session from the Console or CLI. According to AWS documentation, this removes the need for open inbound ports, bastion hosts, and SSH keys. Our Security Group now has zero rules for port 22, and it looks so much cleaner.

![Accessing EC2 without opening Port 22](/images/3-BlogsPosted/blog1-ssm-session-manager.jpg)

To make it work, the EC2 instance needs an Instance Profile attached with the AmazonSSMManagedInstanceCore policy. I forgot this exact step the first time: I launched the instance, opened Session Manager, kept refreshing, and saw nothing. Turns out I had not attached the role yet. Once attached and the agent re-registered, the instance popped right up. A silly mistake that cost me half an afternoon, so I am noting it here for anyone doing a similar lab.

Access control is much nicer too. IAM policies decide who can start a session, so when a teammate leaves the group I only need to revoke their permission instead of rotating keys and resending them to the other four people. If we want to see who connected and when, there is CloudTrail; if we want to record every command typed and its output, we can enable session logging to S3 or CloudWatch Logs.

One detail I nearly misunderstood even after reading carefully: the documentation explicitly states that command logging is not supported for sessions tunneled through SSH or port forwarding. Session Manager does allow SSH over it (via ProxyCommand with AWS-StartSSHSession), which is handy for scp file transfers, but you lose detailed session logs. So if you closed port 22 for auditing reasons, avoid that path for sensitive work.

One more tip if your EC2 lives in a private subnet: the instance still needs an outbound route to the SSM endpoints, typically via a NAT Gateway or VPC endpoints. Our EC2 was in a public subnet so we did not run into this, though I expect many people will hit it.

I think this is one of the smallest yet most worthwhile improvements when getting started with AWS. Some of my teammates still prefer traditional SSH — what about your team? Are you still keeping a bastion host, or have you switched completely to Session Manager?

### References

* [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
* [Session Logging](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
* [SSH Connections via Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
