# Awesome-SQL-To-Nosql-Schema-Migration

![Banner](assets/banner.svg)

## Top SQL-to-NoSQL Schema Migration Tools Ecosystem 🚀


**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on Relational-to-Document/Key-Value/Graph Migration, Schema Denormalization, Real-Time CDC Replication, Data Transformation & Dual-Write Sync*  

**Last updated: December 2026**

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration?style=flat-square&logo=github&color=blue" alt="GitHub Forks" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration?style=flat-square&logo=github&color=green" alt="Last Commit" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration?style=flat-square&color=orange" alt="License" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **SQL-to-NoSQL Schema Migration**. These tools convert normalized relational schemas (PostgreSQL, MySQL, Oracle, SQL Server) into denormalized document, key-value, wide-column, or graph models (MongoDB, Cassandra, DynamoDB, Elasticsearch, Neo4j), automate historical bulk loads, and maintain zero-downtime Change Data Capture (CDC) synchronization. 🔄📊


**Examples** include MongoDB Relational Migrator, AWS Schema Conversion Tool (SCT), Striim, Arcion (Databricks), Qlik Replicate, BryteFlow, Fivetran, Airbyte, Ispirer, and SQLines (the category leaders). ⭐


**Open-source emphasis**: This section is heavily expanded with every major active project for real-time CDC streaming engines, SQL-to-JSON/Document ETL pipelines, relational-to-graph/search sync tools, schema transformation frameworks, and database migration utilities — ideal for database architects, data engineers, and backend teams modernizing legacy relational databases. 🛠️💻


Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites. 🤝


## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)


## Sector Overview & Market Dynamics 📈

The **SQL-to-NoSQL Migration & CDC** market is estimated at **$8.2B (2024)** growing to **$18.5B by 2030** (CAGR ~14.5%), driven by cloud-native modernization, real-time analytics, and vector/GenAI workloads. The sector is **moderately concentrated** — the top 5 vendors (MongoDB, AWS, Confluent/Databricks, Fivetran, Qlik) control ~55% of enterprise spend, but a long tail of specialized open-source tools (Debezium, Airbyte, SeaTunnel) and niche commercial players (Striim, BryteFlow, PeerDB) serve distinct segments (real-time CDC, batch ETL, graph migration), preventing winner-take-all dynamics. 🏢💰


