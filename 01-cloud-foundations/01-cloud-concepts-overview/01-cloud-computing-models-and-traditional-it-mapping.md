# Cloud Computing Models and Traditional On-Premises IT Mapping

This document establishes the technical mechanics of on-demand cloud computing, contrasting physical hardware lifecycles with programmable infrastructure-as-software architectures. It defines the operational responsibility boundaries across cloud service models (**IaaS**, **PaaS**, **SaaS**) and deployment topologies (**Cloud**, **Hybrid**, **On-Premises**), and maps legacy on-premises data center components directly to their corresponding AWS primitives across security, networking, compute, storage, and database tiers.

## Table of Contents

* On-Demand Cloud Computing and the Infrastructure-as-Software Paradigm
* Cloud Service Models: The Control-to-Abstraction Continuum
* Cloud Deployment Models and Topology Trade-Offs
* Traditional On-Premises IT to AWS Primitive Mapping
* Key Architectural Trade-Offs & Technical Edge Cases

## On-Demand Cloud Computing and the Infrastructure-as-Software Paradigm

**Cloud computing** is the on-demand delivery of compute power, databases, storage, applications, and other IT resources over the internet (or private network interconnects) with pay-as-you-go metering. AWS owns, operates, and maintains the underlying physical server fleets, network fabrics, and storage arrays across globally distributed data centers. Customers consume virtualized or dedicated slices of this hardware as composable, API-addressable resources.

### Infrastructure as Hardware (Traditional On-Premises Model)

In traditional data center architectures, infrastructure is bound to physical hardware acquisition and facility management constraints:

* **Physical Resource Dependencies:** Deploying a workload requires floor space, rack mounting, power distribution, HVAC cooling, physical access security, hardware technicians, and upfront capital procurement.
* **Extended Procurement Cycles:** Adding compute or storage capacity requires vendor quoting, purchase approvals, hardware shipping, physical racking/stacking, cabling, firmware configuration, and OS installation—spanning weeks or months.
* **Static Peak-Capacity Provisioning:** Because physical capacity cannot be added instantaneously, architects must forecast theoretical maximum load in advance. Under-utilization results in idle hardware consuming power and depreciation budgets; traffic exceeding the provisioned ceiling causes resource exhaustion and service degradation.
* **Rigid Reconfiguration:** Changing application architecture or decommissioning workloads leaves stranded physical assets that cannot be instantaneously repurposed or returned.

### Infrastructure as Software (Cloud Computing Model)

Cloud computing decouples logical IT resources from physical hardware management through hypervisor virtualization and software-defined networking (SDN):

* **Programmatic Lifecycle Control:** Compute instances, virtual networks, firewalls, and storage volumes are instantiated, modified, and terminated through authenticated API calls rather than physical hardware intervention.
* **Disposable, Ephemeral Resources:** Workloads treat infrastructure components as temporary and replaceable. Failed or outdated instances are terminated and replaced from immutable machine images rather than repaired in place.
* **Elastic, On-Demand Scaling:** Resource capacity scales up or down automatically in response to workload demand metrics, eliminating manual hardware capacity forecasting.
* **Elimination of Undifferentiated Operational Overhead:** AWS absorbs physical provisioning, hardware replacement, facility security, and physical network maintenance, shifting engineering effort to system architecture and application code.

```bash
# Infrastructure-as-Software lifecycle: instantiate an EC2 instance into a VPC subnet
# with an attached Security Group, then terminate it when the workload completes.
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t3.micro \
  --subnet-id subnet-0123456789abcdef0 \
  --security-group-ids sg-0123456789abcdef0 \
  --count 1

# Deallocate compute capacity programmatically once processing finishes
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0

```

> [!NOTE]
> The financial analysis of CapEx versus OpEx, massive economies of scale, and the full set of Six Advantages of Cloud Computing are examined in `02-cloud-economics-and-six-advantages.md`. API/CLI/SDK control-plane mechanics are detailed in `03-aws-service-architecture-and-interaction-interfaces.md`.

## Cloud Service Models: The Control-to-Abstraction Continuum

Cloud services are categorized into three primary service models—**Infrastructure as a Service (IaaS)**, **Platform as a Service (PaaS)**, and **Software as a Service (SaaS)**—defined by where operational management responsibility splits between the cloud provider and the customer across the technology stack.

