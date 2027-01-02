# Azure

Day 1
<img width="1917" height="1107" alt="image" src="https://github.com/user-attachments/assets/22730d7d-74d3-4589-94ea-29879a9aae71" />
**Cloud computing** is the on-demand delivery of computing services—such as servers, storage, databases, networking, and software—over the internet ("the cloud"), typically with **pay-as-you-go pricing**. Instead of buying, owning, and maintaining physical data centers and servers, you rent access to these resources from a cloud provider (like AWS, Microsoft Azure, or Google Cloud) as you need them.

### Core Benefits

* **No upfront hardware costs:** You shift from big capital expenses (buying servers) to flexible operating expenses (paying for what you use).
* **Elasticity & Scalability:** You can spin up extra servers in minutes during a traffic spike and scale them back down when it's quiet.
* **Global reach:** You can deploy applications in data centers across the world (regions like `ap-south-1` in Mumbai or `us-east-1` in Virginia) to keep latency low for users.
* **Managed reliability:** Cloud providers handle physical security, power, cooling, and hardware replacements.

### Main Service Models

1. **IaaS (Infrastructure as a Service):** You rent the foundational building blocks—virtual machines, storage, and networks—and manage the OS and applications yourself. *(Examples: AWS EC2, Azure Virtual Machines, AWS S3)*
2. **PaaS (Platform as a Service):** The provider manages the underlying infrastructure and runtime so you can focus purely on deploying and running your code. *(Examples: AWS Elastic Beanstalk, Azure App Service, Google App Engine)*
3. **SaaS (Software as a Service):** Ready-to-use software delivered over the internet, with nothing to install or manage. *(Examples: Gmail, Microsoft 365, Salesforce)*

### Deployment Models

* **Public Cloud:** Services are owned and operated by a third-party provider and shared securely across many customers over the internet (AWS, Azure, GCP).
* **Private Cloud:** Computing resources are used exclusively by a single organization (either on-premises or hosted).
* **Hybrid Cloud:** A combination of public and private clouds connected together so data and apps can move between them.

<img width="861" height="467" alt="image" src="https://github.com/user-attachments/assets/b346c277-daa2-4ecd-a25c-f92db5a36b81" />

Difference between cloud computing and traditional computing?
The main difference between **cloud computing** and **traditional (on-premises) computing** is where the infrastructure lives, who manages it, and how you pay for it.

* **Traditional computing** means buying, owning, and maintaining physical servers, storage, and networking equipment inside your own office or data center.
* **Cloud computing** means renting that computing power over the internet from a provider (like AWS, Azure, or Google Cloud) and paying only for what you use.

### Key Differences

| Feature | Traditional (On-Premises) Computing | Cloud Computing |
| --- | --- | --- |
| **Cost Model** | **CapEx (Capital Expenditure):** High upfront cost to buy hardware, software licenses, and cooling/power systems. | **OpEx (Operating Expenditure):** No upfront hardware cost; pay-as-you-go billing based on usage. |
| **Scalability** | **Slow & rigid:** Adding capacity requires ordering, shipping, and installing new physical servers (weeks or months). | **Fast & elastic:** Scale resources up or down in minutes to match traffic spikes or quiet periods. |
| **Maintenance** | **Managed by you:** Your internal IT team handles hardware repairs, power, cooling, OS patching, and physical security. | **Shared responsibility:** The provider manages the physical data center and hardware; you manage your apps/data (depending on IaaS/PaaS/SaaS). |
| **Deployment Speed** | Slow—setting up new environments takes significant manual effort. | Rapid—spin up virtual machines, databases, or entire networks in seconds (e.g., via console or Terraform). |
| **Accessibility** | Usually limited to the local office network or VPN. | Accessible from anywhere in the world over the internet. |
| **Control & Security** | Full physical control over hardware and data location, which can suit strict compliance needs. | High built-in security and compliance certifications from the provider, though data sits on shared/remote infrastructure. |
| **Reliability & Backups** | Requires buying duplicate backup hardware and separate sites for disaster recovery. | Built-in redundancy across multiple availability zones and regions makes backups and failover easier. |

### Which one fits best?

* **Traditional computing** is typically used by organizations with strict data-sovereignty laws, specialized legacy hardware, or highly predictable workloads where owning hardware long-term is cheaper.
* **Cloud computing** is generally preferred for startups, web apps, testing/dev environments, and variable workloads where speed, global reach, and flexibility matter most.

Difference between the laptop and server?
The main difference between a **laptop** and a **server** comes down to their **purpose**: a laptop is designed as a portable personal computer for one user at a time, while a server is built to run continuously (24/7) and deliver applications, websites, files, or data to many users over a network.

### Key Differences

| Feature | Laptop | Server |
| --- | --- | --- |
| **Primary Purpose** | Personal productivity (browsing, coding, running local apps) for a single user. | Hosting websites, databases, APIs, and shared files for many simultaneous users/clients. |
| **Form Factor & Portability** | Compact, lightweight, with a built-in screen, keyboard, trackpad, and battery. | Rack-mounted, blade, or tower chassis housed in a data center or server room; no screen/keyboard attached ("headless"), managed remotely via SSH or a console. |
| **Operating Time** | Designed to sleep, shut down, or restart regularly. | Engineered for **24/7/365 continuous uptime** with minimal downtime. |
| **Hardware & Reliability** | Consumer-grade components optimized for battery life, low heat, and quiet operation. | Enterprise-grade hardware with redundant power supplies, heavy-duty cooling, and **ECC (Error-Correcting Code) RAM** to prevent data corruption. |
| **CPU & Memory Scale** | Typically 4–16 CPU cores and 8–64 GB of RAM. | Can scale to dozens or hundreds of cores and hundreds of GBs or TBs of RAM. |
| **Storage** | Usually 1–2 SSDs focused on speed and compact size. | Multiple hot-swappable drives configured in **RAID** arrays for fault tolerance and high throughput. |
| **Operating System** | Desktop OS with a graphical interface (Windows 11, macOS, Ubuntu Desktop). | Server OS optimized for networking, security, and CLI/remote management (Ubuntu Server, Amazon Linux, RHEL, Windows Server). |
| **Networking** | Wi-Fi and a single Ethernet port with dynamic IP addresses. | High-speed multi-gigabit redundant network interfaces with static/public IP addresses. |

### How this connects to the cloud

Technically, you *can* run server software (like Tomcat, Nginx, or a database) on a laptop for local testing. However, once an application needs to be reliably accessible to real users online, you deploy it to a dedicated server—or a virtual server in the cloud like an **AWS EC2 instance**, which gives you server-grade networking, uptime, and scalability without having to buy physical server hardware.

What is the need of cloud computing?
Cloud computing exists primarily to solve the cost, speed, and reliability limitations of buying and running physical servers yourself. The main needs driving it are:

* **Eliminating high upfront costs:** Launching a website, app, or startup traditionally required buying expensive servers, storage, and networking hardware before getting a single user. The cloud lets you start immediately on a pay-as-you-go model and pay only for what you actually consume.
* **Handling unpredictable traffic (scalability & elasticity):** User demand rarely stays flat. If an e-commerce app gets a sudden spike during a sale, traditional servers can crash or take weeks to upgrade. Cloud platforms let you automatically add capacity during spikes and shrink it back down when traffic drops so you aren't paying for idle hardware.
* **Faster deployment and innovation:** Provisioning a physical server can take days or weeks. In the cloud, developers and DevOps teams can spin up servers, databases, and full environments in minutes using a console or automation tools like Terraform—allowing teams to test ideas and ship updates much faster.
* **Reduced maintenance overhead:** Running your own data center means managing power, cooling, physical security, and failed hard drives. Cloud providers handle all of that underlying infrastructure so engineering teams can focus on building and improving their actual applications.
* **Global reach and low latency:** Instead of serving users around the world from one office server room, you can deploy applications in data centers close to your customers (for example, `ap-south-1` in Mumbai or regions in Europe and the US) for faster response times.
* **Built-in reliability and disaster recovery:** Setting up backup power, redundant networks, and a secondary disaster-recovery site on-premises is expensive. Cloud providers distribute infrastructure across multiple isolated availability zones, making backups, failover, and high availability far easier and more affordable.
* **Remote access and collaboration:** Teams distributed across different cities or countries can securely access the same environments, codebases, and data from anywhere over the internet without being tied to a single physical office network.

What are the characteristics of cloud computing?
According to the standard industry definition (NIST), cloud computing has **five essential characteristics**:

1. **On-Demand Self-Service**
You can provision computing resources—like servers (EC2), storage (S3), or databases—automatically whenever you need them, without needing to call or wait for a human administrator or IT vendor to set them up.
2. **Broad Network Access**
Resources are available over the internet and can be accessed using standard devices and platforms (laptops, smartphones, tablets, or CLI tools) from virtually anywhere in the world.
3. **Resource Pooling (Multi-Tenancy)**
Cloud providers pool their massive physical hardware (compute, storage, network) to serve multiple customers at the same time. Resources are dynamically assigned and reassigned to different users as needed, while logical isolation keeps each customer's data and workloads separate.
4. **Rapid Elasticity**
Capabilities can be scaled **out/up** quickly during a traffic spike and scaled **in/down** automatically when demand drops. To the user, resources appear virtually unlimited and can be adjusted in minutes rather than weeks.
5. **Measured Service (Pay-As-You-Go)**
Cloud systems automatically monitor, meter, and report resource usage (such as compute hours, GBs of storage, or data transfer). This gives both you and the provider transparency, so you typically pay only for what you actually consume.

### Commonly Added Characteristics

In practice (and often in interviews), a few supporting traits are also highlighted:

* **High Availability & Fault Tolerance:** Data centers are spread across multiple isolated locations (Availability Zones and Regions) so applications can stay online even if hardware fails.
* **Managed Security:** Providers build in encryption, identity management (IAM), and compliance controls, operating under a **Shared Responsibility Model**.

What are the cloud service models?
Cloud service models define how much of the technology stack you manage versus how much the cloud provider manages for you. The three primary models are **IaaS**, **PaaS**, and **SaaS**, along with **Serverless (FaaS)** as a modern extension.

### 1. IaaS (Infrastructure as a Service)

You rent the raw computing building blocks—virtual servers, storage, and networking—over the internet. The provider handles the physical hardware and data centers, while you have full control over the operating system, runtime, middleware, and applications.

* **Best for:** Maximum control, custom environments, lift-and-shift migrations, and managing your own DevOps infrastructure.
* **Examples:** AWS EC2, AWS S3, AWS VPC, Azure Virtual Machines, Google Compute Engine.

### 2. PaaS (Platform as a Service)

The provider manages the hardware, operating system, patching, and runtime environment. You simply upload your code and data, and the platform handles deployment, scaling, and server maintenance.

* **Best for:** Developers who want to focus purely on building and shipping applications without managing servers or OS updates.
* **Examples:** AWS Elastic Beanstalk, AWS RDS, Azure App Service, Google App Engine, Heroku.

### 3. SaaS (Software as a Service)

Complete, ready-to-use software delivered over the internet (usually through a web browser) on a subscription basis. The provider manages everything from hardware to application updates—you just log in and use it.

* **Best for:** End-users and businesses that need standard tools quickly with zero infrastructure management.
* **Examples:** Gmail, Microsoft 365, Salesforce, Slack, Zoom.

### 4. Serverless / FaaS (Function as a Service) *(Often grouped as a 4th model)*

You write individual functions or small pieces of event-driven code and run them without provisioning or managing any servers. The cloud provider automatically scales them up and down and typically charges only for the exact time the code runs.

* **Best for:** Event-driven tasks, APIs, background jobs, and unpredictable workloads.
* **Examples:** AWS Lambda, Azure Functions, Google Cloud Functions.

---

### Who Manages What?

| Layer | On-Premises | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| **Data & Users** | You | You | You | You |
| **Applications** | You | You | You | Provider |
| **Runtime & Middleware** | You | You | Provider | Provider |
| **Operating System** | You | You | Provider | Provider |
| **Virtualization & Servers** | You | Provider | Provider | Provider |
| **Storage & Networking** | You | Provider | Provider | Provider |

*(A common analogy is **pizza**: On-Premises is making it from scratch at home; IaaS is buying the ingredients and baking it in your oven; PaaS is getting pizza delivery; SaaS is dining out at a restaurant.)*

Cloud providers overview
A **cloud service provider (CSP)** is a company that delivers computing resources—such as servers, storage, networking, databases, and AI tools—over the internet on a pay-as-you-go or subscription basis.

As of late 2026, the global cloud market is dominated by **"The Big Three" hyperscalers**, which together account for roughly **61% of global infrastructure spending** (based on Q3 2026 Synergy Research data).

### The Big Three Hyperscalers

| Feature | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
| --- | --- | --- | --- |
| **Market Share (Q3 2026)** | 26% | 19% | 16% |
| **Global Footprint** | 39 regions, 124 availability zones | 70+ regions, 400+ data centers | 43 regions, 130 zones |
| **Core Strengths** | Broadest service catalog (200+ services), deepest ecosystem, mature DevOps tooling | Enterprise gravity, tight Windows/Microsoft 365/Active Directory integration, hybrid cloud (Azure Arc) | Data analytics, open-source tooling (Kubernetes/GKE), AI & ML platforms |
| **Flagship Services** | EC2, S3, RDS, Lambda, EKS, Bedrock, SageMaker | Virtual Machines, Blob Storage, Cosmos DB, Azure OpenAI, Azure Functions | Compute Engine, BigQuery, Vertex AI, Cloud Spanner, GKE |
| **Main Trade-off** | Complex billing and steep learning curve due to sheer breadth of services | Licensing complexity; best value depends on staying within Microsoft's ecosystem | Smaller partner network and slightly narrower regional footprint in some areas |

### Notable Secondary & Specialized Providers

Beyond the Big Three, several providers serve specific niches, regions, or workloads:

* **Oracle Cloud Infrastructure (OCI):** Holds about **4%** market share. A strong fit for running Oracle databases, enterprise ERP applications, and high-performance workloads with aggressive compute and egress pricing.
* **Alibaba Cloud & Tencent Cloud:** Alibaba holds roughly **4%** of the market. Both are major players across China and the wider Asia-Pacific region, particularly for e-commerce, gaming, and video workloads.
* **IBM Cloud:** Focused on heavily regulated industries (banking, healthcare, government), hybrid deployments, and legacy IBM i / AIX systems.
* **Developer-Friendly Clouds (DigitalOcean, Vultr, Akamai Cloud, OVHcloud):** Offer simpler, predictable pricing and easier setups for startups, small teams, edge networking, or European data residency (OVHcloud).
* **AI "Neoclouds" (CoreWeave, Nebius, Lambda, Crusoe):** A rapidly growing tier of specialized GPU-cloud providers built specifically for AI model training and inference, often offering faster GPU availability and lower per-hour rates than traditional hyperscalers.

### How Teams Typically Choose

