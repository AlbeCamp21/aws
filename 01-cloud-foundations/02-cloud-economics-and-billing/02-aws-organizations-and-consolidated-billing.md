# Multi-Account Governance with AWS Organizations and Consolidated Billing

This document details the architecture of **AWS Organizations** for centralized multi-account administration, hierarchical **Organizational Unit (OU)** governance, and **Consolidated Billing**. It defines the exact security boundary between **Service Control Policies (SCPs)** and **AWS IAM** policies, documents hard service quotas, and specifies the four-step deployment and validation workflow across AWS Organizations management interfaces.

## Table of Contents

* AWS Organizations Architecture and Core Capabilities
* Organizational Hierarchy and Policy Inheritance Semantics
* Consolidated Billing Mechanics and Account Aggregation
* Security Boundaries: Service Control Policies (SCPs) vs. IAM Policies
* Four-Step Implementation Workflow, Quotas, and Management Interfaces
* Key Architectural Trade-Offs & Technical Edge Cases

## AWS Organizations Architecture and Core Capabilities

* **What it is:** A **Global**, zero-charge account management service that consolidates multiple AWS accounts into a centrally administered **organization** to satisfy enterprise budgetary, security, and compliance requirements.
* **Four Core Functional Capabilities:**
  1. **Policy-Based Account Administration:** Centrally author and enforce **Service Control Policies (SCPs)** to govern which AWS services and API actions are available across multiple member accounts.
  2. **Group-Based Account Administration:** Group AWS accounts into **Organizational Units (OUs)** by environment (e.g., Production, Staging, Sandbox) or business unit so uniform governance policies apply automatically to all accounts in the group.
  3. **API-Driven Account Lifecycle Automation:** Programmatically create new member accounts, invite existing accounts, and move accounts across OUs via AWS Organizations APIs.
  4. **Consolidated Billing:** Aggregate billing and payment across all member accounts into a single management (payer) account to simplify invoice tracking and maximize volume-tiered pricing discounts.



## Organizational Hierarchy and Policy Inheritance Semantics

AWS Organizations models multi-account governance as a strict hierarchical tree structure composed of three node types:

* **Root (Top-Level Container):** The single parent container (`1` per organization) encompassing all OUs and accounts. Policies attached to the Root apply to every OU and member account in the organization.
* **Organizational Units (OUs):** Logical containers nested up to **5 levels deep** under the Root. An OU can hold AWS accounts, child OUs, or both.
* **AWS Accounts (Leaf Nodes):** Standard AWS accounts hosting actual cloud workloads and resources.

### Structural Constraints and Inheritance Rules

* **Strict Single-Parent Topology:** Every OU has exactly **one parent** (either the Root or a parent OU), and every AWS account can be a direct member of **only one OU** at a time.
* **Top-Down Policy Inheritance:** Any policy attached to the Root or an OU automatically propagates downward to all descendant OUs and leaf AWS accounts beneath it.
* **Direct Account Attachment:** A policy can also be attached directly to an individual AWS account to enforce controls scoped exclusively to that account without affecting sibling accounts in the same OU.

```mermaid
flowchart TB
    ROOT["Organization Root (Max 1)"]
    P_ROOT["SCP: Baseline Organization Guardrail"] -.->|"Attached to Root"| ROOT

    OU_DEV["OU: Non-Production (Level 1)"]
    OU_PROD["OU: Production (Level 1)"]
    OU_DATA["OU: Data Workloads (Level 2)"]
    OU_WEB["OU: Web Workloads (Level 2)"]

    P_PROD["SCP: Production Service Restrictions"] -.->|"Inherited by Child OUs & Accounts"| OU_PROD

    ACC1["Member Account A (Sandbox)"]
    ACC2["Member Account B (Core Infra)"]
    ACC3["Member Account C (Analytics)"]
    ACC4["Member Account D (Data Lake)"]
    ACC5["Member Account E (Public Web)"]

    P_ACC["SCP: Account-Specific Override"] -.->|"Direct Attachment (Single Account)"| ACC5

    ROOT --> OU_DEV
    ROOT --> OU_PROD
    OU_DEV --> ACC1
    OU_PROD --> ACC2
    OU_PROD --> OU_DATA
    OU_PROD --> OU_WEB
    OU_DATA --> ACC3
    OU_DATA --> ACC4
    OU_WEB --> ACC5

```

1. **Root Propagation:** The baseline SCP attached to `Organization Root` flows downward to every OU and member account in the hierarchy.
2. **Branch Inheritance:** The `Production Service Restrictions` SCP attached to `OU: Production` propagates to `Member Account B`, `OU: Data Workloads`, `OU: Web Workloads`, and leaf accounts `C`, `D`, and `E`, while leaving `OU: Non-Production` (`Member Account A`) unaffected.
3. **Leaf-Level Granularity:** The `Account-Specific Override` SCP attached directly to `Member Account E` applies strictly to `Member Account E` without impacting sibling accounts.

