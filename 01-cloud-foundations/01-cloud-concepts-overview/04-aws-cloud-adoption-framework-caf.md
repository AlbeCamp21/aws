# Enterprise Cloud Transformation with the AWS Cloud Adoption Framework (AWS CAF)

This document details the operational structure of the **AWS Cloud Adoption Framework (AWS CAF)**, defining how organizations coordinate **People**, **Processes**, and **Technology** to migrate IT portfolios to AWS. It decomposes the six CAF **Perspectives**—divided into three business-focused and three technology-focused domains—into their exact **Capabilities**, stakeholder ownership boundaries, and gap-analysis workstreams.

## Table of Contents

* Organizational Alignment Mechanics: People, Processes, and Technology
* AWS CAF Structural Hierarchy and Gap-Analysis Workflow
* Business-Focused Perspectives: Business, People, and Governance
* Technology-Focused Perspectives: Platform, Security, and Operations
* AWS CAF Six Perspectives Master Matrix
* Stakeholder-to-Perspective Ownership Routing
* Key Architectural Trade-Offs & Technical Edge Cases

## Organizational Alignment Mechanics: People, Processes, and Technology

Cloud adoption is not an instantaneous technical cutover. Migrating workloads to AWS fundamentally alters how an enterprise procures infrastructure, budgets for variable IT consumption, enforces security controls, and executes daily operations.

* **Why Technology-Only Migration Fails:** Replicating servers into AWS without updating procurement workflows, financial tracking, staff training, and incident-response procedures results in unmonitored cloud spend, misconfigured security boundaries, and operational bottlenecks.
* **State-Transition Requirement:** Business and IT leadership must explicitly model three states before executing large-scale migrations:
    1. **Current State:** Baseline inventory of existing infrastructure, organizational roles, skill proficiencies, and operational processes.
    2. **Target State:** Defined cloud architecture, operating model, and measurable business outcomes required post-migration.
    3. **Transition Path:** Prioritized skill development, process redesign, and cross-departmental alignment required to close the delta between current and target states.


* **Cross-Organizational Participation:** Stakeholders inside IT (architecture, security, operations) and outside IT (finance, HR, legal/licensing, executive leadership) must jointly execute changes across the entire IT lifecycle.

## AWS CAF Structural Hierarchy and Gap-Analysis Workflow

* **What it is:** A structured guidance methodology created by AWS to help organizations identify skill and process deficiencies and build an organization-wide, lifecycle-spanning cloud adoption plan.
* **How it works:**
    1. **Perspectives (Top Level):** AWS CAF organizes guidance into **six focus areas**—three centered on **business capabilities** (**Business**, **People**, **Governance**) and three centered on **technical capabilities** (**Platform**, **Security**, **Operations**).
    2. **Capabilities (Functional Level):** Each Perspective decomposes into discrete **Capabilities** representing specific operational responsibilities owned or managed by functionally related stakeholders.
    3. **Gap Identification:** Stakeholders evaluate current organizational maturity against each Capability to pinpoint missing skills, manual processes, or governance blind spots.
    4. **Prescriptive Workstreams:** Identified gaps are converted into concrete, sequenced action plans (workstreams) that drive repeatable migration execution.



```mermaid
flowchart TB
    CAF["AWS Cloud Adoption Framework (People, Processes, Technology)"]

    subgraph BIZ_DOM["Business Capabilities Focus"]
        direction TB
        BIZ["Business Perspective (4 Capabilities)"]
        PPL["People Perspective (5 Capabilities)"]
        GOV["Governance Perspective (4 Capabilities)"]
    end

    subgraph TECH_DOM["Technical Capabilities Focus"]
        direction TB
        PLAT["Platform Perspective (6 Capabilities)"]
        SEC["Security Perspective (5 Capabilities)"]
        OPS["Operations Perspective (7 Capabilities)"]
    end

    GAP["Capability Maturity & Skill / Process Gap Analysis"]
    WS["Prescriptive Cloud Migration Workstreams"]

    CAF --> BIZ_DOM
    CAF --> TECH_DOM
    BIZ_DOM --> GAP
    TECH_DOM --> GAP
    GAP --> WS

```