* **AWS** is usually the default for cloud-native systems and broad DevOps roles because of its massive service catalog and large talent pool.
* **Azure** is generally picked by established enterprises already using Microsoft 365, Windows Server, SQL Server, or Active Directory.
* **Google Cloud** often stands out for data-heavy, Kubernetes-centric, or AI-first product teams, and tends to offer more straightforward automatic discounts.

Compare the services of AWS and Azure?
AWS and Microsoft Azure offer broadly equivalent services for almost every core cloud workload, so the practical differences usually come down to naming, defaults, pricing models, and ecosystem fit.

### Core Service Mapping (AWS vs. Azure)

| Category | Service Type | AWS Service | Azure Service |
| --- | --- | --- | --- |
| **Compute** | Virtual Machines | Amazon EC2 | Azure Virtual Machines |
|  | Auto Scaling | EC2 Auto Scaling | VM Scale Sets |
|  | Serverless Functions | AWS Lambda | Azure Functions |
|  | Managed Containers | Amazon ECS / AWS Fargate | Azure Container Apps / ACI |
|  | Managed Kubernetes | Amazon EKS | Azure Kubernetes Service (AKS) |
|  | PaaS Web Hosting | AWS Elastic Beanstalk / App Runner | Azure App Service |
| **Storage** | Object Storage | Amazon S3 | Azure Blob Storage |
|  | Archival Storage | S3 Glacier | Azure Archive Storage |
|  | Block Storage | Amazon EBS | Azure Managed Disks |
|  | File Storage | Amazon EFS | Azure Files |
| **Databases** | Relational (SQL) | Amazon RDS / Amazon Aurora | Azure SQL Database / Flexible Server |
|  | NoSQL / Multi-model | Amazon DynamoDB | Azure Cosmos DB |
| **Networking** | Virtual Network | Amazon VPC | Azure Virtual Network (VNet) |
|  | DDoS Protection | AWS Shield | Azure DDoS Protection |
|  | Web App Firewall | AWS WAF | Azure WAF |
| **Security & IAM** | Identity & Access | AWS IAM | Microsoft Entra ID (formerly Azure AD) |
|  | Secrets Management | AWS Secrets Manager | Azure Key Vault |
|  | Threat Detection / SIEM | GuardDuty / Security Hub | Defender for Cloud / Azure Sentinel |
| **Integration** | Event Routing | Amazon EventBridge | Azure Event Grid |
|  | Workflow Orchestration | AWS Step Functions | Durable Functions / Azure Logic Apps |
| **AI & ML** | Generative AI | Amazon Bedrock | Azure OpenAI Service / Microsoft Foundry |
|  | Vision / Speech / NLP | Rekognition / Transcribe / Comprehend | Azure AI Services |
| **Hybrid & Edge** | On-Premises / Multicloud | AWS Outposts / Systems Manager | Azure Local / Azure Arc |
|  | Optimization Advisor | AWS Trusted Advisor | Azure Advisor |

### Key Practical Differences

* **Kubernetes Pricing (EKS vs. AKS):** Azure typically does not charge for the AKS control plane, whereas AWS bills a per-cluster hourly fee ($0.10/hr) for EKS. For a single cluster that difference is minor, but across dozens of clusters it adds up.
* **Identity & Microsoft Ecosystem:** Microsoft Entra ID is the same identity layer used by Microsoft 365, Teams, and Windows, allowing direct integration with on-premises Active Directory without extra SAML/OAuth setup. AWS IAM requires additional federation configuration to connect to on-premises Active Directory.
* **Licensing & Cost Discounts:** Both use pay-as-you-go billing with commitment discounts (such as AWS Savings Plans). Azure offers the **Azure Hybrid Benefit**, which lets organizations reuse existing Windows Server and SQL Server licenses to save up to 40% on VM costs.
* **Databases:** DynamoDB is straightforward and generally cost-effective for simple key-value workloads, while Cosmos DB is multi-model and globally distributed by default, supporting SQL, MongoDB, Cassandra, Gremlin, and Table APIs over a single backend.
* **Generative AI:** Amazon Bedrock aggregates models from multiple third-party providers, whereas Azure OpenAI Service gives enterprises direct, managed access to OpenAI models.
* **Regions & Ecosystem:** AWS generally offers the widest catalog of services (240+) and the largest open-source/startup community, with 38+ regions and 400+ CloudFront edge locations. Azure typically leads in total region count (60+ regions globally), which can help with strict data-residency requirements.

### Which One Should You Pick?

* **Choose AWS** if you are building cloud-native or Linux/open-source workloads, want the broadest set of infrastructure services, or are targeting general DevOps roles where AWS is commonly requested.
* **Choose Azure** if your organization already relies on Windows Server, SQL Server, Microsoft 365, or Active Directory, operates a hybrid environment via Azure Arc, or wants tight OpenAI integration.

Explain about the Azure Architecture?
Microsoft Azure’s architecture is built around **two layered hierarchies**: a **physical infrastructure** (where your workloads actually run) and a **logical management infrastructure** (how you organize, govern, secure, and pay for them).

Every resource you create (like a Virtual Machine) sits inside both hierarchies simultaneously—it lives in a **region** (physical) and a **resource group** (logical).

| Hierarchy | Components (Largest → Smallest) | Question It Answers |
| --- | --- | --- |
| **Physical** | Geography → Region (with Availability Zones) → Datacenter | Where does it run? How resilient is it? |
| **Logical** | Management Group → Subscription → Resource Group → Resource | How is it organized, governed, and billed? |

---

### 1. Physical Infrastructure (Hardware & Geography)

* **Datacenters:** Physical facilities containing racks of servers, storage, and networking with dedicated power, cooling, and connectivity. You do not deploy directly to an individual datacenter; Azure abstracts them into zones and regions.
* **Availability Zones (AZs):** Physically separate datacenters within a single region, each with independent power, cooling, and networking. Regions that support zones have at least three of them, connected by high-speed, low-latency fiber networks. You can use them in two main ways:
* **Zonal services:** You pin a resource (like a VM or managed disk) to a specific zone.
* **Zone-redundant services:** Azure automatically replicates the resource or data across multiple zones so a failure in one zone doesn't take it down.


* **Regions:** A set of datacenters deployed within a latency-defined perimeter and connected via a dedicated low-latency network (e.g., *East US*, *West Europe*, *Central India*). Choosing a region determines where your data physically resides for latency and compliance.
* **Region Pairs:** Most Azure regions are paired with another region in the same geography, typically at least 300 miles apart (for example, *North Europe* and *West Europe*). This supports cross-region disaster recovery and updates while keeping data inside the same compliance boundary.
* **Geographies:** Discrete markets (such as the US, Europe, or Asia Pacific) containing two or more regions that respect data-residency and compliance boundaries.

---

### 2. Logical / Management Infrastructure (Governance & Billing)

* **Resources:** Individual manageable items available in Azure—such as a Virtual Machine, storage account, virtual network, or SQL database.
* **Resource Groups:** Logical containers that hold related resources for a solution so you can manage their lifecycle together.
* Every Azure resource must belong to **one** (and only one) resource group.
* If you delete a resource group, all resources inside it are deleted together—useful for cleaning up dev/test environments.


* **Subscriptions:** Logical units of management, billing, and scale (such as *Free Trial*, *Pay-As-You-Go*, or *Azure for Students*). They act as both a **billing boundary** (generating separate invoices/reports) and an **access control boundary** (helpful for separating *Production* from *Dev/Test*).
* **Management Groups:** Containers placed above subscriptions to govern multiple subscriptions at once. Any Azure Policies or Role-Based Access Control (RBAC) permissions applied to a management group automatically cascade down to every subscription and resource inside it. A single directory supports up to 10,000 management groups and up to six levels of hierarchy (excluding the root and subscription levels).

---

### 3. The Control Plane: Azure Resource Manager (ARM)

Behind the scenes, **Azure Resource Manager (ARM)** is the deployment and management layer that ties the logical hierarchy together. Whether you interact with Azure via the web portal, Azure CLI, **Terraform**, or ARM templates, your requests go through ARM, which authenticates your permissions and consistently applies governance policies before creating or updating resources.

Here is a block diagram showing how Azure’s **Logical (Governance) Hierarchy** and **Physical (Infrastructure) Hierarchy** connect together through **Azure Resource Manager (ARM)**.

### 1. Logical Hierarchy (How you organize, govern & bill)

```text
+-------------------------------------------------------------------+
|                   Microsoft Entra ID (Tenant)                     |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
|                    Root Management Group                          |
|  (Policies & RBAC applied here cascade down to everything below)  |
+-------------------------------------------------------------------+
                 |                                 |
                 v                                 v
      +---------------------+           +---------------------+
      |  MG: Production     |           |  MG: Non-Prod / Dev |
      +---------------------+           +---------------------+
                 |                                 |
                 v                                 v
      +---------------------+           +---------------------+
      | Subscription: Prod  |           | Subscription: Test  |
      | (Billing & Access)  |           | (Billing & Access)  |
      +---------------------+           +---------------------+
                 |                                 |
        +--------+--------+                        v
        |                 |             +---------------------+
        v                 v             | RG: rg-app-dev      |
+---------------+ +---------------+     +---------------------+
| RG: rg-web    | | RG: rg-db     |                |
+---------------+ +---------------+                v
        |                 |             +---------------------+
        v                 v             | Resources:          |
  [Virtual Machine] [Azure SQL DB]      | [VM] [VNet] [Disk]  |
  [Virtual Network] [Storage Acct]      +---------------------+

```

---

### 2. The Control Plane (Bridge)

Whenever you deploy or manage a resource via the Azure Portal, CLI, or **Terraform**, the request goes through ARM, which validates your permissions and policies before provisioning it in the physical layer:

```text
  [ Azure Portal ]   [ Azure CLI ]   [ Terraform / ARM Templates ]
          \                |                /
           \               |               /
            v              v              v
      +----------------------------------------+
      |      Azure Resource Manager (ARM)      |
      |  (Auth • RBAC • Azure Policy • Routing)|
      +----------------------------------------+
                           |
                           v

```

---

### 3. Physical Hierarchy (Where workloads actually run)

```text
+-------------------------------------------------------------------------+
|                    Geography (e.g., India / Europe / US)                |
|            (Data Residency & Compliance Boundary)                       |
|                                                                         |
|  +---------------------------------+     +---------------------------+  |
|  | Primary Region (Central India)  |<--->| Paired Region (South India)| |
|  |                                 | DR  | (300+ miles apart)        |  |
|  |  +---------------------------+  |     +---------------------------+  |
|  |  |  Availability Zone 1      |  |                                    |
|  |  |  [Datacenter(s)]          |  |                                    |
|  |  |  (Power • Cooling • Net)  |  |                                    |
|  |  +---------------------------+  |                                    |
|  |                ^                |                                    |
|  |                | Low-Latency    |                                    |
|  |                v Fiber          |                                    |
|  |  +---------------------------+  |                                    |
|  |  |  Availability Zone 2      |  |                                    |
|  |  |  [Datacenter(s)]          |  |                                    |
|  |  |  (Independent Power/Net)  |  |                                    |
|  |  +---------------------------+  |                                    |
|  |                ^                |                                    |
|  |                | Low-Latency    |                                    |
|  |                v Fiber          |                                    |
|  |  +---------------------------+  |                                    |
|  |  |  Availability Zone 3      |  |                                    |
|  |  |  [Datacenter(s)]          |  |                                    |
|  |  |  (Independent Power/Net)  |  |                                    |
|  |  +---------------------------+  |                                    |
|  +---------------------------------+                                    |
+-------------------------------------------------------------------------+

```

### How to Read It

1. **Top-down governance:** Permissions and policies flow downward from **Management Groups → Subscriptions → Resource Groups → Resources**.
2. **Bottom-up resilience:** A single **Resource** (like a VM) belongs to one **Resource Group** logically, while physically running inside a **Datacenter** inside an **Availability Zone** (and optionally replicated across zones or to a **Paired Region** for disaster recovery).

<img width="1110" height="776" alt="image" src="https://github.com/user-attachments/assets/91562a3e-5795-4c2d-aa74-3442d0904c37" />
This whiteboard diagram illustrates the **Microsoft Azure Logical Management Hierarchy** and how governance flows from the top level down to individual cloud resources.

### What Each Layer in the Diagram Represents

1. **Microsoft Entra Tenant (`IAM`)**
* The root identity directory for your organization.


* Manages users, groups, and **IAM** (Identity and Access Management) — controlling *who* can sign in and access your Azure environment.




2. **Management Group (`MG`)**
* Sits directly beneath the Entra Tenant to group and govern multiple subscriptions together.


* Policies and role-based access (RBAC) applied here automatically cascade down to both the `DEV` and `PROD` branches.




3. **Subscriptions (`DEV` & `PROD`)**
* The two branching rounded boxes represent separate **Azure Subscriptions** — one for **Development (`DEV`)** and one for **Production (`PROD`)**.


* Separating them gives you independent billing, cost tracking, quotas, and access boundaries so changes in `DEV` do not affect `PROD`.




4. **Resource Groups (`RG`)**
* Inside each subscription is a **Resource Group (`RG`)** acting as a logical container for related resources that share the same lifecycle.




5. **Individual Resources (`VM`, `VN`, `SA`)**
* Both resource groups contain the same core workload resources:


* **`VM`**: Virtual Machine (compute)
* **`VN`**: Virtual Network / VNet (networking)
* **`SA`**: Storage Account (storage)







### Clean Version of the Flow

```text
  Microsoft Entra Tenant (IAM)
              │
              ▼
    Management Group (MG)
         ┌────┴────┐
         ▼         ▼
   Sub: DEV     Sub: PROD
         │         │
         ▼         ▼
        RG        RG
    ┌───┼───┐ ┌───┼───┐
   VM  VN  SA VM  VN  SA

```

(Note: The curved bracket on the left highlights how the top-level tenant and management group govern everything below them—so setting access or policies at the `MG` level saves you from having to configure them separately on every `DEV` or `PROD` subscription.)

Core Components Created with an Azure VM
When you deploy a single VM in Azure, Azure creates and links several distinct resources inside your Resource Group:

Virtual Machine (Compute): The CPU, RAM, and VM size configuration.

Managed Disks (Storage):

OS Disk: Holds the boot volume and operating system.

Temporary Disk: Local scratch storage (non-persistent across stops/deallocations on supported sizes).

Data Disk(s): Optional persistent disks for application data or databases.

Virtual Network (VNet) & Subnet: The private IP address space where the VM lives.

Network Interface (NIC): Connects the VM to the VNet/Subnet and holds its private IP (and links to the public IP).

Public IP Address (Optional): Allows inbound/outbound internet access (e.g., SSH/RDP).

Network Security Group (NSG): Stateful firewall rules controlling inbound and outbound traffic (e.g., allowing port 22 for SSH, 80/443 for HTTP/HTTPS, or 3389 for RDP).

3. Common Azure VM Sizes (Series)
B-Series (Burstable, e.g., B1s, B2s): Cost-effective for dev/test, low-traffic web servers, and learning (similar to AWS t3/t4g).

D-Series (General Purpose, e.g., D2s_v5): Balanced CPU-to-memory ratio for production web apps and enterprise workloads (similar to AWS m5/m6i).

