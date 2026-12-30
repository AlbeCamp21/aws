# AWS Support Plans, Case Severity SLAs, and AWS Trusted Advisor

AWS Support is a Global operational support and advisory framework combining automated diagnostic tooling with tiered human engineering intervention across experimentation, production, and mission-critical workloads. This document defines the exact service boundaries of the four AWS Support plans, the five case-severity response-time SLAs, the functional separation between Technical Account Managers (TAMs) and AWS Support Concierge, and the inspection mechanics of AWS Trusted Advisor.

## Table of Contents

* AWS Support Architecture and Workload Alignment
* Core AWS Support Resources and Specialist Roles
* Four AWS Support Plans: Capabilities and Selection Logic
* Case Severity Levels and Response-Time SLA Matrix
* Certification Exam Case Analysis: AWS Trusted Advisor Pattern
* Key Architectural Trade-Offs & Technical Edge Cases

## AWS Support Architecture and Workload Alignment

### What It Is

**AWS Support** is a **Global** account-level operational support service that pairs programmatic health and best-practice telemetry (AWS Trusted Advisor, AWS Personal Health Dashboard, and AWS Service Health Dashboard) with reactive incident-response engineering and proactive architectural advisory roles.

> [!NOTE]
> **Service Scope & API Endpoint:** AWS Support operates at **Global** account scope across all AWS Regions. Programmatic interaction through the AWS Support API (`support:*`)—including automated Trusted Advisor check retrieval and programmatic support case creation—targets the `us-east-1` (N. Virginia) endpoint and requires **Business** or **Enterprise** Support.

### How It Aligns to Workload Lifecycle Stages

AWS structures support tiers directly around three operational lifecycle stages rather than raw resource volume alone:

1. **Experimentation with AWS:** Accounts running proof-of-concept deployments, sandbox testing, or early non-production development where temporary downtime does not impact end-user revenue or external SLAs (**Basic** or **Developer** Support).
2. **Production Use of AWS:** Accounts operating live customer-facing workloads across multiple AWS services requiring continuous 24/7 incident response, third-party software interoperability troubleshooting, and automated full-stack best-practice inspection (**Business** Support).
3. **Business-Critical / Mission-Critical Use of AWS:** Accounts running revenue-critical, regulated, or high-throughput production systems where service unavailability creates immediate enterprise risk, requiring 15-minute incident response, proactive architectural governance, and dedicated operational oversight (**Enterprise** Support).

## Core AWS Support Resources and Specialist Roles

### AWS Trusted Advisor

* **What It Is:** An automated, online best-practice inspection service (Global scope) that continuously evaluates an AWS account's active resource configurations against AWS engineering standards.
* **How It Works:** Trusted Advisor executes read-only configuration inspections across an account's deployed resources and categorizes findings into actionable optimization recommendations across five core operational domains:
    * **Cost Optimization:** Identifies idle or underutilized resources (such as low-utilization EC2 instances or unassociated Elastic IP addresses) to reduce monthly spend.
    * **Performance:** Detects throughput bottlenecks and suboptimal resource sizing to increase workload responsiveness.
    * **Security:** Generates **infrastructure security optimization recommendations** (such as flagging overly permissive Security Group rules, public Amazon S3 bucket permissions, or root account MFA gaps).
    * **Fault Tolerance:** Detects single points of failure, missing backups, or multi-AZ redundancy gaps to improve resilience.
    * **Service Limits (Service Quotas):** Monitors resource consumption approaching soft account service quotas.


* **How It Connects:** Integrates with the AWS Support API (`support:*`) on Business and Enterprise plans, enabling automated export of check results or event-driven remediation pipelines via Amazon EventBridge.
* **Access Tier Boundary:** **Basic** and **Developer** plans provide access to **6 core Trusted Advisor checks** (focused on foundational security and service limits). **Business** and **Enterprise** plans unlock the **full set of Trusted Advisor checks** across all optimization categories.

### Technical Account Manager (TAM)

