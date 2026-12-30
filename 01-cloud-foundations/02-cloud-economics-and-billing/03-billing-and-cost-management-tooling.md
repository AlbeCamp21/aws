# AWS Billing and Cost Management: Visibility, Forecasting, Alerting, and Reporting

AWS Billing and Cost Management is the centralized global control plane for metering, reconciling, forecasting, alerting on, and exporting cloud expenditure across single AWS accounts and multi-account Consolidated Billing structures. This document specifies the exact architectural mechanics, temporal horizons, data granularities, integration boundaries, and operational selection criteria across the AWS Billing Dashboard, AWS Bills, AWS Cost Explorer, AWS Budgets, and AWS Cost and Usage Reports (CUR).

## Table of Contents

* AWS Billing and Cost Management Architecture & Telemetry Pipeline
* AWS Billing Dashboard
* AWS Bills: Invoice and Account Reconciliation
* AWS Cost Explorer: Interactive Trend Analysis and Forecasting
* AWS Budgets: Proactive Threshold Tracking and Alerting
* AWS Cost and Usage Report (CUR): Granular Line-Item Telemetry
* Tool Selection and FinOps Operational Routing
* Key Architectural Trade-Offs & Technical Edge Cases

## AWS Billing and Cost Management Architecture & Telemetry Pipeline

**AWS Billing and Cost Management** is a **Global** AWS control-plane service that ingests metered resource consumption events emitted by regional and global AWS services, applies account-level pricing rules (On-Demand rates, Reserved Instance discounts, Savings Plans, tiered volume pricing, and AWS Marketplace subscriptions), and exposes structured financial telemetry across five specialized operational interfaces.

> [!NOTE]
> **Service Scope & Control-Plane Locality:** AWS Billing and Cost Management is a **Global** service aggregating usage across all enabled AWS Regions and Availability Zones. Its programmatic API endpoints (such as Cost Explorer `ce` and Budgets `budgets`) are served from the `us-east-1` (N. Virginia) control plane, while downstream storage and notification targets—specifically Amazon S3 buckets for CUR delivery and Amazon SNS topics for budget alerts—remain **Regional** resources.

```mermaid
flowchart LR
    A["Active AWS Account / Linked Accounts Usage"] --> B["AWS Billing & Cost Management Engine"]
    B --> C["AWS Bills (Monthly Invoices by Service / Region / Account)"]
    B --> D["AWS Cost Explorer (13-Month History + 3-Month Forecast Charts)"]
    B --> E["AWS Budgets (Actual / Forecast Thresholds)"]
    E --> E1["Email Notifications"]
    E --> E2["Amazon SNS Topics"]
    B --> F["AWS Cost and Usage Report (Hourly / Daily Line Items)"]
    F --> F1["Customer-Designated Amazon S3 Bucket"]

```

### Telemetry Pipeline Execution Flow

1. **Metering Ingestion:** Every active AWS service (compute, storage, networking, databases, API calls) emits continuous usage records tagged with account ID, AWS Region, Availability Zone, API operation, usage type, and user-activated cost allocation tags into the **AWS Billing & Cost Management Engine**.
2. **Rating and Consolidation:** The billing engine aggregates usage across either a standalone account or all linked member accounts under a Consolidated Billing management account (detailed in `02-aws-organizations-and-consolidated-billing.md`), applies applicable volume tiers and commitment discounts, and computes estimated and finalized charges.
3. **Invoice Generation (`AWS Bills`):** The engine compiles finalized monthly statements and current-period running totals itemized by AWS Service, AWS Marketplace subscription, AWS Region, and linked account.
4. **Interactive Analytics (`AWS Cost Explorer`):** The engine populates an interactive time-series analytical datastore supporting up to **13 months** of historical cost inspection and **3 months** of statistical spend forecasting at monthly or daily granularity.
5. **Threshold Evaluation (`AWS Budgets`):** AWS Budgets continuously evaluates configured cost or usage limits against both actual metered spend and Cost Explorer's forecasting output, dispatching alerts via **Email** or **Amazon Simple Notification Service (Amazon SNS)** when thresholds are breached.
6. **Raw Line-Item Export (`AWS Cost and Usage Report`):** Up to **once per day**, the billing engine serializes the complete hourly or daily line-item dataset into files and publishes them automatically to a customer-designated **Amazon S3 bucket** for programmatic downstream analytics.

### Core Capabilities Across the Control Plane