E-Series (Memory Optimized): High RAM for databases and caching (similar to AWS r5).

F-Series (Compute Optimized): High CPU-to-memory ratio for batch processing and CI/CD build agents (similar to AWS c5).

Pay as you go vs on premisis service with examples?
**Pay-As-You-Go (Cloud)** lets you rent computing resources from a provider (such as AWS, Azure, or Google Cloud) and pay only for what you consume, whereas **On-Premises** means buying, housing, and maintaining your own physical servers and software inside your office or a rented data center.

---

### Side-by-Side Comparison

| Factor | Pay-As-You-Go (Cloud) | On-Premises |
| --- | --- | --- |
| **Cost Model** | **OpEx** (Operational Expense) — low upfront cost; billed by usage (hours, GBs, API calls). | **CapEx** (Capital Expense) — high upfront investment for servers, networking, licenses, and setup. |
| **Ongoing Costs** | Compute hours, storage, bandwidth/egress, and managed service fees. | Electricity, cooling, physical security, hardware refresh (every 3–5 years), and IT staff salaries. |
| **Scalability** | Near-instant auto-scaling up or down as demand changes. | Slow — requires ordering, shipping, racking, and configuring physical hardware. |
| **Control & Custody** | Shared responsibility; configured through provider dashboards/APIs. | Full direct physical and root control over hardware, networks, and data location. |
| **Maintenance** | Provider handles physical hardware, hypervisors, power, and cooling. | Internal team handles every firmware patch, failed drive, OS update, and backup site. |
| **Launch Speed** | Minutes to hours. | Weeks to months (procurement and setup lead time). |

---

### Everyday Analogy

* **Pay-As-You-Go:** Using **electricity from the grid** or booking a **ride-sharing app**—you don't build a power plant or buy a car; you just pay for the exact units or kilometers you use.
* **On-Premises:** Buying your own **diesel generator** or **personal car**—you pay a large amount upfront, handle fuel, repairs, and parking yourself, and it sits idle when you aren't using it (though it is entirely yours).

---

### Real-World IT Examples

#### Pay-As-You-Go Examples

1. **E-Commerce Festival Sale (Spiky Traffic):** An online store gets 5,000 daily visitors normally, but 200,000 visitors during a 3-day sale. On AWS or Azure, it automatically spins up extra Virtual Machines/EC2 instances for those 3 days and terminates them afterward—paying only for the extra hours used.
2. **Dev/Test & CI/CD Environments:** A QA or DevOps team runs automated test servers or **Azure/AWS VMs** only from 9 AM to 6 PM on weekdays, shutting them down (deallocating) at night and on weekends to avoid paying for idle compute.
3. **Startups & New Apps:** A startup launches an app without buying servers upfront, using pay-per-use cloud storage (like **Amazon S3** or **Azure Blob Storage**) and serverless functions (**AWS Lambda** / **Azure Functions**) that charge near zero when traffic is low.

#### On-Premises Examples

1. **Hospitals & Healthcare:** Storing sensitive patient records inside local hospital servers to retain direct control over physical access, data custody, and strict compliance requirements.
2. **Banks & Defense Contractors:** Running core legacy systems or classified workloads on air-gapped, self-owned data centers where data cannot leave a specific facility or jurisdiction.
3. **Factories & Industrial Robotics:** Running manufacturing control systems (SCADA) locally inside the factory floor where ultra-low latency is mandatory and operations cannot stop if an internet connection drops.

---

### Which One Should You Choose?

* **Choose Pay-As-You-Go** when workloads are unpredictable or seasonal, you want to launch fast without upfront hardware costs, or you have a small IT team.
* **Choose On-Premises** when workloads are large, steady, and run at high utilization for 3–5+ years (where amortized hardware can cost less than cloud rentals), or when strict data residency, air-gapping, or ultra-low local latency rules apply.
* **Hybrid (Most Common):** Many organizations combine both—keeping sensitive records or steady baseline workloads on-premises while running customer-facing apps, backups, and traffic spikes in the pay-as-you-go cloud.

Difference between pay as you go and on demand service and on premisis service with realtime examples.
The key distinction is that **Pay-As-You-Go** describes *how you pay*, **On-Demand** describes *how and when you get resources*, and **On-Premises** describes *where the hardware physically lives*.

* **Pay-As-You-Go (PAYG):** A **billing model** where you have no long-term contract and are charged strictly for the exact amount of cloud resources you consume—such as per second, per hour, or per gigabyte.
* **On-Demand Service:** A **provisioning model** where you can spin up servers, storage, or databases automatically the moment you need them—without calling a vendor or waiting for hardware—and shut them down when you're done. On-demand instances typically use pay-as-you-go billing, so the two terms are often used together.
* **On-Premises Service:** A **deployment model** where an organization buys, owns, installs, and maintains its own physical servers and networking equipment inside its own office or private data center.

### Side-by-Side Comparison

| Feature | Pay-As-You-Go (Billing) | On-Demand (Provisioning) | On-Premises (Infrastructure) |
| --- | --- | --- | --- |
| **Core Meaning** | Pay only for what you actually use | Get resources instantly whenever needed | Buy and run your own physical servers |
| **Commitment** | No upfront commitment | No long-term reservation required | High upfront purchase (CapEx) |
| **Time to Launch** | Immediate (once resource runs) | Seconds to minutes | Weeks or months (order, ship, rack) |
| **Who Manages Hardware** | Cloud provider (AWS, Azure, GCP) | Cloud provider (AWS, Azure, GCP) | Your in-house IT team |
| **Best Fit** | Variable, short-term, or unpredictable usage | Spiky traffic, testing, dev/test labs | Steady 24/7 workloads, strict data residency |

### Real-Time Examples

1. **Pay-As-You-Go (like an Electricity Meter)**
* **Everyday analogy:** You don't buy a power plant or commit to a fixed wattage—you turn on the lights or AC and pay the electricity bill only for the units consumed at the end of the month.
* **Cloud example:** Running a serverless function (**AWS Lambda** or **Azure Functions**) or storing files in **Amazon S3**. If your app processes 50 requests today, you pay for 50 requests; if it processes zero tomorrow, you pay nothing for compute.


2. **On-Demand (like Uber / Ola)**
* **Everyday analogy:** Instead of owning a car, you open the app and request a ride only when you need to travel. It arrives in minutes, you use it, and once you're dropped off, you stop paying.
* **Cloud example:** During a **Flipkart Big Billion Days** sale or a **Swiggy** dinner rush, the engineering team automatically launches 50 extra **AWS EC2** or **Azure Virtual Machines** on-demand to handle the spike. Once the rush ends, those servers are terminated so the company stops paying for them. *(In your own learning, launching a `t3.micro` EC2 instance via Terraform for 1 hour to practice and then running `terraform destroy` is on-demand.)*


3. **On-Premises (like Buying Your Own Car or Generator)**
* **Everyday analogy:** You pay full price upfront to buy a car. Even when it sits parked in your garage, you still own it and must pay for insurance, fuel, servicing, and repairs.
* **Enterprise example:** A **bank, hospital, or government defense agency** storing sensitive customer records or core banking systems on physical servers locked inside its own private data center. They buy the racks, hire 24/7 IT administrators, maintain backup generators and cooling, and keep complete physical control over the data to meet strict compliance laws.



### How They Work Together in Practice

* **Pay-As-You-Go** and **On-Demand** are both **cloud** concepts: you request a server **on-demand** (instant availability), and you get billed **pay-as-you-go** (only for the time it ran).
* **On-Premises** is the traditional alternative where you own the hardware outright. Many large companies today use a **hybrid** setup—keeping sensitive core databases **on-premises** while running customer-facing apps **on-demand** in the cloud.


[ Azure Resource Group — logical container around everything below ]

Internet / User
      │
      ▼
Public IP Address  (attached to the NIC or a Load Balancer)
      │
      ▼
VNet  (like AWS VPC)
      │
      ▼
Subnet
      │
      ▼
NSG  (firewall rules — attached to Subnet and/or NIC)
      │
      ▼
Network Interface (NIC)
      │
      ▼
Azure VM  (CPU, RAM, OS)
      │
      ▼
Managed Disks  (OS Disk, Data Disk)

What is the  use of public ip and private ip?
Quick ComparisonFeaturePublic IPPrivate IPScopeGlobal (across the entire internet)Local (inside a home LAN, office, VNet, or VPC)UniquenessUnique worldwideUnique only within its own private networkReachable from Internet?Yes (subject to firewall/NSG rules)NoSecurity ExposureHigher — needs strict NSG/Security Group rulesSafer — isolated from direct external trafficCost in Cloud (Azure/AWS)Usually billed per hour for IPv4Free

Simple Real-Time Example
Think of a corporate office building:

The Public IP is the building's main street address / reception phone number—anyone from the outside world uses it to reach the company.

The Private IP is an internal desk extension number (like ext. 204)—employees inside the building use it to call each other directly without going through the public phone network.

Azure VM Architecture
n Azure Virtual Machine (VM) is not a single standalone resource—when you deploy one, Azure actually provisions a collection of connected compute, networking, and storage resources inside a Resource Group.

Block Diagram of Azure VM Architecture

+-------------------------------------------------------------------------+
|                       Resource Group (Logical Container)                |
|                                                                         |
|   Internet / User                                                       |
|          │                                                              |
|          ▼                                                              |
|   [ Public IP Address ]  (optional; for external access)                |
|          │                                                              |
|          ▼                                                              |
|   +-----------------------------------------------------------------+   |
|   |  Virtual Network (VNet)   [e.g., 10.0.0.0/16]  (like AWS VPC)   |   |
|   |                                                                 |   |
|   |   +---------------------------------------------------------+   |   |
|   |   |  Subnet   [e.g., 10.0.1.0/24]                           |   |   |
|   |   |  ◄── [ NSG: Subnet-level Firewall Rules ]               |   |   |
|   |   |                                                         |   |   |
|   |   |   +-------------------------------------------------+   |   |   |
|   |   |   |  Network Interface (NIC)                        |   |   |   |
|   |   |   |  • Private IP (e.g., 10.0.1.4)                  |   |   |   |
|   |   |   |  • Public IP reference (if assigned)            |   |   |   |
|   |   |   |  ◄── [ NSG: NIC-level Firewall Rules (optional)]|   |   |   |
|   |   |   +-----------------------+-------------------------+   |   |   |
|   |   |                           │                             |   |   |
|   |   |                           ▼                             |   |   |
|   |   |   +-------------------------------------------------+   |   |   |
|   |   |   |  Azure Virtual Machine (Compute)                |   |   |   |
|   |   |   |  • vCPUs, RAM, VM Size (e.g., Standard_B2s)     |   |   |   |
|   |   |   |  • OS Image (Ubuntu / Windows Server / RHEL)    |   |   |   |
|   |   |   +--------+---------------+---------------+--------+   |   |   |
|   |   |            │               │               │            |   |   |
|   |   |            ▼               ▼               ▼            |   |   |
|   |   |      [ OS Disk ]     [ Data Disk(s) ]  [ Temp Disk ]*   |   |   |
|   |   |     (Persistent)      (Persistent)    (Non-persistent)  |   |   |
|   |   +---------------------------------------------------------+   |   |
|   +-----------------------------------------------------------------+   |
|                                                                         |
|   [ Diagnostics Storage Account ] (optional; boot logs & screenshots)   |
+-------------------------------------------------------------------------+
* Included on some VM sizes only; newer VM series often omit a local temp disk.

Layer,Component,Purpose,AWS Equivalent
Governance,Resource Group,"Logical container holding the VM and all its related resources so you can manage, monitor, or delete them together.",Tags / CloudFormation Stack
Compute,Virtual Machine,"The virtualized server defined by a VM Size (CPU, RAM, disk throughput) and an OS Image (Linux or Windows).",EC2 Instance + AMI
Networking,Virtual Network (VNet),Isolated private network space in Azure where your resources communicate securely.,VPC
Networking,Subnet,"A smaller IP range carved out inside a VNet to segment workloads (e.g., web tier vs. database tier).",Subnet
Networking,Network Interface (NIC),Connects the VM to a subnet and holds its Private IP (and references the Public IP if one is attached).,Elastic Network Interface (ENI)
Networking,Public IP Address,Enables inbound/outbound communication with the internet (usually billed hourly for IPv4).,Elastic IP / Public IP
Security,Network Security Group (NSG),"Stateful firewall containing inbound/outbound Allow or Deny rules (by port, protocol, and IP). Can be attached to the Subnet, the NIC, or both.",Security Group
Storage,OS Disk,Persistent Azure Managed Disk holding the operating system (mounted as / on Linux or C: on Windows).,Root EBS Volume
Storage,Data Disk(s),"Additional persistent Managed Disks you attach for application files, logs, or databases.",Additional EBS Volumes
Storage,Temporary Disk,"Local, ephemeral SSD attached directly to the physical host (for swap/scratch data). Data is lost if the VM is deallocated or moved.",EC2 Instance Store

How Traffic Flows (Example: SSH to a Linux VM)
You run ssh azureuser@<Public-IP> from your laptop.

The request enters Azure via the Public IP associated with the VM’s NIC.

Azure checks the Subnet NSG rules (if present) for TCP port 22.

If allowed, Azure checks the NIC NSG rules (if present) for TCP port 22.

If both allow it, the packet reaches the VM, authenticates via your SSH key or password, and opens your session.

(Tip: Just like deleting an AWS VPC requires cleaning up dependencies, when you delete an Azure VM from the portal, its NIC, Public IP, and Managed Disks are not always deleted automatically unless you enabled "Delete with VM"—putting everything in a single Resource Group lets you clean up the whole lab in one step.)


All six major Azure VM categories and their primary series letters right. Here is a quick breakdown with a bit of extra detail to help them stick (and for interviews):
Category,Series,Primary Focus,Typical Use Cases
General Purpose,"B, D (also A)",Balanced CPU-to-memory ratio,"B-series (burstable): Dev/test, low-traffic web servers, small databases (uses CPU credits). D-series: Production web/app servers, enterprise apps, e-commerce."
Compute Optimized,F,High CPU-to-memory ratio,"Batch processing, web servers with heavy compute, network appliances, build servers."
Memory Optimized,"E, M",High memory-to-CPU ratio,"E-series: Relational databases, in-memory caches, analytics. M-series: Ultra-large in-memory databases (like SAP HANA) and data warehouses."
Storage Optimized,L,High disk throughput & IO (local NVMe),"Big data, SQL/NoSQL databases (Cassandra, MongoDB), data warehousing, large transactional DBs."
GPU Optimized,N,Specialized single or multiple GPUs,"AI/ML model training & inference, deep learning, 3D rendering, video editing, visualization."
High Performance Computing (HPC),H,Fastest CPUs & high-throughput networking,"Scientific simulations, fluid dynamics, weather modeling, finite element analysis, risk analysis."

(Note: Azure also groups A-series under General Purpose for older/entry-level workloads, though B-series is usually preferred now for cheap dev/test labs.)

Easy Way to Remember the Letters
B = Burstable (saves money when idle)

