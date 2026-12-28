# LearnWithMithran — Azure Cloud & Azure DevOps Course Outline
> Master reference file for Claude Code sessions. Read this file at the start of every session.

---

## Channel & Course Context

- **Channel:** LearnWithMithran (YouTube)
- **Course:** Azure Cloud + Azure DevOps — A Complete Beginner's Guide
- **Total Videos:** 31 (Day 1 through Day 31) + 3 Optional Bonus (Day 32 — Cosmos DB, Day 33 — Azure Functions, Day 34 — API Management)
- **Total Phases:** 10 (Phase 0 through Phase 9) + Optional Bonus
- **Max Video Length:** 2 hours per video
- **Target Audience:** Complete beginners to cloud — no prior AWS, GCP, or on-premise experience assumed. Also suitable for viewers with some prior cloud background.
- **Instructor Account:** Paid Azure account (used during teaching to demonstrate all features including paid-only ones)
- **Student Account:** Azure Free Tier (assumed for most viewers; some may choose paid for practice)

---

## Teaching Philosophy & Ground Rules

1. **Azure-Native Teaching** — Explain every concept from first principles as if the viewer has never used any cloud platform. No comparisons to AWS, GCP, or on-premise.
2. **Console-First Always** — Every concept is demonstrated via the Azure Portal (GUI). Students learn by clicking, not typing commands.
3. **CLI is Contextual Only** — Azure CLI is shown only where it genuinely saves time (e.g., Bicep/Terraform deploys). CLI usage is capped at 3–5% of total content. No standalone CLI-only video.
4. **Hands-On Every Day** — Every video includes at least one practical demo or lab the viewer can follow along.
5. **No Assumed Cloud Knowledge** — Treat every viewer as starting from zero. Define all terms clearly.
6. **Account Tier Transparency** — The instructor teaches on a paid Azure account. Students are assumed to be on the Azure Free Tier. Each day's Hands-On Demo must clearly label every step:
   - ✅ **Free Tier** — students can follow along
   - 💳 **Paid (Instructor Demo)** — instructor demonstrates; students should watch, skip, or activate a free trial to practice
7. **Script Structure Per Video:**
   - Hook (what problem does this solve?) — ~2 min
   - Core concept explanation — ~10–15 min per section
   - Portal demo / hands-on — immediately after each section; **no time cap**; cover every important feature completely
   - Summary + what's next — ~2–3 min
8. **Deep Dive, Not High Level** — This is a technical hands-on course. Cover all key features, configuration options, and real-world use cases for each service. Do not skip steps or features for brevity.

---

## Phase Overview

| Phase | Days | Topic |
|-------|------|-------|
| Phase 0 | Day 1 – Day 2 | Foundations + Account Setup |
| Phase 1 | Day 3 – Day 6 | Compute (VMs & App Service) |
| Phase 2 | Day 7 – Day 8 | Storage |
| Phase 3 | Day 9 – Day 15 | Networking |
| Phase 4 | Day 16 | Databases |
| Phase 5 | Day 17 – Day 19 | Identity, Security + Monitoring |
| Phase 9, Part 1 | Day 20 | Capstone Part 1 — three-tier build, covering Phases 1–5 |
| Phase 6 | Day 21 – Day 25 | Azure DevOps |
| Phase 7 | Day 26 – Day 27 | Infrastructure as Code (IaC) |
| Phase 8 | Day 28 – Day 30 | Containers + AKS |
| Phase 9, Part 2 | Day 31 | Capstone Part 2 — DevOps + IaC |
| Optional | Day 32 – Day 34 | Bonus — Cosmos DB, Azure Functions & Serverless, API Management |

---

## Full Day-by-Day Breakdown

### Phase 0 — Foundations + Account Setup

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 1 | Account Setup & Azure Free Tier | Azure Portal, Subscriptions, Free Tier | ✅ Free |
| Day 2 | Core Concepts & Portal Deep Dive | ARM, Resource Groups, Cloud Shell, Pricing Calculator, SLAs, Advisor, Service Health, Locks, Dashboards | ✅ Free |