* **What It Is:** A designated AWS solutions engineering specialist assigned as the primary technical point of contact for an organization (exclusive to **Enterprise Support**).
* **How It Works:** Operates proactively rather than solely reacting to outage tickets. A TAM conducts architecture reviews, guides cloud migration and major launch event readiness, coordinates AWS subject-matter experts during complex incidents, and drives continuous performance, security, and cost optimization across the account portfolio.
* **Where, When, and Anti-Patterns:** Engage a TAM for proactive architectural governance, scaling-event preparation, and multi-service reliability reviews. Do not route routine billing invoices or payment-method modifications to a TAM; those belong to AWS Support Concierge.

### AWS Support Concierge

* **What It Is:** A dedicated team of AWS billing and account specialists (included with **Enterprise Support**).
* **How It Works:** Provides rapid, prioritized analysis and resolution for all **non-technical** billing and account inquiries—including invoice discrepancies, payment processing, account ownership transfers, and Consolidated Billing administrative queries.
* **Why Support Concierge Instead of TAM:** Separates financial/administrative account operations from technical architecture and incident engineering, ensuring billing inquiries are resolved rapidly without consuming technical engineering bandwidth.

### AWS Personal Health Dashboard & Service Health Dashboard

* **AWS Service Health Dashboard (Global Public Status):** Publishes real-time, general availability and operational status across all AWS services and Regions globally.
* **AWS Personal Health Dashboard (Account-Specific Telemetry):** Provides personalized, real-time alerts and remediation guidance strictly when an AWS infrastructure event, scheduled maintenance window, or hardware degradation directly affects resources deployed in the user's specific AWS account.
* **Availability:** Both dashboards are included at no additional cost starting with **Basic Support** and across all paid plans.

> [!TIP]
> **Programmatic Inspection via AWS CLI:** On accounts subscribed to **Business** or **Enterprise** Support, engineering teams can enumerate all available AWS Trusted Advisor checks programmatically via the `us-east-1` control plane:
> ```bash
> aws support describe-trusted-advisor-checks \
>   --language en \
>   --region us-east-1
> 
> ```
> 
> 

## Four AWS Support Plans: Capabilities and Selection Logic

### AWS Support Plans Comprehensive Feature Comparison

| Support Plan | Target Workload Stage | Technical Support Hours | Trusted Advisor Access | TAM & Support Concierge | Fastest Response-Time SLA |
| --- | --- | --- | --- | --- | --- |
| **Basic Support** | Experimentation, evaluation, and personal/sandbox learning | None (24/7 customer service for billing & account inquiries only) | **6 core checks** only | Neither | No technical case SLA |
| **Developer Support** | Early development and non-production testing | Business hours (email access to Cloud Support Associates) | **6 core checks** only | Neither | **≤ 12 hours** (`Normal` severity) |
| **Business Support** | Production workloads running multiple AWS services extensively | **24/7** (phone, chat, and web access to Cloud Support Engineers) | **Full set of checks** | Neither | **≤ 1 hour** (`Urgent` severity) |
| **Enterprise Support** | Business-critical and mission-critical production workloads | **24/7** (phone, chat, and web access to Senior Cloud Support Engineers) | **Full set of checks** | **Designated TAM** + **AWS Support Concierge** | **≤ 15 minutes** (`Critical` severity) |

### AWS Support Plan Selection Decision Tree

```mermaid
flowchart TD
    A["Workload Support Assessment"] --> B{"Need Technical Case Support?"}
    B -- "No" --> C["Basic Support (Forums, Docs, Personal Health Dashboard, 6 Core TA Checks)"]
    B -- "Yes" --> D{"Production Workload?"}
    D -- "No" --> E["Developer Support (Business Hours: 12h Normal / 24h Low)"]
    D -- "Yes" --> F{"Need 15-min Critical SLA + Designated TAM + Concierge?"}
    F -- "No" --> G["Business Support (24/7: 1h Urgent, Full Trusted Advisor)"]
    F -- "Yes" --> H["Enterprise Support (24/7: 15m Critical, Designated TAM, Concierge)"]

```

