# Awesome-Managed-Database-Services

# Top Managed Database Services Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud DBaaS, Self-Hosted Kubernetes Database Operators, Automated Failover/HA, Point-in-Time Recovery & Multi-Engine Control Planes*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed Database Services (DBaaS)**. These platforms automate provisioning, high availability (HA) failover, automated backups, point-in-time recovery (PITR), connection pooling, read-replica scaling, TLS encryption, and zero-downtime minor/major version upgrades across PostgreSQL, MySQL, MongoDB, Redis/Valkey, ClickHouse, and Kafka.

**Examples** include MongoDB Managed Services (MongoDB Atlas), Aiven, ScaleGrid, Rackspace Data Services, Percona Managed Services, ObjectRocket, IBM Cloud Databases (Compose), mLab, AWS RDS, and Google Cloud SQL (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for building your own self-hosted DBaaS—including multi-engine Kubernetes database control planes (KubeBlocks, Percona Everest, Vitess), production-grade Postgres/MySQL/MongoDB/Valkey operators (CloudNativePG, Zalando Postgres Operator, Percona Operators, Crunchy Postgres), and high-availability clustering/backup tools (Patroni, pgBackRest, PgBouncer) — ideal for platform engineers, DBAs, and SREs building internal Database-as-a-Service platforms.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Managed Services (MongoDB Atlas)](https://mongodb.com)**  
  Fully managed multi-cloud MongoDB DBaaS offering automated sharding, multi-region clusters, continuous backups, and integrated Atlas Vector Search.

- **[Aiven](https://aiven.io)**  
  Multi-cloud managed open-source data platform hosting PostgreSQL, MySQL, Valkey/Redis, Apache Kafka, ClickHouse, and OpenSearch across AWS, GCP, Azure, and DigitalOcean.

- **[ScaleGrid](https://scalegrid.io)**  
  Database-as-a-Service supporting fully managed and Bring-Your-Own-Cloud (BYOC) hosting for PostgreSQL, MySQL, MongoDB, Redis, and Greenplum.

- **[Rackspace Data Services](https://rackspace.com)**  
  Managed database operations, 24/7 DBA support, performance tuning, and high-availability hosting across cloud and dedicated environments.

- **[Percona Managed Services](https://percona.com)**  
  24/7 expert database management, monitoring, and support for open-source MySQL, PostgreSQL, MongoDB, and Valkey across any cloud or on-premises infrastructure.

- **[ObjectRocket (Rackspace)](https://objectrocket.com)**  
  Managed DBaaS specializing in high-performance MongoDB, Elasticsearch, Redis, and PostgreSQL deployments with dedicated engineering support.

- **[IBM Cloud Databases (formerly Compose)](https://ibm.com)**  
  Enterprise managed cloud database portfolio offering automated scaling, encrypted backups, and high availability for PostgreSQL, MongoDB, Redis, and Elasticsearch.

- **[mLab (now part of MongoDB Atlas)](https://mongodb.com)**  
  Pioneering cloud-hosted MongoDB DBaaS platform that merged into MongoDB Atlas to power automated cloud database clusters.

- **[Amazon Relational Database Service (AWS RDS & Aurora)](https://amazon.com)**  
  Managed cloud relational database service automating provisioning, Multi-AZ failover, read replicas, and backups for PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server.

- **[Google Cloud SQL & AlloyDB](https://google.com)**  
  Fully managed relational database services on Google Cloud providing automated replication, point-in-time recovery, IAM authentication, and zero-downtime maintenance.

## Open-Source GitHub Projects

- **[Percona Everest (`percona/everest`)](https://github.com)**  
  Apache-2.0 open-source cloud-native DBaaS control plane and web UI for provisioning and managing PostgreSQL, MySQL, and MongoDB clusters across Kubernetes clouds.

- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com)**  
  Open-source Kubernetes database control plane automating Day-2 operations, backups, scaling, and failover across 35+ engines including PostgreSQL, MySQL, MongoDB, Redis, ClickHouse, and Kafka.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF sandbox open-source Kubernetes operator managing declarative, highly available PostgreSQL clusters with native streaming replication, PITR backups, and connection pooling.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com)**  
  Production-proven open-source Kubernetes operator creating and managing self-healing PostgreSQL clusters powered by Patroni, Spilo, and pgBouncer.

- **[Crunchy Postgres for Kubernetes (`CrunchyData/postgres-operator`)](https://github.com)**  
  Apache-2.0 enterprise-grade GitOps PostgreSQL operator for Kubernetes featuring automated disaster recovery, pgBackRest, TLS, and monitoring.

- **[Percona Operator for MySQL / PXC (`percona/percona-xtradb-cluster-operator`)](https://github.com)**  
  Open-source Kubernetes operator automating deployment, synchronous multi-master replication, and scheduled backups for Percona XtraDB Cluster (MySQL).

- **[Percona Operator for MongoDB (`percona/percona-server-mongodb-operator`)](https://github.com)**  
  Apache-2.0 open-source Kubernetes operator managing production MongoDB replica sets and sharded clusters with automated PITR backups and TLS security.

- **[Bitnami / Spotahome Redis Operator (`spotahome/redis-operator`)](https://github.com)**  
  Open-source Kubernetes operator deploying and managing high-availability Redis and Sentinel topologies with automated failover.

- **[Patroni (`patroni/patroni`)](https://github.com)**  
  Industry-standard MIT-licensed Python template for high-availability PostgreSQL clustering using etcd, Consul, or Kubernetes DCS for automatic leader election and failover.

- **[pgBackRest (`pgbackrest/pgbackrest`)](https://github.com)**  
  Reliable, high-performance open-source backup and restore solution for PostgreSQL supporting parallel S3/GCS/Azure backups, incremental snapshots, and point-in-time recovery.

- **[PgBouncer (`pgbouncer/pgbouncer`)](https://github.com)**  
  Lightweight open-source connection pooler for PostgreSQL dramatically reducing memory overhead and latency for high-concurrency cloud applications.

- **[ProxySQL (`sysown/proxysql`)](https://github.com)**  
  High-performance, protocol-aware open-source MySQL proxy providing read/write query splitting, connection pooling, query caching, and transparent failover.

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated open-source database clustering system for horizontal sharding, connection pooling, and automated failover of large-scale MySQL clusters.

- **[Percona Monitoring and Management - PMM (`percona/pmm`)](https://github.com)**  
  Open-source database observability, query analytics (QAN), and health advisor platform for self-hosted PostgreSQL, MySQL, MongoDB, and Valkey fleets.

- **[Pigsty (`pgsty/pigsty`)](https://github.com)**  
  Battery-included open-source PostgreSQL distribution and RDS alternative for bare-metal Linux VMs featuring Patroni HA, pgBackRest, Prometheus/Grafana observability, and 400+ extensions.

- **[AutoBase (`vitabaks/autobase`)](https://github.com)**  
  Open-source Ansible-based Database-as-a-Service automation platform deploying production-ready, self-healing PostgreSQL clusters on cloud VMs and bare metal.

- **[Moco (`cybozu-go/moco`)](https://github.com)**  
  Open-source MySQL operator for Kubernetes built in Go using semi-synchronous GTID replication for zero-data-loss automated failover and point-in-time recovery.

### Additional Strong Open-Source Options

- **[StackGres (`ongres/stackgres`)](https://github.com)** for an AGPL-3.0 full-stack PostgreSQL distribution on Kubernetes featuring a web admin console, Patroni HA, Envoy proxy, and Prometheus metrics.
- **[Kubedb Community Edition (`kubedb/kubedb`)](https://github.com)** for running production-grade database engines on Kubernetes with unified CRD APIs.
- **[Wal-G (`wal-g/wal-g`)](https://github.com)** for fast, parallel Go archival and disaster recovery of PostgreSQL, MySQL, and MongoDB WAL logs to S3, GCS, and Azure.
- **[FerretDB (`FerretDB/FerretDB`)](https://github.com)** for an Apache-2.0 MongoDB-compatible document database proxy backed by PostgreSQL.
- **[Valkey (`valkey-io/valkey`)](https://github.com)** for the Linux Foundation BSD-3-Clause open-source fork of Redis engineered for high-throughput in-memory caching and clustering.

**Frameworks for building custom systems**: Combine **Percona Everest** or **KubeBlocks** (for multi-engine DBaaS UI/APIs) with **CloudNativePG** (for Kubernetes Postgres) or **Pigsty / AutoBase** (for VM Postgres), **pgBackRest / Wal-G** (for S3 PITR backups), and **Percona Monitoring and Management (PMM)** for a complete, internal DBaaS platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