* **Invoice Payment and Tax Management:** Manages payment methods, tax settings, purchase orders, and downloadable monthly PDF invoices.
* **Customizable Time Granularity:** Supports filtering and grouping cost and usage records at **monthly** or **daily** granularity in interactive console views, and down to **hourly** granularity in exported CUR files.
* **Multi-Dimensional Filtering and Grouping:** Slices expenditure across service, Region, Availability Zone, linked account, usage type, API operation, and activated cost allocation tags.

## AWS Billing Dashboard

### What It Is

The **AWS Billing Dashboard** is the default summary landing view inside the AWS Billing and Cost Management console (Global scope). It provides an immediate, read-only snapshot of current-period spend velocity and service concentration without requiring custom query configuration.

### How It Works

The dashboard aggregates pre-computed billing metrics into two primary visual widgets:

* **Spend Summary:** Renders three comparative currency figures side by side:
  * **Last Month:** Finalized total expenditure from the immediately preceding billing cycle (for example, $8,254.32).
  * **Month-to-Date:** Current estimated accrued charges for the active billing cycle (for example, $7,453.31).
  * **Forecast:** Statistical projection of total end-of-month expenditure based on current month-to-date consumption velocity (for example, $7,974.19).


* **Month-to-Date Spend by Service:** Renders a proportional distribution chart isolating the highest-spend services for the active month (such as Amazon EC2, Amazon RDS, Amazon ElastiCache, Amazon DynamoDB, Other Services, and Tax).

### How It Connects

The dashboard acts as the navigation hub to deeper cost-management workflows:

* Links directly to **AWS Budgets** for setting spend/usage guardrails.
* Links to **AWS Cost Explorer** for multi-month trend analysis, Reserved Instance (RI) Utilization and Coverage reports, and RI purchase recommendations.
* Links to **AWS Cost and Usage Reports** for configuring S3 export pipelines integrated with **Amazon Athena**.

### Where, When, and Anti-Patterns

* **Use When:** Performing daily or weekly executive checks on current-month burn rate and verifying whether projected end-of-month spend aligns with expected run rates.
* **Do Not Use When:** Performing multi-month historical root-cause analysis (use **AWS Cost Explorer**), reconciling finalized invoice line items by Region (use **AWS Bills**), or setting automated alerts (use **AWS Budgets**).

## AWS Bills: Invoice and Account Reconciliation

### What It Is

**AWS Bills** is the official monthly billing statement and invoice ledger within the AWS Billing and Cost Management console (Global scope). It serves as the authoritative accounting record for both finalized historical billing periods and current-month accrued charges.

### How It Works

AWS Bills structures charges into deterministic, hierarchical accounting categories:

* **Service-Level Categorization:** Separates **AWS Service Charges** (subdivided into metered **Usage Charges** and commitment-based **Recurring Fees**) from third-party **AWS Marketplace Charges**.
* **Regional Breakdown:** Expanding any AWS service reveals exact sub-totals incurred per **AWS Region** (for example, `us-east-1` vs. `eu-west-1`), along with exact unit quantities and tiered unit rates applied.
* **Multi-Account Reconciliation:** Under Consolidated Billing, the management account's **Bills** page includes a **Charges by Account** view itemizing expenditure per linked member account alongside consolidated volume-discount summaries.
* **Statement Artifacts:** Generates finalized downloadable monthly invoices and tax documents once the billing period closes.

### Why AWS Bills Instead of CUR or Cost Explorer

* **Versus AWS Cost Explorer:** Cost Explorer is optimized for visual trend graphing and forecasting, not formal invoice reconciliation or PDF tax invoice retrieval.
* **Versus AWS Cost and Usage Report (CUR):** CUR delivers raw hourly/daily operational telemetry to Amazon S3 for data engineering pipelines; AWS Bills provides pre-aggregated, human-readable monthly accounting statements ready for finance and accounts-payable reconciliation.

### Where, When, and Anti-Patterns

* **Use When:** Validating exact monthly charges by service, Region, or linked account; downloading finalized PDF invoices for accounting audits; or separating AWS Marketplace charges from native AWS service usage.
* **Do Not Use When:** Investigating intra-day cost spikes at the API operation or Availability Zone level (use **CUR**), or analyzing 13-month spending trends (use **AWS Cost Explorer**).

## AWS Cost Explorer: Interactive Trend Analysis and Forecasting

### What It Is

