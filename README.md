# Security Automations for AWS WAF

An automated, serverless cloud security solution deployed on AWS that protects web applications from common web-based exploits (SQL Injection, Cross-Site Scripting, HTTP Floods, Bad Bots, and Vulnerability Scanners) in real time.

---

## Problem Statement & Solution

### The Problem

Modern web applications face automated attacks—such as botnets, SQL injection (SQLi), and Cross-Site Scripting (XSS)—that execute in milliseconds. Traditional static firewalls require manual monitoring and rule updates, leaving a security gap and creating operational overhead for engineering teams.

### The Solution

By deploying **Security Automations for AWS WAF (v4.1.3)** via **AWS CloudFormation**, this project establishes a centralized, self-updating Web Access Control List (Web ACL). It combines edge-level traffic filtering with a serverless log-analysis pipeline (**Kinesis Data Firehose → S3 → Athena → Lambda → DynamoDB**) to dynamically detect suspicious behavior, block malicious IP addresses, and automatically expire temporary bans.

---

## System Architecture

![System Architecture Diagram](assets/architecture-diagram.jpeg)

### How It Works

1. **Traffic Filtering (The Shield):** Incoming HTTP/HTTPS requests to **Amazon CloudFront** are inspected by **AWS WAF** against preconfigured rules (AWS Managed Rules, SQLi, XSS, HTTP Flood Rate-Based, Bad Bots Honeypot, IP Reputation Lists, and Scanner/Probe detection).
2. **Real-Time Log Streaming (The Recorder):** AWS WAF streams full traffic logs via **Amazon Kinesis Data Firehose** into **Amazon S3** buckets for durable, partitioned storage.
3. **Automated Threat Detection (The Detective):** **AWS Lambda** functions and **Amazon Athena** analyze S3 access logs to identify anomalous patterns (e.g., high-rate HTTP floods, abnormal errors, or vulnerability scanners).
4. **Dynamic IP Retention & Cleanup (The Enforcer):** Malicious IPs are automatically added to the AWS WAF Denied List. **Amazon EventBridge** and **Amazon DynamoDB** track IP retention durations, triggering Lambda functions to remove expired blocks automatically.

---

## Implementation & AWS Console Walkthrough

### 1. Infrastructure as Code (CloudFormation Outputs)

The entire security stack (`v4.1.3`) was provisioned automatically using AWS CloudFormation, generating the Web ACL, Bad Bot Honeypot endpoint (`/ProdStage`), and dedicated S3 access log bucket.

![CloudFormation Stack Outputs](assets/cloudformation-outputs.png)

### 2. Automated Serverless Functions (AWS Lambda)

CloudFormation deployed specialized Lambda functions to handle rule configuration, hourly third-party IP reputation checks (Spamhaus DROP/EDROP, Proofpoint, Tor exit nodes), and automated access log parsing.

![Deployed AWS Lambda Functions](assets/lambda-functions.png)

### 3. Demo Web Application Hosting (Amazon S3 + CloudFront)

A static demo website (`index.html`, `error.html`, and `honeypot.html`) was hosted in Amazon S3 (`my-waf-demo-website-2026`) and routed through an Amazon CloudFront distribution protected by the AWS WAF Web ACL.

![Amazon S3 Static Website Bucket](assets/s3-demo-bucket.png)

![CloudFront Origin Configuration](assets/cloudfront-origin.png)

---

## 📊 Output & Attack Simulation Results

To validate the deployed rules, the CloudFront-fronted demo application was targeted with simulated **SQL Injection (SQLi)**, **Cross-Site Scripting (XSS)**, and **HTTP Flood** traffic.

### Key Test Metrics

- **Total Requests Evaluated:** `327`
- **Legitimate Requests Allowed:** `163`
- **Malicious Requests Blocked:** `164` _(intercepted by `SqlInjectionRule`, `XssRule`, and `HttpFloodRateBasedRule`)_
- **Custom Response:** Blocked requests were terminated at the edge and served a custom `403 - Access Blocked` page (`error.html`).