D = Default / Daily general-purpose workhorse

F = Fast CPU (Compute)

E / M = Memory (E for everyday/medium-large, M for Massive)

L = Large / Local storage (NVMe)

N = NVIDIA / GPU

H = High Performance Computing (HPC)

**Supported Workloads**

* **DevOps:** Jenkins, Ansible, Docker *(also commonly Terraform, Git/GitHub Actions, Kubernetes)*
* **Monitoring:** Prometheus, Grafana *(plus Azure-native Azure Monitor)*



**Supported Operating Systems**

* **Linux** (Ubuntu, Red Hat/RHEL, CentOS, Debian, SUSE, AlmaLinux)
* **Windows** (Windows Server 2019/2022/2025, Windows 11)



**Ways to Deploy Azure Virtual Machines**

1. **Azure Portal** — GUI/web-based, best for learning and quick manual setups.
2. **Azure CLI (`az`)** — Cross-platform command-line tool (great in Bash/WSL).
3. **Azure PowerShell** — Command-line/scripting tool favored by Windows and Microsoft-stack admins.
4. **ARM Templates / Bicep** — Azure-native Infrastructure as Code (IaC).
5. **Terraform** — Multi-cloud IaC (since you're already using it with AWS, it uses the same workflow for Azure).
6. **Azure SDKs / REST API** — Programmatic deployment via Python, Java, Go, or .NET.

*(Quick note: In real-world DevOps teams, **Terraform**, **Bicep**, and **Azure CLI** are the most commonly used for automated, repeatable VM deployments.)*

Let us Create a Virtual Machine(VM)
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/e767971c-1ee5-4f83-acdb-24b9670a7a9a" />
<img width="1917" height="1099" alt="image" src="https://github.com/user-attachments/assets/7e663ac5-2018-442f-8919-0c370dde9b9d" />
click on continue to create vm button
<img width="1917" height="1091" alt="image" src="https://github.com/user-attachments/assets/7a258b64-36ff-48c6-a99b-476fbb1c4a8a" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/55218e39-0722-43d6-87e1-4e6e4673f264" />
<img width="1917" height="1106" alt="image" src="https://github.com/user-attachments/assets/1fd7ae0e-3506-4121-ab67-629409159b55" />
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/cacaaf18-536a-4185-a649-f25d8cee01fb" />
<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/760d6bdd-82a0-4a50-972e-5487cd85668a" />
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/189b5c37-2840-4d82-85b9-701ab384980d" />
<img width="1919" height="1077" alt="image" src="https://github.com/user-attachments/assets/44e1ddfe-02c4-4ac4-9123-ded03acb4d04" />
click on create button
<img width="1917" height="1107" alt="image" src="https://github.com/user-attachments/assets/64378dff-2c6f-4e94-ace5-a16a4cfadeb3" />
click on Download private key and create resource button   - private click will be downloaded.
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/cca7e7ea-27a0-4513-9789-7f1e5c483a2b" />
private key is downloaded and vm creation in progress
<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/4a3a0e8d-efb5-4128-b63a-56232f1dc5e8" />
click on go to resource option now
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/1b9c988a-8775-4dee-b54c-0216733642d8" />

Connect to the vm 
open command prompt and run the wsl command > you will switch to ubuntu
now run the below commands 
mkdir -p ~/.ssh
cp LinuxVM_key.pem ~/.ssh/
chmod 400 ~/.ssh/LinuxVM_key.pem
ssh -i ~/.ssh/LinuxVM_key.pem azureuser@20.219.95.145
<img width="1120" height="1149" alt="image" src="https://github.com/user-attachments/assets/d9354921-f740-4306-9f5c-a73a5f91e082" />
now we are connected to the vm sucessfully.

now update the packages using the command 
sudo apt update
<img width="1096" height="182" alt="image" src="https://github.com/user-attachments/assets/f31065e6-dd33-4deb-9187-25643cd2ad67" />

now install the nginx using the command
sudo apt install nginx -y
<img width="972" height="235" alt="image" src="https://github.com/user-attachments/assets/2e681fbc-9937-450b-a00d-60d916689a14" />
installed the nginx sucessfully.

now start the nginx using the command
sudo systemctl start nginx
<img width="935" height="87" alt="image" src="https://github.com/user-attachments/assets/e82993ff-01c9-4f83-8ab7-a21108a0f400" />

enable the nginx service and check the status
sudo systemctl enable nginx
sudo systemctl status nginx
<img width="1457" height="517" alt="image" src="https://github.com/user-attachments/assets/2d87285b-a952-4ab0-a4c1-aee610879b21" />

now create the custom page using the command
echo "<h1>Welcome to Azure Cloud</h1>
<p>My first Azure Virtual Machine</p>" \
| sudo tee /var/www/html/index.html
<img width="791" height="197" alt="image" src="https://github.com/user-attachments/assets/1262f698-95a1-43aa-8e53-5f8ea23efc8d" />

click on Networking
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/1af9ec37-34e7-417e-a5a6-814cf74a5dab" />
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/6bd037b0-b53a-4ddd-8593-2a408c67e257" />
click on Create port rule button and select the inbound port rule.
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/3f464fb5-f5ea-49fd-8f32-941cfb0abf4e" />
<img width="1917" height="1096" alt="image" src="https://github.com/user-attachments/assets/24c827ed-5f71-4664-9b9b-d181769054d3" />
click on Add rule button now.
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/2292a210-415f-4663-ad23-6d631805d17e" />
rule is created.

now copy the public ip address and check in browser
public ip - 20.219.95.145
<img width="785" height="372" alt="image" src="https://github.com/user-attachments/assets/89cdf3a5-34ed-445e-8895-46bb7dfead49" />


Azure Storage Accounts
<img width="657" height="411" alt="image" src="https://github.com/user-attachments/assets/f0c2b85d-f35a-4c3d-aa9b-f1880c286387" />

### 1. Types of Azure Storage Services

Your mappings to AWS are all solid:

* **Blob Storage** — Unstructured data (images, videos, logs, backups) → **AWS S3**
* **Azure Files** — Managed network file shares (SMB/NFS) → **AWS EFS**
* **Queue Storage** — Simple message queuing for decoupled apps → **AWS SQS**
* **Table Storage** — NoSQL key-value / structured non-relational data → **AWS DynamoDB** *(for globally distributed multi-model NoSQL, Azure also offers **Cosmos DB**)*



---

### 2. Performance Tiers *(filling in your blank lines)*

* **Standard (General-purpose v2 / GPv2):** Lower cost, backed by HDD/standard storage, and recommended for most workloads (blobs, files, queues, tables).
* **Premium:** Backed by **SSDs** for low, consistent latency and high transaction rates/IOPS—ideal for high-performance databases, heavy I/O file shares, and low-latency workloads.



---

### 3. Access Tiers: Azure Blob Storage vs. AWS S3

Your comparison is on track—just note that **Archive** is an **offline** tier requiring rehydration before reading.

| Azure Tier | AWS S3 Equivalent | Access Pattern | Min. Retention* | Availability |
| --- | --- | --- | --- | --- |
| **Hot** | S3 Standard | Frequently accessed or modified data | None | Online (instant) |
| **Cool** | S3 Standard-IA | Infrequently accessed data | 30 days | Online (instant) |
| **Cold** | S3 Glacier Instant Retrieval | Rarely accessed data that still needs fast reads | 90 days | Online (instant) |
| **Archive** | S3 Glacier Flexible / Deep Archive | Long-term archival with flexible latency | 180 days | Offline (rehydration takes hours) |

**Deleting or moving data before the minimum retention window triggers a prorated early deletion charge.*

*(Note: Azure also offers a **Smart tier** on supported GPv2 accounts, which automatically moves blobs between Hot, Cool, and Cold based on usage patterns without retrieval or early deletion fees.)*

<img width="727" height="165" alt="image" src="https://github.com/user-attachments/assets/63ac5067-dcfb-40fd-bc2e-9479a66ee64a" />
You have all four core Azure Storage redundancy options, their copy counts, and the failure scope each one protects against.

A few small details (like **sync vs. async** replication, **durability nines**, and **read-access variants**) will make your notes complete for interviews and AZ-104:

### Cleaned-Up Notes & Comparison

| Option | Primary Region | Secondary Region | Total Copies | Durability (per year) | Protects Against |
| --- | --- | --- | --- | --- | --- |
| **LRS** (Locally Redundant Storage) | 3 synchronous copies within 1 datacenter/location | None | 3 | 99.999999999% (11 9s) | Local hardware / server rack / drive failures |
| **ZRS** (Zone-Redundant Storage) | 3 synchronous copies across 3+ Availability Zones | None | 3 | 99.9999999999% (12 9s) | Entire datacenter / Availability Zone failure |
| **GRS** (Geo-Redundant Storage) | LRS (3 synchronous copies) | LRS (3 copies, replicated asynchronously) | 6 | 99.99999999999999% (16 9s) | Full regional disaster |
| **GZRS** (Geo-Zone-Redundant Storage) | ZRS (3 synchronous copies across 3+ AZs) | LRS (3 copies, replicated asynchronously) | 6 | 99.99999999999999% (16 9s) | Zone failure **and** regional disaster |

### Key Details to Add to Your Notes

* **Minor typo:** `DISATER` → **`DISASTER`**.


* **RA-GRS & RA-GZRS (Read-Access variants):** By default, the secondary region in **GRS** and **GZRS** cannot be read until a failover occurs. If your app needs read access to the secondary region before a failover, use **RA-GRS** or **RA-GZRS**.
* **Archive tier caveat:** The **Archive** access tier in Blob Storage is supported for LRS, GRS, and RA-GRS, but **not** for ZRS, GZRS, or RA-GZRS accounts.

For a quick walkthrough of how to choose between these options in real-world and exam scenarios, check out [Azure Storage Redundancy Options: LRS, ZRS, GRS or GZRS?](https://www.youtube.com/watch?v=bcOMJARj354). This video compares the four redundancy models side by side from an AZ-104 perspective, reinforcing the concepts in your notes.

Examples :
Here is a real-world example for each Azure Storage redundancy option based on how critical the data is and what kind of outage you want to survive:

* **LRS (Locally Redundant Storage)** — *Dev/test environments & regenerable data*
* **Example:** Temporary build artifacts, test logs, or a **non-production QA/Dev environment** where files can easily be recreated or re-uploaded if lost. It keeps 3 copies in a single datacenter, making it the lowest-cost option.


* **ZRS (Zone-Redundant Storage)** — *Single-region production apps*
* **Example:** Product images, user uploads, or static assets for a **live e-commerce website** serving one region. Because data is copied synchronously across 3 availability zones, if a power or cooling failure takes down one datacenter, the website stays online with no manual failover.


* **GRS (Geo-Redundant Storage)** — *Disaster recovery & compliance backups*
* **Example:** **Financial transaction logs, medical records, or legal/audit archives** that must survive a regional disaster (like a flood or earthquake) and meet compliance rules requiring off-site backups. It stores 3 copies in your primary region (LRS) and asynchronously replicates 3 copies to a secondary region hundreds of miles away. *(Use **RA-GRS** if you also need read-only access to those files in the secondary region before a failover happens.)*


* **GZRS (Geo-Zone-Redundant Storage)** — *Mission-critical enterprise workloads*
* **Example:** A **core banking portal, hospital patient system, or high-traffic global platform** where downtime is unacceptable. It combines ZRS in the primary region (surviving a zone outage seamlessly) with GRS replication to a secondary region (surviving a full regional outage). *(Use **RA-GZRS** if users or apps also need immediate read access from the secondary region during a primary-region outage.)*



For a deeper visual comparison of how these replication strategies behave during failures, watch [Azure Storage Redundancy Explained (LRS vs ZRS vs GRS vs RA-GZRS)](https://www.youtube.com/watch?v=IRlw8oAFkxM). This video walks through the practical differences between each redundancy tier so you can match them cleanly to real-world scenarios.

Creation Of Storage Account(equavalent to S3 of AWS)
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/5b313ac8-56c9-4f35-a69d-2f433e57b8fd" />
<img width="1917" height="1086" alt="image" src="https://github.com/user-attachments/assets/29392e7f-fa5b-482a-9cf0-9d0a16575996" />
<img width="1917" height="1083" alt="image" src="https://github.com/user-attachments/assets/166c30f3-5c3e-402b-b28c-dc32f231e8d4" />
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/916d0d52-d4d1-4ab5-9b34-cd7ef37564f9" />
click on Create button now.
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/898fdd6c-1e54-49b0-b3c7-484c5b2a0c3c" />
click on go to resource button now.
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/de18404a-91e6-4da2-9cd4-fb0a9ba19680" />

upload the object 
<img width="1917" height="1095" alt="image" src="https://github.com/user-attachments/assets/7afd25a1-1cb3-4d8e-a6ad-5be397f2149a" />
click on Upload button.
give the name as image and upload the image
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/1310e6d3-df3e-4f55-a397-f3a3897a3b9c" />
click on Upload button now.
<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/18b6ed0b-89af-41ff-a027-281b60d5e61f" />
we can view the uploaded image.

Option 1: Make the Image Publicly Accessible (2 steps)Enable it on the Storage Account:Go back to your myfirststorageblob storage account overview.In the left menu, expand Settings → Configuration (or click the Disabled link next to Blob anonymous access on the Overview page).Toggle Allow Blob anonymous access to Enabled and click Save.Change the Container Access Level:Go back into your image container.   Click Change access level in the top toolbar.   Select Blob (anonymous read access for blobs only) and click OK.Now refresh your image URL in the browser—it will load immediately.

Option 2: Use a SAS URL (Safer — keeps the account private)If you don't want to make the storage account public:In your image container, click the ... menu on the far right of istockphoto-2015825825-612x612.jpg (or click the file name).   Select Generate SAS.Leave Read permission checked, keep the expiry time as needed, and click Generate SAS token and URL.Copy the Blob SAS URL and open it in your browser.

follow the option 2
<img width="1918" height="1095" alt="image" src="https://github.com/user-attachments/assets/9c299d7d-399d-4309-ad93-660c8b4bfac9" />
<img width="1637" height="927" alt="image" src="https://github.com/user-attachments/assets/7261e187-c4f5-42c1-8ce2-49d9c7933238" />


Two key Azure VM operations: **Azure Backup & Recovery** and **VM Billing States**. Here is a cleaned-up version with the missing third billing state (`Stopped (deallocated)`) filled in so it's complete.

### 1. Azure Backup & Recovery

* **Azure Backup:** Uses a **Recovery Services vault** to take scheduled snapshots of your VM (OS disk + data disks) so you can restore the entire VM, create a new VM from a backup, or recover individual files.
* **Backup Policies (Retention):** Your note (`30 days, 365`, `31 — 1st`) refers to **retention rules**—for example, keeping **daily** recovery points for **30 days** (so the backup from day 31 rolls off once the 1st of the next cycle expires/overwrites it) and **monthly/yearly** recovery points for up to **365 days** (or longer for compliance).
* **Backup Now & Restore:** After enabling backup on a VM, you can trigger an immediate manual snapshot (**Backup now**) instead of waiting for the scheduled time, then use **Restore VM** to roll back if something breaks.

### 2. Azure VM States & Billing

Your notes list two states that **still bill you for compute**—the key missing state is **`Stopped (deallocated)`**:

| VM State | Compute (CPU/RAM) Billed? | Storage / OS Disk Billed? | Public IP / Networking | How to Enter |
| --- | --- | --- | --- | --- |
| **Running** | **Yes** | Yes | Retained | Start the VM |
| **Stopped (allocated)** | **Yes** *(compute reserved)* | Yes | Retained | Shut down from *inside* the OS (e.g., `sudo shutdown` in Linux) |
| **Stopped (deallocated)** | **No** | Yes | Dynamic IPs released; Static IPs retained & may be billed | Click **Stop** in the Azure Portal or run `az vm deallocate` |

*(Key takeaway: When you finish practicing on your Linux VM, always click **Stop** in the **Azure Portal** so it moves to **`Stopped (deallocated)`**—running `sudo poweroff` inside SSH leaves it in `Stopped (allocated)`, where Azure generally keeps billing for the reserved CPU and RAM.)*



<img width="552" height="662" alt="image" src="https://github.com/user-attachments/assets/a805c48b-4040-4df3-b0bd-449c59e417ba" />
Here is a clean breakdown of the **Infrastructure as Code (IaC)** notes from your screenshot, including the cut-off point at the bottom:

### 1. What is IaC?

Instead of manually logging into the **AWS Console** or **Azure Portal** to click through menus and create Virtual Machines (VMs) or other services, you write **code/templates** to define and provision them automatically.

### 2. Templates (Inputs)

Your IaC file acts as a reusable blueprint where you define the required parameters:

* **OS** (e.g., Ubuntu, Amazon Linux, Windows)
* **Storage** (disk size and type)
* **RAM / Compute size** (e.g., `t3.micro` in AWS, `B1s` in Azure)
* **Name** (server/resource name)
* **Networking** (e.g., Virtual Network in Azure = VPC in AWS)

### 3. Manual vs. IaC Speed & Scale

* **Manual (Portal):** If creating 1 VM takes ~5 minutes, creating **20 VMs** manually takes **50–100 minutes** (and increases the risk of human error).
* **With IaC:** You simply set the count (e.g., `count = 20`) in **1 code file**. Running it triggers the provisioning of all 20 VMs in parallel almost instantly (the code execution/API dispatch happens in milliseconds to seconds, though the cloud provider still takes a short time to boot the VMs).

### 4. Environments (Staging vs. Production)

With the exact same code template, you can reliably spin up identical environments—such as **Staging** (for testing) and **Production** (for live users)—just by changing a few input variables.

### 5. IaC + Git (`vers...` → Version Control)

The cut-off line at the bottom (`IAC -- GIT - vers`) refers to **Version Control**:

* Because your infrastructure is just code, you can store it in **Git** (e.g., GitHub).
* This lets you track every change, see who modified what, roll back if something breaks, and collaborate easily across teams.

<img width="436" height="373" alt="image" src="https://github.com/user-attachments/assets/eed58c12-5e37-4c17-b46b-d2020bfb01d2" />
Here is a clean breakdown of the **IaC tools and Azure Resource Manager (ARM)** notes from your second screenshot:

### 1. How IaC Works in Azure

* **IaC → Azure Resource Manager (ARM) → Resources**
* When you run an IaC template against Azure, **Azure Resource Manager (ARM)** acts as the deployment and management layer that receives your code and creates or updates the actual cloud resources.


* **The shorthand resources listed:**
* **`vm`** = Virtual Machine
* **`sa`** = Storage Account
* **`vn`** = Virtual Network (VNet)

### 2. Popular IaC Tools & Languages

| Tool | Cloud Provider | Language / Format | Key Notes |
| --- | --- | --- | --- |
| **Terraform** | Multi-cloud (AWS, Azure, GCP, etc.) | **HCL** (HashiCorp Configuration Language) | Cloud-agnostic; same workflow across providers |
| **CloudFormation** | **AWS** only | **JSON / YAML** | Native AWS IaC service |
| **ARM Templates** | **Azure** only | **JSON** | Native Azure format; verbose and harder to read at scale |
| **Azure Bicep** | **Azure** only | **Bicep** (domain-specific language) | Cleaner, simpler syntax that compiles down to ARM JSON under the hood

<img width="428" height="721" alt="image" src="https://github.com/user-attachments/assets/c46a6f46-ac18-4c60-b1f3-fed04eb536b4" />
Here is a complete breakdown of the **ARM Template** concepts, explained with real-time cloud examples:

### 1. Structure of an ARM Template

An ARM template is a JSON file divided into six core sections:

* **Schema (`$schema`):** The URL that defines the JSON rules and version of the template language so Azure knows how to read it.
* *Real-time example:* Like choosing the correct tax form version for the current year before filling it out.


* **Content Version (`contentVersion`):** Your own version number for tracking template updates.
* *Real-time example:* `1.0.0.0` for the initial deployment, bumped to `1.1.0.0` when you add a new storage account.


* **Parameters (Inputs):** Values you pass *at deployment time* so the same template works in different environments.
* *Real-time example:* Passing `environmentName = "staging"` vs. `"prod"`, or setting the VM admin username.


* **Variables (Reusable values):** Fixed or calculated values used multiple times inside the template to avoid repetition.
* *Real-time example:* As noted in your screenshot (`20 === variable = type of vm == b series`), if you are deploying **20 VMs** and set a variable `vmSize = "Standard_B2s"`, changing that one variable updates all 20 VMs at once (just like changing `instance_type` from `t3.micro` to `t3.small` in AWS).


* **Resources:** The actual Azure services you want to create—such as **VM** (Virtual Machine), **SA** (Storage Account), and **VN** (Virtual Network).
* **Outputs:** Useful information Azure returns *after* the deployment finishes.
* *Real-time example:* Printing the newly created VM's **Public IP address** or the Storage Account's **Blob endpoint URL** so you can connect immediately without hunting through the Portal.


### 2. Core ARM Template Concepts

* **Declarative:** You describe *what* the final infrastructure should look like, not the step-by-step instructions to build it.
* *Real-time example:* You tell Azure, *"I want 1 Ubuntu VM with a 30 GB disk."* Azure figures out the exact API calls required to create it.


* **Idempotency:** Running the exact same template multiple times produces the exact same end result without creating duplicates or breaking anything.
* *Real-time example:* You deploy a template creating 1 Storage Account named `myfirststorageblob`. If you run that exact same template a second time, Azure checks, sees it already exists with the same settings, and leaves it untouched rather than creating a second one.


* **Dependencies (`dependsOn`):** Defines the order in which resources must be created.
* *Real-time example:* A **VM** cannot be created until its **Virtual Network (VNet)** and Network Interface exist first. Setting a dependency tells Azure: *"Build the VNet first, then attach the VM."*


* **Validation:** Checking your template syntax and input parameters *before* creating anything to catch errors early.
* *Real-time example:* Catching a typo in a VM size name or a storage account name that contains invalid uppercase letters before Azure wastes time starting a deployment.


* **What-If:** A dry-run preview showing exactly what will be **created, updated, or deleted** if you run the template.
* *Real-time example:* Before pushing a change to Production, you run a `what-if` check and see: *"1 VM will be updated, 0 deleted"*—so you don't accidentally wipe out live servers.


* **Incremental Deployment (vs. Complete):**
* **Incremental (default):** Adds new resources or updates existing ones defined in your template, while **leaving unrelated resources untouched** in the Resource Group.
* **Complete:** Deletes any existing resources in the Resource Group that are *not* listed in your template.
* *Real-time example:* If your Resource Group already has a live database and you deploy a template containing only a new VM using **Incremental mode**, Azure adds the VM and keeps your database safe.


### 3. The `sana — chitti (configuration)` Analogy

This is a reference to the movie *Enthiran (Robot)* to explain **configuration** simply:

* **Sana** (the user/engineer) gives the high-level requirement/input—just like your **parameters** and **template**.
* **Chitti** (the robot/Azure Resource Manager) receives that exact configuration and executes the work automatically and consistently without manual effort.

<img width="766" height="213" alt="image" src="https://github.com/user-attachments/assets/edcc1b39-5bf8-4557-9d10-dfd8549fa0cb" />

### 1. The Mobile Phone Analogy

* **Infrastructure as Code (IaC) = Buying the mobile phone**
* Focuses on **provisioning/creating** the underlying cloud infrastructure from scratch—like a **VM** (Virtual Machine) or **SA** (Storage Account).


* **Configuration Management = Setting up the mobile phone**
* Focuses on **configuring what goes inside** that existing machine—such as installing apps (like **WhatsApp** in the analogy, or **Nginx** on a server) and customizing **settings, themes, and wallpapers**.

### 2. Side-by-Side Comparison

| Feature | Infrastructure as Code (IaC) | Configuration Management |
| --- | --- | --- |
| **Main Goal** | Create, update, or delete infrastructure | Install software, manage OS settings, and keep servers consistent |
| **Mobile Analogy** | Buying the phone | Installing WhatsApp, changing theme/wallpaper |
| **Cloud Example** | Creating a VM, Storage Account (`SA`), and Virtual Network (`VNet`) | Installing **Nginx**, opening firewall ports, updating config files inside the VM |
| **Common Tools** | Terraform, ARM Templates, Azure Bicep, AWS CloudFormation | **Azure Machine Configuration**, Ansible, Chef, Puppet |

### 3. How They Work Together in Real Time

1. **Step 1 (IaC):** You run **Terraform** or an **ARM Template** to create 20 empty Ubuntu VMs and a Storage Account.
2. **Step 2 (Configuration Management):** You run **Ansible** or **Azure Machine Configuration** on those 20 VMs to install **Nginx**, apply security settings, and deploy your application files so all 20 servers are configured identically.

Would you like a quick comparison of **Terraform vs. Ansible** interview questions since these two are frequently asked together?

Here are the most common **Terraform vs. Ansible** interview questions with crisp, real-time answers you can use in DevOps interviews:

### 1. What is the main difference between Terraform and Ansible?

* **Terraform** is an **Infrastructure as Code (IaC)** tool used to **provision** (create, modify, destroy) cloud infrastructure like VPCs, VMs, load balancers, and storage accounts.
* **Ansible** is a **Configuration Management** tool used to **configure** what runs *inside* those servers—installing packages (like Nginx or Java), copying config files, creating users, and starting services.

### 2. Are Terraform and Ansible declarative or procedural?

* **Terraform is declarative:** You define *what* the final state should be (e.g., "I want 3 EC2 instances"), and Terraform figures out how to achieve it.
* **Ansible is mostly procedural (imperative):** You write step-by-step tasks in order (e.g., "1. Update apt, 2. Install Nginx, 3. Start Nginx"), though individual Ansible modules behave declaratively (if Nginx is already installed, it skips the step).

### 3. Does Ansible maintain a state file like Terraform?

* **Terraform** maintains a **state file (`terraform.tfstate`)** that tracks every resource it manages. It compares your code, the state file, and the real cloud environment to detect drift.
* **Ansible** has **no state file**. Every time you run a playbook, it connects directly to the target servers (usually over SSH), checks their current condition, and applies any missing tasks.

### 4. What does "mutable" vs. "immutable" infrastructure mean here?

* **Terraform favors immutable infrastructure:** If you change a core configuration (like a VM's AMI/OS image), Terraform typically **destroys the old VM and creates a brand-new one**.
* **Ansible favors mutable infrastructure:** It connects to the **existing running VM** and updates packages or config files in place.

### 5. Can you use Terraform and Ansible together? (Real-time workflow)

Yes—this is standard in production pipelines:

1. **Terraform** runs first to create the **VPC, subnets, security groups, and 5 EC2/Azure VMs**, and outputs their IP addresses.
2. **Ansible** takes those IP addresses as its inventory, SSHes into all 5 VMs, **installs Docker/Nginx, applies security hardening, and deploys the application**.

### 6. Why not just use Terraform for everything (or Ansible for everything)?

* Terraform *can* run shell scripts (`remote-exec` provisioner), but it is poor at ongoing configuration updates, patching, and complex app deployments.
* Ansible *has* cloud modules (e.g., `amazon.aws.ec2_instance`), but without a state file, tracking deletions, dependencies, and large-scale cloud lifecycle changes is much harder and error-prone than in Terraform.


### Quick Summary Table for Revision

| Feature | Terraform | Ansible |
| --- | --- | --- |
| **Category** | IaC / Provisioning | Configuration Management |
| **Language** | HCL | YAML |
| **State Management** | Stateful (`terraform.tfstate`) | Stateless |
| **Approach** | Declarative | Procedural (with idempotent modules) |
| **Infrastructure Style** | Immutable | Mutable |
| **Typical First Step** | Creates the VM, VPC, S3/Blob | Installs Nginx, Docker, app configs |


Template
what is template , explain with realtime example?
A **template** is a reusable, pre-formatted blueprint that defines the structure of something once, leaving placeholders (parameters/variables) for the details that change each time you use it.

### 1. Everyday Real-Time Example: A Resume or Offer Letter

Think of a company HR team sending out **50 job offer letters**.

* They don’t rewrite the entire legal document 50 times from scratch.
* They use one **template** where the company policies, logo, and formatting stay fixed, and only the placeholders—`[Candidate Name]`, `[Role]`, `[Salary]`, `[Joining Date]`—change for each person.

### 2. Cloud / IaC Real-Time Example: Your Azure ARM Template

In the screenshot you just shared, that JSON file is an **ARM template** for creating an Azure Storage Account:

* **Fixed structure (the blueprint):** Always creates a Storage Account with valid length rules (`minLength: 3`, `maxLength: 24`) and approved redundancy options (`Standard_LRS`, `Standard_GRS`, `Standard_ZRS`).
* **Placeholders (the `parameters`):** Only `storageAccountName`, `location`, and `storageAccountType` change when you deploy it.



**How a team uses it in real life:**

1. **Dev environment:** Deploy the template with `storageAccountName = "mydevstorage01"` and `storageAccountType = "Standard_LRS"` (cheaper, local redundancy).
2. **Prod environment:** Reuse the **exact same template** with `storageAccountName = "myprodstorage01"` and `storageAccountType = "Standard_GRS"` (higher durability, geo-redundant).

### Why Templates Matter

* **Speed:** Create 1 or 50 resources in minutes without clicking through the Azure Portal or AWS Console repeatedly.
* **Consistency:** Dev, Staging, and Production follow the exact same rules and layout.
* **Fewer Errors:** Guardrails like `minLength`, `maxLength`, and `allowedValues` catch typos before anything is deployed.

Would you like to see how that exact **Storage Account template** looks in **Terraform** or **Azure Bicep** compared to ARM JSON?

In Azure Home > search for the deploy > click on deploy custom template.
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/a6dbdcbf-3858-4d4a-8c17-79bc7daba95c" />
<img width="1917" height="947" alt="image" src="https://github.com/user-attachments/assets/f9cc8825-07a3-43ed-96d3-87d422a1495a" />
click on Build your own template in the editor.
<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/c2944dab-509a-4e2d-aa07-55288cd1a128" />
remove the old json file and paste the json file below
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountName": {
      "type": "string",
      "minLength": 3,
      "maxLength": 24
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    },
    "storageAccountType": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": [
        "Standard_LRS",
        "Standard_GRS",
        "Standard_ZRS"
      ]
    }
  },
  "variables": {},
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2025-06-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[parameters('storageAccountType')]"
      },
      "kind": "StorageV2",
      "properties": {
        "accessTier": "Hot",
        "supportsHttpsTrafficOnly": true,
        "allowBlobPublicAccess": false
      }
    }
  ],
  "outputs": {
    "storageAccountId": {
      "type": "string",
      "value": "[resourceId('Microsoft.Storage/storageAccounts', parameters('storageAccountName'))]"
    },
    "blobEndpoint": {
      "type": "string",
      "value": "[reference(resourceId('Microsoft.Storage/storageAccounts', parameters('storageAccountName'))).primaryEndpoints.blob]"
    }
  }
}
Explaination of json file parameters
This file is an **Azure Resource Manager (ARM) template** written in **JSON**. It acts as a reusable blueprint that tells Azure to create a **Storage Account** automatically, without clicking through the portal menus manually.

