# AWS Service Stack Architecture, Core Service Categories, and Resource Scope Taxonomy

AWS organizes its cloud platform into a four-layer architectural stack spanning 23 product categories, with 7 foundational categories forming the core operational primitive set for cloud engineering and certification exams. This document defines the vertical dependency hierarchy from physical infrastructure to managed applications, maps the exact technical mechanics of every service across the 7 core categories, and establishes the deterministic Global, Regional, and Availability Zone (AZ) resource-scoping rules verified in the AWS Management Console.

## Table of Contents

* AWS Four-Layer Service Stack and Resource Scope Containment
* Seven Core AWS Service Categories: Technical Taxonomy
* Service and Resource Scope Taxonomy: Global vs. Regional vs. AZ
* Key Architectural Trade-Offs & Technical Edge Cases

## AWS Four-Layer Service Stack and Resource Scope Containment

AWS delivers on-demand, metered cloud primitives provisioned in seconds across four vertical architectural layers. Each layer builds directly on the isolation and redundancy guarantees of the layer beneath it, while individual services and sub-resources bind strictly to either **Global**, **Regional**, or **Availability Zone** scope boundaries.

```mermaid
flowchart TB
    subgraph Stack ["AWS Four-Layer Architectural Stack"]
        L4["4. Applications Layer (Virtual Desktops, Collaboration & Sharing)"]
        L3["3. Platform Services (Databases, Analytics, App Services, Deployment/Management, Mobile)"]
        L2["2. Core Services (Compute, Networking, Storage)"]
        L1["1. Infrastructure Layer (AWS Regions, Availability Zones, Edge Locations)"]
        L1 --> L2 --> L3 --> L4
    end

    subgraph Scope ["Resource Scope Containment Hierarchy"]
        G["Global Scope (AWS IAM, Amazon Route 53)"]
        subgraph Reg ["Regional Scope (e.g., eu-west-2 London)"]
            R_SVC["Regional Services & Resources (Amazon VPC, Amazon EC2, AWS Lambda)"]
            AZ1["AZ Scope: eu-west-2a (VPC Subnet 1)"]
            AZ2["AZ Scope: eu-west-2b (VPC Subnet 2)"]
            R_SVC --> AZ1
            R_SVC --> AZ2
        end
        G --> Reg
    end

```

### Architectural Layer & Scope Flow Breakdown

1. **Infrastructure Layer (Physical Foundation):** AWS Regions, Availability Zones, and Edge Locations provide the physical compute, fiber interconnect, and fault-isolation boundaries (detailed in `[invalid URL]` and `02-[invalid URL]`).
2. **Core Services Layer (`Servicios básicos`):** Exposes foundational IaaS primitives directly atop physical infrastructure: **Compute** (virtual compute, auto scaling, load balancing), **Networking**, and **Storage** (object, block, and archive).
3. **Platform Services Layer:** Abstracts underlying OS and hardware administration into managed capabilities across **Databases** (Relational, NoSQL, Caching), **Analytics** (cluster compute, real-time streaming, data warehousing, data workflows), **Application Services** (queues, provisioning, application streaming, transcoding, email, search), **Deployment & Management** (containers, DevOps tools, resource templates, usage tracking, monitoring/logging), and **Mobile Services** (management, synchronization, analytics, notifications).
4. **Applications Layer:** Delivers fully managed end-user software primitives including **virtual desktops** and **collaboration/file-sharing** applications.
5. **Scope Containment Mapping:** **Global** services (AWS IAM, Amazon Route 53) govern identity and DNS across all Regions; **Regional** resources (Amazon VPC, Amazon EC2, AWS Lambda) are isolated inside a single selected Region; **Availability Zone** resources (such as individual VPC Subnets) reside strictly inside a single AZ within that Region.

## Seven Core AWS Service Categories: Technical Taxonomy

While the full AWS product catalog spans **23 service categories**, core cloud architectures and AWS Certified Cloud Practitioner competencies center on **7 foundational categories**.

