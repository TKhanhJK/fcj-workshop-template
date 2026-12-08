---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API Under Request Spam and SQLi/XSS Attacks? Building a Multi-Layer Shield with AWS WAF and Amazon API Gateway Throttling

When exposing an API to the public internet (such as login, lookup, or form-submission endpoints), many systems stop at user **Authentication** and input validation inside backend code.

In real-world deployments, however, a single automated bot sending thousands of requests per second or scanning for common vulnerabilities like **SQL Injection (SQLi)** and **Cross-Site Scripting (XSS)** can quickly exhaust downstream compute and data layers (**AWS Lambda**, **EC2**, or **Databases**), causing service outages or unexpected spikes in your AWS bill. The standard approach recommended by the **Security** and **Reliability** pillars of the **AWS Well-Architected Framework** is a **Defense-in-Depth** architecture: combining **AWS WAF** to filter malicious Layer 7 application traffic with **Amazon API Gateway Throttling** to regulate request rates before traffic ever reaches the backend.

Synthesized from official AWS documentation on **AWS WAF** and **Amazon API Gateway**, this article explains how the two services work together, how to balance security and cost, and common configuration pitfalls to avoid in practice.

---

## 1. The Problem: When the Backend Has to Absorb Every Internet Request

- **Resource Exhaustion and Cost Spikes (Denial of Wallet):** In Serverless (AWS Lambda) or Auto Scaling architectures, a bot flooding thousands of requests per second triggers massive concurrent executions, sharply inflating invocation costs and saturating database connections.
- **Application-Layer Vulnerabilities (SQLi, XSS):** Relying solely on backend application code to sanitize input means even one overlooked query parameter or missing encoding step can allow attackers to exfiltrate sensitive data.
- **The "Noisy Neighbor" Effect:** Without traffic rate limiting, a single IP address or client generating excessive requests can consume all available bandwidth and processing capacity, degrading the experience for legitimate users.

---

## 2. Core Concepts to Understand

- **AWS WAF (Web Application Firewall) & Web ACL:** A Layer 7 application firewall that inspects HTTP/HTTPS request components (Headers, URI, Query Strings, Body) against a rule set called a **Web ACL (Web Access Control List)**.
- **AWS Managed Rules:** Pre-built, automatically updated rule groups maintained by AWS to block common exploit patterns quickly, such as `AWSManagedRulesCommonRuleSet` (protecting against OWASP Top 10 and XSS) and `AWSManagedRulesSQLiRuleSet` (protecting against SQL Injection).
- **Rate-based Rule:** A rule that automatically tracks the request count from each IP address over a sliding time window (5 minutes by default). If an IP exceeds the threshold, AWS WAF automatically blocks it and returns `HTTP 403 Forbidden`.
- **Amazon API Gateway Throttling & the Token Bucket Algorithm:** A built-in rate control mechanism in API Gateway governed by two primary parameters:
  - **Rate Limit (Steady-state):** The maximum average number of requests allowed per second (Requests Per Second - RPS).
  - **Burst Limit:** The maximum number of concurrent requests that can be handled during a sudden traffic spike (corresponding to the maximum capacity of the "token bucket").
  - When incoming traffic exceeds these thresholds, API Gateway automatically rejects excess requests with `HTTP 429 Too Many Requests`.

{{% notice tip %}}
**Simple Analogy:** Think of your backend as the main lobby of a building. **AWS WAF** acts like the **security screening gate** at the entrance — immediately detecting and blocking anyone carrying prohibited items (SQLi/XSS) or repeatedly causing disturbances (spamming IPs). Once past security, **API Gateway Throttling** acts like a **revolving door**, allowing only a controlled number of visitors through per second so the lobby inside never becomes overcrowded.
{{% /notice %}}

---

## 3. Multi-Layer Defense Architecture & Request Flow

![Multi-layer API protection on AWS with AWS WAF and API Gateway Throttling](/images/3-BlogsPosted/3.1-Blog1/waf-apigw-architecture-en.jpg)

An HTTP/HTTPS request traverses **3 protection layers** and **1 monitoring layer**:

1. **Ingress Inspection & Attack Filtering at AWS WAF:** When a user or bot sends a request to the REST API, AWS WAF attached directly to the API Gateway Stage inspects the packet first. Any request containing SQLi/XSS payloads or originating from an IP exceeding the Rate-based Rule threshold is blocked immediately with `HTTP 403 Forbidden`, consuming neither API Gateway calls nor backend compute resources.
2. **Traffic Regulation at Amazon API Gateway:** Valid ("clean") requests proceed into API Gateway. Here, the Token Bucket algorithm enforces the configured Rate Limit and Burst Limit (at the Account, Stage, Method, or Usage Plan / API Key level). Requests exceeding the configured capacity receive `HTTP 429 Too Many Requests`.
3. **Business Logic Processing at the Backend:** Only requests that pass security inspection and stay within safe traffic limits are forwarded to **AWS Lambda** or **EC2** for processing and database interaction.
4. **Centralized Observability with Amazon CloudWatch:** WAF blocking logs (`WAF Logs` / `Sampled Requests`) and API Gateway metrics (`Count`, `4XXError`, `5XXError`) are streamed to CloudWatch for real-time visibility and automated alerting (**CloudWatch Alarms**) during anomalous traffic spikes or attacks.

