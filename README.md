# Awesome-On-Premises-Cloud-Database

## Top On-Premises Cloud Database Ecosystem

<p align="center">
  <img src="assets/banner.svg" alt="Awesome On-Premises Cloud Database Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-On-Premises-Cloud-Database?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-On-Premises-Cloud-Database?style=flat-square&logo=github&color=blue" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-On-Premises-Cloud-Database?style=flat-square&logo=github&color=green" alt="Last Commit" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-On-Premises-Cloud-Database?style=flat-square&color=orange" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Hybrid Cloud Database Platforms, Disconnected Operations & Self-Hosted Distributed SQL*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **On-Premises Cloud Databases**. These tools bring cloud-style database operations—automated provisioning, elastic scaling, managed backups, and control-plane governance—into your own data center or colocation facility, so workloads run with cloud consistency while data stays under your physical control.

**Examples** include Oracle Exadata Cloud@Customer, AWS RDS on Outposts, Azure Arc-enabled SQL, Google Distributed Cloud Database, Nutanix Database Service, IBM Db2 Warehouse, Teradata Vantage, CockroachDB Self-Hosted, MongoDB Enterprise, SingleStore Self-Managed, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the distributed SQL and PostgreSQL-distribution layer**, though the tools solve different problems. **CockroachDB** is source-available (BSL) with a commercial license, running on-prem, private cloud, and hybrid configurations with PostgreSQL wire compatibility and Raft-based replication. **YugabyteDB** is **100% open source (Apache 2.0)** distributed SQL with PostgreSQL compatibility, deployable in public, hybrid, private clouds, and physical/virtual/container environments. **TiDB** is **Apache 2.0** open-source distributed SQL with MySQL 8.0 compatibility, HTAP via TiKV + TiFlash, and TiDB Operator for Kubernetes. **Pigsty** provides a battery-included, local-first PostgreSQL distribution positioned as an open-source RDS alternative. The gap versus SaaS is **vendor-managed hardware and control-plane integration**—Oracle Exadata Cloud@Customer ships Oracle-owned Exadata hardware with the control plane on-site, and AWS Outposts racks are AWS-owned 42U racks maintained by AWS.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics

The **on-premises/hybrid cloud database market** is estimated at **$15–20B annually** (2024), growing at ~18% CAGR driven by data sovereignty, latency-sensitive workloads, and regulatory compliance. The sector is **moderately concentrated** at the infrastructure layer (Oracle, AWS, Microsoft, Google control ~65% of hybrid hardware/control-plane revenue) but **highly fragmented** at the distributed SQL software layer where 5+ open-source projects (TiDB, CockroachDB, YugabyteDB, ClickHouse, Doris) and multiple vendors compete—no single winner-take-all dynamic exists due to divergent compatibility targets (PostgreSQL vs MySQL vs ClickHouse dialect) and deployment models (vendor hardware vs software-only vs Kubernetes-native).

---

## SaaS/Hosted Platforms

*Sorted by parent company valuation/revenue (descending). Pricing reflects minimum committed configurations; free tier/trial details are specific to each offering.*

