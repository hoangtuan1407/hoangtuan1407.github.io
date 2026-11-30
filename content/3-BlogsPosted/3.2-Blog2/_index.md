---
title: "Blog 2"
date: 2026-10-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Order Confirmation Emails Worked on My Machine, Silent for Customers

Original post: [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427?multi_permalinks=2353316268766665&hoisted_section_header_type=recently_seen)

A slightly funny story. I finished writing the order invoice email function for our shop, tested it with my own email address, and the email landed right away looking great. I showed it off to the team. A teammate placed a test order with their email, waited and waited, and nothing arrived. I checked the backend logs — no errors. Checked the code — nothing wrong. After scratching my head for a while, it finally clicked: on a new AWS account, Amazon SES always starts in sandbox mode.

What does sandbox mean? According to the docs, in this mode you can only send to verified email addresses (and the mailbox simulator), up to 200 emails per day. My email worked because I had already verified it; my teammate's had not been verified. Our workaround for the demo was pre-verifying our test recipient addresses in SES Identities. To send to real customers, you must request production access.

![Order emails with SES: running locally is not the same as reaching customers](/images/3-BlogsPosted/blog2-ses-order-email.jpg)

What surprised me was an AWS blog recommendation I had not thought of: test how you handle bounces, complaints, and unsubscribes before requesting production access, and fill out the request form with specific details (transactional vs. marketing emails, how you collect addresses, and how you handle failed emails) rather than writing something vague like "please move us out of sandbox." It makes sense because SES cares deeply about sender reputation — sending to too many dead addresses or getting marked as spam hurts your standing.

So I looked into catching bounce events. SES reports them via SNS. There are two options: configure notifications directly on a verified identity, or create a configuration set and attach an event destination pointing to an SNS topic. I prefer the second approach since it groups events cleanly by email category. A few gotchas I noted down so I would not forget: you must pass the exact configuration set name when sending for events to fire, the SNS topic must live in the same Region as SES, and you must update the topic's access policy so SES is allowed to publish to it. Also, SNS notifications are billed at standard SNS rates, though the cost is tiny.

From SNS, two paths came to mind: sending alert emails to the team when bounce rates rise, and having SNS invoke an HTTPS backend endpoint to flag invalid addresses in the database so we stop emailing them. The endpoint part is still just an idea I have not coded yet, so don't ask me for the code.

One habit worth keeping: our order-email call inside the checkout flow is wrapped in its own try/catch block. If SES errors out or hits a limit, the order still saves and the customer completes checkout — only the email is delayed. Nobody wants to lose an order over an email.

If you are building an order confirmation email feature, test it with an unverified address before calling it "done." I learned that lesson the embarrassing way in front of my team.

How do you handle bounced emails — automatically flag them in the database, or check them manually every once in a while?

### References

* [Configuring SNS Notifications](https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html)
* [Moving from Sandbox to Production in Amazon SES](https://aws.amazon.com/blogs/messaging-and-targeting/how-large-senders-can-move-from-sandbox-to-production-using-amazon-ses)
* [Setting Up Notifications for Bounces and Complaints](https://aws.amazon.com/blogs/messaging-and-targeting/amazon-ses-set-up-notifications-for-bounces-and-complaints)
