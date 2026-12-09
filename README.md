# Awesome-SQL-To-Nosql-Schema-Migration

# Top SQL-to-NoSQL Schema Migration Tools Ecosystem

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on Relational-to-Document/Key-Value/Graph Migration, Schema Denormalization, Real-Time CDC Replication, Data Transformation & Dual-Write Sync*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **SQL-to-NoSQL Schema Migration**. These tools convert normalized relational schemas (PostgreSQL, MySQL, Oracle, SQL Server) into denormalized document, key-value, wide-column, or graph models (MongoDB, Cassandra, DynamoDB, Elasticsearch, Neo4j), automate historical bulk loads, and maintain zero-downtime Change Data Capture (CDC) synchronization.

**Examples** include MongoDB Relational Migrator, AWS Schema Conversion Tool (SCT), Striim, Arcion (Databricks), Qlik Replicate, BryteFlow, Fivetran, Airbyte, Ispirer, and SQLines (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for real-time CDC streaming engines, SQL-to-JSON/Document ETL pipelines, relational-to-graph/search sync tools, schema transformation frameworks, and database migration utilities — ideal for database architects, data engineers, and backend teams modernizing legacy relational databases.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Relational Migrator](https://mongodb.com)**  
  Dedicated schema modeling and data migration tool that analyzes Oracle, SQL Server, MySQL, and PostgreSQL schemas, maps relational tables into embedded MongoDB documents, and executes continuous sync jobs.

- **[AWS Schema Conversion Tool (AWS SCT) & AWS DMS](https://amazon.com)**  
  Cloud migration suite that converts relational schemas and code objects and migrates data into DynamoDB, DocumentDB, or cloud relational targets.

- **[Striim](https://striim.com)**  
  Enterprise real-time data integration and streaming platform offering sub-second CDC replication and in-flight denormalization from RDBMS into MongoDB, Cosmos DB, and Cassandra.

- **[Arcion (by Databricks)](https://databricks.com)**  
  Zero-impact, agentless Change Data Capture (CDC) platform supporting high-volume SQL-to-NoSQL replication with automated schema conversion and type mapping.

- **[Qlik Replicate](https://qlik.com)**  
  Enterprise data replication and ingestion software automating continuous CDC movement from legacy relational databases into MongoDB, Kafka, and cloud data stores.

- **[BryteFlow](https://bryteflow.com)**  
  Automated no-code data replication and ELT platform featuring real-time log-based CDC and schema mapping from SQL databases to cloud and NoSQL targets.

- **[Fivetran](https://fivetran.com)**  
  Fully managed automated data movement platform providing log-based CDC connectors for syncing relational tables into cloud warehouses and document stores.

- **[Airbyte Cloud](https://airbyte.com)**  
  Managed data integration platform offering hundreds of source and destination connectors to replicate relational databases into MongoDB, Elasticsearch, and vector/NoSQL engines.

- **[Ispirer Toolkit](https://ispirer.com)**  
  Automated database and application migration software capable of converting SQL schemas, stored procedures, and data structures across heterogeneous databases.

- **[SQLines](https://sqlines.com)**  
  Specialized database migration toolset providing automated DDL schema conversion, data type mapping, and bulk data transfer across relational and NoSQL systems.

## Open-Source GitHub Projects

- **[Debezium](https://github.com)**  
  Industry-standard distributed open-source Change Data Capture (CDC) platform capturing row-level changes from PostgreSQL, MySQL, Oracle, and SQL Server as structured JSON/Avro events for NoSQL sinks.

- **[Kafka Connect (with MongoDB, Cassandra, Elasticsearch & Redis Sink Connectors)](https://github.com)**  
  Scalable open-source data integration framework pairing Debezium SQL sources with official NoSQL sink connectors for real-time document upsert and denormalization.

- **[Airbyte (Open Source)](https://github.com)**  
  Leading open-source ELT data integration platform supporting CDC replication from PostgreSQL/MySQL/MSSQL into MongoDB, Elasticsearch, Qdrant, and DynamoDB.

- **[Apache SeaTunnel](https://github.com)**  
  High-performance, distributed multi-modal data integration engine built on Flink and Spark for high-throughput batch and CDC migration from SQL to MongoDB, Cassandra, and Redis.

- **[Apache NiFi](https://github.com)**  
  Enterprise visual dataflow automation platform ideal for querying relational tables, joining/nesting records into JSON documents, and writing to NoSQL stores with provenance tracking.

- **[Benthos / Redpanda Connect](https://github.com)**  
  Declarative, stateless stream processor featuring Bloblang mapping to reshape flat SQL rows into nested JSON documents and route them into MongoDB, Redis, or Elasticsearch.

- **[pgsync](https://github.com)**  
  High-performance open-source tool for syncing relational PostgreSQL data into Elasticsearch and OpenSearch with declarative JSON schema denormalization (nested child objects/arrays).

- **[Monstache](https://github.com)**  
  Go-based real-time sync daemon that continuously tails database change streams and indexes transformed JSON documents into Elasticsearch.

- **[Tapdata (Community Edition)](https://github.com)**  
  Open-source live data platform built specifically for real-time SQL-to-NoSQL CDC replication, visual schema denormalization, and operational data hub construction.

- **[PeerDB](https://github.com)**  
  Open-source Postgres-native CDC and replication engine engineered for fast, reliable streaming of relational changes to downstream data stores and search/document targets.

- **[SymmetricDS](https://github.com)**  
  Mature open-source database replication and synchronization software supporting heterogeneous multi-master and SQL-to-NoSQL data transformations.

- **[Apache Hop](https://github.com)**  
  Metadata-driven visual data engineering platform enabling teams to design reusable relational-to-document ETL pipelines with JSON output builders and NoSQL connectors.

- **[Apache Flink (Flink CDC)](https://github.com)**  
  Distributed streaming integration framework capable of joining multiple relational CDC tables in real time and materializing denormalized views directly into MongoDB or StarRocks.

- **[dlt (data load tool)](https://github.com)**  
  Lightweight open-source Python library for building declarative data pipelines with automatic schema inference, nested JSON normalization, and incremental loading.

- **[Meltano](https://github.com)**  
  Open-source DataOps CLI built around Singer taps and targets for version-controlled SQL extraction and loading into document and cloud databases.

- **[Neo4j ETL Tool / `neomodel` / `neo4j-admin import`](https://github.com)**  
  Open-source schema mapping and bulk import utility that inspects relational JDBC schemas (foreign keys & join tables) and converts them into Neo4j property graphs.

- **[pg2mongo / SQL-to-MongoDB Migration Scripts (`pymongo` + `SQLAlchemy`)](https://github.com)**  
  Foundational open-source Python driver ecosystem widely combined with SQLAlchemy to script custom relational-to-BSON document transformations and bulk upserts.

- **[FerretDB](https://github.com)**  
  Open-source MongoDB-compatible document database proxy built on PostgreSQL, enabling teams to run NoSQL BSON/document workloads atop existing relational infrastructure.

- **[Bytebase](https://github.com)**  
  Open-source database DevSecOps and schema migration tool supporting version-controlled schema changes, SQL review, and migration workflows across PostgreSQL, MySQL, and MongoDB.

- **[Hackolade / JSON Schema & Mongoose/Prisma Schema Converters](https://github.com)**  
  Open-source JSON Schema specification and validation ecosystem used to formally define and enforce target NoSQL document structures during relational migrations.

### Additional Strong Open-Source Options

- **[Apache Spark](https://github.com)** for large-scale distributed ETL jobs joining billion-row relational tables into nested Parquet/JSON structures for NoSQL bulk loading.
- **[DuckDB](https://github.com)** for ultra-fast local SQL transformations using `struct_pack` and `list` functions to reshape flat CSV/SQL tables into nested JSON documents.
- **[Logstash](https://github.com)** for JDBC polling and aggregate filters that merge one-to-many SQL rows into single nested NoSQL documents.
- **[Hasura GraphQL Engine](https://github.com)** for exposing relational databases as nested JSON/GraphQL graphs during gradual strangler-fig migrations to NoSQL.
- **[n8n](https://github.com)** for low-code event-driven workflows syncing incremental SQL table updates into MongoDB, Firebase, Redis, or Qdrant.