1. **Top-Level Decomposition:** AWS CAF partitions enterprise cloud readiness into two parallel domains: **Business Capabilities** and **Technical Capabilities**.
2. **Domain Specialization:** Business Perspectives govern financial justification, workforce readiness, and IT-to-business portfolio alignment; Technical Perspectives govern target-state architecture, security controls, and runtime operations.
3. **Convergence into Execution:** All six Perspectives feed into a unified **Capability Gap Analysis**, producing **Prescriptive Migration Workstreams** tailored to the organization's exact deficiencies.

## Business-Focused Perspectives: Business, People, and Governance

### 1. Business Perspective

* **Primary Objective:** Ensure IT strategy and cloud investments align directly with business requirements and can be traced to demonstrable, measurable business outcomes.
* **Key Stakeholders:** Business managers, Finance managers, Budget owners, Strategy stakeholders.
* **Core Capabilities:**
    * **IT Finance:** Adapting financial planning, budgeting, and cost-tracking models from static hardware procurement to variable cloud consumption.
    * **IT Strategy:** Defining how cloud adoption supports long-term organizational growth, market responsiveness, and competitive positioning.
    * **Benefits Realization:** Establishing quantifiable metrics to validate that cloud investments deliver expected business value and ROI.
    * **Business Risk Management:** Identifying and mitigating commercial, financial, and strategic risks associated with cloud transition.



### 2. People Perspective

* **Primary Objective:** Evaluate organizational structures, functional roles, skill requirements, and internal processes to prioritize technical training, staffing, and organizational change management for an agile cloud operating model.
* **Key Stakeholders:** Human Resources (HR), Staffing managers, People managers.
* **Core Capabilities:**
    * **Resource Management:** Forecasting cloud staffing needs, recruiting specialized talent, and allocating personnel across migration workstreams.
    * **Incentive Management:** Aligning compensation, recognition, and performance incentives with cloud adoption objectives.
    * **Career Management:** Defining updated role descriptions and career progression paths for cloud engineering, architecture, and operations roles.
    * **Training Management:** Designing structured technical upskilling and certification programs to close identified cloud competency gaps.
    * **Organizational Change Management:** Managing cultural transition, communication plans, and cross-team operating model adjustments.



### 3. Governance Perspective

* **Primary Objective:** Ensure organizational skills and processes align IT strategy and goals with business strategy and goals to maximize business value from IT investments and minimize business risks.
* **Key Stakeholders:** Chief Information Officer (CIO), Program managers, Enterprise architects, Business analysts, Portfolio managers.
* **Core Capabilities:**
    * **Portfolio Management:** Evaluating, prioritizing, and governing the organization's application and infrastructure portfolio for cloud migration.
    * **Program and Project Management:** Coordinating cross-functional migration schedules, milestones, dependencies, and delivery execution.
    * **Business Performance Measurement:** Defining KPIs and operational scorecards that measure how IT delivery impacts business performance.
    * **License Management:** Tracking software vendor licensing terms, entitlement portability (e.g., BYOL), and compliance during cloud transitions.



## Technology-Focused Perspectives: Platform, Security, and Operations

### 4. Platform Perspective

* **Primary Objective:** Understand and communicate the architecture of IT systems and their interdependencies, and define the target-state cloud environment in detail using repeatable principles and patterns for new deployments and on-premises migrations.
* **Key Stakeholders:** Chief Technology Officer (CTO), IT managers, Solutions architects.
* **Core Capabilities:**
    * **Compute Provisioning:** Designing target-state compute topologies, sizing patterns, and deployment standards.
    * **Network Provisioning:** Architecting virtual network isolation, hybrid connectivity, routing, and traffic distribution topologies.
    * **Storage Provisioning:** Selecting and standardizing object, block, and file storage architectures aligned with durability and throughput requirements.
    * **Database Provisioning:** Defining relational, non-relational, and analytical database architectures and migration patterns.
    * **Systems and Solution Architecture:** Documenting end-to-end system blueprints, component interfaces, and architectural standards.
    * **Application Development:** Establishing cloud-native development, build, and deployment patterns for software engineering teams.



### 5. Security Perspective

* **Primary Objective:** Ensure the organization meets its security objectives across visibility, auditability, control, and agility by structuring the selection and implementation of technical security controls.
* **Key Stakeholders:** Chief Information Security Officer (CISO), IT security managers, IT security analysts.
* **Core Capabilities:**
    * **Identity and Access Management:** Enforcing centralized authentication, least-privilege authorization, and credential lifecycle governance.
    * **Detective Control:** Implementing continuous logging, auditing, and telemetry inspection to identify unauthorized activity or configuration drift.
    * **Infrastructure Security:** Hardening network perimeters, virtual subnets, compute hosts, and host-level access controls.
    * **Data Protection:** Applying encryption in transit and at rest, key management, and data classification controls.
    * **Incident Response:** Establishing automated and procedural workflows to detect, contain, investigate, and remediate security events.