### Decision Tree Evaluation Flow

1. **Technical Case Requirement Gate:** Evaluate whether the account requires direct engineering case submission to AWS Cloud Support. If only 24/7 account/billing customer service, documentation, whitepapers, support forums, the Personal Health Dashboard, and 6 core Trusted Advisor checks are required, select **Basic Support**.
2. **Environment Criticality Gate:** If technical case support is required, determine whether the workload is non-production (early development or testing). Non-production environments that tolerate business-hours-only response times (`≤ 12 hours` Normal, `≤ 24 hours` Low) map to **Developer Support**.
3. **Mission-Critical SLA & Proactive Governance Gate:** For live production workloads, evaluate whether the business requires a **≤ 15-minute** Critical outage response SLA, proactive architectural governance via a designated **Technical Account Manager (TAM)**, launch/migration event management, and **AWS Support Concierge**.
    * If **No**, select **Business Support** as the most cost-effective plan delivering 24/7 technical support (`≤ 1 hour` Urgent SLA) and full AWS Trusted Advisor coverage.
    * If **Yes**, select **Enterprise Support**.



> [!WARNING]
> **Account-Level Plan Enrollment Under Consolidated Billing:** AWS Support plans apply per AWS account unless enrolled under an organization-wide Enterprise Support agreement. Leaving a production member account on **Basic Support** while only the management account holds Business or Enterprise Support results in zero technical case SLA coverage for outages inside that production account.

## Case Severity Levels and Response-Time SLA Matrix

AWS classifies every technical support ticket into one of **five deterministic severity levels** based strictly on business and application availability impact. Eligibility to open higher-severity tickets—and the maximum initial response time guaranteed by AWS—is governed directly by the account's active Support plan.

### Case Severity Levels and Response-Time SLA Matrix

| Severity Level | Operational Impact Definition | Basic | Developer (Business Hours) | Business (24/7) | Enterprise (24/7) |
| --- | --- | --- | --- | --- | --- |
| **Critical** | Business is at risk; critical application functions are unavailable | Not available | Not available | Not available | **≤ 15 minutes** |
| **Urgent** | Business is significantly impacted; important application functions are unavailable | Not available | Not available | **≤ 1 hour** | **≤ 1 hour** |
| **High** | Important application functions are impaired or degraded | Not available | Not available | **≤ 4 hours** | **≤ 4 hours** |
| **Normal** | Non-critical functions behaving abnormally, or time-sensitive development question | Not available | **≤ 12 hours** | **≤ 12 hours** | **≤ 12 hours** |
| **Low** | General development question or feature request | Not available | **≤ 24 hours** | **≤ 24 hours** | **≤ 24 hours** |

> [!IMPORTANT]
> **SLA Semantics:** Response-time SLAs specify the maximum elapsed time before an AWS Cloud Support engineer provides an **initial response** to the opened case—not guaranteed time to full incident resolution. Furthermore, **Developer Support** SLAs (`≤ 12 hours` Normal, `≤ 24 hours` Low) operate strictly during local **business hours**, whereas **Business** and **Enterprise** SLAs operate **24/7/365**.

### Technical Artifact: Opening a Support Case via AWS CLI

```bash
aws support create-case \
  --subject "Production RDS Multi-AZ Failover Latency Degradation" \
  --service-code "amazon-relational-database-service-postgresql" \
  --category-code "performance" \
  --severity-code "high" \
  --communication-body "Elevated write latency observed after automated failover in us-east-1." \
  --language "en" \
  --region us-east-1

```

> [!CAUTION]
> **Severity Inflation Anti-Pattern:** Opening non-critical development inquiries under `urgent` or `critical` severity codes to bypass standard queues violates AWS Support operational guidelines and triggers immediate severity reclassification by Cloud Support Engineers. Always map ticket severity strictly to actual production availability impact.

## Certification Exam Case Analysis: AWS Trusted Advisor Pattern

A high-frequency certification pattern tests whether an architect can isolate **AWS Trusted Advisor** from pricing APIs and compute purchasing options when a prompt asks for automated optimization recommendations.