| Product | Pricing (Starting Tier) | Free Tier / Free Trial | Company Size (Valuation/Revenue) | Description |
|---------|------------------------|------------------------|----------------------------------|-------------|
| **[Microsoft Azure Arc-enabled SQL](https://azure.microsoft.com/en-us/products/azure-arc/)** | **$0.252/vCPU/hour** (~$184/mo per vCPU) for Azure Arc-enabled SQL Managed Instance; core Arc control plane **free** | **$200 credit for 30 days** + 12 months of free Azure services (incl. 250GB SQL DB); always-free tier for Arc control plane | **~$3.0T market cap** (MSFT); ~$110B Intelligent Cloud revenue (FY24) | **Software-only**—runs on servers and Kubernetes clusters you already own. No minimum footprint; you maintain hardware; Azure manages control plane and cloud integration. Best for Microsoft-centric estates wanting Azure management without new hardware purchases. |
| **[AWS RDS on Outposts](https://aws.amazon.com/outposts/)** | **$496.99/month** per 1U Graviton2 server (3-yr term, No Upfront); **minimum 576 vCPU / 20 TB EBS** per rack (~$284K/mo for single rack) | **No Outposts free tier**; standard **AWS Free Tier** (12 months, 750 hrs/mo db.t3.micro RDS) applies only in cloud; 30-day **$300 credit** for new accounts | **~$1.8T market cap** (AMZN); ~$90B AWS revenue (FY24) | **AWS-designed 42U racks owned/maintained by AWS**, installed in your facility. Service link: ≥500 Mbps, ≤175 ms RTT. When link drops: running instances continue; launch/start/stop blocked; metrics/logs lost after 7 days. Enterprise Support required. Best for AWS-standardized teams needing RDS in own data center. |
| **[Google Distributed Cloud (GDC)](https://cloud.google.com/distributed-cloud)** | **Connected**: $35/vCPU/mo (96 vCPU min = **$3,360/mo**); **Software-only**: $0.03288/vCPU/hr (~$24/vCPU/mo); 36/60-mo terms; Enhanced Support required | **$300 credit for 90 days** on Google Cloud; no always-free GDC tier; standard GCP free tier (e.g., 1 f1-micro, 30GB Cloud SQL) cloud-only | **~$1.8T market cap** (GOOGL); ~$33B Google Cloud revenue (FY24) | **Connected**: 1U servers (1 or 3 nodes), Google maintains software; customer/integrator maintains hardware. **Air-gapped variant** runs without cloud link. Minimum 1 server per zone. Best for Kubernetes-led operations and edge deployments wanting Google Cloud consistency. |
| **[Oracle Exadata Cloud@Customer](https://www.oracle.com/engineered-systems/exadata/cloud-at-customer/)** | **~$40,000–$50,000/mo** minimum (base rack: 2 database servers + 3 storage servers); 4-yr term typical; Oracle-owned hardware | **30-day Oracle Cloud Free Tier** with **$300 credit**; no always-free on-prem tier; "Always Free" Autonomous Database (20GB) cloud-only | **~$350B market cap** (ORCL); ~$50B revenue (FY24) | **Oracle-managed Exadata infrastructure** installed in your data center. Full cloud experience on-prem: same SLAs, APIs, tools as public cloud; control plane can stay on-site (Dedicated Region). Workloads run offline within limits. Wikibon claims up to 47% lower cost. Best for Oracle/Fusion customers with strict data residency. |
| **[IBM Cloud Satellite](https://www.ibm.com/cloud/satellite)** | **Custom pricing** (software-only subscription); no public list price; typically $2,000–$5,000+/mo per cluster depending on add-ons | **IBM Cloud Lite** (always free): 256MB Cloudant, 200M Db2 events, 1K Code Engine invocations; **$200 credit for 30 days** on paid services | **~$130B market cap** (IBM); ~$62B revenue (FY24) | **Software-only** deployment on your own hardware; keeps workloads running offline within stated limits. Best for IBM Cloud-standardized orgs wanting on-prem consistency without vendor hardware. |
| **[MongoDB Enterprise Advanced](https://www.mongodb.com/products/enterprise-advanced)** | **~$57,600/year** for 8-core subscription (self-managed); Ops Manager included; volume discounts available | **MongoDB Atlas M0 free tier** (shared, 512MB storage, community version); **30-day Enterprise trial** (full features, self-managed or Atlas) | **~$20B market cap** (MDB); ~$1.7B revenue (FY24) | **Self-managed MongoDB** with Enterprise Advanced features—Ops Manager, advanced security (LDAP, KMIP, auditing), commercial support. License: SSPL (Community); commercial license (Enterprise). Best for orgs needing MongoDB with self-managed ops and enterprise support. |
| **[Nutanix Database Service (NDB)](https://www.nutanix.com/products/database-service)** | **Bundled with Nutanix Cloud Platform** (AOS license); ~$0.03–$0.06/CPU-hr; typical 3-node cluster ~$15K–$30K/yr | **30-day Test Drive** (hosted demo environment); no always-free self-managed tier; Nutanix Community Edition (free, limited features) | **~$7B market cap** (NTNX); ~$2.1B revenue (FY24) | **Database lifecycle automation** on Nutanix infrastructure—provisioning, patching, backup, cloning for PostgreSQL, MySQL, MariaDB, MongoDB, Oracle. Runs on all major clouds + on-prem. Best for orgs wanting DBaaS ops on existing Nutanix HCI. |
| **[SingleStore Self-Managed](https://www.singlestore.com/)** | **Custom pricing** (annual subscription per RAM/core); ~$20K–$50K/yr for small cluster; cloud version: Standard tier $0.85/hr (4 vCPU, 32GB) | **SingleStore Cloud Free Tier**: 1 workspace, 4 vCPU, 8GB RAM, 50GB storage (always free); **30-day self-managed trial** (full features) | **~$1.3B valuation** (2021 Series D); ~$100M+ ARR (est.) | **Distributed SQL** for real-time analytics + transactions (HTAP); available as self-managed software or cloud service. MySQL wire-compatible. Best for teams wanting HTAP on own infrastructure. |
| **[Teradata Vantage](https://www.teradata.com/)** | **Custom pricing** (per node/TCore); typical on-prem deployment $500K–$2M+; VantageCloud Lake: $1.50/TCore/hr | **VantageCloud Lake Free Tier**: 100 GB storage, 50 TCore-hours/mo (always free); **30-day on-prem trial** (limited) | **~$4B market cap** (TDC); ~$1.8B revenue (FY24) | **Enterprise data warehouse** on-premises or hybrid. Best for large-scale analytical workloads requiring on-prem data gravity. |

---

## Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Stars_Badges link to each project's stargazers page.*

| Project | GitHub_Stars | License | Description |
|---------|-------|---------|-------------|
| <a href="https://github.com/ClickHouse/ClickHouse/stargazers"><img src="https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white" alt="ClickHouse stars"/></a> **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** | 51,579 | Apache 2.0 | **Column-oriented OLAP database** for real-time analytics. Exceptional compression, vectorized query execution, and linear scalability. Supports SQL with ClickHouse dialect. Deployable on-prem, cloud, Kubernetes. Best for high-throughput analytical workloads, log/event analysis, and real-time dashboards. |
| <a href="https://github.com/pingcap/tidb/stargazers"><img src="https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white" alt="TiDB stars"/></a> **[TiDB](https://github.com/pingcap/tidb)** | 40,843 | Apache 2.0 | **Cloud-native distributed SQL** with **MySQL 8.0 compatibility**—migrate apps with minimal code changes. Architecture separates compute (TiDB Server) from storage (TiKV row-based + TiFlash columnar for HTAP); Raft consensus for HA and automated failover. Deployable on-prem, cloud, or Kubernetes via TiDB Operator. Best for MySQL-compatible apps needing horizontal scalability and HTAP on-premises. |
| <a href="https://github.com/cockroachdb/cockroach/stargazers"><img src="https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white" alt="CockroachDB stars"/></a> **[CockroachDB](https://github.com/cockroachdb/cockroach)** | 32,675 | BSL 1.1 (source-available) | **Distributed SQL** with **PostgreSQL wire compatibility**, automatic sharding, and **Raft-based synchronous replication**. Runs on-prem, private cloud, hybrid—uniform SQL surface; any node accepts reads/writes. Zero vendor lock-in: runs on any public/private cloud, bare metal, Kubernetes. Auto-sharding/rebalancing. Best for globally distributed SQL with strong consistency and on-prem flexibility. |
| <a href="https://github.com/apache/flink/stargazers"><img src="https://img.shields.io/github/stars/apache/flink?style=social&color=white" alt="Apache Flink stars"/></a> **[Apache Flink](https://github.com/apache/flink)** | 26,527 | Apache 2.0 | **Stateful stream processing** engine with event-driven architecture. Exactly-once guarantees, low latency, high throughput. Supports SQL, DataStream, Table APIs. Runs on Kubernetes (native), YARN, standalone. Best for real-time analytics, event-driven apps, and complex event processing on-prem. |
| <a href="https://github.com/postgres/postgres/stargazers"><img src="https://img.shields.io/github/stars/postgres/postgres?style=social&color=white" alt="PostgreSQL stars"/></a> **[PostgreSQL](https://github.com/postgres/postgres)** | 23,222 | PostgreSQL License | **World's most advanced open-source relational database**. ACID, extensibility (extensions, custom types, functions), logical replication, partitioning. Foundation for many distributed systems (Citus, Yugabyte, Pigsty). Best for teams wanting a rock-solid, extensible RDBMS as on-prem foundation. |
| <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="Apache Doris stars"/></a> **[Apache Doris](https://github.com/apache/doris)** | 16,323 | Apache 2.0 | **Real-time analytical database** (OLAP) with MySQL protocol compatibility. Columnar storage, MPP architecture, vectorized engine. Sub-second queries on petabytes. Supports Apache Iceberg, Hudi, Delta Lake. Best for unified real-time analytics and multi-dimensional reporting on-prem. |
| <a href="https://github.com/citusdata/citus/stargazers"><img src="https://img.shields.io/github/stars/citusdata/citus?style=social&color=white" alt="Citus stars"/></a> **[Citus](https://github.com/citusdata/citus)** | 12,892 | Apache 2.0 | **PostgreSQL extension** that transforms Postgres into a distributed database. Horizontal scaling via sharding, distributed SQL engine, reference tables. Transparent to applications. Best for scaling out PostgreSQL workloads on-prem without rewriting apps. |
| <a href="https://github.com/StarRocks/starrocks/stargazers"><img src="https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white" alt="StarRocks stars"/></a> **[StarRocks](https://github.com/StarRocks/starrocks)** | 12,351 | Apache 2.0 | **High-performance analytical database** with full MySQL compatibility. Cost-based optimizer, vectorized execution, materialized views, star schema optimization. Best for fast OLAP on-prem with MySQL ecosystem compatibility. |
| <a href="https://github.com/yugabyte/yugabyte-db/stargazers"><img src="https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white" alt="YugabyteDB stars"/></a> **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** | 10,700 | Apache 2.0 | **100% open-source distributed SQL** with **PostgreSQL compatibility**. Deployable in public, hybrid, private clouds, physical/virtual/container. Distributed ACID, strong consistency, horizontal scalability, resilience. Adoption: Kroger, Wells Fargo, GM. Best for open-source distributed SQL with no vendor lock-in and PostgreSQL compatibility. |
| <a href="https://github.com/oceanbase/oceanbase/stargazers"><img src="https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white" alt="OceanBase stars"/></a> **[OceanBase](https://github.com/oceanbase/oceanbase)** | 10,481 | Apache 2.0 | **Distributed relational database** from Ant Group supporting OLTP + OLAP (HTAP). MySQL/Oracle compatibility modes. Paxos-based replication, multi-tenant isolation. Used at massive scale (Alipay, 1B+ users). Best for financial-grade workloads needing MySQL-compatible distributed DB on-prem. |
| <a href="https://github.com/ferretdb/ferretdb/stargazers"><img src="https://img.shields.io/github/stars/ferretdb/ferretdb?style=social&color=white" alt="FerretDB stars"/></a> **[FerretDB](https://github.com/ferretdb/ferretdb)** | 11,121 | Apache 2.0 | **Open-source MongoDB alternative** using PostgreSQL as storage engine. Implements MongoDB wire protocol; drop-in replacement for MongoDB drivers. Best for teams wanting MongoDB API without SSPL licensing, running on PostgreSQL on-prem. |
| <a href="https://github.com/apache/seatunnel/stargazers"><img src="https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white" alt="Apache SeaTunnel stars"/></a> **[Apache SeaTunnel](https://github.com/apache/seatunnel)** | 9,886 | Apache 2.0 | **High-throughput data integration platform** for batch/streaming. 100+ connectors (databases, warehouses, message queues). Exactly-once, schema evolution, Flink/Spark/Seatunnel engines. Best for building on-prem data pipelines feeding analytical databases. |
| <a href="https://github.com/mariadb/server/stargazers"><img src="https://img.shields.io/github/stars/mariadb/server?style=social&color=white" alt="MariaDB stars"/></a> **[MariaDB Server](https://github.com/mariadb/server)** | 8,786 | GPL 2.0 | **Community-developed MySQL fork** with enhanced performance, storage engines (ColumnStore, Spider), and features. Drop-in MySQL replacement. Best for MySQL-compatible workloads wanting open governance and advanced engines on-prem. |
| <a href="https://github.com/apache/iotdb/stargazers"><img src="https://img.shields.io/github/stars/apache/iotdb?style=social&color=white" alt="Apache IoTDB stars"/></a> **[Apache IoTDB](https://github.com/apache/iotdb)** | 6,450 | Apache 2.0 | **Time-series database** for IoT/industrial data. High compression, SQL-like query language, downsampling, alignment. Integrates with Hadoop, Spark, Flink. Best for industrial IoT and sensor data workloads on-prem. |
| <a href="https://github.com/Vonng/pigsty/stargazers"><img src="https://img.shields.io/github/stars/Vonng/pigsty?style=social&color=white" alt="Pigsty stars"/></a> **[Pigsty](https://github.com/Vonng/pigsty)** | 6,010 | Apache 2.0 | **Battery-included, local-first PostgreSQL distribution** positioned as **open-source RDS alternative**. Production PostgreSQL 14–18 on EL/Debian/Ubuntu, x86_64/ARM64, **without containers**. Self-healing HA, auto-failover, GitOps. Largest deployment: 25K cores, 200+ instances, 99.999% uptime over 6–7 years. Best for production-grade PostgreSQL RDS alternative on bare metal. |
| <a href="https://github.com/apache/incubator-pekko/stargazers"><img src="https://img.shields.io/github/stars/apache/incubator-pekko?style=social&color=white" alt="Apache Pekko stars"/></a> **[Apache Pekko](https://github.com/apache/incubator-pekko)** | 1,686 | Apache 2.0 | **Actor-based toolkit** for building concurrent, distributed, resilient applications (successor to Akka). Powers many distributed databases. Best as framework for building custom distributed data systems on-prem. |
| <a href="https://github.com/percona/percona-server/stargazers"><img src="https://img.shields.io/github/stars/percona/percona-server?style=social&color=white" alt="Percona Server stars"/></a> **[Percona Server for MySQL](https://github.com/percona/percona-server)** | 1,283 | GPL 2.0 | **Enhanced MySQL drop-in replacement** with superior performance, instrumentation, and enterprise features (audit, encryption, thread pool) for free. Best for MySQL workloads needing better observability and performance on-prem. |

### Additional Notable Open-Source Options

- **openGauss** (Huawei) — PostgreSQL-derived, Mulan PSL v2, enterprise-grade HA/performance. [GitHub](https://github.com/opengauss-mirror/opengauss)
- **Apache Druid** — Real-time analytical database for event-driven data. [GitHub](https://github.com/apache/druid) (~14K stars)
- **SequoiaDB** — Multi-model distributed database (SQL, JSON, K/V). [GitHub](https://github.com/SequoiaDB/sequoiadb)
- **TiKV** — Distributed transactional K/V store (Raft-based), powers TiDB. [GitHub](https://github.com/tikv/tikv) (~14K stars)

**Frameworks for building custom systems**: For **PostgreSQL-compatible distributed SQL with no vendor lock-in**, **YugabyteDB** is the strongest open-source option—Apache 2.0, ACID transactions, deployment flexibility. For **MySQL-compatible HTAP on-premises**, **TiDB** provides TiKV + TiFlash separation and Kubernetes-native operations. For **source-available distributed SQL with PostgreSQL wire compatibility**, **CockroachDB** offers Raft replication and auto-sharding (accepting BSL). For a **PostgreSQL RDS alternative on bare metal**, **Pigsty** delivers production-grade HA, backups, monitoring with GitOps. For **real-time OLAP**, **ClickHouse**, **Apache Doris**, and **StarRocks** lead. **No open-source project provides vendor-managed hardware and control-plane integration**—Oracle Exadata Cloud@Customer ships Oracle-owned hardware with on-site control plane, and AWS Outposts racks are AWS-maintained 42U infrastructure.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing. Thank you! 🙏

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Hardware-managed vs. software-only hybrid cloud are distinct**: Oracle Exadata Cloud@Customer and AWS Outposts ship **vendor-owned hardware** that the vendor maintains. Azure Arc, Google Distributed Cloud software-only, IBM Cloud Satellite, and Nutanix Database Service are **software-only**—they run on hardware you own and maintain. The ownership model determines who handles hardware lifecycle, patching, and break-fix.
- **Offline behavior varies significantly**: AWS Outposts keeps running instances running when the link drops, but **launching/stopping instances stops** and metrics/logs may be lost after 7 days. Air-gapped variants (Google Distributed Cloud air-gapped, Azure Local disconnected operations, Oracle Compute Cloud@Customer Isolated) are designed to run without the cloud. Verify your connectivity requirements before committing.
- **Open-source distributed SQL licensing varies**: CockroachDB is **BSL (source-available, not OSI open source)** with commercial licensing. YugabyteDB and TiDB are **Apache 2.0**. MongoDB Community Edition is **SSPL (not OSI open source-compliant)** — SSPL requires that any service offering MongoDB as a service must open source all software used to provide that service. Verify license compatibility before embedding.
- **Pigsty's cost claim is vendor-published**: "Less than 1/10 the cost of cloud databases" is Pigsty's own positioning—evaluate against your hardware, power, and operator costs. Its 99.999% availability claim is from its largest deployment (25K CPU cores, 200+ instances) over 6–7 years.

---

---

**Made for database architects, platform engineers, and infrastructure teams evaluating on-premises cloud database and hybrid deployment infrastructure.**  

Let's be honest about the gap between vendor-managed hardware and open-source distributed SQL.

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-On-Premises-Cloud-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-On-Premises-Cloud-Database&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-On-Premises-Cloud-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-On-Premises-Cloud-Database&type=date&legend=top-left)