## Consolidated Billing Mechanics and Account Aggregation

**Consolidated Billing** is a built-in, zero-charge feature of AWS Organizations that links all member accounts to a single **management (payer) account**:

* **Single Payment Method & Unified Invoice:** One bill covers all AWS accounts in the organization, eliminating fragmented credit card or purchase-order management across teams.
* **Per-Account Cost Visibility:** Although consolidated onto one statement, charges remain itemized per linked account for internal chargeback and cost allocation.
* **Combined Volume-Tiered Discounts:** Usage across all linked accounts is summed together before applying tiered pricing. For example, if five accounts each store 15 TB in Amazon S3, Consolidated Billing aggregates the total to 75 TB, pushing the organization into lower per-GB pricing tiers faster than independent accounts could individually.
* **Shared Reservation Benefits:** Combined usage across linked accounts enables organizations to maximize utilization of volume-tiered and reserved capacity discounts.

> [!NOTE]
> **AWS vs. AISPL Seller of Record:** Standard AWS accounts are managed by **Amazon Web Services, Inc.** Accounts created with an address in India default to **Amazon Internet Services Private Limited (AISPL)** as the seller of record and are billed in Indian Rupees (INR). Consolidated Billing consolidates either multiple AWS accounts or multiple AISPL accounts according to their seller of record.

## Security Boundaries: Service Control Policies (SCPs) vs. IAM Policies

AWS Organizations **complements** AWS Identity and Access Management (IAM); it **never replaces** attaching IAM policies to users, groups, and roles inside individual accounts.

| Dimension | AWS IAM Policies | AWS Organizations SCPs | Combined Architectural Effect |
| --- | --- | --- | --- |
| **Attachment Target** | IAM users, IAM groups, and IAM roles inside a single AWS account | Organization Root, OUs, or individual member AWS accounts | SCPs define account-wide maximum boundaries; IAM grants specific principal permissions inside those boundaries |
| **Scope of Control** | Allow or deny AWS services, specific resources (e.g., one S3 bucket), or specific API actions (e.g., `s3:CreateBucket`) | Allow or deny access to AWS services and API actions across accounts or OUs | An API call succeeds **only** if permitted by **both** the applicable SCPs and the principal's IAM policies |
| **Grants Permissions?** | **Yes** — explicitly grants permissions to principals | **No** — filters/restricts maximum available permissions only | Attaching an SCP alone never grants access to an IAM user or role |
| **Effect on Account Root User** | **Cannot restrict** the AWS account root user | **Restricts all principals in member accounts, including the member account root user** | Enforces non-bypassable compliance guardrails across every identity in a member account |

```mermaid
flowchart LR
    SCP["SCP Guardrail (Attached to Root / OU / Member Account)"] --> INT["Effective Permission Intersection (SCP AND IAM)"]
    IAM["IAM Identity Policy (User / Group / Role in Member Account)"] --> INT
    INT --> ALLOW["Permitted API Actions (Must Be Allowed by Both)"]

    ROOT_U["Member Account Root User"] -->|"Bypass IAM, Bounded by SCP"| SCP

```

1. **Dual-Evaluation Gate:** For any IAM user, group, or role in a member account to invoke an AWS API, the action must be explicitly allowed by the IAM policy **and** permitted (not denied or omitted) by every SCP along the path from the Root to that account.
2. **Member Account Root User Enforcement:** While IAM policies cannot restrict a member account's root user, SCPs apply directly to the member account root user, preventing even root credentials from violating organization-wide service guardrails.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedServicesInSandboxOU",
      "Effect": "Deny",
      "Action": [
        "redshift:*",
        "sagemaker:*"
      ],
      "Resource": "*"
    }
  ]
}

```

## Four-Step Implementation Workflow, Quotas, and Management Interfaces

### Four-Step Setup and Validation Process

1. **Create the Organization:** Initialize AWS Organizations from the designated management (master) account; invite existing AWS accounts to join and/or programmatically create new member accounts.
2. **Create Organizational Units (OUs):** Define OUs aligned with governance boundaries (e.g., `OU1`, `OU2`) and move member accounts into their respective OUs.
3. **Create and Attach Service Control Policies (SCPs):** Author SCP JSON documents (≤ 5,120 bytes) defining permitted or denied service actions and attach them to target OUs or member accounts.
4. **Test Effective Restrictions:** Assume or sign in with test roles across each OU to verify blocked and allowed actions, or evaluate IAM identity-based and resource-based policies using the **IAM Policy Simulator**.

```bash
# Step 1: Create organization with all features enabled (required for SCPs)
aws organizations create-organization --feature-set ALL