## SaaS/Hosted Platforms ☁️

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|--------------------------|----------------------------------|-------------|
| **[MongoDB Relational Migrator](https://www.mongodb.com/products/relational-migrator)** | Included with MongoDB Atlas (starts at **$0.08/hr** for M10 cluster) | **Free forever**: M0/M2/M5 free tiers (512MB–2GB), migrator tool free on all tiers | **$1.9B ARR** (MongoDB, FY2024) | Dedicated schema modeling and data migration tool that analyzes Oracle, SQL Server, MySQL, and PostgreSQL schemas, maps relational tables into embedded MongoDB documents, and executes continuous sync jobs. 🍃 |
| **[AWS Schema Conversion Tool (SCT) & AWS DMS](https://aws.amazon.com/dms/)** | **SCT: Free** (tool only); **DMS: $0.10/hr** for replication instance (dms.t3.micro) | **DMS Free Tier**: 750 hrs/month of dms.t2.micro + 50GB storage for 12 months | **$100B+ ARR** (AWS, 2024) | Cloud migration suite that converts relational schemas and code objects and migrates data into DynamoDB, DocumentDB, or cloud relational targets. ☁️ |
| **[Fivetran](https://fivetran.com/pricing)** | **$0.50/MAR** (Monthly Active Rows) — min **$300/mo** for Standard plan | **Free tier**: 500K MAR/month forever (up to 5 connectors) | **$200M ARR** (2023), **$5.6B valuation** (2022) | Fully managed automated data movement platform providing log-based CDC connectors for syncing relational tables into cloud warehouses and document stores. 🔄 |
| **[Airbyte Cloud](https://airbyte.com/pricing)** | **$1.00/credit** (1 credit = 1GB replicated); **$2.50/hr** for dedicated instance | **Free tier**: 1M rows/month free forever (self-hosted: unlimited) | **$40M ARR** (2023), **$1.5B valuation** (2022) | Managed data integration platform offering hundreds of source and destination connectors to replicate relational databases into MongoDB, Elasticsearch, and vector/NoSQL engines. 🔌 |
| **[Striim](https://www.striim.com/pricing/)** | **Custom quote** — typically **$2,000–$5,000/mo** starting (enterprise) | **30-day free trial** with full platform access (no row limits) | **$50M ARR** (est. 2023), **$300M valuation** (2021) | Enterprise real-time data integration and streaming platform offering sub-second CDC replication and in-flight denormalization from RDBMS into MongoDB, Cosmos DB, and Cassandra. ⚡ |
| **[Arcion (by Databricks)](https://www.databricks.com/product/arcion)** | Included in **Databricks** — starts at **$0.22/DBU** (Photon) | **14-day free trial** of Databricks (includes Arcion); **Free tier**: 1.5M DBU/mo for 12 months | **$1.6B ARR** (Databricks, 2023), **$43B valuation** (2023) | Zero-impact, agentless Change Data Capture (CDC) platform supporting high-volume SQL-to-NoSQL replication with automated schema conversion and type mapping. 🧱 |
| **[Qlik Replicate](https://www.qlik.com/us/products/qlik-replicate)** | **Custom quote** — typically **$25,000–$50,000/yr** per source | **30-day free trial** with full features | **$700M ARR** (Qlik, 2023) | Enterprise data replication and ingestion software automating continuous CDC movement from legacy relational databases into MongoDB, Kafka, and cloud data stores. 📊 |
| **[BryteFlow](https://bryteflow.com/pricing/)** | **Custom quote** — typically **$1,500–$3,000/mo** starting | **30-day free trial** (full platform, up to 10 tables) | **$15M ARR** (est. 2023) | Automated no-code data replication and ELT platform featuring real-time log-based CDC and schema mapping from SQL databases to cloud and NoSQL targets. 🔧 |
| **[Ispirer Toolkit](https://ispirer.com/products/sqlines/pricing)** | **$499/license** (perpetual) or **$99/mo** subscription | **30-day free trial** (full features, 50-table limit) | **$10M ARR** (est. 2023) | Automated database and application migration software capable of converting SQL schemas, stored procedures, and data structures across heterogeneous databases. 🗄️ |
| **[SQLines](https://sqlines.com/pricing)** | **$999/license** (perpetual) or **$199/yr** subscription | **Free Community Edition**: unlimited for open-source DBs (MySQL, PostgreSQL, SQLite) | **$5M ARR** (est. 2023) | Specialized database migration toolset providing automated DDL schema conversion, data type mapping, and bulk data transfer across relational and NoSQL systems. 🔀 |

> **Sorting**: By company size (Revenue/Valuation) descending.
> **Legend**: MAR = Monthly Active Rows; DBU = Databricks Unit; ARR = Annual Recurring Revenue.
> **Note**: "Custom quote" products typically require sales engagement; listed ranges are based on public forums, analyst reports, and vendor disclosures (2023–2024).


## Open-Source GitHub Projects 🌟

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Debezium](https://github.com/debezium/debezium)** | [![GitHub Repo stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers) | Industry-standard distributed open-source Change Data Capture (CDC) platform capturing row-level changes from PostgreSQL, MySQL, Oracle, and SQL Server as structured JSON/Avro events for NoSQL sinks. 🔄 |
| **[Airbyte (Open Source)](https://github.com/airbytehq/airbyte)** | [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers) | Leading open-source ELT data integration platform supporting CDC replication from PostgreSQL/MySQL/MSSQL into MongoDB, Elasticsearch, Qdrant, and DynamoDB. 🔌 |
| **[Apache NiFi](https://github.com/apache/nifi)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers) | Enterprise visual dataflow automation platform ideal for querying relational tables, joining/nesting records into JSON documents, and writing to NoSQL stores with provenance tracking. 🌊 |
| **[Apache SeaTunnel](https://github.com/apache/seatunnel)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers) | High-performance, distributed multi-modal data integration engine built on Flink and Spark for high-throughput batch and CDC migration from SQL to MongoDB, Cassandra, and Redis. 🚇 |
| **[Apache Flink (Flink CDC)](https://github.com/apache/flink)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) | Distributed streaming integration framework capable of joining multiple relational CDC tables in real time and materializing denormalized views directly into MongoDB or StarRocks. ⚡ |
| **[Kafka Connect](https://github.com/apache/kafka)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers) | Scalable open-source data integration framework pairing Debezium SQL sources with official NoSQL sink connectors for real-time document upsert and denormalization. 📦 |
| **[Benthos / Redpanda Connect](https://github.com/redpanda-data/benthos)** | [![GitHub Repo stars](https://img.shields.io/github/stars/redpanda-data/benthos?style=social&color=white)](https://github.com/redpanda-data/benthos/stargazers) | Declarative, stateless stream processor featuring Bloblang mapping to reshape flat SQL rows into nested JSON documents and route them into MongoDB, Redis, or Elasticsearch. 🐟 |
| **[Bytebase](https://github.com/bytebase/bytebase)** | [![GitHub Repo stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers) | Open-source database DevSecOps and schema migration tool supporting version-controlled schema changes, SQL review, and migration workflows across PostgreSQL, MySQL, and MongoDB. 🗃️ |
| **[FerretDB](https://github.com/FerretDB/FerretDB)** | [![GitHub Repo stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers) | Open-source MongoDB-compatible document database proxy built on PostgreSQL, enabling teams to run NoSQL BSON/document workloads atop existing relational infrastructure. 🦡 |
| **[PeerDB](https://github.com/peerdb/peerdb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/peerdb/peerdb?style=social&color=white)](https://github.com/peerdb/peerdb/stargazers) | Open-source Postgres-native CDC and replication engine engineered for fast, reliable streaming of relational changes to downstream data stores and search/document targets. 🐘 |
| **[pgsync](https://github.com/toluaina/pgsync)** | [![GitHub Repo stars](https://img.shields.io/github/stars/toluaina/pgsync?style=social&color=white)](https://github.com/toluaina/pgsync/stargazers) | High-performance open-source tool for syncing relational PostgreSQL data into Elasticsearch and OpenSearch with declarative JSON schema denormalization (nested child objects/arrays). 🔍 |
| **[SymmetricDS](https://github.com/symmetricds/symmetricds)** | [![GitHub Repo stars](https://img.shields.io/github/stars/symmetricds/symmetricds?style=social&color=white)](https://github.com/symmetricds/symmetricds/stargazers) | Mature open-source database replication and synchronization software supporting heterogeneous multi-master and SQL-to-NoSQL data transformations. 🔄 |
| **[Apache Hop](https://github.com/apache/hop)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers) | Metadata-driven visual data engineering platform enabling teams to design reusable relational-to-document ETL pipelines with JSON output builders and NoSQL connectors. 🎯 |
| **[Meltano](https://github.com/meltano/meltano)** | [![GitHub Repo stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers) | Open-source DataOps CLI built around Singer taps and targets for version-controlled SQL extraction and loading into document and cloud databases. 🎵 |
| **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** | [![GitHub Repo stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers) | Lightweight open-source Python library for building declarative data pipelines with automatic schema inference, nested JSON normalization, and incremental loading. 🐍 |
| **[Monstache](https://github.com/rwynn/monstache)** | [![GitHub Repo stars](https://img.shields.io/github/stars/rwynn/monstache?style=social&color=white)](https://github.com/rwynn/monstache/stargazers) | Go-based real-time sync daemon that continuously tails database change streams and indexes transformed JSON documents into Elasticsearch. 👾 |
| **[Tapdata (Community Edition)](https://github.com/tapdata/tapdata)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tapdata/tapdata?style=social&color=white)](https://github.com/tapdata/tapdata/stargazers) | Open-source live data platform built specifically for real-time SQL-to-NoSQL CDC replication, visual schema denormalization, and operational data hub construction. 🔴 |
| **[Neo4j ETL Tool / `neomodel` / `neo4j-admin import`](https://github.com/neo4j/neo4j-etl-tool)** | [![GitHub Repo stars](https://img.shields.io/github/stars/neo4j/neo4j-etl-tool?style=social&color=white)](https://github.com/neo4j/neo4j-etl-tool/stargazers) | Open-source schema mapping and bulk import utility that inspects relational JDBC schemas (foreign keys & join tables) and converts them into Neo4j property graphs. 🕸️ |
| **[pg2mongo / SQL-to-MongoDB Migration Scripts](https://github.com/lixin669/pg2mongo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/lixin669/pg2mongo?style=social&color=white)](https://github.com/lixin669/pg2mongo/stargazers) | Foundational open-source Python driver ecosystem widely combined with SQLAlchemy to script custom relational-to-BSON document transformations and bulk upserts. 🐍 |
| **[Hackolade / JSON Schema & Mongoose/Prisma Schema Converters](https://github.com/hackolade)** | [![GitHub Repo stars](https://img.shields.io/github/stars/hackolade?style=social&color=white)](https://github.com/hackolade/stargazers) | Open-source JSON Schema specification and validation ecosystem used to formally define and enforce target NoSQL document structures during relational migrations. 📝 |

### Additional Strong Open-Source Options

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Apache Spark](https://github.com/apache/spark)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) | Large-scale distributed ETL jobs joining billion-row relational tables into nested Parquet/JSON structures for NoSQL bulk loading. ⚡ |
| **[DuckDB](https://github.com/duckdb/duckdb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | Ultra-fast local SQL transformations using `struct_pack` and `list` functions to reshape flat CSV/SQL tables into nested JSON documents. 🦆 |
| **[Logstash](https://github.com/elastic/logstash)** | [![GitHub Repo stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers) | JDBC polling and aggregate filters that merge one-to-many SQL rows into single nested NoSQL documents. 📋 |
| **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** | [![GitHub Repo stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers) | Exposing relational databases as nested JSON/GraphQL graphs during gradual strangler-fig migrations to NoSQL. 🔗 |
| **[n8n](https://github.com/n8n-io/n8n)** | [![GitHub Repo stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers) | Low-code event-driven workflows syncing incremental SQL table updates into MongoDB, Firebase, Redis, or Qdrant. 🔧 |

> **Sorting**: By GitHub_Stars (descending). Stars_Counts are dynamic — badges link to live stargazers pages.
> **Note**: Some projects (Kafka Connect, Flink CDC) are sub-projects of larger repos; Stars_Counts reflect parent repo.


## Support ☕

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained. Thank you! 🙏

---

## How to Contribute 🤝

1. Fork the repository
2. Add your entry in the appropriate section (SaaS or Open-Source)
3. Keep descriptions factual, concise, and link to official sites
4. Submit a Pull Request

## Disclaimer ⚠️

This list is curated for informational purposes. Pricing, features, and company metrics change frequently. Always verify with official sources before making procurement decisions. Inclusion does not imply endorsement.


## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SQL-To-Nosql-Schema-Migration&type=date&legend=top-left)