### Seven Core AWS Service Categories & Primitive Mapping

| Service Category | Core AWS Services | Primary Technical Role | Typical Workload Trigger |
| --- | --- | --- | --- |
| **1. Storage** | Amazon S3, Amazon EBS, Amazon EFS, Amazon S3 Glacier | Durable object, block, shared POSIX/NFS file, and archival storage | Static web assets, EC2 boot/data volumes, shared Linux file systems, long-term compliance archives |
| **2. Compute** | Amazon EC2, EC2 Auto Scaling, Amazon ECS, Amazon ECR, AWS Elastic Beanstalk, AWS Lambda, Amazon EKS, AWS Fargate | Execution engines across VMs, containers, PaaS, and event-driven serverless functions | Web/API servers, containerized microservices, automated batch jobs, zero-idle event handlers |
| **3. Database** | Amazon RDS, Amazon Aurora, Amazon Redshift, Amazon DynamoDB | Managed OLTP relational engines, high-scale NoSQL, and petabyte/exabyte OLAP warehousing | Transactional SQL apps, single-digit ms key-value lookups, enterprise BI analytics |
| **4. Networking & Content Delivery** | Amazon VPC, Elastic Load Balancing (ELB), Amazon CloudFront, AWS Transit Gateway, Amazon Route 53, AWS Direct Connect, AWS VPN | Virtual network isolation, traffic distribution, DNS, CDN, and hybrid on-premises connectivity | Isolated multi-tier subnets, global low-latency delivery, private data center interconnects |
| **5. Security, Identity & Compliance** | AWS IAM, AWS Organizations, Amazon Cognito, AWS Artifact, AWS KMS, AWS Shield | Identity governance, multi-account guardrails, cryptographic key lifecycle, compliance reports, DDoS defense | Least-privilege access control, app user authentication, encryption at rest, audit documentation |
| **6. AWS Cost Management** | AWS Cost and Usage Report (CUR), AWS Budgets, AWS Cost Explorer | Granular billing telemetry, threshold alerting, and historical spend forecasting | FinOps cost visibility, automated overrun alerts, Athena-based line-item chargeback |
| **7. Management & Governance** | AWS Management Console, AWS CLI, Amazon CloudWatch, AWS CloudTrail, AWS Config, AWS Auto Scaling, AWS Trusted Advisor, AWS Well-Architected Tool | Operational visibility, API auditing, configuration tracking, unified scaling, and architectural reviews | Performance telemetry, security/API forensics, resource drift tracking, best-practice audits |

### 1. Storage Category

* **Amazon Simple Storage Service (Amazon S3):** Scalable **object storage** engineered for high availability, security, and throughput across static websites, mobile applications, backup/restore, archival, IoT telemetry, and big data analytics.
* **Amazon Elastic Block Store (Amazon EBS):** High-performance persistent **block storage** attached to **Amazon EC2** instances for transaction-intensive and throughput-intensive workloads (relational/NoSQL databases, enterprise apps, containers, big data engines, file systems, media workflows).
* **Amazon Elastic File System (Amazon EFS):** Fully managed, elastic **Network File System (NFS)** scaling automatically to **petabytes** on demand—growing and shrinking dynamically as files are added or deleted—for concurrent access from AWS cloud services and on-premises resources.
* **Amazon S3 Glacier:** Ultra-low-cost, secure archival storage class inside Amazon S3 engineered for **99.999999999% (11 nines) durability** and strict regulatory compliance for long-term data retention and backups.

### 2. Compute Category