### 6. Operations Perspective

* **Primary Objective:** Define how daily, quarterly, and annual IT operations execute in alignment with business operations, establishing standard operating procedures, technical training, and process updates for sustained cloud execution.
* **Key Stakeholders:** IT operations managers, IT support managers.
* **Core Capabilities:**
    * **Service Monitoring:** Tracking infrastructure availability, health checks, and service-level operational telemetry.
    * **Application Performance Monitoring:** Measuring application latency, error rates, throughput, and end-user transaction performance.
    * **Resource Inventory Management:** Maintaining an accurate, automated catalog of deployed cloud resources and configuration states.
    * **Release Management / Change Management:** Governing deployment pipelines, controlled rollouts, and rollback procedures to minimize service disruption.
    * **Reporting and Analytics:** Generating operational health, SLA adherence, and capacity trend reports for stakeholders.
    * **Business Continuity / Disaster Recovery:** Designing and validating backup schedules, failover procedures, and recovery time/point objectives (RTO/RPO).
    * **IT Service Catalog:** Publishing standardized, pre-approved IT infrastructure and application offerings for self-service internal consumption.



## AWS CAF Six Perspectives Master Matrix

| Perspective | Focus Domain (Business vs. Technical) | Primary Objective | Key Stakeholders | Core Capabilities |
| --- | --- | --- | --- | --- |
| **Business** | Business | Align IT investments with business needs and traceable commercial outcomes | Business managers, Finance managers, Budget owners, Strategy stakeholders | IT Finance, IT Strategy, Benefits Realization, Business Risk Management |
| **People** | Business | Prioritize technical training, staffing, and organizational change for agility | HR, Staffing, People managers | Resource Management, Incentive Management, Career Management, Training Management, Organizational Change Management |
| **Governance** | Business | Align IT strategy/goals with business strategy/goals to maximize value and minimize risk | CIO, Program managers, Enterprise architects, Business analysts, Portfolio managers | Portfolio Management, Program and Project Management, Business Performance Measurement, License Management |
| **Platform** | Technical | Define target-state IT architecture, system relationships, and migration patterns | CTO, IT managers, Solutions architects | Compute Provisioning, Network Provisioning, Storage Provisioning, Database Provisioning, Systems and Solution Architecture, Application Development |
| **Security** | Technical | Structure selection and implementation of security controls for visibility, auditability, control, and agility | CISO, IT security managers, IT security analysts | Identity and Access Management, Detective Control, Infrastructure Security, Data Protection, Incident Response |
| **Operations** | Technical | Define and align daily, quarterly, and annual IT operating procedures with business operations | IT operations managers, IT support managers | Service Monitoring, Application Performance Monitoring, Resource Inventory Management, Release/Change Management, Reporting and Analytics, Business Continuity/DR, IT Service Catalog |

> [!NOTE]
> The capability inventory above reflects the official AWS Academy Cloud Foundations curriculum model (6 Perspectives divided into Business vs. Technical domains). While newer AWS CAF 3.0 documentation introduces additional transformation domains, AWS Cloud Practitioner and AWS Academy assessments consistently test the core six-perspective structure and stakeholder ownership boundaries defined here.

## Stakeholder-to-Perspective Ownership Routing

```mermaid
flowchart LR
    S1["CFO, Finance & Budget Owners"] --> P1["Business Perspective"] --> O1["Cloud Business Case & ROI Tracking"]
    S2["HR, Staffing & People Managers"] --> P2["People Perspective"] --> O2["Skill Gap Analysis, Training & Org Change"]
    S3["CIO, Enterprise Architects & Portfolio Mgrs"] --> P3["Governance Perspective"] --> O3["Portfolio Prioritization & License Governance"]
    S4["CTO, IT Managers & Solutions Architects"] --> P4["Platform Perspective"] --> O4["Target-State Cloud Architecture Blueprints"]
    S5["CISO, Security Managers & Analysts"] --> P5["Security Perspective"] --> O5["IAM, Detective Controls & Incident Response"]
    S6["IT Operations & Support Managers"] --> P6["Operations Perspective"] --> O6["Monitoring, Change Mgmt & Business Continuity / DR"]

```