Here is a plain-English breakdown of each section from top to bottom:

### 1. Metadata (`$schema` & `contentVersion`)

* **`$schema`:** Points to the official Azure JSON rulebook (`2019-04-01/deploymentTemplate.json#`). It helps Azure (and editors like VS Code) validate your syntax and autocomplete properties.
* **`contentVersion`:** Your own version number (`1.0.0.0`) to track changes as you edit the template over time (like `1.0.0.1` or `2.0.0.0`).

### 2. `parameters` (User Inputs)

These are the values Azure asks you to fill in when you deploy the template, so you can reuse the same file for Dev, Staging, or Production:

* **`storageAccountName`:** The globally unique name for your Storage Account. It has built-in guardrails requiring a `string` between `3` and `24` characters.
* **`location`:** The Azure region (e.g., Central India, East US). Its `defaultValue` uses the ARM function `"[resourceGroup().location]"`, which automatically picks the same region as the Resource Group you deploy into.
* **`storageAccountType`:** The redundancy/replication level. It defaults to `"Standard_LRS"` (Locally Redundant Storage) and uses `allowedValues` to restrict choices to:
* `Standard_LRS` (3 copies inside one datacenter — cheapest)
* `Standard_GRS` (Geo-Redundant — replicated to a second region for disaster recovery)
* `Standard_ZRS` (Zone-Redundant — spread across 3 availability zones in the same region)

