# Flight Data ETL Streaming Pipeline

A comprehensive, production-grade data pipeline for ingesting, processing, and analyzing flight data using Apache Spark Structured Streaming on Databricks. This project demonstrates advanced ETL patterns, real-time stream processing, and multi-layer data architecture (Bronze-Silver-Gold medallion pattern).

## 📋 Project Overview

This project implements a complete end-to-end ETL solution for processing flight delay data across multiple Middle Eastern airports. It showcases:

- **Real-time data ingestion** from multiple sources
- **Stream processing** with Apache Spark Structured Streaming
- **Data quality transformations** (Bronze → Silver layer)
- **Analytical aggregations** (Silver → Gold layer)
- **Multiple output formats** for different analytical needs
- **Change Data Capture (CDC)** for incremental data updates

## 🏗️ Architecture

### Medallion Pattern Implementation

```
Bronze Layer (Raw)
    ↓
Silver Layer (Cleaned & Deduplicated)
    ↓
Gold Layer (Business Analytics)
```

### Layers

- **Bronze**: Raw flight data ingestion with minimal transformations
- **Silver**: Data cleansing, validation, and enrichment with reference data
- **Gold**: Business-level aggregations (monthly, biweekly, hourly, max delays)

## 📁 Project Structure

```
flight-data-etl-pipeline/
├── README.md                           # Project documentation
├── flight_data_generation.ipynb        # Data generation & ingestion module
├── stream_processing_pipeline.ipynb    # Core ETL transformations
├── flight_analytics_pipeline.ipynb     # Analytics & BI outputs
└── advanced_stream_processing.ipynb    # Advanced streaming patterns
```

## 📓 Notebooks

### 1. **flight_data_generation.ipynb**
Generates synthetic flight data and ingests it into landing zones.

**Key Features:**
- Generates realistic flight records with delays and distances
- Creates multiple data batches for streaming simulation
- Supports Change Data Capture (CDC) scenarios
- Includes reference data generation (IATA codes, airport locations)

**Output:** CSV files in flight landing zone and CDC zones

---

### 2. **stream_processing_pipeline.ipynb**
Core ETL pipeline implementing the Bronze-Silver-Gold layers.

**Key Features:**
- Bronze layer ingestion from cloud files
- Schema inference and validation
- Data quality checks and deduplication
- Reference data joins (airport information enrichment)
- Multiple aggregation paths:
  - Monthly statistics
  - Biweekly performance metrics
  - Hourly trends
  - Maximum delay tracking

**Input:** Flight data from landing zones  
**Output:** Structured streaming tables in Bronze, Silver, and Gold layers

---

### 3. **flight_analytics_pipeline.ipynb**
Business analytics and insights generation.

**Key Features:**
- Flight delay analysis and distributions
- Route performance comparisons
- Airport-level statistics
- Time-series analysis
- Interactive visualizations
- Export-ready analytics queries

**Input:** Gold layer analytics tables  
**Output:** Business insights, dashboards, and reports

---

### 4. **advanced_stream_processing.ipynb**
Advanced streaming patterns and optimizations.

**Key Features:**
- Windowing operations for time-based aggregations
- Watermarking for event-time processing
- Complex state management
- Stream-stream joins
- Performance optimization techniques

**Input:** Multiple streaming sources  
**Output:** Advanced analytical features and real-time metrics

## 🚀 Getting Started

### Prerequisites

- Databricks workspace with Spark 3.1+
- Python 3.8+
- Cloud storage access (Delta Lake or cloud file systems)
- Sufficient cluster capacity

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/flight-data-etl-pipeline.git
   cd flight-data-etl-pipeline
   ```

2. **Upload notebooks to Databricks**
   - Import all `.ipynb` files into your Databricks workspace
   - Or use Databricks CLI:
     ```bash
     databricks workspace mkdirs /flight-etl
     databricks workspace import_dir . /flight-etl --language PYTHON
     ```

3. **Configure storage paths** (in each notebook)
   - Update `volume_path` to your Databricks volume location
   - Update `catalog_name` to your Unity Catalog name
   - Ensure proper credentials and permissions

4. **Create source data** (Optional)
   - Run `flight_data_generation.ipynb` to create initial datasets
   - Or provide your own flight data in CSV format

5. **Execute the pipeline**
   - Start with `flight_data_generation.ipynb` to seed data
   - Run `stream_processing_pipeline.ipynb` for ETL transformations
   - Execute `flight_analytics_pipeline.ipynb` for analytics
   - Try `advanced_stream_processing.ipynb` for advanced patterns

## 📊 Data Schema

### Flight Data Format
```
date: STRING          # Flight date (YYYY-MM-DD)
delay: STRING         # Delay in minutes
distance: STRING      # Flight distance in km
origin: STRING        # IATA code (e.g., LHE, DXB)
destination: STRING   # IATA code
```

### Airport Coverage
Supports major Middle Eastern airports:
- **LHE** - Lahore Int'l, Pakistan
- **DXB** - Dubai Int'l, UAE
- **DOH** - Hamad Int'l, Qatar
- **RUH** - King Fahd Int'l, Saudi Arabia
- **AUH** - Abu Dhabi Int'l, UAE
- **KWI** - Kuwait Int'l, Kuwait
- **JED** - King Abdulaziz Int'l, Saudi Arabia

## 🔄 Data Flow

```
Raw Flight Data
      ↓
