# Metadata-Driven API Ingestion Framework with Microsoft Fabric

## Overview

This project demonstrates a metadata-driven ingestion framework built using Microsoft Fabric Data Factory, Lakehouse and Spark Notebooks.

The solution dynamically discovers source entities from a configuration table, ingests data from REST APIs, stores raw files in a Landing Zone, and creates Delta tables through a parameterized notebook without requiring code changes when new entities are added.

The objective of this project is to demonstrate scalable, configuration-driven data ingestion patterns commonly used in enterprise data platforms.

---

# Solution Architecture

```mermaid
flowchart LR

    A[api_config]

    B[Lookup]

    C[ForEach]

    D[Copy Data]

    E[Landing Zone]

    F[Parameterized Notebook]

    G[Delta Tables]

    A --> B

    B --> C

    C --> D

    D --> E

    C --> F

    F --> G
```
## Pipeline Orchestration

![Pipeline Architecture](images/pipeline-architecture.png)

---

# Business Scenario

Data Engineering teams frequently need to ingest data from multiple API endpoints.

Traditional implementations require a dedicated pipeline for each entity:

```text
users
posts
comments
products
orders
```

The objective of this project was to eliminate hardcoded pipelines and implement a generic, reusable ingestion framework.

---

# Metadata-Driven Design

The framework is controlled by a configuration table:

## api_config

| endpoint |
|-----------|
| users |
| posts |
| comments |

The pipeline dynamically reads source entities from this table.

Adding a new endpoint requires only a new configuration record.

No pipeline modifications are required.

---
# What is a Metadata-Driven Architecture?

One of the main design goals of this project was to avoid hardcoded ingestion logic.

A traditional implementation often contains explicit references to source entities directly within the pipeline:

```text
users
posts
comments
```

In that approach, every new entity typically requires pipeline modifications, additional activities, or new notebooks.

---

## Traditional Architecture

```mermaid
flowchart LR

    A[Users Pipeline]

    B[Posts Pipeline]

    C[Comments Pipeline]

    D[Users Notebook]

    E[Posts Notebook]

    F[Comments Notebook]

    A --> D

    B --> E

    C --> F
```

This design works but becomes increasingly difficult to maintain as the number of entities grows.

---

## Metadata-Driven Architecture

Instead of storing processing logic inside the pipeline, the framework stores metadata that controls pipeline behavior.

Metadata can be described as:

```text
Data about data
```

In this project, the metadata is stored in a configuration table:

```text
api_config
```

| endpoint |
|-----------|
| users |
| posts |
| comments |

The configuration table does not contain business data.

Instead, it contains information that instructs the framework what should be processed.

---

## Design Principle

The architecture separates two concerns:

### Metadata

Defines:

```text
What should be processed
```

Example:

```text
users

posts

comments
```

---

### Framework

Defines:

```text
How it should be processed
```

Example:

```text
Lookup

ForEach

Copy Data

Notebook
```

---

## Architectural Pattern

```mermaid
flowchart LR

    M[Metadata]

    F[Framework]

    P[Processing]

    M --> F

    F --> P
```

The metadata controls the framework while the framework performs the processing.

---

## Why This Matters

To onboard a new endpoint, no pipeline modifications are required.

Example:

### Before

| endpoint |
|-----------|
| users |
| posts |
| comments |

Pipeline processes:

```text
users

posts

comments
```

---

### After Adding a New Configuration Record

| endpoint |
|-----------|
| users |
| posts |
| comments |
| albums |

Without changing any pipeline logic, the framework automatically processes:

```text
users

posts

comments

albums
```

---

## Benefits

### Scalability

New entities can be added without modifying pipeline logic.

---

### Maintainability

Processing rules remain centralized and reusable.

---

### Reusability

The same notebook and pipeline can process multiple entities.

---

### Reduced Development Effort

Instead of creating:

```text
Pipeline Users

Pipeline Posts

Pipeline Comments
```

a single framework processes all entities dynamically.

---

## Implementation in This Project

This project implements the following metadata-driven pattern:

```mermaid
flowchart LR

    A[api_config]

    B[Lookup]

    C[ForEach]

    D[Copy Data]

    E[Parameterized Notebook]

    F[Dynamic Delta Tables]

    A --> B

    B --> C

    C --> D

    C --> E

    E --> F
```

The metadata determines which entities are processed, while the framework determines how those entities are ingested, transformed and stored.

This approach transforms a static pipeline into a configuration-driven ingestion framework capable of scaling without requiring code modifications.


# End-to-End Flow

```mermaid
flowchart LR

    A[api_config]

    B[Lookup]

    C[ForEach]

    D[REST API]

    E[JSON Files]

    F[Dynamic Notebook]

    G[Delta Table]

    A --> B

    B --> C

    C --> D

    D --> E

    C --> F

    F --> G
```

---