* **Amazon Elastic Compute Cloud (Amazon EC2):** Resizable compute capacity delivered as virtual machines in the cloud.
* **Amazon EC2 Auto Scaling:** Automatically adds or terminates Amazon EC2 instances according to customer-defined scaling conditions.
* **Amazon Elastic Container Service (Amazon ECS):** High-performance, highly scalable container orchestration service natively supporting **Docker** containers.
* **Amazon Elastic Container Registry (Amazon ECR):** Fully managed Docker container registry for storing, managing, and deploying container images.
* **AWS Elastic Beanstalk:** Platform-as-a-Service (PaaS) orchestration engine for deploying and scaling web applications and services on standard application servers such as **Apache** and **Microsoft Internet Information Services (IIS)**.
* **AWS Lambda:** Serverless, event-driven compute engine executing code without provisioning or managing servers; billed strictly for compute time consumed, with **zero charges when code is not executing**.
* **Amazon Elastic Kubernetes Service (Amazon EKS):** Managed control plane simplifying deployment, administration, and scaling of containerized applications using **Kubernetes** on AWS.
* **AWS Fargate:** Serverless compute engine for **Amazon ECS** (and EKS) enabling container execution without provisioning or managing underlying EC2 servers or clusters.

### 3. Database Category

* **Amazon Relational Database Service (Amazon RDS):** Managed relational database service offering resizable capacity while automating hardware provisioning, database setup, patching, and backups.
* **Amazon Aurora:** Cloud-native relational database compatible with **MySQL** and **PostgreSQL**, delivering up to **5x the throughput of standard MySQL** and **3x the throughput of standard PostgreSQL**.
* **Amazon Redshift:** Managed analytical data warehouse executing complex SQL queries across **petabytes** of locally stored data and **exabytes** of data stored directly in **Amazon S3**.
* **Amazon DynamoDB:** Fully managed **key-value and document NoSQL database** providing **single-digit millisecond latency at any scale**, with built-in security, backup and restore, and in-memory caching.

### 4. Networking and Content Delivery Category

* **Amazon Virtual Private Cloud (Amazon VPC):** Provisions logically isolated virtual network sections of the AWS Cloud with customer-defined IP address ranges, subnets, and routing.
* **Elastic Load Balancing (ELB):** Automatically distributes incoming application traffic across multiple healthy targets, including **Amazon EC2 instances, containers, IP addresses, and AWS Lambda functions**.
* **Amazon CloudFront:** Global Content Delivery Network (CDN) delivering data, video, applications, and APIs securely worldwide with low latency and high transfer speeds.
* **AWS Transit Gateway:** Centralized routing hub connecting multiple Amazon VPCs and on-premises networks through a single gateway primitive instead of complex full-mesh peering.
* **Amazon Route 53:** Scalable cloud Domain Name System (DNS) web service translating human-readable domain names (e.g., `[www.example.com](https://www.example.com)`) into numeric IP addresses (e.g., `192.0.2.1`) to route end users reliably.
* **AWS Direct Connect:** Establishes a **dedicated private physical network connection** from an on-premises data center or office directly to AWS, increasing bandwidth throughput and reducing network transfer costs over the public internet.
* **AWS VPN:** Establishes an **encrypted private network tunnel** over the internet connecting an on-premises network or client device to the AWS global network.

### 5. Security, Identity, and Compliance Category

* **AWS Identity and Access Management (AWS IAM):** Controls authentication and authorization to AWS services and resources by creating and managing IAM users, groups, and explicit allow/deny permission policies.
* **AWS Organizations:** Centrally governs multiple AWS accounts and restricts which AWS services and API actions are permitted across accounts.
* **Amazon Cognito:** Adds end-user registration, sign-in, and access control directly to customer-facing web and mobile applications.
* **AWS Artifact:** Provides self-service, on-demand access to AWS security and compliance audit reports and select online compliance agreements.
* **AWS Key Management Service (AWS KMS):** Creates and manages cryptographic keys to control data encryption across AWS services and custom applications.
* **AWS Shield:** Managed Distributed Denial of Service (DDoS) protection service defending applications running on AWS.

### 6. AWS Cost Management Category