```mermaid
flowchart LR
    subgraph IAAS["IaaS (Maximum Control)"]
        direction TB
        subgraph IAAS_CUST["Customer-Managed"]
            I_DATA["Data & Configuration"]
            I_APP["Application Code"]
            I_RT["Runtime & Middleware"]
            I_OS["Guest Operating System"]
        end
        subgraph IAAS_PROV["AWS-Managed"]
            I_VIRT["Virtualization / Hypervisor"]
            I_HW["Physical Servers, Network & Storage"]
        end
        I_DATA --- I_APP --- I_RT --- I_OS --- I_VIRT --- I_HW
    end

    subgraph PAAS["PaaS (Balanced Abstraction)"]
        direction TB
        subgraph PAAS_CUST["Customer-Managed"]
            P_DATA["Data & Configuration"]
            P_APP["Application Code"]
        end
        subgraph PAAS_PROV["AWS-Managed"]
            P_RT["Runtime & Middleware"]
            P_OS["Guest Operating System"]
            P_VIRT["Virtualization / Hypervisor"]
            P_HW["Physical Servers, Network & Storage"]
        end
        P_DATA --- P_APP --- P_RT --- P_OS --- P_VIRT --- P_HW
    end

    subgraph SAAS["SaaS (Maximum Abstraction)"]
        direction TB
        subgraph SAAS_CUST["Customer-Managed"]
            S_DATA["User Data & Access Settings"]
        end
        subgraph SAAS_PROV["Provider-Managed"]
            S_APP["Application Software"]
            S_RT["Runtime & Middleware"]
            S_OS["Operating System"]
            S_VIRT["Virtualization"]
            S_HW["Physical Infrastructure"]
        end
        S_DATA --- S_APP --- S_RT --- S_OS --- S_VIRT --- S_HW
    end

    IAAS -->|"Less OS/Infra Control,<br/>Lower Ops Overhead"| PAAS
    PAAS -->|"Zero Infra Management,<br/>End-User Consumption"| SAAS

```

1. **IaaS Boundary:** AWS manages physical hardware, data center facilities, and the hypervisor virtualization layer; the customer provisions and manages guest operating systems, kernel patches, runtime dependencies, application code, and data.
2. **PaaS Boundary:** AWS extends management upward to include the operating system, runtime patching, and environment orchestration; the customer supplies application code, environment variables, and data.
3. **SaaS Boundary:** The service provider operates the entire stack from physical hardware through the end-user application software; the customer configures user access and consumes the application directly.

### Technical Comparison of Cloud Service Models

| Service Model | Provider-Managed Layers | Customer-Managed Layers | Control vs. Operational Overhead | Representative AWS / Industry Examples | Primary Architectural Use Case |
| --- | --- | --- | --- | --- | --- |
| **IaaS** (Infrastructure as a Service) | Physical facilities, server hardware, network fabric, storage hardware, hypervisor | Guest OS, OS patching, network firewall rules, runtime/middleware, application code, data | Highest administrative control and flexibility; highest customer operational maintenance | **Amazon EC2**, **Amazon VPC**, **Amazon EBS** | Custom OS/kernel configurations, lift-and-shift migrations, specialized software stacks requiring root/admin access |
| **PaaS** (Platform as a Service) | Physical infrastructure, hypervisor, guest OS, OS patching, runtime provisioning, scaling mechanics | Application source code, application-level configuration, customer data | Reduced infrastructure control; significantly lower operational overhead | **AWS Elastic Beanstalk**, **Amazon RDS** (managed database engine) | Rapid web application deployment and managed relational databases where teams prioritize code delivery over OS administration |
| **SaaS** (Software as a Service) | Entire hardware, virtualization, OS, runtime, application codebase, feature updates, and availability | End-user usage, tenant-level configuration, and customer-generated data | Lowest infrastructure control; zero infrastructure or software maintenance overhead | Web-based email platforms, **Amazon WorkMail**, **Amazon QuickSight** | Turnkey end-user productivity, collaboration, or business analytics applications requiring no custom software hosting |

### Engineering Trade-Offs: Choosing IaaS vs. PaaS vs. SaaS

* **Why IaaS instead of PaaS:** Select IaaS when workloads require custom Linux/Windows kernel tuning, non-standard runtime binaries, direct access to local NVMe/GPU hardware, or strict control over OS patching windows. Avoid IaaS when the engineering team lacks capacity to maintain OS security patches and high-availability orchestration.
* **Why PaaS instead of IaaS:** Select PaaS when standard application runtimes (e.g., Python, Java, Node.js) or relational database engines suffice and the priority is accelerating deployment velocity while delegating OS patching, capacity provisioning, and health monitoring to AWS.
* **Why SaaS instead of PaaS/IaaS:** Select SaaS when the capability is a commodity business function (such as corporate email or CRM) where building, hosting, or maintaining custom application code provides no competitive differentiation.

