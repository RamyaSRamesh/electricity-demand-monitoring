# electricity-demand-monitoring
Real-Time Electricity Network Demand Monitoring and Prediction using Apache Kafka and Databricks

# Real-Time Electricity Network Demand Monitoring and Prediction

## Project Overview

This project aims to develop a scalable and reliable real-time data processing infrastructure for monitoring and predicting electricity network demand in the Netherlands.

The project uses the LianderPower dataset, containing historical electricity network measurements and weather data.

## Architecture

- Python: Data ingestion and streaming simulation
- Apache Kafka: Message broker
- Databricks: Stream processing
- Apache Spark Structured Streaming: Real-time processing
- Delta Lake: Data storage using Bronze, Silver and Gold layers
- MLflow: Machine learning experiment tracking
- FastAPI: API development
- Streamlit / Power BI: Data visualisation

## Data Sources

LianderPower:
- Electricity network measurements
- Weather measurements

Note: The dataset contains aggregated network-level measurements, not individual household smart meter readings.

## Project Structure

```text
electricity-demand-monitoring/
├── data/
├── ingestion/
├── kafka/
├── databricks/
├── ml/
├── api/
├── dashboard/
└── README.md
```

## Project Status

- [x] Project setup
- [x] Electricity dataset inspection
- [ ] Weather dataset inspection
- [ ] Kafka infrastructure
- [ ] Python producers
- [ ] Databricks integration
- [ ] Delta Lake implementation
- [ ] Machine learning
- [ ] API development
- [ ] Dashboard

## How to Run

Implementation instructions will be added as the project develops.

## Author

Your Name