### 3. `variables` (Internal Reusable Values)

* Currently empty (`{}`), meaning no internal helper values are defined. In larger templates, you would store values here that you reuse multiple times (like a shared VM size or naming prefix).

### 4. `resources` (What Azure Actually Creates)

This is the core of the file. It tells Azure to create **1 resource**:

* **`type`:** `"Microsoft.Storage/storageAccounts"` — the exact Azure resource type.
* **`apiVersion`:** `"2025-06-01"` — the version of the Azure Storage API used to create it.
* **`name` / `location`:** Pulls the values you entered in `parameters` using `"[parameters('...')]"`.
* **`sku.name`:** Sets the redundancy tier using your `storageAccountType` parameter.
* **`kind`:** `"StorageV2"` — the standard general-purpose v2 Storage Account (supports blobs, files, queues, and tables).
* **`properties`:**
* **`accessTier: "Hot"`:** Optimized for frequently accessed data.
* **`supportsHttpsTrafficOnly: true`:** Forces encrypted HTTPS connections (blocks insecure HTTP).
* **`allowBlobPublicAccess: false`:** Blocks anonymous public access to blobs by default for security (this is what triggers `PublicAccessNotPermitted` if someone tries to open a blob URL without authentication).

### 5. `outputs` (Values Returned After Deployment)

Once Azure finishes creating the Storage Account, it prints two useful values on the deployment summary screen so you don't have to hunt for them:

* **`storageAccountId`:** The full unique Azure Resource ID (generated by the `resourceId(...)` function).
* **`blobEndpoint`:** The primary URL for accessing Blob storage (retrieved with the `reference(...)` function), such as `https://<your-name>.blob.core.windows.net/`.

**What happens when you run this?**
Azure reads the JSON → checks your parameter rules (3–24 chars, valid SKU) → creates the Storage Account inside your Resource Group → prints the Resource ID and Blob Endpoint URL. If you run it a second time with the exact same values, it won't create a duplicate (idempotency).

click on save button to save the template.
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/bf4d51ea-484e-4641-8ee9-f52ac75f298d" />
click on review and create button now.
<img width="1917" height="1091" alt="image" src="https://github.com/user-attachments/assets/5a643d13-e0e8-4a30-beaa-4d5ee0b92516" />
click on Create button.
<img width="1915" height="1002" alt="image" src="https://github.com/user-attachments/assets/f74317f1-b470-4db9-a185-84e2e2711105" />
Deployment is sucess > click on Go to resource button.
<img width="1917" height="1052" alt="image" src="https://github.com/user-attachments/assets/6b2570ae-a03f-4a7b-be1f-210a1a9f2b34" />
Go to the storage accounts and check the storage account  created using the template
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/4eee12d2-d28f-4c17-82e5-e0d990d83e33" />
we sucessfully create the storage account using the Custom ARM template

Networking
<img width="817" height="632" alt="image" src="https://github.com/user-attachments/assets/4931a375-63a7-4cd8-b113-8c5feb46b322" />
<img width="756" height="745" alt="image" src="https://github.com/user-attachments/assets/a5d8af02-67c8-480c-8a9e-d0e99f842fba" />
<img width="791" height="745" alt="image" src="https://github.com/user-attachments/assets/4f4d929e-65fb-4293-a3a0-2689a3515dff" />
Here is a complete breakdown of the networking concepts from your three screenshots, explained with both **everyday** and **real-time cloud (AWS/Azure)** examples.

### 1. Core Networking Concepts

* **Network & WLAN:** A network connects devices so they can share data; a **WLAN (Wireless LAN)** is a wireless network, like your home Wi-Fi connecting your laptop and phone.

* **IP Address:** Just like a **house address** tells the delivery person where to drop a parcel, an IP address uniquely identifies a device on a network so data knows where to go.

* **Subnet:** Divides one large network into smaller sections for better organization and security—just like separating a 100-person office into **Development** and **Testing** rooms.

* *Cloud example:* Inside an AWS VPC (or Azure VNet), you put your **web server** in a **public subnet** and your **database** in a **private subnet**.

* **Router:** Acts like **traffic police** at a junction, directing data packets along the best path to their destination.

* **Gateway:** Acts like the **main entrance gate** (Gate 3, 4, 5) of an apartment complex—every packet leaving your local network to reach the internet passes through it.

* *Cloud example:* An **Internet Gateway** lets your VPC/VNet communicate with the outside internet.

* **DNS (Domain Name System):** Works like your **phone's contacts list**—instead of memorizing a friend's 10-digit number (an IP address), you tap `"Facebook"` and your phone dials the number for you.

* *Real-time example:* Typing `google.com` or `facebook.com` in your browser asks DNS to look up the server's real IP address.

* **Port:** Like **lanes on a highway** separating different types of traffic (cars, bikes, heavy trucks), ports separate different services running on the same server.

* *Cloud example:* Port **80** handles HTTP, **443** handles HTTPS, **22** handles SSH, and **8080** is commonly used for apps like Nginx or Tomcat.

* **Protocol:** The **traffic rules** both sides agree to follow so they understand each other (e.g., `HTTP/HTTPS` for web pages, `SSH` for secure server login).


* **Firewall:** Acts like a **security checkpoint** at an airport or railway station, inspecting traffic and deciding what to allow or block.


* *Cloud example:* AWS **Security Groups** or Azure **Network Security Groups (NSGs)** block all ports except the ones you open (like 22, 80, or 443).

### 2. IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| **Address Size** | **32-bit** (4 decimal numbers × 8 bits each)

 | **128-bit** (hexadecimal format)

 |
| **Example** | `192.168.1.10` (each number is between **0 and 255**, because 8 bits = 2⁸ = 256 values)

 | `2001:db8::1`

 |
| **Total Addresses** | **~4.3 billion** *(note: the screenshot writes "4.3 million" as a typo—it is actually 2³² ≈ 4.3 billion)*

 | Virtually unlimited address space

 |

### 3. Public IP vs. Private IP

* **Public IP:** Globally unique and **internet-facing**—anyone on the internet can reach it (anything outside the private ranges below).

* *Real-time example:* A **web server** hosting a shopping site needs a public IP so customers worldwide can open it.

* **Private IP:** Used only **inside a private network** (your home Wi-Fi or a company VPC/VNet) and cannot be reached directly from the public internet.


* *Real-time example:* Your **database** or sensitive internal servers stay on private IPs so only authorized developers, testers, or application servers inside the network can reach them—never random visitors on the internet.

**The 3 Reserved Private IP Ranges (memorize these for interviews):**

* `10.0.0.0 – 10.255.255.255` → **`10.0.0.0/8`**


* `172.16.0.0 – 172.31.255.255` → **`172.16.0.0/12`**


* `192.168.0.0 – 192.168.255.255` → **`192.168.0.0/16`**

### 4. CIDR (Classless Inter-Domain Routing) & the `/24` Calculation

**CIDR** is a compact way to define the **size and range** of a network using a slash (`/`) followed by a number from 1 to 32.

Using the example from your last screenshot (**`10.0.0.0/24`**):

1. Total IPv4 bits = **32 bits**
2. Prefix (locked network) bits = **24**
3. Remaining host bits = **32 − 24 = 8 bits**
4. Total IP addresses = **$2^8 = 256$** (from `10.0.0.0` to `10.0.0.255`)

*Note for cloud exams:* Out of those 256 IPs in a `/24` subnet, AWS reserves **5** IPs and Azure reserves **5** IPs for internal networking, leaving **251 usable IPs** for your VMs/instances.

Would you like a quick practice set of **2–3 CIDR subnet calculations** (like `/26` or `/16`) so you can verify you've got the formula down?

Here are 3 quick CIDR subnet practice problems to lock in the formula. Remember:

$$\text{Host bits} = 32 - \text{prefix}$$

$$\text{Total IPs} = 2^{\text{host bits}}$$

$$\text{Usable IPs (AWS/Azure)} = \text{Total IPs} - 5$$

### Problem 1: `10.0.1.0/26` (Small Subnet)

1. **Prefix bits:** `26`
2. **Host bits:** $32 - 26 = 6$
3. **Total IPs:** $2^6 = \mathbf{64}$
4. **IP Range:** `10.0.1.0` to `10.0.1.63`
5. **Usable IPs in AWS/Azure:** $64 - 5 = \mathbf{59}$

*Real-time use:* A small private subnet for just a few database servers or a bastion host.

### Problem 2: `10.0.0.0/16` (Standard VPC / VNet)

1. **Prefix bits:** `16`
2. **Host bits:** $32 - 16 = 16$
3. **Total IPs:** $2^{16} = \mathbf{65,536}$
4. **IP Range:** `10.0.0.0` to `10.0.255.255`
5. **Usable IPs:** Depends on how you slice it into smaller subnets (like `/24`s).

*Real-time use:* The standard size for a main **AWS VPC** or **Azure VNet** (for example, `MyCustomVPC` with `10.0.0.0/16`), which can hold up to **256** separate `/24` subnets inside it.

---

### Problem 3: `192.168.10.0/28` (Very Tiny Subnet)

1. **Prefix bits:** `28`
2. **Host bits:** $32 - 28 = 4$
3. **Total IPs:** $2^4 = \mathbf{16}$
4. **IP Range:** `192.168.10.0` to `192.168.10.15`
5. **Usable IPs in AWS/Azure:** $16 - 5 = \mathbf{11}$

*Real-time use:* Tightly locked-down subnets for a dedicated load balancer, NAT gateway, or firewall appliance.

---

### Quick Cheat Sheet

| CIDR | Host Bits | Total IPs | Usable (AWS/Azure) |
| --- | --- | --- | --- |
| **`/16`** | 16 | 65,536 | 65,531 *(if one big subnet)* |
| **`/24`** | 8 | 256 | 251 |
| **`/25`** | 7 | 128 | 123 |
| **`/26`** | 6 | 64 | 59 |
| **`/27`** | 5 | 32 | 27 |
| **`/28`** | 4 | 16 | 11 |

Want to try solving one yourself—for example, **`10.0.2.0/25`**?

<img width="847" height="598" alt="image" src="https://github.com/user-attachments/assets/951d4ee6-98d8-4c25-ad6c-3a9453b99361" />
<img width="577" height="378" alt="image" src="https://github.com/user-attachments/assets/dc694138-a8e5-4d8e-8db2-d6170f7d6f09" />
Here is a clean verification and breakdown of the three CIDR examples shown in your screenshot:

### 1. `10.0.0.0/24`

* **Host bits:** $32 - 24 = 8$
* **Total IPs:** $2^8 = \mathbf{256}$ (`10.0.0.0` to `10.0.0.255`)
* **Usable IPs (AWS/Azure):** $256 - 5 = \mathbf{251}$
* *Real-time use:* A single subnet for one application tier (e.g., web servers or database servers).

### 2. `10.0.0.0/16`

* **Host bits:** $32 - 16 = 16$
* **Total IPs:** $2^{16} = \mathbf{65,536}$ (`10.0.0.0` to `10.0.255.255`)
* *Real-time use:* A full **AWS VPC** or **Azure VNet** (like `MyCustomVPC`), giving you plenty of room to carve out smaller `/24` or `/20` subnets inside it.

### 3. `10.0.0.0/20`

* **Host bits:** $32 - 20 = 12$
* **Total IPs:** $2^{12} = \mathbf{4,096}$ (`10.0.0.0` to `10.0.15.255`)
*(Note: the screenshot wrote `2/12 = 4096` as shorthand for `2¹² = 4096`.)*
* **Usable IPs (AWS/Azure):** $4,096 - 5 = \mathbf{4,091}$
* *Real-time use:* A large subnet (for example, the default VPC subnets AWS creates in each Availability Zone are `/20`s), or a Kubernetes/EKS/AKS node pool that needs thousands of IPs for pods and containers.

### Quick Tip on the Last Line (`submit / add == ip`)

That note refers to **subnetting**—splitting a big network into smaller subnets, each with its own IP range. For example, inside a `10.0.0.0/16` VPC, you can fit **16** separate `/20` subnets (`10.0.0.0/20`, `10.0.16.0/20`, `10.0.32.0/20`, and so on).