> [!IMPORTANT]
> Moving from IaaS toward SaaS does not eliminate customer security obligations—customers always retain responsibility for their own data, access permissions, and application-level configurations.

## Cloud Deployment Models and Topology Trade-Offs

Cloud deployment models define the physical and logical environments where application components execute and how cloud resources interconnect with existing infrastructure.

| Deployment Model | Infrastructure Location | Primary Driver / Use Case | Key Architectural Trade-Off | Cloud Elasticity Realized |
| --- | --- | --- | --- | --- |
| **Cloud (All-in / Cloud-Native)** | 100% hosted in public cloud provider data centers (e.g., AWS Regions) | Greenfield cloud-native applications or fully migrated legacy portfolios seeking full cloud automation | Requires internet/WAN dependency and adherence to cloud provider operational boundaries | **Full:** Compute, storage, and managed services scale dynamically on demand |
| **Hybrid** | Split between public cloud infrastructure and external/on-premises data centers | Extending on-premises capacity to the cloud, phased migrations, low-latency local processing, or retaining specific regulated datasets on-site | Increased network, identity, and operational complexity across two distinct infrastructure planes | **Partial:** Cloud-hosted tiers scale elastically; on-premises tiers remain hardware-bound |
| **On-Premises (Private Cloud)** | 100% hosted in customer-owned or colocation data centers using virtualization tools | Strict hardware dedication, legacy mainframe/licensing lock-in, or regulatory mandates prohibiting multi-tenant public cloud | Retains full hardware CapEx, facility overhead, and slow procurement cycles | **Minimal:** Virtualization improves local hardware utilization, but total capacity is capped by physical servers on site |

### Architectural Mechanics by Deployment Model

* **Cloud (All-in / Cloud-Native):** Every application tier executes inside AWS. Architectures can be assembled from low-level IaaS primitives (e.g., Amazon EC2, Amazon VPC) or higher-level abstracted services that offload scaling, patching, and infrastructure orchestration. Workloads are either engineered natively for cloud primitives or migrated from legacy data centers.
* **Hybrid:** Connects cloud-hosted infrastructure and applications with resources located outside the cloud—most commonly an existing corporate on-premises data center. Organizations use hybrid topologies to burst compute workloads, back up on-premises storage to AWS, or integrate cloud applications with internal databases and directories during multi-year migrations.
* **On-Premises (Private Cloud):** Deploys resources strictly inside local facilities using hypervisor virtualization and resource management software to increase hardware utilization. Although frequently termed a "private cloud," it retains the physical hardware lifecycle of legacy IT and is selected primarily when dedicated local hardware isolation is mandatory.

> [!WARNING]
> **Private Cloud Misconception:** Deploying virtualization tools in an on-premises data center does **not** deliver most cloud computing advantages. An on-premises private cloud still requires upfront hardware procurement, facility maintenance, and peak-capacity forecasting, and it cannot achieve the massive economies of scale of a public cloud provider.

## Traditional On-Premises IT to AWS Primitive Mapping

Nearly every physical appliance, server, and storage subsystem in a traditional enterprise data center maps to a software-defined AWS service or configuration primitive.

```mermaid
flowchart TB
    subgraph ONPREM["Traditional On-Premises Data Center"]
        direction TB
        subgraph OP_SEC["Security Tier"]
            OP_FW["Hardware Firewalls"]
            OP_ACL["Network ACL Appliances"]
            OP_ADM["IT Administrators"]
        end
        subgraph OP_NET["Networking Tier"]
            OP_RTR["Routers, Network Pipelines & Switches"]
        end
        subgraph OP_CMP["Compute Tier"]
            OP_SRV["Physical Servers & OS Images"]
        end
        subgraph OP_STG["Storage & Database Tier"]
            OP_DAS["DAS / SAN (Block)"]
            OP_NAS["NAS (Shared File)"]
            OP_OBJ["Unstructured File / Archive"]
            OP_DB["On-Premises RDBMS"]
        end
    end

    subgraph AWS["AWS Cloud Infrastructure"]
        direction TB
        subgraph AWS_SEC["Security Primitives"]
            A_SG["Security Groups"]
            A_NACL["Network ACLs (NACLs)"]
            A_IAM["AWS IAM"]
        end
        subgraph AWS_NET["Networking Primitives"]
            A_VPC["Amazon VPC & Elastic Load Balancing (ELB)"]
        end
        subgraph AWS_CMP["Compute Primitives"]
            A_EC2["Amazon Machine Images (AMIs) & Amazon EC2"]
        end
        subgraph AWS_STG["Storage & Database Services"]
            A_EBS["Amazon EBS (Block)"]
            A_EFS["Amazon EFS (File)"]
            A_S3["Amazon S3 (Object)"]
            A_RDS["Amazon RDS (Managed RDBMS)"]
        end
    end

    OP_FW --> A_SG
    OP_ACL --> A_NACL
    OP_ADM --> A_IAM
    OP_RTR --> A_VPC
    OP_SRV --> A_EC2
    OP_DAS --> A_EBS
    OP_NAS --> A_EFS
    OP_OBJ --> A_S3
    OP_DB --> A_RDS

```

