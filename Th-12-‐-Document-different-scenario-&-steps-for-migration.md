# Cloud Migration Guide: Scenarios & Steps

## Table of Contents

1. [Introduction](#1-introduction)
2. [Common Migration Steps](#2-common-migration-steps)
3. [Scenario 1: Inter-Region Migration](#3-scenario-1--same-cloud-same-tenancy-inter-region-migration)
4. [Scenario 2: Inter-Tenancy Migration](#4-scenario-2--same-cloud-inter-tenancy-migration)
5. [Scenario 3: OCI to Azure](#5-scenario-3--inter-cloud-migration-oci-to-azure)
6. [Scenario 4: On-Premises to Cloud](#6-scenario-4--on-premises-to-cloud-migration)
7. [Scenario Comparison](#7-scenario-comparison)
8. [Go / No-Go Checklist](#8-go--no-go-checklist)
9. [Risk Register](#9-risk-register)
10. [Roles & Responsibilities (RACI)](#10-roles--responsibilities-raci)
11. [Migration Lifecycle Summary](#11-migration-lifecycle-summary)
12. [Glossary](#12-glossary)

---

# 1. Introduction

Migration is the process of moving applications, databases, data, and infrastructure from an existing environment to a target environment.

Migration can happen between regions, between cloud tenancies, between different cloud providers, or from an on-premises data center to the cloud.

**Typical drivers:** scalability, availability, performance, security, operational efficiency, cost optimization, compliance requirements, and hardware or software end-of-life. The goal is always to achieve these while minimizing business disruption.

## 1.1 Scope & Assumptions

- Examples in Scenarios 1, 2, and 4 use **Oracle Cloud Infrastructure (OCI)** terminology (tenancy, compartment, DRG, RPC, FastConnect). Equivalent concepts exist in other clouds (for example, AWS accounts/Transit Gateway, Azure subscriptions/VNet peering).
- Scenario 3 covers **OCI to Microsoft Azure**.
- Tool and service names should be verified against current vendor documentation before use.

## 1.2 Choosing Your Scenario

```mermaid
flowchart TD
    A["Start: Migration request"] --> B{"Where is the source?"}
    B -->|"On-premises data center"| S4["Scenario 4: On-Premises to Cloud"]
    B -->|"Public cloud"| C{"Is the target the same cloud provider?"}
    C -->|"No, different provider"| S3["Scenario 3: Inter-Cloud, OCI to Azure"]
    C -->|"Yes"| D{"Is the target in the same tenancy?"}
    D -->|"Yes, different region"| S1["Scenario 1: Inter-Region"]
    D -->|"No, different tenancy"| S2["Scenario 2: Inter-Tenancy"]
    S1 --> Z["Apply Common Steps in Section 2 plus scenario specifics"]
    S2 --> Z
    S3 --> Z
    S4 --> Z
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    class A entry
    class B,C,D dec
    class S4,S3,S1,S2,Z proc
```

---

# 2. Common Migration Steps

The following steps apply to most migration scenarios. The exact activities vary depending on the source environment, target platform, application architecture, and business requirements.

## 2.0 End-to-End Lifecycle Flow

```mermaid
flowchart TD
    P1["Phase 1: Plan"] --> P2["Phase 2: Design"] --> P3["Phase 3: Build"] --> P4["Phase 4: Migrate"] --> P5["Phase 5: Cutover"] --> P6["Phase 6: Operate and Close"]

    P1 --- P1a["Discovery, Dependency Mapping, 6R, Cost, RTO/RPO, Security and Compliance"]
    P2 --- P2a["HLD, LLD, Wave Planning, Tooling Selection"]
    P3 --- P3a["Target Environment, Connectivity"]
    P4 --- P4a["Pilot, Data and Application Migration, Testing, UAT"]
    P5 --- P5a["Production Readiness, Runbook, Go/No-Go, Cutover"]
    P6 --- P6a["Hypercare, Optimization, Closure, Decommissioning"]
    style P1 fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:2px
    style P2 fill:#7c3aed,stroke:#4c1d95,color:#fff,stroke-width:2px
    style P3 fill:#0d9488,stroke:#134e4a,color:#fff,stroke-width:2px
    style P4 fill:#d97706,stroke:#78350f,color:#fff,stroke-width:2px
    style P5 fill:#dc2626,stroke:#7f1d1d,color:#fff,stroke-width:2px
    style P6 fill:#16a34a,stroke:#14532d,color:#fff,stroke-width:2px
    style P1a fill:#dbeafe,stroke:#2563eb,color:#0f172a,stroke-width:2px
    style P2a fill:#ede9fe,stroke:#7c3aed,color:#2e1065,stroke-width:2px
    style P3a fill:#ccfbf1,stroke:#0d9488,color:#042f2e,stroke-width:2px
    style P4a fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    style P5a fill:#fecaca,stroke:#dc2626,color:#450a0a,stroke-width:2px
    style P6a fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
```

## 2.1 Discovery & Assessment

Collect information about the existing infrastructure and understand what needs to be migrated: servers, applications, databases, storage, network configuration, operating systems, resource utilization, licensing, and business requirements.

The objective is to understand the current environment before selecting a migration strategy.

## 2.2 Application Dependency Mapping

Identify the connections between applications, databases, servers, and external systems. This determines which components must be migrated together and which network connections must exist in the target environment.

Proper dependency mapping reduces the risk of application failures after migration.

## 2.3 Select the 6R Migration Strategy

- **Rehost:** Move the workload with minimal changes.
- **Replatform:** Move the workload with limited platform modifications.
- **Refactor:** Modify or redesign the application to improve its architecture.
- **Repurchase:** Replace the existing solution with another product or SaaS service.
- **Retain:** Keep the workload in the existing environment.
- **Retire:** Decommission workloads that are no longer required.

> Some frameworks add a seventh option, **Relocate** (moving a hypervisor-based platform such as VMware as-is).

Select the strategy based on technical feasibility, cost, business requirements, and application complexity.

```mermaid
flowchart TD
    A["Workload"] --> B{"Still needed by the business?"}
    B -->|"No"| R1["Retire"]
    B -->|"Yes"| C{"Can it move now?"}
    C -->|"No: compliance, latency, or dependency blockers"| R2["Retain"]
    C -->|"Yes"| D{"Is a SaaS or COTS replacement available?"}
    D -->|"Yes"| R3["Repurchase"]
    D -->|"No"| E{"Does the architecture need to change?"}
    E -->|"Yes, major redesign"| R4["Refactor"]
    E -->|"Minor tuning, such as managed DB"| R5["Replatform"]
    E -->|"No"| R6["Rehost"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    class A entry
    class B dec
    style R1 fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class C dec
    style R2 fill:#fed7aa,stroke:#ea580c,color:#431407,stroke-width:2px
    class D dec
    style R3 fill:#ede9fe,stroke:#8b5cf6,color:#2e1065,stroke-width:2px
    class E dec
    style R4 fill:#fecaca,stroke:#dc2626,color:#450a0a,stroke-width:2px
    style R5 fill:#ccfbf1,stroke:#14b8a6,color:#042f2e,stroke-width:2px
    style R6 fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
```

## 2.4 Security & Compliance Assessment

Define security and regulatory requirements before design begins:

- Data classification and sensitivity
- Data residency and sovereignty rules (these can decide whether a migration is permitted at all)
- Encryption at rest and in transit, and key management (for example, OCI Vault, Azure Key Vault)
- Identity and access model, least privilege, and audit logging
- Applicable standards (for example, ISO 27001, PCI DSS, GDPR, local regulations)

## 2.5 Cost Estimation & Budget Approval

Estimate the migration cost and the ongoing operational cost in the target environment, covering compute, storage, databases, networking, licensing, **data transfer (egress) charges**, backup, monitoring, and support.

Obtain budget approval before implementation begins.

## 2.6 Define RTO & RPO

**RTO (Recovery Time Objective)** is the maximum acceptable time to restore a service after a disruption.

**RPO (Recovery Point Objective)** is the maximum acceptable amount of data loss, measured in time.

Define these for **both** the migration cutover (acceptable downtime and data loss window) and the target steady-state disaster recovery. They influence the backup, replication, migration, and rollback strategy.

## 2.7 Migration Planning, Waves & Pilot

Group workloads into **migration waves** using the dependency map, business criticality, and risk. Schedule maintenance windows and agree on a communication plan.

Run a **pilot** with a low-risk workload first to validate the tooling, timings, connectivity, and runbook before migrating critical systems.

```mermaid
flowchart LR
    A["Dependency map and criticality"] --> B["Group workloads into waves"]
    B --> C["Pilot wave: low-risk workload"]
    C --> D{"Pilot successful?"}
    D -->|"No"| E["Fix tooling, runbook, or design"] --> C
    D -->|"Yes"| F["Wave 1"] --> G["Wave 2"] --> H["Wave N"]
    H --> I["Lessons learned fed into next wave"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,C,E,F,G,H proc
    class D dec
    class I done
```

## 2.8 High-Level Design (HLD)

The HLD describes the target architecture: infrastructure components, network architecture, application architecture, security, connectivity, availability, and disaster recovery approach. It must be reviewed and approved by the relevant stakeholders.

## 2.9 Low-Level Design (LLD)

The LLD provides detailed implementation information based on the approved HLD: network ranges, subnets, routes, security rules, compute sizing, storage configuration, access permissions, monitoring, backup, and resource naming standards.

## 2.10 Migration Tooling Selection

Select the migration method and tools per workload type (see the per-scenario tool tables). Validate that the tools support the source and target versions, data volumes, and downtime window.

## 2.11 Target Environment Preparation

Prepare the target environment according to the approved design: networking, compute, storage, databases, IAM, security policies, backup, **disaster recovery**, monitoring, and logging.

The target environment must be ready before application and data migration begins.

## 2.12 Source-to-Target Connectivity

Establish connectivity between source and target when required (VPN, private connectivity, DRG/RPC, or supported cloud interconnect). Validate routing, security rules, required ports, DNS, and application connectivity before transferring data.

```mermaid
flowchart TD
    A["Plan IP ranges: no CIDR overlap"] --> B["Provision connectivity"]
    B --> C["Configure routing and security rules"]
    C --> D["Validate DNS and required ports"]
    D --> E{"Connectivity test passed?"}
    E -->|"No"| F["Troubleshoot routes, firewall, and NSG/security lists"] --> C
    E -->|"Yes"| G["Test throughput against data volume"]
    G --> H{"Throughput sufficient for the migration window?"}
    H -->|"No"| I["Upgrade link or use offline transfer"] --> G
    H -->|"Yes"| J["Ready for data migration"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef ok fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
    class A entry
    class B,C,D,F,G,I proc
    class E,H dec
    class J ok
```

## 2.13 Data & Application Migration

Move application components and data using the selected method: backup and restore, replication, data transfer, application deployment, or migration tools.

For applications that remain active during migration, use incremental synchronization to transfer changes made after the initial data copy.

```mermaid
flowchart LR
    A["Initial full copy"] --> B["Validate initial copy"]
    B --> C["Incremental sync of changes"]
    C --> D{"Is the application live?"}
    D -->|"Yes"| C
    D -->|"No, frozen at cutover"| E["Final sync"]
    E --> F["Data consistency check"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    class A entry
    class B,C,E,F proc
    class D dec
```

## 2.14 Testing & Validation

Test the migrated environment before production cutover:

- Infrastructure health and network connectivity
- Application functionality and database connectivity
- Data consistency and integrity
- Security testing
- Performance and load testing
- DR and failover testing
- **User Acceptance Testing (UAT)** by QA and business users, with formal sign-off

## 2.15 Production Readiness

Confirm the application, database, connectivity, security, backup, monitoring, and support arrangements are ready. The runbook, rollback plan, change approval, and business sign-offs must be available before cutover.

## 2.16 Migration Runbook & Rollback Plan

The **runbook** documents the sequence of activities, responsible teams, timings, validation steps, and communication process.

The **rollback plan** defines the conditions under which the migration is reversed and how service is restored to the source. Data consistency must be considered before switching back.

```mermaid
flowchart TD
    A["Cutover in progress"] --> B{"Validation passed within the agreed time?"}
    B -->|"Yes"| C["Continue to hypercare"]
    B -->|"No"| D{"Is the issue fixable within the window?"}
    D -->|"Yes"| E["Fix and re-validate"] --> B
    D -->|"No"| F["Trigger rollback decision"]
    F --> G["Stop writes on target"]
    G --> H{"Data changed on target after cutover?"}
    H -->|"Yes"| I["Reverse-sync or reconcile data to source"]
    H -->|"No"| J["Re-enable source"]
    I --> J
    J --> K["Switch traffic or DNS back to source"]
    K --> L["Validate source and notify stakeholders"]
    L --> M["Post-incident review and re-plan"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef ok fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
    classDef bad fill:#fecaca,stroke:#dc2626,color:#450a0a,stroke-width:2px
    classDef warn fill:#fed7aa,stroke:#ea580c,color:#431407,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,D,H dec
    class C ok
    class E proc
    class F bad
    class G,I,J,K,L warn
    class M done
```

## 2.17 Go / No-Go Decision

A formal Go/No-Go decision is taken before production cutover. The checklist is in [Section 8](#8-go--no-go-checklist).

**GO:** Proceed when mandatory validations, approvals, data readiness, support availability, and rollback readiness are confirmed.

**NO-GO:** Postpone if critical issues remain, mandatory tests fail, approvals are missing, or the rollback plan is not ready.

```mermaid
flowchart TD
    A["Go/No-Go meeting"] --> B{"Target environment ready?"}
    B -->|"No"| NG["NO-GO: postpone and reschedule"]
    B -->|"Yes"| C{"Data validated and testing and UAT signed off?"}
    C -->|"No"| NG
    C -->|"Yes"| D{"Runbook, rollback plan, and change approval ready?"}
    D -->|"No"| NG
    D -->|"Yes"| E{"Support teams available during cutover?"}
    E -->|"No"| NG
    E -->|"Yes"| G["GO: start production cutover"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef ok fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
    classDef bad fill:#fecaca,stroke:#dc2626,color:#450a0a,stroke-width:2px
    class A entry
    class B,C,D,E dec
    class NG bad
    class G ok
```

## 2.18 Production Cutover

Cutover is the process of switching the live application from source to target.

**Prerequisite:** reduce DNS TTL values well ahead of the cutover window.

```mermaid
flowchart TD
    A["Application freeze"] --> B["Quiesce source: stop writes or set read-only"]
    B --> C["Final data synchronization"]
    C --> D["Data validation"]
    D --> E["Target application startup"]
    E --> F["Traffic and DNS switch"]
    F --> G["Technical validation"]
    G --> H["Business validation"]
    H --> I{"All validations passed?"}
    I -->|"Yes"| J["Declare cutover complete and start hypercare"]
    I -->|"No"| K["Invoke rollback plan"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef ok fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
    classDef bad fill:#fecaca,stroke:#dc2626,color:#450a0a,stroke-width:2px
    class A entry
    class B,C,D,E,F,G,H proc
    class I dec
    class J ok
    class K bad
```

The sequence may vary depending on the application architecture and migration method.

## 2.19 Post-Migration Validation & Hypercare

Validate the application, database, network connectivity, and business functionality. Monitor performance, infrastructure health, logs, and alerts during the agreed hypercare period (defined per project, commonly 1 to 4 weeks). Resolve migration-related issues before operational handover.

## 2.20 Post-Migration Optimization

After hypercare, right-size resources, optimize cost, tune performance, and automate (Infrastructure as Code, patching, monitoring). Re-validate backup and DR in the new environment.

## 2.21 Migration Closure & Source Decommissioning

Complete operational handover, documentation, and final technical and business sign-offs.

Retain the source for the agreed rollback and retention period. Decommission only after the target is stable and approvals are obtained. Perform **secure data deletion** on the source and keep evidence of deletion for compliance.

```mermaid
flowchart LR
    A["Hypercare complete"] --> B["Operational handover"]
    B --> C["Final sign-offs"]
    C --> D{"Rollback and retention period over?"}
    D -->|"No"| E["Retain source in standby"] --> D
    D -->|"Yes"| F["Approval to decommission"]
    F --> G["Secure data deletion and evidence"]
    G --> H["Release source resources and close project"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,C,G proc
    class D dec
    class E,F,H done
```

---

# 3. Scenario 1: Same Cloud, Same Tenancy, Inter-Region Migration

## Scenario Overview

Moving workloads from one OCI Region to another within the same OCI Tenancy.

**Example:** OCI Region A to OCI Region B.

> Apply all common steps in Section 2. The points below are scenario-specific additions or changes.

```mermaid
flowchart TD
    A["3.1 Subscribe to target region and validate services, shapes, quotas"] --> B["3.2 Prepare target network and resources: VCN, subnets, compute, storage, DB, keys"]
    B --> C["3.3 Configure DRG, Remote Peering Connection, routes, security rules"]
    C --> D["3.4 Copy data and supporting items: volumes, images, LB config, certificates"]
    D --> E["Test application in target region"]
    E --> F{"Validation passed?"}
    F -->|"No"| D
    F -->|"Yes"| G["3.5 Cutover: DNS and IP changes, traffic switch"]
    G --> H["Hypercare, then decommission source region resources"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#ccfbf1,stroke:#14b8a6,color:#042f2e,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,C,D,E,G proc
    class F dec
    class H done
```

### 3.1 Region Subscription & Validation

- Confirm the tenancy is **subscribed to the target region** (a separate, explicit step in OCI).
- Confirm the target region supports the required services and compute shapes.
- Validate quotas and limits, CIDR ranges, and the target network design.
- Note pricing differences between regions.

### 3.2 Target Network & Resource Preparation

Prepare the foundation first, because connectivity in 3.3 depends on it:

- VCNs, subnets, route tables, and security rules
- Compute, storage, databases, and load balancers
- **Vault and encryption keys** (keys are regional, so create new keys or a replicated vault in the target region)
- Decide whether the target region becomes the **new primary** or a **DR standby**

### 3.3 Inter-Region Connectivity

If communication between regions is required, configure the DRG, DRG attachments, Remote Peering Connection (RPC), routing, and security rules. Validate connectivity before transferring data.

### 3.4 Data & Application Migration

Transfer the application and data using the approved method. Do not forget supporting items that are easy to miss:

- Custom images
- Load balancer configuration and backend sets
- Certificates
- Object Storage data and database backups

Validate data consistency and application dependencies before cutover.

### 3.5 Cutover & Post-Migration

Switch production traffic after successful validation. Plan for **IP address and DNS changes**. Monitor the workload and retain the source until the rollback period and final sign-off are complete.

### 3.6 Example Tools & Methods

| Workload | Example methods |
|---|---|
| Compute | Custom image export/import, cross-region copy of boot volumes |
| Block storage | Cross-region volume or backup copy |
| Object Storage | Cross-region replication or copy |
| Database | Cross-region backup, Data Guard, Data Pump |
| DR automation | OCI Full Stack Disaster Recovery |

---

# 4. Scenario 2: Same Cloud, Inter-Tenancy Migration

## Scenario Overview

Moving workloads between two different OCI Tenancies.

**Example:** OCI Tenancy A to OCI Tenancy B.

Unlike inter-region migration, this scenario needs extra planning for resource ownership, identity, access policies, and cross-tenancy permissions. OCI has no native "move resource to another tenancy" feature, so resources are recreated or copied.

> Apply all common steps in Section 2. The points below are scenario-specific additions or changes.

```mermaid
flowchart TD
    A["4.1 Validate ownership, service limits, and legal or business approval"] --> B["4.2 Prepare target tenancy: compartments, base network, tagging, billing"]
    B --> C["4.3 Recreate or federate identity: users, groups, dynamic groups, identity domains"]
    C --> D["4.4 Configure cross-tenancy IAM policies"]
    D --> E{"Private connectivity required?"}
    E -->|"Yes"| F["Set up cross-tenancy DRG or RPC and routing"]
    E -->|"No"| G["Use image sharing or Object Storage transfer"]
    F --> H["4.5 Migrate data and deploy applications"]
    G --> H
    H --> I["4.6 Re-encrypt with target keys and update OCID references"]
    I --> J["Test and validate"]
    J --> K{"Passed?"}
    K -->|"No"| H
    K -->|"Yes"| L["4.7 Cutover"]
    L --> M["Remove temporary cross-tenancy access, decommission source after approval"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#ede9fe,stroke:#8b5cf6,color:#2e1065,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,C,D,F,G,H,I,J,L proc
    class E,K dec
    class M done
```

### 4.1 Tenancy, Ownership & Approval Validation

- Confirm ownership of source and target tenancies, compartments, resources, encryption keys, and administrative access.
- Validate target service limits.
- Obtain the required approvals, including **contractual or legal sign-off** if the tenancies belong to different legal entities or business units.

### 4.2 Target Environment Preparation

Prepare the target tenancy foundation: compartment structure, base networking, storage, database, security, and monitoring. Set up the **tagging standard and billing structure**.

### 4.3 Identity Recreation

Users, groups, dynamic groups, and identity domains **do not carry over**. Rebuild them in the target tenancy or federate with the existing identity provider. Review identity domain settings and federation.

### 4.4 IAM Policies & Cross-Tenancy Connectivity

Configure the cross-tenancy IAM policies (for example, Endorse and Admit policies) needed for the transfer. If private connectivity is required, establish the supported connectivity and routing between the tenancies. Keep this access temporary.

### 4.5 Data & Application Migration

Choose the **transfer mechanism**: custom image sharing or export/import via Object Storage, pre-authenticated requests, Data Pump, or infrastructure recreation with Terraform or Resource Manager. Transfer the data and deploy the application in the target tenancy.

### 4.6 Re-encryption & OCID Updates

- Encryption keys do not simply move between tenancies, so plan **re-encryption** with keys owned by the target tenancy.
- **OCIDs change**, so update everything that references them: Terraform, scripts, policies, monitoring, and integrations.

Validate resource access, database connectivity, encryption, and application dependencies.

### 4.7 Cutover & Post-Migration

Switch production traffic after testing and final data validation. Remove temporary cross-tenancy access when no longer needed and decommission source resources only after approval.

### 4.8 Example Tools & Methods

| Workload | Example methods |
|---|---|
| Compute | Custom image sharing or export/import via Object Storage |
| Object Storage | Pre-authenticated requests, copy tools, cross-tenancy policies |
| Database | Data Pump, backup and restore, GoldenGate |
| Infrastructure | Terraform or Resource Manager to recreate resources |

---

# 5. Scenario 3: Inter-Cloud Migration (OCI to Azure)

## Scenario Overview

Moving workloads from one cloud provider to another.

**Example:** Oracle Cloud Infrastructure (OCI) to Microsoft Azure.

Providers differ in service architecture, identity systems, networking models, and tools, so service mapping and compatibility assessment are critical.

> Apply all common steps in Section 2. The points below are scenario-specific additions or changes.

```mermaid
flowchart TD
    A["5.1 Map OCI services to Azure services"] --> B["5.2 Network design check: CIDR overlap, supported region pair"]
    B --> C{"5.3 Oracle Database in scope?"}
    C -->|"Yes"| D{"Choose DB approach"}
    D --> D1["Oracle Database at Azure"]
    D --> D2["Oracle DB on Azure VMs, BYOL"]
    D --> D3["Replatform to Azure managed DB"]
    C -->|"No"| E["Continue"]
    D1 --> F["5.4 Cost and licensing review: egress, BYOL"]
    D2 --> F
    D3 --> F
    E --> F
    F --> G["5.5 Prepare Azure landing zone"]
    G --> H["5.6 Identity mapping: OCI IAM to Microsoft Entra ID"]
    H --> I["5.7 Establish Interconnect, ExpressRoute, or VPN"]
    I --> J["5.8 Convert images, copy initial data, sync changes"]
    J --> K["5.9 Operations tooling readiness: monitoring, backup, patching"]
    K --> L["5.10 Test: technical, QA, business"]
    L --> M{"Passed?"}
    M -->|"No"| J
    M -->|"Yes"| N["Go/No-Go and cutover to Azure"]
    N --> O["Keep OCI for the rollback period, then decommission"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#ffedd5,stroke:#f97316,color:#431407,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,D1,D2,D3,E,F,G,H,I,J,K,L,N proc
    class C,D,M dec
    class O done
```

### 5.1 Cloud Service Mapping

Map OCI services to suitable Azure services. Validate features, operating systems, database compatibility, licensing, security, and performance. Equivalent services may not have identical capabilities.

### 5.2 Network Design Check

- Plan **non-overlapping CIDR ranges** between OCI and Azure.
- Confirm your OCI and Azure regions form a **supported Oracle Interconnect for Azure region pair**. If they do not, the design changes to VPN or a third-party network provider.

### 5.3 Database Strategy Decision

Decide the database approach early, because it drives licensing, cost, and the migration method:

- **Oracle Database at Azure** (Oracle-managed database running in Azure data centers)
- **Oracle Database on Azure VMs** (BYOL, self-managed)
- **Replatform** to an Azure managed database (requires application and compatibility testing)

### 5.4 Cost & Licensing Review

Before migration starts, estimate **egress (data transfer) charges** from OCI and review **Oracle licensing** (BYOL and licensing mobility rules). These are common sources of surprise cost.

### 5.5 Azure Target Environment

Prepare the Azure landing zone: subscription, resource groups, virtual networks, subnets, security, backup, and monitoring according to the approved design.

### 5.6 Identity Mapping

Map OCI IAM users, groups, and policies to **Microsoft Entra ID** and Azure RBAC. Plan federation or recreation, and service principals for automation.

### 5.7 OCI-to-Azure Connectivity

Establish approved cloud-to-cloud connectivity using a supported private interconnection, a network provider, or VPN. Validate routing, IP ranges, security rules, DNS, and application connectivity.

### 5.8 Application & Data Migration

- **Convert images**: OCI VM images usually need conversion to Azure-compatible disk formats (VHD), along with driver and agent changes.
- Migrate the application and database with the selected tools.
- Transfer the initial data, then synchronize later changes.
- Validate application compatibility in Azure.

### 5.9 Operations Tooling Readiness

Monitoring, backup, patching, and alerting tools usually change (for example, Azure Monitor and Azure Backup). Configure them and make sure the support team is trained before cutover.

### 5.10 Testing, Cutover & Post-Migration

Complete technical testing, QA, and business validation before switching traffic to Azure. Keep OCI available for the rollback period and reconcile data carefully if a return to OCI is needed.

### 5.11 Example Tools & Methods

| Workload | Example methods |
|---|---|
| VMs | Azure Migrate, image export and conversion, rsync for file data |
| Oracle Database | Data Pump, GoldenGate, RMAN, Oracle Database at Azure |
| Connectivity | Oracle Interconnect for Azure, site-to-site VPN |
| Identity | Federation between OCI IAM and Microsoft Entra ID |

---

# 6. Scenario 4: On-Premises to Cloud Migration

## Scenario Overview

Moving applications, databases, and infrastructure from a physical or virtual data center to a cloud platform.

**Example:** On-Premises Data Center to OCI.

This scenario requires assessment of existing hardware, enterprise network dependencies, and on-premises services.

> Apply all common steps in Section 2. The points below are scenario-specific additions or changes.

```mermaid
flowchart TD
    A["6.1 Assess servers, utilization, OS, apps, databases, enterprise services"] --> B["6.2 Check OS and hypervisor compatibility and licensing portability"]
    B --> C{"Compatible as-is?"}
    C -->|"Yes"| D["Rehost candidate"]
    C -->|"No"| E["Replatform or upgrade first"]
    D --> F["6.3 Build landing zone: network, IAM, security baseline"]
    E --> F
    F --> G{"6.4 Data volume versus available bandwidth"}
    G -->|"Fits the window"| H["6.5 Establish FastConnect or Site-to-Site VPN"]
    G -->|"Too large"| I["Use offline transfer, then incremental sync"]
    H --> J["6.6 Plan hybrid coexistence: latency, AD, DNS, NTP, file shares"]
    I --> J
    J --> K["6.7 Install replication tooling and agents with change approval"]
    K --> L["6.8 Replicate data and applications"]
    L --> M["6.9 Test: functionality, security, performance, UAT"]
    M --> N{"Passed?"}
    N -->|"No"| L
    N -->|"Yes"| O["Go/No-Go and cutover"]
    O --> P["Keep on-premises until rollback period ends, then decommission"]
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#ffffff,stroke-width:2px
    classDef proc fill:#fce7f3,stroke:#ec4899,color:#500724,stroke-width:2px
    classDef dec fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef done fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    class A entry
    class B,D,E,F,H,I,J,K,L,M,O proc
    class C,G,N dec
    class P done
```

### 6.1 On-Premises Assessment

Assess servers, CPU and memory utilization, storage, network capacity, operating systems, applications, databases, and dependencies. Identify enterprise services such as Active Directory, DNS, NTP, firewalls, proxies, certificates, and shared file systems.

### 6.2 Compatibility & Licensing Check

- Identify **unsupported legacy operating systems** and hypervisor differences (for example, VMware to cloud).
- Check **licensing portability** for operating systems, databases, and applications.
- These findings can force a **Replatform or upgrade** instead of a simple Rehost.

### 6.3 Target Cloud Environment (Landing Zone)

Build a landing zone instead of preparing the target ad hoc: compartment structure, network, identity, security baseline, storage, databases, backup, and monitoring, based on the approved design. Decide domain controller placement and time synchronization (NTP).

### 6.4 Bandwidth vs. Data Volume Calculation

Compare the total data volume (and daily change rate) with available bandwidth and the migration window. This decides whether to use **network transfer** or an **offline transfer appliance** followed by incremental sync, and it determines the connectivity plan in 6.5.

### 6.5 On-Premises-to-Cloud Connectivity

Establish connectivity using a suitable solution such as FastConnect or Site-to-Site VPN. Validate routing, firewall rules, DNS, application connectivity, and data transfer performance.

### 6.6 Hybrid Coexistence Planning

During migration, on-premises and cloud systems run side by side. Plan for:

- Latency between application tiers that end up in different locations
- Shared services (AD, DNS, NTP) reachable from both sides
- Shared file systems and integrations that still point on-premises

### 6.7 Replication Tooling & Agents

On-premises servers often need agents, credentials, or network access for replication tools. Raise the **change requests and security approvals** early, since these often take longest.

### 6.8 Application & Data Migration

Transfer application components and data. Use replication or incremental synchronization to minimize downtime and maintain consistency.

### 6.9 Testing, Cutover & Post-Migration

Validate application functionality, data, connectivity, security, and performance. Switch production traffic after approval and keep the on-premises environment until the rollback period and final acceptance are complete.

### 6.10 Example Tools & Methods

| Workload | Example methods |
|---|---|
| VMs | OCI Cloud Migrations service, image import, VMware solutions for VMware estates |
| Oracle Database | Zero Downtime Migration (ZDM), Data Pump, RMAN, Data Guard |
| Connectivity | FastConnect, Site-to-Site VPN |
| Large datasets | Offline data transfer, then incremental sync |

---

# 7. Scenario Comparison

| Aspect | Inter-Region | Inter-Tenancy | OCI to Azure | On-Prem to OCI |
|---|---|---|---|---|
| Connectivity | RPC / DRG | Cross-tenancy DRG / policies | Interconnect / VPN | FastConnect / VPN |
| Key extra planning | Service availability, latency, IP/DNS change | IAM, key ownership, OCID changes | Service mapping, licensing, identity | Legacy OS, bandwidth, AD/DNS |
| Biggest risk | Capacity and service gaps | Access and encryption issues | Compatibility and egress cost | Unknown dependencies |
| Typical 6R | Rehost | Rehost | Replatform / Refactor | Rehost / Replatform |
| Rollback complexity | Low to medium | Medium | High | Medium |

---

# 8. Go / No-Go Checklist

Before production cutover, confirm:

- [ ] Target environment is ready.
- [ ] Data migration and validation are complete.
- [ ] Application and database testing are successful (including UAT).
- [ ] Network connectivity and security are validated.
- [ ] Backup, DR, and monitoring are ready.
- [ ] Required technical and business sign-offs are obtained.
- [ ] Change approval is available.
- [ ] Runbook and rollback plan are approved.
- [ ] DNS TTL has been reduced.
- [ ] Support teams are available during cutover.
- [ ] Stakeholder communication has been sent.

The decision rules (GO / NO-GO) are defined in [Section 2.17](#217-go--no-go-decision).

---

# 9. Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Missed dependencies | Application failure after cutover | Thorough dependency mapping, pilot wave |
| Extended downtime | Business disruption | Incremental sync, rehearsed runbook, tested rollback |
| Data loss or corruption | Data integrity issues | Checksums, reconciliation, validated backups |
| Performance regression | Poor user experience | Load testing, right-sizing, hypercare monitoring |
| Cost overrun (including egress) | Budget impact | Detailed cost estimate, ongoing cost monitoring |
| Compliance or residency violation | Legal and audit exposure | Early security and compliance assessment |
| Licensing issues | Unexpected cost or non-compliance | Licensing review during assessment |
| Key team unavailable at cutover | Delayed response | Named on-call roster in the runbook |

---

# 10. Roles & Responsibilities (RACI)

R = Responsible, A = Accountable, C = Consulted, I = Informed

| Activity | Project Manager | Cloud Architect | DBA | Network Team | Security Team | App Owner | Business Owner |
|---|---|---|---|---|---|---|---|
| Discovery & dependency mapping | A | R | C | C | C | R | I |
| 6R strategy & cost approval | R | R | C | C | C | C | A |
| HLD / LLD | C | A/R | C | R | C | C | I |
| Target environment build | C | A | R | R | R | I | I |
| Data & application migration | A | C | R | C | C | R | I |
| Testing & UAT | A | C | R | C | R | R | R |
| Go / No-Go | R | C | C | C | C | C | A |
| Cutover | A | R | R | R | C | R | I |
| Hypercare & closure | A | R | R | R | C | R | C |

---

# 11. Migration Lifecycle Summary

**Discovery & Assessment → Dependency Mapping → 6R Strategy → Security & Compliance → Cost & RTO/RPO → Waves & Pilot → HLD/LLD → Tooling → Target Environment → Connectivity → Data & Application Migration → Testing & UAT → Production Readiness → Runbook & Rollback → Go/No-Go → Cutover → Hypercare → Optimization → Closure & Decommissioning**

---

# 12. Glossary

| Term | Meaning |
|---|---|
| 6R | Rehost, Replatform, Refactor, Repurchase, Retain, Retire |
| BYOL | Bring Your Own License |
| DNS TTL | Time-to-live: how long DNS records are cached |
| DRG | Dynamic Routing Gateway (OCI) |
| FastConnect | OCI dedicated private connectivity service |
| HLD / LLD | High-Level Design / Low-Level Design |
| OCID | Oracle Cloud Identifier, the unique ID of an OCI resource |
| RPC | Remote Peering Connection (OCI inter-region peering) |
| RPO / RTO | Recovery Point Objective / Recovery Time Objective |
| UAT | User Acceptance Testing |
| ZDM | Zero Downtime Migration (Oracle) |
