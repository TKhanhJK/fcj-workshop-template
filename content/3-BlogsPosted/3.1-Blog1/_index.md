---
title: "Blog 1"
date: 2026-12-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API Hit by Request Spam and SQLi/XSS Attacks? How to Build a Multi-Layer Shield with AWS WAF and Amazon API Gateway Throttling

**Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/photo?fbid=1147474231331635&set=gm.2365038560927769&idorvanity=660548818043427)

When exposing an API to the internet (such as login, data lookup, or form submission endpoints), many systems stop at user authentication and input validation inside backend code.

However, a single bot spamming thousands of requests per second or scanning for SQL Injection (SQLi) and Cross-Site Scripting (XSS) vulnerabilities can quickly exhaust downstream resources (AWS Lambda, EC2, Database), causing service disruptions or unexpected AWS bill spikes. The standard solution on AWS is to build a multi-layer defense architecture: combining **AWS WAF** to filter Layer 7 application attacks and **Amazon API Gateway Throttling** to regulate traffic before requests ever reach the backend.

Synthesized from official AWS documentation, this post walks through how the two services work together, cost considerations, and common real-world configuration pitfalls to avoid.

---

### 1. The Problem: When the Backend Absorbs Every Request from the Internet

- **Cost Spikes & Resource Exhaustion (Denial of Wallet):** In Serverless (AWS Lambda) or Auto Scaling architectures, continuous bot spam triggers waves of new executions, driving up costs abruptly and exhausting database connections.
- **Application Vulnerabilities (SQLi, XSS):** Relying solely on backend code to sanitize inputs means even a small oversight can expose sensitive data.
- **The "Noisy Neighbor" Effect:** Without traffic limits, a single IP sending excessive requests can consume the processing capacity meant for all legitimate users.

---

### 2. Core Concepts to Master

- **AWS WAF & Web ACL:** A Layer 7 web application firewall that inspects HTTP/HTTPS packet contents based on a set of rules (Web ACL).
- **AWS Managed Rules:** Pre-configured rule groups maintained by AWS to rapidly block common attack patterns, such as `AWSManagedRulesCommonRuleSet` (OWASP, XSS protection) and `AWSManagedRulesSQLiRuleSet` (SQL Injection protection).
- **Rate-based Rule:** Automatically blocks IPs that exceed a request threshold within a sliding time window (5 minutes by default) and returns `HTTP 403 Forbidden`.
- **Amazon API Gateway Throttling (Token Bucket Algorithm):**
  - **Rate Limit:** Maximum steady-state average requests allowed per second (RPS).
  - **Burst Limit:** Maximum concurrent requests allowed during sudden, short-lived traffic spikes.
  - When exceeded, API Gateway automatically rejects requests with `HTTP 429 Too Many Requests`.

{{% notice tip %}}
**Simple Analogy:** Think of your Backend as the main lobby of a building. **AWS WAF** is the security screening gate that immediately stops anyone carrying prohibited items (SQLi/XSS) or causing a disturbance (spam IPs). **API Gateway Throttling** is the automatic turnstile that regulates how many people can enter per second so the lobby never gets overcrowded.
{{% /notice %}}

---

### 3. Multi-Layer Defense Architecture & Request Flow

![Multi-Layer Defense Architecture with AWS WAF and Amazon API Gateway Throttling](/images/3-BlogsPosted/3.1-Blog1/waf-apigw-architecture.jpg)

- **Layer 1 (AWS WAF):** Attached directly to the REST API Stage as the first inspection point. Requests containing malicious payloads or coming from spam IPs are blocked immediately with `403 Forbidden`, consuming zero backend resources.
- **Layer 2 (Amazon API Gateway):** Clean requests proceed to API Gateway to be checked against the Token Bucket (Rate & Burst Limit). If capacity thresholds are exceeded, the system returns `429 Too Many Requests`.
- **Layer 3 (Backend - Lambda / EC2):** Receives only sanitized requests within safe traffic limits.
- **Monitoring (Amazon CloudWatch):** Collects WAF Logs and API Gateway Metrics (`Count`, `4XXError`, `5XXError`) for visibility and automated alerting during attacks.

---

### 4. Cost & Performance

- **API Gateway Throttling is Free:** Built into API Gateway at no extra cost, making it ideal as a baseline protection layer for small projects or learning environments.
- **AWS WAF is NOT in the AWS Free Tier:** Charged a fixed monthly fee per Web ACL ($5/month), per Rule ($1/month), plus traffic-based pricing ($0.60 per 1 million requests).
- **Optimization Tip:** Blocking early at the edge directly reduces Lambda invocations and EC2 CPU load. When combining multiple rule groups into a single Web ACL, keep the total capacity under **1,500 WCU** (Web ACL Capacity Units) to avoid additional charges.

---

### 5. Lessons Learned: Common Configuration Pitfalls

- **Confusing REST API with HTTP API:** AWS WAF can only be attached directly to a REST API. If you use an HTTP API, you must place Amazon CloudFront in front of it and attach WAF to CloudFront.
- **Setting Burst Limit Too Low:** When loading a web page, browsers typically fire 4–5 API calls in parallel. Setting Burst Limit too low (e.g., 1 or 2) will cause legitimate users to repeatedly hit `429` errors.
- **Enabling Block Mode Without Count Mode First:** Turning on Block mode immediately with AWS Managed Rules on a live system risks blocking legitimate traffic (False Positives). Always start in **Count** mode to review logs and tune exclusions before switching to **Block**.
- **Forgetting Stage/Method-Level Limits:** By default, API Gateway throttling quotas are shared across the entire account per Region (10,000 RPS / 5,000 Burst). A single spammed API can exhaust the quota for every other API if you do not configure separate limits.

---

### 6. How to Verify

- **Verify AWS WAF:** Attach the SQLi and Common Rule Set in Block mode to a REST API Stage, then use Postman or `curl` to send a simulated attack parameter (e.g., an `id` parameter containing `1' OR '1'='1`). Expected result: `403 Forbidden` response and an entry logged under **Sampled Requests**.
- **Verify Throttling:** Temporarily set `Rate = 2` and `Burst = 2` on the Stage, then rapidly send 10 consecutive valid requests. Expected result: the first 2 requests return `200 OK`, and the remaining requests return `429 Too Many Requests`.
- **Cleanup:** After testing, remember to **Disassociate** and delete the **Web ACL** to stop AWS WAF charges.

---

### References

- AWS: [How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- AWS: [Using AWS WAF to protect your APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-aws-waf.html)
- AWS: [Throttle API requests for better throughput in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- AWS: [AWS WAF Pricing](https://aws.amazon.com/waf/pricing/)

`#AWS` `#AWSWAF` `#APIGateway` `#CloudSecurity` `#Serverless` `#CloudArchitecture` `#AWSStudyGroup` `#FCAJ` `#FirstCloudAIJourney`
