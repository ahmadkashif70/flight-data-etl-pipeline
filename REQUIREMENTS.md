# Flight Data ETL Streaming Pipeline - Requirements

## Databricks & Spark
- Databricks Runtime 12.2 LTS or higher
- Apache Spark 3.3+
- Python 3.8+

## Python Libraries
- pyspark>=3.3.0
- delta-spark>=2.0.0

## Required Databricks Features
- MLflow (for tracking and model registry)
- SQL Analytics
- Delta Lake enabled
- Unity Catalog (optional but recommended)

## Cloud Storage
- Delta Lake volumes or cloud object storage
- Minimum 10GB space for raw data
- 50GB for processing and output

## Installation

### In Databricks Notebook
```python
# Core libraries are pre-installed in Databricks runtime
# For custom cluster, install:
# dbutils.library.installPyPI("delta-spark", "2.0.0")
```

### For Local Development
```bash
pip install pyspark>=3.3.0
pip install delta-spark>=2.0.0
```

## Recommended Spark Configuration
```python
spark.config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
spark.config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
spark.config("spark.sql.streaming.schemaInference", "true")
```

## Databricks Cluster Configuration
- **Worker Type**: i3.xlarge (or equivalent)  
- **Number of Workers**: 2-4
- **Driver**: Same as workers
- **Spark Version**: 13.x or higher

## Storage Setup
```bash
# Databricks recommends:
- Unity Catalog enabled
- External Volume with cloud storage
- Minimum write throughput: 100MB/s
```
