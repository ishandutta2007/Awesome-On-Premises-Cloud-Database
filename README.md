# Awesome-On-Premises-Cloud-Database

# Top On-Premises Cloud Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Hybrid Cloud Database Platforms, Disconnected Operations & Self-Hosted Distributed SQL*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **On-Premises Cloud Databases**. These tools bring cloud-style database operations—automated provisioning, elastic scaling, managed backups, and control-plane governance—into your own data center or colocation facility, so workloads run with cloud consistency while data stays under your physical control.

**Examples** include Oracle Exadata Cloud@Customer, AWS RDS on Outposts, Azure Arc-enabled SQL, Google Distributed Cloud Database, Nutanix Database Service, IBM Db2 Warehouse, Teradata Vantage, CockroachDB Self-Hosted, MongoDB Enterprise, SingleStore Self-Managed, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the distributed SQL and PostgreSQL-distribution layer**, though the tools solve different problems. **CockroachDB** is source-available (BSL) with a commercial license, running on-prem, private cloud, and hybrid configurations with PostgreSQL wire compatibility and Raft-based replication . **YugabyteDB** is **100% open source (Apache 2.0)** distributed SQL with PostgreSQL compatibility, deployable in public, hybrid, private clouds, and physical/virtual/container environments . **TiDB** is **Apache 2.0** open-source distributed SQL with MySQL 8.0 compatibility, HTAP via TiKV + TiFlash, and TiDB Operator for Kubernetes . **Pigsty** provides a battery-included, local-first PostgreSQL distribution positioned as an open-source RDS alternative . The gap versus SaaS is **vendor-managed hardware and control-plane integration**—Oracle Exadata Cloud@Customer ships Oracle-owned Exadata hardware with the control plane on-site , and AWS Outposts racks are AWS-owned 42U racks maintained by AWS .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Exadata Cloud@Customer](https://www.oracle.com/engineered-systems/exadata/cloud-at-customer/)**  
  **Oracle-managed Exadata infrastructure installed in your data center**—Oracle states it owns the hardware and maintains it . **Full cloud experience on-premises**: same SLAs, APIs, and tools as Oracle's public cloud; control plane can stay inside your data center for Dedicated Region Cloud@Customer . **Offline behavior**: workloads keep running when the link drops within stated limits . **Cost claim**: Wikibon analysis cited by Oracle claims **up to 47% lower cost** for Exadata Cloud@Customer databases . **Best for**: Oracle Database and Fusion customers with strict data residency requirements.

- **[AWS RDS on Outposts](https://aws.amazon.com/outposts/)**  
  **AWS-designed 42U racks owned and maintained by AWS**, installed in your facility . **Minimum footprint**: 576 vCPU and 20 TB EBS on a 3- or 5-year single rack; 960 vCPU on a 1-year term . **Service link**: at least **500 Mbps per compute rack**, at most **175 ms round trip** . **When the link drops**: running instances keep running; launching, starting, and stopping instances stops; after **7 days** metrics and logs may be lost . **Pricing**: 1U Graviton2 server from **$496.99/month** on a three-year term with No Upfront payment; Enterprise Support required . **Best for**: AWS-standardized teams needing RDS in their own data center with AWS-managed hardware.

- **[Azure Arc-enabled SQL](https://azure.microsoft.com/en-us/products/azure-arc/)**  
  **Software-only approach**—runs on servers and Kubernetes clusters you already own . **No minimum footprint**; core control plane is **free**, add-ons billed per server or per vCPU . **You maintain the hardware**; Azure manages the control plane and cloud integration . **Best for**: Microsoft-centric estates wanting Azure management without new hardware purchases.

- **[Google Distributed Cloud (GDC)](https://cloud.google.com/distributed-cloud)**  
  **Connected offering**: 1U servers (one node or three), Google maintains the software; customer or integrator maintains customer-sourced hardware . **Minimum**: one 1U server; all machines for a zone ordered together . **Pricing**: connected starts at **$35 per vCPU per month with a 96 vCPU minimum**; software-only at **$0.03288 per vCPU per hour** . **Terms**: monthly, 36-, or 60-month; Enhanced Support required . **Air-gapped variant** designed to run without the cloud . **Best for**: Kubernetes-led operations and edge-style deployments wanting Google Cloud consistency.

- **[IBM Cloud Satellite](https://www.ibm.com/cloud/satellite)**  
  **Software-only** deployment on your own hardware; keeps workloads running offline within stated limits . **Best for**: IBM Cloud-standardized organizations wanting on-premises consistency without vendor hardware.

- **[Nutanix Database Service](https://www.nutanix.com/products/database-service)**  
  **Database lifecycle automation** on Nutanix infrastructure—provisioning, patching, backup, and cloning for PostgreSQL, MySQL, MariaDB, MongoDB, and Oracle . **Neutral option**: runs on all major cloud providers and on-premises . **Best for**: organizations wanting database-as-a-service operations on existing Nutanix hyperconverged infrastructure.

- **[Teradata Vantage](https://www.teradata.com/)**  
  **Enterprise data warehouse** available on-premises or in hybrid configurations. **Best for**: large-scale analytical workloads requiring on-premises data gravity.

- **[MongoDB Enterprise](https://www.mongodb.com/products/enterprise-advanced)**  
  **Self-managed MongoDB** with Enterprise Advanced features—Ops Manager, advanced security, and commercial support . **License**: Server Side Public License (SSPL) for Community Edition; commercial license for Enterprise . **Best for**: organizations needing MongoDB with self-managed operations and enterprise support.

- **[SingleStore Self-Managed](https://www.singlestore.com/)**  
  **Distributed SQL database** for real-time analytics and transactions, available as self-managed software or cloud service . **Best for**: teams wanting HTAP capabilities on their own infrastructure.

## Open-Source GitHub Projects

- **[CockroachDB](https://github.com/cockroachdb/cockroach)**  
  **Source-available distributed SQL database** (BSL, commercially licensed) with **PostgreSQL wire compatibility**, automatic sharding, and **Raft-based synchronous replication** . **Runs on-prem, private cloud, and hybrid configurations**—uniform SQL surface across all nodes; any node can accept reads and writes . **Zero vendor lock-in claim**: runs on any public or private cloud, bare metal, Kubernetes, self-hosted, or hybrid . **Auto-sharding and rebalancing**: data split into small ranges that auto-rebalance as the cluster grows . **Best for**: teams wanting globally distributed SQL with strong consistency and on-premises deployment flexibility.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)**  
  **100% open source (Apache 2.0) distributed SQL database** with **PostgreSQL compatibility** . **Deployable in public, hybrid, and private clouds**, physical/virtual/container environments within minutes . **Enterprise-grade RDBMS capabilities**: distributed ACID transactions, strong consistency replication, horizontal scalability, and resilience . **Adoption**: Fortune 500 companies including Kroger, Wells Fargo, and GM . **Best for**: teams wanting open-source distributed SQL with no vendor lock-in and PostgreSQL compatibility.

- **[TiDB](https://github.com/pingcap/tidb)**  
  **Open-source (Apache 2.0) cloud-native distributed SQL database** with **MySQL 8.0 compatibility**—migrate applications with minimal or no code changes . **Architecture**: separates compute (TiDB Server) from storage (TiKV row-based + TiFlash columnar for HTAP); Raft consensus for high availability and automated failover . **Deployable in public clouds, on-premises, or natively in Kubernetes** via TiDB Operator . **Best for**: MySQL-compatible applications needing horizontal scalability and HTAP on-premises.

- **[Pigsty](https://github.com/Vonng/pigsty)**  
  **Battery-included, local-first PostgreSQL distribution** (Apache-2.0) positioned as an **open-source RDS alternative** . **Production PostgreSQL 14–18** on EL/Debian/Ubuntu, x86_64 and ARM64, **without requiring containers** . **Self-healing HA architecture**: automatic failover on hardware failure, seamless traffic switching . **Declarative APIs and GitOps** for database/infra-as-code . **Scale**: largest deployment has **25K CPU cores and 200+ large PostgreSQL instances**, maintaining **99.999% availability over 6–7 years** despite hardware failures and DBA changes . **Cost claim**: "less than 1/10 the cost of cloud databases" . **Best for**: teams wanting a production-grade PostgreSQL RDS alternative on their own infrastructure.

### Additional Strong Open-Source Options

- **openGauss** — Open-source relational database (Mulan PSL v2) from Huawei, designed for enterprise scenarios with high performance and availability. **Best for**: organizations wanting a PostgreSQL-derived enterprise database with on-premises deployment.
- **OceanBase** — Open-source distributed relational database (Apache 2.0) from Ant Group, supporting both OLTP and OLAP workloads. **Best for**: teams needing a MySQL-compatible distributed database for financial-grade workloads.

**Frameworks for building custom systems**: For **PostgreSQL-compatible distributed SQL with no vendor lock-in**, **YugabyteDB** is the strongest open-source option—Apache 2.0, ACID transactions, and deployment flexibility . For **MySQL-compatible HTAP on-premises**, **TiDB** provides TiKV + TiFlash separation and Kubernetes-native operations . For **source-available distributed SQL with PostgreSQL wire compatibility**, **CockroachDB** offers Raft replication and auto-sharding—accepting BSL licensing . For a **PostgreSQL RDS alternative on bare metal**, **Pigsty** delivers production-grade HA, backups, and monitoring with GitOps workflows . **No open-source project provides vendor-managed hardware and control-plane integration**—Oracle Exadata Cloud@Customer ships Oracle-owned hardware with on-site control plane , and AWS Outposts racks are AWS-maintained 42U infrastructure .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Hardware-managed vs. software-only hybrid cloud are distinct**: Oracle Exadata Cloud@Customer and AWS Outposts ship **vendor-owned hardware** that the vendor maintains . Azure Arc, Google Distributed Cloud software-only, IBM Cloud Satellite, and Nutanix Database Service are **software-only**—they run on hardware you own and maintain . The ownership model determines who handles hardware lifecycle, patching, and break-fix .
- **Offline behavior varies significantly**: AWS Outposts keeps running instances running when the link drops, but **launching/stopping instances stops** and metrics/logs may be lost after 7 days . Air-gapped variants (Google Distributed Cloud air-gapped, Azure Local disconnected operations, Oracle Compute Cloud@Customer Isolated) are designed to run without the cloud . Verify your connectivity requirements before committing.
- **Open-source distributed SQL licensing varies**: CockroachDB is **BSL (source-available, not OSI open source)** with commercial licensing . YugabyteDB and TiDB are **Apache 2.0** . MongoDB Community Edition is **SSPL (not OSI open source-compliant)** —SSPL requires that any service offering MongoDB as a service must open source all software used to provide that service . Verify license compatibility before embedding.
- **Pigsty's cost claim is vendor-published**: "Less than 1/10 the cost of cloud databases" is Pigsty's own positioning—evaluate against your hardware, power, and operator costs . Its 99.999% availability claim is from its largest deployment (25K CPU cores, 200+ instances) over 6–7 years .

---

**Made for database architects, platform engineers, and infrastructure teams evaluating on-premises cloud database and hybrid deployment infrastructure.**  
Let's be honest about the gap between vendor-managed hardware and open-source distributed SQL.