**AWS Cost Explorer** is a **free**, interactive graphical visualization and forecasting interface integrated into the AWS Billing and Cost Management console (Global scope, programmatic endpoint in `us-east-1`).

> [!IMPORTANT]
> **Pricing Distinction:** Interactive usage of AWS Cost Explorer inside the AWS Management Console is **free**. Programmatic API queries executed against the Cost Explorer API (`ce:*`) incur a per-request fee ($0.01 per paginated API request).

### How It Works

Cost Explorer queries an indexed multi-dimensional cost datastore and renders interactive charts and tabular breakdowns:

* **Temporal Horizons:**
  * **Historical Lookback:** Inspects up to **13 months** of historical cost and usage data.
  * **Forecast Horizon:** Predicts likely future expenditure for up to the **next 3 months** using statistical time-series modeling.


* **Default Pre-Built Reports:**
  * **Top Cost-Driving AWS Services:** Highlights the primary services contributing to account spend.
  * **Monthly Running Costs:** Displays the **last 3 months** of actual running costs alongside the **forecasted next month** bounded by a statistical **confidence interval** (representing upper and lower prediction bounds).
  * **RI Utilization & Coverage Reports:** Tracks Reserved Instance utilization percentages, coverage gaps, and automated RI purchase recommendations.


* **Granularity and Dimensions:** Supports **monthly** and **daily** granularity, with filtering and grouping across Service, Linked Account, Region, Availability Zone, Instance Type, Usage Type, and Cost Allocation Tags.

### Analytical Use Cases

* **Cost Anomaly & Trend Detection:** Isolating gradual spend creep or sudden daily spend spikes over a 13-month window.
* **Top-Spend Service Identification:** Ranking services by total or amortized cost across production and development environments.
* **Availability Zone Traffic Analysis:** Identifying **which Availability Zones generate the highest data transfer or compute traffic** to diagnose cross-AZ data transfer inefficiencies.
* **Linked Account Consumption Analysis:** Identifying **which linked AWS accounts consume the largest share of organizational spend** under Consolidated Billing.

### Technical Artifact: Querying Monthly Cost by Service via AWS CLI

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-10-01,End=2026-12-01 \
  --granularity MONTHLY \
  --metrics "UnblendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE \
  --region us-east-1

