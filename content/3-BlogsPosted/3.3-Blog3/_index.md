---
title: "Blog 3"
date: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Automated Customer Sentiment Analysis Without Training Models Using Amazon Comprehend and AWS Lambda

**Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/photo?fbid=1152732244139167&set=gm.2370345617063730&idorvanity=660548818043427)

E-commerce platforms and service apps receive thousands of customer comments and reviews every day. Attempting to automatically classify sentiment (positive, negative, neutral) by collecting data, labeling it, and training an NLP model from scratch costs engineering teams significant time and ongoing 24/7 GPU server expenses.

A lightweight **Serverless AI** alternative on AWS combines **Amazon Comprehend** (a fully managed NLP service) with **AWS Lambda** and **Amazon API Gateway**. The system scales automatically with traffic, requires zero server management, and charges strictly for the text processed.

Synthesized from official AWS documentation, this post walks through designing a Serverless sentiment analysis pipeline, character-unit pricing, and real-world pitfalls when processing Vietnamese text.

---

### 1. The Problem: Barriers to Building an NLP System from Scratch

- **High Infrastructure & Maintenance Costs:** Keeping GPU servers running to serve ML models even during off-peak hours wastes a large portion of the budget.
- **Data & Language Complexity:** User comments span multiple languages and vary widely in length; maintaining model accuracy requires specialized ML talent.
- **Difficulty Scaling During Traffic Spikes:** During major sales events, surges in customer reviews can overwhelm analytics services without auto-scaling architecture.

---

### 2. Core Concepts to Master

- **Amazon Comprehend:** A fully managed Natural Language Processing (NLP) service from AWS that extracts `Sentiment`, `Entities`, `Key Phrases`, and dominant language via API without training your own model.
- **Sentiment Output (`Sentiment` & `SentimentScore`):** Returns one of 4 labels—`POSITIVE`, `NEGATIVE`, `NEUTRAL`, or `MIXED`—along with 4 confidence probability scores.
- **3 Primary API Modes:**
  - `DetectSentiment`: Synchronous processing for a single document, ideal for real-time applications.
  - `BatchDetectSentiment`: Synchronous processing for up to 25 documents per call, reducing latency and network overhead.
  - `StartSentimentDetectionJob`: Asynchronous processing for massive datasets stored in Amazon S3.

{{% notice tip %}}
**Simple Analogy:** Training your own model is like opening a translator training academy and paying fixed monthly salaries, whereas **Amazon Comprehend** is like hiring an expert analyst per page—send text in, get results immediately, and pay nothing when idle.
{{% /notice %}}

---

### 3. Serverless NLP Architecture & Request Flow

![Serverless Sentiment Analysis Architecture on AWS with Amazon Comprehend and AWS Lambda](/images/3-BlogsPosted/3.3-Blog3/comprehend-lambda-architecture.jpg)

- **Step 1 (Request Ingestion):** The Client (Web / Mobile) sends customer review text to Amazon API Gateway via the `POST /analyze` endpoint.
- **Step 2 (Validation & Orchestration in AWS Lambda):** API Gateway invokes AWS Lambda, which validates the input text (non-empty, within UTF-8 byte limits) and determines the source language.
- **Step 2b (Intermediate Translation for Vietnamese):** Because the sentiment analysis API does not directly support Vietnamese, Lambda calls **Amazon Translate** to quickly translate text from Vietnamese (`vi`) to English (`en`).
- **Step 3 (Sentiment Analysis):** Lambda calls Amazon Comprehend's `DetectSentiment` API to obtain the sentiment label and confidence scores, then returns the JSON response to the Client.
- **Monitoring (Amazon CloudWatch):** All Lambda execution logs and errors are sent to CloudWatch for observability and alerting.

---

### 4. Cost & Performance: Character-Unit Pricing

- **Unit-Based Pricing:** Amazon Comprehend charges in units of **100 characters = 1 Unit**, with a minimum charge of **3 Units** (300 characters) per request.
- **AWS Free Tier:** New accounts receive **50,000 Units/month** free for core text analysis APIs during the first 12 months—ideal for student projects and hands-on experiments.
- **Cost Optimization Tips:** Filter out overly short or meaningless comments in Lambda before calling Comprehend (since a 10-character input is still billed as the 300-character minimum), and prefer `BatchDetectSentiment` or Async Jobs for large historical datasets.

---

### 5. Lessons Learned: Common Implementation Pitfalls

- **Confusion Around Vietnamese Support:** The language detection API (`DetectDominantLanguage`) supports Vietnamese (`vi`), but `DetectSentiment` currently supports only a core set of languages (such as English, Japanese, Korean, Chinese, etc.). Passing `vi` directly to `DetectSentiment` throws a `ValidationException`; use Amazon Translate as a bridge.
- **Exceeding the 5,000-Byte (UTF-8) Limit:** Each synchronous `DetectSentiment` request accepts at most **5,000 bytes** (not 5,000 characters—accented Vietnamese characters and emojis take multiple bytes). Failing to validate and truncate in Lambda causes a `TextSizeLimitExceededException`.
- **Missing Least-Privilege IAM Permissions for Lambda:** Omitting `comprehend:DetectSentiment` (and `translate:TranslateText` when translating) from the Lambda IAM Execution Role results in `AccessDeniedException`.
- **Not Handling Rate Limits (`ThrottlingException`):** When traffic spikes beyond Comprehend's TPS limit, implement retries with **Exponential Backoff** or buffer requests using an **Amazon SQS** queue.

---

### 6. How to Verify

- **Quick Check with AWS CLI:** Run `aws comprehend detect-sentiment` with language `en` and a mixed review (e.g., `"The product is great, but the delivery was late."`) to confirm the response returns `MIXED` along with all 4 `SentimentScore` values.
- **Verify the Vietnamese Flow:** Send a Vietnamese review through `API Gateway -> Lambda` (integrating Amazon Translate and Amazon Comprehend), then inspect **CloudWatch Logs** to verify both the intermediate translation and final sentiment output.
- **Cleanup:** Because the architecture is fully Serverless, it incurs no idle charges when there are no requests; simply delete the API Gateway and Lambda function when no longer needed.

---

### References

- AWS: [What is Amazon Comprehend?](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
- AWS: [Determining sentiment (Amazon Comprehend)](https://docs.aws.amazon.com/comprehend/latest/dg/how-sentiment.html)
- AWS: [Languages supported in Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html)
- AWS: [Amazon Comprehend Pricing](https://aws.amazon.com/comprehend/pricing/)

`#AWS` `#AmazonComprehend` `#AWSLambda` `#Serverless` `#CloudAI` `#NLP` `#AWSStudyGroup` `#FCAJ` `#FirstCloudAIJourney`