how to divide `10.0.0.0/16` into **4 equal subnets** (Public 1, Public 2, Private 1, Private 2) for a real-time AWS/Azure setup?
```python
import ipaddress

vpc = ipaddress.ip_network("10.0.0.0/16")
subnets = list(vpc.subnets(prefixlen_diff=2)) # 2^2 = 4 equal subnets

print(f"VPC: {vpc}, Total IPs: {vpc.num_addresses}")
for i, s in enumerate(subnets, 1):
    print(f"Subnet {i}: {s} | Range: {s.network_address} - {s.broadcast_address} | Total: {s.num_addresses} | Usable (AWS/Azure -5): {s.num_addresses - 5}")


```

```text
VPC: 10.0.0.0/16, Total IPs: 65536
Subnet 1: 10.0.0.0/18 | Range: 10.0.0.0 - 10.0.63.255 | Total: 16384 | Usable (AWS/Azure -5): 16379
Subnet 2: 10.0.64.0/18 | Range: 10.0.64.0 - 10.0.127.255 | Total: 16384 | Usable (AWS/Azure -5): 16379
Subnet 3: 10.0.128.0/18 | Range: 10.0.128.0 - 10.0.191.255 | Total: 16384 | Usable (AWS/Azure -5): 16379
Subnet 4: 10.0.192.0/18 | Range: 10.0.192.0 - 10.0.255.255 | Total: 16384 | Usable (AWS/Azure -5): 16379


```

To divide a **`10.0.0.0/16`** VPC/VNet (`65,536` total IPs) into **4 equal subnets**, you borrow **2 bits** from the host portion (because $2^2 = 4$).

### 1. The Math

* **Original CIDR:** `/16`
* **New CIDR:** $16 + 2 = \mathbf{/18}$
* **Host bits left:** $32 - 18 = 14$
* **Total IPs per subnet:** $2^{14} = \mathbf{16,384}$
* **Usable IPs per subnet (AWS/Azure):** $16,384 - 5 = \mathbf{16,379}$

*(AWS and Azure each reserve 5 IP addresses per subnet for internal networking, routing, and DNS.)*

### 2. The 4 Equal Subnets (`10.0.0.0/16` Split)

| Subnet Name | CIDR Block | IP Range | Total IPs | Usable IPs | Availability Zone |
| --- | --- | --- | --- | --- | --- |
| **Public Subnet 1** | `10.0.0.0/18` | `10.0.0.0 – 10.0.63.255` | 16,384 | 16,379 | AZ-1 (e.g., `ap-south-1a`) |
| **Public Subnet 2** | `10.0.64.0/18` | `10.0.64.0 – 10.0.127.255` | 16,384 | 16,379 | AZ-2 (e.g., `ap-south-1b`) |
| **Private Subnet 1** | `10.0.128.0/18` | `10.0.128.0 – 10.0.191.255` | 16,384 | 16,379 | AZ-1 (e.g., `ap-south-1a`) |
| **Private Subnet 2** | `10.0.192.0/18` | `10.0.192.0 – 10.0.255.255` | 16,384 | 16,379 | AZ-2 (e.g., `ap-south-1b`) |

### 3. How This Works in a Real-Time Setup

1. **High Availability:** Placing one Public and one Private subnet in **two different Availability Zones (AZ-1 and AZ-2)** ensures your app stays online if one data center goes down.
2. **Public Subnets (Internet-Facing):**
* Hold resources that users need to reach—such as an **Application Load Balancer (ALB)**, **Nginx web servers**, or a **NAT Gateway**.
* Attached to a **Route Table** that sends internet traffic (`0.0.0.0/0`) to the **Internet Gateway (IGW)**.


3. **Private Subnets (Internal Only):**
* Hold sensitive resources—such as **RDS/MySQL databases** or internal **backend API servers**—with **no direct public IP**.
* Attached to a **Route Table** that routes outbound traffic (like downloading OS updates) through the **NAT Gateway** in the public subnet, while blocking direct inbound access from the internet.

why we are doing this calc $16,384 - 5 = \mathbf{16,379}$  i did not understand
We subtract **5** because **AWS and Azure automatically reserve 5 IP addresses in every subnet** for internal networking, so you cannot assign them to your VMs or instances.

Using the first subnet **`10.0.0.0/18`** (`10.0.0.0` – `10.0.63.255`) as an example, here are the exact 5 reserved IPs:

| IP Address | Who uses it | Why it is reserved |
| --- | --- | --- |
| **`10.0.0.0`** | Network address | Identifies the subnet itself (not assigned to any device) |
| **`10.0.0.1`** | Router / Default gateway | Used by the VPC/VNet router to direct traffic |
| **`10.0.0.2`** | DNS | Used by AWS/Azure for internal DNS resolution |
| **`10.0.0.3`** | Future use | Reserved by AWS and Azure for future features |
| **`10.0.63.255`** | Broadcast address | Standard last IP of the subnet (reserved in cloud VPCs/VNets) |

### Why this matters in real life

* **Total IPs** in the subnet = `16,384` (from `10.0.0.0` to `10.0.63.255`).
* **First usable IP** you can actually attach to a VM or EC2 instance = **`10.0.0.4`**.
* **Last usable IP** = **`10.0.63.254`**.
* Everything in between gives you `16,384 - 5 = 16,379` **usable IPs**.

*(In traditional on-premises networking, only **2** IPs are reserved—the first network address and the last broadcast address. Cloud providers like AWS and Azure reserve **3 extra**—`.1`, `.2`, and `.3`—making it **5** total.)*

<img width="582" height="406" alt="image" src="https://github.com/user-attachments/assets/cff5fadd-7752-403a-b9db-f169e1298d0d" />


Day - 5
<img width="872" height="511" alt="image" src="https://github.com/user-attachments/assets/12e0d745-14d0-40ac-bdab-0e6311b4a346" />
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/de035747-211a-44c2-ba2a-bcb5baa24288" />
Here is a breakdown of the **Azure Virtual Network (VNet)** diagram and components from your two screenshots, explained with real-time examples:

### 1. The 3-Tier VNet Architecture (First Image)

The diagram shows a classic **3-tier application** placed inside a single **VNet**:

* **Web Subnet:** The front layer (e.g., Nginx, React frontend, or Load Balancer) that handles user requests from the browser.
* **Application Subnet:** The middle layer (e.g., Java, Python/Django, or Node.js backend APIs) that processes business logic.
* **Database Subnet:** The deepest layer (e.g., MySQL, SQL Server) that stores sensitive data and stays completely private—never exposed directly to the internet.
* **NAT Gateway (`private vnet → NAT Gateway → INTERNET`):**
* Lets resources inside the private subnets reach **out** to the internet (for example, to run `apt update`, pull Docker images, or download security patches).
* **Blocks** anyone on the internet from initiating an **inbound** connection directly to those private servers.


### 2. Main Components of an Azure VNet (Second Image)

| Component | What It Does | Real-Time Example |
| --- | --- | --- |
| **Address Space** | The overall IP range of the entire VNet | Giving your VNet `10.0.0.0/16` (65,536 total IPs) |
| **Subnet** | Smaller networks carved inside the VNet | Splitting `10.0.0.0/16` into `web`, `application`, and `database` subnets |
| **NIC (Network Interface)** | Connects a VM to a subnet | Like the network card inside a laptop that plugs it into the office LAN |
| **NSG (Network Security Group)** | Filters **inbound and outbound** traffic at the subnet or NIC level | Allowing port `443` (HTTPS) to the Web subnet while blocking port `3306` (MySQL) from the internet |
| **Route Table** | Controls where traffic goes (its **destination**) | Telling private subnet traffic destined for `0.0.0.0/0` (the internet) to go through the NAT Gateway |
| **Public IP** | Supports direct internet-facing connectivity | Attached to a Load Balancer or jump box so users can reach it from outside Azure |
| **NAT (NAT Gateway)** | Provides **outbound-only** internet connectivity for private subnets | Letting your private backend VM download software updates without having a Public IP |
| **VNet Peering** | Connects two different VNets privately | Connecting a `Prod VNet` to a `Shared Services VNet` so servers talk over Microsoft's private backbone |
| **Azure Firewall** | Centralized traffic inspection across the network | One main security checkpoint inspecting traffic for multiple peered VNets and subnets

 |
 
### How They Work Together in Real Time

1. A customer opens your website → hits the **Public IP** on the **Web Subnet** (allowed by the **NSG** on port `443`).
2. The web server talks to the **Application Subnet**, which queries the **Database Subnet** over private IPs via each VM's **NIC**.
3. When the database or app server needs an OS patch, the **Route Table** sends that outbound request through the **NAT Gateway** out to the internet—keeping inbound access blocked.

Network Security Group
<img width="821" height="527" alt="image" src="https://github.com/user-attachments/assets/563c5971-545f-4281-8620-e0ff3edc2dba" />
<img width="1141" height="548" alt="image" src="https://github.com/user-attachments/assets/68dbefb2-062b-43be-9823-3749d444afd4" />
<img width="332" height="330" alt="image" src="https://github.com/user-attachments/assets/735a4f50-5981-436c-9a1a-610dd80e6d29" />
Here is a clear breakdown of the **Azure Network Security Group (NSG)** diagrams and rule components from your three screenshots, explained with real-time examples:

---
### 1. How NSG Filtering Works (First Image)

An **NSG** acts like a virtual firewall that inspects **incoming traffic** before it reaches your Virtual Machine (VM):

* **Allowed:** If the traffic matches an **Allow** rule, it passes through to the **VM**.

