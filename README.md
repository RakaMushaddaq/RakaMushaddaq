# Hi, I'm Muhammad Raka Mushaddaq

**IT Undergraduate at Universitas Tidar · Aspiring Data Engineer**

Based in Magelang, Indonesia. I build clean, lightweight end-to-end data pipelines—from automated API ingestion and SQL modeling to batch/streaming processing and analytics dashboards.

## Featured Projects

### [indo-airquality-weather-elt](https://github.com/RakaMushaddaq/indo-airquality-weather-elt)
[![Daily ELT Pipeline](https://github.com/RakaMushaddaq/indo-airquality-weather-elt/actions/workflows/daily_pipeline.yml/badge.svg)](https://github.com/RakaMushaddaq/indo-airquality-weather-elt/actions/workflows/daily_pipeline.yml)

Automated daily ELT pipeline tracking hourly weather and air quality metrics across 5 Indonesian cities (**Magelang, Yogyakarta, Semarang, Jakarta, and Surabaya**) — **[Live Dashboard](https://indo-airquality-weather.streamlit.app/)**

- Implements a **Medallion Architecture (`Bronze → Silver → Gold`)** from raw Open-Meteo JSON snapshots to typed Parquet partitions and analytics-ready marts.
- Transforms data using pure **DuckDB SQL** with `ROW_NUMBER()` deduplication, daily pollution ranking, 7-day rolling PM2.5 averages, and hourly city profiles.
- Runs daily at **07:15 WIB** via **GitHub Actions** with **16 blocking data quality checks** plus non-blocking observability warnings before auto-committing updated Gold Parquet files to feed a live **Streamlit** app.

`Python` · `DuckDB` · `SQL` · `Parquet` · `GitHub Actions` · `Streamlit` · `Open-Meteo API`

### [Proyek-Akhir-Big-Data](https://github.com/RakaMushaddaq/Proyek-Akhir-Big-Data)

End-to-end 8-stage Big Data analytics pipeline combining distributed storage, NoSQL, real-time streaming, and machine learning.

- Covers **HDFS ingestion and profiling**, **ETL to Parquet**, batch analytics, and **MongoDB** persistence inside a reproducible Conda environment.
- Integrates **Spark Structured Streaming** with **MLlib** modeling and memory-conscious **Matplotlib** visualizations tuned to run reliably on constrained hardware.

`PySpark` · `Hadoop HDFS` · `MongoDB` · `Spark Structured Streaming` · `MLlib` · `Parquet` · `Jupyter Notebook`

## Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Data Engineering** | Python, SQL, DuckDB, PySpark, Hadoop (HDFS), Apache Parquet |
| **Databases** | MongoDB, MariaDB / MySQL |
| **Automation & Serving** | GitHub Actions, Streamlit, Jupyter Notebook |
| **Environment & Tools** | Git, GitHub, Linux (Ubuntu) |
| **Additional Background** | Java, React Native, HTML, Tailwind CSS, JavaScript, Figma |

## Currently Focusing On

- Building reliable, testable SQL transformation workflows and lightweight cloud data pipelines.
- Publishing practical technical articles and labs covering Big Data, databases, and computer networking on Medium.
- Sharpening SQL, Python, and data architecture fundamentals ahead of Data Engineering internships.
