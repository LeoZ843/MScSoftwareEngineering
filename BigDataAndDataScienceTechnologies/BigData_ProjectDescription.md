## Big Data & Data Science Technologies – Energy Forecasting Platform

**Course:** Big Data and Data Science Technologies  
**Context:** Group project (Master in Software Engineering, SDU)

### Problem
Design and implement an end-to-end big data system capable of producing **hourly short-term forecasts** for:
- Renewable energy production (wind and solar)
- Electricity consumption
- Day-ahead electricity prices in Denmark, by integrating **high-volume historical data** with **live weather forecasts**.

### Solution
We built a **distributed data pipeline** combining batch and streaming processing.  
The system ingests live weather forecasts and historical energy data, enriches and harmonizes them, and produces hourly forecasts that are exposed through an API and visualized in a dashboard.

The solution supports:
- Unified batch and streaming data flows
- Deterministic, physics-based estimation of wind and solar production
- Machine-learning–based forecasting of consumption and electricity prices
- Reproducibility through versioned data storage and archived predictions

### My Contributions
- Worked on overall system architecture and technology selection
- Implemented Spark-based batch and streaming processing jobs  
- Designed data enrichment pipelines (timestamp harmonization, geographic mapping, deduplication)
- Designed and implemented the machine learning pipelines for energy consumption and electricity price forecasting

### Technologies Used
- **Apache Kafka** (streaming ingestion, Avro serialization)
- **Apache Spark** (batch + structured streaming)
- **HDFS & Hive** (distributed storage and querying)
- **Parquet / Avro** (analytical and streaming data formats)
- **Redis** (caching layer)
- **Python, PySpark** (spark jobs)
- **XGBoost, Random Forest, Gradient Boosting** (machine learning)
- **React + REST API** (data visualization and access)
- **Zookeeper** (leader-election and synchronization of HDFS namenodes)
- **Kubernetes** (container orchestration)