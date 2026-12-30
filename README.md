# AWS Academy Study

<p>
  <img src="https://img.shields.io/badge/AWS-Academy-FF9900?style=flat-square" alt="AWS Academy" />
  <img src="https://img.shields.io/badge/Language-English-0A66C2?style=flat-square" alt="Language: English" />
  <img src="https://img.shields.io/badge/Format-GitHub%20Flavored%20Markdown-24292F?style=flat-square" alt="Format: GitHub Flavored Markdown" />
  <img src="https://img.shields.io/badge/Diagrams-Mermaid-E10098?style=flat-square" alt="Diagrams: Mermaid" />
  <img src="https://img.shields.io/badge/License-MIT-2EA44F?style=flat-square" alt="License: MIT" />
</p>

A personal, multi-course technical knowledge base documenting **AWS Academy** curricula from an engineering and cloud architecture perspective. Rather than summarizing slides at a surface level, this repository consolidates AWS services, infrastructure primitives, networking behavior, security boundaries, and architectural trade-offs into self-contained, reference-grade Markdown guides.

## Purpose & Philosophy

Most introductory cloud notes rely on high-level abstractions or everyday analogies that break down as soon as you design real systems or sit for AWS certification exams. Every document in this repository follows strict technical writing principles:

- **Literal, Non-Abstract Explanations:** Zero metaphors and zero analogies. Concepts are explained directly through computer science, networking, operating system, distributed systems, and AWS infrastructure mechanics.
- **Systems-Level Depth:** Every core service or primitive is broken down by **what it is** (exact definition and architectural scope: Global, Regional, Availability Zone, or Edge), **how it works internally**, **how it integrates** with adjacent AWS services, **why it is chosen over alternatives** (*Why X vs. Y*), and **where/when it should or should not be used**.
- **Modular, Non-Overlapping Coverage:** Each course is divided into its official modules, and each module is split into focused Markdown files with strict scope boundaries to prevent redundancy and make revision fast.
- **English-First Terminology:** All notes use exact official AWS service names, configuration primitives, and exam vocabulary in English.

## Courses Included

Each course lives in its own top-level directory with a dedicated `README.md` containing its module index, internal organization, and study progress.

| Course | Focus Area | Status |
| :--- | :--- | :--- |
| [**01 — AWS Academy Cloud Foundations**](./01-cloud-foundations/) | Core AWS cloud concepts, economics, global infrastructure, security, networking, compute, storage, databases, architecture, and monitoring | In Progress |

> [!NOTE]
> Additional AWS Academy tracks (such as Cloud Architecting, Data Engineering, or Cloud Developing) will be added as independent top-level directories following the same documentation standards.

## Reading Guide & Notation

All courses across this repository share a consistent visual grammar rendered natively by GitHub:

- **Mermaid Diagrams:** Used to model network topologies, request/response flows, IAM evaluation logic, and service-to-service integrations alongside step-by-step technical breakdowns.
- **Comparison & Decision Tables:** Used whenever comparing service tiers, storage classes, database engines, or architectural patterns across concrete operational dimensions.
- **Technical Snippets:** Concise AWS CLI commands, IAM policy JSON blocks, CIDR breakdowns, and configuration examples included wherever concrete syntax clarifies behavior.
- **GitHub Callout Alerts:** Each alert level carries a specific technical meaning:

> [!NOTE]
> Baseline definitions, default AWS behaviors, or infrastructure scope boundaries (Global, Regional, Availability Zone, or Edge).

> [!TIP]
> Practical engineering best practices, cost-optimization patterns, and operational recommendations.

> [!IMPORTANT]
> Critical conceptual distinctions, non-obvious service dependencies, and frequently tested certification rules.

> [!WARNING]
> Common misconfigurations, scaling bottlenecks, default quota limits, or hidden billing traps.

> [!CAUTION]
> Security boundaries, irreversible or destructive actions, and Shared Responsibility Model constraints.

## How to Use This Repository

1. **Follow a Course Sequentially:** Open any course directory and start from its internal `README.md` to navigate its modules in curriculum order.
2. **Use as a Technical Reference:** Jump directly to specific topic files when reviewing how an AWS service operates, connects to other services, or compares against alternatives.
3. **Certification & Interview Review:** Focus on the comparison tables, callout alerts, and the closing **Key Architectural Trade-Offs & Technical Edge Cases** section at the end of every file.

## Disclaimer

This is an independent personal study repository created for educational purposes. Amazon Web Services (AWS), AWS Academy, and all related service names and trademarks belong to Amazon.com, Inc. or its affiliates.

## License

This repository is released under the [MIT License](./LICENSE).