### Representative Exam Scenario

**Question:** *Which AWS service provides infrastructure security optimization recommendations?*

* **Option A — AWS Price List API:** Incorrect. A programmatic query interface returning static, current pricing tables for AWS services and SKUs; it does not inspect deployed account infrastructure or generate security recommendations.
* **Option B — Reserved Instances:** Incorrect. A billing discount and capacity reservation purchasing model (1-year or 3-year commitment) for services such as Amazon EC2 and Amazon RDS; it performs zero security or configuration inspection.
* **Option C — AWS Trusted Advisor:** **Correct.** Trusted Advisor inspects live AWS account environments against AWS best practices and explicitly generates automated **recommendations** for **infrastructure security optimization**, cost optimization, performance, fault tolerance, and service limits.
* **Option D — Amazon EC2 Spot Fleet:** Incorrect. A compute orchestration mechanism that automatically launches and maintains a target capacity of Amazon EC2 Spot Instances (and optionally On-Demand Instances) at the lowest price; it does not audit account security posture.

### Keyword-to-Service Disambiguation Rule

Whenever an architectural requirement or certification question contains the phrase **"automated recommendations"** paired with any combination of **infrastructure security optimization**, **cost reduction**, **performance improvement**, **fault tolerance**, or **service limits**, the target service is **AWS Trusted Advisor**.

## Key Architectural Trade-Offs & Technical Edge Cases

### 1. Basic Support Has Zero Technical Case Support

* **Architectural Rule:** **Basic Support** includes 24/7 customer service for **billing and account** questions, AWS documentation, whitepapers, support forums, the **Personal Health Dashboard**, the **Service Health Dashboard**, and **6 core AWS Trusted Advisor checks**. It provides **zero** access to technical support cases.
* **Exam Trap:** Do not confuse *"24/7 customer service"* on Basic Support with *"24/7 technical support."* Opening even a `Low`-severity technical question requires at least **Developer Support**.

### 2. Lowest-Cost Plan for 24/7 Production Support (Business vs. Enterprise)

* **Architectural Rule:** **Business Support** is the lowest-cost support tier providing **24/7 technical support** (`Urgent ≤ 1 hour`, `High ≤ 4 hours`), access to the **AWS Support API**, and the **full set of AWS Trusted Advisor checks**.
* **Exam Trap:** If a scenario asks for *"the most cost-effective support plan for a production workload requiring 24/7 technical support or full Trusted Advisor checks,"* the correct answer is **Business Support**—**not** Enterprise Support. Select **Enterprise Support** strictly when the requirements explicitly demand a **≤ 15-minute `Critical` SLA**, a designated **Technical Account Manager (TAM)**, **AWS Support Concierge**, or managed launch/migration event support.

### 3. AWS Trusted Advisor vs. Specialized Security and Billing Services

* **Architectural Rule:** **AWS Trusted Advisor** provides cross-pillar, best-practice **configuration recommendations** (Security, Cost, Performance, Fault Tolerance, Service Limits).
* **Exam Trap:** Do not confuse Trusted Advisor with **AWS Cost Explorer** (which visualizes 13-month historical spend trends and 3-month forecasts rather than auditing security/fault-tolerance configurations), **AWS Shield** (DDoS protection), or **Amazon Inspector** (automated OS/container/Lambda vulnerability scanning).

### 4. TAM vs. AWS Support Concierge Role Boundary

* **Architectural Rule:** Both roles are included with **Enterprise Support**, but their operational domains are mutually exclusive:
* **Technical Account Manager (TAM):** Proactive **technical** architecture reviews, optimization guidance, launch/migration readiness, and operational best practices.
* **AWS Support Concierge:** Rapid resolution of **non-technical** billing, invoicing, and account administration inquiries.


* **Exam Trap:** Any scenario asking for an Enterprise Support specialist to *"resolve billing and account questions quickly"* maps to **AWS Support Concierge**, whereas *"proactive architectural guidance and launch planning"* maps to a **Technical Account Manager (TAM)**.