* **AWS Cost and Usage Report (CUR):** Most comprehensive dataset of AWS cost and usage telemetry, including service, pricing, and reservation metadata.
* **AWS Budgets:** Defines custom cost and usage thresholds that trigger alerts when actual or forecasted values exceed budgeted limits.
* **AWS Cost Explorer:** Graphical visualization and forecasting interface for inspecting and managing AWS cost and usage trends over time *(full operational mechanics covered in [Module 2](https://github.com/AlbeCamp21/aws/tree/main/01-cloud-foundations/02-cloud-economics-and-billing)*.

### 7. Management and Governance Category

* **AWS Management Console:** Web-based graphical user interface for accessing and administering AWS accounts and resources.
* **AWS Command Line Interface (AWS CLI):** Unified command-line tool for automating and managing AWS services programmatically.
* **Amazon CloudWatch:** Monitors operational metrics, logs, and performance telemetry across AWS resources and applications.
* **AWS CloudTrail:** Records and audits user activity and AWS API call history across an account.
* **AWS Config:** Tracks detailed AWS resource inventory and historical configuration changes over time.
* **AWS Auto Scaling:** Provides unified scaling capabilities across **multiple AWS resource types** simultaneously to match application demand.
* **AWS Trusted Advisor:** Evaluates deployed AWS environments against best practices to optimize performance, security, cost, and fault tolerance *(detailed in [Module 2, Chapter 4](https://github.com/AlbeCamp21/aws/blob/main/01-cloud-foundations/02-cloud-economics-and-billing/04-aws-support-plans-and-trusted-advisor.md))*.
* **AWS Well-Architected Tool:** Reviews cloud workloads against the AWS Well-Architected Framework to identify architectural risks and generate improvement plans.

## Service and Resource Scope Taxonomy: Global vs. Regional vs. AZ

Navigating the AWS Management Console and designing fault-tolerant topologies requires knowing whether a service or sub-resource operates at **Global**, **Regional**, or **Availability Zone** scope.

### AWS Service & Resource Architectural Scope Matrix

| AWS Service / Resource | Service Category | Architectural Scope (Global / Regional / AZ) | Console Region Selector Behavior | Blast Radius / Isolation Boundary |
| --- | --- | --- | --- | --- |
| **AWS IAM** | Security, Identity & Compliance | **Global** | Displays **Global** (Region selector disabled) | Account-wide identity plane across all Regions |
| **Amazon Route 53** | Networking & Content Delivery | **Global** | Displays **Global** (Region selector disabled) | Global DNS routing and health checking across all Edge Locations |
| **Amazon CloudFront** | Networking & Content Delivery | **Global** | Displays **Global** | Global distribution across all Edge Locations and Regional Edge Caches |
| **Amazon EC2** | Compute | **Regional** (instances launch inside a specific AZ) | Displays active Region (e.g., `eu-west-2`) | Regional control plane; individual EC2 instance blast radius is a single AZ |
| **AWS Lambda** | Compute | **Regional** | Displays active Region (e.g., `us-east-1`) | Function definitions and executions are isolated to the selected Region (internally Multi-AZ) |
| **Amazon VPC** | Networking & Content Delivery | **Regional** | Displays active Region (e.g., `eu-west-2`) | Spans **all Availability Zones** within the selected Region; isolated from other Regions |
| **VPC Subnet** | Networking & Content Delivery (Amazon VPC) | **Availability Zone** | Viewed inside a Regional VPC, bound to one specific AZ (e.g., `eu-west-2a`) | Strictly confined to a **single Availability Zone**; cannot span multiple AZs |

> [!NOTE]
> **Console Clickthrough Verification Mechanics:** Switching the top-right Region dropdown in the AWS Management Console (for example, from `us-east-1` N. Virginia to `eu-west-2` London) changes the visible inventory for **Regional** services such as Amazon VPC, Amazon EC2, and AWS Lambda. Selecting **IAM** or **Route 53** locks the dropdown to **Global**, because their control-plane resources are not scoped to an individual Region.

### Technical Artifact: Verifying Global, Regional, and AZ Scope via AWS CLI

```bash
# 1. Global Service (AWS IAM): Does not require a --region filter; returns account-wide identities
aws iam list-users --query "Users[*].UserName" --output table

# 2. Regional Resource (Amazon VPC): Scoped strictly to eu-west-2 (London)
aws ec2 describe-vpcs \
  --region eu-west-2 \
  --query "Vpcs[*].{VpcId:VpcId,CIDR:CidrBlock,IsDefault:IsDefault}" \
  --output table

# 3. Availability Zone Resource (VPC Subnets): Each subnet binds to exactly one AZ inside eu-west-2
aws ec2 describe-subnets \
  --region eu-west-2 \
  --query "Subnets[*].{SubnetId:SubnetId,VpcId:VpcId,AZ:AvailabilityZone,CIDR:CidrBlock}" \
  --output table

```

> [!TIP]
> **Multi-AZ Subnet Design Rule:** Because a **VPC** is Regional while a **Subnet** is bound strictly to one **Availability Zone**, achieving Multi-AZ high availability inside a VPC requires creating at least **two subnets in different Availability Zones** (for example, `eu-west-2a` and `eu-west-2b`) and placing compute/database nodes across both subnets.

## Key Architectural Trade-Offs & Technical Edge Cases

### 1. Amazon VPC vs. VPC Subnet Scope Trap (Lab-Verified)

* **Architectural Rule:** An **Amazon VPC** exists at the **Region** level and automatically spans all Availability Zones in that Region. A **VPC Subnet** exists strictly at the **Availability Zone** level.
* **Exam Trap:** A single subnet can **never** span multiple Availability Zones. If a workload requires Multi-AZ redundancy, it must deploy resources across multiple AZ-specific subnets inside the same Regional VPC.

### 2. Global vs. Regional Service Scope Trap

* **Architectural Rule:** **AWS IAM** and **Amazon Route 53** are **Global** services. **Amazon EC2** and **AWS Lambda** are **Regional** services.
* **Operational Pitfall:** Engineers frequently assume an EC2 instance or Lambda function has disappeared when opening the AWS Management Console, when in reality the console Region selector is simply pointing to a different AWS Region than the one where the resource was provisioned.

### 3. CloudWatch vs. CloudTrail vs. AWS Config Distinction

* **Architectural Rule:** Three distinct Management & Governance primitives handle separate observability planes:
* **Amazon CloudWatch:** Monitors **operational metrics and logs** (CPU utilization, latency, application logs, threshold alarms).
* **AWS CloudTrail:** Audits **user activity and API calls** (*who* invoked *which* API action, *when*, and from *which* source IP).
* **AWS Config:** Tracks **resource inventory and configuration state changes** over time (detecting configuration drift and compliance rule violations).


* **Exam Trap:** Never select CloudWatch when a scenario asks to *"track who deleted an S3 bucket or modified a Security Group"* (that is **AWS CloudTrail**), and never select CloudTrail when asked to *"track historical configuration snapshots of all EC2 instances"* (that is **AWS Config**).

### 4. Amazon EC2 Auto Scaling vs. AWS Auto Scaling

* **Architectural Rule:** **Amazon EC2 Auto Scaling** (Compute category) specifically adds or removes Amazon EC2 instances based on scaling policies. **AWS Auto Scaling** (Management & Governance category) provides a unified scaling control plane across **multiple AWS resource types** simultaneously.

### 5. Quantitative Service Benchmarks (Aurora & S3 Glacier)

* **Amazon Aurora:** MySQL- and PostgreSQL-compatible managed relational engine delivering up to **5x** the throughput of standard MySQL and **3x** the throughput of standard PostgreSQL.
* **Amazon S3 Glacier:** Archival storage tier engineered for **99.999999999% (11 nines) durability** for long-term backups and regulatory archiving.

> [!IMPORTANT]
> **Direct Connect vs. AWS VPN Connectivity Trade-Off:** Choose **AWS VPN** for rapid, encrypted private tunnels over the **public internet**; choose **AWS Direct Connect** when workloads require a **dedicated physical private network link** bypassing the public internet for higher consistent bandwidth and lower data-transfer costs.