* **Not Allowed:** If the traffic matches a **Deny** rule (or doesn't match any allow rule), the **traffic is blocked** (`TRAFFIC BLOCKED` in the diagram) and never reaches the VM.

---

### 2. Where an NSG Attaches (Second Image)

The hand-drawn side of the second diagram shows the exact network path from top to bottom:
**VN (VNet) → SN (Subnet) → NIC (Network Interface) → VM**

In Azure, you can attach an NSG at **two levels**:

* **Subnet level (`SN`):** Protects *every* VM inside that subnet at once (most common and easier to manage).
* **NIC level (`nic`):** Protects one specific **VM** individually.

*Note:* If you attach NSGs to **both** the Subnet and the NIC, inbound traffic must be allowed by **both** NSGs to reach the VM.

---

### 3. NSG Rule Components (Third Image)

When you create a single NSG rule (like allowing an admin to SSH into a Linux VM), you fill in these fields:

| Setting | Example from Notes | What It Means |
| --- | --- | --- |
| **Source** | `admin ip` | Who is allowed to send the traffic (e.g., only your office IP instead of everyone) |
| **Source Port** | `*` (Any) | The temporary port on the sender's laptop (usually left as `*` because it changes every connection) |
| **Destination Port** | `22` | The port on the Azure VM (`22` for SSH, `443` for HTTPS, `80` for HTTP) |
| **Protocol** | `TCP` | The communication protocol (`TCP`, `UDP`, `ICMP`, or `Any`) |
| **Action** | `Allow` | What to do when traffic matches (`Allow` or `Deny`) |
| **Priority** | `100` | The order in which Azure evaluates the rule (between `100` and `4096`) |
| **Name** | `allow ssh` | A clear label so your team knows why the rule exists

 |

---

### 4. How Priority Works (`100`, `200`, `300`)

In Azure NSGs, **lower numbers have higher priority**—Azure checks rules from top to bottom and **stops at the first match**:

1. **Priority `100` — SSH from Admin IP (Allow):** Checked first. If the request comes from the admin's IP on port `22`, Azure allows it immediately and skips rules `200` and `300`.


2. **Priority `200` — HTTPS Traffic (Allow):** Checked next for normal web visitors on port `443`.


3. **Priority `300` — SSH from Other Sources (Deny):** Checked last. Any other person on the internet trying to SSH into port `22` fails rule `100` (not the admin IP) and gets **blocked** here.

*Real-time takeaway:* Always put specific **Allow** rules (like your admin IP) at a lower number (`100`) than broader **Deny** rules (`300`), otherwise the deny rule would block even the admin from logging in.

Day - 6 Azure Networking - Practical
search for the resource group
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/be3d81d1-7ca3-41c5-9e99-a337cb7bde42" />
<img width="1917" height="887" alt="image" src="https://github.com/user-attachments/assets/0446a15f-96bd-4496-a020-acacbd65b65d" />
click on Create button.
<img width="1917" height="1081" alt="image" src="https://github.com/user-attachments/assets/be6e8f15-22d9-4cdf-b916-41aaca52d2d7" />
click on Review and Create button.
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/388ad6d4-5515-4500-b6db-a02137bcb497" />
click on Create button.
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a7791a3-60ca-4236-bcba-4f417dfe1b61" />
we created the resource group sucessfully.

Now create the virtual Network.
<img width="1917" height="1100" alt="image" src="https://github.com/user-attachments/assets/bc6e8177-e36d-4ac9-958c-33815d24d086" />
<img width="1917" height="587" alt="image" src="https://github.com/user-attachments/assets/a1baca0e-bf3e-43a3-a444-1efc9b871ed7" />
<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/f327560e-0b2e-4178-8a0b-9b4f97dfd426" />
<img width="1917" height="1085" alt="image" src="https://github.com/user-attachments/assets/7ae61115-9534-423d-8175-f03080e7eeb3" />
In the Address space tab click on edit icon and create a subnet.
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/5d063ec3-ad8b-48d8-b07a-05ed012c854a" />
<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/f706b780-1480-481d-bdcb-877e8cef2f31" />
subnet created - click on Add a subnet button and create another subnet.
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/66a4739f-549c-4e15-a94a-528ae5c63c89" />
<img width="1917" height="1086" alt="image" src="https://github.com/user-attachments/assets/629d4fb1-663d-46ea-895f-c5754205748e" />
we sucessfully created another subnet.
Now create another subnet for db. click on Add a subnet button.
<img width="1917" height="1112" alt="image" src="https://github.com/user-attachments/assets/eed03908-20de-4c29-8d1d-71df676b8afc" />
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/2b327ab0-8070-4192-a9a3-526cc6d0ffbd" />
we created another subnet sucessfully.
click on review and create button
<img width="346" height="292" alt="image" src="https://github.com/user-attachments/assets/f02e7258-a7b7-4c33-a252-b4982609877a" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/348ce60f-15d7-41fa-8f33-ad47f371c78b" />
click on create button.
<img width="1917" height="1057" alt="image" src="https://github.com/user-attachments/assets/9a53373d-b55d-4319-91d1-a9bd4b74422f" />
<img width="1917" height="1057" alt="image" src="https://github.com/user-attachments/assets/e61369f7-e62b-4fdc-b8c2-d374a28328d4" />
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/d182d8c4-bb8a-4a36-814f-048cfb3bf4d4" />
sucessfully created the virtual network with 3 subnets.
Why it is showing only 3 available ips?
Because each subnet is configured with a **`/29`** CIDR block, it only has **8 total IP addresses**, and **Azure always reserves 5 IP addresses** in every subnet:

$$2^{(32 - 29)} = 2^3 = 8 \text{ total IPs}$$

$$8 - 5 = \mathbf{3 \text{ available IPs}}$$

Using your first subnet (`10.0.0.0/29`) as an example, here is how those 8 addresses are allocated:

* **`10.0.0.0`** — Network address *(reserved)*
* **`10.0.0.1`** — Default gateway *(reserved)*
* **`10.0.0.2` & `10.0.0.3`** — Azure DNS mapping *(reserved)*
* **`10.0.0.4`, `10.0.0.5`, `10.0.0.6`** — **Available for your resources**
* **`10.0.0.7`** — Network broadcast address *(reserved)*

The exact same math applies to `10.0.0.16/29` and `10.0.0.32/29`—which is why all three show `3` available IPs. If you need more usable addresses, choose a smaller prefix number when creating the subnet (for example, a `/28` gives $16 - 5 = 11$ IPs, and a `/24` gives $256 - 5 = 251$ IPs).

Now create a Network security group
<img width="1917" height="786" alt="image" src="https://github.com/user-attachments/assets/589833cf-3fab-41cb-9914-a562ebf85d82" />
click on Create button.
<img width="1917" height="1089" alt="image" src="https://github.com/user-attachments/assets/d5937f31-e61d-4353-bfcf-cd7d06ae81aa" />
<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/7212a3b3-5cb4-4d39-80c3-a794305a89e9" />
click on Next+Review+Create button.
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/775f5c73-9677-4cfd-ae69-2628b7a293ad" />
click on Create button.
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/2fe47e1e-2aa6-4c1e-bb34-ea4ce8574d36" />
nsg-web is the resource group for the netwrok security group that we created sucessfully.
vnet-Azure is the virtual network.
click on nsg-web now.
<img width="1917" height="1065" alt="image" src="https://github.com/user-attachments/assets/0c93a47f-373e-4376-8cb9-13b0fb30c016" />
we can see the inbound and outbound rules here.

<img width="1917" height="1086" alt="image" src="https://github.com/user-attachments/assets/470d5a9b-40a6-4826-848b-0a954cf854f8" />
Let us delete the nsg-web security group and create a new one.
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/6a18b83d-34f4-4cfc-9f67-70e991db1d4f" />
click on Create button now.
<img width="1911" height="1087" alt="image" src="https://github.com/user-attachments/assets/031a078a-1ec0-43cc-84f8-f4b49994cea9" />
<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/2db57d45-9c5b-4eca-99b8-1724502d3c12" />
click on Create button now.
<img width="1917" height="696" alt="image" src="https://github.com/user-attachments/assets/456ae015-db4a-4b11-a72e-b32697430341" />
click on Gotoresource button now.
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b79276ed-a4b2-4a27-927d-f772d20f9064" />

Now create a virtual machine and attach this virtual network to it.
<img width="1917" height="1101" alt="image" src="https://github.com/user-attachments/assets/d38f60c0-6724-407f-b0e9-48947aa05c33" />
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/ab215bfc-6603-47f3-ab56-0419aa794fac" />
click on Create button and create a virtual machine now.
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/c721a785-fe56-409d-a087-c86e053403aa" />
<img width="1917" height="1107" alt="image" src="https://github.com/user-attachments/assets/1edd5b34-5b60-42ee-b0bb-ee58c40e78ee" />
<img width="1917" height="1099" alt="image" src="https://github.com/user-attachments/assets/5e51e33d-8810-4386-8d9b-d078eaac9cf9" />
click on Create button now.
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/06a8ab52-0e5e-4e58-8118-8538b16fa16f" />
<img width="1917" height="1101" alt="image" src="https://github.com/user-attachments/assets/8809de20-677d-43c8-af2f-55cbf0091ab3" />
delete the virtual machine now.
<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/f530f668-466a-4f99-8959-0be10299477c" />
deleted the virtual machine

now create a new virtual machine
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/603c17af-427a-48f4-b524-39ff89321627" />
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/d216f9ee-b2ad-4c70-89d7-a2b734a44c47" />
<img width="1917" height="1100" alt="image" src="https://github.com/user-attachments/assets/456ac496-430f-4842-9994-45a7c8f49fa7" />
<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/8c4a584a-0666-44d1-a97a-25fc3ef61e3f" />
click on the Subnet dropdown and select all the 3 subnets created.
now click on Review & Create button.
it will create the 3 instances for each subnet.
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/a5a8d3e7-c155-49dd-ab85-6ed2f4962394" />
click on Create button now.
<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/9d29df2e-9947-4109-9044-e26f8af1200d" />
what we did?
step 1 - created the virtual network
step 2 - created the network security group
step 3 - than attach the virtual network along with the subnet to the virtual machnie - while creating the virtual machine.

SCALING IN AZURE
<img width="707" height="412" alt="image" src="https://github.com/user-attachments/assets/00387f3b-702f-4291-aad1-143e489ac8bc" />
Your notes summarize how **scaling** works in **Microsoft Azure**—specifically the difference between resizing a single VM and adding/removing multiple VMs automatically.

### 1. Vertical Scaling (Change VM Size)

You keep the **same number of VMs**, just change the power (CPU, RAM, disk) of the machine.

* **Scale Up:** Upgrade to a bigger VM (e.g., from a *4-seater* to a *7-seater*—more CPU/RAM).
* **Scale Down:** Downgrade to a smaller VM (e.g., from a *7-seater* back to a *4-seater*—less CPU/RAM to save money).
* *Azure note:* Vertical scaling usually requires a VM restart and hits a maximum hardware size limit depending on the region; Azure Monitor Autoscale does not handle vertical scaling automatically.

### 2. Horizontal Scaling (Change VM Count)

You keep the VM size the same and change the **number of VMs** running your app.

* **Scale Out:** Add more VM instances when demand/orders spike (e.g., *5 VMs + 10 more = 15 VMs* to handle high orders).
* **Scale In:** Remove extra VM instances when orders drop (e.g., *10 VMs − 9 = 1 VM*) so you don't pay for idle servers.

### 3. The Azure Services Behind It

* **VMSS (Virtual Machine Scale Sets):** The Azure service that lets you deploy and manage an entire fleet of identical, load-balanced VMs from one place (supporting up to 1,000 VMs per scale set for standard marketplace images).
* **Azure Monitor Autoscale:** Watches your fleet 24/7 and automatically **scales out** or **scales in** based on rules you define—such as CPU usage (e.g., add VMs if average CPU > 70%, remove VMs if CPU < 30%), memory, queue length, a fixed schedule, or AI-based predictive patterns. You also set **minimum**, **maximum**, and **default** instance limits so it never drops below your baseline (like `1` server) or exceeds your budget.

Practical
search for Virtual Machine Scale Sets > click on it
<img width="1917" height="1091" alt="image" src="https://github.com/user-attachments/assets/3c145803-ba90-43c0-935d-cdb932e0d5c3" />
<img width="1917" height="975" alt="image" src="https://github.com/user-attachments/assets/0913f65d-95d4-4dd0-96f9-f024d26905d8" />
click on Create button.
<img width="1917" height="1085" alt="image" src="https://github.com/user-attachments/assets/0cf3d112-7414-4255-a2c3-298bf339d8ff" />
<img width="1917" height="1106" alt="image" src="https://github.com/user-attachments/assets/357a34c1-6873-493a-a877-bf2a04c9aaea" />
change the instance count to 2 and Region  to east asia > than the error at the Size column is gone.
<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/a333d424-198d-4064-bc3e-4acff5a4b955" />
<img width="1917" height="1100" alt="image" src="https://github.com/user-attachments/assets/86c546aa-962a-44e9-927e-fe86389543d3" />
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/56f12ece-e4fc-4476-a0ed-cc05491bea65" />
<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/1adb40e1-3c7b-42a6-9354-bbace37ff124" />
click on edit virtual network in Virtual Networks
Do not edit anything in the Networking click Next button > just select the Azure load balancing option in Load balancing tab and click next
<img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/5ee5c6c5-40cb-478e-be94-ac6806e30974" />
<img width="1912" height="1082" alt="image" src="https://github.com/user-attachments/assets/8145bcee-6b6c-4477-baf4-96dec4bffea1" />
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/7207ed1c-1cf0-49f4-a0db-0061fcfdbedd" />
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/a239254a-7ae7-4890-aff8-5e00afc043a6" />
Go to Networking tab > we need to create the load balancer alwo.
select the Load balancing options as None and click Next
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/a8d4cd1d-4cef-445e-b0c6-c0ad7b9f0c0c" />
click on Review and Create button now.
<img width="1917" height="1070" alt="image" src="https://github.com/user-attachments/assets/b82c0d45-b73c-471c-b245-515225f31db7" />
<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/932a1a17-24f5-415e-a62f-11dedeb00854" />
we sucessfully created the auto scaling group.
<img width="1921" height="1075" alt="image" src="https://github.com/user-attachments/assets/592641f9-9df8-4ced-abbd-a0ef4810e8da" />
we can see that the virtual machines are created using the Auto scaling in East Asia region sucessfully.
Auto scaling concept is completed.

Module - AZURE LOAD BALANCER
<img width="791" height="558" alt="image" src="https://github.com/user-attachments/assets/41228d06-5770-4ec4-a527-62e8600b879a" />
Your notes use a **supermarket checkout analogy** to explain how **load balancing** works—and why simply splitting requests equally can still cause delays.

### 1. Basic Load Balancing (Equal Split)

* **30 customers / 3 counters** = **10 bills per counter**.
* In Azure terms, this is **30 incoming requests** distributed across **3 backend servers** so no single server gets overwhelmed while the other two sit idle.

### 2. The Bottleneck Problem (Heavy vs. Light Requests)

Even when each counter gets the exact same count of 10 customers, not every request takes the same effort:

* **Counter 1** gets **3 customers with 300+ items**—billing them takes much longer, delaying the remaining customers stuck in that line.
* **Counters 2 and 3** get quick **1–9 item** baskets, finish fast, and sit free.
* This illustrates why real-world load balancing needs **monitoring** (and smart routing) rather than just blindly handing out equal counts.

---

### 3. Module 8 Azure Topics in Your Header

* **Azure Load Balancer (Layer 4 – TCP/UDP):** Distributes network traffic across healthy backend VMs (like your VMSS).
* **Public Load Balancer:** Takes traffic from the internet and sends it to your VMs.
* **Internal Load Balancer:** Routes private traffic *inside* your Azure VNet (for example, between a web tier and a database/app tier).


* **Health Probes:** Regularly checks whether each backend VM is responding; if a server goes down or stops replying, the load balancer stops sending new traffic to it.
* **Load Balancing Rules:** Defines which incoming frontend IP and port (e.g., port `80` or `443`) maps to which backend pool and port.
* **Application Gateway (Layer 7 – HTTP/HTTPS):** A smarter web load balancer that inspects URLs, paths (like `/images` vs. `/orders`), and SSL certificates—plus optional **WAF (Web Application Firewall)** to block common web attacks like SQL injection and cross-site scripting (XSS).

Completed the Day - 6

Day - 7 - Part 1
Introduction to load balancer
Part - 2
<img width="647" height="331" alt="image" src="https://github.com/user-attachments/assets/0c39bbe2-800c-4312-8f81-40406bf966ce" />
Your notes break down the two types of Azure Load Balancers and the four core components that make them work, continuing the supermarket analogy.

### 1. Public vs. Internal Load Balancer

* **Public Load Balancer:** Faces the internet using a public IP address to receive traffic from external customers and route it to your VMs (e.g., public websites, customer-facing APIs).
* **Internal Load Balancer:** Sits inside your private Virtual Network (VNet) with a private IP address—used for internal applications, employees, or traffic between backend tiers (like connecting an app server to a database tier).

### 2. Core Load Balancer Components

| Component | Supermarket Analogy | What It Does in Azure |
| --- | --- | --- |
| **Frontend IP** | Entrance | The IP address where incoming traffic arrives at the load balancer. |
| **Backend Pool** | Billing counters | The group of VMs (or VMSS instances) that actually handle the requests. |
| **Health Probe** | Supervisor | Periodically checks whether each backend VM is alive and responding (via TCP, HTTP, or HTTPS). If a VM fails the check, the load balancer stops sending new traffic to it until it recovers. |
| **Load Balancing Rule** | Routing instructions | Maps incoming traffic (frontend IP + port, like port `80`) to the backend pool + port, using a specific health probe. |

*(Quick note on the **Health Probe** at the bottom of your notes: you typically configure the **protocol/port**, the **interval** between checks—e.g., every 5 or 15 seconds—and the **unhealthy threshold**, which is how many consecutive failed checks it takes before a VM is pulled from rotation.)* 

<img width="732" height="668" alt="image" src="https://github.com/user-attachments/assets/cc11d838-63c6-410c-9637-c3ce2078a3d5" />
<img width="697" height="765" alt="image" src="https://github.com/user-attachments/assets/3d9199ab-fab6-4f0e-86cc-8107594a9758" />
Your notes finish out **Module 8** by covering health probe types, load balancing rule settings, **Application Gateway (Layer 7)** with **WAF**, and a direct comparison against **Azure Load Balancer (Layer 4)**—plus the AWS equivalents.

### 1. Health Probe Types

* **TCP:** Checks if the backend VM's port is reachable and accepts a connection.
* **HTTP:** Sends a web request and checks whether the web application returns a successful status code (typically `200 OK`).
* **HTTPS:** Same as HTTP, but checks the application securely over TLS/HTTPS.

### 2. Load Balancing Rule Example

When a customer places an order, the load balancer uses these settings to route the request:

* **Protocol:** `TCP` or `UDP` *(note: your second screenshot has a small typo saying `ump`—that should be `UDP`)*
* **Frontend port:** `80` (where traffic enters)
* **Backend port:** `80` (where traffic lands on the VMs)
* **Backend pool:** `vm1, vm2, vm3`
* **Health probe:** `HTTP`

### 3. Application Gateway & WAF (Layer 7)

Unlike a basic Layer 4 Load Balancer, **Application Gateway** works at **OSI Layer 7 (HTTP/HTTPS)** and understands the actual content of web requests.

* **Smart Routing (Hospital Analogy):** Just like a hospital reception desk sends a **fever** patient to general medicine, an **eye** patient to ophthalmology, and a **dental** patient to a dentist, Application Gateway routes web traffic based on the URL, path, or hostname (e.g., `/orders` goes to order servers, `/payment` goes to payment servers).
* **Web Application Firewall – WAF (Mall Security Analogy):** Just like mall security checks bags for prohibited items (food, knives, blades), WAF inspects incoming HTTP/HTTPS traffic and blocks threats before they reach your servers:
* **SQL Injection (SQLi):** Malicious database queries hidden in form inputs or URLs.
* **Cross-Site Scripting (XSS):** Malicious scripts injected into web pages.
* **Malicious HTTP requests:** Bots, scanners, or malformed traffic.



### 4. Azure Load Balancer vs. Application Gateway

| Feature | Azure Load Balancer | Application Gateway |
| --- | --- | --- |
| **OSI Layer** | Layer 4 (Transport) | Layer 7 (Application) |
| **Protocols** | TCP, UDP | HTTP, HTTPS |
| **Routing Based On** | IP address and Port | URL, Path, Hostname |
| **WAF Support** | No | Yes (with WAF tier) |
| **AWS Equivalent** | NLB (Network Load Balancer) | ALB (Application Load Balancer) |