# Step 2: Create an Organizational Unit under the organization root
aws organizations create-organizational-unit \
  --parent-id r-ab12 \
  --name "Sandbox-OU"

# Step 3: Create and attach a Service Control Policy (SCP) to the OU
aws organizations create-policy \
  --name "DenyHighCostServices" \
  --description "Restrict Redshift and SageMaker in Sandbox OU" \
  --type SERVICE_CONTROL_POLICY \
  --content file://deny-high-cost-scp.json

aws organizations attach-policy \
  --policy-id p-12345678 \
  --target-id ou-ab12-11112222

```

### AWS Organizations Service Quotas and Structural Limits

| Entity / Constraint | Hard Limit / Quota | Architectural Design Implication |
| --- | --- | --- |
| **Entity Names** (Accounts, OUs, Roots, Policies) | Unicode characters, max **250 characters** | Standardize concise naming conventions for automated parsing |
| **Number of AWS Accounts** | Varies by account (*pending invitations count against this limit*) | Request quota increases ahead of large-scale multi-account landing zone rollouts |
| **Number of Roots** | **1** | All OUs and accounts share a single top-level root tree |
| **Number of OUs** | **1,000** | Sufficient for large enterprise multi-business-unit segmentation |
| **Maximum OU Nesting Depth** | **5 levels** of OUs under a root | Design flat-to-moderate OU hierarchies rather than deep departmental trees |
| **Number of Policies** | **1,000** | Consolidate shared guardrails into reusable policies attached to OUs |
| **Max SCP Document Size** | **5,120 bytes** | Minimize whitespace and group related service actions using wildcards |
| **Invitations Sent per Day** | **20** | Batch onboarding of existing legacy accounts across multiple days |
| **Concurrent Member Account Creations** | **5** in progress simultaneously | Implement throttling/polling in account-vending automation scripts |
| **Entities per Policy Attachment** | **Unlimited** | A single baseline SCP can be attached across any number of OUs or accounts |

### Management Interfaces for AWS Organizations

| Interface | Request Signing & Retry Handling | Primary Operational Use Case |
| --- | --- | --- |
| **AWS Management Console** | Handled automatically by browser session | Interactive visual setup, inspecting OU trees, and ad-hoc policy attachment |
| **AWS CLI** | Handled automatically via configured AWS credentials | Repeatable shell scripts for OU creation, account moves, and SCP deployment |
| **AWS SDKs** (*Java, Python, Ruby, .NET, iOS, Android*) | Automatic cryptographic request signing, error handling, and request retries | Embedding automated account vending and governance checks into custom software |
| **HTTPS Query API** | **Manual** — caller must implement code to digitally sign every HTTPS request using AWS credentials | Low-level direct HTTP integration when an official AWS SDK is unavailable |

## Key Architectural Trade-Offs & Technical Edge Cases

* **SCPs Restrict Member Account Root Users; IAM Policies Do Not:** Inside an individual AWS account, IAM policies only apply to IAM users, groups, and roles and **cannot** restrict the account root user. An SCP attached to a member account (or its ancestor OU) restricts **every principal in that member account, including the root user**.
* **Management (Payer) Account Exemption:** SCPs **never** restrict users, roles, or the root user of the **management (payer) account**—they enforce guardrails exclusively on **member accounts**.
* **SCPs Do Not Grant Permissions:** Attaching an SCP that allows `s3:*` to an OU does not grant S3 access to IAM users inside those accounts. Administrators must still attach explicit IAM policies inside each member account.
* **Single-OU Membership Constraint:** Because an AWS account can reside in **only one OU at a time** (and each OU has only one parent), avoid designing mutually overlapping OU taxonomies (such as separate "Environment" and "Region" peer OUs). Encode primary boundaries in the OU hierarchy (max 5 levels) and attach secondary policies directly to accounts where needed.
* **Consolidated Billing Cost Optimization Without Refactoring:** Consolidated Billing is **free** and automatically pools usage across all linked accounts into higher volume-discount tiers, reducing aggregate spend across multi-account environments without modifying application architectures.

> [!CAUTION]
> **SCP Lockout Risk:** Because SCPs restrict even the **member account root user**, attaching an overly restrictive `Deny` SCP (or removing the default `FullAWSAccess` policy without an explicit allowlist) can block administrative operations across all member accounts under that OU. Always validate SCPs in a dedicated Sandbox OU before attaching them to Production OUs.