1. **Executive & Finance Alignment (`Business`):** Finance and strategy owners establish the economic justification and risk posture before capital or budgets shift.
2. **Workforce Readiness (`People`):** HR and people managers identify role transitions and execute targeted cloud training.
3. **Portfolio & Program Oversight (`Governance`):** The CIO and enterprise architects coordinate migration sequencing, license compliance, and business performance measurement.
4. **Architectural Blueprinting (`Platform`):** The CTO and solutions architects design the target-state compute, network, storage, database, and application stack.
5. **Control Implementation (`Security`):** The CISO and security engineering teams embed IAM, data protection, detective controls, and incident-response workflows.
6. **Sustained Run-State Execution (`Operations`):** IT operations and support managers run continuous monitoring, change/release management, inventory tracking, and disaster recovery.

### CAF Perspective Disambiguation Guide (Exam Scenarios)

| Organizational Requirement / Gap | Correct AWS CAF Perspective | Commonly Confused Perspective (and Why It Is Wrong) |
| --- | --- | --- |
| Updating employee career paths, incentives, and cloud certification training plans | **People** | *Governance* — Governance manages portfolios, programs, and licenses, not HR training or career structures |
| Building a cloud business case to trace IT spend to measurable commercial ROI | **Business** | *Governance* — Governance measures IT-to-business performance alignment, whereas IT Finance and Benefits Realization belong strictly to Business |
| Managing third-party software licenses and prioritizing which legacy apps migrate first | **Governance** | *Business* — Portfolio Management and License Management are explicit Governance capabilities owned by CIO/Enterprise Architects |
| Designing target-state VPC topologies, database engines, and compute provisioning patterns | **Platform** | *Operations* — Platform designs and provisions target-state architectures; Operations runs and monitors them post-deployment |
| Implementing detective logging controls, data encryption, and security incident response | **Security** | *Governance* — Technical security controls and incident response belong to the technical Security Perspective, not business Governance |
| Defining daily monitoring, release/change management, resource inventory, and DR failover procedures | **Operations** | *Platform* — Business Continuity/DR and day-to-day monitoring/change management are Operations capabilities, not initial architecture design |

## Key Architectural Trade-Offs & Technical Edge Cases

* **Business vs. Governance Perspective Trap:** Both belong to the Business Capabilities domain, but their boundaries are distinct:
    * **Business Perspective** = *IT Finance, IT Strategy, Benefits Realization, Business Risk Management* (owned by Finance/Budget/Strategy leaders).
    * **Governance Perspective** = *Portfolio Management, Program/Project Management, Business Performance Measurement, License Management* (owned by the CIO, Enterprise Architects, and Portfolio Managers).


* **Governance vs. Security Perspective Trap:** Never assign technical security controls (IAM, detective controls, infrastructure hardening, encryption, incident response) to **Governance**. Those capabilities reside exclusively in the **Security Perspective** under the Technical Capabilities domain.
* **Platform vs. Operations Perspective Trap:** Use the *design/build vs. run/sustain* boundary to separate these two technical perspectives:
    * **Platform** defines *what* the target-state architecture looks like (Compute, Network, Storage, Database provisioning, Solution Architecture, App Dev).
    * **Operations** defines *how* the running environment is operated daily, quarterly, and annually (Monitoring, APM, Inventory, Release/Change Management, Reporting, Business Continuity/DR, IT Service Catalog).


* **AWS CAF vs. AWS Well-Architected Framework Trap:**
    * **AWS CAF** addresses **organizational readiness and cloud migration planning** across **6 Perspectives** (*Business, People, Governance, Platform, Security, Operations*).
    * **AWS Well-Architected Framework** (covered in Module 9) evaluates **technical workload design quality** across **6 Pillars** (*Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability*).
    * Do not mix CAF Perspectives with Well-Architected Pillars on certification exams—for example, *Reliability* and *Cost Optimization* are Well-Architected Pillars, whereas *Governance* and *People* are AWS CAF Perspectives.



> [!IMPORTANT]
> **Exam Heuristic for Perspective Ownership:** If a question asks about **budgeting/ROI** → *Business*; **training/HR/culture** → *People*; **portfolios/licenses/CIO oversight** → *Governance*; **architecture blueprints/provisioning** → *Platform*; **IAM/encryption/incident response** → *Security*; **monitoring/change management/DR** → *Operations*.