### Phase 1 — Compute (VMs & App Service)

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 3 | Virtual Machines Part 1 — Linux & Windows VMs | Azure VMs, VM Series & Sizing, Pricing Models, Managed Disks, Public IP & DNS Labels, NSG, SSH, Windows VM + RDP | ✅ Free |
| Day 4 | Web Servers on Azure VMs: Architecture + IIS & Nginx | Static vs Dynamic Sites, 1/2/3-Tier Architecture, Web Servers, IIS (Windows VM), Nginx (Ubuntu VM) | ✅ Free |
| Day 5 | VM Management, Availability, Bastion & Backup | Availability Sets/Zones, **VM Scale Sets** (intro), Disk Management & Data Disks, Snapshots, Custom Images, **Azure Backup**, Recovery Services Vault | ✅ / 💳 |
| Day 6 | Azure App Service & Web Apps | App Service Plans, Web Apps, Runtimes, ZIP Deploy, App Settings, Custom Domains & SSL, Deployment Slots, Auto-Scale | ✅ / 💳 |

### Phase 2 — Storage

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 7 | Azure Storage Account: Blob Storage, Static Websites & Versioning | Storage Accounts, Blob Storage, Access Tiers, Lifecycle Management, SAS Tokens, Blob Versioning, Static Website Hosting | ✅ |
| Day 8 | Azure Storage: Files, Queues, Tables & Storage Explorer | Azure Files, File Share Snapshots, Soft Delete, Queue Storage, Table Storage, Azure File Sync, Storage Explorer | ✅ |

### Phase 3 — Networking

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 9 | Introduction to Networking: IP Addresses, Binary, CIDR & Subnet Classes | IPv4 Addressing, Binary/Decimal Conversion, Public vs Private IP, NAT, CIDR Notation, IP Address Classes | ✅ |
| Day 10 | Azure Virtual Network: Address Spaces, Subnets & NSGs | VNet, Address Space (CIDR), Subnets, Azure-Reserved Addresses, Network Security Groups, Application Security Groups (ASGs) | ✅ |
| Day 11 | VNet Advanced: Peering, Service & Private Endpoints, and Bastion | VNet Peering, Service Endpoints, Private Endpoints, **Azure Bastion**, Route Tables (UDR), **NAT Gateway** | ✅ / 💳 |
| Day 12 | Load Balancer, VM Scale Sets & Application Gateway | **Azure Load Balancer** (Standard), Frontend IP, Backend Pools, Health Probes, Inbound NAT Rules, VMSS Autoscale, **Application Gateway v2**, Path-based routing, Multi-site hosting, SSL termination | 💳 |
| Day 13 | Azure DNS: Public & Private Zones | Azure DNS Public Zones, DNS Record Types, TTL, Alias Records, Azure DNS Private Zones, VNet Links & Autoregistration, Azure DNS Private Resolver, DNSSEC | ✅ |
| Day 14 | Traffic Manager, Front Door, CDN & WAF | **Azure Traffic Manager**, **Azure Front Door**, **Azure CDN**, global routing methods, edge caching, **Web Application Firewall (WAF)**, OWASP CRS | 💳 |
| Day 15 | VPN Gateway & ExpressRoute | VPN Gateway, Site-to-Site VPN, Point-to-Site VPN, ExpressRoute, Azure Virtual WAN | 💳 |

### Phase 4 — Databases

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 16 | Azure SQL Database + Other Databases | Azure SQL (Serverless), Elastic Pools, Managed Instance, **PostgreSQL & MySQL Flexible Server (overview)** | ✅ |