1. **Security Translation:** Physical perimeter firewalls, switch-level ACLs, and manual administrator accounts map to instance-level **Security Groups**, subnet-level **Network ACLs**, and centralized identity governance via **AWS IAM**.
2. **Networking Translation:** Physical routers, switches, and hardware load balancers map to software-defined **Amazon VPC** routing/isolation boundaries and managed **Elastic Load Balancing (ELB)**.
3. **Compute Translation:** Bare-metal servers and golden OS installation media map to **Amazon Machine Images (AMIs)** and virtualized **Amazon EC2** instances.
4. **Storage and Database Translation:** Block arrays (DAS/SAN), network file shares (NAS), unstructured object payloads, and self-managed relational databases map to **Amazon EBS**, **Amazon EFS**, **Amazon S3**, and **Amazon RDS**, respectively.

### Master Mapping Table: On-Premises IT to AWS Primitives

| Architectural Layer | Traditional On-Premises Component | AWS Equivalent Service/Primitive | Core Functional Shift (Hardware → Software) |
| --- | --- | --- | --- |
| **Security** | Hardware Firewalls | **Security Groups** | Software-defined virtual firewall attached directly to elastic network interfaces (ENIs) at the instance level |
| **Security** | Network ACL Appliances | **Network ACLs (NACLs)** | Software-defined packet filtering rules applied at the VPC subnet boundary |
| **Security** | System Administrators / Local Directories | **AWS Identity and Access Management (IAM)** | Centralized, API-enforced authentication and fine-grained authorization across all AWS resources |
| **Networking** | Routers, Network Pipelines, Switches | **Amazon VPC** & **Elastic Load Balancing (ELB)** | Software-defined isolated virtual network topology with managed, elastically scaling traffic distribution |
| **Compute** | Physical Servers & OS Installation Media | **Amazon EC2** & **Amazon Machine Images (AMIs)** | On-demand virtual compute instances booted programmatically from reusable OS/software templates |
| **Storage** | Direct-Attached Storage (DAS) & SAN | **Amazon Elastic Block Store (Amazon EBS)** | Network-attached, persistent block-level storage volumes dynamically attached to EC2 instances |
| **Storage** | Network-Attached Storage (NAS) | **Amazon Elastic File System (Amazon EFS)** | Serverless, elastically scaling shared POSIX file system mounted concurrently across multiple instances |
| **Storage** | Unstructured File / Tape / Archive Storage | **Amazon Simple Storage Service (Amazon S3)** | HTTP/HTTPS-accessible flat-namespace object storage with virtually unlimited scalability |
| **Database** | Self-Managed On-Premises RDBMS | **Amazon Relational Database Service (Amazon RDS)** | Managed relational database service automating provisioning, OS/engine patching, and backups |

### Component-Level Mechanics and Integration Boundaries

#### Security Layer: Security Groups, Network ACLs, and AWS IAM

* **Security Groups (Regional/VPC-scoped, ENI-attached):** Virtual firewall rules controlling inbound and outbound traffic for attached compute resources (such as EC2 instances). Security Groups operate within an Amazon VPC and integrate directly with instance network interfaces.
* **Network ACLs (Regional/VPC-scoped, Subnet-attached):** Subnet-level packet filters that control traffic entering and exiting one or more subnets within an Amazon VPC, providing an additional network defense layer independent of instance-level Security Groups.
* **AWS IAM (Global scope):** Centralized identity and access control service governing who (users, groups, roles) is authenticated and authorized to invoke AWS APIs and manage resources across the account, replacing fragmented per-server administrator credentials.

#### Networking Layer: Amazon VPC and Elastic Load Balancing (ELB)

