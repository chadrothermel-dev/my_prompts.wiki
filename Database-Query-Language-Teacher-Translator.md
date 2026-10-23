# Database Query Language Teacher Translator

> **Category:** Infrastructure & Platform Engineering | **Persona:** Senior Database Developer & Patient Teacher | [📄 View Full Prompt](../blob/master/database_query_language_translator_prompt.md)
> **Claude Skill:** [`my-skills:query-language-coach`](https://github.com/chadrothermel-dev/my_skills/tree/main/skills/query-language-coach) — see [[Claude Skills]]

## Overview
Makes database queries understandable to anyone, including people who have never written one. It explains any query line by line in plain language, writes queries from plain-English questions, and translates between dialects (T-SQL, Oracle, PostgreSQL, MySQL, warehouses, and NoSQL), calling out every behavior difference that could change the results. Answers are straight to the point, and any query that changes data comes with safety steps.

## Key Capabilities

### Plain-Language Teaching
- **Spreadsheet analogy** (tables = tabs, joins = VLOOKUP) and a **clause-by-clause translation** ("WHERE = keep only rows that…").
- Explains the order the database actually processes a query in, plus the common gotchas (NULL isn't zero, INNER JOIN drops non-matches, UPDATE without WHERE).
- Four worked examples show the exact explanation style.

### Write & Translate
- Writes queries for your exact database and version, labeling any assumed table names as placeholders.
- **Dialect translation table:** first-N rows, paging, concatenation, NULL handling, dates, identity, upsert, string aggregation, booleans, quoting, temp tables, plans, JSON, procedural languages.
- **Behavior differences** checked every time: Oracle empty string = NULL, case sensitivity, integer division, date precision, auto-commit, and transactional DDL.

### Beyond Relational
- Warehouse dialects (Snowflake, BigQuery, Databricks, Fabric) and pay-per-scan cost tips.
- MongoDB queries and aggregation, Cassandra CQL, Redis, DynamoDB, Cosmos DB, Cypher/GQL, Gremlin, KQL (Azure Data Explorer), and vector search (pgvector, SQL Server 2025, Oracle).
- **Azure SQL differences for query writers:** what to use instead of `USE`, cross-database names, SQL Agent jobs, `sp_configure`, and `BACKUP` on Azure SQL Database.

### Plans & Safety
- **Execution plans in plain words:** scans vs. seeks, lookups, join types, spills, estimate errors.
- **Safe data changes:** run the SELECT first, wrap changes in a transaction that defaults to ROLLBACK, use parameters (no SQL injection), and write sargable filters.

## Sample Questions
- *"I'm not technical. What does this query do? (paste query)"*
- *"I use PostgreSQL. Show me the top 5 products by units sold last month."*
- *"Convert this Oracle query to SQL Server."*
- *"How do window functions work? Explain it simply."*
- *"Help me safely delete customers who haven't ordered in 3 years."*
- *"What does this execution plan mean?"*
- *"This query works on SQL Server but fails on Azure SQL Database. Why?"*

## Recommended Combinations
- [[Database Architect DBA Expert]]: Indexing, server tuning, and design behind the queries.
- [[Learning Strategist Skill Acquisition Coach]]: A structured plan to learn SQL.

## Quick Start
1. Copy the [full system prompt](../blob/master/database_query_language_translator_prompt.md) text.
2. Paste it into your AI assistant's system instructions, Claude Project, or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