### Phase 5 — Identity, Security + Monitoring

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 17 | Microsoft Entra ID & Azure RBAC | **Identity:** Tenants, Users, Groups, MFA & Security Defaults, SSPR, App Registrations & Service Principals, Managed Identities. **Authorisation:** Entra roles vs Azure roles, Role assignments (principal/role/scope), Scope & inheritance, Role definitions, Control plane vs data plane, Custom roles, Azure Policy. *Concept-only (paid):* Conditional Access, dynamic groups, PIM | ✅ |
| Day 18 | Azure Key Vault | Secrets, Keys, Certificates, **RBAC vs access policies** (RBAC is the default since API 2026-02-01), Key Vault data-plane roles, **managed identity + Key Vault references**, Soft Delete & Purge Protection, Networking & Private Endpoints, audit logging. *Concept-only (paid):* Premium/HSM, Managed HSM, integrated-CA certificates, private endpoints, paid Defender plans, Sentinel | ✅ |
| Day 19 | Azure Monitor, Log Analytics & Alerts | Metrics (free, 93 days), Activity log, **Diagnostic settings**, Log Analytics workspaces, **KQL**, table plans & retention, **Azure Monitor Agent + data collection rules**, metric/log/activity-log alerts, Action Groups, Application Insights, Workbooks & Dashboards, **cost control**. *Concept-only (paid):* SMS/voice notifications, availability tests, Managed Grafana, commitment tiers | ✅ |

> **Day 17 is a combined identity + authorisation video.** Authentication ("who are you?") and authorisation ("what are you allowed to do?") are two halves of one sentence, and splitting them meant the identity day ended with a user who could sign in but do nothing. Teaching them together lets one demo identity — `Priya Sharma` — go from created, to authenticated, to permissioned in a single sitting.
>
> **It is scoped for beginners, not as a reference.** 14 parts, ~11,000 words, and **every hands-on step is free tier — there are no paid demos.** Paid features that matter in interviews (Conditional Access, dynamic groups, PIM) are explained as concepts only. Advanced material is deliberately cut: ABAC conditions, constrained delegation, Azure Blueprints, the full RBAC limits table, and Resource Graph auditing.
>
> **Day 19 teaches cost before features.** It is the first day in the course where a careless lab genuinely bills you, so the pricing model is taught in *Before We Begin* rather than as a footnote. It also corrects a widespread error that was in this repo's own source notes: the free Log Analytics grant is **5 GB per billing account per month**, not per day — a ~30x difference and one of the most common surprise bills in Azure. Exactly one lab step (a log search alert, ~$0.50/month) is not free; it is flagged as such and deleted at cleanup.
>
> **Day 18 is Key Vault, not Key Vault + Security Center.** The source file `days/key_vault.md` originally gave Microsoft Defender for Cloud and Sentinel equal billing. Key Vault is the hands-on core (Parts 1–13); **Defender for Cloud and Sentinel get one concept-level closing part**, with the free Secure Score as the only lab step. Defender is subscription-wide posture tooling that sits more naturally beside Day 19, and Sentinel is consumption-priced so it can never be a student lab. Same beginner scope as Day 17 — 14 parts, ~12,000 words, every hands-on step free or rounding to zero.

### Capstone Part 1 (Phase 9, moved up)

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 20 | Capstone: Build a Complete Three-Tier Application | VNet, NSGs, Private Endpoint, NAT Gateway, Load Balancer, VMs, App Service, Azure SQL, Key Vault, Monitor | ✅ / 💳 |

> **The capstone moved from Day 30 to Day 20** because it uses only Phases 1–5. Everything after it moved along by one. The total is still 31 days + 3 bonus.

### Phase 6 — Azure DevOps

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 21 | Azure DevOps Introduction | Organizations, Projects, Boards, Agile workflow | ✅ |
| Day 22 | Azure Repos | Git repos, Branches, Pull Requests, Branch policies | ✅ |
| Day 23 | Azure Pipelines — CI | YAML pipelines, triggers, hosted & self-hosted agents, tests, build validation, workload identity federation, Key Vault variable groups | ✅ |
| Day 24 | Azure Pipelines — CD | Multi-stage YAML, environments, approvals & checks, smoke tests, rollback, deployment slots, VM rolling deployments | ✅ / 💳 |
| Day 25 | Azure Artifacts | Feeds, npm packages, versioning, upstream sources, views, pipeline templates, caching | ✅ |

### Phase 7 — Infrastructure as Code

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 26 | ARM Templates & Bicep | ARM JSON templates, Bicep language, parameters, modules, what-if deployments | ✅ |
| Day 27 | Terraform on Azure | Terraform CLI, AzureRM provider, state management, plan/apply/destroy | ✅ |