---

## 4. Cost & Performance: Balancing Security with Budget

- **API Gateway Throttling Is Completely Free:** Throttling is built into Amazon API Gateway at no additional configuration cost. For small projects or learning environments, properly configured Throttling and Usage Plans alone significantly reduce overload risk.
- **AWS WAF Pricing Model (Important Note):** AWS WAF is **not included in the AWS Free Tier**. Costs include:
  - A monthly base fee per Web ACL (**$5/month**).
  - A fee per Rule (**$1/month** — standard AWS Managed Rules have no subscription fee, but still incur the per-rule charge).
  - A request-based fee (**$0.60 per 1 million requests**).
- **Optimizing Cost & Performance:** Dropping malicious traffic at the edge directly reduces AWS Lambda invocations and lowers CPU/RAM load on EC2 instances. Additionally, when combining multiple rule groups in a single Web ACL, keep total capacity under **1,500 WCU (Web ACL Capacity Units)** to avoid extra over-capacity charges.

---

## 5. Lessons Learned: Common Configuration Pitfalls

- **Confusing REST API with HTTP API:** AWS WAF can only be associated directly with **Amazon API Gateway REST APIs**. If your architecture uses **HTTP API** (the lighter, lower-cost option), you cannot attach AWS WAF directly; instead, place **Amazon CloudFront** in front of the HTTP API and attach AWS WAF to CloudFront.
- **Setting the Burst Limit Too Low:** Beginners often configure `Rate = 2` and `Burst = 1` assuming stricter numbers mean better security. In reality, when a legitimate user opens a web page, the browser often fires 4–5 parallel API requests simultaneously; an overly tight Burst Limit will cause genuine users to repeatedly hit `429` errors.
- **Enabling Block Mode Immediately Without Count Mode:** Turning on **Block** right away when applying AWS Managed Rules to a live system frequently causes **False Positives** (blocking legitimate requests that contain special characters in article text or JSON payloads). Best practice is to start in **Count** mode, inspect CloudWatch logs to fine-tune exclusions (**Exclusions**), and only then switch to **Block**.
- **Forgetting Stage/Method-Level Limits:** By default, API Gateway enforces a shared account-level throttle per AWS Region (`10,000 RPS / 5,000 Burst`). Without setting dedicated limits on each Stage or sensitive Method (such as `/login` or `/search`), a single spammed endpoint can exhaust the entire account quota and disrupt every other API in the same AWS account.

---

## 6. How to Verify?

### 6.1. Verify AWS WAF Blocking SQLi/XSS

1. Create a simple **REST API** in API Gateway and deploy it to a Stage (e.g., `dev`). Then create a **Web ACL** containing `AWSManagedRulesSQLiRuleSet` and `AWSManagedRulesCommonRuleSet` set to **Block** mode, and associate it with that Stage.
2. Send a simulated attack request using `curl` or Postman:

```bash
curl -i "https://<api-id>.execute-api.<region>.amazonaws.com/dev/items?id=1' OR '1'='1"
```

3. **Expected Result:** The endpoint returns `HTTP 403 Forbidden`, and the blocked event appears under **Sampled Requests** in the AWS WAF console.

### 6.2. Verify API Gateway Throttling

1. In the REST API Stage settings, temporarily configure `Rate = 2` and `Burst = 2`.
2. Send 10 valid requests consecutively within 1–2 seconds.
3. **Expected Result:** The first 2 requests return `HTTP 200 OK`, while the subsequent requests exceeding the limit immediately return `HTTP 429 Too Many Requests`.

### 6.3. Resource Cleanup

- **Disassociate** the Web ACL from the API Gateway Stage, then delete the **Web ACL** in AWS WAF and remove the **REST API** if it is no longer needed to stop hourly billing.

---

*In real-world AWS projects, do you prefer attaching AWS WAF directly to a REST API, or placing CloudFront + AWS WAF in front of an HTTP API to optimize cost? Feel free to share your experience!*

---

## References

- [AWS: How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)
- [AWS: Using AWS WAF to protect your APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-aws-waf.html)
- [AWS: Throttle API requests for better throughput in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- [AWS: AWS WAF Pricing](https://aws.amazon.com/waf/pricing/)
