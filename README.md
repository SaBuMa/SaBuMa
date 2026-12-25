<h1 align="center">Hi, I'm Santiago Burgos 👋</h1>
<h3 align="center">Data Engineer · Electronics Engineer (FPGA & Digital Design) · Bogotá, Colombia</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/santiagoburgosm"><img src="https://img.shields.io/badge/LinkedIn-santiagoburgosm-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://coursera.org/verify/professional-cert/GLUYGD3I4PME"><img src="https://img.shields.io/badge/IBM%20Data%20Engineering-Certificate%20Dec%202026-052FAD" alt="IBM Data Engineering Professional Certificate, December 2026"></a>
  <img src="https://img.shields.io/badge/English-C1%20(IELTS)-1F3864" alt="English C1">
  <img src="https://img.shields.io/badge/Español-Native-1F3864" alt="Spanish native">
</p>

I build data pipelines whose results are **verified, not just run**: row counts are reconciled, key numbers are recomputed with a second method, and problems in the source data are documented instead of hidden.

- 🔎 **Experience:** nearly two years of professional experience in technical support and IT infrastructure, including seven months writing SQL on **Amazon Redshift** and **Amazon Athena** for a high-volume IoT platform, tracing data discrepancies to their root cause.
- 🛠️ **Building now:** a cloud warehouse on **BigQuery + dbt** with the Olist e-commerce data (99,441 orders). Tested Python ingestion, source freshness checks, nine staging models and four dimensions are done; the fact tables are in progress.
- 🎓 **Completed:** [IBM Data Engineering Professional Certificate](https://coursera.org/verify/professional-cert/GLUYGD3I4PME) (16 courses, December 2026).
- ⚡ **Hardware:** BEng in Electronics Engineering (Pontificia Universidad Javeriana), with an honorable-mention thesis on a RISC-V processor debugger on FPGA ([details below](#-hardware--digital-design)).

---

## 🚀 Featured Projects

| Project | What it shows | Stack |
|---|---|---|
| [**softcart-data-platform**](https://github.com/SaBuMa/softcart-data-platform) | **Start here.** A six-stage e-commerce data platform, from the sales database to a warehouse, dashboard and forecast. 83 validation checks and 29 tests run on every push, and it documents 6 data and process issues, including 264 swapped dates in the source | MySQL, MongoDB, PostgreSQL, Airflow, Spark, Looker Studio, CI |
| [**waste-management-data-warehouse**](https://github.com/SaBuMa/waste-management-data-warehouse) | A star-schema warehouse with 106,400 trips. The enhanced edition adds a staging layer, idempotent upserts and a data quality gate that stops bad loads | PostgreSQL, dimensional modeling, Airflow |
| [**toll-traffic-streaming-kafka**](https://github.com/SaBuMa/toll-traffic-streaming-kafka) | A streaming pipeline from Kafka to MySQL with at-least-once delivery, micro-batches and tested message validation | Kafka, Python, MySQL, CI |
| [**spark-ml-airfoil-noise-pipeline**](https://github.com/SaBuMa/spark-ml-airfoil-noise-pipeline) | A messy CSV cleaned into Parquet with every removed row explained, then a Spark ML model whose saved copy reproduces all 398 test predictions | PySpark, Spark ML, Parquet, CI |
| [**nosql-mongodb-cassandra-pipeline**](https://github.com/SaBuMa/nosql-mongodb-cassandra-pipeline) | Data moved from MongoDB to Cassandra and reconciled on both sides, with a report on 6 data quality issues | MongoDB, Cassandra, Python, CI |
| [**pyspark-employee-analytics**](https://github.com/SaBuMa/pyspark-employee-analytics) | DataFrame and Spark SQL analysis, with the answers recomputed in plain Python and 28 tests | PySpark, Spark SQL, CI |

**More projects:** toll data ETL in Airflow, with [BashOperator](https://github.com/SaBuMa/toll-data-etl-airflow) and with [PythonOperator](https://github.com/SaBuMa/toll-data-etl-python-operator) · [BI dashboards in Cognos and Looker Studio](https://github.com/SaBuMa/bi-dashboards-cognos-looker)

**Early work:** [coffee shop database design](https://github.com/SaBuMa/coffee-shop-rdbms-project) · [Chicago data SQL analysis](https://github.com/SaBuMa/chicago-data-sql-analysis) · [ETL with web scraping](https://github.com/SaBuMa/ETL-largest-banks-python) · [Bash backup script](https://github.com/SaBuMa/linux-backup-script)

---

## ✅ How I Work

```
predict  ──►  run  ──►  cross-check with a second method  ──►  reconcile the totals  ──►  automate it in CI
```

- **Explain every row:** 1,522 raw rows − 19 duplicates − 4 with nulls = 1,499 clean rows.
- **Use two witnesses:** a result counts when a second, independent method gives the same number.
- **Plan for re-runs:** overwrite modes and upserts where possible. Where a design can still produce duplicates, as with at-least-once delivery in Kafka, the README says so.
- **Write down the problems:** the featured repos cover the design choices, the issues found in the data and what I learned.

---

## 🧰 Tech Stack

**Data platforms**
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![Amazon Redshift](https://img.shields.io/badge/Amazon%20Redshift-8C4FFF?logo=amazonredshift&logoColor=white)
![Amazon Athena](https://img.shields.io/badge/Amazon%20Athena-232F3E?logo=amazonwebservices&logoColor=white)

**Pipelines & processing**
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark%20%26%20Spark%20ML-E25A1C?logo=apachespark&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?logo=apache&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Apache Cassandra](https://img.shields.io/badge/Apache%20Cassandra-1287B1?logo=apachecassandra&logoColor=white)

**Languages & tooling**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

**BI**
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![IBM Cognos](https://img.shields.io/badge/IBM%20Cognos-052FAD?logo=ibm&logoColor=white)

---

## 🔌 Hardware & Digital Design

![VHDL](https://img.shields.io/badge/VHDL-6E4C9F)
![Verilog](https://img.shields.io/badge/Verilog-6E4C9F)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-learning-9C7FD1)
![Intel Quartus](https://img.shields.io/badge/Intel%20Quartus-0071C5?logo=intel&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA-DE2--115%20%7C%20DE10--Lite-0071C5?logo=intel&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-RV32I-283272?logo=riscv&logoColor=white)

**Thesis (honorable mention):** hardware modules of a **debugger for a RISC-V RV32I processor**, written in VHDL with Intel Quartus: a UART transport link to the host and a breakpoints block, implemented on a **DE2-115 FPGA** and validated with an **Agilent 16802A logic analyzer**.

```
Host PC ──UART──► [ debug transport ] ──► [ breakpoints block ] ──► RV32I core on DE2-115
                                                          probed with a logic analyzer ◄──┘
```

**Other projects:** a VHDL-based processor · an FPGA design portfolio on the DE10-Lite · Pong on an FPGA with VGA output.

**Continued study:** FPGA Design for Embedded Systems (University of Colorado Boulder) · VLSI CAD Parts I and II (University of Illinois Urbana-Champaign) · Verilog HDL (Intel)

**Up next:** a five-stage pipelined **RV32I core in SystemVerilog** with hazard detection, forwarding and a self-checking testbench.

---

<p align="center">📫 Open to Data Engineering opportunities · reach me on <a href="https://www.linkedin.com/in/santiagoburgosm">LinkedIn</a></p>