### WAF Dashboard & Sequential Rule Evaluation

![AWS WAF Dashboard Summary and Sankey Flow](assets/waf-dashboard-summary.png)

### Traffic Insights & Threat Intelligence Overview

![AWS WAF Traffic Insights](assets/waf-traffic-insights.png)

### Real-Time Action Totals & Rule Metrics

![AWS WAF Action Totals and Rule Metrics](assets/waf-metrics-graphs.png)

### Sampled Request Logs

![AWS WAF Sampled Requests](assets/waf-sampled-requests.png)

---

## 🛠️ Tech Stack & AWS Services

| Category                | AWS Service / Tool                              | Role in Architecture                                                                       |
| :---------------------- | :---------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **Core Security**       | AWS WAF, AWS Shield                             | Edge-level traffic inspection, exploit blocking (SQLi/XSS/HTTP Flood), and DDoS mitigation |
| **Content Delivery**    | Amazon CloudFront                               | Global CDN routing and edge security integration                                           |
| **Logging & Analytics** | Kinesis Data Firehose, Amazon S3, Amazon Athena | Real-time log streaming, durable storage, and serverless SQL log querying                  |
| **Automation & State**  | AWS Lambda, Amazon EventBridge, Amazon DynamoDB | Automated log parsing, hourly IP reputation updates, and temporary IP ban expiration       |
| **Monitoring & IaC**    | Amazon CloudWatch, AWS CloudFormation, IAM      | Real-time metrics/dashboards, automated provisioning, and least-privilege access           |
| **Demo Frontend**       | HTML5, CSS3, JavaScript                         | Simulated vulnerable endpoints (`/search`, `/login`, `/comment`, `/api/user`) + Honeypot   |

---

## 📁 Repository Structure

```text
├── assets/
│   ├── architecture-diagram.png    # System architecture diagram
│   ├── cloudformation-outputs.png  # CloudFormation stack outputs (WebACL, Honeypot, S3)
│   ├── lambda-functions.png        # Deployed AWS Lambda automation functions
│   ├── s3-demo-bucket.png          # S3 static website bucket (index, error, honeypot)
│   ├── cloudfront-origin.png       # CloudFront S3 static website origin setup
│   ├── waf-dashboard-summary.png   # WAF Summary (327 total / 164 blocked) & rule flow
│   ├── waf-traffic-insights.png    # Full WAF traffic insights dashboard
│   ├── waf-metrics-graphs.png      # Action totals & per-rule spike graphs
│   ├── waf-sampled-requests.png    # Sampled WAF request inspection logs
├── demo-app/
│   ├── index.html                  # Demo web app with Search, Login, Comment & API forms
│   ├── error.html                  # Custom 403 Access Blocked response page
│   └── aws.html                    # WAF protection test page
├── docs/
│   ├── CSM_Project_Report.pdf      # Full project case study report
│   ├── CSM_Project_PPT.pdf         # Project presentation slides
└── README.md
```

---

## 🚀 Future Enhancements

- **ML-Based Threat Detection:** Integrate **Amazon GuardDuty** or **Amazon SageMaker** to predict zero-day anomalies beyond static SQL log queries.
- **Executive Dashboards:** Connect Athena/S3 logs to **Amazon QuickSight** for interactive security visualization and reporting.
- **CI/CD & DevSecOps:** Automate WAF rule updates and regression testing via GitHub Actions on every code push.
- **Multi-Region Resilience:** Extend deployment across multiple AWS regions for global high availability.

---

## 👥 Contributors (Team CloudX)

- **Kruthika S** (`1RVU23CSE228`)
- **Nandisa Das** (`1RVU23CSE301`)
- **Nikhita K Nagavar** (`1RVU23CSE309`)

**Faculty Guide:** Prof. Aparna R — School of Computer Science and Engineering, RV University.
