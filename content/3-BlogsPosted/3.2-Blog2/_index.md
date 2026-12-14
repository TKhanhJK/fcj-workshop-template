---
title: "Blog 2"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Unexpected AWS Bills from Hidden "Zombie Resources"? How to Defend and Track Them with AWS Budgets and AWS CloudTrail

**Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/photo?fbid=1149535684458823&set=gm.2367150210716604&idorvanity=660548818043427)

Many students and engineers new to AWS have faced the same frustrating surprise: after terminating all EC2 and RDS instances from a lab, they still receive a monthly bill for tens or hundreds of dollars with no clear idea where the charges came from.

The culprit is usually hourly-billed "zombie resources" left running in another Region or orphaned after deleting the main servers. Following the **Cost Optimization** pillar of the **AWS Well-Architected Framework**, the standard solution is a closed-loop defense and tracking workflow: use **AWS Budgets** for early alerts before your bill spikes, combined with **AWS Cost Explorer** and **AWS CloudTrail** to pinpoint the exact resource draining your budget.

Synthesized from official AWS documentation, this post covers proactive cost monitoring, tracking down hidden resources, and common real-world pitfalls to avoid.

---

### 1. The Problem: "Zombie Resources" Silently Burning Your AWS Budget

- **Hourly-billed resources even with zero traffic:** NAT Gateways (around $0.045/hour excluding data processing fees), VPC Interface Endpoints, or Application Load Balancers left behind after cleaning up EC2.
- **Orphaned Resources:** Allocated Elastic IPs (EIPs) not attached to any instance (AWS charges for all public IPv4 addresses), or leftover EBS Volumes when an EC2 instance is terminated with `Delete on termination` disabled.
- **Resources forgotten in another Region:** Accidentally provisioning services in `us-east-1` while only checking `ap-southeast-1` day to day.

---

### 2. Core Concepts to Master

- **AWS Budgets:** Allows you to set budget thresholds (`Cost Budget`, `Usage Budget`) and automatically send alerts via Email or Amazon SNS when spending exceeds your limits.
- **Actual vs. Forecasted:** Trigger alerts based on money already spent (**Actual**) or projected month-end spend based on current usage trends (**Forecasted**).
- **Zero-Spend Budget:** A budget template with an ultra-low threshold ($0.01) that alerts you immediately as soon as any charge outside the Free Tier occurs.
- **AWS Cost Explorer:** A cost visualization tool that lets you filter and `Group by` **Service**, **Region**, or **Usage Type** to quickly isolate what is generating charges.
- **AWS CloudTrail (Event History):** An audit log recording all API calls in your AWS account (retaining the last 90 days of Management Events for free by default), showing **Who** (User/Role), **What** (Event name), **When**, and **Which Region**.

{{% notice tip %}}
**Simple Analogy:** Think of your AWS account as a house on a postpaid electricity plan. **AWS Budgets** is the smart meter that texts you as soon as your bill starts spiking; **Cost Explorer** is the breakdown showing which room is using the most power; and **AWS CloudTrail** is the hallway camera showing exactly who turned on the AC and forgot to switch it off.
{{% /notice %}}

---

### 3. Cost Monitoring & Tracking Architecture

![Cost Monitoring and Tracking Architecture on AWS with Budgets and CloudTrail](/images/3-BlogsPosted/3.2-Blog2/budgets-cloudtrail-architecture.jpg)

- **Flow 1 (Early Alerting):** As AWS resources (EC2, NAT Gateway, EIP, etc.) run, usage data is aggregated into the Billing system. AWS Budgets continuously evaluates Actual and Forecasted spend against your thresholds; once exceeded, Budgets triggers Amazon SNS to send an email alert to Admin / Dev.
- **Flow 2 (Isolation & Tracing):** In parallel, all API calls are logged in AWS CloudTrail and cost data flows into AWS Cost Explorer. Upon receiving an alert, engineers open Cost Explorer to filter by **Service** and **Region**, then inspect **CloudTrail Event History** in that exact Region to identify the exact resource ID to delete.

---

### 4. Cost of the Monitoring System

- **AWS Budgets:** Free for the first 2 budgets (including a basic Zero-Spend Budget); from the 3rd budget onward, it costs only $0.02/day.
- **AWS CloudTrail:** Viewing the last 90 days of Event History is completely free (S3 storage fees only apply if you create a long-term Trail or enable Data Events).
- **AWS Cost Explorer:** Viewing directly in the AWS Console is completely free (charges only apply to API queries).

---

### 5. Lessons Learned: Common Cost Management Pitfalls

- **Alerting Only on Actual Cost:** Waiting until actual spend hits 100% of your budget is often too late. Always configure at least two thresholds: **80% Actual** and **100% Forecasted**.
- **Forgetting IAM Billing Access:** By default, only the Root User can view Billing & Budgets. Enable *"IAM user and role access to Billing information"* in **Account Settings** so you can manage costs safely with an IAM User instead of using Root daily.
- **Billing Data Latency:** AWS Billing and Budgets do not update per second—there is a delay of several hours. Never rely solely on Budgets as an excuse to skip cleaning up immediately after a lab.
- **Searching Regions Manually One by One:** If you suspect forgotten resources across multiple Regions, use **AWS Resource Groups & Tag Editor** (select `All regions` and `All supported resource types`) to scan your entire account in one shot.

---

### 6. How to Verify

- **Set Up a Zero-Spend Budget:** Go to AWS Budgets, create a budget using the `Zero spend budget` template ($0.01 threshold), and enter your alert email.
- **Inspect CloudTrail Event History:** Open AWS CloudTrail, go to **Event history**, and filter by **Event name** (e.g., `RunInstances` or `AllocateAddress`) to view the timestamp, creator, and `Resource name`.
- **Inspect Cost Explorer:** Open AWS Cost Explorer and filter with `Group by: Service` and `Group by: Region` to check whether any unexpected services are running in the background.

---

### References

- AWS: [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- AWS: [Analyzing your costs with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- AWS: [Viewing recent management events with the console (CloudTrail)](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- AWS: [Well-Architected Framework – Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)

`#AWS` `#CostOptimization` `#AWSBudgets` `#AWSCloudTrail` `#CostExplorer` `#FinOps` `#AWSStudyGroup`