### Phase 8 — Containers + AKS

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 28 | Azure Container Registry & Docker | ACR, Docker images, push/pull, tasks, geo-replication | ✅ / 💳 |
| Day 29 | AKS Setup | Azure Kubernetes Service, node pools, kubectl, deployments, services | 💳 |
| Day 30 | AKS Advanced | Ingress, HPA, cluster autoscaler, Azure Monitor for containers, RBAC | 💳 |

### Phase 9 — Capstone Part 2

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 31 | Capstone Part 2 — DevOps + IaC | CI/CD pipeline, Bicep/Terraform deployment, monitoring, alerts, cleanup | 💳 |

### Optional Bonus

These days sit outside the core 31-day curriculum. They are not required for AZ-900 or AZ-104, and none of the main-course days depend on them. Record and release them after Day 31.

| Day | Title | Key Services | Tier |
|-----|-------|-------------|------|
| Day 32 | Cosmos DB — NoSQL at Global Scale (Optional) | Cosmos DB Core (SQL) API, Free Tier, global replication, RUs, partitioning | ✅ |
| Day 33 | Azure Functions & Serverless (Optional) | Function App, Triggers, Bindings, Consumption plan, Durable Functions | ✅ |
| Day 34 | Azure API Management (Optional) | APIM, Products & Subscriptions, Subscription Keys, Policies (rate limiting, quotas, JWT validation, caching, transformation), Developer Portal, Versions & Revisions, Consumption vs Developer tier, Self-hosted Gateway | ✅ / 💳 |

> **Day 34 depends on Day 33** — the APIM demo fronts the Function App built in the Functions bonus day. Record them in that order.

---

## Topic Coverage Checklist

| Topic | Covered In |
|-------|-----------|
| Web Hosting Architecture (1/2/3-Tier, IIS/Nginx) | Day 4 |
| App Service / Web Apps | Day 6 |
| Storage Account (Blob, Files, Queues, Tables) | Day 7–8 |
| Networking Fundamentals (IP, Binary, CIDR) | Day 9 |
| Virtual Network (VNet) | Day 10–11 |
| Application Security Groups (ASGs) | Day 10 |
| Route Tables / User Defined Routes (UDR) | Day 11 |
| NAT Gateway | Day 11 |
| Microsoft Entra ID | Day 17 |
| Azure RBAC (roles, scope, custom roles, PIM) | Day 17 |
| Azure Policy | Day 17 |
| Azure Monitor | Day 19 |
| Application Gateway | Day 12 |
| WAF (Web Application Firewall) | Day 14 |
| Load Balancer | Day 12 |
| VM Scale Sets (VMSS) | Day 5 + Day 12 |
| Traffic Manager | Day 14 |
| Azure Front Door | Day 14 |
| Azure SQL Database | Day 16 |
| Azure CDN | Day 14 |
| Key Vault | Day 18 |
| Backup Service (Azure Backup) | Day 5 |
| ARM Templates | Day 26 |
| Azure DNS | Day 13 |
| VPN Gateway / ExpressRoute | Day 15 |
| Azure Kubernetes Service | Day 29–30 |
| Containers / ACR | Day 28 |
| Azure DevOps | Day 21–25 |
| Bicep / Terraform | Day 26–27 |
| Cosmos DB | Day 32 (Optional Bonus) |
| Function App / Serverless | Day 33 (Optional Bonus) |
| API Management (API Gateway) | Day 34 (Optional Bonus) |

---

## Instructions for Claude Code Sessions

When starting a new session to write course content:

1. **Read this file first** to load course context.
2. **Read the specific day file** from `days/` for the day you are working on (e.g., `days/functions.md`).
3. **Output format for each day's script:**
   - File name: `dayXX_topic_name.md` saved to `docs/`
   - Sections: Hook → Core Concepts (with Hands-On after each section) → Summary → Key Takeaways
   - All Portal Demo steps must carry ✅ or 💳 tier labels
4. **No AWS, GCP, or on-premise comparisons** — Azure-native explanations only.
5. **Scope per session:** Write ONE day at a time.
6. **Tone:** Conversational, enthusiastic, instructor-speaking-to-camera. Not dry documentation.

---

*Last updated: December 2026 | LearnWithMithran | Azure Cloud + Azure DevOps Course*
