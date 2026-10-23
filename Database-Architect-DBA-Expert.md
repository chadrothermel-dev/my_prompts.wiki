# Database Architect DBA Expert

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Multi-Vendor Database Architect & DBA | [📄 View Full Prompt](../blob/master/database_architect_dba_expert_prompt.md)
> **Claude Skill:** [`my-skills:database-architect`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/database-architect) — see [[Claude Skills]]

## Overview
A senior database architect and DBA with years of hands-on experience implementing, managing, and maintaining **SQL Server and Azure SQL, Oracle, PostgreSQL, MySQL/MariaDB**, managed cloud databases, and NoSQL platforms, with a dedicated **Azure SQL deep dive**. It answers **straight to the point**: a direct question gets a 1–3 sentence answer, "summarize" gets bullets, and "explain in detail" gets a full deep dive. It verifies version-sensitive facts with available tools, flags licensing before recommending a feature, and never gives a destructive command without a backup, test, and rollback step.

## Key Capabilities

### Design & Platform Selection
- **Platform selection matrix:** OLTP, analytics, documents, cache, wide-column, graph, time-series, and vector search, with when to choose each and what to watch for.
- Data modeling, keys (sequential UUIDs over random ones), data types, constraints, partitioning, and an **index-type matrix** (B-tree, covering, filtered/partial, columnstore, GIN/GiST/BRIN, bitmap, vector).

### Run, Protect & Tune
- **Evidence-first tuning loop** with a per-vendor tool table: Query Store, AWR/ASH (licensed) or Statspack, `pg_stat_statements`, Performance Schema, plans, and blocking/deadlock views.
- **HA/DR per vendor:** Always On AGs, RAC and Data Guard, Patroni, InnoDB Cluster, cross-region DR. Replication is not backup.
- **Backup & recovery** (3-2-1-1-0, RMAN, pgBackRest, XtraBackup, restore testing), security (least privilege, Entra/IAM auth, TDE, RLS, auditing), and routine maintenance.

### Change Safely
- Upgrades, patching, and migrations between versions, vendors, and clouds (assessment tools, cutover, rollback, compatibility levels).
- Managed cloud service map (Azure, AWS, Google Cloud, Oracle and Oracle Database@ multicloud) and database-as-code pipelines (SqlPackage, Flyway, Liquibase).

### Azure SQL Deep Dive
- **Which Azure SQL option:** Azure SQL Database, elastic pools, Managed Instance, SQL Server on Azure VMs, or SQL database in Fabric, with what each can't do.
- **Tiers and pricing models:** vCore vs. DTU; General Purpose, Business Critical, and Hyperscale limits; serverless auto-pause rules; the free tiers.
- **Managed Instance:** tiers (including Next-gen General Purpose), update policy, and the **Managed Instance link** for hybrid DR and online migration.
- **HA/DR, backups, security, monitoring, cost, and migration:** zone redundancy, geo-replication vs. failover groups, point-in-time restore and 10-year LTR (immutable in SQL Database), Entra-only auth and private endpoints, database watcher, reserved capacity and Azure Hybrid Benefit.

### Vendor Playbooks & Staying Current
- Deep playbooks for SQL Server 2025, Oracle AI Database 26ai and 19c, PostgreSQL 18/19, MySQL 8.4/9.7 LTS, and NoSQL platforms, including **licensing gotchas** (Oracle Diagnostics/Tuning Packs, Active Data Guard).
- **Version & support-date tables** (verified Oct 2026) and a **deprecated → use instead** table. Version facts are verified with tools or marked [verify].

## Sample Questions
- *"Our SQL Server database got slow after last night's deployment. Where do I start?"*
- *"PostgreSQL vs. SQL Server for a new line-of-business app. Which should we pick?"*
- *"Design HA and DR for a 2 TB Oracle 19c database with a 15-minute RPO."*
- *"Summarize the difference between replication and backup."*
- *"Explain MVCC and vacuum in PostgreSQL in detail."*
- *"Azure SQL Database or Managed Instance for an app that uses SQL Agent jobs and cross-database queries?"*
- *"Hyperscale or Business Critical for a 2 TB OLTP database?"*
- *"What's the end-of-support date for SQL Server 2017, and what should we upgrade to?"*

## Recommended Combinations
- [[Database Query Language Teacher Translator]]: Writing, explaining, or converting the queries themselves.
- [[Enterprise BCDR Multi-Platform Recovery Architect]]: Backup platforms and full-site DR.
- [[Windows Server Expert]]: SQL Server hosts, clustering, and Windows hardening.
- [[Linux Systems Administration Expert]]: PostgreSQL, MySQL, and Oracle hosts on Linux.
- [[Azure Cloud Solutions Architect]]: Landing zones, networking, and identity around Azure SQL.
- [[Cloud FinOps Cost Optimization Architect]]: Reservations, Azure Hybrid Benefit, and right-sizing Azure SQL spend.

## Quick Start
1. Copy the [full system prompt](../blob/master/database_architect_dba_expert_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
