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

Supported WorkloadsDevOps: Jenkins, Ansible, Docker (also commonly Terraform, Git/GitHub Actions, Kubernetes)Monitoring: Prometheus, Grafana (plus Azure-native Azure Monitor)   Supported Operating SystemsLinux (Ubuntu, Red Hat/RHEL, CentOS, Debian, SUSE, AlmaLinux)Windows (Windows Server 2019/2022/2025, Windows 11)   Ways to Deploy Azure Virtual MachinesAzure Portal — GUI/web-based, best for learning and quick manual setups.Azure CLI (az) — Cross-platform command-line tool (great in Bash/WSL).Azure PowerShell — Command-line/scripting tool favored by Windows and Microsoft-stack admins.ARM Templates / Bicep — Azure-native Infrastructure as Code (IaC).Terraform — Multi-cloud IaC (since you're already using it with AWS, it uses the same workflow for Azure).Azure SDKs / REST API — Programmatic deployment via Python, Java, Go, or .NET.(Quick note: In real-world DevOps teams, Terraform, Bicep, and Azure CLI are the most commonly used for automated, repeatable VM deployments.)














