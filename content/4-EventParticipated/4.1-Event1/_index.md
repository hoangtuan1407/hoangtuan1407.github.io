---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Summary Report: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

* Date: 02/10/2026
* Location: 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
* Role: Attendee

### Event Objectives

* Hear firsthand stories about scaling global infrastructure at Amazon and the creation of AWS.
* Learn engineering culture principles, tail-latency metrics, and fault-tolerant distributed systems design.
* Explore the evolving role of developers in the AI era through the "Renaissance Developer" mindset.
* Connect directly with peers, AWS Heroes, and AWS Community Builders in Vietnam.

### Speakers

* Dr. Werner Vogels — CTO & Vice President, Amazon
* AWS Heroes & AWS Community Builders community in Vietnam

### Key Highlights

#### Behind the Scenes of Amazon, DynamoDB, and AWS

* Scaling past commercial limits: Joining Amazon over 22 years ago, Dr. Werner was struck by 10x annual growth that forced engineering teams to build their own databases, messaging systems, and CI/CD pipelines.
* Birth of DynamoDB: Following a major relational database outage on peak shopping day December 12 that cost millions, an audit revealed 70% of queries were simple key-value lookups (such as shopping carts), 20% were single-table non-relational queries, and only 10% needed relational features — inspiring Dynamo and later Amazon DynamoDB.
* Reshaping IT economics with AWS: Seeing startups stall due to millions in upfront hardware costs led to AWS (starting with S3 and EC2), shifting the industry from rigid upfront contracts to pay-as-you-go pricing.

#### Three Pillars of Amazon Engineering Culture

* Optimize at p99.9: Look beyond median latency to p99.9 so the most active customers consistently receive a great experience.
* Eliminate SPOFs & Run Game Days: Deliberately disconnect an entire data center to test resilience; any manual failover step is a single point of failure, and resyncing data during recovery is just as critical as failing over.
* Customer obsession: Build engineering teams around solving real customer needs rather than rigid internal hardware micromanagement.

#### The "Renaissance Developer" in the AI Era

AI will not eliminate software engineering, yet developers must cultivate five core qualities:

* Lifelong Curiosity: Tools and languages constantly shift (from Pascal and COBOL to Rust; from vi to VS Code, Cursor, and Kiro), making continuous learning essential.
* System Thinking: Understand how every component interacts across the entire system instead of focusing narrowly on one module.
* Ownership: Engineers remain fully accountable for bugs and security vulnerabilities in AI-assisted code.
* Polymath (T-shaped skills): Combine deep specialization with broad knowledge across UI and business logic to collaborate smoothly in Two-Pizza Teams (10–12 people).
* Communication: Often the most underrated trait; writing sharpens thinking and helps explain cost-versus-availability trade-offs (99.99% uptime for critical flows like cart and checkout versus non-critical features like best-seller lists).

#### Practical AI Adoption, Rapid Prototyping, and Risk Management

* AI as one tool in the toolbox: Not every problem needs a large expensive LLM; purpose-built services like Amazon Rekognition or smaller models (Qwen, DeepSeek) are often faster and more economical. Securing AI Agents will increasingly rely on Automated Reasoning and Formal Verification.
* Working Backwards meets rapid prototyping: With AI reducing prototyping from weeks to hours, teams can validate ideas early before finalizing PR/FAQ documents (how Amazon Q and Kiro were created).
* Risk-based AI code review: Because AI takes ambiguous natural language and can hallucinate, review depth should match risk — quick checks for low-stakes tasks like meeting summaries, and strict auditing for PII, financial, or healthcare systems.

### Key Takeaways

#### Design & Business Mindset

* Start from the real problem rather than chasing hype, selecting technologies and AI models based on practical fit.
* Balance availability with cost by separating mission-critical workflows from non-blocking features.
* Maintain end-to-end system thinking across networking, databases, application logic, and user experience.

#### Technical Architecture & Operations

* Choose purpose-built databases (Key-Value/NoSQL like DynamoDB vs. relational) based on actual access patterns.
* Design for resilience by minimizing single points of failure (SPOF), reducing manual failover, and planning recovery resynchronization.
* Apply risk-tiered review practices when adopting AI-generated code and configurations.

#### Professional Growth

* Build habits of writing clear documentation and communicating effectively across technical and business teams.
* Take professional pride in code quality and operational reliability while amplifying uniquely human strengths: judgment, insight, creativity, and empathy.

### Applying to Work

* Decoupling critical vs. secondary flows in ProShop v2: Keep checkout and MongoDB Atlas order persistence resilient while isolating Amazon SES email calls in try/catch blocks so email errors never break orders.
* Tightening security reviews on sensitive infrastructure: Enforce least-privilege IAM Role (ProShop-EC2-Role), close SSH port 22 completely, and manage EC2 securely via AWS SSM Session Manager.
* Preparing Multi-AZ VPC networking: Provision Public and Private Subnets across two Availability Zones (ap-southeast-1a and ap-southeast-1b) to reduce single-zone dependency and support future scaling.
* Reviewing AI-assisted code carefully in security-critical areas such as authentication, S3 uploads, and access policies.

### Event Experience

Attending “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam” on the 26th Floor of Bitexco Financial Tower was a highlight of my internship.

#### Learning directly from a global engineering leader

* The atmosphere was candid and approachable; Dr. Werner openly shared major incidents from Amazon's early years and how those lessons shaped AWS.
* Real stories about DynamoDB, Game Days, and p99.9 latency made distributed systems principles concrete and memorable.

#### Grounded perspective on engineering in the AI era

* The discussion replaced anxiety about AI with clear focus on strong engineering fundamentals, system thinking, and communication.
* The reminder that technology exists to serve people — and that invisible craftsmanship drives real pride — left a lasting impression.

#### Connecting with peers and the AWS community

* Attending alongside fellow interns and hearing practical questions from AWS Heroes and Community Builders made the session energetic and inspiring.

#### Lessons learned

* The best technology solves the right problem with balanced cost and reliability.
* AI speed only delivers value when paired with strong ownership and risk-based review.
* Lifelong learning, clear documentation, and teamwork are what sustain a long engineering career.

#### Event photos

![Attending Fireside Chat with Dr. Werner on the 26th Floor of Bitexco](/images/4-EventParticipated/event1-fireside-chat.jpg)
