# manufacturing-production-quality-analytics# 🏭 Manufacturing Production & Quality Analytics

End-to-end data engineering project on **Databricks**. It turns 4 raw manufacturing CSV files into business insights using the Medallion Architecture.

## 🔧 Tech Stack
Databricks | PySpark | Delta Lake | Lakeflow Spark Declarative Pipelines | Databricks Workflows | AI/BI Dashboard

## 🏗️ Architecture
Four CSV files → Bronze → Silver (Valid + Rejected) → Gold → Dashboard

| Layer | What it does |
|-------|--------------|
| Bronze | Loads raw CSV files with Auto Loader. Keeps original values. |
| Silver | Cleans data, validates records, separates valid and rejected records. |
| Gold | Creates 4 analytics tables for reporting. |

## 📂 Files
| File | Purpose |
|------|---------|
| `Bronze_tanuja.py` | Bronze layer (raw ingestion) |
| `silver_tanuja.py` | Silver layer (cleaning and validation) |
| `gold_daily_production.py` | Daily production analysis |
| `gold_Machine_Performance.py` | Machine performance analysis |
| `gold_Quality_Analysis.py` | Product quality analysis |
| `gold_downtime_analysis.py` | Machine downtime analysis |

## 📊 Dashboard
### Page 1: Production Overview
![Production Overview](dashboard_page1_production_overview.png)

### Page 2: Machine Performance
![Machine Performance](dashboard_page2_machine_performance.png)

### Page 3: Quality and Downtime
![Quality and Downtime](dashboard_page3_quality_downtime.png)

## 📈 Key Insights
- 629.93K units produced (87.98% of ideal output)
- 12 machines monitored
- 2.95% overall defect rate (18.57K defective units)
- Downtime analysed by reason and by machine

## 💡 What I Learned
- Building pipelines with Lakeflow Spark Declarative Pipelines
- Data quality validation and reconciliation
- Designing dashboards on Gold tables

## 👩‍💻 Author
**Tanuja Mane**