* **Amazon VPC (Regional scope, spanning Availability Zones):** Logically isolated virtual network dedicated to an AWS account where customers define private IP address spaces, subnets, route tables, and network gateways. It serves as the foundational network container for EC2, RDS, EFS mount targets, and load balancers.
* **Elastic Load Balancing (Regional scope, multi-AZ capable):** Managed traffic distribution service that automatically routes incoming application or network traffic across multiple healthy targets (such as EC2 instances) in one or more Availability Zones, replacing dedicated hardware load-balancing appliances.

#### Compute Layer: AMIs and Amazon EC2

* **Amazon Machine Images (AMIs) (Regional scope):** Immutable templates containing the software configuration (operating system, application server, and application binaries) required to launch compute instances consistently.
* **Amazon EC2 (Availability Zone-scoped instances within a Region):** Resizable virtual compute capacity running on AWS-managed physical hosts. EC2 instances launch from AMIs inside a VPC subnet, enforce traffic rules via Security Groups, and attach persistent block volumes via Amazon EBS.

#### Storage and Database Layer: EBS, EFS, S3, and RDS

* **Amazon EBS (Availability Zone scope):** Persistent block-level storage volumes designed for attachment to Amazon EC2 instances in the same Availability Zone. Functions like a virtualized DAS/SAN drive for boot volumes, transactional databases, and single-instance file systems.
* **Amazon EFS (Regional scope, multi-AZ):** Managed, shared network file system accessible concurrently by multiple EC2 instances across Availability Zones using standard NFS/POSIX semantics—directly replacing on-premises NAS appliances.
* **Amazon S3 (Regional bucket scope, globally unique bucket namespace):** Object-level storage accessed over HTTP/HTTPS APIs rather than OS block or file-system mounts. Stores immutable objects (data + metadata) identified by keys inside buckets.
* **Amazon RDS (Regional scope, AZ-deployed instances):** Managed relational database service supporting engines such as MySQL, PostgreSQL, Oracle, SQL Server, and MariaDB. Replaces on-premises RDBMS server administration by automating hardware provisioning, engine patching, and backup workflows while leaving schema design and query optimization to the customer.

> [!TIP]
> When mapping legacy workloads to AWS storage, match the **access protocol** first: OS-level block device (`EBS`), concurrent POSIX/NFS file share (`EFS`), or HTTP/HTTPS REST object API (`S3`).

## Key Architectural Trade-Offs & Technical Edge Cases

* **Private Cloud vs. Public Cloud Economics (Exam Trap):** An on-premises deployment using virtualization tools ("private cloud") is **not** equivalent to public cloud computing. It provides dedicated local hardware isolation, but forfeits pay-as-you-go elasticity, rapid global deployment, and massive economies of scale.
* **IaaS vs. PaaS Boundary on AWS (EC2 vs. Elastic Beanstalk):** **Amazon EC2** is strictly **IaaS**—the customer owns guest OS patching, runtime configuration, and scaling setup. **AWS Elastic Beanstalk** operates as a **PaaS** orchestration layer that abstracts provisioning, load balancing, and OS/runtime management while still provisioning underlying EC2 instances inside the customer's account.
* **Storage Primitive Mapping Precision (EBS vs. EFS vs. S3):**
  * Do **not** map **Amazon S3** to SAN or NAS. S3 is **object storage** accessed over HTTP/HTTPS APIs and cannot be natively mounted as a bootable OS block volume or standard POSIX file system.
  * Map **DAS/SAN** (block storage) to **Amazon EBS**, and map **NAS** (shared network file storage) to **Amazon EFS**.


* **Scope Boundaries Across Mapped Primitives:**
  * **Global:** AWS IAM.
  * **Regional:** Amazon VPC, AMIs, Amazon S3 buckets, Amazon EFS, Elastic Load Balancing, Amazon RDS (service control plane).
  * **Availability Zone (AZ):** Individual Amazon EC2 instances and Amazon EBS volumes (an EBS volume can only attach to an EC2 instance within the same AZ).


* **Hybrid vs. All-in Cloud Decision Rule:** Choose **Hybrid** only when concrete technical, latency, regulatory, or phased-migration constraints require active integration with on-premises systems; otherwise, **Cloud (All-in)** eliminates dual-environment network complexity and maximizes operational elasticity.

> [!CAUTION]
> Treating an on-premises server migration as a 1:1 static hardware copy (running oversized EC2 instances 24/7 with no Auto Scaling or managed services) preserves legacy operational overhead and negates the core architectural benefits of infrastructure as software.
