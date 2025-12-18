# Azure Cloud Data Analytics Pipeline 

## Project Overview
Built an end-to-end cloud data analytics solution on Microsoft Azure, demonstrating enterprise-level data engineering practices from ingestion through visualization.

## Architecture & Components

### Data Flow
```mermaid
graph TB
    subgraph "1. Data Source"
        A[Cleaned CSV File<br/>Online Retail Data]
    end
    
    subgraph "2. Storage Layer"
        B[Azure Blob Storage<br/>Container: clean-data-ingestion]
    end
    
    subgraph "3. ETL Pipeline"
        C[Azure Data Factory<br/>Copy Data Pipeline]
    end
    
    subgraph "4. Database Layer"
        D[Azure SQL Database<br/>sql-retail-warehouse]
        E[DimCustomer Table]
        F[FactSales Table]
        G[Sales View]
    end
    
    subgraph "5. Reporting"
        H[Power BI Dashboard<br/>Sales Analytics]
    end
    
    subgraph "Security"
        I[Firewall Rules<br/>RBAC Controls]
    end
    
    %% Flow
    A -->|Upload| B
    B -->|Extract| C
    C -->|Load| D
    D --> E
    D --> F
    E --> G
    F --> G
    G -->|Query| H
    I -.->|Protects| D
    I -.->|Protects| B
    
    %% Styling
    classDef storage fill:#0078D4,stroke:#004578,color:#fff
    classDef process fill:#FFB900,stroke:#AA7A00,color:#000
    classDef database fill:#00BCF2,stroke:#0086B3,color:#fff
    classDef security fill:#E81123,stroke:#A00C1C,color:#fff
    classDef viz fill:#7FBA00,stroke:#5A8500,color:#fff
    
    class B storage
    class C process
    class D,E,F,G database
    class I security
    class H viz
```

### Technologies Used
- **Storage**: Azure Blob Storage (LRS)
- **ETL/Orchestration**: Azure Data Factory
- **Database**: Azure SQL Database (Basic 5 DTU)
- **Visualization**: Power BI Desktop
- **Security**: RBAC, SQL Server Firewall Rules

## Technical Implementation

### 1. Data Ingestion Layer
**Challenge**: Regional capacity constraints during initial deployment
- Implemented Azure Blob Storage with container `clean-data-ingestion`
- Configured public access with IP restrictions for development security
- Enabled soft delete and blob versioning for data protection
- **Optimization**: Selected LRS redundancy to minimize costs while maintaining data integrity

### 2. ETL Pipeline Architecture
**Built using Azure Data Factory**
- Created linked services connecting Blob Storage (source) and SQL Database (sink)
- Implemented Copy Data activity with fault tolerance for incompatible rows
- Configured error handling to skip bad rows without halting entire pipeline
- Successfully transferred and validated data loads

### 3. Data Warehouse Design
**Normalized Star Schema**
- Designed dimension table: `DimCustomer`
- Designed fact table: `FactSales`
- Created aggregated view: `V_Aggregated_Sales` for analytical queries
- Applied surrogate keys to handle primary key violations
- Used `TRY_CONVERT()` for safe data type transformations

### 4. Data Transformation Logic
**T-SQL Transformations**
- Populated dimension tables with cleaned customer data
- Loaded 3,000 transactional records into fact table (optimized for compute tier)
- Implemented column mapping corrections for data type mismatches
- Expanded string columns (NVARCHAR(400)) to prevent truncation errors

### 5. Business Intelligence Dashboard
**Power BI Visualizations**
- Regional Sales Heatmap (geographic analysis)
- Monthly Sales Trends (time-series analysis)
- Customer Demographics Breakdown
- Real-time connection to Azure SQL Database

### 6. Security & Access Control
**Multi-layer Security Implementation**
- Configured SQL Server firewall rules for Azure services and client IPs
- Implemented Role-Based Access Control (RBAC) at Resource Group level
- Assigned Reader roles for monitoring without modification privileges
- Network access policies on storage accounts

## Problem-Solving Examples

### Issue 1: Region Availability
**Problem**: East US region capacity error during resource deployment
**Solution**: Pivoted to West US 3 region, demonstrated adaptability in cloud resource management under constraints

### Issue 2: Data Loading Errors
**Problems Encountered**:
- Primary key violations from duplicate invoices
- Data type conversion failures
- String truncation in description fields

**Solutions Implemented**:
- Introduced surrogate keys in FactSales table
- Applied defensive programming with `TRY_CONVERT()` functions
- Adjusted schema with appropriate column sizes

### Issue 3: Performance Optimization
**Problem**: Timeout errors with full dataset (300k rows) on Basic tier
**Solution**: Limited initial load to 3,000 rows, matching compute capacity to cost constraints

## Cost Optimization Strategy
- Selected Basic (5 DTU) SQL Database tier - lowest cost managed option
- Chose LRS over geo-redundant storage for development workloads
- Implemented resource deletion post-validation to eliminate idle costs
- Balanced functionality with minimal billing footprint

## Key Learnings & Cloud Competencies

### Technical Skills Demonstrated
1. **Cloud Architecture**: Designed multi-service data pipeline following Azure best practices
2. **Data Engineering**: ETL development, schema normalization, data quality handling
3. **Security**: Implemented defense-in-depth with RBAC and network controls
4. **Cost Management**: Selected appropriate service tiers aligned with project requirements
5. **Troubleshooting**: Resolved deployment, data integrity, and performance issues

### Cloud Development Principles Applied
- **Resource Organization**: Logical grouping via Resource Groups
- **Error Handling**: Fault-tolerant pipeline design
- **Monitoring**: Pipeline run validation and data verification
- **Clean-up**: Proper resource deprovisioning

## Author: Aryan Rudani


## Project Repository
*Note: Source data and school documentation remain confidential per academic policy. This portfolio piece focuses on technical implementation and problem-solving methodology.*

---

## Skills Summary
`Azure Blob Storage` `Azure Data Factory` `Azure SQL Database` `Power BI` `T-SQL` `ETL Pipelines` `Star Schema` `Data Modeling` `RBAC` `Cost Optimization` `Cloud Security` `Data Visualization`
