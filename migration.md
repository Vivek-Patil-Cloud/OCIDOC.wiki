# ☁️ Cloud Migration Made Simple

**A beginner-friendly guide. No prior knowledge needed.**

If you have ever moved house, you already understand 80% of migration. This guide uses that idea throughout.

---

## 📌 How to Use This Guide

| If you have... | Read... |
|---|---|
| 10 minutes | Part 1, Part 2, and the Cheat Sheet (Part 9) |
| 30 minutes | Parts 1 to 4 |
| Time to do a real migration | The whole guide, then use Part 5 for your scenario |

**Symbols used in this guide**

| Symbol | Meaning |
|---|---|
| 🏠 | Moving-house analogy |
| 💡 | In simple words |
| ✅ | What you actually do |
| ⚠️ | Watch out (common mistake) |
| 🛒 | Running example (the company "ShopEasy") |
| 🧠 | Remember this |

## 📚 Table of Contents

1. [Part 1: What Is Migration?](#part-1-what-is-migration)
2. [Part 2: The Four Types of Migration](#part-2-the-four-types-of-migration)
3. [Part 3: Remember It: The 6 Phases](#part-3-remember-it-the-6-phases)
4. [Part 4: The Steps Explained (Common to All Migrations)](#part-4-the-steps-explained-common-to-all-migrations)
5. [Part 5: The Four Scenarios in Detail](#part-5-the-four-scenarios-in-detail)
6. [Part 6: Pre-Flight Checklist (Go / No-Go)](#part-6-pre-flight-checklist-go--no-go)
7. [Part 7: What Can Go Wrong?](#part-7-what-can-go-wrong)
8. [Part 8: Who Does What?](#part-8-who-does-what)
9. [Part 9: Cheat Sheet (60-Second Summary)](#part-9-cheat-sheet-60-second-summary)
10. [Part 10: Common Questions](#part-10-common-questions)
11. [Part 11: Test Yourself](#part-11-test-yourself)
12. [Glossary](#glossary)

---

# Part 1: What Is Migration?

## 1.1 The One-Sentence Answer

> **Migration means moving an IT system (its applications, data, and servers) from one place to another, safely, with as little disruption as possible.**

Think of it as moving house **without your family ever being left without a bed, and without the neighbours noticing the lights went out.**

## 1.2 Migration in One Picture

```mermaid
flowchart LR
    A["🏚️ OLD HOME<br/>Source environment"] --> B["📦 PACK<br/>Copy data and apps"] --> C["🚚 MOVE<br/>Transfer over a connection"] --> D["🏠 NEW HOME<br/>Target environment"] --> E["✅ SETTLE IN<br/>Test, switch, support"]
    classDef old fill:#e5e7eb,stroke:#6b7280,color:#111827,stroke-width:2px
    classDef pack fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef move fill:#ffedd5,stroke:#f97316,color:#431407,stroke-width:2px
    classDef new fill:#dbeafe,stroke:#3b82f6,color:#0f172a,stroke-width:2px
    classDef settle fill:#bbf7d0,stroke:#16a34a,color:#052e16,stroke-width:2px
    class A old
    class B pack
    class C move
    class D new
    class E settle
```

## 1.3 The Moving-House Dictionary

Keep this table in mind. **Every migration term in this guide maps to something in it.**

| 🏠 Moving house | 💻 IT migration | Technical name |
|---|---|---|
| Your old home | Where your systems run today | **Source** environment |
| Your new home | Where your systems will run | **Target** environment |
| Furniture and belongings | Applications and data | Workloads |
| Packing boxes | Copies of your data | Backups, images, replicas |
| The moving truck | The tool that carries your data | Migration tool |
| The road between homes | The network link between old and new | Connectivity (VPN, FastConnect) |
| Architect's sketch | Overall plan of the new setup | **HLD** (High-Level Design) |
| Detailed blueprint | Exact settings and sizes | **LLD** (Low-Level Design) |
| Checking taps and lights before moving in | Making sure everything works | Testing |
| Moving-day schedule | Step-by-step plan for the big day | **Runbook** |
| "Are we really ready?" meeting | Final decision to proceed or wait | **Go / No-Go** |
| Telling the post office your new address | Pointing users to the new system | **DNS / traffic switch** |
| Keeping the old keys for a few weeks | Keeping the old system as a backup plan | **Rollback** period |
| Settling in, fixing small problems | Extra support after the move | **Hypercare** |
| Handing back the old home | Shutting down the old system | **Decommissioning** |

## 1.4 Why Do Companies Migrate?

- **Grow easily:** add more capacity in minutes, not months.
- **Stay online:** better protection against failures.
- **Go faster:** modern hardware and services.
- **Stay safe:** stronger security and compliance.
- **Save money:** stop paying for old hardware and its upkeep.
- **Replace old gear:** hardware or software reaching end of life.

## 1.5 Meet Our Running Example: ShopEasy 🛒

Throughout the guide we follow **ShopEasy**, a small online store. It has:

- A **website** (the application)
- An **orders database** (the data)
- **Product photos** (storage)
- A link to a **payment provider** (an external system)

ShopEasy needs to move. We will see how each step applies to it.

---

# Part 2: The Four Types of Migration

Migrations differ by **where you are moving from and to.** This guide covers four types.

| # | Type | 🏠 Simple picture | Example | The hard part |
|---|---|---|---|---|
| 1 | **Inter-Region** | Your company opens an office in **another city** and moves a team there. Same company, same ID badges. | OCI Region A → Region B | Not every city has every shop (services may differ) |
| 2 | **Inter-Tenancy** | You move between **two separate companies' buildings**. Different landlords, new ID badges. | OCI Tenancy A → Tenancy B | Access rights, ownership, new IDs |
| 3 | **Cloud to Cloud** | You move to **another country**. Different language, currency, and rules. | OCI → Microsoft Azure | Different tools, costs, licensing |
| 4 | **On-Premises to Cloud** | You **sell the house you own** and rent a modern serviced apartment. | Own data center → OCI | Old furniture may not fit; lots to carry |

> 💡 **A few words explained**
> - **Cloud:** computing power, storage, and services you rent over the internet instead of owning.
> - **Region:** a geographic location with cloud data centers (like a city).
> - **Tenancy:** your company's private account area inside a cloud (like your company's building).
> - **On-premises:** hardware you own in your own data center.

**Which one is yours?** Follow the arrows:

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

# Part 3: Remember It: The 6 Phases

Every migration, big or small, follows six phases. Remember this sentence:

> ## 🧠 "**P**lease **D**on't **B**reak **M**y **S**tuff, **C**arefully"

| Letter | Word | Phase | 🏠 In moving terms |
|---|---|---|---|
| **P** | Please | **PLAN** | Decide what to take and how |
| **D** | Don't | **DESIGN** | Draw the floor plan of the new home |
| **B** | Break | **BUILD** | Get the new home ready |
| **M** | My | **MOVE** | Pack and carry everything |
| **S** | Stuff | **SWITCH** | Hand over keys, change your address |
| **C** | Carefully | **CARE** | Settle in, fix issues, return old keys |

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

Here is how the 21 steps in Part 4 fit into the phases:

| Phase | Steps |
|---|---|
| 📋 PLAN | 1 Discovery · 2 Dependencies · 3 Strategy (6R) · 4 Security · 5 Cost · 6 RTO/RPO · 7 Waves and Pilot |
| 📐 DESIGN | 8 HLD · 9 LLD · 10 Tools |
| 🔨 BUILD | 11 Prepare Target · 12 Connectivity |
| 🚚 MOVE | 13 Move Data and Apps · 14 Testing |
| 🔀 SWITCH | 15 Readiness · 16 Runbook and Rollback · 17 Go/No-Go · 18 Cutover |
| 🛟 CARE | 19 Hypercare · 20 Optimization · 21 Closure |

---

# Part 4: The Steps Explained (Common to All Migrations)

These steps apply to **all four scenarios**. Part 5 only adds what is *special* about each scenario.

---

## 📋 PHASE 1: PLAN

### Step 1: Discovery & Assessment

🏠 **Analogy:** Before moving, you walk through every room and list what you own, what is broken, and what you never use.

💡 **In simple words:** Make a full inventory of what you have today.

✅ **What you do:**
- List servers, applications, databases, and storage
- Note operating systems and network setup
- Check how much computing power each one really uses
- Record licences and business needs

🛒 **ShopEasy:** The team finds the website server, the orders database, and a forgotten server that runs a nightly report nobody remembered.

⚠️ **Watch out:** Never trust old documents. Verify with tools. Forgotten systems are the most common surprise.

---

### Step 2: Application Dependency Mapping

🏠 **Analogy:** You cannot move the TV without its cable box and wall mount. Things that work together must travel together.

💡 **In simple words:** Find out **who talks to whom.**

✅ **What you do:**
- Draw connections: application → database, application → payment provider, and so on
- Note which network connections and ports each connection needs
- Decide which items must move together

🛒 **ShopEasy:** The website talks to the orders database, the photo storage, and the payment provider. All three connections must work in the new home.

⚠️ **Watch out:** A missed connection means the application breaks after the move.

---

### Step 3: Choose the Strategy (the "6 Rs")

🏠 **Analogy (the sofa test):** For each item, ask what you will do with your old sofa.

| Strategy | 🛋️ Sofa version | 💻 Meaning | Use when |
|---|---|---|---|
| **Rehost** | Same sofa, new house | Move as-is with minimal change ("lift and shift") | You want speed and low risk |
| **Replatform** | Same sofa, new cover | Move with small improvements (for example, a managed database) | A few easy upgrades give big benefits |
| **Refactor** | Rebuild the sofa | Redesign the application | The old design blocks growth |
| **Repurchase** | Buy a new sofa | Replace with another product or a SaaS service | A ready-made product does the job |
| **Retain** | Leave it in the old house | Keep where it is for now | It cannot move yet (rules, dependencies) |
| **Retire** | Throw it away | Switch it off for good | Nobody uses it any more |

> Some frameworks add a 7th R, **Relocate** (moving a VMware-style platform as a whole).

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

🧠 **Remember:** "Same, Slightly better, Rebuild, Replace, Remain, Remove."

---

### Step 4: Security & Compliance Check

🏠 **Analogy:** Before moving, you check the new building's locks and rules. Can you keep a pet? Is parking allowed?

💡 **In simple words:** Know the security and legal rules **before** you design anything.

✅ **What you do:**
- **Classify data:** which data is sensitive (customer details, payments)?
- **Check data residency:** some laws say data must stay inside a certain country. This can decide whether a move is even allowed.
- **Plan encryption:** scrambling data so only authorised people can read it. Plan it for stored data and for data in transit. Decide how the encryption keys are managed (for example, OCI Vault or Azure Key Vault).
- **Plan access:** who may see and change what ("least privilege" means giving people only what they need)
- **Plan audit logs:** records of who did what
- **List the rules that apply** (for example, ISO 27001, PCI DSS, GDPR)

---

### Step 5: Cost Estimate & Budget Approval

🏠 **Analogy:** A moving budget: the truck, helpers, new rent, deposit.

💡 **In simple words:** Know what the move and the new home will cost, and get approval **before** you start.

✅ **What you do:** Estimate the cost of:
- Computing, storage, databases, and networking
- Licences, backup, monitoring, and support
- **Data transfer (egress) fees:** a charge for taking data **out** of a cloud, like a toll gate

⚠️ **Watch out:** Egress fees and licences are the most common budget surprises, especially when moving from one cloud to another.

---

### Step 6: Define RTO & RPO

🏠 **Analogy:**
- **RTO:** "How long can we manage without a working kitchen?"
- **RPO:** "How much of today's mail can we afford to lose?"

| Term | Full name | Meaning | Example |
|---|---|---|---|
| **RTO** | Recovery Time Objective | The longest acceptable **time to get back up** | "The shop may be down for at most 2 hours" |
| **RPO** | Recovery Point Objective | The most **data** you can afford to lose, measured in time | "We may lose at most 15 minutes of orders" |

💡 Set them for **two moments**: during the migration cutover, and for the new environment's everyday disaster recovery.

🧠 **Remember:** **T**ime for RT**O**... **P**oint for R**P**O. RTO is about **Time down**; RPO is about **Past data lost**.

---

### Step 7: Plan Waves & Run a Pilot

🏠 **Analogy:** Move room by room, not everything in one day. First move the garden shed, just to test how the truck and helpers work.

💡 **In simple words:**
- **Waves:** groups of systems moved together.
- **Pilot:** a small, low-risk first move to test your method.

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

✅ **What you do:** Group systems using the dependency map and importance. Choose maintenance windows (times with the least business impact). Agree on how you will communicate with everyone.

---

## 📐 PHASE 2: DESIGN

### Step 8: High-Level Design (HLD)

🏠 **Analogy:** The architect's sketch: how many floors, where the kitchen goes.

💡 **In simple words:** The big picture of the new environment.

✅ **It covers:** main components, network layout, application layout, security, connectivity, availability, and disaster recovery. Stakeholders must review and approve it.

### Step 9: Low-Level Design (LLD)

🏠 **Analogy:** The detailed blueprint: exact room sizes, wiring, and socket positions.

💡 **In simple words:** The exact settings the technical team will build from.

✅ **It covers:** network ranges, subnets, routes, security rules, sizes of servers, storage setup, access permissions, monitoring, backups, and naming rules.

| | HLD | LLD |
|---|---|---|
| Question answered | **What** are we building? | **How exactly** do we build it? |
| Detail | Overview | Fine detail |
| Audience | Managers and architects | Engineers |
| 🏠 | Sketch | Blueprint |

### Step 10: Choose the Migration Tools

🏠 **Analogy:** Choosing between a small van, a big lorry, or a professional moving company.

💡 **In simple words:** Pick the right tool for each type of item (servers, databases, files). Check it supports your versions, data size, and downtime limit. Examples are listed in each scenario in Part 5.

---

## 🔨 PHASE 3: BUILD

### Step 11: Prepare the Target Environment

🏠 **Analogy:** Set up the new home **before** moving day: electricity on, water running, internet working, rooms ready.

💡 **In simple words:** Build the empty new environment first. Some teams call this the **landing zone**: a prepared, secure place for your systems to land.

✅ **What you do:** Set up networking, servers, storage, databases, access control (IAM), security rules, backup, **disaster recovery**, monitoring, and logging.

⚠️ **Watch out:** The target must be ready **before** data starts moving.

### Step 12: Connect Old and New

🏠 **Analogy:** The road between the old and new home must be open, and wide enough for the truck.

💡 **In simple words:** Build a safe connection between source and target so data can travel.

| Option | 🏠 Picture | Meaning |
|---|---|---|
| **VPN** | A secure tunnel on the public road | Encrypted connection over the internet |
| **Private link** (FastConnect, ExpressRoute, Interconnect) | A private highway just for you | Dedicated, faster, more predictable connection |
| **DRG / RPC** (OCI) | A private road between two OCI regions | Cloud-internal links |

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

⚠️ **Watch out:** The two sides must not use overlapping IP address ranges (like two streets with the same house numbers).

---

## 🚚 PHASE 4: MOVE

### Step 13: Move the Data & Applications

🏠 **Analogy:** Packing and carrying. While you are still living in the old home, you keep buying groceries. Those new items must also be carried over later.

💡 **In simple words:** Copy everything once, then keep copying the **changes** until moving day.

✅ **Methods:** backup and restore, replication (continuous copying), data transfer, redeploying the application, or migration tools.

**Incremental synchronization** means: first a full copy, then repeated small copies of whatever changed, so the final catch-up is quick.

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

### Step 14: Testing & Validation

🏠 **Analogy:** Test every tap, light, and lock **before** the first night.

| Test | 💡 In simple words |
|---|---|
| Infrastructure and network | Does everything run and connect? |
| Application | Do features work? |
| Database and data consistency | Is all the data there and correct? |
| Security | Are the doors locked? |
| Performance and load | Is it fast, even on a busy day? |
| Disaster recovery (failover) | Can it survive a failure? |
| **UAT** (User Acceptance Testing) | Do real business users confirm it works for them? |

✅ QA and business users must give **sign-off** (formal approval) before the real switch.

🛒 **ShopEasy:** Testers place test orders, pay with a test card, and check that stock numbers update.

---

## 🔀 PHASE 5: SWITCH

### Step 15: Production Readiness

🏠 **Analogy:** The last walk-through the day before moving.

💡 Confirm that the application, database, connectivity, security, backup, monitoring, and support are ready. The runbook, rollback plan, change approval, and business sign-offs must exist.

### Step 16: Runbook & Rollback Plan

🏠 **Analogy:**
- **Runbook:** the moving-day schedule: who does what, when, and how you check each stage.
- **Rollback plan:** Plan B. If the new roof leaks, you go back to the old home.

💡 Decide **in advance** when you would go back, and how.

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

⚠️ **Watch out:** If new data arrived in the new system, you must bring it back to the old one when rolling back. Do not lose it.

### Step 17: The Go / No-Go Decision

🏠 **Analogy:** A pilot's pre-flight check. If any critical light is red, the plane does not take off.

- ✅ **GO:** all required checks and approvals are complete.
- ⛔ **NO-GO:** postpone if a critical issue remains, a mandatory test failed, an approval is missing, or the rollback plan is not ready.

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

The full list is in [Part 6](#part-6-pre-flight-checklist-go--no-go).

### Step 18: Production Cutover (Moving Day)

🏠 **Analogy:** The actual moment: lock the old door, hand over keys, tell the post office your new address.

💡 **In simple words:** Switch live users from the old system to the new one.

> ⏰ **Before moving day:** lower the **DNS TTL**.
> DNS is the internet's phone book (it turns a name like *shopeasy.com* into a server address). TTL is how long computers remember the old address. If you lower it a few days before, the switch takes effect quickly.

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

> **Why "quiesce" the source?** It means calming it down: stopping new writes so no data is created in the old system after the final copy.

---

## 🛟 PHASE 6: CARE

### Step 19: Post-Migration Validation & Hypercare

🏠 **Analogy:** The first weeks in the new home, with a handyman on call.

💡 **Hypercare** is a period (often 1 to 4 weeks, set per project) of extra monitoring and fast support. Watch performance, logs, alerts, and business functions. Fix migration issues before handing over to normal operations.

### Step 20: Post-Migration Optimization

🏠 **Analogy:** Rearrange furniture, cancel unused subscriptions.

💡 After things are stable: resize resources (**right-sizing**), cut costs, tune performance, and automate (Infrastructure as Code means building environments from scripts instead of by hand). Re-check backup and disaster recovery in the new home.

### Step 21: Closure & Decommissioning

🏠 **Analogy:** Return the keys, clean the old home, shred old papers.

✅ **What you do:**
- Hand over operations and finish documentation
- Get final technical and business sign-offs
- **Keep the old system** for the agreed rollback and retention period
- Only after the new system is stable **and** approvals are in: switch off the old one
- **Securely delete data** from the old system and keep proof for compliance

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

# Part 5: The Four Scenarios in Detail

> **How to read this part:** Apply **all 21 common steps** from Part 4. Each scenario below lists only what is **special or different**. Steps are labelled **S1.x**, **S2.x**, **S3.x**, **S4.x**.

---

## 🏙️ Scenario 1: Inter-Region (Same Cloud, Same Tenancy)

🏠 **Picture:** Your company opens an office in another city and moves a team there. Same company, same ID badges, new building.

**Example:** OCI Region A → OCI Region B.

**What is different?**
- The new region must be **switched on** for your account.
- Encryption keys are **regional**.
- Services may not be identical in every region.
- IP addresses and DNS change.

```mermaid
flowchart TD
    A["S1.1 Subscribe to target region and validate services, shapes, quotas"] --> B["S1.2 Prepare target network and resources: VCN, subnets, compute, storage, DB, keys"]
    B --> C["S1.3 Configure DRG, Remote Peering Connection, routes, security rules"]
    C --> D["S1.4 Copy data and supporting items: volumes, images, LB config, certificates"]
    D --> E["Test application in target region"]
    E --> F{"Validation passed?"}
    F -->|"No"| D
    F -->|"Yes"| G["S1.5 Cutover: DNS and IP changes, traffic switch"]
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

### S1.1 Switch On & Check the New Region
- **Subscribe** your tenancy to the target region (in OCI this is a separate, explicit step).
- Confirm the region offers the services and server **shapes** (server types and sizes) you need.
- Check **quotas** (your usage limits) and **CIDR ranges** (IP address ranges that must not overlap).
- Note any price differences between regions.

### S1.2 Build the New Site First
Build the foundation **before** connecting, because connectivity depends on it:
- A **VCN** (your private network) with **subnets** (sections of it), route tables, and security rules
- Servers, storage, databases, load balancers
- **Vault and keys:** keys are regional, so create new ones (or a replicated vault) in the target region
- Decide: will the new region be the **new primary** or a **standby** (backup site)?

### S1.3 Connect the Two Regions
Configure the **DRG** (a virtual gateway/router), its attachments, and a **Remote Peering Connection (RPC)**, a private link between regions. Then set routes and security rules, and test.

### S1.4 Copy Data & Applications
Copy volumes, Object Storage data, and database backups. **Do not forget the easy-to-miss items:**
- Custom images
- Load balancer settings and backend sets
- Certificates

### S1.5 Switch & Settle In
Switch traffic after validation. Plan for **IP and DNS changes**. Keep the old region until the rollback period and sign-off are done.

**Example tools**

| Workload | Methods |
|---|---|
| Servers | Custom image export/import, cross-region copy of boot volumes |
| Block storage (virtual disks) | Cross-region volume or backup copy |
| Object Storage (files) | Cross-region replication or copy |
| Databases | Cross-region backup, Data Guard, Data Pump |
| Disaster recovery automation | OCI Full Stack Disaster Recovery |

⚠️ **Watch out:** Forgetting the encryption keys, or overlapping IP ranges.

🧠 **Remember:** *Same company, new city: switch on the city, build first, connect, copy, switch.*

---

## 🏢 Scenario 2: Inter-Tenancy (Same Cloud, Different Tenancy)

🏠 **Picture:** You move between two separate companies' buildings. Different landlords, new ID badges, new access rules.

**Example:** OCI Tenancy A → OCI Tenancy B.

**What is different?**
- OCI has **no "move to another tenancy" button.** Resources are copied or recreated.
- **Identity, ownership, and permissions** need the most planning.
- **Every resource gets a new ID** (OCID).

```mermaid
flowchart TD
    A["S2.1 Validate ownership, service limits, and legal or business approval"] --> B["S2.2 Prepare target tenancy: compartments, base network, tagging, billing"]
    B --> C["S2.3 Recreate or federate identity: users, groups, dynamic groups, identity domains"]
    C --> D["S2.4 Configure cross-tenancy IAM policies"]
    D --> E{"Private connectivity required?"}
    E -->|"Yes"| F["Set up cross-tenancy DRG or RPC and routing"]
    E -->|"No"| G["Use image sharing or Object Storage transfer"]
    F --> H["S2.5 Migrate data and deploy applications"]
    G --> H
    H --> I["S2.6 Re-encrypt with target keys and update OCID references"]
    I --> J["Test and validate"]
    J --> K{"Passed?"}
    K -->|"No"| H
    K -->|"Yes"| L["S2.7 Cutover"]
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

### S2.1 Check Ownership & Approvals
Confirm who owns the source and target tenancies, compartments (folders for resources), keys, and admin access. Check service limits. Get approvals, including **legal or contractual sign-off** if the tenancies belong to different legal entities.

### S2.2 Prepare the Target Tenancy
Create the compartment structure, base network, storage, database, security, and monitoring. Set up the **tagging standard** (labels for tracking) and **billing structure**.

### S2.3 Recreate (or Connect) Identities
Users, groups, dynamic groups, and identity domains **do not carry over.** Rebuild them in the target tenancy or **federate** (link) to your existing identity provider.

### S2.4 Cross-Tenancy Permissions & Connectivity
Create the IAM policies that allow one tenancy to share with the other (for example, **Endorse** and **Admit** policies). If private connectivity is needed, set up cross-tenancy DRG/RPC and routing. **Keep this access temporary.**

### S2.5 Copy Data & Applications
Choose the transfer method: share a custom image, export/import via Object Storage, use pre-authenticated requests (temporary secure links), Data Pump (database export/import), or rebuild with Terraform or Resource Manager.

### S2.6 Re-encrypt & Update IDs
- Encryption keys do not move between tenancies, so **re-encrypt** with keys owned by the target.
- **OCIDs change.** Update everything that refers to them: Terraform, scripts, policies, monitoring, integrations.

### S2.7 Switch & Clean Up
Switch traffic after final validation. Remove the temporary cross-tenancy access. Decommission the source only after approval.

**Example tools**

| Workload | Methods |
|---|---|
| Servers | Custom image sharing or export/import via Object Storage |
| Files | Pre-authenticated requests, copy tools, cross-tenancy policies |
| Databases | Data Pump, backup and restore, GoldenGate |
| Infrastructure | Terraform or Resource Manager to recreate resources |

⚠️ **Watch out:** Forgetting to update ID references, and leaving temporary access open.

🧠 **Remember:** *New landlord, new badges: check ownership, build, rebuild identities, share access, copy, re-encrypt, switch, close the door.*

---

## 🌍 Scenario 3: Cloud to Cloud (OCI to Azure)

🏠 **Picture:** You move to another country. The language, currency, and rules are all different, so you must translate everything.

**Example:** Oracle Cloud Infrastructure (OCI) → Microsoft Azure.

**What is different?**
- Different services, tools, networks, and identity systems.
- Services with similar names may not behave identically.
- **Cost and licensing** surprises are common.

```mermaid
flowchart TD
    A["S3.1 Map OCI services to Azure services"] --> B["S3.2 Network design check: CIDR overlap, supported region pair"]
    B --> C{"S3.3 Oracle Database in scope?"}
    C -->|"Yes"| D{"Choose DB approach"}
    D --> D1["Oracle Database@Azure"]
    D --> D2["Oracle DB on Azure VMs, BYOL"]
    D --> D3["Replatform to Azure managed DB"]
    C -->|"No"| E["Continue"]
    D1 --> F["S3.4 Cost and licensing review: egress, BYOL"]
    D2 --> F
    D3 --> F
    E --> F
    F --> G["S3.5 Prepare Azure landing zone"]
    G --> H["S3.6 Identity mapping: OCI IAM to Microsoft Entra ID"]
    H --> I["S3.7 Establish Interconnect, ExpressRoute, or VPN"]
    I --> J["S3.8 Convert images, copy initial data, sync changes"]
    J --> K["S3.9 Operations tooling readiness: monitoring, backup, patching"]
    K --> L["S3.10 Test: technical, QA, business"]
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

### S3.1 Map the Services ("Translate")
Match each OCI service to an Azure service. Check features, operating systems, database compatibility, licensing, security, and performance.

### S3.2 Check the Network Design
- Plan **non-overlapping IP ranges** between OCI and Azure.
- Confirm your OCI and Azure regions form a **supported Oracle Interconnect for Azure pair.** If not, the design changes to a VPN or a third-party provider.

### S3.3 Decide the Database Strategy
This is usually the **biggest decision.** It drives licensing, cost, and the migration method.

| Option | 💡 In simple words |
|---|---|
| **Oracle Database@Azure** | Oracle-managed database running inside Azure data centers |
| **Oracle Database on Azure VMs (BYOL)** | You install and run it yourself, using your own licence |
| **Replatform to an Azure managed database** | Switch to a different database product (needs compatibility testing) |

### S3.4 Review Cost & Licensing
Estimate **egress fees** from OCI and review **Oracle licensing** (BYOL = Bring Your Own Licence) **before** you start.

### S3.5 Prepare Azure (Landing Zone)
Set up the subscription, resource groups, virtual networks, subnets, security, backup, and monitoring.

### S3.6 Map Identity
Map OCI users, groups, and policies to **Microsoft Entra ID** and Azure role-based access. Plan federation or recreation, and service accounts for automation.

### S3.7 Connect OCI and Azure
Use a supported private interconnect, a network provider, or a VPN. Validate routes, IP ranges, security rules, DNS, and application connectivity.

### S3.8 Convert & Move
- **Convert images:** OCI server images usually need converting to Azure disk format (VHD), with driver and agent changes.
- Move the application and database with your chosen tools.
- Copy the initial data, then sync later changes.
- Check the application works in Azure.

### S3.9 Get Operations Ready
Monitoring, backup, patching, and alerting tools usually change (for example, Azure Monitor and Azure Backup). Configure them and train the support team **before** cutover.

### S3.10 Test, Switch & Settle In
Complete technical, QA, and business testing. Switch to Azure. Keep OCI for the rollback period. If you must return, reconcile the data carefully.

**Example tools**

| Workload | Methods |
|---|---|
| Servers | Azure Migrate, image export and conversion, rsync (file copying) |
| Oracle Database | Data Pump, GoldenGate, RMAN, Oracle Database@Azure |
| Connectivity | Oracle Interconnect for Azure, site-to-site VPN |
| Identity | Federation between OCI IAM and Microsoft Entra ID |

⚠️ **Watch out:** Surprise egress fees, licence rules, and unsupported region pairs.

🧠 **Remember:** *New country: translate, check the road, decide the database, count the cost, build, map identity, connect, convert, train, test, switch.*

---

## 🏭 Scenario 4: On-Premises to Cloud

🏠 **Picture:** You sell the house you own and move into a modern serviced apartment. Some old furniture will not fit, and you have a lot to carry.

**Example:** Your own data center → OCI.

**What is different?**
- You must understand **old hardware and software.**
- **Old and new run side by side** for a while.
- Large data volumes may be slow to send over the network.

```mermaid
flowchart TD
    A["S4.1 Assess servers, utilization, OS, apps, databases, enterprise services"] --> B["S4.2 Check OS and hypervisor compatibility and licensing portability"]
    B --> C{"Compatible as-is?"}
    C -->|"Yes"| D["Rehost candidate"]
    C -->|"No"| E["Replatform or upgrade first"]
    D --> F["S4.3 Build landing zone: network, IAM, security baseline"]
    E --> F
    F --> G{"S4.4 Data volume versus available bandwidth"}
    G -->|"Fits the window"| H["S4.5 Establish FastConnect or Site-to-Site VPN"]
    G -->|"Too large"| I["Use offline transfer, then incremental sync"]
    H --> J["S4.6 Plan hybrid coexistence: latency, AD, DNS, NTP, file shares"]
    I --> J
    J --> K["S4.7 Install replication tooling and agents with change approval"]
    K --> L["S4.8 Replicate data and applications"]
    L --> M["S4.9 Test: functionality, security, performance, UAT"]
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

### S4.1 Assess What You Have
Check servers, CPU and memory use, storage, network capacity, operating systems, applications, databases, and dependencies. Find the **enterprise services** everything relies on: **Active Directory** (user login directory), **DNS**, **NTP** (time sync), firewalls, proxies, certificates, and shared file systems.

### S4.2 Check Compatibility & Licensing
- Spot **unsupported legacy operating systems** and hypervisor differences (for example, VMware to cloud).
- Check whether **licences** can move to the cloud.
- These findings can turn a simple Rehost into a **Replatform** or an upgrade-first plan.

### S4.3 Build the Landing Zone
Do not prepare the cloud ad hoc. Build a landing zone: compartments, network, identity, security baseline, storage, databases, backup, and monitoring. Decide where **domain controllers** (login servers) and **time sync** will run.

### S4.4 Do the "Truck vs. Bandwidth" Maths
Compare your **total data size** (and daily change) with your **network speed** and migration window.
- Fits? → send over the network.
- Too big? → use an **offline transfer appliance** (a physical device you fill and ship), then sync changes over the network.

This decides your connectivity plan in S4.5.

### S4.5 Connect On-Premises to Cloud
Use **FastConnect** (private dedicated link) or **Site-to-Site VPN** (encrypted tunnel over the internet). Validate routing, firewalls, DNS, application connectivity, and real transfer speed.

### S4.6 Plan the "Living in Two Homes" Period
While moving, some parts live on-premises and some in the cloud. Plan for:
- **Latency** (delay) between parts that are now far apart
- Shared services (AD, DNS, NTP) reachable from **both** sides
- Shared file systems and integrations that still point to the old place

### S4.7 Install Replication Tools & Agents
On-premises servers often need **agents** (small helper programs), credentials, or network access. Raise **change requests and security approvals early**; they often take longest.

### S4.8 Move Data & Applications
Use replication or incremental sync to keep downtime short and data consistent.

### S4.9 Test, Switch & Settle In
Validate function, data, connectivity, security, and performance. Switch after approval. Keep on-premises running until the rollback period and final acceptance are complete.

**Example tools**

| Workload | Methods |
|---|---|
| Servers | OCI Cloud Migrations service, image import, VMware solutions for VMware setups |
| Oracle Database | Zero Downtime Migration (ZDM), Data Pump, RMAN, Data Guard |
| Connectivity | FastConnect, Site-to-Site VPN |
| Very large data | Offline transfer, then incremental sync |

⚠️ **Watch out:** Old operating systems that the cloud does not support, and underestimating data size.

🧠 **Remember:** *Sell the house: inventory, check fit, build the apartment, count the boxes vs. road, connect, plan the two-homes period, install helpers, move, test, switch.*

---

## 📊 Scenario Comparison at a Glance

| | 🏙️ Inter-Region | 🏢 Inter-Tenancy | 🌍 OCI to Azure | 🏭 On-Prem to OCI |
|---|---|---|---|---|
| 🏠 Picture | New city, same company | New building, new landlord | New country | Own house → apartment |
| Connection | RPC / DRG | Cross-tenancy DRG / policies | Interconnect / VPN | FastConnect / VPN |
| Extra planning | Services, IP and DNS change | Identity, key ownership, new IDs | Service mapping, licensing, identity | Legacy OS, bandwidth, AD/DNS |
| Biggest risk | Missing services or capacity | Access and encryption problems | Compatibility, egress cost | Unknown dependencies |
| Typical 6R | Rehost | Rehost | Replatform / Refactor | Rehost / Replatform |
| Rollback difficulty | Low to medium | Medium | High | Medium |

---

# Part 6: Pre-Flight Checklist (Go / No-Go)

🏠 **Analogy:** A pilot never takes off with a red light. Check every item before moving day.

- [ ] Target environment is ready
- [ ] Data migration and validation are complete
- [ ] Application and database testing passed (including UAT)
- [ ] Network connectivity and security are validated
- [ ] Backup, disaster recovery, and monitoring are ready
- [ ] Technical and business sign-offs are obtained
- [ ] Change approval is available
- [ ] Runbook and rollback plan are approved
- [ ] DNS TTL has been lowered
- [ ] Support teams are available during cutover
- [ ] Stakeholders have been informed

**All ticked → ✅ GO.** **Any critical item missing → ⛔ NO-GO. Postpone and fix.**

---

# Part 7: What Can Go Wrong?

| ⚠️ Risk | 🏠 Moving-house version | 🛡️ How to prevent it |
|---|---|---|
| Missed dependencies | Moved the TV but forgot the cable box | Thorough dependency mapping; run a pilot |
| Long downtime | Family without a bed for days | Incremental sync, rehearsed runbook, tested rollback |
| Data loss or damage | Boxes lost or broken in transit | Checksums, reconciliation, verified backups |
| Slower performance | New home has weak water pressure | Load testing, right-sizing, hypercare |
| Cost overrun | Hidden moving fees | Detailed estimate (include egress), cost monitoring |
| Compliance or residency breach | Broke the building's rules | Early security and compliance check |
| Licence problems | Landlord rejects your pet | Review licences during assessment |
| Key people unavailable | Helpers did not show up | Named on-call roster in the runbook |

---

# Part 8: Who Does What?

| Role | 💡 Main job in a migration |
|---|---|
| **Project Manager** | Runs the plan, schedule, and communication |
| **Cloud Architect** | Designs the target (HLD/LLD) and chooses the approach |
| **DBA** (Database Administrator) | Moves and protects the databases |
| **Network Team** | Builds and tests connectivity |
| **Security Team** | Checks encryption, access, and compliance |
| **Application Owner** | Knows the application and confirms it works |
| **Business Owner** | Approves cost and gives final business sign-off |

<details>
<summary>📋 Click for the detailed RACI table (R = does the work, A = answerable/final say, C = consulted, I = informed)</summary>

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

</details>

---

# Part 9: Cheat Sheet (60-Second Summary)

**What is migration?** Moving IT systems from one place to another, safely, with minimal disruption. Like moving house.

**The 6 phases:** 🧠 *"Please Don't Break My Stuff, Carefully"*
**P**lan → **D**esign → **B**uild → **M**ove → **S**witch → **C**are

**The 6 Rs (sofa test):** Rehost (same sofa, new house) · Replatform (new cover) · Refactor (rebuild) · Repurchase (buy new) · Retain (leave it) · Retire (throw away)

**The 4 scenarios:**
1. 🏙️ Inter-Region: *new city, same company*
2. 🏢 Inter-Tenancy: *new building, new landlord*
3. 🌍 Cloud to Cloud: *new country*
4. 🏭 On-Prem to Cloud: *own house to apartment*

**The 5 golden rules**
1. **Know before you move:** inventory and dependencies first.
2. **Start small:** run a pilot.
3. **Test twice:** technical testing and real-user testing.
4. **Always have Plan B:** a rollback plan.
5. **Keep the old home until you are sure:** do not decommission too early.

**Big day sequence:** Freeze → Stop writes → Final sync → Check data → Start new → Switch DNS → Check tech → Check business.

---

# Part 10: Common Questions

<details>
<summary><b>Is migration the same as backup?</b></summary>

No. A backup is a safety copy kept for recovery. Migration moves the live system so the **new place becomes the real one.** Backups are *used during* migration, but they are not the same thing.
</details>

<details>
<summary><b>Does migration always cause downtime?</b></summary>

Not always, and often only a short one. With incremental sync, the old system keeps running while changes are copied. Downtime is only the short final switch (cutover).
</details>

<details>
<summary><b>What if something goes wrong on moving day?</b></summary>

That is exactly what the **rollback plan** is for. You agree in advance when to stop and how to return to the old system.
</details>

<details>
<summary><b>Why not just move everything at once?</b></summary>

It is far riskier. Moving in **waves** with a **pilot** first lets you learn from small mistakes before they affect critical systems.
</details>

<details>
<summary><b>Why keep the old system after the move?</b></summary>

As a safety net. If a serious problem appears in the first weeks, you can go back. Switch it off only after the new system is stable and approvals are in.
</details>

<details>
<summary><b>What is the most common mistake?</b></summary>

Missing a dependency, such as a forgotten server, a hidden connection, or a licence rule. That is why Steps 1 and 2 (discovery and dependency mapping) come first.
</details>

---

# Part 11: Test Yourself

Try to answer before opening each answer.

<details>
<summary><b>Q1.</b> What does the sentence "Please Don't Break My Stuff, Carefully" help you remember?</summary>

The six phases: **P**lan, **D**esign, **B**uild, **M**ove, **S**witch, **C**are.
</details>

<details>
<summary><b>Q2.</b> You keep a workload exactly where it is for now. Which R is that?</summary>

**Retain.**
</details>

<details>
<summary><b>Q3.</b> "We can lose at most 15 minutes of orders." Is that RTO or RPO?</summary>

**RPO** (Recovery Point Objective): the amount of data you can lose, measured in time.
</details>

<details>
<summary><b>Q4.</b> Why do you lower the DNS TTL before cutover?</summary>

So computers forget the old address quickly and users reach the new system soon after the switch.
</details>

<details>
<summary><b>Q5.</b> Which scenario is like "moving to another country"?</summary>

**Cloud to Cloud** (for example, OCI to Azure).
</details>

<details>
<summary><b>Q6.</b> What do you do if a mandatory test fails just before moving day?</summary>

Call **NO-GO**, postpone, fix the issue, and retest.
</details>

---

# Glossary

| Term | 💡 Simple meaning |
|---|---|
| **6R** | Six strategies: Rehost, Replatform, Refactor, Repurchase, Retain, Retire |
| **Active Directory (AD)** | Directory that manages users and logins in many companies |
| **Agent** | Small helper program installed on a server |
| **BYOL** | Bring Your Own Licence: use a licence you already own |
| **Cloud** | Computing resources rented over the internet |
| **Compartment** | A folder in OCI for organising and controlling resources |
| **Cutover** | The moment live users switch from old to new |
| **Data residency** | Rules about which country data must stay in |
| **DNS** | The internet's phone book: turns names into addresses |
| **DNS TTL** | How long DNS answers are remembered before being refreshed |
| **Downtime** | A period when the system is unavailable |
| **DRG** | Dynamic Routing Gateway: a virtual router in OCI |
| **Egress fee** | Charge for moving data **out** of a cloud |
| **Encryption** | Scrambling data so only authorised parties can read it |
| **FastConnect** | OCI's private dedicated connection service |
| **Federation** | Linking two identity systems so one login works in both |
| **HLD / LLD** | High-Level Design (overview) / Low-Level Design (details) |
| **Hypercare** | Extra support right after the move |
| **IAM** | Identity and Access Management: who can do what |
| **Incremental sync** | Copying only what changed since the last copy |
| **Landing zone** | A prepared, secure foundation in the new cloud |
| **Latency** | Delay when data travels |
| **OCID** | Oracle Cloud ID: the unique ID of an OCI resource |
| **On-premises** | Hardware you own and run yourself |
| **Pilot** | A small, low-risk trial migration |
| **Quiesce** | Calm a system down by stopping new writes |
| **Region** | A geographic location with cloud data centers |
| **Rollback** | Returning to the old system if the move fails |
| **RPC** | Remote Peering Connection: a private link between OCI regions |
| **RPO / RTO** | Maximum data loss / maximum time to recover |
| **Runbook** | Step-by-step schedule for moving day |
| **Source / Target** | Where you move from / where you move to |
| **Tenancy** | Your organisation's private account area in OCI |
| **UAT** | User Acceptance Testing: real users confirm it works |
| **VCN / Subnet** | Your private network in OCI / a section of it |
| **VPN** | Encrypted tunnel over the internet |
| **Wave** | A group of workloads migrated together |
| **ZDM** | Oracle's Zero Downtime Migration tool |