Flight Data Generation
      ↓
Landing Zone (CSV)
      ↓
Bronze Layer (Stream Ingestion)
      ↓
Silver Layer (Transformation & Cleansing)
      ↓
      ├→ Gold Monthly Analytics
      ├→ Gold Biweekly Analytics
      ├→ Gold Hourly Metrics
      └→ Gold Max Delay Tracking
      ↓
Analytics & BI Outputs
```

## ⚙️ Configuration

Key configuration parameters in each notebook:

```python
# Storage Configuration
volume_path = "/Volumes/your-catalog/default/temp"
flight_landing_zone = f"{volume_path}/flight_landing_zone"

# Batch Processing
maxFilesPerTrigger = 1  # Controls throughput

# Checkpoints
checkpoint_dir = f"{volume_path}/checkpoints/"
```

## 🎯 Use Cases

- **Real-time delay prediction and monitoring**
- **Route performance optimization**
- **Airport capacity planning**
- **Airline operational analytics**
- **Historical trend analysis**
- **Streaming data pipeline reference implementation**

## 📈 Performance Features

- **Checkpoint management** for fault tolerance and exactly-once semantics
- **Partitioned outputs** for optimal query performance
- **Streaming aggregations** for efficient incremental updates
- **Delta Lake** integration for ACID compliance
- **Cloud-native architecture** leveraging managed services

## 🔒 Data Quality

The pipeline includes:
- Schema validation
- Duplicate detection and removal
- Null value handling
- Data type validation
- Reference data reconciliation
- Anomaly detection capabilities

## 📚 Key Technologies

- **Apache Spark 3.x** - Distributed computing and streaming
- **Databricks** - Managed Spark platform
- **Delta Lake** - ACID data lake
- **Python** - Programming language
- **Structured Streaming** - Real-time data processing

## 🧪 Testing

Run individual notebooks in sequence or test specific sections:

```python
# Test data generation
%run ./flight_data_generation

# Test streaming pipeline
%run ./stream_processing_pipeline

# Verify output
SELECT COUNT(*) FROM gold_monthly_stats
```

## 📝 SQL Queries

Example analytics queries:

```sql
-- Top delayed routes
SELECT origin, destination, AVG(delay) as avg_delay
FROM flight_silver
GROUP BY origin, destination
ORDER BY avg_delay DESC;

-- Airport traffic analysis  
SELECT origin, COUNT(*) as flight_count
FROM flight_silver
GROUP BY origin
ORDER BY flight_count DESC;
```

## 🔧 Troubleshooting

### Common Issues

1. **Schema mismatch errors**
   - Verify CSV header matches schema definition
   - Check data types align with StructType

2. **Checkpoint errors**
   - Clear checkpoint directory if schema changes
   - Ensure sufficient disk space

3. **Permission errors**
   - Verify volume access permissions
   - Check Unity Catalog credentials

4. **Streaming lag**
   - Reduce batch size with `maxFilesPerTrigger`
   - Scale cluster compute resources

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

Developed as a comprehensive demonstration of enterprise-grade data engineering patterns and Databricks best practices.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report issues
- Submit pull requests
- Suggest improvements
- Add more data sources

## 🔗 Resources

- [Databricks Documentation](https://docs.databricks.com)
- [Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Delta Lake](https://delta.io)
- [Medallion Architecture](https://www.databricks.com/solutions/lakes/medallion-architecture)

---

**Last Updated:** April 2026  
**Status:** Production-Ready