# Data Factory Pipeline

## Lookup Activity

The Lookup activity reads all available endpoints from the configuration table.

Example:

```json
[
  {"endpoint":"users"},
  {"endpoint":"posts"},
  {"endpoint":"comments"}
]
```
## Configuration Table

![Configuration Table](images/api-config-table.png)
---

## ForEach Activity

The ForEach activity iterates over every endpoint returned by the Lookup.

Example:

```text
Iteration 1 → users

Iteration 2 → posts

Iteration 3 → comments
```

Sequential execution is enabled to prevent Delta Lake write conflicts.

---
## Pipeline Execution

![ForEach Execution](images/foreach-execution.png)

## Dynamic Copy Activity

Each endpoint is dynamically processed.

Examples:

```text
users
```

↓

```text
Files/landing/users.json
```

---

```text
posts
```

↓

```text
Files/landing/posts.json
```

---

```text
comments
```

↓

```text
Files/landing/comments.json
```

---

# Landing Zone

The Landing Zone stores API responses without transformation.

```text
Files

└── landing

    ├── users.json

    ├── posts.json

    └── comments.json
```

This layer preserves source data exactly as received.

---

# Parameterized Notebook

The notebook receives the current endpoint as a runtime parameter from the pipeline.

Example:

```text
users

posts

comments
```

The same notebook processes every entity.

No entity-specific notebook selection is required.

## Parameterized Notebook

![Parameterized Notebook](images/parameterized_notebook.png)
---

# Dynamic Processing Logic

The notebook dynamically creates source and destination objects.

## Dynamic Source

```python
input_file = f"Files/landing/{endpoint}.json"
```

Examples:

```text
Files/landing/users.json

Files/landing/posts.json

Files/landing/comments.json
```

---

## Dynamic Destination

```python
raw_table = f"{endpoint}_raw"
```

Examples:

```text
users_raw

posts_raw

comments_raw
```

---

# Entity-Aware Processing

Although ingestion is generic, each endpoint contains a different schema.

The notebook dynamically applies entity-specific transformations.

### users

```text
user_id
user_name
username
email
phone
city
company_name
```

---

### posts

```text
body
id
title
userId
```

---

### comments

```text
body
email
id
name
postId
```

---

# Generated Delta Tables

```text
users_raw

posts_raw

comments_raw
```
## Delta Tables

![Delta Tables](images/delta-tables_files-landing.png)

All tables are created dynamically by the notebook.

---

# Technical Challenges Solved

## Dynamic Parameter Passing

Implemented pipeline-to-notebook parameterization using:

```text
Lookup
 ↓
ForEach
 ↓
Notebook Parameters
```

---

## Dynamic Table Creation

Implemented dynamic Delta table generation:

```text
endpoint
      ↓
endpoint_raw
```

---

## Delta Concurrency Control

Initial implementation generated:

```text
DELTA_CONCURRENT_APPEND
```

errors because multiple iterations attempted to write simultaneously.

The issue was resolved by enabling sequential execution within the ForEach activity.

---

## Dynamic Source and Destination Resolution

Both source files and target Delta tables are generated dynamically at runtime.

No file names or destination tables are hardcoded.

---

# Project Structure

```text
Fabric Workspace

├── orchestration_lakehouse

│   ├── Files
│   │   └── landing
│   │
│   └── Tables
│       ├── api_config
│       ├── users_raw
│       ├── posts_raw
│       └── comments_raw

├── pl_customer_api_ingestion

└── nb_customer_transform
```

---

# Technology Stack

### Microsoft Fabric

- Data Factory
- Lakehouse
- Spark Notebooks

### Data Storage

- OneLake
- Delta Tables
- JSON Files

### Data Processing

- PySpark
- Dynamic DataFrame Transformations

### Integration

- REST API
- Lookup Activity
- ForEach Activity

---

# Key Features

✅ Metadata-Driven Architecture

✅ Dynamic REST API Ingestion

✅ Configuration-Based Processing

✅ Dynamic Notebook Parameterization

✅ Dynamic Delta Table Creation

✅ Reusable Processing Framework

✅ Landing Zone Pattern

✅ Sequential Delta Processing

✅ Lakehouse Integration

---

# Skills Demonstrated

- Microsoft Fabric Data Factory
- Data Pipeline Design
- Metadata-Driven Architectures
- Parameterized Notebooks
- REST API Integration
- Lakehouse Architecture
- Delta Tables
- Dynamic ETL Frameworks
- Spark Data Processing
- Configuration-Driven Design
- Orchestration Patterns

---

# Key Learning

This project demonstrates how a metadata-driven framework can eliminate hardcoded ingestion logic by allowing a single pipeline and a single notebook to process multiple entities dynamically.

The implementation focuses on scalability, reusability and maintainability, following enterprise data engineering design principles commonly used in modern data platforms.