```

### Why Cost Explorer Instead of AWS Pricing Calculator

* **Historical vs. Greenfield Inputs:** Cost Explorer models future spend strictly by extrapolating from **existing historical account consumption**. It cannot estimate the cost of a net-new, undeployed architecture—that requires the **AWS Pricing Calculator** (covered in `01-aws-pricing-mechanics-and-[invalid URL]`).

### Where, When, and Anti-Patterns

* **Use When:** Conducting FinOps trend analysis, diagnosing which AZ or linked account drives spend, reviewing 3-month spend forecasts, or auditing Reserved Instance coverage.
* **Do Not Use When:** Setting automated threshold alerts (use **AWS Budgets**), extracting hourly API-level line items for SQL analytics (use **CUR**), or estimating costs for workloads not yet running on AWS (use **AWS Pricing Calculator**).

## AWS Budgets: Proactive Threshold Tracking and Alerting

### What It Is

**AWS Budgets** is a threshold-monitoring and automated alerting service within AWS Billing and Cost Management (Global scope, programmatic endpoint in `us-east-1`). It tracks custom financial and operational ceilings and triggers notifications before or immediately after limits are exceeded.

### How It Works

* **Forecast Engine Integration:** AWS Budgets consumes **AWS Cost Explorer's** visualization and statistical forecasting engine to evaluate current spend trajectories against defined thresholds.
* **Budget Types:** Tracks both **cost budgets** (e.g., `Total Monthly Cost` in USD) and **usage budgets** (e.g., `S3 Usage Bucket` measured in API request counts or GB transferred), as well as reservation/Savings Plans utilization and coverage thresholds.
* **Tracking Periods:** Supports **monthly**, **quarterly**, or **annual** recurrence intervals with **customizable start and end dates**.
* **Dual Threshold Modes:**
  * **Actual Thresholds (Reactive):** Triggers when accrued real-time metered spend or usage crosses the defined percentage or absolute limit (e.g., 80% or 100% of monthly budget).
  * **Forecasted Thresholds (Proactive):** Triggers when Cost Explorer's statistical forecast projects that end-of-period spend will exceed the budgeted threshold—even if actual spend is still well below the limit.


* **Alert Delivery Channels:** Dispatches threshold breach notifications to designated **email addresses** and/or **Amazon Simple Notification Service (Amazon SNS)** topics (enabling downstream webhook, chat, or automated remediation workflows).

> [!TIP]
> **Proactive Cost Governance Pattern:** Always pair an **Actual** threshold alert (for example, at 80% of budget) with a **Forecasted** threshold alert (at 100% of budget). Forecasted alerts detect runaway auto-scaling loops or misconfigured compute clusters days or weeks before the billing cycle closes.

### Technical Artifact: Budget Threshold & Notification Configuration (JSON)

```json
{
  "Budget": {
    "BudgetName": "Production-Monthly-Cost-Guardrail",
    "BudgetLimit": {
      "Amount": "5000",
      "Unit": "USD"
    },
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST"
  },
  "NotificationsWithSubscribers": [
    {
      "Notification": {
        "NotificationType": "FORECASTED",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 100,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [
        {
          "SubscriptionType": "EMAIL",
          "Address": "finops-alerts@example.com"
        },
        {
          "SubscriptionType": "SNS",
          "Address": "arn:aws:sns:us-east-1:123456789012:budget-alerts-topic"
        }
      ]
    }
  ]
}

```

### Why AWS Budgets Instead of AWS Cost Explorer

* **Active Alerting vs. Passive Visualization:** Cost Explorer requires a human operator or scheduled script to inspect charts actively; it does not dispatch automated threshold notifications. AWS Budgets runs continuous background evaluations and pushes alerts automatically via Email and Amazon SNS.

### Where, When, and Anti-Patterns

* **Use When:** Enforcing hard cost or usage guardrails per project, department, or environment; preventing unexpected bill shock via forecasted overrun alerts; or triggering SNS-driven operational notifications.
* **Do Not Use When:** Performing ad-hoc visual exploration of historical spend patterns (use **AWS Cost Explorer**) or auditing raw hourly API-level resource charges (use **CUR**).

> [!WARNING]
> **Alerting vs. Hard Spending Caps:** Standard AWS Budgets notifications are informational alerts; they do **not** automatically terminate EC2 instances or halt AWS API calls when a threshold is breached unless explicitly paired with automated enforcement actions or downstream SNS automation.

## AWS Cost and Usage Report (CUR): Granular Line-Item Telemetry

### What It Is

The **AWS Cost and Usage Report (CUR)** is the single most comprehensive, granular cost and usage dataset available in AWS (Global billing source publishing to a **Regional** Amazon S3 bucket). It captures every billable usage event across an account (and all linked accounts when configured in an organization's management account).

### How It Works

* **Granularity:** Enumerates usage per service category at **hourly** or **daily** time granularity—exceeding the monthly/daily ceiling of standard Cost Explorer views.
* **Line-Item Schema:** Each record decomposes charges down to individual AWS service operations, resource zones, and tax-allocation metadata. Core fields include:
  * `Product Code`: The AWS service identifier (e.g., `Amazon S3`, `Amazon EC2`).
  * `Usage Type`: The exact metered resource dimension and region prefix (e.g., `Requests - Tier 1`, `USW2-BoxUsage:t2.micro`).
  * `Operation`: The specific AWS API action invoked (e.g., `ListAllMyBuckets`, `RunInstances:0002`).
  * `Availability Zone`: The exact physical AZ where usage occurred (e.g., `us-west-2a`).
  * `Usage Amount`: The numeric quantity consumed for that line item.
  * `Currency Code`: The billing currency (e.g., `USD`).
  * `Line Item Description`: Human-readable billing rule explanation (e.g., hourly Linux instance rate or S3 request tier).
* **Tax-Allocation Categories:** Includes activated cost allocation tags and tax breakdowns associated with each line item.


* **Automated Delivery Pipeline:** AWS automatically generates, compresses, and publishes report files to a **customer-designated Amazon S3 bucket**, updating the dataset **up to once per day** (as new usage is finalized during the month).

### How It Connects

* **Amazon S3:** Serves as the durable object-storage landing zone for raw CUR files (standard S3 storage charges apply to stored report objects).
* **Amazon Athena / Downstream Analytics:** Because CUR files are delivered in structured formats into S3, engineering teams integrate them directly with serverless SQL engines such as **Amazon Athena** (as well as Amazon Redshift or Amazon QuickSight) to run custom FinOps queries across millions of hourly line items.

### Sample CUR Line-Item Structure (Illustrative CSV Excerpt)

| Product Code | Usage Type | Operation | Availability Zone | Usage Amount | Currency Code | Line Item Description |
| --- | --- | --- | --- | --- | --- | --- |
| `Amazon S3` | `Requests - Tier 1` | `ListAllMyBuckets` | *(Global/Regional)* | `1240` | `USD` | `\$0.005 per 1,000 PUT, COPY, POST, or LIST requests` |
| `Amazon EC2` | `USW2-BoxUsage:t2.micro` | `RunInstances:0002` | `us-west-2a` | `1.0000` | `USD` | `\$0.0116 per On Demand Linux t2.micro Instance Hour` |

### Why CUR Instead of AWS Bills or Cost Explorer

* **Maximum Granularity:** Neither AWS Bills nor default Cost Explorer reports expose raw hourly line items down to specific API operations (`ListAllMyBuckets`, `RunInstances:0002`) in an exportable data-lake format.
* **Programmatic Extensibility:** Exporting directly to Amazon S3 allows automated ETL, custom chargeback models, and SQL joins with internal business metadata.

### Where, When, and Anti-Patterns

* **Use When:** Building enterprise FinOps data lakes, running custom SQL cost-attribution queries in Amazon Athena, auditing exact hourly API-level or AZ-level consumption, or integrating AWS billing data into external ERP/BI platforms.
* **Do Not Use When:** Needing a quick visual spend summary (use **Billing Dashboard**), checking a 3-month spend forecast without building an analytics pipeline (use **AWS Cost Explorer**), or setting simple email spend alerts (use **AWS Budgets**).

> [!CAUTION]
> **S3 Bucket Security Boundary:** Because CUR files expose granular architectural metadata (active Regions, Availability Zones, instance families, API call volumes, and account IDs), the destination Amazon S3 bucket must enforce strict least-privilege bucket policies (granting write access only to the AWS billing delivery service principal `billingreports.amazonaws.com` and read access only to authorized FinOps/security principals) with server-side encryption enabled.

## Tool Selection and FinOps Operational Routing

### AWS Billing & Cost Management Tool Selection Matrix

| Tool | Primary Purpose | Time Granularity & Horizon | Output / Delivery Mechanism | When to Choose This Tool Over Others |
| --- | --- | --- | --- | --- |
| **AWS Billing Dashboard** | High-level snapshot of current-month burn rate and top spend services | Previous month, Month-to-Date, and End-of-Month forecast | Read-only console widgets (Spend Summary, Spend by Service chart) | Need an immediate 10-second status check of current spend vs. last month without running queries |
| **AWS Bills** | Official monthly invoice reconciliation and accounting breakdown | Monthly (current period and finalized historical months) | Console tables (by Service, Region, Linked Account, Marketplace) + downloadable PDF invoices | Need formal accounting statements, tax invoices, or exact Regional/linked-account monthly totals |
| **AWS Cost Explorer** | Interactive historical trend analysis, anomaly investigation, and spend forecasting | Monthly or Daily granularity; up to **13 months** history + **3 months** forecast | Free interactive console charts/tables (and paid `ce:*` API) | Need visual multi-month trend analysis, AZ traffic breakdown, linked-account usage ranking, or 3-month forecasts |
| **AWS Budgets** | Proactive and reactive threshold monitoring for cost and usage ceilings | Monthly, Quarterly, or Annual periods (customizable start/end dates); actual & forecasted | Automated notifications via **Email** and **Amazon SNS** | Need automated alerting before or when actual/forecasted spend or service usage exceeds a defined limit |
| **AWS Cost and Usage Report (CUR)** | Exhaustive, raw line-item billing telemetry for deep analytics and chargeback | **Hourly** or **Daily** line items; updated up to **once per day** | Automated file delivery to a customer-designated **Amazon S3 bucket** | Need API-operation-level (`Operation`), AZ-level, and tax-allocation line items for Amazon Athena or BI pipelines |

### FinOps Operational Scenario Routing

| Operational Requirement | Correct AWS Tool | Why Alternative Billing Tools Do Not Fit |
| --- | --- | --- |
| Receive an automated email and SNS notification if projected end-of-month spend is forecasted to exceed $10,000 | **AWS Budgets** | Cost Explorer generates forecasts visually but does not send automated threshold alerts; AWS Bills and CUR are passive reporting mechanisms. |
| Visualize the last 12 months of EC2 and RDS spending trends and inspect a 3-month spend forecast with confidence intervals | **AWS Cost Explorer** | AWS Bills only shows single-month statements without multi-month graphs or forecasting; CUR requires building an external BI/SQL pipeline first. |
| Query hourly S3 API operation costs (`ListAllMyBuckets`) and EC2 instance-hour line items per Availability Zone using Amazon Athena | **AWS Cost and Usage Report (CUR)** | AWS Bills aggregates to monthly totals; Cost Explorer does not deliver raw hourly line-item datasets into an S3 bucket for SQL querying. |
| Download the finalized monthly invoice separating AWS Marketplace subscriptions from native AWS Service charges per Region | **AWS Bills** | Cost Explorer is an analytical visualization tool rather than an official invoice ledger; Budgets only tracks threshold status. |
| Perform a quick check comparing last month's total spend, current month-to-date spend, and end-of-month forecast on a single screen | **AWS Billing Dashboard** | Opening CUR or configuring custom Cost Explorer filters adds unnecessary overhead for a standard three-number executive summary. |
| Identify which Availability Zone has the highest data transfer traffic and which linked account consumes the most resources over the past quarter | **AWS Cost Explorer** | AWS Bills does not plot multi-month AZ traffic patterns; AWS Budgets evaluates static thresholds rather than exploratory ranking. |

## Key Architectural Trade-Offs & Technical Edge Cases

### 1. AWS Cost Explorer vs. AWS Budgets (Visualization vs. Alerting)

* **Architectural Rule:** **AWS Cost Explorer** is a *passive analytical and forecasting* tool (up to **13 months** historical lookback, up to **3 months** forward forecast). **AWS Budgets** is an *active threshold-monitoring and alerting* tool that consumes Cost Explorer's forecasting engine to dispatch **Email** or **Amazon SNS** alerts.
* **Exam Trap:** Any scenario asking to *"be notified automatically when spend exceeds or is projected to exceed a limit"* maps strictly to **AWS Budgets**, never Cost Explorer. Any scenario asking to *"visualize spending patterns over the past year or forecast the next 3 months"* maps strictly to **AWS Cost Explorer**.

### 2. AWS Bills vs. AWS Cost and Usage Report (CUR) (Invoice Summary vs. Raw Telemetry)

* **Architectural Rule:** **AWS Bills** provides pre-aggregated **monthly** accounting summaries broken down by AWS Service, AWS Marketplace, AWS Region, and linked account. **AWS Cost and Usage Report (CUR)** provides the single most comprehensive **hourly or daily** line-item dataset (including `Usage Type`, `Operation`, `Availability Zone`, and tax-allocation categories) delivered automatically to an **Amazon S3 bucket** up to once per day.
* **Exam Trap:** If a requirement specifies *"most comprehensive cost and usage data,"* *"hourly granularity,"* *"delivered to Amazon S3,"* or *"queried with Amazon Athena,"* the answer is **AWS Cost and Usage Report (CUR)**—not AWS Bills and not Cost Explorer.

### 3. Proactive (Forecasted) vs. Reactive (Actual) Alerting in AWS Budgets

* **Architectural Rule:** AWS Budgets evaluates both **actual** accrued usage/cost and **forecasted** end-of-period usage/cost across monthly, quarterly, or annual intervals.
* **Engineering Edge Case:** Relying exclusively on *actual* 100% budget alerts means the organization only learns of a runaway workload after the entire budget has already been consumed. Configuring *forecasted* alerts triggers remediation mid-cycle based on spend velocity before the month closes.

### 4. AWS Cost Explorer vs. AWS Pricing Calculator (Historical Extrapolation vs. Pre-Deployment Estimation)

* **Architectural Rule:** **AWS Cost Explorer** forecasts future costs strictly from **existing historical consumption** within an active AWS account. It cannot estimate the cost of a brand-new workload that has never been deployed.
* **Exam Trap:** Modeling the monthly cost of a planned migration or net-new architecture before deployment requires the **AWS Pricing Calculator**, never AWS Cost Explorer.

### 5. Operational Scope & Free-Tier Boundaries Within Billing Tooling

* **Console vs. API Cost:** Accessing the Billing Dashboard, AWS Bills, and the AWS Cost Explorer web console is **free**. However, automated programmatic queries via the Cost Explorer API (`ce:*`) incur per-request charges, and storing exported CUR files in Amazon S3 incurs standard Amazon S3 storage costs.